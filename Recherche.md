# General Approaches
## CV Retrieval System based on job description matching using hybrid word embeddings
- Uses pre-trained embeddings (CBOW - Word2Vec)
- Trains own embeddings (domain-specific corpus)
- Aligns the dimensions with PCA to the pre-trained embeddings
- 3 methods for combining (sum, weighted sum, selection)
Own embeddings were only trained on 5 different jobs -> if matched with such a job -> own-trained embeddings, otherwise pre-trained embeddings

self-trained embeddings only improve the score for already known cvs


## Pre-trained model on ESCO:
- Multilingual
- Domain-specific and therefore more powerful than simple embeddings

https://huggingface.co/jjzha/esco-xlm-roberta-large

## LLMs (Mixtral (8x7B))
https://www.ijcai.org/proceedings/2024/1011.pdf

Workflow with ESCOXLM-R and Mistral LLM

![image](https://github.com/user-attachments/assets/9c89b87b-ccf9-4993-8ff7-137f9204a2fb)

LLM extracts skills and competencies from CVs, these extracted skills are then labeled with ESCOXLM-R. The job offer is labeled directly with ESCOXLM-R. The matching is then carried out again by LLM, which can also describe the assessment textually.

Multilingual model -> was mainly tested with English and Spanish.




# Embeddings
## SkillBERT
**Source**:
[SKILLBERT: "SKILLING" THE BERT TO CLASSIFY  SKILLS!](https://openreview.net/pdf?id=TaUJl6Kt3rW)

Currently Used Model
Model: bert-base-german-cased
Type: General-purpose language model
Limitation: Not specialized in professional or skill-related data → lower accuracy

SkillBERT – Specialized BERT Model for Job Data
Trained on: 700,000 job postings & 2,997 individual skills
Goal: Mapping skills to 40 competence groups

Advantages:

Higher accuracy in classifying professional skills

Differentiates between “core” and “fringe” skills

Supported by additional features such as similarity scores and clustering



## JobBERT
[JobBERT:  Understanding Job Titles through Skills](https://arxiv.org/pdf/2109.09605)
JobBERT is a neural representation model designed to understand and model job titles.
Its main goal is the normalization of job titles—that is, converting various, often non-standardized job title formats into a standardized and comprehensible form. This is highly valuable for various HR processes such as online recruitment, internal organization, and the extraction of meaningful information.

How does it work?
JobBERT is based on the assumption that skills are the essential components that define a job. The model creates vector representations of job titles by enhancing a pre-trained language model (such as BERT) with co-occurrence information from skill labels extracted from job postings. In other words, JobBERT learns to understand the meaning of a job title through the skills typically associated with that position.

A key feature of JobBERT is the use of a distant supervision approach. This means the model doesn’t require a large dataset of manually labeled job titles for training. Instead, existing job postings that contain job titles and skill descriptions are used to automatically generate training data.

The JobBERT model consists of a BERT-based encoder that generates vector representations of job titles. The mapping of a job title to standardized titles is based on proximity within the vector space of these representations. The model also includes a gating mechanism that allows it to ignore irrelevant words in the job title (such as locations) and assign more weight to the important ones.

Results and Achievements:
The paper shows that JobBERT leads to significant improvements in the task of job title normalization compared to using generic sentence encoders. The authors have also introduced a new evaluation benchmark for job title normalization, enabling comparison and benchmarking of different methods.

In summary, JobBERT provides an effective and efficient solution to the problem of job title normalization. By understanding the skills associated with professions and using distant supervision, it overcomes the limitations of previous methods.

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

# Ontologies
## ESCO 
(https://esco.ec.europa.eu/de)

"European Skills, Competences, Qualifications and Occupations" ist eine Ontologie für den europäischen Arbeitsmarkt. Sie ist aus 3 Säulen aufgebaut:
* Occupations
* Skills and competences
* Qualifications

The individual pillars are described using hierarchical taxonomies. Example: Occupations:

2 - Academic occupations
* 21 - Natural scientists, mathematicians and engineers
  * 213 - Life scientists
    * 2133 - Environmental scientists

Skills and competences required to practice the profession are linked to each profession. There are also alternative labels for each profession that make it easier to assign them.

Each occupation/skill is identified by a URI, making it language-independent. There is at least one label for each entity in each of the 27 European languages.

### Experiment
It was tested how many employment positions are recognized from the extracted CVs when matching via exact match with the help of the hiddenlabels and altlabels provided via ESCO. Only one eighth of all positions searched for were recognized (7/56). The synonyms from ESCO are therefore not sufficient here. 

## O*NET
https://www.onetcenter.org/

O*Net is a US ontology for the labor market. It is divided into 6 categories:
* **Worker Characteristics** (Enduring characteristics that may influence both performance and the capacity to acquire knowledge and skills required for effective work performance)
**Worker Requirements** (Descriptors referring to work-related attributes acquired and/or developed through experience and education)
**Experience Requirements** (Requirements related to previous work activities and explicitly linked to certain types of work activities)
**Occupational Requirements** (A comprehensive set of variables or detailed elements that describe what various occupations require)
**Workforce Characteristics** (Variables that define and describe the general characteristics of occupations that may influence occupational requirements)
**Occupation-Specific Information** (Variables or other Content Model elements of selected or specific occupations)


## ESCO vs O\*NET
ESCO is mainly limited to competences and skills, while O\*NET also includes other factors such as interests or working style. O\*NET is therefore more diverse, but this is not necessary in our context.

ESCO is developed for Europe, O\*NET for the US, the priorities and requirements may differ.

ESCO supports 27 languages, O\*NET is only available in English

A mapping from ESCO to O\*NET was developed, where at least one O\*NET profession was mapped to each ESCO profession (https://esco.ec.europa.eu/en/about-esco/data-science-and-esco/crosswalk-between-esco-and-onet). This would also make it possible to use both ontologies. For example, first ESCO for language inclusivity and then mapping to O\*NET for extended properties and requirements.