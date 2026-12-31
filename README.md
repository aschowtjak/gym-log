# Gym Log

Beim Training am Handy sofort sehen, mit welchem Gewicht jede Übung heute dran ist —
abgeleitet aus der letzten Einheit. Installierbare Web-App (PWA), läuft offline im
Studio, alle Daten bleiben auf dem Gerät (IndexedDB), kein Account, kein Server.

**Live:** https://aschowtjak.github.io/gym-log/

## Das Prinzip

Das Arbeitsgewicht der nächsten Einheit ergibt sich vollständig aus der letzten:
Gewicht plus die Information, ob alle Sätze mit allen Wiederholungen geschafft wurden.
War alles geschafft, wird beim nächsten Mal erhöht — **um wie viel, entscheidest du
selbst und tippst es manuell ein.** Die App rechnet nichts hoch und schlägt keine
Schrittweite vor.

## Eine Seite

- Im Topbar ein Icon **Profil wechseln** (⇄, neben Stoppuhr und Menü) — Profile
  (**Sarah** / **Alex**) gruppieren komplett eigene Sätze von Trainingsplänen, jedes
  Profil hat seinen eigenen Tagesumschalter darunter. Merkt sich das zuletzt gewählte
  Profil über Neustarts hinweg. Beide trainieren „Tag A" / „Tag B", der Untertitel
  steht klein darunter (Sarah: Kraft/Power, Hypertrophie/Prävention; Alex: Kraft und
  Sehne, Power).
- Darunter ein Umschalter zwischen den Plänen des aktuellen Profils.
  Direkt darunter ein **editierbares Datum** (heute vorausgewählt, springt beim
  Verlassen der Hauptseite wieder auf heute) plus ein Dropdown mit vergangenen
  Einheiten dieses Plans — beides setzt dasselbe Datum. Ist ein anderes Datum als heute
  gewählt, zeigt die Seite genau diese Einheit zum **rückwirkenden Bearbeiten**: Felder
  füllen sich mit den damals gespeicherten Werten, jede Änderung wird sofort übernommen.
  Ein „heute"-Link führt zurück.
- **Phase 1 / Phase 2** (Sarah und Alex, je Profil getrennt): Links neben dem Datum zeigt ein Chip die aktive
  Phase, Tippen öffnet die Auswahl. Die Übungen bleiben gleich, nur Sätze,
  Wiederholungen und Hinweise wechseln. Gewichte und Verlauf laufen über den
  Phasenwechsel hinweg in einer Kurve weiter, jede gespeicherte Einheit merkt sich
  ihre Phase.
- Darunter je Block (A/B/C) eine eigene Karte mit ihren Übungen, Sätze stehen einmal
  in der Block-Überschrift („Block A · 3 Sätze", bei unterschiedlichen Sätzen als Spanne „2–3 Sätze"). Pro Übung: Name (+ Hinweistext),
  daneben eine Pille mit Wiederholungen × Gewicht (nur die Zahl ist editierbar) und
  ein Pfeil-Haken direkt in der Pille — antippen markiert „nächstes Mal steigern",
  füllt sich grün. Der zweite, gedämpfte Pfeil links davon (falls vorhanden) zeigt,
  dass letztes Mal schon alles geschafft war.
- Tippen auf eine Übungszeile (erkennbar am **›**) klappt ihre Historie auf: letzte
  Einheiten als scrollbare Tabelle plus Fortschrittskurve (reine Linie, ohne Punkte).
  Bei Sarahs Übungen hat der aufgeklappte Bereich zwei Reiter **„Ausführung | Verlauf“**
  (der zuletzt gewählte bleibt aktiv); Tipps, die nur für die andere Phase gelten, stehen
  blass darunter. Übungen ohne Gewicht (z. B. Einbeinstand) zeigen nur die Tipps.
  Die Kurve ist nach **Trainingsindex** gezeichnet, nicht nach Kalenderdatum — ein
  ausgelassenes oder zusätzliches Training verzerrt den Verlauf dadurch nicht.
- **Automatisches Speichern:** Jede Änderung an Gewicht oder Haken speichert die Einheit für
  das gewählte Datum sofort, samt aller angezeigten (auch unveränderten) Gewichte. Unten
  steht dann „✓ Automatisch gespeichert". Bloßes Öffnen der App legt keine Einheit an; war
  alles wie letztes Mal, hält der Knopf **„Einheit speichern"** die Einheit fest. Pro Plan
  und Datum gibt es genau einen Eintrag; die Haken bleiben nach dem Speichern
  angehakt (kein Reset). Zurückgesetzt wird ein Haken erst, wenn ein anderes, noch nicht
  gespeichertes Datum gewählt wird.
