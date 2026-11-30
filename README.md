# Nuthead AI

<p align="center">
  <strong>Automatisierte KI-Workflows für macOS.</strong><br>
  Von Rohmaterial bis finalem Schnitt – lokal, schnell und kontrolliert.
</p>

<p align="center">
  <a href="https://bewegtbild-bock.de/nuthead">
    <img alt="Nuthead AI Website" src="https://img.shields.io/badge/Website-Nuthead%20AI-c65a2a">
  </a>
  <a href="https://bewegtbild-bock.de/nuthead-ai/downloads/files/nuthead-ai.dmg">
    <img alt="Download Nuthead AI" src="https://img.shields.io/badge/Download-macOS-1f2937?logo=apple&logoColor=white">
  </a>
  <a href="https://github.com/bockmar06/homebrew-tap/blob/main/Casks/nuthead-ai.rb">
    <img alt="Homebrew version" src="https://img.shields.io/badge/Homebrew-v8.0.22-FBB040?logo=homebrew&logoColor=white">
  </a>
  <img alt="Requires macOS Tahoe" src="https://img.shields.io/badge/requires-macOS%20Tahoe-1f2937?logo=apple&logoColor=white">
</p>

<p align="center">
  <a href="https://bewegtbild-bock.de/nuthead">Produktseite</a> ·
  <a href="https://bewegtbild-bock.de/nuthead-ai.html">Website</a> ·
  <a href="https://bewegtbild-bock.de/nuthead-ai/downloads/files/nuthead-ai.dmg">Nuthead AI herunterladen</a> ·
  <a href="https://github.com/bockmar06/homebrew-tap">Homebrew &amp; MCP-Setup</a>
</p>

Nuthead AI ist eine macOS-App für wiederholbare Videoproduktions-Workflows. Wähle einen vorgebauten Ablauf, füge deine Medien hinzu und lasse Nuthead AI die passenden Verarbeitungs-, Synchronisations- und Schnittschritte koordinieren.

## Installation

Installiere Nuthead AI über Homebrew:

```sh
brew tap bockmar06/tap
brew install --cask nuthead-ai
```

Oder lade die App direkt herunter: **[Nuthead AI für macOS herunterladen (.dmg)](https://bewegtbild-bock.de/nuthead-ai/downloads/files/nuthead-ai.dmg)**.

Die aktuelle Cask-Version und Download-Informationen findest du in der [Homebrew-Cask-Definition](https://github.com/bockmar06/homebrew-tap/blob/main/Casks/nuthead-ai.rb).

## Workflow-Auswahl

Die Startansicht gruppiert Workflows übersichtlich nach ihrem Einsatzzweck:

- **A-Roll – Trim Talking-Head & Voiceovers**
- **B-Roll – Prepare Footage**
- **More Tools**

Jede Karte zeigt sofort, ob ein Workflow vollständig lokal läuft oder zusätzlich KI-Dienste verwendet. Screenshots werden ergänzt, sobald die Bilddateien im Repository unter `assets/` verfügbar sind.

## Workflows

<table>
<tr>
<td width="50%">

### Silence & Camera Sync Only

Synchronisiert Kameraperspektiven über Pausen und Audiointervalle. Keine Übersetzungen, keine Untertitel – nur sauber synchronisierte Aufnahmen.

**100% lokal**

</td>
<td width="50%">

### Scripted Talking-Head

Entfernt Füllwörter, falsche Starts, Filterwort-Wiederholungen und Pausen. Gesprochenes Material wird auf eine saubere, verständliche Tonspur reduziert.

**100% lokal**

</td>
</tr>
<tr>
<td>

### Any Talking-Head (Unscripted)

Verarbeitet auch ungeplante Aufnahmen: erkennt längere Pausen, filtert unerwünschte Sequenzen und bereitet das Material für den Schnitt vor.

**90% lokal · 10% online**

</td>
<td>

### Prepare B-Roll

Sortiert Clips chronologisch, entfernt verwackeltes Material und erkennt starke Kamerabewegungen.

**100% lokal**

</td>
</tr>
<tr>
<td colspan="2">

### Prepare and synchronize B-Roll

Ordnet vorbereitetes B-Roll-Material einem Projekt oder einer Audiodatei zu und legt es passend zum Zeitablauf zusammen.

**60% offline · 40% online**

</td>
</tr>
</table>

## Projekt konfigurieren

Nuthead AI zeigt für jeden Workflow genau die Inputs, Einstellungen und Ausgabeschritte, die für diesen Ablauf benötigt werden.

### Medien importieren

- Hauptspur für das Primärvideo
- Zusätzliche Kameraperspektiven oder B-Roll
- Mehrere Formate pro Projekt
- Übersichtliche Dauer- und Offset-Anzeige

### Schnitteinstellungen

Passe Arbeitsweisen direkt an deinen Inhalt an:

- Pausen in unterschiedlicher Stärke
- Optionales Entfernen von Filterwörtern
- Automatische oder manuelle Bearbeitung
- Resolution, FPS und Farbraum

### KI-Optionen

Nuthead AI unterstützt unterschiedliche Sprachmodelle und Auswahlmöglichkeiten. Je nach Workflow kann die Ausführung lokal oder über einen verbundenen Dienst erfolgen.

## Prepare & Synchronize B-Roll

Für komplexere Schnittabläufe stellt Nuthead AI LUT-Regeln zur Verfügung. Damit lassen sich Datei, Ordner oder Kamera automatisch einem passenden Look zuweisen.

### LUT-Regeln

LUT-Regeln werden von oben nach unten geprüft:

1. Auswahl der passenden Quelle
2. Filter nach Ordner, Datei oder Kamera
3. Zuordnung einer eigenen LUT
4. Fallback-LUT bei keinem Treffer

Die Regeln bleiben gemeinsam mit dem Projekt gespeichert und können als persönlicher Standard wiederverwendet werden.

## Weitere Werkzeuge

**Video Compressor** reduziert die Dateigröße von Material mit LUT- und Bildanpassungen und bereitet optimierte Footage-Ausgaben vor.

## Ausgabe & Kompatibilität

Nuthead AI übernimmt Resolution, Bildrate und Farbraum aus dem Projekt oder lässt die Einstellungen manuell konfigurieren.

- Automatische 4K-, HD- und Quellauflösung
- Frei wählbare FPS
- Rec. 709 und weitere Farbräume
- Mehrsprachige Eingaben
- Mehrere lokale und externe Verarbeitungsoptionen

## Updates

Die aktuelle App-Version wird über den Homebrew-Cask gepflegt. Installiere oder aktualisiere Nuthead AI mit:

```sh
brew update
brew upgrade --cask nuthead-ai
```

- [Aktuelle Cask-Version und Download](https://github.com/bockmar06/homebrew-tap/blob/main/Casks/nuthead-ai.rb)
- [Homebrew Tap: Installationshinweise und MCP-Setup](https://github.com/bockmar06/homebrew-tap)
- [Direkter App-Download (.dmg)](https://bewegtbild-bock.de/nuthead-ai/downloads/files/nuthead-ai.dmg)

## Mehr über Nuthead AI

- [Produktseite: bewegtbild-bock.de/nuthead](https://bewegtbild-bock.de/nuthead)
- [Nuthead AI Website](https://bewegtbild-bock.de/nuthead-ai.html)
- [Download Nuthead AI für macOS](https://bewegtbild-bock.de/nuthead-ai/downloads/files/nuthead-ai.dmg)
- [Homebrew Tap und MCP-Setup](https://github.com/bockmar06/homebrew-tap)

<p align="right"><em>Nuthead AI — more flow, less friction.</em></p>
