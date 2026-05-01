# Electron Desktop Client

Ein schlanker Desktop-Client auf Basis von [Electron](https://www.electronjs.org/), der eine lokal laufende Next.js-Webanwendung (betrieben via Docker) als natives Anwendungsfenster zugänglich macht. Ziel ist es, dem Endnutzer eine gewohnte Desktop-Erfahrung zu bieten – ohne dass er einen Browser öffnen oder eine URL kennen muss.

---

## Ausgangslage & Zielsetzung

Die eigentliche Anwendung ist eine **Next.js-App**, die als Docker-Container bereitgestellt und beim Kunden lokal betrieben wird. Sie läuft als Webdienst auf `localhost:3000`.

Das Problem: Endnutzer sollen die Anwendung nicht im Browser öffnen müssen. Stattdessen soll es ein installierbares Programm geben – wie jede andere Desktop-Software – das die Anwendung direkt als Fenster öffnet.

Die Lösung: Ein **Electron-Wrapper**, der beim Start ein natives Fenster öffnet und darin den lokalen Webdienst lädt. Der Installer wird mit **electron-builder** als `.exe`-Datei gebaut und kann direkt an Kunden ausgeliefert werden.

```
┌─────────────────────────┐
│   Electron Desktop App  │  ← dieser Client (installiertes Programm)
│  (BrowserWindow → UI)   │
└────────────┬────────────┘
             │ HTTP (localhost:3000)
┌────────────▼────────────┐
│   Next.js App (Docker)  │  ← läuft lokal beim Kunden
│   http://localhost:3000  │
└─────────────────────────┘
```

---

## Technologie-Stack

| Komponente       | Technologie                     |
|------------------|---------------------------------|
| Desktop-Framework | Electron                       |
| Installer-Build   | electron-builder (NSIS)        |
| Zielplattform     | Windows (x64)                  |
| Kommunikation     | HTTP zu lokalem Docker-Dienst  |

---

## Projektstruktur

```
├── main.js              # Electron Hauptprozess – öffnet das App-Fenster
├── package.json         # Abhängigkeiten & Build-Konfiguration
├── assets/
│   └── icon.ico         # App-Icon (für Installer & Taskleiste)
└── dist/                # Generierte Installer (nach dem Build – nicht committen!)
```

---

## Entwicklungsschritte

### Schritt 1 – Projektordner anlegen und initialisieren

Als erstes wurde ein neues Node.js-Projekt angelegt. Da das Projekt auch auf GitHub liegen soll, wurde es direkt über GitHub erstellt und dann lokal geklont.

```bash
git clone https://github.com/dev-mb/test-electron-builder.git
cd test-electron-builder
npm init -y
```

`npm init -y` erzeugt eine `package.json` mit Standardwerten. Diese wird in den folgenden Schritten erweitert.

---

### Schritt 2 – Abhängigkeiten installieren

```bash
npm install electron
npm install --save-dev electron-builder
```

- **electron** – Das Framework selbst. Wird als normale Abhängigkeit installiert, da es zur Laufzeit benötigt wird.
- **electron-builder** – Baut den plattformspezifischen Installer. Wird nur zur Entwicklungszeit gebraucht, daher `--save-dev`.

Nach der Installation trägt npm die Pakete automatisch in die `package.json` ein:

```json
"dependencies": {
  "electron": "^41.4.0"
},
"devDependencies": {
  "electron-builder": "^26.8.1"
}
```

---

### Schritt 3 – `package.json` anpassen

Die von `npm init -y` generierte `package.json` muss um drei Dinge ergänzt werden:

1. `"main"` auf `main.js` ändern (Electron braucht einen definierten Einstiegspunkt)
2. `"scripts"` um `start` und `build` erweitern
3. `"build"` Block für electron-builder hinzufügen

Die fertige `package.json` sieht so aus:

```json
{
  "name": "test-electron-builder",
  "version": "1.0.0",
  "description": "",
  "main": "main.js",
  "scripts": {
    "start": "electron .",
    "build": "electron-builder --win"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/dev-mb/test-electron-builder.git"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "type": "commonjs",
  "bugs": {
    "url": "https://github.com/dev-mb/test-electron-builder/issues"
  },
  "homepage": "https://github.com/dev-mb/test-electron-builder#readme",
  "dependencies": {
    "electron": "^41.4.0"
  },
  "devDependencies": {
    "electron-builder": "^26.8.1"
  },
  "build": {
    "appId": "de.dev-mb.meine-app",
    "productName": "Meine App",
    "win": {
      "target": "nsis",
      "icon": "assets/icon.ico"
    },
    "nsis": {
      "oneClick": false,
      "allowToChangeInstallationDirectory": true
    }
  }
}
```

**Erklärung der `build`-Optionen:**

| Option | Bedeutung |
|--------|-----------|
| `appId` | Eindeutige App-ID in Reverse-Domain-Notation |
| `productName` | Name der App, wie er im Installer und der Taskleiste erscheint |
| `target: "nsis"` | Erstellt einen klassischen Windows-Setup-Dialog |
| `oneClick: false` | Zeigt einen Installations-Wizard statt Stille-Installation |
| `allowToChangeInstallationDirectory` | Nutzer kann das Installationsverzeichnis wählen |
| `icon` | Pfad zum `.ico`-Icon für Installer und Taskleiste |

---

### Schritt 4 – Hauptprozess erstellen (`main.js`)

`main.js` ist die zentrale Datei der Electron-App. Sie öffnet beim Start ein natives Fenster (`BrowserWindow`) und lädt darin die URL des lokal laufenden Docker-Dienstes.

```js
const { app, BrowserWindow } = require('electron')

function createWindow() {
  const win = new BrowserWindow({
    width: 1280,
    height: 800,
    webPreferences: {
      nodeIntegration: false
    }
  })

  win.loadURL('http://localhost:3000')
}

app.whenReady().then(createWindow)

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit()
})
```

**Wichtige Punkte:**

- `nodeIntegration: false` – Deaktiviert den Zugriff auf Node.js-APIs im Renderer-Prozess. Da die App eine externe URL lädt, ist das aus Sicherheitsgründen wichtig.
- `win.loadURL('http://localhost:3000')` – Lädt den lokal laufenden Docker-Dienst. Der Port muss mit dem des Docker-Containers übereinstimmen.
- `app.on('window-all-closed', ...)` – Beendet die App, wenn alle Fenster geschlossen werden (unter macOS ist das Standardverhalten anders, daher der `platform`-Check).

---

### Schritt 5 – Lokal testen

Bevor ein Installer gebaut wird, lässt sich die App direkt aus dem Projektordner starten:

```bash
npm start
```

Voraussetzung: Der Docker-Container der Next.js-App muss bereits laufen, damit das Fenster etwas anzeigt. Ohne laufenden Dienst zeigt Electron eine Fehlerseite.

---

### Schritt 6 – Installer bauen

```bash
npm run build
```

electron-builder kompiliert die App und erzeugt einen Windows-Installer (`.exe`) im Ordner `dist/`. Der Vorgang dauert je nach System 1–3 Minuten, da electron-builder Electron-Binaries herunterlädt und verpackt.

Der fertige Installer kann direkt an Endnutzer weitergegeben werden.

> **Hinweis für Cross-Platform-Builds:** Einen Windows-Installer (`--win`) kann man auch unter Linux/macOS bauen, allerdings sind manche nativen Abhängigkeiten problematisch. Am zuverlässigsten baut man Windows-Installer unter Windows.

---

## Voraussetzungen (Endnutzer)

- Windows 10 oder neuer
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installiert und gestartet
- Der zugehörige Docker-Container der Anwendung muss laufen

> Der Client startet den Container **nicht automatisch**. Soll Docker beim Systemstart automatisch hochfahren, kann der Container mit dem Flag `--restart always` konfiguriert werden:
> ```bash
> docker run --restart always ...
> ```

---

## Konfiguration

Die URL des Dienstes ist fest in `main.js` hinterlegt:

```js
win.loadURL('http://localhost:3000')
```

Läuft der Docker-Container auf einem anderen Port, muss dieser Wert angepasst und die App neu gebaut werden. Eine mögliche Verbesserung wäre eine externe Konfigurationsdatei oder ein Einstellungsdialog, über den der Port zur Laufzeit geändert werden kann.

---

## Bekannte Einschränkungen

- Wenn der Docker-Container beim Start der App nicht läuft, zeigt das Fenster eine leere Fehlerseite. Eine nutzerfreundliche Fehlermeldung oder ein Retry-Mechanismus ist noch nicht implementiert.
- Der Client prüft beim Start nicht aktiv, ob Docker läuft oder der Container erreichbar ist.
- Aktuell nur Windows als Zielplattform konfiguriert. Linux und macOS-Builds wären über electron-builder ohne große Änderungen ergänzbar.


