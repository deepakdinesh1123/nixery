# Nixery - Claude Development Guide

## Project Overview

Nixery is a Docker-compatible container registry that transparently builds and serves container images using Nix. It creates images on-demand based on the image name, where each path component represents a Nix package to include.

**Key Features:**
- On-demand container image building using Nix packages
- Efficient layering strategy for optimal caching
- Support for custom package repositories
- Multiple storage backends (Google Cloud Storage, filesystem)
- Automatic popularity-based layer optimization
- Non-root user security (runs as valnix user with UID/GID 1024 by default)

## Architecture

### Core Components

1. **HTTP Server** (`cmd/server/main.go`)
   - Implements Docker Registry V2 API
   - Routes: `/v2/` (registry protocol), manifest/blob serving
   - Handles manifest requests by tag and blob serving by digest

2. **Builder** (`builder/`)
   - `builder.go`: Core image building logic
   - `cache.go`: Build result caching
   - `archive.go`: Layer archive creation
   - Orchestrates Nix builds and layer creation

3. **Configuration** (`config/`)
   - `config.go`: Runtime configuration from environment variables
   - `pkgsource.go`: Package source configuration (channels, git repos, paths)

4. **Storage Backends** (`storage/`)
   - `storage.go`: Abstract storage interface
   - `gcs.go`: Google Cloud Storage implementation
   - `filesystem.go`: Local filesystem implementation

5. **Layer Management** (`layers/`)
   - Implements sophisticated layer grouping algorithm
   - Uses dominator tree analysis for optimal layer distribution
   - Considers package popularity and size for layer decisions

6. **Manifest Generation** (`manifest/`)
   - Creates Docker-compatible image manifests
   - Handles image configuration layer creation

## Key Algorithms

### Layer Grouping Strategy
Located in `layers/layers.go`, this is Nixery's most sophisticated feature:

1. **Dependency Graph Analysis**: Builds a directed graph of package dependencies
2. **Popularity-Based Partitioning**: Separates highly popular packages (≥100 popularity score) into their own layers
3. **Size-Based Partitioning**: Isolates large packages (>100MB) into separate layers
4. **Dominator Tree**: Converts dependency graph into dominator tree for optimal grouping
5. **Budget-Constrained Merging**: Merges layers based on merge ratings to fit within layer budget (max 94 layers)

### Build Process
1. **Image Request**: Parse package names from image path (e.g., `shell/git/curl`)
2. **Meta-Package Expansion**: Handle special packages like `shell` (adds bash, coreutils, etc.)
3. **Nix Preparation**: Call `nixery-prepare-image` to resolve dependencies
4. **Layer Creation**: Group packages into optimized layers
5. **Archive Generation**: Create compressed layer tarballs
6. **Storage Upload**: Persist layers to configured backend
7. **Manifest Creation**: Generate Docker-compatible manifest

## Configuration

### Environment Variables

**Required:**
- `PORT`: HTTP server port
- `NIXERY_STORAGE_BACKEND`: `gcs` or `filesystem`

**Package Sources (one of):**
- `NIXERY_CHANNEL`: Nix/NixOS channel name
- `NIXERY_PKGS_REPO`: Git repository URL
- `NIXERY_PKGS_PATH`: Local filesystem path

**Storage Backend Specific:**
- `GCS_BUCKET`: GCS bucket name (for GCS backend)
- `STORAGE_PATH`: Local storage path (for filesystem backend)
- `GOOGLE_APPLICATION_CREDENTIALS`: GCP service account key (optional for GCS)

**Optional:**
- `NIX_TIMEOUT`: Build timeout in seconds (default: 60)
- `NIX_POPULARITY_URL`: URL to popularity data
- `WEB_DIR`: Static web assets directory

## Development Workflow

### Building
```bash
# Build the project
nix-build

# Build specific components
nix-build -A nixery              # Main binary
nix-build -A nixery-image        # Container image
nix-build -A nixery-prepare-image # Nix preparation script
```

### Testing
```bash
# Run integration tests
./scripts/integration-test.sh

# Run Go unit tests
go test ./...
```

### Local Development
```bash
# Enter development shell
nix-shell

# Set required environment variables
export PORT=8080
export NIXERY_STORAGE_BACKEND=filesystem
export STORAGE_PATH=/tmp/nixery
export WEB_DIR=./web

# Run the server
go run ./cmd/server
```

