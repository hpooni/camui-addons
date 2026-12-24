# Home Cameras - add-on distribution

This repository is the **Home Assistant add-on store entry** for Home Cameras
(`camui`), a camera wall, seven-day moments feed and clip sharing in front of a
Frigate NVR.

It deliberately contains **no application source**. Installing this add-on pulls a
prebuilt, multi-arch image from GitHub Container Registry:

- `ghcr.io/hpooni/camui-addon-amd64`
- `ghcr.io/hpooni/camui-addon-aarch64`

## Install

1. Settings -> Add-ons -> **Add-on store**
2. Top-right menu -> **Repositories**
3. Add `https://github.com/hpooni/camui-addons`
4. Install **Home Cameras**, then set:
   - `frigate_url` - `http://<your-frigate-host>:8971` (the UI/auth port)
   - `frigate_username` / `frigate_password`
   - `secure_url` (optional) - the URL the add-on is reached at, used for share links

No token, account or registry login is needed: the images are public.

The add-on also writes `camui-embed.js` into `config/www/` on start, which enables
the `custom:camui-embed` dashboard card.
