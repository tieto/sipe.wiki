https://developer.ubuntu.com/en/snappy/build-apps/
https://developer.ubuntu.com/en/snappy/build-apps/your-first-snap/
https://developer.ubuntu.com/en/snappy/build-apps/snapcraft-advanced-features/

> $ sudo apt install snapcraft

mkdir pidgin-sipe
cd pidgin-sipe
snapcraft init

    snapcraft.yaml
    name: pidgin-sipe
    version: 1
    summary: Pidgin SIPE
    description: Pidgin with MS Lync capabilities
    confinement: strict
    parts:
      pidgin:
      pidgin-sipe:
      gstreamer:
      farstream:
      libnice:
      freerdp:
      remmina:

> snapcraft stage