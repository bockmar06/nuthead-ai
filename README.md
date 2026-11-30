# Nuthead AI

<p align="center">
  <strong>Automatisierte KI-Workflows für macOS.</strong><br>
  Von Rohmaterial bis finalem Schnitt – lokal, schnell und kontrolliert.
</p>

<p align="center">
  <a href="https://github.com/bockmar06/nuthead-ai/releases">
    <img alt="Latest Release" src="https://img.shields.io/github/v/release/bockmar06/nuthead-ai?color=1f2937&label=Release">
  </a>
  <a href="https://github.com/bockmar06/nuthead-ai">
    <img alt="Platform" src="https://img.shields.io/badge/platform-macOS-1f2937">
  </a>
  <img alt="Workflows" src="https://img.shields.io/badge/workflows-ready-c65a2a">
</p>

Nuthead AI ist eine macOS-App für wiederholbare Videoproduktions-Workflows. Wähle einen vorgebauten Ablauf, füge deine Medien hinzu und lasse Nuthead AI die passenden Verarbeitungs-, Synchronisations- und Schnittschritte koordinieren.

## Workflow-Auswahl

Die Startansicht gruppiert Workflows übersichtlich nach ihrem Einsatzzweck:

- **A-Roll – Trim Talking-Head & Voiceovers**
- **B-Roll – Prepare Footage**
- **More Tools**

Jede Karte zeigt sofort, ob ein Workflow vollständig lokal läuft oder zusätzlich KI-Dienste verwendet.

<img width="100%" alt="Nuthead AI Workflow-Auswahl" src="https://github.com/bockmar06/nuthead-ai/raw/main/assets/nuthead-workflows.png">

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

<img width="100%" alt="Nuthead AI Projekt- und Workflow-Einstellungen" src="https://github.com/bockmar06/nuthead-ai/raw/main/assets/nuthead-project.png">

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

### Unrestricted AI options

Nuthead AI unterstützt unterschiedliche Sprachmodelle und Auswahlmöglichkeiten. Je nach Workflow kann die Ausführung lokal oder über einen verbundenen Dienst erfolgen.

## Prepare & Synchronize B-Roll

Für komplexere Schnittabläufe stellt Nuthead AI LUT-Regeln zur Verfügung. Damit lassen sich Datei, Ordner oder Kamera automatisch einem passenden Look zuweisen.

<img width="100%" alt="Nuthead AI LUT-Regel-Editor" src="https://github.com/bockmar06/nuthead-ai/raw/main/assets/nuthead-lut.png">

### LUT-Regeln

LUT-Regeln werden von oben nach unten geprüft:

1. Auswahl der passenden Quelle
2. Filter nach Ordner, Datei oder Kamera
3. Zuordnung einer eigenen LUT
4. Fallback-LUT bei keinem Treffer

Die Regeln bleiben gemeinsam mit dem Projekt gespeichert und können als persönlicher Standard wiederverwendet werden.

## Weitere Werkzeuge

<table>
<tr>
<td width="25%" align="center"><strong>Video</strong></td>
<td width="75%">

**Video Compressor**

Reduziert die Dateigröße von Material mit LUT- und Bildanpassungen und bereitet optimierte Footage-Ausgaben vor.

</td>
</tr>
</table>

## Ausgabe & Kompatibilität

Nuthead AI übernimmt Resolution, Bildrate und Farbraum aus dem Projekt oder lässt die Einstellungen manuell konfigurieren.

- Automatische 4K-, HD- und Quellauflösung
- Frei wählbare FPS
- Rec. 709 und weitere Farbräume
- Mehrsprachige Eingaben
- Mehrere lokale und externe Verarbeitungsoptionen

## Releases

Aktuelle Builds, Downloads und Versionshinweise:

<p>
  <a href="https://github.com/bockmar06/nuthead-ai/releases">
    <strong>Neueste Releases ansehen →</strong>
  </a>
</p>

## Produktseite

Die begleitende Website befindet sich in [`index.html`](./index.html).

<p align="right"><em>Nuthead AI — more flow, less friction.</em></p>
