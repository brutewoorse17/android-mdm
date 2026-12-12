# Android MDM

An Android-only, self-hostable MDM foundation assembled from the Apache-2.0
Headwind MDM server, Android agent, and deployment projects. The GitHub Actions
workflows build a downloadable debug APK and publish the customized deployment
image to GitHub Container Registry (GHCR). They do not run a persistent MDM
server.

## Components

- [`server/`](./server/) — web panel and MDM backend.
- [`android-agent/`](./android-agent/) — managed Android launcher and device
  agent. Its current Android build configuration has a minimum SDK of 26
  (Android 8.0).
- [`deploy/`](./deploy/) — upstream Docker Compose deployment with PostgreSQL
  and HTTPS certificate setup.
- [`.github/workflows/`](./.github/workflows/) — Android build and GHCR publish
  workflows.

Upstream projects: [server](https://github.com/h-mdm/hmdm-server),
[Android agent](https://github.com/h-mdm/hmdm-android), and
[Docker deployment](https://github.com/h-mdm/hmdm-docker).
Review the `LICENSE` and `NOTICE` files in each component before redistributing
or modifying it.

## Included open-source functionality

The upstream project describes QR-code enrollment, app deployment, device
groups and configurations, device status, and Android device settings
management. Some capabilities, including certain kiosk and user-restriction
features, are identified upstream as Enterprise features; check the current
edition and license before relying on them.

## Build the Android agent

Install Android Studio or the Android SDK, then from PowerShell:

```powershell
cd android-agent
.\gradlew.bat build
```

Configure the agent for your own server before making a production APK. In
`android-agent/app/build.gradle`, set `BASE_URL` and `SECONDARY_BASE_URL` to
your HTTPS MDM host, and replace the `REQUEST_SIGNATURE` and `LIBRARY_API_KEY`
placeholders with generated secrets. The agent checks signed server responses
by default.

Enrollment signature verification is enabled in the local server templates.
Generate one private value and use it for the agent's `REQUEST_SIGNATURE` and
the server's `SHARED_SECRET` (Docker deployment) or `hash.secret` (source
installation). The checked-in placeholders intentionally differ, so enrollment
will fail until both sides are configured. Keep `secure.enrollment=1`. Do not
commit generated secrets or ship the placeholders. Verify enrollment and
device commands on a test device before production rollout.

The agent build requires the Android SDK platforms and build tools specified
by the Gradle project. On Windows, `local.properties` may be used for the
local `sdk.dir`; it is machine-specific and should not be committed.

On GitHub, the **Build Android agent** workflow builds the
`assembleOpensourceDebug` APK on pushes and pull requests touching
`android-agent/`. Download it from that workflow run's **Artifacts** section.
This is a debug APK; configure and sign a production build separately.

## Deploy the server

### Local server smoke test

For a local-only test of the web panel, create `deploy/.env` with unique
`SQL_PASS` and `SHARED_SECRET` values and these settings:

```dotenv
SQL_BASE=hmdm
SQL_USER=hmdm
SQL_PASS=<unique random password>
SHARED_SECRET=<unique random secret>
ADMIN_EMAIL=admin@localhost
```

Then run from the `deploy/` directory:

```powershell
docker compose -f docker-compose.local.yaml up -d
docker compose -f docker-compose.local.yaml logs -f hmdm
```

This development setup binds HTTP and notification ports to `127.0.0.1` only.
It is for checking the local server, not for enrolling a physical phone or
production use. The initial administrator is marked for password reset; use
the upstream email recovery setup or configure a test SMTP service before
signing in. To stop the local test, run
`docker compose -f docker-compose.local.yaml down`. This keeps its named data
volumes; do not add `-v` unless you intend to erase this test database.

## Deploy on a server

GitHub Actions cannot host the always-on MDM service or its database. It
publishes the customized Tomcat image to GHCR; deploy that image and PostgreSQL
on a Linux VPS or other persistent Docker host. The image uses the upstream
open-source WAR configured by `HMDM_URL` in the deployment Dockerfile.

After the **Publish MDM server image** workflow succeeds, make the GHCR package
public in the package settings or configure the server to authenticate to GHCR.
On the Linux host, use the standard deployment Compose file together with the
GHCR image override:

```sh
docker compose -f docker-compose.yaml -f docker-compose.ghcr.yaml pull
docker compose -f docker-compose.yaml -f docker-compose.ghcr.yaml up -d
```

The upstream deployment is intended for a Linux host with Docker Compose and a
public DNS name. Its default Compose file requests a Let's Encrypt certificate,
so the domain must resolve to that host and inbound ports 80, 443, and 31000
must be reachable as required by the deployment.

1. On the Linux host, copy `deploy/.env.example` to `deploy/.env`.
2. Set `BASE_DOMAIN`, `ADMIN_EMAIL`, and unique generated values for `SQL_PASS`,
   `SHARED_SECRET`, and the Android agent's `REQUEST_SIGNATURE`. The latter two
   must match. Review all other values; do not expose placeholders or secrets.
3. From `deploy/`, start the services with the two Compose files shown above.
4. Review startup with
   `docker compose -f docker-compose.yaml -f docker-compose.ghcr.yaml logs -f hmdm`
   and complete initial setup through the HTTPS web panel.

Follow the deployment repository's README for supported configuration,
upgrades, and troubleshooting. Do not use its data-reset instructions on a
server containing devices or data you need to keep.

The server's own source build instructions are in [`server/BUILD.txt`](./server/BUILD.txt)
and target Ubuntu with Maven, PostgreSQL, and Tomcat. Docker Compose is the
simpler deployment path.

## Safe rollout

MDM enrollment grants the administrator significant control over an enrolled
device. Enroll only devices you own or are explicitly authorized to manage.
Start with a test device, disclose management to its user, protect the server
and signing keys, use HTTPS, and verify your backup and recovery process before
production rollout.
