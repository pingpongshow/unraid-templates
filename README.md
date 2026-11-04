# Unraid templates for Marquee

[Marquee](https://github.com/pingpongshow/marquee) is a self-hosted media server for movies, TV, anime, music and live TV, with apps for the web, iPhone, iPad, Apple TV, Android and Android TV.

| Template | What it is |
|---|---|
| `marquee.xml` | The Marquee server (web app and API on port 32500) |
| `marquee-soundprint.xml` | Optional music analysis for radios, "sounds like", Muse and mixes (GPU or CPU) |

Images: `ghcr.io/pingpongshow/marquee` and `ghcr.io/pingpongshow/marquee-soundprint`, published with each [Marquee release](https://github.com/pingpongshow/marquee/releases).

## Install
1. **Docker** tab → **Docker Settings**: add this repository to *Template repositories*:
   `https://github.com/pingpongshow/unraid-templates`
2. **Docker** tab → **Add Container** → choose **Marquee** in the template list.
3. Set your **Video** and **Music** folders (and **Config**, if you don't want the default in appdata), then **Apply**.
4. For music analysis, add **Marquee-Soundprint** the same way, with the same **Music** folder.
5. Open the WebUI (`http://<server>:32500`), create the admin account, add your libraries and enter a free TMDB API key under **Settings → Metadata**.

**GPU:** for NVIDIA transcoding and analysis, install the *Nvidia Driver* plugin and keep `--runtime=nvidia` in Extra Parameters. Without an NVIDIA GPU, remove it. For Intel Quick Sync, add `--device=/dev/dri` to Extra Parameters, together with `--group-add=` and the id from `stat -c %g /dev/dri/renderD128`.

**Updates:** Unraid shows "update available" when a new Marquee release is published.

## Support
Questions and problems: [GitHub issues](https://github.com/pingpongshow/marquee/issues).
