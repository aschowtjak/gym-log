# Übergabe: Gym Log

Stand: 23.09.2026, nach dem Rückbau auf eine Seite, einer Feedback-Runde aus dem echten
Betrieb (Deployment, Nutzung am Handy), einer zweiten Runde mit Layout-Umbau + neuen
Features, einer dritten Runde mit der finalen Optik der Block-Karten, einer vierten
Runde mit echten Funktionsänderungen in drei Teilen und einer fünften Runde, die Alex'
Trainingsplan eingetragen und die Demodaten abgeschaltet hat (siehe Abschnitt 9, Teil 5):

- **Teil 1:** Verlaufs-Chart entschlackt (keine Marker mehr, keine Status-Spalte), Haken
  bleiben nach dem Speichern erhalten, Datum ist editierbar inkl. rückwirkendem
  Bearbeiten vergangener Einheiten, Verlauf-Seite zeigt Fortschritts-Charts pro Übung
  statt einer flachen Sitzungsliste.
- **Teil 2 (Live-Test-Feedback direkt danach):** Kurve nach Trainingsindex statt
  Kalenderdatum (kein Verzerren bei ausgelassenen/zusätzlichen Trainings), Datumsfeld
  springt beim Verlassen der Hauptseite auf heute zurück, ↑-Badge nicht mehr gelb
  sondern blau (einzige Nicht-Grün-Farbe war unstimmig), Side Plank ohne
  „Sek."-Einheitentext, Dead Bugs ohne „/S."-Zusatz, und **Profile**: eine neue
  Gruppierungsebene über den Trainingsplänen (Icon im Topbar), damit mehrere komplett
  getrennte Plan-Sets möglich sind.
- **Teil 3 (direktes Folge-Feedback, gleicher Abend):** Profile benannt — **Sarah**
  (bisherige zwei Pläne) und **Alex** (noch ohne Plan) — und die Profilwahl bleibt jetzt
  über Neustarts hinweg gemerkt (`meta.profile`), statt bei jedem Laden auf das erste
  Profil zurückzuspringen.

Siehe Abschnitt 9 für Details und Code-Stellen zu allen Teilen.

**Alex' Trainingsplan ist eingetragen** (`SEED_PLANS` in `js/seed.js`, Pläne „Kraft und
Sehne" / „Power", `SEED_VERSION` 4→5, siehe Abschnitt 9 Teil 5 für alle Klärungen mit
dem Nutzer) und **Demodaten sind grundsätzlich abgeschaltet** (`ensureDemo()` in
`js/app.js` ist jetzt ein No-op, `DEMO_PROGRESSIONS`/`DEMO_DAYS_AGO`/
`buildDemoWorkouts()` entfernt — Nutzerwunsch, da jetzt produktiv trainiert wird). Beide
Punkte waren die letzten offenen Punkte aus der vierten Runde und sind erledigt. Im
Browser-Pane (412×915) durchgespielt: beide Profile, alle vier Pläne, Block-Gruppierung
A/B/C, Speichern, Verlauf-Seite. Ablauf laut Nutzer: **zuerst** am PC zeigen (erledigt),
**erst nach Bestätigung** Deployment/Test **am Handy** angehen — das ist der nächste
Schritt.

