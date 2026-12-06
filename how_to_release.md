# Release Baby Buddy Dev

1. Push the application commit to `drspangle/babybuddy`. Set
   `BABYBUDDY_REVISION` in the Dockerfile to the full commit SHA. Download
   the archive from `https://codeload.github.com/drspangle/babybuddy/tar.gz/<sha>`
   and set `BABYBUDDY_ARCHIVE_SHA256` to its SHA-256.
2. Bump `version` in `babybuddy/config.yaml` and update the changelog. Push the
   commit on a `deployment/*` branch and verify the two native builds.
3. Tag that commit `v<version>`, then push the tag. The workflow tests and
   publishes the two architecture images and creates the multi-architecture
   GHCR tag `<version>`. Check that both platforms are listed and the
   manifest is publicly readable.
4. Fast-forward `main` to the tested deployment commit after the GHCR tag is
   available. Home Assistant reads `config.yaml` on `main` to find new versions.
   Publish a GitHub release for the tag with user-facing changes. Keep prior
   version tags and images available for rollback.

The integration publishes separately. In `drspangle/baby_buddy_homeassistant`,
bump the manifest version and push a corresponding annotated `v<version>` tag.
The release workflow tests the integration and attaches `babybuddy.zip` to the
GitHub release. It can also be dispatched for an existing tag.
