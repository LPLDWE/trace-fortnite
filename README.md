# Trace: Fortnite-Wissen

Gemeinsames Fortnite-Wissen für den KI-Coach in Trace. Jeder kann es lesen; die App lädt es automatisch.

## Aufbau

- `index.json`: Liste aller Einträge und `version`. Die App übernimmt einen Stand nur, wenn `version` höher ist als ihr eigener.
- `wissen/*.md`: ein Eintrag pro Datei, Markdown mit kurzem Kopf:

```
---
titel: Titel des Eintrags
season: Infinite S1 (v44.00)   # optional, nur bei Werten, die sich mit Patches ändern
aktiv: ja
---

Inhalt …
```

## Ändern

1. Datei in `wissen/` anlegen oder ändern (IDs und Dateinamen: Kleinbuchstaben, Ziffern, Bindestriche).
2. Neue Dateien in `index.json` eintragen.
3. `version` in `index.json` um 1 erhöhen und `updated` auf das heutige Datum setzen.

Grenzen: höchstens 200 Einträge, je Datei höchstens 64 KB.
