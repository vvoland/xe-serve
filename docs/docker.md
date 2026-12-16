# Run xe-serve with Docker

Use Docker Engine with BuildKit and Docker Compose v2.22 or newer on an x86-64 Linux host.
The host still needs working Intel Arc kernel drivers and firmware (an accessible `/dev/dri/renderD*` device).
The image includes the Level Zero userspace driver and kernel binaries; you do not need oneAPI or Python on the host.

## Configure and start

1. Copy the example to `.env` if you don't already have one.

   ```fish
   test -e .env || install -m 600 .env.example .env
   ```

   Run the commands in [`.env.example`](../.env.example) as your regular user, without `sudo`.
   In `.env`, set `RUN_UID` and `RUN_GID` to your numeric user and group IDs, then set `RENDER_NODE` and `RENDER_GID` to the path and group ID of the same GPU.
2. Download a supported checkpoint using the [Quick Start instructions](../README.md#quick-start).
   Compose expects a model directory, not an individual weights file.
   For Qwen4, put the required PLE table (such as `ngram_int8_row128.bin`) inside the checkpoint directory so xe-serve finds it automatically.
3. Edit `.env` with your model settings.
   Set `MODEL_DIR` to the absolute path of the checkpoint directory and choose `MAX_SEQ` for the model and VRAM using the [GPU fit guide](QUANTIZATION-TIERS.md).
4. Build the image, check GPU enumeration, and start the server.

   ```fish
   docker compose build xe-serve
   docker compose run --rm xe-serve --list-devices
   docker compose up -d xe-serve
   docker compose logs -f xe-serve
   ```

5. Once the model has loaded, check readiness and the model listing in another terminal.

   ```fish
   curl -fsS http://127.0.0.1:8000/health
   curl -fsS http://127.0.0.1:8000/v1/models
   ```

The API is published on `127.0.0.1:8000` by default; `PORT` changes the host port only.
Keep `HOST` local unless you intend to expose the server.
Set `XE_API_KEY` to a nonempty key to require API authentication, and send `Authorization: Bearer <key>` to `/v1/models` and other authenticated routes.
The `/health` endpoint stays unauthenticated.

Compose runs with a read-only container filesystem and disables the automatic update check.
Set `SERVER_ARGS` in `.env` to append server flags; no separate Compose file is needed.
For example, to serve a text-only Qwen4 checkpoint and limit request bodies to 8 MiB:

```dotenv
SERVER_ARGS='--served-model-name Qwen4-35B-A3B --no-vision --max-body-mb 8'
```

Use container paths for any files referenced by server flags.
If the Docker daemon cannot grant unlimited memlock, set `MEMLOCK` to an allowed limit in bytes or to `0` to disable locking.

Stop and remove the container with `docker compose down`; it does not modify the model directory.

## Rebuild while developing

```fish
docker compose up --build --watch xe-serve
```

Watch rebuilds the image and reloads the model when image inputs change; in-memory state is lost.
Restart the command after changing `.env`, `compose.yaml`, or `.dockerignore`.
Local Compose builds compile kernels from source with `ocloc`; GHCR release builds can use a checksum-verified kernel pack.
The build stages share BuildKit APT caches for downloaded packages and indexes.
BuildKit reuses the compiled kernels across server code edits while the cache is available and the kernel inputs and toolchain stay unchanged.
Changes to `kernels/*.cl` or `kernels/build_all.sh` rerun compilation without reinstalling the compiler.
The build enforces the same zero-spill checks as the native build and fails if the graphics compiler cannot meet them.
