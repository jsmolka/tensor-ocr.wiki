# tensor-ocr

## Eingesetzte Technologien
- Python Interpreter
  - v3.6 64-Bit (v3.7 noch nicht mit tensorflow einsetzbar)
  - Alle verwendeten Abhängigkeiten müssten wir (wie bei pip) in eine requirements.txt schreiben.
- Tensorflow
  - installieren über pip
  - wir arbeiten mit Tensorflow 1.10 stable (noch ohne GPU)
- Keras
  - High-Level API für Tensorflow 
  - wird überall empfohlen, da Tensorflow einen Irrgarten an APIs bietet
- PyQt
  - (oder wxPython)
  - zum Erstellen der GUI
- Git
  - schreibt eure IDE-Ordner wie .idea in die .gitignore
  - jeder soll seinen eigenen dev-branch verwenden

## TODO

### Pflichtenheft schreiben
- Toni (mit Zuarbeit der anderen)

### GUI Prototyp erstellen (auch fürs Pflichtenheft)
- Julian

### Daten zum Trainieren des Modells erstellen
- https://supervise.ly/
  - Damit soll man künstliche Datensätze für sein Modell erzeugen können. Kann man sich mal näher anschauen.
  - Würde einem das manuelle Anlegen ersparen.
  - Auch das Trainieren von neuronalen Netzen ist möglich (braucht aber einen Linux PC mit CUDA).

### Daten für das Modell richtig formatieren
- Was man bekommt ist nicht unbedingt das was das Modell verlangt.
- Beste Möglichkeit herausfinden um die Bilder und sonstige Daten in die zur Verfügung stehenden Datenstrukturen zu konvertieren.

### Modell erstellen
- das wohl komplizierteste Teilstück
- für Bilderkennung (also auch OCR) werden oft Convolutional Neural Networks verwendet -> mit Keras modellieren
- Alternative: Supervisely

### Modell trainieren und exportieren
- falls zeitlich akzeptabel mit CPU
- falls zeitlich nicht akzeptabel mit GPU's versuchen (Tom, Julian)
- exportieren mit Keras zu JSON/YAML
- Alternative: Supervisely

### Programm zusammensetzen
- Trainiertes Modell, GUI und Programmlogik in ein Programm verpacken.
- Möglichst ein Standalone Programm erzeugen, alle Abhängigkeiten sollen in der Software schon enthalten sein.

## Offene Fragen
- Wer macht was?
- Wo wird mit welcher Technologie gearbeitet?

## Ressourcen 
- Lehrreiche Dokumentationen etc. kommen hier hin.
- colab.research.google.com -> Zum Testen und zur Veranschaulichung mit Jupyter-Notebooks arbeiten (gibt auch GPUs)