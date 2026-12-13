## Esphome Way
The [floor-heating-controller](https://github.com/nliaudat/floor-heating-controller) firmware reads the Wi-Fi networks from `secrets.yaml` (copy `secrets.yaml.example`). If none of them is reachable, it opens a fallback hotspot with a [captive portal](https://esphome.io/components/captive_portal.html).

The web server is enabled by default in `config.yaml` :
```
web_server:
  port: 80
  version: 3
```
It provides the [REST API](https://esphome.io/web-api/) too, so the automation can be controlled by openhab or others.

:warning: No password is set on it by default. Anyone on your network can use it. To protect it, add [`auth`](https://esphome.io/components/web_server.html) to the `web_server` section, or remove the section if you don't need it.

[MQTT](https://esphome.io/components/mqtt.html) is not configured by default.
