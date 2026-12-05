# Static Assets Manager Plugin for Jellyfin

![Static Assets Manager](logo.jpg)

This plugin allows uploading and host static assets (images, videos, CSS, JS)
within your Jellyfin server.

## Installation

In Jellyfin, open Dashboard → Plugins → Repositories, add this repository,
then install "Static Assets Manager" from the catalog:

```
https://raw.githubusercontent.com/cleverdevil/jelly-static-assets/main/manifest.json
```

Version 0.0.2.0 is for Jellyfin 12; Jellyfin 10.x servers get 0.0.1.0.

## Build Instructions

1. Run the build script:
   ```
   ./build.sh
   ```
2. The built plugin package will be in the `dist` directory

## Credits

Logo by [@binarygeek119](https://github.com/binarygeek119) (#2).
