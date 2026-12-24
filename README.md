<p align="center"><img src="docs/banner.svg" width="100%" alt="EchoWerk – Android-App für Echo mit hassmic"></p>

<h1 align="center">EchoWerk</h1>

<p align="center"><b>Echo steuern. Lichtring formen. Abkürzungen bauen. Eigene KI anschließen.</b><br>
Kein Konto. Keine Werbung. Kein Amazon. Keine Cloud von EchoWerk.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 8.0+">
  <img src="https://img.shields.io/badge/Sprache-JavaScript%20%2B%20Java-E9A23B?style=for-the-badge" alt="JavaScript und Java">
  <img src="https://img.shields.io/badge/APK-70%20KB-56C7E0?style=for-the-badge" alt="APK 70 KB">
  <img src="https://img.shields.io/badge/Preis-kostenlos-2EA043?style=for-the-badge" alt="Kostenlos">
  <img src="https://img.shields.io/badge/Lizenz-MIT-8B93A0?style=for-the-badge" alt="MIT-Lizenz">
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-Releases%20%C3%B6ffnen-E9A23B?style=for-the-badge&logo=github&logoColor=white" alt="Download in den Releases"></a>
</p>

---

EchoWerk ist eine Android-App (APK), die einen Echo mit dem Firmware-Projekt
[echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) (Daemon **hassmic**) von einem Handy aus bedienbar
und anpassbar macht: alle Echo-Einstellungen, der Lichtring, Home-Assistant-Lichter, eigene Abkürzungen und eine
KI-API deiner Wahl – in einer Oberfläche, auf Deutsch, ohne Konto.

Die App spricht direkt mit dem Echo im lokalen Netz (signierte Settings-API, Port 28931), mit Home Assistant
(REST-API) und mit der OpenAI-kompatiblen KI-API, die du einträgst. Sie ersetzt die Einstellungs-Webseite von
hassmic durch eine Handy-App und ergänzt, was dort fehlt: Live-Animationen für den Ring, Abkürzungen mit einem
Tipp und einen KI-Chat, der Aktionen plant und ausführt.

**Was sie nicht ist:** keine Verbindung zu Amazon, kein Jailbreak, kein Plugin-Installer. Sie arbeitet nur mit
einem Echo, auf dem hassmic läuft. „Alexa“ ist eine Marke von Amazon und wird hier nur beschreibend verwendet.

---

## Funktionen

| Bereich | Was du machen kannst |
|---|---|
| **Echo** | Echo per IP oder Hostname verbinden (`:28931` wird ergänzt), Freischalten per Aktionstaste (bzw. beiden Lautstärketasten bei `volume_keys`), Live-Status, Lautstärke, Mikrofon stumm, Nicht stören, Wake-Sound, Identifizieren (Regenbogen), Hinweise des Echos |
| **Licht** | Lichtring: Farbe, Helligkeit, 16 Home-Assistant-Effekte und 6 Live-Animationen direkt auf dem Echo (Pulsieren, Atmen, Regenbogen, Komet, Welle, Herzschlag) mit 12-LED-Vorschau; LED-Helligkeit, Automatik, Ring-Drehung, „Light ring live“; alle Home-Assistant-Lichter (an/aus, Helligkeit, Farbe) |
| **Abkürzungen** | Ketten aus bis zu 9 Schritttypen bauen und mit einem Tipp starten: Licht/Ring, Echo-Einstellung, Live-Ring, Szene/Skript, Echo identifizieren, KI-Befehl, Pause, andere Abkürzung. 6 Vorlagen, Editor mit Reihenfolge und Symbolen, **KI-Erzeugung aus einem Satz**; jeder Schritt wird mit Erfolg oder Fehler protokolliert |
| **KI** | Eigener OpenAI-kompatibler Endpunkt (OpenAI, OpenRouter, Groq, Mistral, Ollama, LM Studio oder eigener): Verbindung testen, Chat als Kommandozentrale („Wohnzimmer warm und gemütlich“ → die KI plant Aktionen, EchoWerk führt sie aus), Home-Assistant-Assistent, Anleitung „Echo + KI verbinden“ |
| **Skills** | Echo-Plugins ein- und ausschalten, Szenen und Skripte starten, Automationen schalten, **alle** Echo-Einstellungen gruppiert und durchsuchbar ändern (Schalter, Auswahl, Regler) |
| **Profi** | Echo-Info und Notiz, Home-Assistant-Verbindung (URL und Token), Einstellungs-Export, Neustart, Abmelden, Über |

