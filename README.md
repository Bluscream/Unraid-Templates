# Unraid-Templates

Unraid Docker templates. Fork of
[cajuncoding/Unraid-Templates](https://github.com/cajuncoding/Unraid-Templates).

### Templates

- **OpenRGB** (`openrgb-gui-unraid.xml`): OpenRGB 1.x with a browser GUI (port 5800), VNC
  (5900) and the OpenRGB SDK server (6742). Unprivileged by default; appdata
  `/mnt/user/appdata/openrgb`; device passthrough (`/dev/i2c-*`, `/dev/bus/usb`,
  `/dev/hidraw*`) documented in the template.
  - Source: [Bluscream/OpenRGB-GUI-Unraid](https://github.com/Bluscream/OpenRGB-GUI-Unraid)
  - Image: `ghcr.io/bluscream/openrgb-gui-unraid` (not published yet; build it locally with
    `./build.sh` and set the template's Repository to the local tag until then)

Install: Docker → Add Container → Template URL
`https://raw.githubusercontent.com/Bluscream/Unraid-Templates/main/openrgb-gui-unraid.xml`,
or copy the file to `/boot/config/plugins/dockerMan/templates-user/my-OpenRGB.xml`.
