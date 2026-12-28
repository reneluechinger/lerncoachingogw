# Lerncoaching-Wegweiser OGW

Fragebogen der Lerncoaches der Oberstufe Widnau für Eltern und Lernende. Über wenige Fragen führt er zu passenden Tipps, Kurzvideos und Grafiken. Ohne KI, ohne Login, speichert nichts.

## Dateien

| Datei | Zweck |
|---|---|
| `einbettung-iframe.html` | Einbettungscode für die Schulseite (iFrame, 900 px hoch). |
| `index.html` | Vollständige Seite (rund 45 KB). Läuft über GitHub Pages, z. B. für eine Einbindung als iFrame. Bilder liegen in `bilder/` und laden erst, wenn ein Thema geöffnet wird. |
| `schnipsel/wegweiser-schnipsel.html` | Code-Schnipsel für eine bestehende Seite (ohne html/head/body, kein H1). Bilder eingebettet, 5,6 MB, lädt bei langsamer Verbindung spürbar länger. |
| `schnipsel/wegweiser-schnipsel-leicht.html` | Gleicher Schnipsel ohne eingebettete Bilder, 41 KB. Bilder liegen in `bilder/`. |

## Als iFrame einbinden (empfohlen)

Den Code aus `einbettung-iframe.html` in die Seite einfügen oder im iFrame-Modul die Adresse `https://reneluechinger.github.io/lerncoachingogw/` mit 100 % Breite und 900 px Höhe eintragen.

Im iFrame scrollt der Wegweiser selbst. Dafür hat er einen gut sichtbaren Scrollbalken, eine Kopfzeile, die oben stehen bleibt, und den Hinweis «Weiter unten ↓», solange es noch etwas zu sehen gibt. Bei jeder neuen Frage springt er an den Anfang.

## Schnipsel einbauen

1. Code aus der gewünschten Schnipsel-Datei vollständig in das Snippet-Feld der Seite kopieren.
2. Nur bei der leichten Variante: die Bilder aus `bilder/` hochladen und im Code den Platzhalter `/BILDPFAD-HIER-EINSETZEN/` durch den Ordnerpfad der Bilder ersetzen (mit Schrägstrich am Ende).

Stil und Skript laufen in einem Shadow DOM. Sie verändern die umgebende Seite nicht, und deren CSS verändert den Wegweiser nicht. Das Skript legt keine globalen Variablen an.

## Hinweise

- Externe Links (YouTube, schule-widnau.ch, 147.ch) öffnen erst beim Anklicken.
- Keine Cookies, kein Tracking, keine Formulardaten.

© 2026 René Lüchinger
