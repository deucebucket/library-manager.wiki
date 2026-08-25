# Docker Setup

## Quick start

```bash
git clone https://github.com/deucebucket/library-manager.git
cd library-manager
```

Edit the required audiobook mount in `docker-compose.yml`, then run:

```bash
docker compose up -d
```

The published image is `ghcr.io/deucebucket/library-manager:latest`; the compose file can also be changed to build locally. Open `http://your-server-ip:5757`.

## Volume mounts

Docker only exposes mounted paths to the container. The left side is the host path; the right side is the path to enter in Library Manager Settings.

```yaml
volumes:
  - /host/path/audiobooks:/audiobooks
  - ./data:/data
```

Use `/audiobooks` in Settings, not `/host/path/audiobooks`. Persist `/data` so `config.json`, `secrets.json`, and `library.db` survive container replacement.

Multiple libraries can be mounted separately:

```yaml
volumes:
  - /disk1/audiobooks:/audiobooks
  - /disk2/more-audiobooks:/library2
  - ./data:/data
```

Then add `/audiobooks` and `/library2` as library paths.

## NAS examples

```yaml
# Unraid
- /mnt/user/media/audiobooks:/audiobooks
- /mnt/user/appdata/library-manager:/data

# Synology
- /volume1/media/audiobooks:/audiobooks
- /volume1/docker/library-manager:/data
```

The same host-to-container rule applies to Linux, Windows Docker Desktop, and macOS. Docker Desktop must be allowed to share the host drive.

## Permissions and user IDs

The image supports optional `PUID` and `PGID` environment variables for NAS deployments. Set them to the owner of the mounted directories when the container should not run as root. The process needs read/write access to both the library and `/data`.

## Port and health check

The application listens on container port `5757`. To publish another host port, change only the left side, for example `5758:5757`, and browse to `http://localhost:5758`. The compose file health check requests the application on port 5757.

## Dockge or Portainer

Use the repository's `docker-compose.yml` as the stack definition, edit the host mounts and timezone, then deploy. Do not paste a compose example with port 5060; that is not the current application port.

## Useful commands

```bash
docker compose ps
docker compose logs -f library-manager
docker compose pull
docker compose up -d
```

If the container cannot see a path, inspect the volume mount first. If it cannot write, fix host ownership/permissions or set matching `PUID`/`PGID`.
