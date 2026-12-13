# ORBIT – eigene Markt-Terminal-Seite

## Dateien
| Datei | Inhalt |
|---|---|
| `index.html` | Das Terminal (4 Fenster, Weltuhren, Suche, Detailansicht) |
| `listen.js` | Alle S&P-500- und Nasdaq-100-Aktien mit Sektor |
| `tanker-map.html` | Live-Schiffskarte (VesselFinder), wird im Tanker-Fenster angezeigt |

Alle drei Dateien müssen **im selben Ordner** liegen.

## Kostenlos online stellen (GitHub Pages, ca. 5 Minuten)
1. Auf github.com anmelden → oben rechts **+ → New repository** → Name z. B. `orbit` → **Public** → *Create repository*.
2. Auf **uploading an existing file** klicken, die drei Dateien hineinziehen → *Commit changes*.
3. **Settings → Pages** → bei *Branch* `main` und `/ (root)` wählen → *Save*.
4. Nach 1–2 Minuten ist die Seite erreichbar unter `https://DEIN-NAME.github.io/orbit/`.

Alternative ohne Konto-Einrichtung: auf **app.netlify.com/drop** den Ordner in das Fenster ziehen.

> Lokal per Doppelklick geht auch, aber einige Bausteine laden nur über `http(s)://` zuverlässig.
> Zum Testen am PC: im Ordner `python -m http.server 8000` ausführen und `http://localhost:8000` öffnen.

## Bedienung
- **Weltuhren** oben: New York, Los Angeles, Frankfurt, London, Tokio, Hongkong, Shanghai, jeweils mit Börsenstatus (offen / Mittagspause / geschlossen). Feiertage werden nicht berücksichtigt.
- **Suche**: Symbol oder Name eintippen, mit Pfeiltasten auswählen, **Enter** öffnet die Details.
- **Fenster 1** – Reiter *Kurse* (ETFs, Indizes, Sektoren, Rohstoffe) und *Chart*.
- **Fenster 2** – eigene Liste mit Filter und Sektor, *Heatmap*, *Screener* (Kurse, KGV, Marktkapitalisierung, sortierbar).
- **Fenster 3** – Live-News, nach Bereich filterbar.
- **Fenster 4** – Schiffskarte mit Regions-Knöpfen (Hormus, Suez, Malakka …) sowie Öl- und Tanker-Aktien.
- **⤢** vergrößert ein Fenster, **Esc** verkleinert es wieder.
- **Klick auf eine Aktie** öffnet die Details: Kurs, Chart, Technische Einschätzung, Kennzahlen inkl. KGV, Firmen-News, Profil, Links zu Analysten-Prognosen.

### Im Chart zoomen
- **Mausrad** über dem Chart → rein- und rauszoomen
- **Linke Maustaste gedrückt halten und ziehen** → Zeitachse verschieben
- **An der Preis- oder Zeitachse ziehen** → nur diese Achse strecken
- **Doppelklick auf eine Achse** → Zoom zurücksetzen
- Oben im Chart: Zeitraum (1T, 5T, 1M, … 5J) und Intervall wählbar
- In der Detailansicht: **⤢ Vollbild** für den Chart (Esc beendet)

## Hinweise
- Kurse, Charts, Kennzahlen und News kommen aus den offiziellen, kostenlosen **TradingView-Widgets**. Sie werden angezeigt, aber nicht ausgelesen. Ein API-Schlüssel ist nicht nötig. Der Hinweis „Daten von TradingView“ muss sichtbar bleiben.
- Kurse einiger Börsen können verzögert sein (TradingView zeigt das im Widget an).
- **Schiffskarte**: Falls die Karte leer bleibt, auf vesselfinder.com/de/embed den aktuellen Einbettungscode holen und in `tanker-map.html` die Zeilen zwischen `<script>` und `</script>` ersetzen. Die Werte `latitude`, `longitude` und `zoom` dabei so lassen, wie sie sind; über sie steuern die Regions-Knöpfe die Karte.
- **TankerMap Live**: im Tanker-Fenster auf „Link festlegen“ klicken und die Adresse einfügen. Sie wird im Browser gespeichert.
- Keine Anlageberatung.
