<div align="center">
    <h1>Lost City</h1>
</div>

> [!NOTE]
> Learn about our history and ethos on our forum: https://lostcity.rs/t/faq-what-is-lost-city/16

This fork of [LostCityRS/Server](https://github.com/LostCityRS/Server) runs a Lost City world as a self-contained Docker image. The image clones and builds the engine, content and web client at pinned commits, so a host only needs the image, a compose file and a folder for save data.

## How it runs

- `Dockerfile` clones [Engine-TS](https://github.com/LostCityRS/Engine-TS), [Content](https://github.com/LostCityRS/Content) and [Client-TS](https://github.com/LostCityRS/Client-TS) at the commits in its `*_REF` arguments, applies `patches/<project>/*.patch`, builds the web client and packs the game cache.
- `config/world.json` is the world config baked into the image. Its `engine.revision` must match the pinned revision.
- `docker/entrypoint.sh` starts the container: it applies any new database migrations, then runs the engine.
- `/opt/lostcity/save` holds the only state, `db.sqlite` and `players/`. Mount it from the host.

## Running it

`.github/workflows/image.yml` builds the image and pushes it to `ghcr.io/samjwitt/server` on every change to `main` that touches the image.

On a Debian host with Docker and the Compose plugin, install the systemd service:

```sh
scp install-service.sh docker-compose.yml root@host:/tmp/ && ssh root@host /tmp/install-service.sh
systemctl start lostcity
```

The service keeps its compose file in `/etc/lostcity` and save data in `/srv/lostcity/save`. To update to a newly published image:

```sh
cd /etc/lostcity && docker compose pull && systemctl restart lostcity
```

To build and run locally instead, change the save volume in `docker-compose.yml` to a local folder and run `docker compose up --build`.

Ports: 8888 for the web client, 43594 for the Java client, 8898 for the management page.

## Changing version

1. Point `ENGINE_REF`, `CONTENT_REF` and `WEBCLIENT_REF` in the `Dockerfile` at the head of each repo's branch for that revision (`git ls-remote https://github.com/LostCityRS/Engine-TS refs/heads/<rev>`).
2. Set `engine.revision` in `config/world.json` to the same revision.
3. Check that every patch in `patches/` still applies.

Back up `/srv/lostcity/save` before moving a live world to a new version.

> [!TIP]
> If you're using VS Code (recommended), [we have an extension to install on the marketplace.](https://marketplace.visualstudio.com/items?itemName=2004scape.runescriptlanguage)

## License
This project is licensed under the [MIT License](https://opensource.org/licenses/MIT). See the [LICENSE](LICENSE) file for details.
