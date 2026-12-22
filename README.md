# AI Resume Screening Agent

## Project Overview

The **AI Resume Screening Agent** is an AI-powered recruitment automation system built using n8n, Google Gemini, and LangChain.

The system automates the initial resume screening process by extracting information from uploaded PDF resumes, storing resume content as vector embeddings, and comparing candidate qualifications against dynamically submitted job descriptions.

It generates structured screening reports containing skill matches, relevant experience, educational qualifications, missing skills, strengths, areas for improvement, and an overall match percentage.

## Objectives

- Automate the initial resume screening process.
- Extract text and information from PDF resumes.
- Store candidate resume information using vector embeddings.
- Compare resumes against dynamically submitted job descriptions.
- Identify required and preferred skill matches.
- Evaluate relevant projects, internship experience, and education.
- Generate structured AI-powered screening reports.
- Automatically deliver screening results through Gmail.
- Support human decision-making in recruitment.

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | AI-powered resume evaluation |
| LangChain | LLM and vector database integration |
| Simple Vector Store | Resume embedding storage |
| Google Gemini Embeddings | Semantic representation of resume content |
| JavaScript | Resume processing and report formatting |
| Gmail | Automated screening report delivery |
| PDF Extraction | Extracting resume text |

## Workflow Architecture

The workflow consists of two major processes.

### 1. Resume Submission and Storage

Candidates submit their information through an n8n form.

**Input fields:**
- Candidate Name
- Email Address
- Resume (PDF)

**Processing steps:**

1. **Resume Submission:** Collects candidate information and PDF resume.
2. **Extract from File:** Extracts text from the uploaded PDF.
3. **Prepare Resume Metadata:** Organizes candidate name, email, extracted resume text, and source filename.
4. **Store Resume Embeddings:** Stores the resume content in the vector database.
5. **Default Data Loader:** Converts resume text into documents and attaches metadata.
6. **Embeddings Google Gemini:** Generates vector embeddings using Google Gemini.
7. **Simple Vector Store:** Stores the resume embeddings using the memory key `resume_screening_key`.

### 2. Job Description and Resume Evaluation

Recruiters submit a job description through a separate form.

**Processing steps:**

1. **Job Description:** Collects the job description dynamically.
2. **Retrieve Relevant Resumes:** Performs semantic search to retrieve relevant resumes from the vector database.
3. **Combine Resume Chunks:** Combines retrieved resume sections belonging to the same candidate.
4. **AI Resume Screening Evaluator:** Evaluates the complete resume against the submitted job description using Google Gemini.
5. **Format Screening Report:** Organizes the AI-generated evaluation into structured fields.
6. **Send a Message:** Sends the screening report through Gmail.

## Evaluation Criteria

The AI Resume Screening Agent evaluates candidates based on:

1. Required technical skills.
2. Preferred technical skills.
3. Relevant projects and internship experience.
4. Educational qualifications.
5. Data analytics and visualization experience.
6. Missing or insufficiently evidenced skills.

## Screening Report

The generated screening report contains:

- Candidate Name
- Candidate Email
- Required Skills Match
- Preferred Skills Match
- Relevant Experience
- Education Relevance
- Missing Skills
- Strengths
- Areas for Improvement
- Overall Match Percentage
- Recommendation
- Reason for Recommendation

### Recommendation Categories

| Recommendation | Meaning |
|---|---|
| Strong Match | Candidate demonstrates strong alignment with the job requirements. |
| Moderate Match | Candidate meets some requirements but has areas requiring improvement. |
| Low Match | Candidate demonstrates limited evidence of alignment with the job requirements. |

## Key Features

**1. PDF Resume Extraction**

Automatically extracts resume content from uploaded PDF documents.

**2. Semantic Resume Search**

Uses Google Gemini embeddings and Simple Vector Store to retrieve relevant resumes based on job description similarity.

**3. Dynamic Job Description Processing**

Recruiters can submit different job descriptions without modifying the workflow prompt for every position.

**4. AI-Based Evaluation**

Evaluates candidate qualifications using job-related evidence from the complete retrieved resume.

**5. Structured Screening Reports**

Generates organized reports with skill matches, strengths, missing skills, and recommendations.

**6. Automated Email Notifications**

Delivers screening reports through Gmail.

**7. Human-Centred Recruitment**

Provides decision-support information without replacing human hiring decisions.

## Setup Instructions

### Prerequisites

- n8n account
- Google Gemini API credentials
- Gmail account with OAuth2 authentication
- PDF resume for testing

### Configuration

1. Import the workflow JSON into n8n.
2. Configure Google Gemini API credentials.
3. Configure Gmail OAuth2 credentials.
4. Verify the resume submission form fields.
5. Configure the PDF extraction node.
6. Connect the document loader and Gemini embedding nodes to Simple Vector Store.
7. Ensure the memory key is `resume_screening_key` in both storage and retrieval nodes.
8. Activate or execute the workflow.

### How to Use

**Step 1:** Open the Resume Submission form.

**Step 2:** Enter the candidate's name and email address.

**Step 3:** Upload the candidate's resume in PDF format.

**Step 4:** Submit the resume to store its extracted content and embeddings.

**Step 5:** Open the Job Description Submission form.

**Step 6:** Enter the job description you want to evaluate against the stored resumes.

**Step 7:** The system retrieves relevant resumes and evaluates candidates using Google Gemini.

**Step 8:** Receive the generated screening report through Gmail.

## Important Considerations

- Resume content is extracted from PDF files.
- Semantic retrieval depends on the quality of resume text and embeddings.
- The current implementation uses an in-memory vector store, so stored embeddings may not persist after the n8n environment restarts.
- The match percentage is an AI-generated assessment and should not be treated as a definitive hiring score.
- Candidate information and resumes should be handled securely.
- Protected personal characteristics must not influence screening recommendations.
- Final recruitment decisions must always involve human review.

## Future Enhancements

- Support multiple resume formats, including DOCX.
- Add candidate comparison dashboards.
- Introduce recruiter-facing analytics.
- Add persistent vector database integration.
- Improve screening report visualization.
- Support bulk resume uploads.
- Add candidate filtering and ranking features.

## Conclusion

The AI Resume Screening Agent demonstrates how AI, semantic search, and workflow automation can simplify the initial recruitment screening process.

By integrating n8n, Google Gemini, LangChain, and vector embeddings, the system transforms manually submitted resumes into structured, job-specific screening reports.

The project aims to improve recruitment efficiency while maintaining transparency and human supervision in hiring decisions.

**Project Status:** Implemented

**Automation Platform:** n8n

**AI Model:** Google Gemini 3.5 Flash Lite

**Vector Database:** Simple Vector Store

**Embedding Model:** Google Gemini Embeddings

**Email Integration:** Gmail

**Decision Process:** Human-supervised recruitment
