# Marguements App Store

A personal [Umbrel community app store](https://github.com/getumbrel/umbrel-community-app-store) for apps that aren't in the official Umbrel App Store.

## Install the store on Umbrel

1. Open **App Store**, click the **⋯** menu in the top right, and choose **Community App Stores**.
2. Paste `https://github.com/Marguements/Umbrel-App-Collection` and click **Add**.
3. Apps appear under **Marguements App Store**.

## Apps

| App | Port | Notes |
|---|---|---|
| [Finlynq](marg-finlynq) | 3010 | Personal finance with a built-in MCP server. Register at `/cloud`. |
| [BookOrbit](marg-bookorbit) | 3020 | Ebook, audiobook and comic library and reader. The setup token is the password Umbrel shows. Books go in Home > Books. |
| [Firefly III MCP](marg-firefly-mcp) | 3040 | MCP server for the official Firefly III app, so Claude can use your finances. Needs a Firefly personal access token saved to `data/firefly-token`, plus public HTTPS (e.g. Cloudflare Tunnel). Sign in with the password Umbrel shows. |
| [Groundwork](marg-groundwork) | 3050 | Self-hosted GTD with an Android app and habit coaching. Development build. |
| [Minecraft Bedrock Server](marg-minecraft-bedrock) | 3060 (info page), UDP 19132 (game) | Bedrock Dedicated Server behind WaterdogPE for playit.gg NetherNet tunnels. Put the NXS token in the `NXS_TOKEN` app setting; never commit it. |
| [playit.gg Agent](marg-playit) | 3070 (info page) | playit.gg tunnel agent on host networking. Put the agent secret in the `SECRET_KEY` app setting or `data/secret`; never commit it. |
| [GitHub Actions Runner](marg-github-runner) | 3090 (info page) | Self-hosted runner for one repository. Set `REPO_URL` and `ACCESS_TOKEN` in the app settings; never commit them. |

## Adding an app

Each app is a folder named `marg-<app>` (every app ID must start with the store ID `marg`) and contains:

- **`umbrel-app.yml`:** the store listing. Set `id` to the folder name, set `version` to the upstream version, and pick a free host `port` that's unique across all Umbrel apps. Use `path` if the UI doesn't live at `/`.
- **`docker-compose.yml`:** the upstream compose file, adapted:
  - Add an `app_proxy` service with `APP_HOST: marg-<app>_<service>_1` and `APP_PORT: <container port>`. Don't publish `ports:` for the web UI; the proxy handles that.
  - Set `PROXY_AUTH_ADD: "false"` if the app has its own login or needs API/OAuth clients to reach it. Otherwise, use `PROXY_AUTH_WHITELIST` for API paths.
  - Put persistent data under `${APP_DATA_DIR}/data/...`.
  - Refer to other containers by `marg-<app>_<service>_1`.
  - Pin images as `image:tag@sha256:digest`.
- **`exports.sh`** (optional): for secrets. Never commit secrets, because this repo is public. Derive per-install values from the Umbrel seed instead:
  ```sh
  export APP_MYAPP_SECRET=$(derive_entropy "env-${app_entropy_identifier}-SECRET")
  ```
  Then reference `${APP_MYAPP_SECRET}` in the compose file.

Useful variables: `${APP_DATA_DIR}`, `${DEVICE_DOMAIN_NAME}` (for example `umbrel.local`), `${APP_SEED}`.

### Updating an app

Bump `version` and `releaseNotes` in `umbrel-app.yml` and update the image tag and digest in `docker-compose.yml`. Umbrel then shows an update for the app.

### Custom images

Some apps extend an upstream image. Their Dockerfiles live in `images/<name>/` (outside the app folders, so Umbrel doesn't copy them), and a workflow in `.github/workflows/` builds each one for `linux/amd64` and pushes it to `ghcr.io/marguements/<image>` with a `sha-<commit>` tag. The workflow summary prints the `tag@digest` to pin in the app's `docker-compose.yml`.

- `images/github-runner` → `ghcr.io/marguements/umbrel-github-runner`, used by the GitHub Actions Runner. It adds the X11/OpenGL libraries Blender's `bpy` needs. To move to a newer upstream runner, update its `FROM` digest, push, then pin the new image and bump the app version.
