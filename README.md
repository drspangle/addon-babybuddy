# Baby Buddy Dev for Home Assistant

A development add-on for [drspangle/babybuddy](https://github.com/drspangle/babybuddy).
Baby Buddy Dev can run alongside the upstream Baby Buddy add-on. Its slug is
`baby_buddy_dev`, and Supervisor gives it its own persistent database, media,
and secret key under `/data`. It includes native bath tracking and per-user feature visibility. Builds are published for `amd64` and `aarch64`.

## Install

1. In **Settings → Apps → Install app**, open the menu and add
   `https://github.com/drspangle/addon-babybuddy` under **Repositories**.
   On older Home Assistant versions, use **Add-ons → Add-on Store**.
2. Install and start **Baby Buddy Dev**. Open its web UI through Home Assistant
   Ingress and check that a test child can log a bath.
3. For direct API access, choose an unused host port, such as `18000`, for
   the Dev app's `8000/tcp` setting. Leave `INGRESS_USER` blank when using a
   direct network port. See the [add-on configuration](babybuddy/DOCS.md).
4. For sensors and actions, use the [HACS integration fork](https://github.com/drspangle/baby_buddy_homeassistant).
   For Dev testing, configure a test Home Assistant instance with the Dev
   host and port. The upstream
   and fork integrations share the `babybuddy` domain and installation
   directory. Use one integration package and keep the existing config entry
   if you are replacing the package against the same server. To switch
   servers, record the previous connection and either retarget a stable proxy
   URL or re-add the integration with the new host and port.

## Back up, migrate and roll back

Before each upgrade or integration switch, record the currently installed app
and integration versions, then download a Home Assistant backup of the app and
Home Assistant configuration. Keep a backup of the Dev app before changing its
database. See [Home Assistant backup instructions](https://www.home-assistant.io/common-tasks/general/backups/).

To rehearse a migration with a copy of production data:

1. Download the upstream Baby Buddy app backup from Home Assistant and extract
   only its Baby Buddy member. This member contains `data/db.sqlite3` and
   may contain its SQLite WAL and SHM sidecars. Keep the files together and
   create a consistent working copy with SQLite's `.backup` command. Keep
   that working copy private.
2. Run the pinned Dev image against the copy in a disposable environment.
   Apply `manage.py migrate --noinput` and `manage.py check`, check SQLite
   integrity and existing care records, and log a synthetic bath. Before
   opening a cloned database in a running app, disable copied outbound webhooks
   on the clone. That prevents test entries from reaching automations that
   production uses.
3. If you decide to seed the installed Dev app, stop **Baby Buddy Dev** and
   take a backup of its current data. From a Home Assistant OS host shell,
   confirm the installed Dev slug ends in `_baby_buddy_dev`. Its volume is
   `/mnt/data/supervisor/addons/data/<dev-slug>/` on Home Assistant OS.
   Seed `data/db.sqlite3` inside that volume with a fresh consistent copy,
   moving any previous Dev SQLite database and sidecars out of that directory
   together. Copy the backed-up `media/` directory if needed. Start Dev and
   verify record counts and bath creation there before pointing any
   automations to it. The app applies migrations at startup.
4. To roll back a Dev upgrade, restore the pre-upgrade **Baby Buddy Dev**
   backup with the matching app version. If you switched the HACS package,
   reinstall the recorded upstream integration release and restart Home
   Assistant. If you switched the API endpoint, point it back to production.
   Export any Dev records you want to keep before restoring an earlier backup.

The GitHub workflow tests both container architectures before publishing a
versioned [GHCR image](https://github.com/drspangle/addon-babybuddy/pkgs/container/babybuddy-dev).
See [build instructions](how_to_build.md) and [release instructions](how_to_release.md).
