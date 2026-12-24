# V-ChatCut VOS package

This directory contains the VOS application definition for `com.ictrek.v-chatcut`.

The frontend has two architecture images: AMD64 and ARM64. Backend images are profile-specific:

- `amd-with-cuda`
- `amd-without-cuda`
- `arm-with-cuda`
- `arm-without-cuda`
- `l4t`
- `thor-spark`

The manifest requires exactly one profile. Profile caps select the CPU
architecture, require `software: cuda` for NVIDIA runtime profiles, distinguish
generic ARM64 from `l4t` and `thor-spark` through `device-type`, and retain the
non-CUDA profiles as architecture-only CPU fallbacks. Target hosts publish these
values in `/etc/vos/caps/*.yaml`; VOS disables incompatible profiles before
installation.

Source templates live in `src/`. Generated package output belongs in `dist/` and must not be committed.
The VOS icon is `src/icon.png`, a 256×256 8-bit RGBA PNG with transparent
corners. `package.sh` stages it at the root of `app.tar.gz` and validates its
PNG dimensions and color type before producing the pull package.

## UI language

The interface follows the VOS platform language through the `vos_platform`
bridge: `getState()` aligns the first frame and the `locale-change` broadcast
switches it live. A language picked from V-ChatCut's own top-bar toggle is saved
per VOS user and takes precedence over later platform changes. Outside VOS the
browser language is the default.

`routers.yml` declares a single top-level `page` (`id: v-chatcut`) with
`entry-point: true`. VOS shows V-ChatCut through the application drawer and no
longer creates an extra grouped subpage in the sidebar.

## VOS identity and data isolation

The package uses the OIDC Fastpath declared in `manifest.yml`. The backend
verifies the application token through VOS `/v1000/oauth2/userinfo`, creates an
HttpOnly session, and derives an opaque directory from the immutable `sub`:

```text
/data/users/<subject-hash>/
├── project-store-v1.sqlite3 (or project-store-v1/)
├── media/uploads/
├── generation-operations-v1.json
├── settings.env
└── identity.json
```

Browser localStorage, sessionStorage, and IndexedDB use the same partition.
WebDAV/Immich credentials, xAI sessions, MCP tokens, mobile uploads, projects,
media, exports, and generation jobs are not shared between VOS users.
VOS owns the application storage mapping, so the Settings panel hides local
project/media directory changes for authenticated VOS users.

Shared legacy data is not exposed automatically. A VOS administrator may call
`POST /api/auth/claim-legacy-data` once; it refuses a non-empty target and
returns `restartRequired: true` after moving known legacy entries.

## VOS media sources

The backend mounts `${VOS_APP_EXPOSED_PATH}` read-only at `/exposed`. Because
this is an application-wide view, multi-user mode keeps it unavailable by
default. Set `OPENCHATCUT_VOS_SHARED_EXPOSED_ENABLED=true` only for a public
library that every V-ChatCut user may browse. VOS owns the Samba mount and
authorization; V-ChatCut does not store SMB credentials.

Deployment may provide endpoint defaults. Each authenticated user configures
their own WebDAV credentials and optional Immich API key in V-ChatCut Settings.
The same-VOS AI Album route first tries the current user's OIDC token and falls
back to the user's API key when the target Immich API returns 401:

- `OPENCHATCUT_WEBDAV_URL`, `OPENCHATCUT_WEBDAV_USERNAME`, `OPENCHATCUT_WEBDAV_PASSWORD`
- `OPENCHATCUT_IMMICH_URL`, `OPENCHATCUT_IMMICH_API_KEY`

All selected remote media is streamed into the user's private
`/data/users/<subject-hash>/media/uploads`
directory before editing. `.ccproj` exports include referenced uploaded media,
with the existing 512 MiB per-media package limit.

## Release flow

Build images on the matching build host with an explicit Feishu sheet:

```bash
./vos_docker/build_image.sh --sheet AMD_with_cuda
./vos_docker/build_image.sh --sheet ARM_with_cuda
./vos_docker/build_image.sh --sheet l4t
```

The build script pushes `v-chatcut-frontend` and `v-chatcut-backend` images to
SWR, then records their standard date tags in Feishu. Frontend tags are shared
per CPU architecture; backend tags remain profile-specific.

After all six backend records and both frontend records exist, commit the code
and run:

```bash
./ictrek.app/scripts/update_version.sh patch
```

The version script pushes only the `vos-v-chatcut-vX.Y.Z` trigger tag. GitHub
Actions reads the image records from Feishu, builds `v_chatcut_X.Y.Z_pull.tar`,
creates the public `vX.Y.Z` release, and publishes the package to VOS App Store.

## V-Scheduler migration

VOS model traffic now uses `http://v-scheduler:8080`. Settings automatically load the current VOS user's visible models from `/api/v1/models` and filter by declared `endpoints`; Refresh reloads the list without replacing saved choices. Explicit endpoints take precedence; native models with empty endpoint lists use the gateway's declared-capability mapping. Fully untyped models (cloud model-API passthrough) follow the gateway chat fallback and are offered only for chat, except models declared as embedding; untyped models never appear in image, video, voice, transcription or music lists. Upstream addresses and credentials remain managed by V-Scheduler.

Existing model/voice selections, preferred providers, projects and user directories are preserved. Persisted `vrouter`, `LLM_VROUTER_*` and `V_ROUTER_*` identifiers remain a compatibility storage format, not a connection to the retired service. Unavailable saved models are retained for explicit reselection; rollback requires no configuration rewrite.

## VOS offline startup / 离线启动

离线启动需要本机已缓存所选平台的镜像，且原存储已挂载并可写。应用会自动重建临时运行目录。请保留数据中的隐藏文件 .vos-volume-id。若日志出现 VOS storage not ready，请恢复原存储和标记后重新启用应用。离线时依赖外网的功能仍需联网。API、端口和认证方式保持不变。 首次启动中断后，若数据目录里只有空的 .vos-volume-id，且独立校验文件尚未生成，应用会在下次启动时自动恢复。若已有其他数据或校验文件不匹配，请保留现场并核对原存储卷，切勿删除标记。

Offline startup requires cached images for the selected platform and the original writable storage. The app recreates its temporary runtime directory. Keep the hidden .vos-volume-id file with the data. If the log shows VOS storage not ready, restore the original mount and marker before enabling the app again. Online features still require connectivity. APIs, ports and authentication are unchanged. If the first start left only an empty .vos-volume-id in the data directory and no separate verification file, the app recovers on the next start. If other data accompanies an empty marker or the files disagree, check the original volume and keep both files intact.

## Store publication via Console

After the GitHub release, the separate `appstore` job uses V-Scheduler's pinned publisher. Restrict the `vos-appstore` environment to the trusted release branch and this app's trigger tags. Set the direct asset manager origin `VOS_APPSTORE_URL` (scheme, host and port only) and the Console login `VOS_CONSOLE_USERNAME` and `VOS_CONSOLE_PASSWORD` in that environment.

The job verifies the GitHub digest and manifest ID `com.ictrek.v-chatcut`, publishes to `apps-prod` on `stable` via OIDC, then checks the version and downloaded bytes. If publication fails, check the store before retrying only the failed job. Existing versions are never overwritten.

## Immediate VOS publication

The release workflow submits the release digest to the central publisher and waits for the stable download to match the packaged bytes. Check the appstore job for the delivery link. If it fails, retry the failed job for the same release. Developers need no local dispatch credentials or central repository access.
