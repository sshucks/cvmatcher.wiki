# Parsing of Requirements

Combinations of use: LLM, LLM+ESCO

Input: File-Path

Output: Dict

	„industry_skills“: [string] (LLM parsing, ESCO embedding)
	„non_industry_skills!: [string] (LLM, ESCO embedding)
	„education“: 
		"field_of_study": [string]
		"degree": string

	„job_title“: [string]
	„professional_experience“: [dict]
		„duration“: DateTime delta (berechnen)
		„industry“:string
		„job_title“: string?
		„weight“: double —> (1…required, 0.5…nice to have)

# Parsing of CVs

Combinations of use:

Input: File-Path

Output: Dict
	
	„personal“: dict
		„name“: string
		„contact“: string
		„date_of_birth“: DateString
	„industry_skills“: [string] (LLM parsing, ESCO embedding)
	„non_industry_skills!: [string] (LLM, ESCO embedding)
	„education“: [dict]
		"field_of_study": string
		"degree": string
                "graduated": bool
	„professional_experience“: [dict]
		„duration“: DateTime delta (berechnen)
		„industry“:string
		„job_title“: string
		„weight“: double —> nach Duration &/o. Nach most recent job
		„responsibilites“: [string] —> in ESCO übersetzen
# Matching-Pipeline

hyper_params: {
	„llm_model“: string[],
	„esco_threshold“: float[],
	„esco_hierarchyDecayOcc“: float[],
	„esco_hierarchyDecaySkill“: float[]
}

1. Parsing Requirement
	* LLM (+ESCO)

2. Parsing CVs
	* LLM (+ESCO)

3. Matching
	* ESCO - Schnittmenge (Ganz oder pro Area)
	* JobBert - Similarity-Score 
	* LLM

4. Output
	* double [0,1]

5. Metriken

	* Output-Score durch threshold in zwei Klassen einteilen (eingeladen/nicht eingeladen)
	
	* —> Accuracy, Sensitivity, Specificity
	
	* Maximize Diff of Mean Scores between Classes
 


# Combinations

Parse Requirements | Parse CVs | Matching |   |  
-- | -- | -- | -- | --
LLM | LLM | LLM |   |  
none | none | LLM |   |  
LLM | LLM | JobBert |   |  
LLM + ESCO | LLM + ESCO | ESCO Schnittmenge |   |  
LLM + ESCO | LLM + ESCO | JobBert |   |  
LLM + ESCO | LLM + ESCO | LLM |   |  
Previous Group| Fecher API | LLM |   |  
Previous Group | Fecher API | JobBert|   |  
 | | |   |  

