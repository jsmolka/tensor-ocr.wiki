# tensor-ocr

## Used Technologies
- Python Interpreter
  - v3.6 64-Bit (v3.7 is not compatible with tensoflow)
  - All dependecies should be written to a requirements.txt
- Tensorflow
  - installation over pip
  - we use Tensorflow 1.10 stable (use tensorflow-gpu if you have one)
- Keras
  - High-Level API for Tensorflow 
  - recommended everywhere, because of tensoflows horrible API's
- PyQt
  - (or wxPython)
  - for GUI creation
- Git
  - write your IDE specific data like .idea in the .gitignore
  - use a new branch for features

## TODO

### Pflichtenheft schreiben
- Toni (mit Zuarbeit der anderen)

### GUI Prototyp erstellen (auch fürs Pflichtenheft)
- Julian

### Daten zum Trainieren des Modells erstellen/beschaffen
- Einen der vielen vorgefertigten Datensätze im Internet verwenden.
- NIST Handprinted Forms and Characters: https://catalog.data.gov/dataset/nist-handprinted-forms-and-characters-nist-special-database-19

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
- colab.research.google.com -> Zum Testen und zur Veranschaulichung mit Jupyter-Notebooks arbeiten (gibt auch GPUs)
- as reference: https://www.nist.gov/services-resources/software/public-domain-ocr