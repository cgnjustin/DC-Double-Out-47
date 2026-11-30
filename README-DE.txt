DC DOUBLE OUT 47 – Projektpaket
================================

Enthalten:
- public/: Web-App-Oberfläche und PWA-Dateien
- functions/api/[[path]].js: Cloudflare Pages API
- schema.sql: Datenbanktabellen
- wrangler.toml: D1-Bindung (Datenbank-ID noch einsetzen)

WICHTIGE EINRICHTUNG
1. Repository-Inhalt mit Ordnerstruktur zu GitHub hochladen.
2. In Cloudflare Pages das GitHub-Repository verbinden; Build command leer lassen, Build output directory: public.
3. In Cloudflare eine D1-Datenbank namens dc-double-out-47 erstellen und schema.sql ausführen.
4. D1-Bindung DB mit der Pages-Anwendung verbinden.
5. Secrets/Variablen ADMIN_PIN und TOURNAMENT_PIN in den Pages-Einstellungen setzen.
6. Erst danach funktioniert die gemeinsame Turnierdatenbank.

Hinweise:
- Dies ist ein Startpaket, noch nicht veröffentlicht oder mit Cloudflare verbunden.
- Offline ist nur die App-Hülle/zuletzt geladene Oberfläche zwischengespeichert; Ergebnisse werden offline NICHT vorgemerkt oder synchronisiert.
- QR-Code wird über einen externen QR-Dienst erzeugt und benötigt Internet.
- Ergebnisse sind Leg-Endstände; es gibt keine automatische Dart-Eingabe oder Checkout-Prüfung.
- Jeder mit Turnier-PIN kann Ergebnisse ändern. PINs nicht öffentlich teilen.
- Kostenlose Tarife und Limits können sich ändern; 0 EUR dauerhaft kann nicht garantiert werden.
