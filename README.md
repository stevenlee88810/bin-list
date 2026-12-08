# bin-list

Public firmware binaries for the LilyGO T-2CAN device app. The source repository
is private; this one exists so the app can list and download images with **no
authentication**, over a plain raw URL.

## For the app

Fetch the manifest, filter by the board's `board_id` from `/api/status`, then
download the `ota` asset:

```
GET https://raw.githubusercontent.com/stevenlee88810/bin-list/main/firmware.json
```

Each entry carries `sha256` and `size` — verify both before uploading.

| field | meaning |
|---|---|
| `ota` | the app-only image for `POST /update` |
| `full` | whole-flash image for first-time / recovery USB flashing |

## Layout

- `firmware.json` — the manifest the app reads
- `lilygo-t2can_ota_<version>.bin` — app-only images
- `lilygo-t2can_full_<version>.bin` — whole-flash images
- `SHA256SUMS.txt` — checksums of every binary

## Adding a version

Copy the `_ota_` and `_full_` images from the source release, regenerate
`SHA256SUMS.txt`, and prepend a new entry to `firmware.json`. Keep the oldest
entry too — it is the recovery path when a new build turns out bad.
