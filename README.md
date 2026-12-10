# Lerncoaching-Wegweiser OGW

Fragebogen der Lerncoaches der Oberstufe Widnau für Eltern und Lernende. Über wenige Fragen führt er zu passenden Tipps, Kurzvideos und Grafiken. Ohne KI, ohne Login, speichert nichts.

## Dateien

| Datei | Zweck |
|---|---|
| `einbettung-iframe.html` | Einbettungscode für die Schulseite: iFrame mit automatischer Höhe. |
| `index.html` | Vollständige Seite (rund 45 KB). Läuft über GitHub Pages, z. B. für eine Einbindung als iFrame. Bilder liegen in `bilder/` und laden erst, wenn ein Thema geöffnet wird. |
| `schnipsel/wegweiser-schnipsel.html` | Code-Schnipsel für eine bestehende Seite (ohne html/head/body, kein H1). Bilder eingebettet, 5,6 MB, lädt bei langsamer Verbindung spürbar länger. |
| `schnipsel/wegweiser-schnipsel-leicht.html` | Gleicher Schnipsel ohne eingebettete Bilder, 41 KB. Bilder liegen in `bilder/`. |

## Als iFrame einbinden (empfohlen)

Den Code aus `einbettung-iframe.html` in die Seite einfügen. Er bindet `https://reneluechinger.github.io/lerncoachingogw/` als iFrame ein und passt dessen Höhe laufend an den Inhalt an. So scrollt nur die Seite, nicht der iFrame. Beim Wechsel zu einer neuen Frage springt die Seite an den Anfang des Wegweisers.

Ohne das kurze Skript funktioniert der iFrame trotzdem, dann mit fester Höhe von 900 px und eigenem Scrollbalken.

## Schnipsel einbauen

1. Code aus der gewünschten Schnipsel-Datei vollständig in das Snippet-Feld der Seite kopieren.
2. Nur bei der leichten Variante: die Bilder aus `bilder/` hochladen und im Code den Platzhalter `/BILDPFAD-HIER-EINSETZEN/` durch den Ordnerpfad der Bilder ersetzen (mit Schrägstrich am Ende).

Stil und Skript laufen in einem Shadow DOM. Sie verändern die umgebende Seite nicht, und deren CSS verändert den Wegweiser nicht. Das Skript legt keine globalen Variablen an.

## Hinweise

- Externe Links (YouTube, schule-widnau.ch, 147.ch) öffnen erst beim Anklicken.
- Keine Cookies, kein Tracking, keine Formulardaten.
