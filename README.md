# Frigate deployment patches

Local patches applied to a Frigate `0.18.0` deployment on top of upstream tag
`v0.18.0` (commit `77a66e75c61862b048a07c1295877f4b31343504`). Only patched
files from the deployment are stored here; Frigate configuration, credentials,
camera streams, and databases are intentionally excluded.

## Layout

- `patches/` mirrors `/opt/frigate/patches/` on the Frigate host.
- `upstream-diffs/` contains readable unified diffs for the Python patches
  against upstream `v0.18.0`.
- `manifest.sha256` records checksums for the deployed patched files.

## Patches

### `media.py`

Upstream `vod_ts` defaults `force_discontinuity` to `False`. This deployment
sets the default to `True` so HLS VOD playback treats recording segment
boundaries as discontinuities and recovers seek/playback across them.

Diff: `upstream-diffs/v0.18.0-media.py.diff`

### `previewfix/preview.py`, `previewfix/output.py` and `previewfix/dispatcher.py`

Fixes preview clips for intermittent/event-only cameras whose streams are
offline at hour boundaries:

- Preview segments are finalized at the exact UTC hour boundary instead of
  being extended to the first frame after the boundary.
- Open preview segments are finalized by the output loop when the hour rolls
  over even if no new frames arrive.
- Queued frames from a finalized hour are skipped by the preview recorder.
- If two previews share a camera and end time, the dispatcher keeps the
  longer clip so the duplicate ID cannot stop recording and preview updates.
- New segments reset their hour boundary from their first frame.
- `FFMpegConverter` supports an explicit end timestamp and optional last-frame
  cleanup.

Diffs: `upstream-diffs/v0.18.0-preview.py.diff`,
`upstream-diffs/v0.18.0-output.py.diff`,
`upstream-diffs/v0.18.0-dispatcher.py.diff`

### `previewfix/ScrubbablePreview-D7a3fnXP.js` and `previewfix/Events-DeEd46_I.js`

Built Frigate web assets patched to select preview clips that overlap the
requested hour, preferring the clip containing the selected timestamp. This
allows `/review` to display already-generated clips whose timestamps cross an
hour boundary.

## Deployment mounts

The Frigate Docker Compose deployment bind-mounts these files read-only:

```yaml
volumes:
  - /opt/frigate/config:/config
  - /opt/frigate/media:/media
  - /opt/frigate/patches/media.py:/opt/frigate/frigate/api/media.py:ro
  - /opt/frigate/patches/previewfix/preview.py:/opt/frigate/frigate/output/preview.py:ro
  - /opt/frigate/patches/previewfix/output.py:/opt/frigate/frigate/output/output.py:ro
  - /opt/frigate/patches/previewfix/dispatcher.py:/opt/frigate/frigate/comms/dispatcher.py:ro
  - /opt/frigate/patches/previewfix/ScrubbablePreview-D7a3fnXP.js:/opt/frigate/web/assets/ScrubbablePreview-D7a3fnXP.js:ro
  - /opt/frigate/patches/previewfix/Events-DeEd46_I.js:/opt/frigate/web/assets/Events-DeEd46_I.js:ro
```

After updating mounted files, recreate the container (for example with
`docker compose up -d --force-recreate`) so Python modules and web assets are
loaded from the patched paths.

## Updating Frigate

The web asset filenames are content-hashed by Frigate's build. After an image
upgrade, verify upstream source changes against `upstream-diffs/`, re-apply the
Python changes, and regenerate the JS asset patches against the new container
image. Update the target version and `manifest.sha256` with any refresh.
