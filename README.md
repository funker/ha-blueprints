# ha-blueprints

Eigene Home-Assistant-Blueprints.

| Blueprint | Zweck |
|---|---|
| [Lautstärke begrenzen (mit Notfall-Ausnahme)](blueprints/automation/lautstaerke_begrenzen.yaml) | Begrenzt die Lautstärke von Lautsprechern (z. B. Echos) auf einen festen Wert oder einen Helfer. Lauter stellen durch HA-Automationen und Ausnahme-Entitäten (Rauch-, Wassermelder) bleibt möglich. Werte per Label (`volume-max-60`, `volume-min-30`), Override für z. B. Partymodus. Benötigt HA 2026.12. |

## Installation

[![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ffunker%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Flautstaerke_begrenzen.yaml)

Oder in Home Assistant unter Einstellungen → Automationen & Szenen → Blueprints → „Blueprint importieren“ die URL der YAML-Datei eingeben.
