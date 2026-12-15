# ha-blueprints

Eigene Blueprints für [Home Assistant](https://www.home-assistant.io/).

## Übersicht

| Blueprint | Typ | Zweck | Ab HA | Import |
|---|---|---|---|---|
| [Lautstärke begrenzen (mit Notfall-Ausnahme)](docs/automation/lautstaerke_begrenzen.md) | Automation | Begrenzt Lautsprecher (z. B. Echos) auf ein Maximum. Werte per Label (`volume-max-60`, `volume-min-30`), Override für z. B. Partymodus, Notfall-Ausnahmen. | 2026.12 | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ffunker%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Flautstaerke_begrenzen.yaml) |

## Installation

Auf den Import-Button klicken, oder in Home Assistant unter
**Einstellungen → Automationen & Szenen → Blueprints → Blueprint importieren**
die URL der YAML-Datei eingeben. Updates holt man dort über **Blueprint neu importieren**.

## Aufbau

```
blueprints/
  automation/   Automations-Blueprints (*.yaml)
  script/       Skript-Blueprints (*.yaml)
docs/
  automation/   Beschreibung je Blueprint (*.md, gleicher Name wie die YAML)
  script/
```

## Neuen Blueprint hinzufügen

1. YAML unter `blueprints/<typ>/<name>.yaml` ablegen (Dateiname klein, mit Unterstrichen).
2. `source_url` auf `https://github.com/funker/ha-blueprints/blob/main/blueprints/<typ>/<name>.yaml` setzen, `homeassistant.min_version` angeben.
3. Beschreibung unter `docs/<typ>/<name>.md` anlegen.
4. Zeile in der Übersicht oben ergänzen.

Pfade bestehender Blueprints nicht ändern: Die `source_url` ist der Anker für „Blueprint neu importieren“.
Eingaben (Input-Keys) nicht umbenennen oder entfernen, neue Eingaben immer mit `default`.

## Lizenz

[MIT](LICENSE)