Dazu: Hell/Dunkel/Automatisch, Zurück-Taste schließt Dialoge und führt zur Echo-Ansicht, keine Emojis, 4-px-Raster,
eigene Linien-Icons, der 12-Punkt-Ring als Signatur. Die App ist vollständig offline lauffähig, außer den Diensten,
die du selbst einträgst.

---

## Screenshots

Im Browser mit Testdaten gerendert (Fake-Echo, Fake-Home-Assistant und Fake-KI über dieselbe Android-Brücke wie in
der APK) – kein Gerätetest, die Oberfläche wurde auf einem Handy nicht angesehen.

| Echo | Licht | KI |
|---|---|---|
| <img src="docs/01-echo.jpg" width="250" alt="Echo-Tab: Ring, Status, Lautstärke, Mikrofon stumm, Nicht stören, Wake-Sound"> | <img src="docs/02-licht.jpg" width="250" alt="Licht-Tab: 12-LED-Ring, Farben, Helligkeit, Effekte"> | <img src="docs/03-ki.jpg" width="250" alt="KI-Tab: Chat mit ausgeführten Aktionen für Licht, Ring und Szene"> |

---

## Download

Die APK liegt **nur unter Releases**: [Neueste Version herunterladen](../../releases/latest) (Datei
`EchoWerk-1.0.0.apk`, 70.797 Bytes, SHA-256 `ff507d279aef9ac633f8ef6693694c710008229a397b82779398fd7e851f7dc5`).
Dort liegen auch das Quelltext-Archiv und der Reverse-Engineering-Bericht.

### Installieren und verbinden

1. APK herunterladen und auf dem Handy installieren („Installation aus unbekannten Quellen“ erlauben). Android 8.0+
   wird verlangt; die APK ist mit einem lokalen Entwickler-Schlüssel signiert (Signatur v2/v3).
2. Voraussetzung: ein Echo mit **echo-dot-assist (hassmic)** im selben WLAN. Ohne hassmic gibt es keine API auf
   Port 28931, die EchoWerk ansprechen kann.
3. EchoWerk öffnen, im Tab **Echo** die Adresse des Echos eintragen (z. B. `192.168.1.50`) und **Verbinden** antippen.
4. **Login anfordern** antippen, warten bis der Ring am Echo wartet, dann am Echo die Aktionstaste drücken (bei
   Geräten mit `volume_keys`: beide Lautstärketasten kurz zusammen). Danach bleibt das Handy freigeschaltet.
5. Optional: Im Tab **Profi** Home Assistant verbinden (URL + langlebiges Zugangstoken), im Tab **KI** Endpunkt,
   Modell und Schlüssel eintragen und testen.

---

## Technik

- **Transportschicht:** WebView-App ohne Gradle. `MainActivity.java` liefert die Oberfläche unter
  `https://appassets.androidplatform.net/assets/` aus den APK-Assets aus (sicherer Ursprung für `localStorage`,
  kein Netzverkehr) und reicht HTTP-Anfragen über die Brücke `Android.http` weiter (nur `http`/`https`, keine
  Redirects, 9 s Verbindungs- und 60 s Lese-Timeout, max. 4 MB). Manifest: nur `INTERNET`, `allowBackup="false"`.
- **Echo-Protokoll:** X25519 + BLAKE2b-Schlüssel `K = BLAKE2b-256(X25519(priv, echo_pub), "hassmic web 1" || echo_pub || eigener_pub)`,
  Header `X-HM-Pub/Ctr/Mac`, Antwort-MAC über `"RESP\nCTR\n" || Body`. Genutzt werden `/api/hello`, `/api/login`,
  `/api/state`, `/api/set`, `/api/identify`, `/api/note`, `/api/reboot`, `/api/revoke`, `/api/export`, `/api/ring`,
  `/api/ring/live`, `/api/plugins`, `/api/plugins/<id>/enable`.
- **Home Assistant:** REST (`/api/states`, `/api/services/<domain>/<service>`, `/api/conversation/process`).
- **KI:** OpenAI-kompatibel (`/models`, `/chat/completions`), Antwort als JSON `{"say", "actions"}`. Erlaubte
  Aktionen: `echo.set`, `echo.identify`, `ha.light`, `ha.ring`, `ha.scene`, `ring.live`, `ring.stop`, `delay`,
  `run.shortcut` – höchstens 10, keine Rekursion, Farben nur `#RRGGBB`, Effekte nur aus der bekannten Liste.
