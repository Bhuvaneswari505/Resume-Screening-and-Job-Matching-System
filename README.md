# Resume-Screening-and-Job-Matching-System
NLP-based app in Python that extracts text from resumes, compares it with a job description using TF-IDF and cosine similarity, and ranks candidates by match score.  Topics/tags: python nlp tf-idf cosine-similarity streamlit resume-parser

# Resume Screening and Job Matching System

A Python application that ranks resumes against a job description using NLP, so a recruiter can shortlist candidates faster.

## Features
- Upload one or more resumes (PDF/DOCX/TXT)
- Paste a job description
- Text cleaning: lowercasing, punctuation and stop-word removal, lemmatisation
- Skill extraction using a keyword list ([Python, SQL, ...])
- Match score using TF-IDF vectors and cosine similarity
- Ranked results with matched and missing skills

## How It Works
1. Extract text from each resume ([PyPDF2 / pdfplumber]).
2. Clean and tokenise the text with [NLTK / spaCy].
3. Convert resumes and the job description into TF-IDF vectors.
4. Compute cosine similarity between each resume and the job description.
5. Rank candidates and show matched/missing skills.

## Tech Stack
Python, NLTK/spaCy, Scikit-learn, Pandas, [pdfplumber], [Streamlit]

## How to Run
git clone https://github.com/[your-username]/resume-job-matcher.git
cd resume-job-matcher
pip install -r requirements.txt
streamlit run app.py

## Example
Input: 5 sample resumes + 1 Data Analyst job description
Output: ranked list, e.g. Resume_3.pdf - [78%], Resume_1.pdf - [64%]
Use sample or fake resumes only. Do not upload real personal data.

## Limitations
- TF-IDF matches words, not meaning, so synonyms can be missed
- Skill list is manually defined
- Not meant to replace human hiring decisions; scores can be biased by resume formatting and wording

## Future Improvements
- Use sentence embeddings (e.g. Sentence-BERT) for semantic matching
- Add LLM-based summaries of each candidate
- Improve skill extraction with NER

## Author
[Your Name] - [LinkedIn / email]