**⚠️ Offener Pull Request, noch nicht gemerged:**
[github.com/aschowtjak/gym-log/pull/1](https://github.com/aschowtjak/gym-log/pull/1)
(Branch `block-cards-and-stopwatch` → `master`). Enthält die strukturelle Umstellung auf
Block-Karten, die Finisher→Block-C-Zusammenlegung, den `nextBlock()`-Bugfix, die
Stoppuhr, die finale Optik der Block-Karten samt Zeilen-Layout, Umbenennung „Tag A/B" →
„Trainingseinheit 1/2", eine Migration für Bestandsdaten und (vierte Runde) editierbares
Datum/rückwirkendes Bearbeiten, persistente Haken, die neue Chart-Verlauf-Seite sowie
Profile („Sarah"/„Alex", Profilwahl wird gemerkt).
Solange der PR offen ist, weiterhin auf **diesem Branch** committen und pushen (nicht auf
`master`), damit alles im selben PR landet:
```
git checkout block-cards-and-stopwatch   # falls nicht schon aktiv
# Änderungen machen, committen
git push
```
Die live auf GitHub Pages laufende Version (https://aschowtjak.github.io/gym-log/) baut
aus `master` und zeigt bis zum Merge weiterhin den **vorherigen** Stand (ohne Block-Karten,
ohne Stoppuhr, Finisher noch als eigener Block) — das ist normal und kein Fehler.

---

## 1. Ziel der App

Beim Training am Handy sofort sehen, mit welchem Gewicht jede Übung heute dran
ist — abgeleitet aus der letzten Einheit. Das Arbeitsgewicht ergibt sich
vollständig aus: Gewicht der letzten Einheit + „alles geschafft?". War alles
geschafft, wird beim nächsten Mal erhöht — um wie viel, tippt der Nutzer selbst
ein. Die App rechnet nichts hoch, schlägt keine Schrittweite vor und kennt keine
Einzelsätze.

---

## 2. Technische Basis

- Reine Client-PWA, kein Build, keine Abhängigkeiten, kein Server, kein Account.
- Plain HTML + CSS + JavaScript (globale Skripte, keine Module — läuft auch über `file://`).
- IndexedDB für alle Daten (`js/db.js`), Service Worker für Offline-Betrieb (`sw.js`).
- Deutschsprachige Oberfläche, Dark Theme, Mobile-First (Zielgerät: Android-Handy).
- Lokal starten: `python -m http.server 8099` (Konfiguration liegt in `.claude/launch.json`).

### Dateien

```
index.html               App-Shell: Topbar (Profil/Stoppuhr/Menü), Container, Speichern-Leiste, Modal
css/style.css             gesamtes Design, CSS-Variablen, Dark Theme
js/db.js                  IndexedDB-Wrapper: open/all/get/put/del/clear/putAll
js/seed.js                Übungskatalog, Profile (SEED_PROFILES) + Pläne (SEED_PLANS), Demodaten-Rezept
js/chart.js                abhängigkeitsfreies SVG-Liniendiagramm (Chart.line)
js/app.js                  State, Views, Speicherlogik, Events
manifest.webmanifest      PWA-Manifest
sw.js                      Service Worker, stale-while-revalidate
icons/                     icon-192.png, icon-512.png
README.md                 Funktionsbeschreibung + Deployment-Anleitung
```

### Datenmodell

IndexedDB `gymlog`, fünf Stores (`profiles` neu seit Teil 2 der vierten Runde,
DB-`VERSION` deshalb 1→2 in `js/db.js` — `onupgradeneeded` legt fehlende Stores nach,
Bestandsdaten in den anderen Stores bleiben unangetastet):

| Store | keyPath | Inhalt |
|---|---|---|
| `exercises` | `id` | `{id, name, muscle, unit}` — `unit`: `kg` / `s` / `x` (ohne Gewicht) |
| `profiles` | `id` | `{id, name, order}` — gruppiert Pläne (siehe Abschnitt 3/9) |
| `plans` | `id` | `{id, name, order, profileId, items:[{exerciseId, block, targetSets, targetReps, hint}]}` |
| `workouts` | `id` | `{id, date, startedAt, finishedAt, planId, planName, entries:[…], demo?:true}` |
| `meta` | `key` | `seed`, `demoSeeded`, `draft`, `migration`, `profile` |

Workout-Eintrag jetzt **deutlich schlanker** als vorher: `{exerciseId, block, weight, done}`.
Kein `status`-String mehr, kein `up`-Feld, kein Altformat mit Einzelsätzen. `done` ist
das einzige Bewertungsfeld ("alles geschafft?"); der ↑-Marker der nächsten Einheit wird
beim Rendern **abgeleitet** (`lastLog(...).done`), nie gespeichert.

`meta.draft` hält die aktuell eingetragenen, noch nicht (oder zuletzt) gespeicherten Werte
pro Plan (`{ [planId]: { _date, [exerciseId]: {weight, done} } }`), debounced persistiert.
Seit der vierten Runde trägt jeder Draft zusätzlich `_date` — das Datum, für das er gilt
(siehe `curDateFor()`/`ensureDraft()` in Abschnitt 3). Ein Reload mitten im Eintragen
verliert dadurch weiterhin nichts, UND die Haken bleiben nach dem Speichern angehakt
(kein `delete S.draft[planId]` mehr in `saveWorkout()`).

**Ein Workout pro `planId` + `date`.** `saveWorkout()` sucht vor dem Schreiben nach einem
bestehenden Eintrag mit demselben Plan und demselben Kalendertag und überschreibt ihn
(gleiche `id`, gleiche `startedAt`), statt einen zweiten anzulegen. Wer also abends
nochmal öffnet und nachträgt, produziert keinen Karteileichen-Eintrag — Absicht,
Nutzerwunsch aus der ersten Feedback-Runde. Seit der vierten Runde ist `date` nicht mehr
zwingend „heute": `S.dates[planId]` (ephemer, nicht persistiert) hält das aktuell auf der
Hauptseite gewählte Datum, editierbar über ein `<input type="date">` und ein Dropdown mit
vergangenen Einheiten dieses Plans — dasselbe Mittel dient sowohl dem Nachtragen für heute
als auch dem rückwirkenden Bearbeiten vergangener Einheiten (siehe Abschnitt 3).

---

## 3. Aufbau der Oberfläche (eine Seite, keine Tabs)

`js/app.js` kennt drei „Views": `main` (Tagesumschalter + Plan-/Gewichtstabelle),
`planEdit` (Plan bearbeiten) und `history` (Liste aller gespeicherten Einheiten) —
letztere beide nur über das Zahnrad-Menü erreichbar. Kein Tabbar.

- **Profil-Icon** (⇄, Topbar links von Stoppuhr/Zahnrad, seit Teil 2 der vierten Runde,
  Profile seit Teil 3 „Sarah"/„Alex"): `data-action="profile-switch"` →
  `switchProfile()` springt zum nächsten Eintrag in `S.profiles` (aktuell genau zwei,
  siehe Abschnitt 9 — praktisch ein Umschalter), persistiert die Wahl in `meta.profile`
  (seit Teil 3 — davor ephemer, sprang beim Neuladen immer auf das erste Profil zurück),
  setzt `S.day`/`S.histPlan` auf den ersten Plan des neuen Profils zurück und zeigt kurz
  einen Toast mit dem Profilnamen. `init()` liest `meta.profile` und verwendet die ID nur,
  wenn sie zu einem noch existierenden Profil gehört. `#profBadge` (blau, `--acc2`) zeigt
  den ersten Buchstaben des aktiven Profils (seit 02.10., vorher zwei), wird in `render()` aktualisiert (liegt
  außerhalb von `#app`, deshalb keine Neuerzeugung bei jedem Rendern nötig). Button selbst
  versteckt sich, falls `S.profiles.length < 2`.
- **Tagesumschalter** (`.daybar`) darunter: ein Button pro Plan **des aktuell gewählten
  Profils** (`plansOfProfile(S.profile)`, nicht mehr `S.plans` direkt — das ist jetzt die
  flache Liste über alle Profile hinweg). `S.day` hält die aktuell gewählte `planId`.
- **Datums-/Kontextzeile** (`.daymeta`) direkt darunter, seit der vierten Runde mit
  zwei Eingabeelementen (`.daymeta-row`): einem editierbaren `<input type="date"
  data-in="cur-date">` (Default heute, `max` = heute — keine Einträge für die Zukunft)
  und einem `<select data-in="hist-pick">` mit allen vergangenen Einheiten **dieses
  Plans**, das beim Auswählen ebenfalls nur das Datum setzt. Beide schreiben in
  `S.dates[planId]` (ephemer, s.o.) und lösen `render()` aus; `onChange()` behandelt
  beide identisch. Darunter ein Fließtext (`.daymeta-txt`, `fmtFullDate` des gewählten
  Datums) — für heute wie bisher „heute bereits gespeichert…" / „zuletzt <Datum>" /
  „noch nie trainiert", für ein anderes Datum „wird bearbeitet (Speichern überschreibt)"
  bzw. „neue Einheit, noch nicht gespeichert", plus ein `heute`-Link (`data-action="today"`)
  zum Zurückspringen. `curDateFor(planId)` kapselt „`S.dates[planId]` oder heute" und wird
  überall verwendet, wo früher hart `todayISO()` stand (`ensureDraft`, `planRow` fürs
  ↑-Badge, `saveWorkout`). Seit dem direkten Live-Test-Feedback (Teil 2) springt das
  Datum außerdem automatisch auf heute zurück, sobald die Hauptseite von einer anderen
  Ansicht aus **erneut betreten** wird (`nav()`: `S.dates = {}`, wenn `view === 'main'`
  und vorher eine andere View aktiv war) — rückwirkendes Bearbeiten ist als kurzer
  Ausflug gedacht, kein Modus, der über Navigation hinweg hängen bleibt. Reines
  Neu-Rendern innerhalb der Hauptseite (Tippen, Speichern) löst das nicht aus.
- **Plan-/Gewichtsübersicht — eine Karte pro Block, ein einziges CSS-Grid** (`.blk-card`,
  finale Optik vom 22.09.): `viewMain()` fasst aufeinanderfolgende Plan-Positionen mit
  demselben Blockbuchstaben (`grpKey()`/`grpLabel()`) zu einer Karte zusammen; die
  Überschrift zeigt jetzt auch die Sätze („Block A · 3 Sätze" — genommen vom ersten
  Item der Gruppe, Sätze sind seit dieser Runde je Block einheitlich, siehe Abschnitt 7).
  `.blk-card` selbst ist `display:grid;grid-template-columns:1fr auto auto` (Name |
  ↑-Badge | Pille) — **eine** Grid-Spaltenstruktur für die ganze Karte, dadurch sind
  Badges und Pillen über alle Zeilen hinweg automatisch spaltenbündig (Grid berechnet
  pro Spalte die Breite des breitesten Inhalts), ganz ohne feste Pixelwerte. Trenner
  zwischen Übungen sind eigene `<div class="ex-div">`-Elemente (`grid-column:1/-1`),
  **keine** CSS-Sibling-Regel mehr wie früher (`.ex-item + .ex-item`), weil die Übungen
  keine gemeinsamen Wrapper-Divs mehr haben, sondern direkte Grid-Kinder sind.
  Pro Übung: `.nm` (Name fett + Chevron `.chev-ico`, Hinweis darunter dezent) — trägt
  `data-action="toggle-hist"`, **nur** dieser Bereich ist tippbar für die Historie.
  `.bc` ist die Badge-Spalte (↑, falls letztes Mal geschafft — leer sonst, verschiebt
  dadurch nie die Pille daneben; Farbe seit Teil 2 `--acc2` statt `--warn` — Gelb war der
  einzige Nicht-Grün-Ton im Bild und passte nicht). Bei Übungen mit Gewicht folgt `.fp` —
  Wiederholungen × Gewicht **und** der Haken als **ein** Bauteil: `.fp-main` zeigt Wdh.
  als Text + das editierbare Gewichtsfeld (`data-in="weight"`, unverändert) + Einheit
  (`UNITS[unit]`, seit Teil 2 für `s` (Zeit, z.B. Side Plank) ein leerer String statt
  „Sek." — bei einer Plank-Übung ist offensichtlich, dass die Zahl Sekunden meint),
  `.fp-tgl` ist der Haken, per senkrechtem Strich abgetrennt (nur der Pfeil, kein Text
  mehr — siehe Abschnitt 7). Übungen ohne Gewicht (`unit:'x'`) zeigen statt `.fp` nur
  `.reps-plain` (reiner Text, nicht fett, gleiche Größe wie die Wdh.-Angabe in der
  Pille) — auch hier seit Teil 2 ohne unnötige Zusätze: Dead Bugs' `targetReps` in
  `SEED_PLANS` ist jetzt `'10'` statt `'10/S.'` (bei Dead Bugs ohnehin klar, dass man
  beide Seiten macht). Bei
  aufgeklappter Historie hängt `historyBox()` (Kurve + Tabelle, `grid-column:1/-1`) direkt
  unter der jeweiligen Übung im selben Grid — seit der vierten Runde **ohne** Marker-Punkte
  in der Kurve und **ohne** Status-Spalte in der Tabelle (siehe Abschnitt 9, Punkt A).
  „Finisher" gibt es seit der zweiten Runde nicht mehr als eigene Gruppe — beide Pläne
  haben ihn als „C3" in Block C integriert (`js/seed.js`, `SEED_PLANS`).
- **Speichern-Leiste** (`#savebar`, fixiert unten) ersetzt die alte Tabbar/Restbar.
- **Stoppuhr** (seit 21.09., zweite Runde): Icon im Topbar neben dem Zahnrad
  (`data-action="stopwatch"`), von jeder Seite aus erreichbar — nicht an eine bestimmte
  Übung gekoppelt, der Nutzer liest die Sekunden ab und trägt sie von Hand ins
  entsprechende Gewichtsfeld ein (z.B. Side Plank, `unit:'s'`). Zustand lebt in
  `S.stopwatch` (`startedAt`, `elapsed`, `running`), nicht in IndexedDB — bewusst
  flüchtig. Läuft über `setInterval` + `Date.now()`-Differenz weiter, auch wenn das
  Modal geschlossen wird; ein Badge im Topbar (`#swBadge`) zeigt dann die laufende Zeit
  kompakt an. Siehe `swTick()`/`swStart()`/`swPause()`/`swReset()` in `js/app.js`.
- **Zahnrad-Menü** (Modal): „Verlauf" → alle Einheiten (`nav('history')`), dazu Liste
  der Pläne → „Plan bearbeiten", Backup Export/Import, „Demodaten löschen" (nur sichtbar,
  wenn welche existieren) und „Alle Daten löschen". Der Nutzer hat in der zweiten
  Feedback-Runde bestätigt, dass die Verlauf-Liste im Menü als Zugriffspunkt reicht —
  kein separater, prominenterer Einstiegspunkt nötig.
- **Verlauf** (`viewHistory()`, seit der vierten Runde komplett neu — siehe Abschnitt 9,
  Punkt C): keine flache Sitzungsliste mehr. Oben derselbe Plan-Umschalter wie auf der
  Hauptseite (`.daybar`, ebenfalls über `plansOfProfile(S.profile)`, eigener State
  `S.histPlan`, nicht `S.day` — Hauptseite und Verlauf-Seite können unabhängig auf
  verschiedenen Plänen **desselben** Profils stehen), darunter eine
  horizontal scrollbare Chip-Reihe (`.filter-row`/`.fchip`, `HIST_FILTERS`) mit „Letzte
  10" / „Gesamt" / „12/6/2/1 Mon." (`S.histFilter`, `filterSeries()`). Für jede Übung
  des gewählten Plans mit Gewicht (`unit !== 'x'`) **und** vorhandenen Daten eine eigene
  Karte (`.hist-card`): Name + Block-Label, darunter `chartCard()` mit Kurve + Tabelle
  für exakt die gefilterte Punktreihe (bei „Letzte 10" identisch zur Hauptseiten-Historie,
  bei einem Zeitraum-Filter ggf. weniger/mehr Punkte). Tippen auf eine Tabellenzeile
  öffnet `openWorkoutDetail()` für die ganze Einheit dieses Tages — der einzige
  verbliebene Weg zum Löschen einer ganzen Einheit (`deleteWorkout()`), seit die
  Verlauf-Seite keine anklickbare Sitzungsliste mehr ist.

### Wichtige Funktionen in `js/app.js`

- `curDateFor(planId)` — `S.dates[planId]` oder heute; einzige Quelle für „welches Datum
  wird gerade auf der Hauptseite bearbeitet". `S.dates` ist ephemer (nicht in IndexedDB),
  setzt sich beim Reload also immer auf heute zurück.
- `ensureDraft(planId)` — baut `S.draft[planId]` **nur neu auf, wenn sich das Datum
  geändert hat** (`cur._date !== curDateFor(planId)`), sonst bleibt der bestehende Draft
  unangetastet (das ist der Haken-Reset-Fix, siehe Abschnitt 9, Punkt B). Beim Neuaufbau:
  gibt es für das Zieldatum schon ein gespeichertes Workout, werden dessen **eigene**
  Werte geladen (rückwirkendes Bearbeiten); sonst wie bisher Vorbelegung aus
  `lastLog(exId, planId, date)` mit `done:false`.
- `lastLog(exId, planId, beforeDate?)` / `seriesFor(exId, planId)` — schlüsseln
  **ausschließlich** über `planId + exerciseId`, nie über den Block (Absicht, siehe
  Abschnitt 5). `lastLog()` nimmt seit der vierten Runde optional ein `beforeDate`: nur
  Einträge **strikt vor** diesem Datum zählen als „letztes Mal" — wichtig beim
  rückwirkenden Bearbeiten, damit die Einheit am bearbeiteten Datum selbst nicht als ihr
  eigenes „vorheriges Mal" zählt. `seriesFor()` liefert seither auch `id` (Workout-ID)
  je Punkt, für die anklickbaren Zeilen in `chartCard()`.
- `chartCard(chartPts, tablePts, unit, opts)` — Kurve + Tabelle, geteilt zwischen
  `historyBox()` (Hauptseite, Kurve unbegrenzt/Tabelle letzte 10, `opts.clickable`
  weggelassen) und `viewHistory()` (Verlauf-Seite, beide Punktreihen gleich gefiltert,
  `opts.clickable:true` öffnet `openWorkoutDetail()` per Tabellenzeile). `Chart.line()`
  selbst (`js/chart.js`) positioniert Punkte seit Teil 2 nach **Trainingsindex**, nicht
  nach Kalenderdatum (`X(i)` statt `X(t)`, gleichmäßiger Abstand) — direktes
  Live-Test-Feedback: ein ausgelassenes oder zusätzlich eingeschobenes Training soll den
  Kurvenverlauf nicht strecken/stauchen. Die Datumsbeschriftung unten (`fmtDay(t0)`/
  `fmtDay(t1)`) bleibt kalenderecht, nur die Punktabstände dazwischen nicht mehr.
- `filterSeries(pts, filter)` — wendet die Verlauf-Seiten-Filterauswahl auf eine
  `seriesFor()`-Reihe an (`'10'` = letzte 10 Punkte, `'all'` = alles, sonst Monate ×
  30 Tage als grobe Näherung, kein Kalendermonat).
- `saveWorkout()` — loggt **alle** Übungen von `curDateFor(plan.id)` mit Gewicht > 0 oder
  gesetztem Haken, auch unverändert übernommene (siehe Abschnitt 5, Punkt 4).
  Überschreibt einen bereits vorhandenen Eintrag für `planId + Datum` statt einen zweiten
  anzulegen. **Löscht den Draft danach nicht mehr** (nur noch `saveDraft()`) — Haken
  bleiben nach dem Speichern angehakt, ein Reset passiert erst über `ensureDraft()`, wenn
  ein anderes Datum gewählt wird.
- `nextBlock(items)` — schlägt beim Hinzufügen einer Übung im Plan-Editor den nächsten
  Blockcode vor (z.B. „C3" → „C4"). **Bugfix 21.09.:** sucht jetzt rückwärts nach dem
  letzten Eintrag mit auswertbarem Blockcode (`/^[A-Za-z]\d+$/`), statt nur den
  allerletzten Plan-Eintrag anzuschauen. Vorher fiel die Zählung auf „A1" zurück, sobald
  der letzte Eintrag einen nicht passenden Blockcode hatte (genau der Fall war „Finisher"
  am Planende — mit ausgelöst durch den Nutzer-Bugreport, dass neu hinzugefügte Übungen
  „nicht im richtigen Block" landeten).
- `ensureMigration()` — einmaliger Nachzieh-Schritt für Bestandsinstallationen, läuft in
  `init()` **vor** `ensureSeed()` (wichtig, siehe unten). `ensureSeed()` legt
  Übungen/Profile/Pläne nur an, rührt aber nie an bereits vorhandenen — das ist Absicht
  (sonst würden eigene Planänderungen überschrieben), heißt aber auch: Namens-/Block-/
  Sätze-Änderungen an `SEED_PLANS`/`SEED_EXERCISES` erreichen Bestandsnutzer nie von
  selbst. Seit Teil 2 der vierten Runde ist die Migration **versioniert** statt nur
  einmalig (`meta.migration`, Zahl statt Bool-artigem Gate): `have < 1` → alte
  Namens-/Block-/Sätze-Angleichung (22.09., dritte Runde: `renameEx`-Map, „Tag A/B" →
  „Trainingseinheit 1/2", `block`/`targetSets`/`targetReps`/`hint` je Plan-Item mit der
  passenden `SEED_PLANS`-Zeile abgleichen, **nur** wenn der Übungsname exakt matcht);
  `have < 2` → Profile eingeführt: legt „Standard" an, falls es fehlt, und setzt
  `profileId = Standard.id` auf jedem Plan, der noch keins hat; `have < 3` → Profile
  umbenannt (`renameProfile`-Map „Standard"→„Sarah", „Neues Profil"→„Alex", analog zu
  `renameEx`/`renamePlan`, IDs bleiben gleich). Danach `meta.migration = 3`. **Neue
  Migrationsschritte für spätere Runden:** einfach ein weiteres `if (have <
  N)`-Bündel ergänzen und den finalen Wert am Ende erhöhen — alte Bündel laufen für
  Nutzer, die schon auf dem neuesten Stand sind, nicht erneut. **Reihenfolge
  Migration→Seed ist kritisch:** liefe `ensureSeed()` zuerst, würde es z.B. für jeden
  Bestandsnutzer mit noch „Tag A/B" benannten Plänen zusätzlich frische
  „Trainingseinheit 1/2"-Pläne anlegen (Namen matchen ja noch nicht) — Duplikate. Beim
  Testen einer Migration unbedingt eine **alte** IndexedDB simulieren (`indexedDB.
  deleteDatabase('gymlog')`, promise-verpackt, siehe Abschnitt 6, danach von Hand einen
  rohen `indexedDB.open('gymlog', <alte Version>)` mit altem Schema + Testdaten
  reinschreiben) statt nur den Neuinstallations-Pfad zu testen.
- `ensureSeed()` — legt seit Teil 2 zuerst Profile aus `SEED_PROFILES` an (dedupe per
  Name wie bei Plänen/Übungen), dann Pläne aus `SEED_PLANS` (jetzt `[profileName, name,
  rows]`, ein Eintrag mehr als vorher) mit `profileId` der passenden Profilzeile.
- `plansOfProfile(profileId)` — `S.plans.filter(p => p.profileId === profileId)`, einzige
  Stelle, die die flache `S.plans`-Liste nach Profil filtert; überall verwendet, wo
  früher direkt `S.plans` für die Anzeige lief (`viewMain`, `viewHistory`, `openMenu`).
- `switchProfile()` — Details siehe Abschnitt 3 (Profil-Icon).

---

## 4. Demodaten (abgeschaltet seit 23.09., Teil 5)

`ensureDemo()` in `js/app.js` ist seit Teil 5 der fünften Runde ein reines No-op — die
App erzeugt keine fiktive Trainingshistorie mehr, da sie jetzt produktiv genutzt wird.
`DEMO_PROGRESSIONS`, `DEMO_DAYS_AGO` (waren in `js/seed.js`) und `buildDemoWorkouts()`
(war in `js/app.js`) wurden komplett entfernt, da unbenutzt. Alte Installationen, die
noch Workouts mit `demo: true` aus der Zeit vor der Abschaltung haben, können diese
weiterhin über Menü → „Demodaten löschen" rückstandsfrei entfernen (`demoDel()`,
unverändert) — nur die automatische Neuerzeugung ist weg.

---

## 5. Fachliche Festlegungen

1. **Trainingseinheit 1 und 2 sind strikt getrennt.** Historie und Vorbelegung immer über
   `planId + exerciseId`. Betrifft Hip Thrust Maschine, Seated Leg Curl,
   Beinpresse einbeinig — im Test zeigen beide Einheiten tatsächlich unterschiedliche
   Gewichte für dieselbe Übung.
2. **Nur Übungen mit Zusatzgewicht werden protokolliert.** Band Pull-Aparts, Dead Bugs
   (Einheit 1), Side Plank, Hyperextensions (Einheit 2) — `unit === 'x'` bzw. `'s'` bei
   Side Plank, in beiden Fällen ohne Eingabefeld/Haken, nur `.reps-plain`-Text.
3. **Kein automatisches Hochrechnen.** Die Vorgabe im Eingabefeld ist immer exakt das
   letzte Gewicht; der ↑-Marker ist nur ein Hinweis, keine Berechnung.
4. **Speichern loggt immer die ganze Einheit** (seit der Feedback-Runde vom 21.09., löst
   die alte `touched()`-Regel ab): eine Übung mit Gewicht > 0 landet im Verlauf, auch
   wenn nichts geändert wurde — genau dieser Fall bedeutet „gleiches Gewicht, nicht als
   geschafft markiert", also kein ↑-Marker beim nächsten Mal. Nur Übungen ganz ohne
   Gewicht (kein Vorwert, nichts eingetippt) UND ohne Haken werden übersprungen, es gibt
   keine Möglichkeit mehr, eine Übung bewusst „für heute auslassen" zu markieren, ohne
   das Gewichtsfeld leer zu lassen. Versehentlich mitgeloggte Übungen lassen sich über
   Verlauf → Übungskarte → Tabellenzeile antippen → „Löschen" wieder entfernen (löscht die
   ganze Einheit, kein Löschen einzelner Übungen innerhalb einer Einheit).
5. **Haken bleiben nach dem Speichern erhalten** (seit der vierten Runde, siehe Abschnitt 9
   Punkt B): kein automatischer Reset mehr bei jedem Speichern desselben Tages. Ein Reset
   passiert nur noch implizit, wenn `ensureDraft()` ein **anderes** Datum sieht als das im
   Draft gespeicherte `_date` — also beim Wechsel auf ein Datum ohne (oder mit anderem)
   Draft, z.B. an einem neuen Kalendertag oder nach Auswahl eines anderen Datums im
   Datumsfeld/Dropdown.
6. **Rückwirkendes Bearbeiten nutzt dieselbe Hauptseite, keine eigene Ansicht.** Das
   Datumsfeld bzw. Dropdown auf der Hauptseite ist der einzige Mechanismus für „Datum
   ändern" **und** „vergangene Einheit bearbeiten" — bewusste Design-Entscheidung aus
   dieser Runde, um nicht zwei parallele Bearbeitungswege zu pflegen.

---

## 6. Stolperfallen

- **Service Worker beim Entwickeln:** `sw.js` liefert per stale-while-revalidate zuerst
  den Cache. Nach Code-Änderungen im Browser-Pane erst Registrierung und Caches löschen,
  sonst testet man die alte Version:
  ```js
  const rs = await navigator.serviceWorker.getRegistrations(); for (const r of rs) await r.unregister();
  const ks = await caches.keys(); for (const k of ks) await caches.delete(k); location.reload();
  ```
  Für ausgelieferte Updates `const CACHE = 'gymlog-v10'` hochzählen (aktuell v10).
- **Zielgerät Pixel 7a/8:** im Browser-Pane mit `resize_window` auf 412 × 915 testen
  (CSS-Pixel-Viewport beider Geräte in Chrome, DPR 2.625), nicht mehr 375 × 812
  (iPhone-Maß aus dem ersten Umbau). Das Layout ist fluid und braucht dafür keine
  eigene Media Query, aber neue UI-Elemente hier gegenprüfen.
- **Screenshot-Tool manchmal flaky:** vereinzelt kommen gekachelte/doppelte Screenshots
  oder ein `Screenshot timed out`-Fehler zurück, obwohl die Seite korrekt ist (DOM/State
  per `javascript_tool` prüfen bestätigt das). Hilft meist: `tabs_select` auf den
  Ziel-Tab (Fenster nach vorne holen), dann erneut screenshotten. Ebenso können `find`-
  Refs nach einem Klick/Rerender auf einen falschen Koordinatenwert zeigen, ohne einen
  „stale"-Fehler zu werfen — im Zweifel `javascript_tool` zur Zustandskontrolle nutzen
  statt sich auf den Screenshot allein zu verlassen.
- **Demodaten kommen nach dem Löschen nicht zurück** — das ist Absicht (`meta.demoSeeded`).
  Für einen erneuten Vorführzustand während der Entwicklung: `indexedDB.deleteDatabase('gymlog')`
  und neu laden, oder gezielt `DB.clear('meta')` + `DB.clear('workouts')`.
- **Koordinaten im Browser-Pane:** Screenshots kommen teils in doppelter Auflösung zurück,
  Klickkoordinaten beziehen sich aber auf 375 × 812. Im Zweifel `find` + `ref` benutzen;
  nach jedem Rerender sind alte `ref`-IDs ungültig (stale), also nicht wiederverwenden.
- **`confirm()`-Dialoge** (Demodaten löschen, Alle Daten löschen, Backup-Import) werden
  von der Browser-Pane-Automatisierung automatisch abgebrochen, nicht bestätigt. Zum
  Testen dieser Pfade die jeweilige Funktion direkt per `javascript_tool` aufrufen statt
  über den Klick auf den Button.
- **Datum:** `todayISO()` rechnet die Zeitzone heraus, `tsOf()` hängt `T12:00:00` an,
  damit Sommerzeit keine Tagessprünge erzeugt. Beibehalten.
- **`<script src>` ohne Charset kann als Latin-1 statt UTF-8 dekodiert werden.** Pythons
  `http.server` sendet für `.js`-Dateien `Content-Type: text/javascript` **ohne**
  `charset`-Parameter. Laut Spec sollte der Browser dann die Dokument-Kodierung erben
  (`<meta charset="utf-8">`), das griff im Browser-Pane dieser Session aber nicht
  zuverlässig — Sonderzeichen (ä/ü/ß/≤/°/–) kamen als Mojibake zurück (`Ã¤` statt `ä`),
  **inklusive** unsichtbarer Folgefehler: ein String-Vergleich in `ensureMigration()`
  gegen einen mojibake'd geladenen Text schlug lautlos fehl. Fix (22.09., committet):
  `charset="utf-8"` explizit auf jedem `<script src>`-Tag in `index.html` plus
  `@charset "UTF-8";` als erste Zeile in `css/style.css`. Seitdem sauber. Falls je wieder
  Sonderzeichen komisch aussehen: zuerst hier nachsehen, nicht an der eigenen Encoding-
  Vermutung zweifeln.
- **Browser-Pane cacht Ressourcen teils hartnäckig, quer zu `cache:'no-store'`.** In
  dieser Session lieferte derselbe Server-Prozess (auch nach Neustart, auch in neuem Tab)
  für dieselbe URL mal alten, mal neuen Datei-Inhalt — sogar `fetch(url,{cache:'no-store'})`
  bekam manchmal Alt-Content, während ein direkter `fetch()` derselben Datei im selben
  Moment den frischen Inhalt lieferte (per Diff geprüft) — es ist also nicht die Datei
  selbst, sondern spezifisch der `<script src>`-Ladepfad des Browsers, der stale bleibt.
  Erster Versuch: Cache-Buster an die HTML-Dokument-URL selbst hängen (`index.html?nav=
  <eindeutig>`, nicht nur an `<script>`/`<link>`-Pfade) — hilft oft, aber **nicht immer**:
  in Teil 2 dieser Runde blieb ausgerechnet `js/db.js` mehrfach hintereinander stale
  (über Server-Neustart, neuen Tab, `about:blank`-Zwischenschritt, `ctrl+shift+r` hinweg),
  obwohl `app.js`/`chart.js` im selben Ladevorgang bereits frisch waren — die Staleness
  ist also **pro Datei**, nicht pro Seite. Zuverlässigster Fix, wenn der Dokument-Cache-
  Buster nicht reicht: **kurzzeitig** eine Query an das betroffene `<script src>` in
  `index.html` selbst hängen (z.B. `js/db.js?devcachebust1`), testen, danach wieder
  entfernen (nicht committen). Alternative ohne `index.html` anzufassen: die Datei per
  `fetch(url + '?cb=' + Date.now(), {cache:'no-store'})` frisch laden und über
  `new Function(text + '; return <ExportName>;')()` auswerten, dann die Eigenschaften des
  stale globalen Objekts überschreiben (`Object.assign(DB, freshDB)` — funktioniert, weil
  `const DB = (...)()` zwar nicht neu **zugewiesen** werden kann, seine Eigenschaften aber
  schon; bei einer stale `function`-Deklaration auf Top-Level-Scope-Ebene geht sogar
  direktes Neuzuweisen, z.B. `historyBox = function(...) {...}`, weil klassische
  Top-Level-`function`-Deklarationen echte, überschreibbare `window`-Eigenschaften sind).
  **Falle dabei:** Ein bereits fehlgeschlagener `init()`-Lauf mit stale `db.js` kann eine
  offene IndexedDB-Verbindung auf der **alten** Schema-Version hinterlassen (nichts ruft
  `.close()` auf, auch nicht bei einem Fehler) — ein danach erneut versuchtes `DB.open()`
  mit **höherer** `VERSION` hängt dann lautlos im `blocked`-Zustand fest (kein `onblocked`-
  Handler in `db.js`), `await`s laufen nie zu Ende. Einzige Auswege: den Tab **komplett
  schließen** (setzt alle offenen Verbindungen dieser Seite zurück) oder eben der
  Script-Tag-Cache-Buster oben, der von Anfang an verhindert, dass überhaupt ein stale
  `DB.open()` läuft.
- **`indexedDB.deleteDatabase()` ist kein Promise und kann lautlos blockieren.** Läuft
  noch eine offene Verbindung auf derselben Seite (z.B. weil `init()` gerade `DB.open()`
  aufgerufen hat), hängt der Request im `blocked`-Zustand, ohne Fehler zu werfen — ein
  unverpacktes `indexedDB.deleteDatabase('gymlog')` liefert dann scheinbar sofort
  zurück, hat aber nichts gelöscht. Richtig: Promise wrappen (`onsuccess`/`onblocked`/
  `onerror`) **und** vorher auf eine Seite ohne offene DB-Verbindung navigieren (z.B.
  `/manifest.webmanifest`, lädt kein `app.js`), sonst bleibt die Löschung blockiert.

---

## 7. Design-Recherche & finale Optik (umgesetzt, dritte Runde, mehrere Iterationen)

Auf Nutzerwunsch online nach Design-Trends für Fitness-/Trainings-Apps recherchiert
(Dribbble, Mobbin, GitHub-Themen „fitness-tracker", Bento-Grid-Trend 2026). Kernaussagen:
dunkle, fast schwarze Flächen (~#0B0B0F) mit **genau einer** kräftigen Akzentfarbe,
**große Zahlen** für Live-Werte, **Bento-Grid-Sektionen** (abgegrenzte Kacheln, 12–24px
Radius) — deckt sich mit dem Block-Karten-Layout.

**Karten-Optik:** Drei Richtungen als Vergleichs-Mockup gegenübergestellt (Artifact
https://claude.ai/artifact/DEPd9BAV6CWV5CZYDK12Er, privat): Bento Minimal (Akzentfarbe
pro Block), High-Contrast Numeric (sehr große Gewichtszahl, Rest gedämpft) und Soft
Depth (weicher Schatten, heller Verlauf, großer Radius, einfarbig). Entscheidung: **Soft
Depth als Basis**, kombiniert mit der Zahlenhierarchie aus High-Contrast Numeric —
einfarbig geblieben (weiterhin `--acc2`), keine Akzentfarbe pro Block.

**Zeilen-Layout:** Ursprünglich Name+Hinweis/Sätze links, Gewicht rechts, Haken als
eigene Zeile darunter — dem Nutzer zu gequetscht und nicht spaltenbündig (unterschiedlich
breite Elemente je Zeile). Mehrere Iterationen (Artifact
https://claude.ai/artifact/FFhQNS3eiCGeZXfRKwRE2S, privat, 6 Versionen durchlaufen) bis
zur finalen Form:
- Sätze wandern aus der Zeile in die Block-Überschrift („Block A · 3 Sätze") — dafür
  müssen Sätze **innerhalb eines Blocks einheitlich** sein; Ausreißer wurden auf Wunsch
  des Nutzers vereinheitlicht (Beinpresse einbeinig 4→3, Hip Thrust 4→3, Seated Leg Curl
  2–3→3, Hyperextensions 2–3→3, siehe `SEED_PLANS`).
  Wiederholungen und Gewicht zu einer Pille kombiniert („5–8 × 57,5 kg"), nur die
  Gewichtszahl ist ein echtes `<input>`, Wdh./Einheit sind Text.
- Der Haken ist jetzt **in** der Pille integriert, per senkrechtem Strich abgetrennt
  (`.fp-tgl`, eigenes Bauteil mit gemeinsamem Rahmen) — keine eigene Zeile mehr.
- **Ganze Karte ist ein CSS-Grid** (`.blk-card{display:grid;grid-template-columns:1fr
  auto auto}`), nicht mehr Flex pro Zeile — dadurch sind Badge- und Pillen-Spalte über
  alle Zeilen einer Karte automatisch gleich breit (Grid nimmt die Breite des breitesten
  Inhalts je Spalte), ohne feste Pixelwerte. Der ↑-Badge (letztes Mal geschafft) hat eine
  eigene Spalte **vor** der Pille, verschiebt sie dadurch nie, ob vorhanden oder nicht.
- Exemplarisch bei ungetrackten Übungen (kein Gewicht, z.B. Band Pull-Aparts) geprüft:
  Entscheidung „ohne Pille" — nur Text, nicht fett wie ein Wert, sondern **gleiche
  Schriftgröße/-farbe wie die Wdh.-Angabe** in den Pillen der anderen Zeilen (12,5px,
  gedämpft) — macht optisch klar, dass hier nichts editierbar ist. Der Übungsname selbst
  bleibt fett wie überall.
- Mehr Innenabstand pro Übung (13px → 17px) auf Wunsch, wirkte vorher zu eng.
- Wording des Hakens: **nur ein Pfeil-Icon** (↑), kein Text mehr — der Pfeil ist dieselbe
  Metapher wie der bestehende ↑-Badge, spart Platz in der schmalen Pille. Fachlich
  bedeutet der Haken weiterhin nur „soll das Gewicht beim nächsten Mal steigen" (`done`
  im Datenmodell, unverändert).
- Exemplarisch geprüft, dass der Pop-Effekt beim Antippen (Größenänderung per
  `transform:scale`) nichts verschiebt: Animation betrifft nur die Skalierung, kein
  Reflow, plus genug `gap` zu Nachbarelementen — dafür extra als echte, klickbare
  Checkbox im Mockup gebaut statt nur statisch gezeigt.

**Weitere Inhalts-Anpassungen (auf Wunsch, zusammen mit dem Layout):**
- „Tag A"/„Tag B" → „Trainingseinheit 1"/„Trainingseinheit 2".
- „Beinpresse einbeinig (≤90°)" → Name „Beinpresse einbeinig", `≤90°` wandert in den
  Hinweistext. Gleiches Prinzip bei „Kabel-Außenrotation (90/90)" → Hinweis „90/90, …"
  (nicht explizit vom Nutzer genannt, aber dieselbe Systematik — Winkel-/ROM-Angaben in
  Klammern raus aus dem Namen, rein in den Hinweis; Geräte-/Ausrüstungs-Kürzel wie
  „(Maschine)", „(KH)" bleiben im Namen, da Teil der Identifikation, kein Zusatzhinweis).

**Migration für Bestandsinstallationen:** Da `ensureSeed()` nie an vorhandenen Plänen/
Übungen rührt, würden diese Änderungen bei bereits laufenden Installationen (wie der des
Nutzers, die noch „Tag A/B" mit separatem „Finisher"-Block und einer selbst
hinzugefügten Übung hatte) nie ankommen. `ensureMigration()` (siehe Abschnitt 3) holt das
einmalig nach, ohne eigene Ergänzungen des Nutzers anzufassen.

---

## 8. Deployment

Läuft produktiv über **GitHub Pages**: Repo `aschowtjak/gym-log` (öffentlich, enthält nur
Code, keine Trainingsdaten), Pages-Quelle Branch `master`, Verzeichnis `/` (root). Solange
PR #1 offen ist, wirkt sich `git push` auf den Feature-Branch **nicht** auf die live
Seite aus — die baut nur aus `master`. Erst nach dem Mergen von PR #1 nach `master` zieht
GitHub Pages automatisch nach; danach am Handy zweimal öffnen (Service-Worker-Cache, siehe
Abschnitt 6). Wer den neuen Stand vorher testen will: lokal `python -m http.server 8099`
auf dem `block-cards-and-stopwatch`-Branch, oder `gh pr checkout 1`.

Am Handy: https://aschowtjak.github.io/gym-log/ in Chrome öffnen → ⋮ → „App
installieren". Alle Trainingsdaten liegen ausschließlich im Browser des Geräts (IndexedDB).
Backups laufen über Menü → „Backup exportieren" (JSON) — das ist auch der Weg auf ein
neues Handy.

Alternativen, falls das Repo mal nicht die richtige Wahl ist: **Netlify Drop**
(https://app.netlify.com/drop, Ordner reinziehen, sofortige URL, kein Git nötig) oder
lokal im Heim-WLAN (`python -m http.server 8099`, ohne HTTPS aber ohne Installierbarkeit).

---

## 9. Vierte Runde (22.09., Abend): Verlauf/Charts, Haken-Reset, Datum, Verlauf-Seite, Profile (Alex' Plan offen)

### Teil 1

Drei Wünsche aus der Design-Session, diesmal echte Funktionsänderungen statt Styling.
Alle drei sind umgesetzt und im Browser-Pane (412×915) durchgespielt; Details/Codestellen
stehen jetzt direkt in Abschnitt 3 (UI) und Abschnitt 5 (fachliche Festlegungen). Kurz
zusammengefasst, inkl. der Klärungen mit dem Nutzer vor dem Coden:

**A) Verlaufs-Chart entschlackt.** Vorher zur Wahl gestellt (Entwurfs-Artifact mit
Kurve mit/ohne Marker, je simuliert über 5 und 10 Datenpunkte): Nutzer hat sich für
**„nur Linie"** entschieden. Umgesetzt: `js/chart.js` zeichnet keine Punkte/Hit-Targets
mehr (`dots`/`hits` komplett entfernt), `seriesFor()` liefert kein `c`/`label` mehr
(unbenutzt). Die Status-Spalte (✓/✗) ist aus der Tabelle raus. Zusätzlich (Nutzerwunsch
aus derselben Rückfrage, nicht ursprünglich geplant): die Tabelle ist jetzt ein
scrollbares Fenster (`.histtab-wrap`, `max-height:220px`, `th` sticky) statt einer
unbegrenzt wachsenden Liste.

**B) Haken bleiben nach dem Speichern erhalten, Datum editierbar, rückwirkendes
Bearbeiten.** Vor dem Coden geklärt: **ein** Mechanismus für beides, keine getrennte
Ansicht — das Datumsfeld/Dropdown auf der Hauptseite ist zugleich der Editor für
vergangene Einheiten (siehe Abschnitt 3, Abschnitt 5 Punkt 5+6). Kernstück ist
`curDateFor(planId)` + das `_date`-Feld im Draft (`ensureDraft()` baut nur bei
Datumswechsel neu auf) — macht Haken-Persistenz und rückwirkendes Bearbeiten zum
selben Mechanismus, ohne Sonderfälle.

**C) Verlauf-Seite neu.** Vor dem Coden geklärt (alle drei Empfehlungen bestätigt):
ersetzt die bisherige Verlauf-Ansicht im Menü (keine neue Hauptseiten-Sektion), zeigt
alle Übungen des gewählten Plans automatisch als Kartenraster (keine Auswahl/Suche
nötig), Filter „Letzte 10" zählt pro Übung (nicht global). Umgesetzt als
Plan-Umschalter + Filter-Chips + `chartCard()`-Karten pro Übung, siehe Abschnitt 3.
Das frühere „Pläne oben, Charts darunter" aus dem Auftrag wurde als Plan-**Umschalter**
oben auf der eigenständigen Verlauf-Seite interpretiert (nicht als Verschmelzung mit
der Hauptseiten-Gewichtsübersicht) — passt zur Entscheidung, die bisherige Ansicht zu
ersetzen statt die Hauptseite zu verlängern.

Keine offenen Punkte aus Teil 1. Mögliche Folgethemen, die im Gespräch nicht explizit
gefordert, aber durch die Umsetzung nahegelegt wurden (nicht angefangen): Löschen
einzelner Übungen innerhalb einer Einheit (aktuell weiterhin nur ganze Einheit), und ob
der `1-Monat`-Filter mit Kalendermonaten statt „30 Tage" rechnen soll.

### Teil 2 — direktes Live-Test-Feedback, gleicher Abend

Der Nutzer hat Teil 1 im Browser-Pane getestet und direkt danach sechs weitere Punkte
genannt. Fünf sind erledigt, einer ist **offen** (siehe unten).

1. **Kurve nach Trainingsindex statt Kalenderdatum.** Begründung: ein ausgelassenes oder
   zusätzlich eingeschobenes Training verzerrt sonst den wahrgenommenen Fortschritt (großer
   zeitlicher Abstand ≠ großer Gewichtssprung). `js/chart.js`: `X(i)` statt `X(t)`.
2. **Datum springt beim Verlassen der Hauptseite auf heute zurück.** War zuvor absichtlich
   „klebrig" (Datum blieb über Navigation hinweg erhalten, siehe Abschnitt 9 Teil 1, Punkt
   B) — nach dem Live-Test wollte der Nutzer es doch nicht als hängenbleibenden Modus,
   sondern nur als kurzen Ausflug. `nav()` setzt `S.dates = {}` beim Wechsel **auf** `main`
   von einer anderen View. Reines Rerendern (Tippen, Speichern, Plan-Tab wechseln)
   innerhalb der Hauptseite löst das **nicht** aus.
3. **Verlauf-Seiten-Reihenfolge „oben Pläne, darunter Verlauf"** — bereits genauso
   umgesetzt (Plan-Umschalter, dann Filter-Chips, dann Chartkarten); keine Code-Änderung,
   nur zur Sicherheit gegengeprüft (`document.getElementById('app').children`-Reihenfolge).
4. **Side Plank ohne „Sek."-Text, Dead Bugs ohne „/S."** — `UNITS.s = ''` (statt `'Sek.'`),
   `SEED_PLANS`-Zeile für Dead Bugs `'10/S.'` → `'10'`. Für Bestandsnutzer über
   `ensureMigration()` Stufe 1 (Textabgleich) automatisch nachgezogen, sobald sie die
   Übung im selben Plan haben.
5. **↑-Badge nicht mehr gelb.** `.up-badge{color:var(--acc2)}` statt `var(--warn)` — Blau
   ist im Rest der App bereits die etablierte Sekundärfarbe (Block-Überschriften, Chevron),
   Gelb war die einzige fremde Farbe im Bild.
6. **Profile.** Der Nutzer will einen dritten Trainingsplan, dafür aber „echte Profile
   mit Plan-Gruppen" (nicht nur ein dritter Tab): zwei komplett getrennte Sets von
   Trainingsplänen, umschaltbar über ein Icon im Topbar neben Stoppuhr/Zahnrad.
   Datenmodell + Migration + UI: neuer `profiles`-Store, `plans.profileId`, `⇄`-Icon mit
   Badge, `switchProfile()` zyklisch durch `S.profiles` (siehe Abschnitt 2/3). Die beiden
   Profile heißen **Sarah** (Sarahs bisherige zwei Pläne) und **Alex** (noch ohne Plan,
   siehe Teil 3 unten).

### Teil 3 — Profile benannt + Auswahl gemerkt, gleicher Abend

Direktes Folge-Feedback zu Teil 2, Punkt 6:

7. **Profile umbenannt.** „Standard" → „Sarah", „Neues Profil" → „Alex". `SEED_PROFILES`
   in `js/seed.js` angepasst; für Bestandsinstallationen (die schon mit den alten Namen
   liefen) eine neue Migrationsstufe `have < 3` in `ensureMigration()`: `renameProfile`-Map
   nach demselben Muster wie `renameEx`/`renamePlan`, benennt vorhandene Profile anhand
   ihres **alten** Namens um, IDs (und damit `plans.profileId`-Referenzen) bleiben
   unverändert. `meta.migration` jetzt bei `3`. Getestet: sowohl der Upgrade-Pfad (alte
   DB mit „Standard"/„Neues Profil") als auch der Neuinstallations-Pfad (SEED_PROFILES
   direkt mit den neuen Namen) enden bei genau zwei Profilen „Sarah"/„Alex", keine
   Duplikate — die drei Migrationsstufen laufen bei einer komplett leeren DB in einem
   Rutsch hintereinander (Stufe 2 legt „Standard" testweise an, Stufe 3 benennt es im
   selben `ensureMigration()`-Aufruf sofort in „Sarah" um, bevor `ensureSeed()` danach
   prüft, ob der Name schon existiert).
8. **Zuletzt gewähltes Profil bleibt über Neustarts hinweg aktiv.** War bisher ephemer
   (`S.profile`, Default immer das erste Profil). Jetzt in `meta.profile` persistiert:
   `switchProfile()` schreibt die gewählte `profileId` weg, `init()` liest sie und
   verwendet sie **nur**, wenn die ID noch zu einem existierenden Profil gehört (sonst
   Fallback aufs erste Profil — schützt z.B. gegen ein durch Backup-Import verändertes
   Profil-Set).

Kein neuer offener Punkt aus Teil 3.

### Teil 4 (23.09.): Alex' Trainingsplan geliefert — Integration war der nächste Auftrag

Der Nutzer hat direkt danach Alex' kompletten Trainingsplan geschickt (zwei Tage,
„Kraft und Sehne" / „Power") und darum gebeten, für die **nächste Session** ein
Übergabedokument + Prompt vorzubereiten, statt in dieser Session weiterzumachen. Die
Integration ist Teil 5 (unten) derselben Runde, in der nächsten Session.

### Teil 5 (23.09., zweite Session): Alex' Plan eingetragen, Demodaten abgeschaltet

Vor dem Eintragen mit dem Nutzer geklärt (`AskUserQuestion`, da echter Trainingsplan-
Inhalt):

1. **Block-Codes** `1/2/3` → `A`/`B`/`C` (also `A1–A3`/`B1–B3`/`C1–C3`), analog zu
   Sarahs Schema.
2. **„Big 3 im Wechsel"** (Tag A, Block 1): als **eine Sammel-Zeile** eingetragen
   (`targetReps: '10 s'`, Hinweis „Wechsel aus drei Übungen, 1 Übung pro Satz"), keine
   drei Einzelübungen — der Nutzer hat sich explizit dagegen entschieden, die drei
   Einzelübungen zu benennen.
3. **Kontrastpaar „Beinpresse → Box Jump/Jump & Reach"** (Tag B, Block 1): als **zwei
   eigene Plan-Zeilen** eingetragen (Beinpresse 3×6–8, „Box Jump / Jump & Reach" 3×3),
   der Kontrastpaar-Bezug steht nur im Hinweistext beider Zeilen.
4. **Bulgarian Split Squat:** „16" war ein Tippfehler in der Rohtabelle, korrekt ist
   **3 × 15**. Der Nutzer hat außerdem klargestellt: **„pro Seite"/„beidseitig" wird bei
   keiner Übung im Hinweistext extra vermerkt** — das ist bei allen Übungen selbstver-
   ständlich (gilt also auch für Pallof Press: `targetReps: '10'`, kein „/S."-Zusatz,
   analog zur Dead-Bugs-Vereinfachung aus Runde 4 Teil 2).
5. **Plannamen:** „Kraft und Sehne" / „Power", ohne Wochentag-Bezug (Nutzer: „das
   übernehme ich selbst").
6. **Sätze-Konflikt Tag A, Block 1:** Rohtabelle hatte dort uneinheitliche Sätze
   (Beinpresse 4, Bankdrücken flach 3, Big 3 6) — bricht die Block-Header-Konvention
   (**ein** Sätze-Wert pro Block, siehe Abschnitt 3/7). Nutzer-Entscheidung: **alles auf
   3 Sätze vereinheitlicht** (wie schon bei Sarahs Ausreißern in Runde 3), Beinpresse
   also 3×15 statt 4×15, Big 3 mit `targetSets: '3'` statt der ursprünglichen 6.
7. **Demodaten grundsätzlich abgeschaltet** (nicht nur einmalig gelöscht) — der Nutzer
   trainiert jetzt produktiv, `ensureDemo()` soll nie wieder welche erzeugen. Siehe
   Abschnitt 4.

**Neue Übungen in `SEED_EXERCISES`** (unit nach Kontext: `kg` wo Gewicht gehalten/
gestemmt wird, `x` wo rein Körpergewicht/Sprunghöhe zählt, `s` bei „Big 3" als
zeitbasierte Sammelübung): `Bankdrücken flach`, `Big 3 im Wechsel` (s), `Bulgarian
Split Squat mit Kurzhanteln`, `Latzug am Kabel`, `Beinbeuger sitzend`, `Hip Thrust`
(ohne „Maschine" — Hinweis „Langhantel oder Maschine", bewusst getrennt von Sarahs
`Hip Thrust Maschine`), `Einbeiniges Wadenheben`, `Sprung mit Kurzhanteln oder Trap
Bar`, `Schrägbank 15–30°`, `Pallof Press`, `Box Jump / Jump & Reach` (x, ein
gemeinsamer Eintrag für die im Plan genannte Alternative), `Y-Raises`. Für Übungen,
die inhaltlich zu bestehenden Katalogeinträgen passen, wurden **keine** neuen Zeilen
angelegt, sondern der vorhandene Eintrag wiederverwendet: `Beinpresse` (generisch,
schon im Katalog), `Kabel-Außenrotation`, `Kabelrudern` (für „Rudern am Kabel"),
`Hyperextensions`, `Bizepscurls (KH)` (für „Bizeps-Curls mit Kurzhanteln`) — Sätze-/
Wiederholungs-/Hinweis-Angaben unterscheiden sich weiterhin pro Plan-Zeile, nur die
Katalog-Übung (Name/Einheit) ist geteilt.

**Wichtig — `unit: 's'` hat ein editierbares Feld, keinen reinen Text.** Beim Umsetzen
kurz missverstanden: Abschnitt 5 Punkt 2 (alte Fassung) las sich, als hätte `unit: 's'`
(wie Side Plank) kein Eingabefeld — tatsächlich ist im Code (`planRow()` in `js/app.js`)
`tracked = unit !== 'x'`, also **nur** `unit: 'x'` ist reiner Text ohne Feld; `'s'`
bekommt wie `'kg'` ein editierbares Feld samt Haken, nur der Einheitentext daneben ist
leer (`UNITS.s = ''`). „Big 3 im Wechsel" hat entsprechend ein Eingabefeld (der Nutzer
trägt dort z. B. per Stoppuhr gestoppte Sekunden ein, wie bei Side Plank), `targetReps`
wird für `s`/`x`-Übungen ohnehin nicht angezeigt (nur `kg` bekommt das „Reps ×"-Präfix
vor dem Feld, siehe `planRow()`).

**Kein neuer Migrationsschritt nötig:** Alex' Profil existierte schon
(`ensureMigration()` hat es in einer früheren Runde angelegt), `ensureSeed()` legt
fehlende Pläne für ein bestehendes Profil normal nach, ohne dass `meta.migration`
erhöht werden muss. `SEED_VERSION` trotzdem 4→5 erhöht (Konvention: hochzählen, wenn
neue Startdaten nachgeliefert werden).

**Getestet** (Browser-Pane, 412×915, alte IndexedDB vorher per
`indexedDB.deleteDatabase('gymlog')` gelöscht, SW-Cache geleert, siehe Abschnitt 6):
Profil-Umschalter beide Richtungen, beide Alex-Pläne zeigen korrekt gruppierte Block-
Karten (A/B/C, je „· 3 Sätze"), „Big 3 im Wechsel" zeigt ein Eingabefeld ohne
Einheitentext, „Box Jump / Jump & Reach" und „Hyperextensions" zeigen korrekt nur
Text ohne Eingabefeld (unit `x`), Speichern + Verlauf-Seite funktionieren für Alex'
Pläne, Sarahs Pläne/Daten sind unverändert. Test-Workout danach wieder gelöscht
(`DB.clear('workouts')`), damit keine Fake-Trainingsdaten liegen bleiben. `sw.js`-
`CACHE` auf `gymlog-v11` hochgezählt.

Kein offener Punkt aus Teil 5. Nächster Schritt laut Nutzer: Deployment/Test **am
Handy** (Abschnitt 8), aber erst nach seiner ausdrücklichen Bestätigung — noch nicht
angefragt in dieser Session.

---

## 10. Sechste Runde (28.09.): Sarahs neuer Plan mit Phase 1/2, Ausführungs-Tipps

Branch `sarah-phases` (von `master` nach dem Merge von PR #1). Mit dem Nutzer geklärt
(Entwurf: https://claude.ai/artifact/AgWuNqBRP2PvH8WTmroDRs):

- **Phasen pro Profil.** Plan-Items tragen neben den Grundwerten (= Phase 1) optional
  `p2: {targetSets, targetReps, hint}`; die aktive Phase liegt in `profile.phase`.
  `specOf(it)` liefert die Werte der aktiven Phase und wird überall statt der direkten
  Felder benutzt (Zeile, Block-Kopf, Plan-Editor). Profile ohne `p2`-Items (Alex) haben
  keine Phasen und keinen Chip. Umschalten über den **Phasen-Chip** links neben dem Datum
  (Nutzerwahl statt Sofort-Schalter, weil die Phase nur alle paar Wochen wechselt).
  Workouts speichern `phase`; Gewicht/Verlauf bleiben phasenübergreifend **eine Kurve**.
- **Block-Kopf zeigt die Satz-Spanne** über alle Übungen des Blocks (`setsRange()`,
  „2 + 2–3 → 2–3 Sätze") — Nutzer: „2–3 Sätze sind überall in Ordnung".
- **Ausführungs-Tipps** in `TIPS` (`js/seed.js`, je Profilname → Übungsname, statisch,
  nicht in IndexedDB). `ph` markiert phasenspezifische Tipps (andere Phase blass).
  Info-Knopf (SVG-„i" in hellblauem Kreis) hängt per `.nw`-Nowrap am letzten Wort des
  Namens, damit Chevron + Knopf nie allein umbrechen.
- **Plannamen** „Tag A"/„Tag B" mit neuem Feld `plan.subtitle` (zweizeiliger
  Tagesumschalter), auch für Alex. `ensureSeed()` dedupliziert Pläne jetzt pro Profil
  (Namen wiederholen sich). Plan-Editor hat ein Untertitel-Feld.
- **Seated Leg Curl an Tag B** ist eine eigene Übung („Seated Leg Curl „2 hoch, 1
  runter““), damit ihr Verlauf nicht mit dem beidbeinigen Curl vermischt wird.
- **Migration Stufe 4:** baut Sarahs Pläne an Ort und Stelle um (gleiche `planId` →
  Verlauf bleibt für Übungen, die im Plan bleiben), benennt alle Pläne um, benennt
  „Face Pulls"/„Woodchopper" im Katalog um, setzt `Sarah.phase = 1`. Workouts werden nie
  angefasst. Stufe 1 benennt nur noch Pläne **ohne** `profileId` um (sonst würde ein
  Backup-Import, der `meta.migration` zurücksetzt, die neuen „Tag A/B" wieder umbenennen).
  `ensureDraft()` ergänzt fehlende Übungen im Draft, statt bei gleichem Datum abzubrechen.
- Getestet im Browser-Pane (412×915): alte Version mit echten Testeinheiten → Update →
  4 Einheiten erhalten, Gewichte laufen weiter, keine Duplikate; Neuinstallation; Phase
  wechseln/speichern; Info-Blatt; Alex unverändert; Plan-Editor speichert beide Phasen.
  `sw.js` → `gymlog-v12`, `SEED_VERSION` 6.

### Teil 2 (28.09., Folge-Feedback): Info-Knopf raus, Reiter, ruhigere Zeilen

Nutzer-Feedback nach dem Live-Test: Zeilen unterschiedlich hoch, Info-Knopf frisst Platz.
Umgesetzt (beides per Rückfrage bestätigt):
- **Info-Knopf entfernt**, Tipps stecken im aufklappbaren Bereich (`expandBox()` ersetzt
  `historyBox()`): gibt es Tipps **und** Verlauf, zwei Reiter „Ausführung | Verlauf"
  (`S.expTab`, persistiert in `meta.expTab`, Default „Ausführung"). Übungen ohne Gewicht,
  aber mit Tipps (Einbeinstand, Dead Bugs, Hyperextensions bei Sarah) sind jetzt ebenfalls
  aufklappbar und zeigen nur die Tipps; ohne Tipps (Alex) nur den Verlauf wie bisher.
- **Einheitliche Zeilenhöhe:** `.nm{min-height:64px}` (Platz für Name + eine Hinweiszeile),
  Innenabstand 17→12px. Nur umbrechende Namen/lange Hinweise (v. a. Alex) machen Zeilen höher.
- **Schmalere Gewichtspille:** Eingabefeld 58→50px (reicht für „999,5"), Haken 38→34px,
  weniger Innenabstand — Pille 179→162px, mehr Platz für Namen.
- `sw.js` → `gymlog-v13`. Merge-Freigabe: `.claude/settings.local.json` erlaubt
  `Bash(gh pr merge *)` (gitignored, nur lokal).

## 11. Siebte Runde (02.10.): Alex' neuer Plan mit Phase 1/2

- **Neuer Plan für Alex** (Tag A „Kraft und Sehne“, Tag B „Power“) in `SEED_PLANS`, **ohne
  Hinweistexte** (Nutzerwunsch). Nur die Beinpresse hat Phase-2-Werte (Tag A 3×12→8 / 3×6–8,
  Tag B 3×6–8 / 3×4–5), dadurch bekommt Alex automatisch den Phasen-Chip (`hasPhases`).
- **Gewichte bleiben erhalten:** Verlauf hängt an planId + exerciseId. Migration Stufe 5 baut
  Alex' Pläne an Ort und Stelle um (gleiche planIds) und **benennt Übungen um statt neue
  anzulegen** (kurze Namen, Nutzerwunsch): Bulgarian Split Squat mit Kurzhanteln → „Bulgarian
  Split Squat“, Einbeiniges Wadenheben → „Wadenheben einbeinig“, Schrägbank 15–30° →
  „Schrägbankdrücken“, Kabelrudern → „Rudern am Kabel“, Bizepscurls (KH) → „Bizepscurls“,
  Trizepsdrücken (Kabel) → „Trizepsdrücken“. Setzt `Alex.phase = 1`.
- **Austausch:** Tag A C2 Trizepsdrücken statt Kabel-Außenrotation; Tag B A2 „Jump Squats“
  (neu, kg) statt Box Jump; Block B Tag B = Schrägbankdrücken → Pallof Press →
  Kabel-Außenrotation (3×12–15, dieselbe Übung wie bei Sarah); „Sprung mit Kurzhanteln oder
  Trap Bar“ fällt raus (bleibt im Katalog, Verlauf in den Workouts).
- **Hyperextensions mit Gewicht** (unit `x` → `kg`) — gilt für Sarah und Alex (geteilte Übung).
- Big 3: 6 Sätze × 10 s (Block A zeigt daher „3–6 Sätze“).
- **Profil-Badge** im Topbar zeigt nur noch einen Buchstaben („A“/„S“), `min-width` für runde Form.
- **Prüfen immer in Pixel-8-Auflösung: 412 × 915 CSS-Pixel** (1080×2400 bei DPR 2,625).
  Im Browser-Pane per `resize_window 412×915`; für den Nutzer gibt es `dev/pixel8.html`
  (App im iframe, Drehen, Skalieren, Desktop-Scrollleiste ausgeblendet, damit die volle
  Breite wie am Handy ankommt). Aufruf: `http://localhost:8099/dev/pixel8.html`.
- **Pillen kartenübergreifend bündig:** `.blk-card` hat `grid-template-columns: 1fr auto
  minmax(167px,auto)`. Vorher war die Pillenspalte `auto` und jede Karte richtete sich nach
  ihrer längsten Wdh.-Angabe → Pillen um bis zu 18px versetzt. 167px = „12 → 8 ×“ (breiteste).
- `SEED_VERSION` 7, `sw.js` → `gymlog-v14`.
- Getestet (412×915): alter Stand mit Alex-Einheiten → Migration: gleiche planIds, alle
  Gewichte der verbliebenen Übungen als „letztes Mal“ vorhanden, keine doppelten
  Übungsnamen; Sarahs Hyperextensions mit Gewichtsfeld; Badge „A“/„S“; keine Konsolenfehler.

## 12. Achte Runde (31.12.): Automatisches Speichern

- **Anlass:** Bei Sarah fehlten alle Einheiten. Wahrscheinliche Ursache: Eingaben lagen nur im
  Draft, der Knopf „Einheit speichern“ wurde nicht gedrückt, am nächsten Tag baute
  `ensureDraft()` den Draft neu auf und verwarf sie.
- **`persistDraft(planId)`** schreibt den Draft als Einheit für `draft._date` (nicht „heute“).
  `autosave()` ruft es bei jeder Gewichts-/Haken-Änderung auf, ohne `render()` (Fokus);
  `updateSaveState()` zieht Knopf, Statuszeile und Datumsliste nach.
- Einträge zu Übungen, die nicht mehr im Plan sind, und die Phase vergangener Einheiten
  bleiben beim Nachbearbeiten erhalten. Alles geleert → Einheit wird entfernt.
- **`rescueDrafts()`** übernimmt einmalig (`meta.draftRescue`) alte, nie gespeicherte Drafts.
- `visibilitychange`: kommt die App an einem neuen Tag aus dem Hintergrund, wird neu gerendert.
- `saveDraft()` ohne Verzögerung, `DB.run` löst erst bei `tx.oncomplete` auf,
  `navigator.storage.persist()` beim Start. `sw.js` → `gymlog-v15`, Precache mit
  `cache: 'reload'` (umgeht den HTTP-Cache von GitHub Pages).
