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

GitHub Actions is not a persistent hosting service. The **Deploy MDM server**
workflow deploys to a Linux VPS or other persistent Docker host that you
provide; the server and database run on that host. The workflow connects over
SSH, pulls the image from GHCR, and starts PostgreSQL and Headwind MDM with
Docker Compose. PostgreSQL is not exposed on a public host port.

The **Test MDM server** workflow starts the published container and a temporary
database on a GitHub Actions runner, checks the public MDM API, and removes the
test containers when the job ends. It is an ephemeral smoke test, not a public
or continuously running MDM server.

### Self-host on Windows

Windows is supported as a Docker host using **Docker Desktop with the WSL 2
backend and Linux containers**. The MDM and PostgreSQL run in Linux containers;
this is not a native Windows-container deployment. The Windows PC must remain
powered on, connected to the internet, and awake. Docker Desktop is intended for
desktop use; check its current licensing terms if using it for an organization.

1. Install and start Docker Desktop, enable its WSL 2 backend, and confirm
   `docker compose version` works in PowerShell. Clone this repository and
   enter its deployment folder:

   ```powershell
   git clone https://github.com/brutewoorse17/android-mdm.git
   Set-Location android-mdm\deploy
   ```

2. Create and edit the deployment settings:

   ```powershell
   Copy-Item .env.example .env
   notepad .env
   ```

   Set `BASE_DOMAIN` to a domain you control, `ADMIN_EMAIL` to an address for
   certificate and recovery notices, and replace `SQL_PASS` and `SHARED_SECRET`
   with separate, unique values. Keep both secrets to letters, numbers,
   underscores, and hyphens; use at least 24 characters for `SQL_PASS` and 32
   for `SHARED_SECRET`. Do not commit or share `.env`.

3. For internet access and automatic HTTPS, point the domain's DNS `A` record
   to your public IP. Forward inbound TCP ports **80**, **443**, and **31000**
   from your router to the Windows PC, and allow those ports through Windows
   Firewall. In an elevated PowerShell, the following creates the host firewall
   rule:

   ```powershell
   New-NetFirewallRule -DisplayName "Android MDM" -Direction Inbound `
     -Protocol TCP -LocalPort 80,443,31000 -Action Allow
   ```

   Your ISP/router must provide a reachable public IP; CGNAT or blocked inbound
   ports can prevent direct hosting. Do not expose PostgreSQL or Docker's
   management API to the internet.

4. From the `deploy` folder, pull the published image and start the services:

   ```powershell
   # Ensure the GHCR package is public, or authenticate with docker login ghcr.io.
   docker compose -f docker-compose.yaml -f docker-compose.ghcr.yaml config --quiet
   docker compose -f docker-compose.yaml -f docker-compose.ghcr.yaml pull
   docker compose -f docker-compose.yaml -f docker-compose.ghcr.yaml up -d
   ```

   The first start obtains a Let's Encrypt certificate, so DNS and inbound
   port 80 must already work. Check progress with:

   ```powershell
   docker compose -f docker-compose.yaml -f docker-compose.ghcr.yaml logs -f hmdm
   ```

   Once initialized, open `https://<your-domain>`. The database and MDM files
   persist under `deploy\volumes`; keep that folder and `.env` in secure,
   separate backups. To stop the stack without deleting its data, use
   `docker compose -f docker-compose.yaml -f docker-compose.ghcr.yaml down`
   (do not add `-v`). To update the server image, run `pull` and then `up -d`
   with the same two Compose files.

For physical Android enrollment, configure and build the agent with this HTTPS
domain and the same `SHARED_SECRET` used for `REQUEST_SIGNATURE`. Do not use
the loopback-only local smoke-test configuration for internet enrollment.

### One-time setup

1. Provide an Ubuntu/Linux VPS with Docker Engine and the Docker Compose plugin.
   Point a DNS name to its public IP and allow inbound TCP ports 22, 80, 443,
   and 31000. Use a dedicated deploy account with permission to run Docker.
2. For Oracle Cloud Always Free A1, create an ARM64 Ubuntu VM within the Always
   Free compute and storage quotas. Configure both the cloud network security
   list/security group and the host firewall to allow the required inbound
   ports. Free capacity may be unavailable, and Oracle may reclaim idle
   Always Free compute instances; keep separate backups of MDM data.
3. Make the
   [GHCR server package](https://github.com/brutewoorse17/android-mdm/pkgs/container/android-mdm%2Fhmdm)
   public, or arrange Docker registry authentication on the host.
4. In repository **Settings → Environments**, create an environment named
   `production`. Add these environment variables:
   - `MDM_DEPLOY_HOST` — VPS IP address or SSH hostname.
   - `MDM_DEPLOY_USER` — deploy account name.
   - `MDM_BASE_DOMAIN` — DNS name for the MDM panel.
   - `MDM_ADMIN_EMAIL` — administrator/recovery email.
   - `MDM_LOCAL_IP` — optional public IP if the host is behind NAT.
5. Add these environment secrets:
   - `MDM_SSH_PRIVATE_KEY` — private deployment SSH key. Add its public key to
     the deploy account's `authorized_keys`.
   - `MDM_SSH_KNOWN_HOSTS` — preverified SSH `known_hosts` entry for the VPS;
     do not obtain this by trusting an unverified `ssh-keyscan` during deploy.
   - `MDM_SQL_PASSWORD` — unique generated password, at least 24 characters
     using letters, numbers, `_` or `-`.
   - `MDM_SHARED_SECRET` — unique generated secret, at least 32 characters
     using letters, numbers, `_` or `-`.
6. In **Actions → Deploy MDM server → Run workflow**, select `main` and run.
   The workflow deploys the current `main` image and configuration. It does
   not reset the database or remove Docker volumes.

The deployment uses HTTPS/Let's Encrypt. The domain must resolve to the VPS and
inbound ports 80, 443, and 31000 must be reachable. For physical Android
enrollment, build the agent with that domain and the same `MDM_SHARED_SECRET`
as `REQUEST_SIGNATURE`. GitHub Actions cannot set that secret in source code
without exposing it; configure the agent release through a protected build
secret or produce the customized APK locally before enrolling devices.

After deployment, monitor the **Deploy MDM server** run and the service logs on
the VPS. Protect the SSH key and secrets, configure backups for the PostgreSQL
data and uploaded device/app data, and test recovery before production use.

The server's own source build instructions are in [`server/BUILD.txt`](./server/BUILD.txt)
and target Ubuntu with Maven, PostgreSQL, and Tomcat. Docker Compose is the
simpler deployment path.

## Safe rollout

MDM enrollment grants the administrator significant control over an enrolled
device. Enroll only devices you own or are explicitly authorized to manage.
Start with a test device, disclose management to its user, protect the server
and signing keys, use HTTPS, and verify your backup and recovery process before
production rollout.
