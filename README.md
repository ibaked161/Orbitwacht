# Orbitwacht

Ein Weltraum-Tower-Defense-Spiel fürs iPhone (Hochformat), komplett in einer HTML-Datei mit Canvas.

## Spielen
Online spielen: https://ibaked161.github.io/Orbitwacht/ – oder `index.html` im Browser öffnen – oder über GitHub Pages hosten und auf dem iPhone zum Home-Bildschirm hinzufügen.

## Inhalt
- Speichern & Fortsetzen: Spielstand wird automatisch gesichert (laufende Welle startet beim Fortsetzen neu)
- Forschungsbaum: Sterne aus Leveln und Erfolgen für dauerhafte Boni (Schaden, Reichweite, Rabatt, Startkristalle, Beute, Schild)
- 14 Erfolge mit Stern-Belohnungen
- Online-Rangliste (Supabase): Name wählen, höchstes Level + Welle wird nach jeder Welle eingetragen
- Endlos-Modus: jedes Level hat 10 Wellen, danach geht es auf einem neuen Planeten mit zufällig erzeugtem Weg weiter – Gegner werden pro Level stärker
- 4 Türme: Laser, Plasma (Flächenschaden), Kryo (verlangsamt), Tesla (Kettenblitz) – je 3 Stufen
- 4 Aliens: Glibber, Krabbler, Brocken, Alien-Königin (Boss alle 5 Wellen)
- 3 Planeten (zufällig pro Spiel): Pilzplanet, Eisplanet, Lavaplanet

## Dateien
| Datei | Inhalt |
|---|---|
| `index.html` | Das komplette Spiel |
| `pilz.jpg`, `eis.jpg`, `lava.jpg` | Bodentexturen |
| `sprites/sockel.png`, `sprites/turm-*.png` | Turm-Sprites: Sockel in 3 Stufen, pro Turm 3 Köpfe (nach rechts) + Geschoss |
| `sprites/fx.png` | Portal, Kolonie, Frost-Treffer, Kristall, Schild, Explosion (5 Frames) |
| `apple-touch-icon.png`, `icon-*.png`, `manifest.json` | App-Symbol für den Home-Bildschirm |
| `sprites/*.png` | Alien-Sprites (Glibber, Krabbler, Brocken, Königin): je 4 Lauf-Frames + Tod-Frame à 192×192 |
| `weg-pilz.jpg`, `weg-eis.jpg`, `weg-lava.jpg` | Wegtexturen |
