---
name: openverse
description: Find openly licensed images and audio for videos and designs with Openverse, the WordPress-run search engine over 800M+ Creative Commons and public-domain works. Use to source B-roll stills, background music, and sound effects that are free to reuse, with per-item license checks and correct attribution.
---

# Openverse

- Openverse is a search engine for openly licensed media — hundreds of millions of images and audio tracks aggregated from sources like Flickr, Wikimedia Commons, Freesound, and Jamendo. It is live at https://openverse.org with a public API at `https://api.openverse.org/v1/`. The monorepo (WordPress/openverse) is the service's own code, not a library to install; a sparse reference clone is kept at `~/workspace/motion-stack/repos/WordPress_openverse`.

- No API key is needed for anonymous use, but anonymous rate limits are low (about 20 requests/minute and 200/day). For heavier use, register an application via the API's OAuth2 registration endpoint to get higher limits.

- License discipline is the whole point of this skill: Openverse indexes licenses but does not verify them. Check every item's own license on its source page before publishing, exactly as the sharing group's note warned, and keep the attribution with the asset.

## Search from the command line

```bash
# Images: search, filter to CC0 + public domain mark only, JSON output
curl -s "https://api.openverse.org/v1/images/?q=river+sunset&license=cc0,pdm&page_size=10" | jq '.results[] | {title, creator, license, url, foreign_landing_url}'

# Audio: music and sound effects
curl -s "https://api.openverse.org/v1/audio/?q=rain+ambience&page_size=10" | jq '.results[] | {title, creator, license, url, duration}'
```

- Key parameters: `q` (query), `license` (comma list such as `cc0`, `pdm`, `by`, `by-sa`, `by-nc`), `license_type=commercial` or `modification` for intent-based filtering, `filter_dead=false` to include results whose links were not re-verified, `page`/`page_size` for paging, and media-specific filters such as `categories` or `size` for images and `duration` ranges for audio.

- For the safest reuse, prefer `cc0` and `pdm` results; `by` requires visible credit, `by-sa` adds share-alike duties, and `by-nc` forbids commercial use — match the license to the project before downloading, not after.

## Download and attribute

- Download the file from the result's `url`, then open `foreign_landing_url` (the source page) and re-confirm the license there; save a small `CREDITS.txt` next to the asset recording title, creator, license, license URL, and source page.

- Generate attribution text in the standard form: "Title" by Creator, licensed under CC BY 4.0 (link the license deed and the source). The Openverse website offers one-click attribution text per result — reuse its wording.

- Keep downloaded assets in the project folder with their credits file, so an exported video's description or end card can be assembled from `CREDITS.txt` later with the `ffmpeg` skill.

## Verify the result

- Confirm the downloaded file opens (image dimensions or audio duration via `ffprobe`) and is actually the work the metadata described; aggregator thumbnails occasionally mismatch.

- Re-check that no chosen asset carries `by-nc` or `by-nd` terms when the project is commercial or will be modified (cropped, color-graded, remixed).

## Websites

- [Openverse](https://openverse.org) — the search site for images and audio.

- [Openverse API documentation](https://api.openverse.org/v1/) — endpoints, parameters, rate limits, and registration for higher quotas.

- [Openverse on GitHub](https://github.com/WordPress/openverse) — the service's monorepo, for issue reports and API behavior questions.