- **Abkürzungen:** `{"name","icon","steps"}`; Schritte werden vor dem Ausführen gegen eine Whitelist geprüft
  (Abkürzungstiefe max. 2).

<details>
<summary><b>Selbst bauen</b> (ohne Gradle: JDK 17 + Android Build-Tools 35.0.0)</summary>

Die Toolchain (JDK im Ordner `tools/jdk`, Build-Tools 35.0.0 und Platform `android-35` unter `tools/sdk`) liegt
nicht im Repository. `build.sh` erwartet sie dort:

```bash
./build.sh        # erzeugt dist/EchoWerk.apk und prüft Signatur + Manifest
```

Ablauf: `aapt2 compile` und `aapt2 link` (Assets aus `app/assets`), `javac` gegen `android.jar` und
`core-lambda-stubs.jar`, `d8` erzeugt `classes.dex`, `zipalign`, danach `apksigner` mit dem lokalen
Entwickler-Schlüssel `tools/echowerk.keystore` (wird beim ersten Lauf mit `keytool` erzeugt, Standardpasswort
`android` – kein Geheimnis).

Tests (brauchen Node 20+ und `python3`):

```bash
node app/tests/run_tests.js                               # 25 Protokoll- und Logiktests gegen ein Fake-Echo
NODE_PATH=tools/jsdom/node_modules node app/tests/ui_smoke.js   # 11 UI-Schritte in JSDOM (jsdom unter tools/jsdom)
```

</details>

<details>
<summary><b>Projektbaum</b></summary>

```
app/
  assets/index.html, css/style.css        Oberfläche (deutsch, dunkel/hell)
  assets/js/crypto.js                     X25519 + BLAKE2b (aus echo-dot-assist/web/crypto.js, MIT)
  assets/js/store.js, api.js, actions.js, ai.js, ui.js, app.js
  java/de/echowerk/app/MainActivity.java  WebView-Hülle, Asset-Auslieferung, HTTP-Brücke, Zurück-Taste
  res/                                    Ressourcen, adaptives Icon (12-Punkt-Ring)
  AndroidManifest.xml
  tests/run_tests.js, tests/ui_smoke.js
build.sh                                  APK-Build ohne Gradle
docs/banner.svg, docs/01-echo.jpg …      Banner und Screenshots der Startseite
analysis/report.md                        Reverse-Engineering-Bericht
analysis/ledger.md                        Belegkette (SHA-256-verkettet)
GATES.md, REVIEW.md                       Prüfplan mit Ergebnissen, Code-Review
```

</details>

---

## Hinweis

- **Voraussetzung:** echo-dot-assist (hassmic) auf dem Echo. Ein Echo mit Amazon-Originalfirmware wird nicht
  angesprochen; echo-dot-assist selbst verlangt Bootloader-Unlock und Schreiben der Systempartition. Die
  Assist-Pipeline (welcher Gesprächsagent auf dem Echo antwortet) wird in Home Assistant gewählt, nicht über die
  Echo-API – EchoWerk erklärt das im Tab KI.
- **Sicherheit:** Die Echo-API und übliche HA-/Ollama-Adressen im LAN sind HTTP ohne TLS; für Home Assistant und
  KI-Endpunkte außerhalb des LAN gehören `https://`-Adressen in die Konfiguration. HA-Token und KI-Schlüssel
  liegen nur im app-privaten `localStorage` und werden nicht geloggt. Der Geräteschlüssel (`ew.sk`) bleibt auf dem
  Handy. Der Login am Echo braucht einen physischen Tastendruck.
- **Geprüft / nicht geprüft:** 25 Logiktests und 11 UI-Schritte (JSDOM) sind grün, Build und Signatur sind
  verifiziert. Die App lief **nicht** auf einem echten Android-Gerät oder Emulator und wurde nicht an einem echten
  Echo getestet; die Oberfläche wurde nicht auf einem Handy angesehen. Details in `GATES.md`.
- **Rechtliches:** EchoWerk steht in keiner Verbindung zu Amazon. „Alexa“ und „Echo“ sind Marken von Amazon und
  werden nur beschreibend verwendet. Protokollwissen und `app/assets/js/crypto.js` stammen aus
  [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) (MIT, Commit `b4016c43…`). Der
  Upstream beschreibt sich selbst als KI-geschrieben und ungeprüft. EchoWerk steht unter der MIT-Lizenz (siehe
  [LICENSE](LICENSE)).
