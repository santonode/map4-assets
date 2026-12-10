# map4-assets

Public static assets for Map4 (https://www.map4.net).

## National Map daily live-counts banner

| Path | URL |
| --- | --- |
| stable (overwritten daily) | https://raw.githubusercontent.com/santonode/map4-assets/main/banner/national-map-live-banner.png |
| dated | https://raw.githubusercontent.com/santonode/map4-assets/main/banner/national-map-live-YYYY-MM-DD-banner.png |

- `staging/*.b64`: base64 text of the banner, committed from the Map4 box with the GitHub connector (which can only commit text).
- `banner/*.png`: real PNG files, decoded from `staging/` by `.github/workflows/decode-banner.yml`.
- Local tooling: `/workspace/blog/national-map-4320/push_banner.py` (see README.md there).
