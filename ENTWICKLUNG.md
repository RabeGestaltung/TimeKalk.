# TimeKalk – Entwicklungsnotizen

Diese Datei liegt im GitHub-Repository und im Artifact „zeiterfassung-offline“, damit jede neue Sitzung sie wiederfindet.

## Wo der Code liegt

- **Quelle (hier wird gearbeitet):** GitHub-Repository `RabeGestaltung/TimeKalk.` (früher `TimeCalc.`), Zweig `main`, Datei `index.html`.
- **Spiegel in Claude:** Artifact „zeiterfassung-offline“ (Slug `48cb862b-317a-4631-8ceb-18a4cb3c12c7`, https://claude.ai/artifact/9zN8MxVeMznRFcXE8q6zQe). Hier läuft die App im Claude-Viewer und als Claude-Desktop-App.
- **Nicht mehr pflegen:** Artifact „zeiterfassung-desktop“ (`94e88db2-4560-45cc-82a5-1552a8ea67f9`). Am 11.12.2026 war es identisch mit dem Spiegel.
- `desktop.html` im Repository ist nur noch eine Weiterleitung auf `index.html`.

## Arbeitsablauf

1. Repository klonen und `index.html` bearbeiten.
2. Mit Playwright in zwei Größen testen: Handy (390×844) und Desktop (1440×900).
3. Commit auf den Zweig **`entwicklung`** und pushen. Dieser Zweig wird von Netlify nicht gebaut (siehe `netlify.toml`, Regel `ignore`) und kostet keine Credits.
   - **Live stellen nur auf Wunsch des Inhabers:** `entwicklung` in `main` mergen und pushen. Nur ein Push auf `main` löst einen Netlify-Deploy aus.
   - Reine Notiz-Änderungen direkt auf `main` bekommen `[skip netlify]` in die Commit-Nachricht, damit Netlify sie nicht veröffentlicht.
   - GitHub Pages veröffentlicht `main` ebenfalls, das ist kostenlos.
4. **Artifact mitziehen:** `index.html` mit `publish_files` als `index.html` ins Artifact laden, `ENTWICKLUNG.md` ebenfalls. Vorher `list_files` aufrufen. Der Artifact-Server setzt beim Speichern eine Hülle um die Datei (`<!doctype html><html><head><meta charset=utf8>…<body>` vorne, `</body></html>` hinten). Liest man die Datei aus dem Artifact zurück, muss man diese Hülle vor dem Commit wieder entfernen.
5. Die Änderung unten im Änderungsprotokoll eintragen.

## Aufbau der App

- **Eine Codebasis für Handy und Desktop.** Die Mobil-Ansicht ist der Standard. Ab 900 px Breite schaltet `@media (min-width: 900px)` (ca. Zeile 689) auf eine Desktop-Ansicht mit Menüleiste oben um. Der Knopf „Mehr“ (`#dtopMore`) öffnet dort dasselbe Seitenmenü wie auf dem Handy, darüber erreicht man Verbrauchsgegenstände, Aufmaß, Papierkorb und Hilfe. Weitere Anpassungen stehen in `@media (max-width: 640px/899px)`.
- **Bereiche (Variable `view`):** timer (Zeiterfassung), projects, customers, calendar, photos, params (Keywords), consumables, aufmass, settings, trash, restore, help; dazu Kalkulation und Restaurierung.
- **Speicherung:** lokal im Browser
  - IndexedDB-Datenbank `zeitprotokoll` (Version 1)
  - localStorage-Schlüssel: `zeit_mt`, `zeitsync_conf`, `zeitsync_dev`, `zeitsync_img`, `zeitsync_noimg`, `zeitsync_notice`, `zeitsync_probe`
- **Cloud-Sync:** optional, über einen Cloudflare Worker (`https://timecalc.<name>.workers.dev`) mit R2-Speicher und Bearer-Schlüssel. Er wird in den Einstellungen eingetragen. Ohne Sync läuft die App vollständig offline.
- **Als App installierbar:** `apple-mobile-web-app-capable`, Titel „TimeKalk“, Icons sind eingebettet.

## Eigenheiten des Claude-Viewers (wichtig)

- Der Viewer sperrt **Browserfenster**: `alert`, `confirm`, `prompt` und `window.print` tun dort nichts, `confirm` gibt sofort „Nein“ zurück. Deshalb **immer** `uiAlert(text)`, `uiConfirm(text, knopf, rot)` und `uiPrompt(text, wert)` verwenden. Alle drei liefern ein Promise.
- **Downloads** nie selbst per `<a download>` auslösen, sondern immer über `saveFile(dateiname, blob)`. Das nutzt im Viewer die Freigabe `downloads` und sonst einen normalen Link. Erlaubte Endungen sind u. a. json, csv, html, pdf, txt.
- **Drucken** läuft über `printOffer()`: In der installierten Desktop-App öffnet es den Druckdialog. Im Viewer wird das Angebot als HTML-Datei gespeichert, die man dann öffnet und druckt.
- **Popups/neue Fenster** (`target="_blank"`, `window.open`) sind im Viewer gesperrt. Davon betroffen ist der Knopf „In Google Maps suchen“ beim Kunden. In der installierten Desktop-App öffnen Links, die man selbst anklickt.
- **Freigaben (Capabilities):** `downloads`, `desktop`. Neue Freigaben zuerst mit `declare_capabilities` setzen, dann den Code veröffentlichen, der sie nutzt.
- **Desktop-App:** In den Einstellungen unter „Daten“ erscheint in der Claude-Desktop-App der Punkt „Als Desktop-App installieren“ bzw. „Desktop-App öffnen“. Im installierten Fenster setzt die App das TimeKalk-Symbol (aus `apple-touch-icon`).

## Navigation und Startseite
- **Handy (< 900 px):** `mbarHtml()` baut die Leiste unten, `renderCtrlMob()` füllt den Mittelknopf (`#mbC`) und die Zeit-Kapsel (`#actions`). Die `data-act`-Namen der Knöpfe (start, pause, stop, save, draft-delete, manual-cancel) sind dieselben wie am Desktop.
- **Desktop (≥ 900 px):** Seitenleiste `#side` aus `renderSide()`; die alte obere Leiste `.dtop` ist ausgeblendet, oben bleibt nur die Suche. Start-Knopf unten rechts wie bisher (`renderCtrl()`).
- **Optionen-Menü:** Neue Hinzufügen-Knöpfe in `PM_ADD` eintragen, dann landen sie automatisch im Menü. Sortieren kommt aus `sortBarHtml()`.
- **Achtung:** `applyTheme()` gibt es schon (erzwingt die helle Darstellung). Das Farbkonzept heißt deshalb `applyAccent()`.
- **Startseite:** `homeHtml()`, Kachel-Katalog `HW`, Speicherung in `prefs.home` als `[{id, w}]`. Neue Kachelarten in `HW` und `homeTile()` ergänzen.

## Regeln

- Mobil zuerst: Jede Änderung muss auf dem Handy funktionieren. Danach auf dem Desktop prüfen.
- Eingabefelder mindestens 16 px groß, sonst zoomt iOS beim Antippen.
- Dunkelmodus (`body.dark`) bei neuen Elementen mitdenken.
- Bedienoberfläche auf Deutsch.

## Offene Punkte (Stand 11.12.2026)
- **Karte im Kundenkontakt:** Mit Runde 28 über Mapbox umgesetzt. Offen ist nur, dass es live erst nach dem Livegang (main) läuft.
  - Im Mapbox-Konto muss der Token auf die Web-Adressen der App beschränkt sein (ticalc.netlify.app, rabegestaltung.github.io). Niemals einen `sk.`-Token annehmen.
- **Hosting:** Netlify ist mit dem Repository verbunden und veröffentlicht nur `main`. GitHub Pages veröffentlicht `main` zusätzlich, vermutlich unter https://rabegestaltung.github.io/TimeKalk./ (nicht geprüft).
  - Am 11.12.2026 hatte das Netlify-Konto keine Credits mehr. Deshalb wird nur noch auf Wunsch live gestellt (Zweig `entwicklung`).
  - Das alte Vercel-Projekt (Stoppuhr-Prototyp aus dem gelöschten `TimeKalk.Tool`) sollte im Vercel-Dashboard gelöscht werden.
- **Zweig `neue-version`:** Er ist veraltet, und alles daraus steckt in `main`. Er muss von Hand auf GitHub gelöscht werden, weil der Git-Proxy der Claude-Sitzung das Löschen von Zweigen verweigert.

## Änderungsprotokoll

- 2026-12-11: Arbeitsgrundlage eingerichtet. Hauptversion festgelegt, diese Notizen angelegt. Am Code wurde nichts geändert.
- 2026-12-11: Desktop zuverlässig gemacht. Neuer Knopf „Mehr“ in der oberen Leiste, weil Aufmaß, Papierkorb und Hilfe dort sonst nicht erreichbar waren. Eigene Hinweis-, Rückfrage- und Eingabefenster ersetzen die im Viewer gesperrten Browserfenster (14 Hinweise, Kunde löschen, Adresse hinzufügen, Werteingabe). Downloads (Sicherung, Tagessicherung, Auswertung) laufen jetzt über die Freigabe. Drucken des Angebots funktioniert in der Desktop-App, im Viewer wird es als Datei gespeichert. Neuer Punkt „Als Desktop-App installieren“ in den Einstellungen.
- 2026-12-11: GitHub-Repository aufgeräumt und auf den Stand des Artifacts gebracht. `README.md` enthielt nur eine alte, fremde HTML-Seite und ist jetzt eine kurze Beschreibung. `desktop.html` war eine Kopie und leitet jetzt nur noch weiter. Diese Notizen sind dazugekommen. Ab jetzt ist das Repository die Quelle.
- 2026-12-11: Repository von `TimeCalc.` in `TimeKalk.` umbenannt. Das alte `TimeKalk.Tool` (Vercel-Prototyp) wurde gelöscht. Veröffentlicht wird über GitHub Pages.
- 2026-12-11: Zweig `entwicklung` eingeführt und `netlify.toml` angelegt. Netlify baut nur noch `main`, damit Credits nur beim gewollten Livegang verbraucht werden.
- 2026-12-11: Neues Design im Apple-Stil (grau-weiß, Glas-Leisten, runde Karten, graue Eingabefelder). Drei-Striche-Menü entfernt. Handy: Hauptleiste unten mit Zeiterfassung/Start in der Mitte, drei frei wählbare Plätze (Einstellungen › Hauptleiste, `prefs.mbar`) und „Mehr“ mit allen Bereichen. Desktop: alle Bereiche oben in der Leiste, Zahnrad links. Neue Startseite „Home“ (Standardansicht) mit Kacheln (`prefs.home`), Bearbeiten per langem Drücken wie beim iPhone (wackeln, ziehen, entfernen, Größe) oder unter Einstellungen › Startseite.
- 2026-12-11: Leisten wie im Vorbild „dunkle Kapsel“: am Handy unten (aktiver Bereich als weiße Pille mit Namen, runder Zeit-Knopf in der Mitte), am Desktop oben (Symbole, aktiver Bereich mit Namen). Farbkonzept unter Einstellungen › Allgemein (`prefs.theme`, CSS-Variablen `--accent`, `--accent-on`, `--accent-soft`, `--link`, gesetzt in `applyAccent()`). Kachel „Heute“ entfernt; die Kachel Zeiterfassung startet nicht mehr direkt, sondern öffnet die Zeitseite. Stückzahl als Lineal, Projektstatus mit Symbolen (`STATUS_ICO`, `statusChip()`), Ordnerkarten mit Chips im Stil der Startseite.
- 2026-12-11: Leiste unten wieder hell. Optionen-Knopf (drei kürzer werdende Striche) ersetzt Sortier-Pfeile, Drei-Punkte-Menüs und Hinzufügen-Knöpfe: `pageMenus()` sammelt nach jedem Rendern die Aktionen der Seite (`PM_ADD`, `sortBarHtml`-Daten, Ansicht, `.dots-btn`) und zeigt sie als Popup-Menü (`pmOpen`). Desktop: Seitenleiste `#side` (`renderSide()`, einklappbar über `prefs.sideMini`, Unterpunkte für Projekte, Kunden, Einstellungen) statt der oberen Leiste. Radien überall deutlich kleiner (strengere Formsprache).
- 2026-12-11: Alle Seiten geprüft und an die Startseite angeglichen. Farbpalette Kobalt `#2457D6`, Sky, Mist, Ivory und Charcoal (CSS-Variablen `--cobalt`, `--sky`, `--mist`, `--ivory`, `--charcoal`, `--fill`, `--tile-line`). Hintergrund bleibt grau, Kacheln bleiben weiß.
  - **Kein Grün mehr:** Start/Weiter sind Kobalt, Pause ist Charcoal. „Geliefert“ ist Charcoal, und die Ordnerfarben Grün und Türkis sind ersetzt. Das Farbkonzept „Grün“ ist entfernt; wer es gewählt hatte, bekommt Kobalt.
  - **Standard-Farbkonzept:** „Kobalt“. „Grau-Weiß“ heißt jetzt „Charcoal“, „Blau“ heißt „Sky“ (die IDs bleiben).
  - **Kopfzeile von Projekt und Ordner:** Der Titel wird nicht mehr abgeschnitten, sondern getrennt. Der Optionen-Knopf steht neben dem Titel, nicht im Titel. Der Titel ist nicht mehr in Großbuchstaben.
  - **Listen in Kacheln:** Arbeitsschritte, Hilfe und leere Hinweise sind Zeilen mit Trennlinie statt Kasten im Kasten. Zeit und Stückzahl erscheinen als Chips.
  - **Knöpfe in Kacheln:** Chips, Segmente und Hinzufügen-Knöpfe sind grau oder getönt statt umrandet. Kundenkopf, Kalkulationsleiste, Sprachauswahl, Farbkonzept und Reihenfolge-Chips sind vereinheitlicht.
  - **Startseite:** Kachel-Titel ohne Punkt, damit „Zeiterfassung“ nicht mit dem Symbol kollidiert.
  - Alle Regeln stehen im CSS-Block „Runde 5“ am Ende von `<style>`.
- 2026-12-11: Radien überall kleiner. Neue Variablen: `--r-tile` 8px für Kacheln, Dialoge und Leisten, `--r-ctl` 6px für Felder und Knöpfe, `--r-chip` 4px für Chips. Die Regeln stehen im CSS-Block „Runde 6“.
  - **Datei-Kacheln:** Arbeitsschritte sind wieder einzelne weiße Kacheln wie auf der Startseite.
  - **Optionen-Knopf:** Auf Projekt-, Baugruppen- und Einzelarbeitsschritt-Seiten steht der Knopf neben der Titelkachel. `pageMenus()` verpackt beides dafür in `.ph-row`. Auf der Zeitseite steht der Knopf „Felder ein-/ausblenden“ im gleichen Stil neben dem Titel (`qtPlace()`/`qtHome()`). Im Bearbeiten-Fenster bleibt er an seinem Platz.
  - **Zeiterfassung nur am Handy:**
    - `renderMain()` leitet `view "timer"` am Desktop auf Home um.
    - Die Seitenleiste hat keinen Punkt „Zeiterfassung“ mehr. Ihre Statuskarte zeigt nur noch an, dass am Handy erfasst wird.
    - Die Kachel Zeiterfassung und der Start-Knopf unten sind am Desktop ausgeblendet.
    - „Arbeitsschritt hinzufügen“ meldet am Desktop, dass am Handy erfasst wird.
  - **Lineal-Feld für Stückzahl und Parameter** (nach den Bildern des Inhabers):
    - Teilstriche mit einem Teilstrich je Wert (`QW` = 22 px), die Mittelmarke, links „Stk.“ und rechts der Wert (`.qr-val`; antippen erlaubt die Eingabe).
    - Wischen, mit der Maus ziehen und an eine Stelle tippen ändern den Wert.
    - `rulerDecorate()` ergänzt Beschriftung und Wert automatisch, ausgelöst durch einen MutationObserver und das Scroll-Ereignis.
    - Die Stückzahl kann 0 sein; vorher wurde beim Speichern auf mindestens 1 gesetzt. Standard bleibt 1.
    - Die Stückzahl steht jetzt in voller Breite über den Bildern.
  - **Fortschrittsleiste beim Verbinden und Synchronisieren:**
    - Die Schritte sind Zugang, Verbindung, Abgleich, Bilder, Fertig.
    - Sie stehen in `syncSteps()`/`syncWithSteps()`; `syncNow()` meldet den Fortschritt über `syncProg()`.
    - Erscheint im Verbindungsfenster und unter Einstellungen › Sicherung und Geräte. Fehler werden rot am betroffenen Schritt angezeigt.
- 2026-12-11: Modern-analoge Gestaltung nach den Vorlagen des Inhabers (Mischpult und Audio-Rekorder). Die Regeln stehen im CSS-Block „Runde 7“.
  - **Grundlook:** Hintergrund `#ECECEC`, weiße Kacheln mit weichem Schatten. Knöpfe und Eingabefelder sind leicht erhabene „Tasten“ (`--key`, `--key-line`, `--key-sh`). Radien 6/4/3 px (`--r-tile`/`--r-ctl`/`--r-chip`), kleinere Abstände (`--gap` 8 px).
  - **Alles in Großbuchstaben** (nur Anzeige, gespeichert wird wie eingegeben).
  - **Schrift „TK Godfrey“:** greift per `@font-face local()` auf Godfrey Black/Regular/Light zu, wenn die Schrift auf dem Gerät installiert ist. Sonst gilt die Systemschrift. Die Schriftdateien liegen nicht im Repository (Lizenz klären).
  - **Feldtitel entfallen:** `fieldLabels()` macht aus dem Titel den Platzhalter und den Tooltip und blendet das Label aus (`.lbl-off`). Lineal-Felder zeigen den Namen links im Feld.
  - **Quadratische Tasten:** `keyify()` macht Abbrechen zum roten Rückpfeil, Übernehmen/Fertig zum grünen Haken und Löschen zum roten X. Das gilt im Kundenformular und in den Fußleisten der Bearbeiten-Fenster. Ausgelöst wird es durch einen MutationObserver.
  - **Mittlere Taste:** Start zeigt einen roten Aufnahme-Punkt.
  - **Einstellungen:** Die Bereiche sind Kacheln wie auf der Startseite (`setTiles()`).
  - **Bearbeiten-Fenster:** Am Handy ist es eine ganze Seite, am Desktop scrollt die Seite statt des Fensters.
  - **Weitere Änderungen:**
    - Die Stückzahl hat wieder eine halbe Spalte.
    - Kurzwahl-Kacheln (z. B. Papierkorb) sind wie die anderen Kacheln aufgebaut.
    - „Noch keine Zeit erfasst“ in den Projektkarten entfällt.
- 2026-12-11: Startseite ohne Begrüßung. Im Bearbeiten-Modus gibt es keinen Größen-Knopf mehr; die Größe stellt man in den Einstellungen ein.
  - **Verschieben:** Die Kachel springt an den nächstgelegenen Platz, vor oder hinter die Zielkachel je nach Zeigerposition, und die übrigen Kacheln gleiten nach (FLIP mit 0,3 s). Beim Loslassen gleitet die Kachel an ihren Platz.
  - **Zeitseite ohne Hintergrundrahmen:** Die Felder sind weiße Kacheln im Zwei-Spalten-Raster der Startseite (CSS-Block „Runde 8“).
  - **Helle, schmale Scrollleisten** überall, auch in der Seitenleiste am Desktop.
  - **Bildrahmen:** Dateikarten-Bilder und Titelbilder haben Ecken passend zu den Kacheln.
  - **Pop-ups am Handy geprüft:**
    - „Mehr“-Raster: Die Beschriftungen laufen nicht mehr über den Rand.
    - Vollbild „Verbrauchsgegenstände“: Der Kopf ist neu geordnet, der Übernehmen-Knopf ist eine Taste mit grünem Haken.
    - „Neues Projekt“ und „Neue Baugruppe“ haben Tasten für Abbrechen und Anlegen.
- 2026-12-13: Runde 9.
  - **Zeiterfassung am Computer einstellen:** Neue Einstellungskachel „Zeiterfassung“ (Panel `tset`, `timerSetHtml()`), auch in der Desktop-Seitenleiste. Sie enthält die Felder (`PREF_ROWS.time`), deren Reihenfolge (`timeOrderHtml()`) und Kacheln zu Keywords und Verbrauch. Die Stoppuhr selbst bleibt nur am Handy. „Zurück“ aus den Einstellungen führt am Desktop zur Startseite.
  - **Reglertitel:** Passt der Titel nicht in das Lineal-Feld, steht er oben in der Kachel und der Regler darunter (`rulerDecorate()` misst und setzt `.kp-top`).
  - **Wert antippen:** Auch am Handy öffnet sich kein Eingabefenster mehr. Im Wertefeld erscheint direkt ein Zahlenfeld (`pwEdit()`, `inputmode="decimal"`), das die Zahlentastatur öffnet.
- 2026-12-13: Runde 10.
  - **Weicher Übergang oben:** Unter der oberen Leiste liegt ein Verlauf ins Grau (`.topbar::after`), am Desktop ist die Leiste selbst ein Verlauf. Die harte Linie unter der Leiste ist weg.
  - **Zeitseite:** Die Zeit-Kachel ist dort nicht mehr wählbar (auch nicht in den Einstellungen). Die Zeit kommt nur von der Stoppuhr. Im Bearbeiten-Fenster bleibt sie wählbar. Bilder und Stückzahl sind halbe Kacheln nebeneinander, Bilder samt Liste immer links (`applyFieldPrefs()`: Klasse `img-pair`, Reihenfolge per `order` mit `!important`). Steht Projekt oder Baugruppe allein, nimmt es die volle Breite (`pg-solo`). Die Maße H/B/L sind drei gleich breite Kacheln ohne „×“ und „mm“ dazwischen. Die Projekt-Schnellwahl ist ein Zwei-Spalten-Raster.
  - **Bilder als Abschluss:** Die Kachel „Bilder hinzufügen“ steht immer unten links als letzte Kachel (order 100), die Stückzahl daneben. In der Feld-Reihenfolge der Einstellungen ist „Bilder“ deshalb nicht mehr verschiebbar.
  - **Gleiche Abstände auf allen Seiten:** Aufmaß-Formular, „Bereits kalkuliert“ und die Projektnotiz haben keinen doppelten Rahmen mehr, die Felder sind selbst weiße Kacheln mit 8 px Abstand. Am Desktop sind Aufmaß und Projektseite einheitlich breit.
- 2026-12-13: Runde 11 (Reste alter Versionen).
  - **Ein Rot:** Alle alten Rottöne (`#E10600`) sind durch das Rot der Löschen-Taste `#D93A3A` ersetzt. Der Aufnahme-Punkt in der Hauptleiste hat dasselbe Rot.
  - **Zeitseite:** „Bild entfernen“, Bildbeschreibung und die Stopp-/Löschen-Leiste haben die Kachelform. Fehler behoben: Ein gewähltes Projekt in der Schnellwahl war weiß auf weiß und damit unsichtbar. Jetzt ist es blau hinterlegt.
  - **Neues Projekt / Neue Baugruppe / Umbenennen:** Abbrechen und Bestätigen sind quadratische Tasten (roter Pfeil, grüner Haken). Eingabefelder in Pop-ups sind weiße Kacheln.
  - **Kundenformular und Feld „Neues Projekt“:** Kein doppelter Rahmen mehr, die Felder sind selbst Kacheln.
  - Geprüft: Titel, Schnellwahl, Projekt, Baugruppe, Maße, Stückzahl (Ziehen und Eintippen), Bilder (hinzufügen, beschreiben, entfernen), Aufnahme, Stopp und Speichern. Der Eintrag wird mit allen Werten gespeichert.
- 2026-12-13: Runde 12 (Bedienung).
  - **Rückgängig statt Nachfrage:** Arbeitsschritt löschen (Wischen) und Aufnahme löschen passieren sofort. Unten erscheint 6 Sekunden lang „Rückgängig“ (`undoToast()`, holt den Eintrag aus dem Papierkorb). `trashAdd()` merkt sich dafür die ID in `lastTrashId`. Eine gelöschte Aufnahme kommt als gespeicherter Arbeitsschritt zurück.
  - **Aufnahme löschen** ist nach dem Stoppen eine kleine X-Taste mit Abstand zur Zeit statt eines großen roten Knopfs.
  - **Neueste zuerst:** Arbeitsschritte (`entries`, `loose`) sind ohne eigene Wahl nach Datum sortiert, neueste oben.
  - **Keyword-Vorschläge** finden auch das Verfahren: „schweißen“ schlägt WIG, MAG, MIG und mehr vor. Das Keyword wird angehängt, der Titel bleibt stehen. Die Liste schließt, sobald das Titelfeld verlassen wird.
  - **Kürzere Kacheltexte:** „Projekt“ statt „Projekt wählen …“, „Einzelarbeitsschritt“ darf umbrechen. Die Verfahrenskachel geht über die volle Breite.
  - **Leere Seiten mit Knopf:** Projekte, Baugruppen, Kunden, Verbrauch, Keywords und Aufmaß zeigen „+ Anlegen“ direkt in der leeren Kachel (`.empty-add`, wird von `pageMenus()` nicht ausgeblendet).
- 2026-12-13: Runde 13 (Aufräumen nach Handy-Fotos).
  - **Einstellungen:** Gleicher grauer Hintergrund wie überall, kein Balken oben (`body.set-view`). Felder in Karten sind weiße Felder mit dünnem Rand. Auswahlknöpfe (`.seg`) stehen in gleich breiten Spalten, der Status auf der Projektseite als 2×2-Raster. Die Farbkacheln sind ein Drei-Spalten-Raster ohne Überlauf. Die Pfeiltasten der Startseiten-Liste stehen bündig rechts. Die Sicherungsknöpfe sitzen als Tasten in der Karte.
  - **Projektseite:** „Material hinzufügen“ ist eine Taste statt einer hellblauen Fläche.
  - **Menüs:** Lange Einträge brechen um statt abgeschnitten zu werden. „Ansicht: Nur Bilder“ ist kürzer.
  - **Keywords:** Der Abstand zwischen Titel und Untertitel ist wieder normal.
  - **Zeitseite:** Die Schnellwahl zeigt nur noch die zwei zuletzt benutzten Projekte (`recentCombos`). Die Projektauswahl zeigt ohne Suche ebenfalls nur die zwei neuesten (`projRecent` sortiert jetzt nach Datum), alle anderen findet die Suche.
- 2026-12-13: Runde 14 (neue Funktionen aus der Ideenliste, ohne „Foto zuerst“).
  - **Weiter wie zuletzt:** Neue Startseiten-Kachel `again` (nur Handy). Übernimmt Titel, Projekt, Baugruppe, Parameter, Verbrauch, Abmessung und Stückzahl des letzten Arbeitsschritts (`lastEntry()`, `againStart()`) und startet sofort. Bei laufender Aufnahme kommt ein Hinweis. Bestehende Startseiten bekommen die Kachel einmalig hinter die Zeiterfassung (`prefs.homeAgain`).
  - **Erinnerung:** `runReminder()` im Sekundentakt. Ab 4 Stunden Laufzeit (ohne Pause) fragt `uiDialog`: „Läuft sie noch?“. „Jetzt stoppen“ stoppt, „Läuft noch“ setzt `running.remindAt` auf +2 Stunden.
  - **Wochenzettel:** Einstellungen → Auswertung → „Wochenzettel“ (`wzOpen(off)`). Stunden je Projekt × Tag mit Summen, Liste aller Arbeitsschritte, KW (ISO) und Unterschriftsfelder. Blättern mit Vorwoche/Nächste. `offerShow(html, dateiname)` ist jetzt gemeinsam für Angebot und Wochenzettel. `printOffer()` nimmt den Dateinamen aus `#offerPanel[data-file]` und packt das Blatt in `#offerPanel`, damit die Tabellen-Stile auch in der gespeicherten Datei greifen.
  - **Werkstattmodus:** Einstellungen → Allgemein → Bedienung (`prefs.bigUi`, Klasse `body.big-ui`, nur Handy). Größere Felder, Tasten, Chips, Dialoge und ein größerer Hauptknopf.
  - **Material beim Arbeitsschritt:** Neues Feld `mat` (Name und Menge, `+`; Vorschläge aus allen Materiallisten). Gespeichert als `entry.mat`. `matToProject()` führt es mit `src: entryId` in `PMETA[projekt].materials`. Beim Bearbeiten wird es ersetzt, beim Projektwechsel umgezogen. Die Projektliste zeigt „aus Zeiterfassung“.
  - **Anrufen / Route:** Zwei Tasten direkt unter dem Projektkopf, wenn ein Kunde mit Telefon oder Anschrift verknüpft ist (`custQuick`). Echte `<a href>`-Links: `tel:` und Apple Karten (iPhone/Mac) bzw. Google Maps.
  - **Sync-Punkt:** `syncState()` / `paintSyncDot()`. Ein Punkt am Zahnrad (Handy) bzw. an „Einstellungen“ (Seitenleiste): grau = keine Cloud, grün = alles gesichert, orange = Änderungen nur auf dem Gerät oder offline, blau = lädt, rot = Fehler. Zusätzlich eine Zeile auf der Sync-Seite und ein Text in der Cloud-Kachel. Bei `online` wird gleich hochgeladen.
  - **Fehler behoben:** Beim Bearbeiten eines gespeicherten Arbeitsschritts gingen Parameter, Abmessung und Verbrauch verloren (`openEdit` hat sie nicht mitgegeben).
  - Hilfe-Einträge für alle neuen Funktionen ergänzt.
- 2026-12-13: Runde 15 (Löschen mit Halten, großer Aufnahmeknopf, Durchsicht aller Fenster).
  - **Aufnahme löschen:** Das X nach dem Stopp löscht erst nach 1,5 Sekunden Halten (`draft-hold`, Pointer-Ereignisse, rote Füllung als Fortschritt). Kurzes Antippen zeigt nur einen Hinweis (`hintToast`). „Rückgängig“ holt die ganze Aufnahme zurück auf die Zeitseite: Titel, Projekt, Baugruppe, Parameter, Material, Abmessung, Stückzahl, Bilder und Zeit (`draftSnapshot` / `draftRestore`, `undoToast(text, id, onUndo)`). Der Papierkorb-Eintrag wird dabei entfernt.
  - **Aufnahmeknopf:** Auf der Zeitseite (`body.v-timer`) ist der mittlere Knopf 76 px groß und ragt über die Leiste. Hinweise erscheinen dort über der Aktionsleiste.
  - **Regler:** Ein schlichter 2-px-Strich statt des dicken T. Die Teilstriche sind feiner, die Tippfläche bleibt 24 px breit.
  - **Bearbeiten-Fenster:** Sieht aus wie die Zeitseite. `cloneDraftCss()` übernimmt beim Start alle `#main .draft-host`-Regeln für `#modalOverlay`. Grauer Grund, die Zeit bleibt änderbar. `applyFieldPrefs()` läuft auch beim Öffnen.
  - **Auswahlfelder (select):** Überall gleich: weiß, dünner Rand, eigener Pfeil, nicht mehr abgeschnitten. Zahlenfelder haben keine Drehpfeile mehr.
  - **Kalkulation:** „Neue Kalkulation anlegen“ ist eine ganze Kachel. „Bereits kalkuliert“ steht als Abschnitt mit weißer Suche. Die Einträge sind Karten wie bei Projekten (Kunde, Datum). Die Kopfzeile besteht aus 2 × 2 Tasten ohne Abschneiden. Das Textfeld ist weiß, Positionen und „Noch keine Positionen“ haben keinen Rahmen im Rahmen mehr.
  - **Kunde (Ansicht):** Die Daten stehen in einer weißen Kachel, Anrufen/Route als Tasten unter dem Namen, Projekte und Kalkulationen als eigene Kacheln. Auf der Projektseite ist die Kundenkachel ebenfalls weiß (`.cust-read`).
  - **Papierkorb:** Die Einträge sind sauber links ausgerichtet ohne Browser-Rahmen. „Papierkorb leeren“ ist eine Taste mit roter Schrift (vorher war sie eine leere weiße Fläche).
  - **Startseiten-Einstellung:** Die Pfeil- und Entfernen-Tasten sind Tasten und stehen bündig rechts.
  - **Speicher/Sync:** Die Bildgröße steht in höchstens 3 Knöpfen pro Zeile. Die Beispielbilder sind antippbar, die Auswahl erscheint in der Akzentfarbe. Statuszeile ohne Pille, Hauptknopf ohne Verlauf.
  - Lange Seitentitel brechen um.
- 2026-12-13: Runde 16 (Struktur: Farbkonzepte raus, saubere Einstellungs-Zeilen, automatische Layout-Prüfung).
  - **Farbkonzepte entfernt:** `themeNow()` liefert immer Kobalt, die Auswahl ist aus „Allgemein“ verschwunden.
  - **Allgemein neu aufgebaut:**
    - Feste Zeilen `.set-row` (Beschriftung links, Bedienelement rechts, alle Felder 128 px breit und rechts bündig, Einheit in fester Spalte).
    - Die Sprache ist ein Umschalter Deutsch | English statt des kaputten Aufklappmenüs. Der Werkstattmodus steht in derselben Karte.
    - MwSt, Standardprojekt und Standardstückzahl speichern sich beim Ändern selbst, der Firmenkopf nach der Eingabe mit Vorschau. Die Speichern-Knöpfe sind weg.
  - **Kosten der Kalkulation:** Dasselbe Zeilenschema (`presetRows`). Kürzere Bezeichnungen, damit nichts abgeschnitten wird.
  - **Formulare:**
    - In Fenstern (`#sheet`), im Kundenformular, beim Firmenkopf, im Aufmaß und bei der Sync-Verbindung bleibt die Beschriftung als kleine Überschrift über dem Feld stehen (`label.lbl-cap`, Ausnahme in `fieldLabels`).
    - Platzhalter zeigen nur noch ein Beispiel. Auf der Zeitseite bleiben die Beschriftungen wie bisher im Feld.
  - **Umbrechen statt Abschneiden:** Auswahlknöpfe (`.seg-btn`), Kacheln im Mehr-Menü und in „Kachel hinzufügen“, die zuletzt genutzten Projekte und die Startseiten-Kachel „Neuer Arbeitsschritt“.
  - **Layout-Prüfung (Testwerkzeug, nicht in der App):** Ein Playwright-Skript öffnet bei 375, 390 und 430 px Breite alle Seiten, Menüs, Menüpunkte, Detailseiten, Fenster und Einstellungen. Es meldet abgeschnittenen Text, zu lange Platzhalter, Elemente über dem Rand und überlappende Elemente. Vor jedem Veröffentlichen laufen lassen; das Ziel ist 0 Befunde.
- 2026-12-13: Runde 17 (Feinschliff Zeitseite, Kopfleiste, alte Formen; Mapbox bewusst noch nicht).
  - **Lineal:** Der schwarze Strich steht jetzt mittig im sichtbaren Feld zwischen Beschriftung („Stk.“) und Wert. `rulerDecorate()` misst die Breite der Beschriftung und setzt sie als `--lbw` an `.qty-wheel-wrap`. Das Rad beginnt erst nach der Beschriftung, sein Innenabstand und der Strich rechnen mit `--lbw`, so liegt der gewählte Wert immer genau unter dem Strich. Der Strich ist 3 px breit.
  - **Feldauswahl (≡-Taste auf der Zeitseite):** Öffnet sich jetzt oben direkt unter dem Seitentitel (`#quickTop`), über „Zuletzt verwendet“ und dem Arbeitsschritt. Im Bearbeiten-Fenster bleibt sie im Formular (`#quickSlot`). `paintQuick()` wählt den Platz.
  - **Sync-Punkt:** Sitzt in der Mitte des Zahnrads und ersetzt dessen Innenkreis (oben im Handy und in der Seitenleiste). `paintSyncDot()` setzt dafür `has-sdot`.
  - **Verlauf unter der Kopfleiste:** Erscheint erst, wenn die Seite gescrollt ist (`body.scrolled`). Im Ruhezustand liegt keine Taste mehr halb im Verlauf (z. B. ≡-Tasten, Zurück, Speichern/Verwerfen im Kundenformular). Am Desktop ist die Kopfleiste ungescrollt einfarbig.
  - **Alte Formen entfernt:** Auf der Eintrags-Detailseite sind „Bearbeiten“ und der Gesamtzeit-Chip eckig, das Ordnersymbol eckig, „Einzelarbeitsschritt ›“ ohne Unterstrich. Hilfe-Links, Auswahlknöpfe und Chips haben überall den kleinen Eckradius (`--r-ctl`).
  - „Zuletzt verwendet“ zeigt zwei getrennte Kacheln mit Abstand (war im alten Zwischenspeicher noch verbunden).
  - Platzhalter der Kalkulationssuche gekürzt („Kalkulation suchen“), er war am Desktop abgeschnitten.
  - **Layout-Prüfung erweitert:** meldet jetzt auch runde Altformen (Radius ≥ 12 px bei Tasten/Chips) und Bedienelemente im Kopfleisten-Verlauf. Ergebnis: 0 Befunde bei 375, 390 und 430 px (je 67 Zustände) und am Desktop (1280 px, alle Seiten).
  - Mapbox ist weiter offen (siehe offene Punkte), auf Wunsch des Inhabers später.
- 2026-12-13: Runde 18 (Arbeitsschritte nachtragen, mehr wählbare Parameter, Ring um den Sync-Punkt).
  - **Arbeitsschritt nachtragen (Zeit von Hand):**
    - In der Feldauswahl der Zeitseite gibt es den Chip „Zeit eingeben“, solange keine Messung läuft oder gestoppt wartet. Ist er an (`manualActive()`), steht das Zeitfeld in voller Breite direkt unter dem Titel. Der Aufnahme-Knopf wird zu Speichern, darüber stehen Zeit und das rote X (1,5 s halten löscht, mit Rückgängig).
    - Das Zeitfeld öffnet das Stunden/Minuten-Rad. Dazu gibt es jetzt einen Tag (`#durDate`, höchstens heute). Bei einem früheren Tag beginnt der Arbeitsschritt dort um 7:00 Uhr. Der Tag steht klein rechts im Feld (`.dur-day`).
    - Speichern ohne Zeit zeigt einen Hinweis und öffnet das Rad. Nach dem Speichern oder Löschen schaltet sich „Zeit eingeben“ wieder aus, die Stoppuhr ist wieder da.
    - „+ Arbeitsschritt nachtragen“ (`manual-entry-for`) in den Einzelarbeitsschritten eines Projekts, in jeder Baugruppe (`data-g`) und bei den Einzelarbeitsschritten ohne Projekt. Es öffnet die Zeitseite mit Projekt und Baugruppe, das Zeitfeld ist schon da. Läuft gerade eine Messung, kommt ein Hinweis. Eine ungespeicherte Eingabe wird erst nach Rückfrage ersetzt. Nur am Handy (am Desktop ausgeblendet).
  - **Parameter-Seite (Keyword-Kachel, ≡):** Unter den gewählten Feldern stehen jetzt „Weitere Felder“ (gestrichelt, mit +). Sie kommen aus der Bibliothek: aus demselben Verfahren und aus Verfahren derselben Gruppe (`kwExtraParams`). Antippen nimmt das Feld dauerhaft ins Keyword auf (`kp-chip-add`).
  - **Sync-Punkt:** Hat wieder den dünnen Ring wie der frühere Innenkreis des Zahnrads (Ring in der Zahnradfarbe).
  - Hilfe „Zeit nachtragen“ angepasst.
  - Geprüft: Layout-Prüfung 0 Befunde bei 375/390/430 px und am Desktop. Neue Tests: Nachtragen über Projekt mit Tag, über den Chip, Löschen mit Rückgängig, weitere Parameter aufnehmen. Alte Tests grün.
- 2026-12-13: Runde 19 (kürzer halten zum Löschen, Lupe als Taste, „Zuletzt verwendet“ abschaltbar).
  - **Löschen per X:** Kurz halten (0,3 s) statt 1,5 s. Ein einfacher Tipp löscht weiter nicht, er zeigt nur den Hinweis. Rückgängig bleibt. Texte und Hilfe angepasst („kurz halten“).
  - **Lupe oben:** Gleiche Taste wie das Zahnrad (40 px, Tastenfläche, Rand, leichter Schatten). Geöffnete Suche unverändert.
  - **„Zuletzt verwendet“ auf der Zeitseite:** Der Rahmen um beide Kacheln hatte noch weißen Hintergrund, Rand und Schatten, dadurch wirkten sie verbunden. Jetzt ist er unsichtbar, es sind zwei eigene Kacheln.
  - Die Kacheln lassen sich in der Feldauswahl (≡) mit dem Chip „Zuletzt verwendet“ aus- und einschalten (`prefs.recent`, erster Eintrag in `PREF_ROWS.time`, auch in den Feld-Einstellungen).
  - Geprüft: 0 Befunde bei 375/390/430 px und am Desktop, alle Tests grün.
- 2026-12-13: Runde 20 (Zeit nachtragen mit Lineal).
  - Im Nachtrag-Modus ist die Zeit ein Lineal wie bei den Keyword-Parametern (`#durWheel` in `.dur-ruler`, 5-Minuten-Schritte von 0:00 bis 24:00, Beschriftung „Zeit“ links, Wert rechts). Kein Fenster mehr. Das Feld ist eine halbe Kachel.
  - Daneben steht als zweite halbe Kachel der Tag (`#durDay`, native Datumsauswahl, höchstens heute). Bei einem früheren Tag beginnt der Arbeitsschritt dort um 7:00 Uhr.
  - Über dem Speichern-Knopf steht nur noch das X (ohne Zeitanzeige und ohne Leisten-Hintergrund).
  - Speichern ohne Zeit zeigt „Bitte zuerst die Zeit am Lineal einstellen“.
  - `durDayPaint()` baut Lineal und Tag auf und räumt beides wieder weg, sobald der Modus endet. Im Bearbeiten-Fenster bleibt das bisherige Zeitfeld.
  - Geprüft: 0 Befunde bei 375/390/430 px (auch im Nachtrag-Zustand) und am Desktop, Tests grün.
- 2026-12-13: Runde 21: „+ Arbeitsschritt nachtragen“ von der Projekt-Übersichtsseite entfernt. Nachtragen geht in den Einzelarbeitsschritten eines Projekts, in jeder Baugruppe und bei den Einzelarbeitsschritten ohne Projekt. Layout-Prüfung 0 Befunde (375/390/430 px).
- 2026-12-13: Runde 22: Kachel „Weiter wie zuletzt“ startet die Zeit nicht mehr. `againStart()` öffnet nur die Zeitseite und trägt Projekt und Baugruppe des letzten Arbeitsschritts ein (ein offener, noch nicht gestarteter Entwurf behält Titel und Felder). Die Zeit startet erst mit dem Aufnahme-Knopf. Läuft schon eine Aufnahme, kommt nur ein Hinweis. Hilfetext angepasst. Geprüft: 0 Befunde bei 390 px, Tests grün.
- 2026-12-13: Runde 23 (Nachtragen: Dauer-Feld, X-Position, grüner Speichern-Pfeil, Baugruppen-Beschriftung).
  - **Dauer statt Lineal:** Im Nachtrag-Modus sind Dauer und Tag zwei einfache Anzeigefelder (`.man-f`, halbe Kacheln, kleine Beschriftung links, Wert rechts). Dauer ist ein `input type="time"` (`#durTime`): Antippen öffnet die Zeitauswahl des Geräts (auf dem iPhone die Drehräder), der Tag öffnet den Kalender. Die Dauer wird als Stunden:Minuten gelesen. Die Kalender-Symbole von Chrome sind ausgeblendet.
  - **X über Speichern:** Sitzt jetzt an derselben Stelle wie im gestoppten Zustand (rechts neben dem Platz der Zeitanzeige, die unsichtbar bleibt, `.act-ghost`).
  - **Speichern-Symbol:** Der Pfeil ist immer grün (#2FA84F), wo der Speichern-Knopf erscheint (Leiste unten und Desktop-Knopf).
  - **Baugruppen-Kachel:** Zeigt oben klein „Baugruppe“, darunter die Baugruppe oder „Einzelarbeitsschritt“.
  - Geprüft: 0 Befunde bei 375/390/430 px, Tests grün.
- 2026-12-13: Runde 24: Untere Leiste am Handy schließt bündig an den Bildschirmrand an (kein Seiten- und Unterrand, keine runden Ecken, nur eine feine Linie oben und ein leichter Schatten nach oben). Unten bekommt sie den Platz für den iPhone-Balken (`env(safe-area-inset-bottom)`). Geprüft: 0 Befunde bei 375/390/430 px, Tests grün.
- 2026-12-13: Runde 25 (Zeitseite: X oben, Zeit-Kachel unten, Baugruppen-Kachel).
  - **Löschen:** Das rote X sitzt oben im Titel links neben der Feldauswahl (`.draft-del`, `paintDraftDel()`), sobald eine gestoppte Aufnahme oder ein Nachtrag da ist. Kein Halten mehr: Antippen fragt „Aufnahme/Eingabe wirklich löschen?“ (`draft-del-ask` mit `uiConfirm`), danach gibt es weiter Rückgängig. Über dem Aufnahme-Knopf steht nur noch „Stop“, während eine Aufnahme läuft.
  - **Zeit-Kachel:** Die Zeit ist eine feste Kachel (`.time-tile`, enthält `#barTime`) in der Zeile direkt über Bilder und Stückzahl (order 98). Diese beiden Zeilen bilden immer den Abschluss. Im Nachtrag-Modus stehen dort Dauer und Tag. `paintTimeTile()` zeigt 00:00:00, die laufende oder die gestoppte Zeit und entfernt die Kachel außerhalb der Zeitseite.
  - **Baugruppen-Kachel:** Gleiche Höhe wie die Projekt-Kachel: kleine Beschriftung „Baugruppe“, darunter einzeilig der Name (mit … gekürzt) oder „Einzelschritt“.
  - Rückfrage-Fenster: Die Knöpfe haben den eckigen Radius, kein Fokusring.
  - Geprüft: 0 Befunde bei 375/390/430 px (auch gestoppt, im Dialog und im Nachtrag-Modus) und am Desktop, Tests angepasst und grün.
- 2026-12-13: Runde 26 (untere Leiste höher, gleiches Raster auf der Zeitseite).
  - Untere Leiste (Handy): unten mindestens 20 px Luft (`max(env(safe-area-inset-bottom), 20px)`), damit die Symbole so hoch sitzen wie in der Claude-App (Mitte etwa 52 px über dem Bildschirmrand). Hinweis-Leisten („Rückgängig“) entsprechend 20 px höher.
  - Zeitseite im 50/8-Raster: Titelfeld 50 statt 54 px (Textfeld als Block), Projekt- und Baugruppen-Kachel 50 statt 52 px (doppelter Rahmen ausgeglichen), Dauer/Tag 50 statt 53 px. Alle Kacheln haben jetzt 8 px Abstand.
  - Geprüft: 0 Befunde bei 375/390/430 px und am Desktop, Tests grün.
- 2026-12-13: Runde 27 (Zeitseite: Zeit links, Nachtrag bleibt an, Papierkorb, Material-Zeile).
  - **Zeit-Kachel:** Halbe Breite in der linken Spalte, direkt über „Bilder hinzufügen“. Normale Schrift (16 px, mittelkräftig) statt fetter Schreibmaschinen-Schrift.
  - **Nachtragen bleibt an:** Nach dem Speichern (und nach dem Löschen) bleibt „Zeit eingeben“ an. Zurück zur Stoppuhr geht es nur, wenn man den Chip in der Feldauswahl abwählt.
  - **Löschen:** Statt des X ein kleiner roter Papierkorb (`DEL_ICO`) neben der Feldauswahl, 8 px Abstand wie zwischen Kacheln. Die Rückfrage hat statt Text-Knöpfen einen Zurück-Pfeil (`BACK_ICO`) und den Papierkorb (`uiDialog` kann jetzt `okHtml`/`cancelHtml`, Klasse `ui-dlg-ico`). Alle Dialog-Knöpfe eckig, auch gegen die alte Pillen-Regel `.chip-btn:not(.ok)…`.
  - **Material-Zeile:** Plus als 50-px-Kachel (weiß, Rahmen, Schatten wie die Felder), 8 px Abstand, gleiche Höhe wie Material und Menge.
  - Platzhalter im Titelfeld: „Tätigkeitsbeschreibung“.
  - Geprüft: 0 Befunde bei 375/390/430 px (auch Dialog und Nachtrag) und am Desktop, Tests angepasst und grün.
- 2026-12-13: Runde 28 (Mapbox: Adresssuche, Karten, Route mit Apple Karten).
  - **Schlüssel:** Der Schlüssel steht **nicht im Code**. GitHubs Push-Schutz hält den `pk.`-Token fälschlich für einen geheimen Schlüssel und blockiert den Push. Er wird in Einstellungen › Allgemein › „Karten (Mapbox)“ eingetragen (`prefs.mapboxToken`, je Gerät, wird nicht synchronisiert). Es werden nur Werte angenommen, die mit `pk.` beginnen.
    - Ohne Schlüssel erscheint der Hinweis „Mapbox-Schlüssel fehlt“.
    - Soll er als Vorgabe in `MAPBOX_PK`, muss der Inhaber ihn zuerst auf GitHub freigeben.
  - **Adresssuche:** Im Kundenformular schlägt die Anschrift beim Tippen ab 3 Zeichen Adressen vor. Das läuft über Geocoding v6, mit 300 ms Verzögerung, auf DE/AT/CH beschränkt. Wer einen Vorschlag wählt, speichert `lat`/`lng` am Kunden. Wird die Anschrift danach von Hand geändert, wird der Standort wieder verworfen. Beim Speichern bleibt jetzt auch das Kundenbild (`cover`) erhalten.
  - **Karten:** Die Bilder kommen als statische Bilder (Static Images API, ohne Kartenbibliothek):
    - kleine Karte mit Pin in der Kundenansicht, im Formular und in der Kundenkarte auf der Projektseite
    - Übersichtskarte mit nummerierten Pins über der Kundenliste; dieselbe Nummer steht vor dem Namen
  - **Route:** Öffnet immer Apple Karten (`maps.apple.com/?daddr=lat,lng&dirflg=d`), und zwar als echter Link. Gibt es keinen Standort, wird stattdessen die Anschrift verwendet.
  - **Ohne Internet / im Claude-Viewer:** Die Sicherheitsrichtlinie blockiert Mapbox. Statt der Karte erscheint dann ein Hinweis, bei der Suche eine Meldung. Ein falscher Token führt zur eigenen Meldung.
  - Geprüft mit nachgebildeter Mapbox-Antwort: 0 Befunde bei 375/390/430 px und am Desktop. Alte Tests sind grün.
- 2026-12-13: Runde 29 (Betriebsstandort, Händler-Standorte, Seite „Lager“).
  - **Betriebsstandort:** In Einstellungen › Allgemein › Firmenkopf läuft die Anschrift über die Mapbox-Suche. Gespeichert wird `lat`/`lng` in `zeit_firma`. Es gibt keine eigene Seite „Benutzerkonto“, deshalb liegt der Standort hier.
    - „Route zur Werkstatt“ (Apple Karten) steht auf den Seiten Kunden, Lager und Händler.
    - Übersichtskarten zeigen den Betrieb als roten Pin (`pin-s-industry`).
  - **Adresssuche:** Für alle Felder gibt es eine gemeinsame Suche (`GEO_F`: `cf_addr`, `firmaAddr`, `consSupAddr`; gewählte Treffer in `geoPick`).
  - **Händler:** Beim Gegenstand heißt das Feld jetzt „Zulieferer / Händler“, darunter steht „Standort des Händlers“ mit Mapbox-Suche.
    - Der Standort gilt je Händlername und wird in `zeit_suppliers` gespeichert (Schlüssel: Name klein geschrieben). So haben alle Gegenstände desselben Händlers denselben Standort.
    - Eine Zeile „Route“ steht beim Gegenstand und in der Händlerliste.
  - **Lager:** Die Seite „Verbrauchsgegenstände“ heißt jetzt „Lager“ (`view` bleibt `consumables`). Sie hat Kacheln für „Verbrauchsgegenstände“ (die bisherige Liste) und „Zulieferer / Händler“ (Karte mit Nummern, Liste, Route). Der Zustand steht in `st.lagerSub`.
  - **Fehler behoben:** Gegenstände der Kategorie „Sonstiges“ (Vorgabe beim Anlegen) tauchten in der Liste nicht auf. Name und Angaben stehen jetzt untereinander, damit sie sich nicht mehr überlappen.
  - Geprüft: 0 Befunde bei 375/390/430 px und am Desktop. Neue Abläufe sind mit nachgebildeter Mapbox-Antwort getestet. Alte Tests sind grün.
- 2026-12-13: Runde 30–32 (Mapbox-Status, Aufräumen, Plus-Knopf, Kachel-Formulare).
  - **Mapbox:**
    - Statusanzeige unter dem Schlüssel (`mbCheck`).
    - Das Google-Maps-Feld ist raus.
    - Fehlende Standorte sucht `geoFill` automatisch (erster Treffer).
    - Anfragen schicken die Web-Adresse mit (`strict-origin-when-cross-origin`), auch in `_headers`.
  - **Aufräumen:** 18 tote Aktionen, 10 Funktionen und 139 CSS-Regeln entfernt; ESLint ist sauber. Die Bilder vorher und nachher sind pixelgleich.
  - **Hintergrund:** Uhr und Sync-Punkt ruhen im Hintergrund. Bei Rückkehr zeichnet `tickPaint` sofort neu.
  - **Plus-Knopf:** `pageMenus` setzt das erste Hinzufügen als blauen Knopf (`.pm-plus` in `.pm-pair`) neben das Menü. „Nachtragen“ (`manual-entry-for`) hat dabei Vorrang. Die großen Hinzufügen-Felder sind ausgeblendet.
  - **Kachel-Formulare:** `.tform` mit `tfIn`/`tfLab`/`tfSel` für Kunde und Gegenstand. Der Gegenstand passt ohne Scrollen auf den Bildschirm. Neu sind die Händler-Sheets `supForm`, `sup-save`, `sup-edit`.
- **14.12.2026 – Parameter je Verfahren, Verbrauchsgegenstände → Keywords, Umlaute, kompakte Parameterseite**
  - **Nur passende Felder:** „Parameter hinzufügen“ und „Weitere Felder“ (`libRender`, `kwExtraParams`) zeigen nur noch Felder des eigenen Verfahrens. `PROC_REL`, `PARAM_GEN` und der Schalter „Alle“ sind entfernt.
  - **`PROC_FIX8`:** ergänzt fehlende Felder und legt die Reihenfolge je Verfahren fest (Einstellung → Zusatz/Gas → Werkstück → Naht/Länge/Anzahl). Migration `zeit_kw_seed_v8` sortiert Keywords und entfernt Felder fremder Verfahren derselben Gruppe.
  - **Verbrauchsgegenstand → Keyword:** `CONS_KW` (Muster), `CONS_KW_CAT` (Kategorie engt ein), `consKwTargets`, `consKwSync`. Im Formular stehen Chips „Zur Auswahl bei“. Gespeichert wird `kwUse`, dazu neu `sheet` (Link zum Datenblatt). Beim Speichern, Umbenennen, Löschen und Wiederherstellen werden die Auswahlwerte der Keywords angepasst. `zeit_kw_seed_v9` ordnet vorhandene Gegenstände einmal zu.
  - **Umlaute:** `kwDisp` zeigt Keywords mit ä/ö/ü/ß an, gespeichert bleibt das Wort unverändert. Die Erkennung läuft weiter über `nrm`.
  - **`zeit_kw_seed_v10`:** „Anzahl Körnungen“ heißt jetzt „Anzahl Körnerpunkte“.
  - **Parameterseite kompakt** (`#kwPanel`), eigene Regeln für Höhen bis 720 px. Bei 390×844 passen alle Verfahren ohne Scrollen, bei 375×667 alle außer WIG.
  - **Nicht umgesetzt (Stufe 2/3):** Shop-Link automatisch auslesen (bräuchte eine Netlify-Funktion wegen CORS) und Datenblatt per KI auswerten.
