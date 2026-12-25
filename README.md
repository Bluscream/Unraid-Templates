# Unraid-Templates

Unraid Docker templates. Fork of
[cajuncoding/Unraid-Templates](https://github.com/cajuncoding/Unraid-Templates).

### Templates

- **OpenRGB** (`openrgb-gui-unraid.xml`): OpenRGB 1.x with a browser GUI (HTTPS with login on
  port 5800) and the OpenRGB SDK server (6742); VNC off. Unprivileged by default, restart
  `unless-stopped`, appdata `/mnt/user/appdata/openrgb`; device passthrough (`/dev/i2c-*`,
  `/dev/bus/usb`, `/dev/hidraw*`) documented in the template. Set the WEB LOGIN PASSWORD before
  the first start.
  - Source: [Bluscream/OpenRGB-GUI-Unraid](https://github.com/Bluscream/OpenRGB-GUI-Unraid)
  - Image: `bluscream1/openrgb-gui-unraid` on Docker Hub (a copy goes to
    `ghcr.io/bluscream/openrgb-gui-unraid`), pinned to an immutable `<version>-<rev>` tag.

Install: Docker → Add Container → Template URL
`https://raw.githubusercontent.com/Bluscream/Unraid-Templates/main/openrgb-gui-unraid.xml`,
or copy the file to `/boot/config/plugins/dockerMan/templates-user/my-OpenRGB.xml`.
