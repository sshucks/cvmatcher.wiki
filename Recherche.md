# Generelle Ansätze
TBC

# Embeddings
## SkillBERT
**Quelle**:
[SKILLBERT: "SKILLING" THE BERT TO CLASSIFY  SKILLS!](https://openreview.net/pdf?id=TaUJl6Kt3rW)

Basierend auf dem gelesenen Paper bin ich zu folgenden Ergebnissen gekommen:
**Aktuell verwendetes Modell**
Modell: bert-base-german-cased

Typ: Allgemeines Sprachmodell

Limitation: Nicht spezialisiert auf berufliche oder skill-bezogene Daten → geringere Genauigkeit

SkillBERT – Spezielles BERT-Modell für Jobdaten
Trainiert auf: 700.000 Jobanzeigen & 2.997 individuelle Skills

Ziel: Zuordnung von Skills zu 40 Kompetenzgruppen

Vorteile:

Höhere Genauigkeit bei der Klassifikation von beruflichen Fähigkeiten

Berücksichtigt auch „Core“ vs. „Fringe“ Skills

Unterstützt durch zusätzliche Features wie Ähnlichkeitswerte und Clustering

# Scoring Methoden
TBC

# Modelle
TBC

# Ontologien
## ESCO 
(https://esco.ec.europa.eu/de)

"European Skills, Competences, Qualifications and Occupations" ist eine Ontologie für den europäischen Arbeitsmarkt. Sie ist aus 3 Säulen aufgebaut:
* Berufe
* Fähigkeiten und Kompetenzen
* Qualifikationen

Die einzelnen Säulen werden mit hierarchischen Taxonomien beschrieben. Bsp. Berufe:

2 - Akademische Berufe
* 21 - Naturwissenschaftler, Mathematiker und Ingenieure
  * 213 - Biowissenschaftler
    * 2133 - Umweltwissenschaftler

Zu jedem Beruf werden Fähigkeiten und Kompetenzen verlinkt, die zum Ausüben des Berufs erforderlich sind. Außerdem gibt es zu jedem Beruf alternative Bezeichnungen die das Zuordnen erleichtern.

Jeder Beruf / jeder Skill wird durch eine URI identifiziert wodurch eine Sprachunabhängigkeit besteht. Es gibt zu jeder Entity in jeder der 27 europäischen Sprachen ein label.

### Experiment
Es wurde getestet wieviele Anstellungs Positionen aus den extrahierten Lebensläufen erkannt werden, bei Matching über genaue Übereinstimmung mit Zuhilfenahme der hiddenlabels und altlabels die über ESCO zu Verfügung gestellt werden. Hierbei wurde nur ein Achtel aller gesuchten Positionen erkannt (7/56). Die Synonyme von ESCO sind hierbei also nicht ausreichend 