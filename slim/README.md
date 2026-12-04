# odoo-docker

Images are available with and without bundled Odoo.

## Build

Target `byoo` to build the slim image without bundled Odoo. Use `install` and build argument `ODOO_COMMIT` to build the image with bundled Odoo.

```bash
ODOO_COMMIT=<commit_sha>
docker build --target install --build-arg ODOO_COMMIT=$ODOO_COMMIT -f slim/Dockerfile-18.0 -t ghcr.io/onesteinbv/odoo-docker:18.0-slim-local-$ODOO_COMMIT .
```

## Usage

```dockerfile
ARG ODOO_VERSION=18.0
FROM ghcr.io/onesteinbv/odoo-docker:${ODOO_VERSION}-slim

COPY ./odoo /odoo/src/odoo
COPY ./custom /odoo/src/custom
COPY ./scripts /odoo/scripts
ENV ADDONS_PATH=/odoo/src/custom,/odoo/src/odoo/addons,/odoo/src/odoo/odoo/addons

RUN pip install --no-cache-dir \
      -r /odoo/src/odoo/requirements.txt \
      -r /odoo/src/custom/requirements.txt \
  && pip install --no-cache-dir -e /odoo/src/odoo
```

## Scripts

The entrypoint checks for the presence of a script, but they are optional.

- `/odoo/scripts/pre.sh`: Runs before updating the Odoo database
- `/odoo/scripts/post.sh`: Runs after updating / installing the Odoo database

## Variables

### `$MODE` parameter

- `Install` - installs modules in `MODULES`, runs `post.sh` (if present), then quits the container. This can be done in an empty database or when it doesn't exist yet.
- `Update` - runs `pre.sh` (if present), updates installed modules, runs `post.sh` (if present), then quits the container. Checks if the database exists.
- `Run` - does no updating, simply runs Odoo.
- `InstallAndRun` - installs modules (if needed), runs `pre.sh` (if present), updates, runs `post.sh` (if present), then runs Odoo. This is the **default** mode.

The `Install` mode does not run `pre.sh` because no update step is executed.

### Database environment

The entrypoint exports `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, and `DB_NAME` to the matching `PG*` variables so tools like `psql` can be used directly.

### Odoo configuration

See `dockerize/<version>/odoo.cfg.tmpl` for available configuration options. You can set these as environment variables, and they will be substituted into the config file when it's generated. For example, setting `ADMIN_PASSWD` will set the `admin_passwd` option in the config file.
