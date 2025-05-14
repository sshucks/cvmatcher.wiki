# Generelle Ansätze
## CV Retrieval System based on job description matching using hybrid word embeddings
-	Verwendet vortrainierte embeddings (CBOW – Word2Vec)
-	Trainiert eigene embeddings (domänenspezifischer Korpus)
-	Angleichen der Dimensionen mit PCA auf die vortrainierten embeddings
-	3 Methoden zum Kombinieren (Summe, gewichtete Summe, Selektion)
Eigene embeddings wurden nur auf 5 verschiedene Jobs trainiert -> bei match mit solch einem Job -> eigens-trainierte embeddings, sonst vortrainierte embeddings

eigens-trainierte embeddings verbessern den score nur bei bereits bekannten cvs


## Vortrainiertes Modell auf ESCO:
-	Multilingual
-	Domänenspezifisch und somit leistungsstärker als einfache embeddings

https://huggingface.co/jjzha/esco-xlm-roberta-large

## LLMs (Mixtral (8x7B))
https://www.ijcai.org/proceedings/2024/1011.pdf

Workflow mit ESCOXLM-R und Mistral LLM

![image](https://github.com/user-attachments/assets/9c89b87b-ccf9-4993-8ff7-137f9204a2fb)

LLM extrahiert Skills und Kompetenzen aus CVs, diese extrahierten Skills werden dann mit ESCOXLM-R gelabelt. Das Jobangebot wird direkt mit ESCOXLM-R gelabelt. Das Matching wird dann wieder vom LLM durchgeführt welches auch textuell die Bewertung beschreiben kann.

Modell multilingual -> wurde hauptsächlich mit Englisch und Spanisch getestet.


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
## JobBERT
[JobBERT:  Understanding Job Titles through Skills](https://arxiv.org/pdf/2109.09605)

JobBERT ist ein neuronales Repräsentationsmodell, das entwickelt wurde, um Stellentitel zu verstehen und zu modellieren. Sein Hauptziel ist die Normalisierung von Stellentiteln; das heißt, Stellentitel in verschiedenen und nicht standardisierten Formaten in eine standardisierte und verständliche Form zu bringen. Dies ist für verschiedene HR-Prozesse (Personalwesen) wie Online-Rekrutierung, interne Organisation und Extraktion wertvoller Informationen sehr wichtig.   


### Wie funktioniert es?

JobBERT basiert auf der Annahme, dass Fähigkeiten die wesentlichen Komponenten sind, die eine Stelle definieren. Dieses Modell erstellt eine Vektorrepräsentation von Stellentiteln, indem es ein vortrainiertes Sprachmodell (wie BERT) mit Kookkurrenz-Informationen aus Fähigkeitslabels erweitert, die aus Stellenausschreibungen extrahiert wurden. Mit anderen Worten, JobBERT lernt, die Bedeutung eines Stellentitels durch die Fähigkeiten zu verstehen, die typischerweise mit dieser Stelle verbunden sind.   

Ein wichtiges Merkmal von JobBERT ist die Verwendung des Distant Supervision-Ansatzes. Das bedeutet, dass das Modell nicht auf einem großen Datensatz mit manuell gelabelten Stellentiteln trainiert werden muss. Stattdessen werden vorhandene Stellenausschreibungen, die Titel und Beschreibungen von Fähigkeiten enthalten, verwendet, um einen automatischen Trainingsdatensatz zu erstellen.   

Das JobBERT-Modell besteht aus einem BERT-basierten Encoder, der Vektorrepräsentationen von Stellentiteln erzeugt. Die Zuordnung eines Stellentitels zu standardisierten Titeln erfolgt basierend auf der Nähe im Vektorraum dieser Repräsentationen. Das Modell enthält auch einen Gating-Mechanismus, der es ihm ermöglicht, irrelevante Wörter im Stellentitel (wie z. B. Orte) zu ignorieren und wichtigeren Wörtern mehr Gewicht zu geben.   

### Ergebnisse und Errungenschaften:

Der Artikel zeigt, dass JobBERT bei der Aufgabe der Normalisierung von Stellentiteln zu erheblichen Verbesserungen im Vergleich zur Verwendung generischer Satz-Encoder führt. Die Autoren haben auch einen neuen Evaluierungs-Benchmark für die Normalisierung von Stellentiteln veröffentlicht, um Vergleiche und Benchmarking verschiedener Methoden zu ermöglichen.   

Zusammenfassend lässt sich sagen, dass JobBERT eine effektive und effiziente Lösung für das Problem der Normalisierung von Stellentiteln bietet, die durch das Verständnis der mit den Berufen verbundenen Fähigkeiten und die Verwendung von Distant Supervision die Einschränkungen früherer Methoden überwindet.
## CareerBert
[CareerBERT: Matching resumes to ESCO jobs ](https://pdf.sciencedirectassets.com/271506/1-s2.0-S0957417425X00075/1-s2.0-S0957417425006657/main.pdf?X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF0aCXVzLWVhc3QtMSJHMEUCIGeVKCNlcykDLrVWYvcQCt5xr39C46ncBjQPHwH99grDAiEA63K1oOAmRvh41A2DmhGOXyNdY6g9gjyC2%2FE6EdMGIbEqswUIFhAFGgwwNTkwMDM1NDY4NjUiDOfmiGe9Cuph0JydDyqQBQebq%2BRgMNRgreewvG6qpWSAde9RlQwvz7C6QGy9g5NvwycDZJMW89LiD5AUvIFDSCuWTEBUGAavWVX6ry9OFWliENLfFN0BufVz%2Fxwhr2GehueaGJtJu%2BDJo3FWmkOycWCMcX69OKXDxH1kia%2FW0RXuV569GqYdDq3hmgqx5L02hZkwaEWOWVkrqgm4as%2BOS0P9EL6C4GezakyKUXY6tXVqRHUNiRntBBkgSGkrQJXT2gMy8Yq%2BaNQI4GgojvImPjpH9DXYs4%2BC%2B%2FRJhMYJeRW9RzoVR3BZgDcdNjBOcQAB0e4wol6yDqtl06My4LKJ8yAgkoANbj56g2SlAxiHx8tC04GsOqwh63sJ6poUco%2BL3qGJN8VtuK2W%2Fq%2FQC%2BKvTgoqI12b5alszIFsjIppQjLj7Nuf7aebgCF7%2FkdbUzcuiFY69OjA0cv57dqZeZ2SALK92sw0k9PiLS1yuSLx5oR0Yqz7oigVjlVCJpl36oFuoeHcqaWXvWXK0%2FQdZRqSFhc6ABm1IIdaYVa4MHvp0couJrU2bUU47iiUyIYkqc4IZbMKOlIkE%2BncE1LfrxrS70SAOdbImVIDr3Bc3BWkihyQYoJIqDD2kZTMsOxvFSGBdiGllw0FyQnCFGjmyCLMJl1OK6KItUpxixf%2BRZ7zFfo1BA2Z9KXlC%2FUpu6UTqd6uJ6Nj%2Fn5DFUy9G1cagYssQ8o8jrCYkP1SDlMVBE04ARMnarvnh4b7s0VIYkyQlNs5zb61B1jsR%2Fc5akJd8u1%2Bpwt1gkkmkXBbhvcx1GdnXsHukuvcPS4szeV6BMTKcaM%2BeOop1ZpS30Ajjif9wvqvv5Yl8PakDh03L0CLvShtOerZ2cvwcI52GHyCcUOWajNzMIicksEGOrEB1XRdrK39BPLF0yeO%2F0qCnyUwQdjScCRZmhPGrZCb6fQXEgWCBKfNeFs5LvRDuSjWO6jyXktc0h8QAqsmubmReZ18WxOZgMSJEpOaYgqFXGqJMjbm9boQ2b1eB%2FMKPaL4jXriMh68xPT%2FiXfa7n480jiFXoBJgpIgMMlml6a3fJGVCuZEfB2rUcjnIJh5OZ5H0EkpWANqejHDT5nr3mRY5utihgI9tfiGeFghCkgEL5sS&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20250514T135925Z&X-Amz-SignedHeaders=host&X-Amz-Expires=300&X-Amz-Credential=ASIAQ3PHCVTYWIPG7YHC%2F20250514%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=97c0f9e112d85c80ec64f1f836e730218312ccfd97bb2a46850d4023691d6323&hash=f4932f780df4ae68d63b3ce70e15a905411b33b20b087cb4e2fde5ec8d807685&host=68042c943591013ac2b2430a89b270f6af2c76d8dfd086a07176afe7c76c2c61&pii=S0957417425006657&tid=spdf-e61186a7-3be3-413a-adde-a6049d2d6708&sid=b65061724671a34f551bd13603948d771881gxrqb&type=client&tsoh=d3d3LnNjaWVuY2VkaXJlY3QuY29t&rh=d3d3LnNjaWVuY2VkaXJlY3QuY29t&ua=011358560604040654&rr=93faea7eee7c5baa&cc=at)

CareerBERT ist ein neuartiger Ansatz für Stellenempfehlungssysteme. Es hilft dabei, basierend auf unstrukturierten Textdaten wie Lebensläufen, genauere und umfassendere Stellenempfehlungen zu geben.   

Kernansatz: Das Modell konzentriert sich darauf, Lebensläufe und ESCO-Stellen (ESCO steht für European Skills, Competences, Qualifications and Occupations) in einem gemeinsamen Einbettungsraum (shared embedding space) abzugleichen. Dies geschieht durch die Umwandlung von Lebensläufen und Stellen (oder ESCO-Stellenklassifikationen) in Vektoren in diesem gemeinsamen Raum. 
  
CareerBERT basiert auf der Sentence-BERT (SBERT) Architektur, die wiederum auf BERT basiert. SBERT eignet sich zur Generierung semantisch bedeutsamer Vektoren (Embeddings) für Sätze und längere Texte.   
Datenquellen: Der Artikel verwendet für das Training von CareerBERT eine Kombination von Daten aus der ESCO-Taxonomie  (die einen standardisierten Rahmen für die Beschreibung von Berufen bietet ) und Stellenausschreibungen der EURopean Employment Services (EURES)  (die reale Beispiele für Stellenbeschreibungen liefern ).  
 
Trainingsweise: Das Modell wird trainiert, um Repräsentationen von Lebensläufen und Stellen im gemeinsamen Einbettungsraum zu erstellen, sodass ähnliche Elemente (passende Lebensläufe und Stellen) im Vektorraum nahe beieinander liegen. Der Artikel beschreibt einen Ansatz zur Erstellung des Trainingsdatensatzes, der die Kombination von Stellentiteln mit zugehörigen Informationen aus ESCO-Daten (wie Fähigkeiten, Synonymen und Beschreibungen) einschließt. Es werden auch "Stellenanzeigen-Zentroiden" und "Stellen-Zentroiden" aus EURES-Daten berechnet.   
Ergebnisse und Vergleiche:

In den Experimenten zeigte CareerBERT (insbesondere mit jobGBERT als Basismodell) eine bessere Leistung als traditionelle und einige hochmoderne Embedding-Methoden bei der Zuordnung von EURES-Stellenanzeigen zu ESCO-Stellenbeschreibungen.   
Die menschliche Evaluation mit realen Lebensläufen und HR-Experten bestätigte die Wirksamkeit von CareerBERT bei der Generierung relevanter Stellenempfehlungen.   


## Bert Modell 
[Enhancing Job Matching Through Natural  Language Processing: A BERT-based Approach](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10939860)
Basierend auf diesem Artikel sind die folgenden nützlichen Informationen über BERT enthalten:

Verbesserung des Sprachverständnisses im Kontext: BERT verbessert die Fähigkeit von Maschinen, Sprache im Kontext zu verstehen.
Training auf großen Textmengen: BERT wurde auf riesigen Textmengen trainiert, was ihm ermöglicht, komplexe Details der Sprache zu erfassen.
Vielseitige Anwendungen in NLP: Diese Eigenschaft macht BERT sehr vielseitig für verschiedene Aufgaben der Verarbeitung natürlicher Sprache.
Anpassungsfähigkeit und überlegene Leistung: Die Hauptstärke von BERT liegt in seiner Anpassungsfähigkeit an spezifische Bedürfnisse, was eine überlegene Leistung in zielgerichteten Anwendungen ermöglicht. Diese Anpassungsfähigkeit unterscheidet es von vielen anderen Algorithmen.
Präzise Übereinstimmung in Stellenempfehlungssystemen: In Stellenempfehlungssystemen liefert BERT eine präzise Übereinstimmung, indem es Stellenbeschreibungen und Benutzerlebensläufe mithilfe von Deep-Learning-Modellen in semantisch bedeutungsvolle Darstellungen kodiert, wodurch die Relevanz und Qualität von Stellenempfehlungen verbessert wird.
Überlegene Leistung in der Bewertung: Im Vergleich zu den Techniken der Kosinus-Ähnlichkeit und der Jaccard-Ähnlichkeit in diesem Artikel hat BERT eine insgesamt überlegene Leistung gezeigt. Seine hohe Recall-Rate und sein F1-Score unterstreichen seine überlegene Fähigkeit, die ähnlichsten Entitäten genau zu identifizieren. Das hochmoderne kontextbezogene Verständnis und die Darstellung von BERT machen es zur effektivsten Methode zur Bewertung der Textähnlichkeit.

Verwendung in personalisierten Stellenempfehlungen: Das in diesem Artikel vorgestellte System verwendet BERT, um personalisierte Stellenempfehlungen auf der Grundlage von Lebenslaufdaten und Trends in Stellenbeschreibungen zu geben.

## Vergleich der Modelle Bert Modell und JobBert, SkillBert, CareerBert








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
https://www.onetcenter.org/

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

Es wurde ein Mapping von ESCO zu O\*NET entwickelt, wo zu jedem ESCO Beruf mindestens ein O\*NET Beruf gemappt wurde (https://esco.ec.europa.eu/en/about-esco/data-science-and-esco/crosswalk-between-esco-and-onet). Hiermit wäre es auch möglich beide Ontologien zu verwenden. Bspw. zuerst ESCO für die Sprachen-Inklusivität und dann Mapping zu O\*NET für erweiterte Eigenschaften und Anforderungen.