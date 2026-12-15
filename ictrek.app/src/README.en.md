# V-ChatCut

Keep app storage when upgrading and explicitly select the matching canonical Profile. `amd-with-cuda` → `amd-cuda`, `amd-without-cuda` → `amd-cpu`, `arm-with-cuda` → `arm-cuda`, `arm-without-cuda` → `arm-cpu`, `l4t` → `jetson-orin`, `thor-spark` → `jetson-thor`. On a device that reports DGX Spark, select `dgx-spark` for the old `thor-spark`. Provide the new `profiles` explicitly for API upgrades. Select the matching old Profile on rollback. Application APIs stay the same.

In VOS, open **Application Management → App Drawer → V-ChatCut → API documentation**.

After installation, open the app from **V-ChatCut** in the VOS top-level navigation.

V-ChatCut is a local-first, agent-native multitrack video editor with media management, captions, motion graphics, intelligent analysis, media generation, and video export.

## Profiles

Installation requires exactly one profile. VOS checks `arch`, `software: cuda`, and `device-type` from the host's `/etc/vos/caps/*.yaml`; generic ARM64 hosts use `device-type: generic`, L4T hosts use `l4t` or `jetson`, and Thor / Spark hosts use `thor-spark` or `thor`. Incompatible profiles are disabled in the installer. Non-CUDA profiles remain CPU fallbacks and therefore require only the matching CPU architecture.

- `amd-with-cuda`: AMD64 NVIDIA CUDA with NVENC and GPU rendering, falling back to software encoding when unavailable.
- `amd-without-cuda`: AMD64 CPU with software rendering and libx264.
- `arm-with-cuda`: Generic ARM64 NVIDIA CUDA with hardware encoder probing.
- `arm-without-cuda`: ARM64 CPU with software rendering and libx264.
- `l4t`: Jetson / L4T with NVIDIA runtime and hardware encoder probing.
- `thor-spark`: NVIDIA Thor / Spark with NVIDIA runtime and hardware encoder probing.

Only AMD64 and ARM64 frontend images are built. Every ARM64 backend profile reuses the ARM64 frontend image.

Agent, vision, image, video, voice, and transcription features can use the current VOS account's V-Scheduler models. Video settings list only models that declare `videos/generations`; upstream credentials and model configuration remain managed by V-Scheduler.

## Data

V-ChatCut authenticates the current user through the VOS OIDC Fastpath and uses the immutable OIDC `sub` claim to partition projects, uploaded media, settings, generation jobs, export state, localStorage, sessionStorage, and IndexedDB under `data/users/<subject-hash>/`.

VOS owns the project and media directory mapping, so authenticated VOS users do not see local path changes in Settings.

Legacy data at the shared `data/` root is not exposed automatically. A VOS administrator can explicitly call `POST /api/auth/claim-legacy-data` to claim it once; the operation refuses a non-empty target and requires an app restart.

### Importing media

- **Computer and phone**: upload from the browser or use the temporary phone upload channel.
- **VOS storage / Samba**: the exposed view is application-wide and is disabled by default in multi-user mode. Enable “Shared VOS Exposed Directory” only for a public library available to every V-ChatCut user.
- **WebDAV**: deployment may provide an endpoint default; every VOS user saves their own account and password in Settings → Assets & Transcription → Remote media → WebDAV, then uses Test Connection to verify that the root is reachable.
- **AI Album**: inside the same VOS, V-ChatCut first tries the current user's OIDC token for `com.ictrek.ai-album`; if the AI Album API returns 401, or for standalone Immich, each VOS user saves their own API key in Settings → Assets & Transcription → Remote media → AI Album, then uses Test Connection to verify authentication.

External media can be previewed in the import dialog. Clicking Import copies it only into the My Media pool and does not place clips on the current timeline automatically; drag it from the pool or use pool actions when it is ready for editing. Selected external media is copied into V-ChatCut's private `/media/uploads/` area. Existing projects therefore remain usable after a directory grant is revoked or a remote service goes offline, at the cost of additional application storage.

### Project packages

The project dashboard exports and imports `.ccproj` packages containing editable project data and referenced uploaded media. Media imported from an external source is included after it has entered V-ChatCut. The current per-media package limit is 512 MiB; missing, empty, or oversized items are reported after export.

## Performance

CUDA profiles prefer NVIDIA NVENC. When the encoder or driver is unavailable, V-ChatCut falls back to libx264 so the job can still complete at a lower speed.

## V-Scheduler migration

VOS model traffic now uses `http://v-scheduler:8080`. Settings automatically load the current VOS user's visible models from `/api/v1/models` and filter by declared `endpoints`; Refresh reloads the list without replacing saved choices. Explicit endpoints take precedence; native models with empty endpoint lists use the gateway's declared-capability mapping. Fully untyped models (cloud model-API passthrough) follow the gateway chat fallback and are offered only for chat, except models declared as embedding; untyped models never appear in image, video, voice, transcription or music lists. Upstream addresses and credentials remain managed by V-Scheduler.

Existing model/voice selections, preferred providers, projects and user directories are preserved. Persisted `vrouter`, `LLM_VROUTER_*` and `V_ROUTER_*` identifiers remain a compatibility storage format, not a connection to the retired service. Unavailable saved models are retained for explicit reselection; rollback requires no configuration rewrite.

## Offline startup and storage

Offline startup requires cached images for the selected platform and the original writable storage. The app recreates its temporary runtime directory. Keep the hidden .vos-volume-id file with the data. If the log shows VOS storage not ready, restore the original mount and marker before enabling the app again. Online features still require connectivity. APIs, ports and authentication are unchanged. If the first start left only an empty .vos-volume-id in the data directory and no separate verification file, the app recovers on the next start. If other data accompanies an empty marker or the files disagree, check the original volume and keep both files intact.
