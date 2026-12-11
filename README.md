# TimeKalk

Zeiterfassung mit Bildern, Projekten, Kunden und Kalkulation – als Web-App für Handy und Desktop.

- **Die ganze App ist eine Datei:** `index.html` (HTML, CSS und JavaScript, ohne Build-Schritt).
- `desktop.html` leitet nur noch auf `index.html` weiter, damit alte Links und Lesezeichen funktionieren.
- `_headers` sorgt beim Hosting dafür, dass immer die neueste Version geladen wird.
- Entwicklungsnotizen: [ENTWICKLUNG.md](ENTWICKLUNG.md)

Die Daten bleiben lokal im Browser (IndexedDB). Optional kann über einen eigenen Cloudflare Worker synchronisiert werden.
