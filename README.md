# DLBDSMLUSL01_D-Fallstudie

Begleitcode zur Fallstudie **„Datengetriebene Analyse psychischer Gesundheit in Tech-Unternehmen als Grundlage für ein betriebliches Präventionsprogramm“** im Kurs *Maschinelles Lernen – Unsupervised Learning und Feature Engineering (DLBDSMLUSL01_D)* an der IU Internationalen Hochschule.

## Inhalt und Ausführung

- `notebook.ipynb`: Vollständiger Python-Code zur Datenbereinigung, Feature Engineering, PCA, k-Means-Clustering und Visualisierung (inkl. aller vier Abbildungen der Ausarbeitung).
- `data/raw/mental-heath-in-tech-2016_20161114.csv`: Unveränderter Rohdatensatz (OSMI 2016).
- `requirements.txt`: Benötigte Python-Pakete.

Installation der Abhängigkeiten:

```bash
pip install -r requirements.txt
```

Anschließend kann `notebook.ipynb` direkt in Jupyter oder VS Code ausgeführt werden.

## Datenquelle und Lizenz

Open Sourcing Mental Illness, Ltd. (2016). *OSMI mental health in tech survey 2016*
[Datensatz]. Kaggle. https://www.kaggle.com/datasets/osmi/mental-health-in-tech-2016

Lizenz: CC BY-SA 4.0 — https://creativecommons.org/licenses/by-sa/4.0/

Die Datei unter `data/raw/` ist unverändert übernommen. Daraus abgeleitete,
bearbeitete Datensätze stehen ebenfalls unter CC BY-SA 4.0.
