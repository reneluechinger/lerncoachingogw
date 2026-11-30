# Lerncoaching-Wegweiser OGW

Fragebogen der Lerncoaches der Oberstufe Widnau für Eltern und Lernende. Über wenige Fragen führt er zu passenden Tipps, Kurzvideos und Grafiken. Ohne KI, ohne Login, speichert nichts.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Vollständige Seite. Läuft direkt im Browser oder über GitHub Pages, z. B. für eine Einbindung als iFrame. |
| `schnipsel/wegweiser-schnipsel.html` | Code-Schnipsel für eine bestehende Seite (ohne html/head/body, kein H1). Bilder eingebettet, 5,6 MB. |
| `schnipsel/wegweiser-schnipsel-leicht.html` | Gleicher Schnipsel ohne eingebettete Bilder, 41 KB. Bilder liegen in `schnipsel/lcw-bilder/`. |

## Schnipsel einbauen

1. Code aus der gewünschten Schnipsel-Datei vollständig in das Snippet-Feld der Seite kopieren.
2. Nur bei der leichten Variante: die Bilder aus `schnipsel/lcw-bilder/` hochladen und im Code den Platzhalter `/BILDPFAD-HIER-EINSETZEN/` durch den Ordnerpfad der Bilder ersetzen (mit Schrägstrich am Ende).

Stil und Skript laufen in einem Shadow DOM. Sie verändern die umgebende Seite nicht, und deren CSS verändert den Wegweiser nicht. Das Skript legt keine globalen Variablen an.

## Hinweise

- Externe Links (YouTube, schule-widnau.ch, 147.ch) öffnen erst beim Anklicken.
- Keine Cookies, kein Tracking, keine Formulardaten.
