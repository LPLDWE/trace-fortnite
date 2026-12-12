---
titel: HUD lesen: was auf einem Bild zu erkennen ist
aktiv: ja
---

Dieser Eintrag hilft beim Auswerten einzelner Bilder aus Clips. Spieler können das HUD mit dem HUD-Layout-Werkzeug verschieben und ausblenden. Die Positionen unten sind die Standard-Positionen. Wenn ein Element woanders liegt oder fehlt, nicht raten.

## Standard-Positionen

| Element | Ort (Standard) | Was es verrät |
|---|---|---|
| Leben (grün) und Schild (blau) | unten links | Wie viel der Spieler aushält. Leben und Schild gehen jeweils bis 100. |
| Materialien (Holz, Stein, Metall) | unten rechts, neben der Schnellleiste | Ob er bauen kann. Wenig Material im Endgame ist ein Fehler. |
| Schnellleiste (5 Plätze) | unten rechts | Welche Waffe oder welches Item gerade in der Hand ist (hervorgehoben). |
| Munition | bei der aktiven Waffe | Magazin und Reserve. Leeres Magazin im Kampf deutet auf fehlendes Nachladen hin. |
| Minimap | oben rechts | Eigene Position, Sturmkreis, nächster Kreis, Markierungen. |
| Sturm-Timer, Spieler übrig, Eliminationen | unter der Minimap | Spielphase. Wenige Spieler übrig heißt Endgame. |
| Killfeed | links | Wer wen eliminiert hat. Hilft beim Einordnen von Third-Partys. |
| Fadenkreuz und Trefferanzeige | Bildmitte | Ob Schüsse treffen. Treffermarker und Schadenszahlen erscheinen am Ziel. |
| Richtungsanzeige für Schaden und Geräusche | ringförmig um die Mitte | Aus welcher Richtung Schüsse oder Schritte kommen. |

## Schadenszahlen

- Zahlen erscheinen über dem getroffenen Gegner.
- Blaue Zahlen bedeuten Schaden am Schild, weiße Zahlen Schaden am Leben.
- Kopftreffer werden gesondert hervorgehoben (größer bzw. gelblich).
- Zahlen über Bauteilen sind Schaden an Gebäuden, nicht am Gegner.

## Bauen und Editieren auf Bildern

- Im Baumodus sieht man ein blaues Bauteil-Raster als Vorschau.
- Im Editiermodus ist ein Bauteil in Kacheln unterteilt; gewählte Kacheln sind markiert.
- Gegnerische Bauten sind normale Strukturen. Ob ein Bauteil gerade entsteht, sieht man am halbtransparenten bzw. wachsenden Zustand und an den steigenden Lebenspunkten.

## Grenzen

- Aus einem einzelnen Bild lässt sich nicht ablesen, was der Spieler gedrückt hat. Eingaben nur aus Abfolgen mehrerer Bilder ableiten.
- Was außerhalb des Bildes passiert (z. B. ein Gegner hinter dem Spieler), ist nicht erkennbar.
- Bei niedriger Auflösung oder Bewegungsunschärfe kleine Zahlen nicht raten, sondern als nicht erkennbar benennen.