## API Usage

### Registry Protocol
- `GET /v2/` - Registry version check
- `GET /v2/{name}/manifests/{tag}` - Get image manifest
- `GET /v2/{name}/blobs/sha256:{hash}` - Get layer blob

### Image Naming Convention
Images are specified as: `{registry}/{packages...}:{tag}`

Examples:
- `nixery.dev/shell` - Basic shell environment
- `nixery.dev/git/curl/jq` - Image with git, curl, and jq
- `nixery.dev/shell/python3/pip` - Shell with Python 3 and pip

### Meta-Packages
- `shell`: Includes bash, coreutils, moreutils, nano
- `arm64`: Builds image for ARM64 architecture

## File Structure

```
nixery/
├── builder/           # Core image building logic
├── cmd/server/        # HTTP server entry point
├── config/            # Configuration management
├── layers/            # Layer grouping algorithms
├── logs/              # Logging utilities
├── manifest/          # Docker manifest generation
├── popcount/          # Package popularity analysis
├── prepare-image/     # Nix image preparation scripts
├── scripts/           # Development and testing scripts
├── storage/           # Storage backend implementations
├── web/               # Static web assets
├── default.nix        # Nix build configuration
├── go.mod/go.sum      # Go module dependencies
└── shell.nix          # Development environment
```

## Key Dependencies

**Go Modules:**
- `cloud.google.com/go/storage` - GCS integration
- `github.com/sirupsen/logrus` - Structured logging
- `gonum.org/v1/gonum` - Graph algorithms for layer optimization
- `github.com/im7mortal/kmutex` - Keyed mutexes for upload coordination

**Nix Dependencies:**
- `dockerTools.buildLayeredImage` - Container image creation
- `exportReferencesGraph` - Dependency graph generation

## Security

### Non-Root User Configuration
Nixery images are configured to run as a non-root user by default for improved security:

- **User**: `valnix` (UID 1024, GID 1024)
- **Home Directory**: `/home/valnix`
- **Shell**: `/bin/sh`

The user and group are created in the image's `/etc/passwd` and `/etc/group` files during the build process. This prevents containers from running with root privileges, reducing security risks.

If you need to override this behavior for specific use cases, you would need to modify the `configLayer` function in `manifest/manifest.go`.

## Common Development Tasks

### Adding New Storage Backend
1. Implement `storage.Backend` interface in new file under `storage/`
2. Add backend type to `config.Backend` enum
3. Update `config.FromEnv()` to handle new backend
4. Add initialization in `cmd/server/main.go`

### Modifying Layer Strategy
- Edit algorithms in `layers/layers.go`
- Key functions: `buildGraph()`, `dominate()`, `GroupLayers()`
- Adjust thresholds in `bigOrPopular()` method

### Adding New Meta-Package
- Modify `metaPackages()` function in `builder/builder.go`
- Add package expansion logic

### Debugging Build Issues
- Check Nix build logs (logged via `logNix()`)
- Verify package names exist in configured package set
- Ensure layer budget constraints are met
- Check storage backend connectivity

## Performance Considerations

- **Caching**: Build results and layers are aggressively cached
- **Parallel Uploads**: Uses keyed mutexes to prevent duplicate uploads
- **Layer Optimization**: Smart grouping reduces total image size
- **Popularity Data**: Pre-computed package popularity guides layer decisions

## Deployment

### Container Deployment
```bash
# Build container image
nix-build -A nixery-image

# Load and run
docker load < result
docker run -p 8080:8080 \
  -e NIXERY_STORAGE_BACKEND=filesystem \
  -e STORAGE_PATH=/var/lib/nixery \
  nixery:latest
```

### Kubernetes Deployment
The project is designed to run on Kubernetes with proper storage and caching configuration.

## Contributing

1. Changes should maintain compatibility with Docker Registry API
2. Layer optimization changes require careful performance testing
3. New storage backends must implement full `Backend` interface
4. Integration tests should pass before submitting changes

## Troubleshooting

**Common Issues:**
- **Build timeouts**: Increase `NIX_TIMEOUT`
- **Storage errors**: Verify backend configuration and permissions
- **Package not found**: Check package exists in configured package set
- **Layer budget exceeded**: Reduce number of packages or increase budget

**Debug Logging:**
- Enable debug logging via logrus configuration
- Check Nix build outputs in server logs
- Verify storage backend operations