- Menü oben rechts: **Fortschritt & Verlauf** (Pläne oben, darunter je Übung eine
  Chartkarte mit Kurve + Tabelle, filterbar nach „Letzte 10" oder Zeitraum — Tippen auf
  einen Tabelleneintrag öffnet die ganze Einheit dieses Tages inkl. Löschen), Plan
  bearbeiten, Backup und Demodaten löschen.

**Nur Übungen mit Zusatzgewicht (oder Zeit) werden protokolliert.** Band Pull-Aparts,
Dead Bugs und Hyperextensions haben kein Eingabefeld — nur die Wiederholungszahl als
Text, gleiche Stelle wie die Pille bei den anderen Übungen. Side Plank hat dagegen ein
Eingabefeld wie eine Gewichtsübung, nur ohne Einheitentext daneben (Sekunden statt kg
versteht sich von selbst) — die Zeit wird mit der Stoppuhr gestoppt und von Hand
eingetragen.
**Trainingseinheit 1 und 2 sind strikt getrennt** — dieselbe Übung (z.B. Hip Thrust
Maschine) hat in beiden Einheiten ein eigenes Arbeitsgewicht und eine eigene Historie.
Nur Übungen ganz ohne Gewicht (keine Historie, nichts eingetragen) und ohne Haken
werden nicht gespeichert.

## Schnell ausprobieren (PC)

```bash
python -m http.server 8099
```

Dann http://localhost:8099 öffnen.

## Aufs Handy bringen

Die App braucht **HTTPS**, damit sie sich installieren lässt und offline funktioniert.

### 1. GitHub Pages (empfohlen, kostenlos, dauerhaft)

1. Repository auf GitHub anlegen und den Inhalt dieses Ordners pushen.
2. Repo → Settings → Pages → Source: `main` / root → Save.
3. Nach ein paar Minuten ist die App unter `https://<name>.github.io/<repo>/` erreichbar.

### 2. Netlify Drop (schnellster Weg, ohne Git)

https://app.netlify.com/drop öffnen und den Projektordner ins Browserfenster ziehen. Fertig, URL kommt sofort.

### 3. Nur im Heim-WLAN

`python -m http.server 8099` auf dem PC starten und am Handy `http://<PC-IP>:8099` öffnen.
Funktioniert zum Testen, aber ohne HTTPS gibt es keine Offline-Installation — fürs Studio also ungeeignet.

## Als App installieren (Android/Chrome)

URL öffnen → Menü ⋮ → **„App installieren"** bzw. „Zum Startbildschirm hinzufügen".
Danach startet sie wie eine normale App im Vollbild und läuft ohne Internet weiter.
Auf dem iPhone: Safari → Teilen → „Zum Home-Bildschirm".

## Daten und Backup

Alles liegt lokal in IndexedDB. Ein Jahr Training entspricht wenigen Kilobyte —
Platz ist also nie das Thema, aber die Daten hängen an genau diesem Browser auf
genau diesem Gerät.

**Deshalb: regelmäßig Menü → „Backup exportieren"** und die JSON-Datei in Cloud/Mail
ablegen. Das ist gleichzeitig der Weg, die Daten auf ein neues Handy zu übernehmen
(dort „Import").

Löschen der Browserdaten bzw. Deinstallieren der App löscht auch die Trainingsdaten.

## Projektstruktur

```
index.html               App-Shell (Topbar, Container, Speichern-Leiste, Modal)
css/style.css             komplettes Design, Dark Theme
js/db.js                  IndexedDB-Wrapper (exercises, profiles, plans, workouts, meta)
js/seed.js                Übungskatalog, Profile + Pläne
js/chart.js                abhängigkeitsfreies SVG-Liniendiagramm
js/app.js                  State, Views, Speicherlogik
manifest.webmanifest      PWA-Manifest (Name, Icons, Standalone-Modus)
sw.js                      Service Worker (Offline-Cache)
icons/                     App-Icons 192/512 px
```

Keine Build-Schritte, keine Abhängigkeiten — Dateien ändern, neu laden, fertig.

## Updates ausliefern

Der Service Worker liefert die gecachte Version sofort aus und lädt die neue im
Hintergrund (stale-while-revalidate): Nach einem Deploy ist die Änderung beim
übernächsten Start aktiv. Soll sie sofort greifen, in `sw.js` die Zeile
`const CACHE = 'gymlog-v13'` (aktueller Stand) hochzählen.
