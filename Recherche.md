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

## O*NET
O*Net ist eine US-amerikanische Ontologie für den Arbeitsmarkt. Es ist unterteilt in 6 Kategorien:
* **Worker Characteristics** (Enduring characteristics that may influence both performance and the capacity to acquire knowledge and skills required for effective work performance)
* **Worker Requirements** (Descriptors referring to work-related attributes acquired and/or developed through experience and education)
* **Experience Requirements** (Requirements related to previous work activities and explicitly linked to certain types of work activities)
* **Occupational Requirements** (A comprehensive set of variables or detailed elements that describe what various occupations require)
* **Workforce Characteristics** (Variables that define and describe the general characteristics of occupations that may influence occupational requirements)
* **Occupation-Specific Information** (Variables or other Content Model elements of selected or specific occupations)

## ESCO vs O\*NET
ESCO beschränkt sich hauptsächlich auf die Kompetenzen und Skills, während O\*NET auch weitere Faktoren wie bspw. Interessen oder Arbeitsstil miteinbezieht. O\*NET ist daher vielfältiger, was in unserem Rahmen jedoch nicht unbedingt erforderlich ist.

ESCO ist für Europa entwickelt, O\*NET für die USA, die Prioritäten und Anforderungen könnten hierbei abweichen.

ESCO unterstützt 27 Sprachen, O\*NET gibt es nur in Englisch

Es wurde ein Mapping von ESCO zu O\*NET entwickelt, wo zu jedem ESCO Beruf mindestens ein O\*NET Beruf gemappt wurde. Hiermit wäre es auch möglich beide Ontologien zu verwenden. Bspw. zuerst ESCO für die Sprachen-Inklusivität und dann Mapping zu O\*NET für erweiterte Eigenschaften und Anforderungen.