# QGIS Docker Images

This repository automates the build of QGIS desktop and QGIS server Docker images. The respective docs are located here:

- [QGIS Server](./server/README.md)
- [QGIS Desktop](./desktop/README.md)

**Warning**:

There are discussions on how to build these images and they are not considered stable.
They are considered as NOT production ready.

## Quick start

```sh
docker compose up -d
```

QGIS Server will be available at `http://127.0.0.1:8010`.

Test with the bundled sample project:

```sh
http://127.0.0.1:8010/ogc/test_project?SERVICE=WMS&REQUEST=GetCapabilities
```

See [server/README.md](./server/README.md) for full usage instructions.
