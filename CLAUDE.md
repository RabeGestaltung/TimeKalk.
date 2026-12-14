# TimeKalk
Lies zuerst ENTWICKLUNG.md. Die App ist index.html (eine Datei, kein Build).
Gearbeitet wird auf dem Zweig `entwicklung`, NICHT auf main. Nach jeder Änderung: testen, auf `entwicklung` pushen UND das Artifact 48cb862b-317a-4631-8ceb-18a4cb3c12c7 aktualisieren (das Artifact ist immer auf dem neuesten Stand). ENTWICKLUNG.md nur am Ende einer Sitzung oder auf Wunsch aktualisieren.
Im Claude-Viewer kein alert/confirm/prompt/print und keine <a download>: uiAlert/uiConfirm/uiPrompt, saveFile und printOffer verwenden.
Auf main (= Netlify-Livegang, kostet Credits) nur mergen, wenn der Inhaber es ausdrücklich sagt (z. B. „veröffentlichen“ / „live stellen“).

## Arbeitsweise (Wunsch des Inhabers, seit 13.12.2026)
- Kurze Antworten: „Erledigt“ plus wenige Stichpunkte, keine langen Erklärungen.
- Kleinkram (Texte, Farben, Abstände): nur die betroffene Seite prüfen. Die volle Prüfung nur bei größeren Umbauten: Handy 375 und 390 (iPhone SE/mini bis iPhone 12) plus iPad Air/Pro hoch und quer (820×1180, 834×1194, 1024×1366) und Desktop. Sehr kleine Handys müssen nicht mehr geprüft werden.
- Artifact nach jeder Änderung aktualisieren; ENTWICKLUNG.md nur am Sitzungsende oder auf Zuruf. Auf GitHub jedes Mal nach `entwicklung` pushen, nach main nur auf ausdrückliche Anordnung.
- Gestaltungs-Standard: Eingabeseiten wie die Zeiterfassung (einzelne Kacheln 50 px, 8 px Abstand, Feldname als Platzhalter in der Kachel; im Code `.tform` mit `tfIn`/`tfLab`/`tfSel`). Keine verbindenden Hintergrund-Karten. Kleine Radien (6 px) überall, nur die runde Aufnahmetaste bleibt rund. Hinzufügen = blauer, matter Plus-Knopf oben neben dem Filter.
