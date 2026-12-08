---
doc_type: reference
slug: "/products/docker-capsule/container-requirements"
title: "Docker container runtime requirements"
relates_to:
  - repo: TODO  # needs someone with access to the code repo
    paths:
      - TODO
description: >-
  Make sure your container runs on a Code Capsules Docker Capsule: listen on the network port, bind to 0.0.0.0, start your app, and read the `PORT` variable.
sidebar_label: "Container Requirements"
doc_version: drift
---

# Docker container runtime requirements

Every Docker Capsule must meet these runtime requirements whether built from Git or deployed from an image.

## Requirements

1. **Listen on the network port**

   Your application must listen on the capsule [Network Port](/products/docker-capsule/configure/#network-port) (default `3000`). Published images that ignore `PORT` (for example `nginx` on port `80`) need the capsule **Network Port** set to match the image.

2. **Bind to all interfaces**

   Listen on `0.0.0.0`, not `127.0.0.1` or `localhost`, so the platform can route traffic into the container.

3. **Start on launch**

   The image must define `CMD` or `ENTRYPOINT` that starts your application when the capsule runs.

4. **Read `PORT`**

   Read the `PORT` environment variable when possible so you can change the network port in **Config** without rebuilding. Node.js, Flask, and Gunicorn examples appear in this guide's history on the repository; bind with `$PORT` or `process.env.PORT` / `os.environ["PORT"]`.

5. **If you need durable files, bind a Storage Capsule**

   Files inside the container are ephemeral. Bind a [Storage Capsule](/products/storage-capsule/deploy/).

6. **Use `PERSISTENT_STORAGE_DIR`**

   Write durable files to the path in `PERSISTENT_STORAGE_DIR`.

### The capsule URL does not respond

Confirm the app binds to `0.0.0.0` and the **Network Port** matches the port the process listens on. Check [Logs](/products/docker-capsule/logs/).

## Related

- [Deploy from Git](/products/docker-capsule/git/deploy). Build from a Dockerfile.
- [Deploy from image](/products/docker-capsule/image/deploy). Use a public image.
