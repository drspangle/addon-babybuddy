# Build Baby Buddy Dev

The Dockerfile pins the application commit from `drspangle/babybuddy` and
verifies the source archive SHA-256. `babybuddy/build.yaml` pins the upstream
add-on runtime image separately for each architecture. The image installs the
application's pinned Python wheels in an isolated virtual environment.

GitHub Actions runs a native build and the bath smoke tests on each supported
architecture. For a local build in an isolated Docker environment, use the
matching `build_from` value and version from `babybuddy/config.yaml`:

```bash
arch=amd64
version=$(sed -n 's/^version: //p' babybuddy/config.yaml)
base=$(sed -n "s/^  ${arch}: //p" babybuddy/build.yaml)
docker build --platform linux/amd64 \
  --build-arg BUILD_FROM="$base" \
  --build-arg BUILD_ARCH="$arch" \
  --build-arg BUILD_VERSION="$version" \
  --tag babybuddy-dev:local babybuddy
```

For Arm, set `arch=aarch64` and use `--platform linux/arm64`.
