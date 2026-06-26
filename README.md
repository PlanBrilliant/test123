# FISI Übungspool – IHK Fachinformatiker Systemintegration

Interaktives Übungsquiz (AP1 + AP2) mit Themenfilter, ~279 festen Fragen und
über 500.000 generierbaren Rechenaufgaben (Subnetting, Zahlensysteme, Energie,
Kalkulation, RAID).

## Aufbau (modular, ES-Module, Lazy-Loading)

```
index.html              schlanke Startseite, lädt nur src/main.js
src/
  main.js               Einstiegspunkt
  styles.css            komplettes Styling
  core/
    config.js           Kategorien, Themen-Metadaten, Generator-Zuordnung
    loader.js           lädt Fragendaten erst bei Bedarf (dynamisches import()) + Cache
    quiz.js             Logik: Runde bauen, Generatoren einmischen, Antworten prüfen
    ui.js               DOM-Rendering (Filter, Fragen, Ergebnis)
    generators.js       prozedurale Rechenaufgaben-Generatoren
  data/
    net.js  sys.js  sec.js  dev.js  biz.js   Fragen je Kategorie (lazy geladen)
```

**Performance:** Beim Seitenstart werden KEINE Fragendaten geladen. Erst wenn du
ein Quiz startest, lädt der Browser genau die Kategorie-Dateien, die deine gewählten
Themen brauchen – und cached sie für weitere Runden.

## Auf GitHub Pages hosten

1. Alle Dateien (inkl. `src/`-Ordner) ins Repository hochladen – die Ordnerstruktur
   muss erhalten bleiben.
2. Repo → **Settings** → **Pages** → Branch **main**, Ordner **/ (root)** → Save.
3. Nach ~1 Minute ist die Seite unter `https://DEINNAME.github.io/REPONAME/` erreichbar.

## Lokal testen

ES-Module brauchen einen Webserver (per Doppelklick `file://` blockiert der Browser
das Laden). Einfachster Weg im Projektordner:

```bash
python3 -m http.server 8000
# dann im Browser: http://localhost:8000
```

## Fragen ändern / ergänzen

Fragen liegen in `src/data/*.js` im Format:
`{t:Thema, q:Frage, type:"mc"|"tf"|"in", o:[Optionen], c:richtigerIndex, e:Erklärung, a:[akzeptierteAntworten], h:Hinweis, p:Platzhalter}`

Nach Änderungen die Fragenzahlen in `STATIC_COUNTS` (in `config.js`) anpassen
oder neu generieren.
