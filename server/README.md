# QGIS Server

**Warning**

There are discussions on how to build these images and they are not considered stable.
They are considered as NOT production ready.

## General information

The Docker image is built using *Ubuntu 20.04 (focal), 22.04 (jammy) and 24.04 (noble)* and official QGIS DEBs from <https://qgis.org/>.
It includes *Nginx* and *Xvfb* and can be used as a standalone service (via HTTP TCP port 80) or as *FCGI* backend (via TCP port 9993).

## Requisites

You need **Docker >= 18.04** with `seccomp`. Support for the `statx` syscall, required by Qt 5.10+, may be made necessary in the future. This is generally included in **libseccomp >= 2.3.3**;
a kernel with `statx` support is also required; any kernel newer than 4.11 should be ok. Please check with your vendor.

Known good configurations are:
- Ubuntu 18.04.2+
- CentOS 8
- Fedora 29+

See <https://github.com/qgis/qgis-docker/issues/1> for further details.

Containers are not tested on hosts running OSes other than Linux.

## Services provided

This Docker container exposes HTTP on port `80` via Nginx and a direct FastCGI on port `9993` that can be used directly by an external HTTP proxy (like the provided `docker-compose.yml` does).
A sample Nginx configuration for using it as a *FastCGI* backend is also [provided](conf/nginx-fcgi-sample.conf).

## Available tags

Image name: `qgis/qgis-server`

- **QGIS stable**: `stable` | `stable-ubuntu`
- **QGIS LTR**: `ltr` | `ltr-ubuntu`

Example:

```sh
docker pull qgis/qgis-server:ltr
```

## Quick start with docker-compose

The `docker-compose.yml` at the root of the repository sets up two services:

- **nginx** — reverse proxy exposed on `http://127.0.0.1:8010`
- **qgis-server** — QGIS FastCGI backend reachable internally on port `9993`

### Start the stack

Run the following command from the **root** of the repository:

```sh
docker compose up -d
```

### Directory structure

Before starting, ensure the following directories exist under `server/`:

```
server/
├── conf/          # Nginx and pg_service configuration
├── fonts/         # Custom fonts (mounted into the container)
├── plugins/       # QGIS Server plugins (mounted into the container)
├── svg/           # Custom SVG symbols (mounted into the container)
└── test/
    └── data/
        └── test_project/
            ├── test_project.qgs   # Sample QGIS project
            └── layers/
                └── layer.gpkg
```

The `fonts/`, `plugins/`, and `svg/` directories are created empty on first use and can be populated as needed.

## Accessing QGIS Server

QGIS Server is an **OGC services server** (WMS, WFS, WCS, WMTS). It does not serve a web page at the root URL — accessing `http://127.0.0.1:8010/` returns 404, which is expected.

### URL patterns

| Pattern | Description |
|---|---|
| `/ogc/<project>` | Automatic map rewrite: loads `/io/data/<project>/<project>.qgs` |
| `/ows/` | Direct access, requires an explicit `MAP=` parameter |
| `/wfs3/` | OGC API Features (WFS3) endpoint |

### Example requests

```sh
# WMS GetCapabilities for the test project (via /ogc/)
http://127.0.0.1:8010/ogc/test_project?SERVICE=WMS&REQUEST=GetCapabilities

# WFS GetCapabilities for the test project
http://127.0.0.1:8010/ogc/test_project?SERVICE=WFS&REQUEST=GetCapabilities

# Direct access with explicit map path (via /ows/)
http://127.0.0.1:8010/ows/?SERVICE=WMS&REQUEST=GetCapabilities&MAP=/io/data/my_project/my_project.qgs
```

### Adding your own project

Place your QGIS project under `server/test/data/` following the naming convention:

```
server/test/data/<project-name>/<project-name>.qgs
```

It will then be accessible at:

```
http://127.0.0.1:8010/ogc/<project-name>?SERVICE=WMS&REQUEST=GetCapabilities
```

## Configuration notes

### Nginx FastCGI backend

The Nginx configuration (`conf/qgis-server-nginx.conf`) proxies FastCGI requests to the `qgis-server` container using its **Docker service name** as hostname:

```nginx
fastcgi_pass  qgis-server:9993;
```

> **Note:** Using `localhost` here would fail because nginx and qgis-server run in separate containers. Docker's internal DNS resolves service names across the network defined in `docker-compose.yml`.

### Environment variables

| Variable | Default | Description |
|---|---|---|
| `SKIP_NGINX` | `true` | Disables the embedded Nginx (use the external one from docker-compose) |
| `QGIS_SERVER_PARALLEL_RENDERING` | `true` | Enables parallel rendering |
| `QGIS_SERVER_MAX_THREADS` | `4` | Number of rendering threads |
| `QGIS_SERVER_WMS_MAX_HEIGHT` | `5000` | Maximum pixel height for GetMap responses |
| `QGIS_SERVER_WMS_MAX_WIDTH` | `5000` | Maximum pixel width for GetMap responses |
