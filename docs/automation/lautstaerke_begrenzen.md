# Lautstärke begrenzen (mit Notfall-Ausnahme)

Datei: [`blueprints/automation/lautstaerke_begrenzen.yaml`](../../blueprints/automation/lautstaerke_begrenzen.yaml) · ab Home Assistant 2026.12

Begrenzt die Lautstärke von Lautsprechern, zum Beispiel Amazon Echos. Stellt jemand ein Gerät über das Maximum (per Sprache, App, Taste oder HA-Oberfläche), setzt die Automation es sofort zurück.

## Funktionen

- **Lautsprecher-Auswahl** per Gerät, Entität, Bereich oder Label. Grundlage ist der Trigger „Lautstärke geändert“ (`media_player.volume_changed`).
- **Zurückstellen auf** das Maximum (Standard, 30 → 90 bei Maximum 60 ergibt 60) oder auf die vorherige Lautstärke (30 → 90 ergibt 30).
- **Werte per Label** an Entität oder Gerät, in Prozent (an das Gerät geht 0 bis 1, also 60 % = 0.6):
  - `volume-max-60`: Maximum 60 % (auch `volume-limit-60`)
  - `volume-min-30`: Lautstärke, auf die nach Ende eines Overrides gestellt wird
  - Bei mehreren Labels gilt das niedrigste. Reihenfolge: Label, dann Helfer, dann fester Wert.
- **Notfall-Ausnahmen:** Änderungen durch HA-Automationen und Skripte (z. B. Rauchalarm-Durchsage) bleiben erlaubt. Zusätzlich pausiert die Begrenzung, solange eine Ausnahme-Entität aktiv ist (`on`, `open`, `triggered`).
- **Override** (z. B. Partymodus): Solange an, ist jede Lautstärke erlaubt. Beim Ausschalten werden alle Lautsprecher auf ihren `volume-min`-Wert gestellt, sonst auf den Standardwert. Nie über das Maximum.

## Eingaben

| Eingabe | Standard | Bedeutung |
|---|---|---|
| Lautsprecher | – | Ziel (Gerät, Entität, Bereich, Label) |
| Werte aus Labels übernehmen | an | `volume-max-NN` / `volume-min-NN` auswerten |
| Maximale Lautstärke | 50 % | Fallback ohne Label und Helfer |
| Helfer für maximale Lautstärke | – | `input_number`/`number`, 0–1 als Anteil, sonst Prozent |
| Zurückstellen auf | Maximum | Maximum oder vorherige Lautstärke |
| Abstand zum Maximum | 5 % | Nur bei „vorherige“, wenn schon der alte Wert zu hoch war |
| HA-Automationen dürfen lauter stellen | an | Begrenzt nur manuelle Änderungen |
| Ausnahme-Entitäten | – | z. B. Rauch-, CO-, Wassermelder, Alarm-Panel |
| Override-Schalter | – | z. B. `input_boolean` für Partymodus |
| Lautstärke nach Override | 30 % | Für Lautsprecher ohne `volume-min`-Label |

## Empfohlene Einrichtung

Labels wie `volume-max-60` an die Lautsprecher hängen und in der Automation als Lautsprecher genau diese Labels wählen. Neue Geräte brauchen dann nur noch das Label.

## Hinweise

- Pro Echo nur eine Integration wählen (Alexa Media Player **oder** Alexa Devices), sonst wird doppelt zurückgestellt.
- Das Gerät ist ein bis zwei Sekunden lauter, bis HA die Änderung gemeldet bekommt.
