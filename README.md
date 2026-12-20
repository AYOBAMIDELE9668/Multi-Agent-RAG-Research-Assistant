# Multi-Agent-RAG-Research-Assistant
An AI-powered research assistant that combines Retrieval-Augmented Generation (RAG) with specialised AI agents to analyse multiple research papers, retrieve relevant evidence, compare findings, verify claims, and generate structured research reports.
## 1. Project Overview

The Multi-Agent RAG Research Assistant is an intelligent research system designed to simplify the process of reviewing and analysing academic research papers.

Traditional research workflows often require researchers to manually read multiple papers, identify relevant information, compare findings, examine methodologies, and extract research gaps.

This project automates several of these activities through a multi-agent architecture powered by Google's Gemini model and semantic document retrieval.

The system processes uploaded PDF research papers, converts their contents into searchable text chunks, generates vector embeddings, retrieves relevant passages, and coordinates specialised AI agents to answer complex research questions.

The project also includes advanced capabilities for cross-document comparison, evidence tracking, answer quality evaluation, agent collaboration analysis, and research report export.

## 2. Project Objectives

The main objectives are to:

- Automate the analysis of multiple academic research papers.
- Build a semantic search system for research documents.
- Implement specialised AI agents for different research tasks.
- Improve research answers through evidence-based retrieval.
- Compare findings across multiple academic publications.
- Identify conflicting evidence and research gaps.
- Track document sources and page references.
- Evaluate generated research answers.
- Compare single-agent and multi-agent RAG approaches.
- Generate structured research reports.

## 3. Key Features

### A. PDF Document Processing

The system accepts multiple PDF research papers through Google Colab's file upload interface.

It performs:

- PDF upload.
- Text extraction using PyMuPDF.
- Page-level text extraction.
- Text cleaning and preprocessing.
- Document metadata extraction.
- Character-based text chunking.
- Source and page reference preservation.

Each extracted passage retains information about its original document and page number.

### B. Semantic Document Retrieval

The system uses Sentence Transformers to convert research passages into numerical vector embeddings.

Embedding model:

`sentence-transformers/all-MiniLM-L6-v2`

The generated embeddings are stored in NumPy arrays.

When a user submits a research question, the system:

1. Converts the question into an embedding.
2. Calculates cosine similarity against document embeddings.
3. Ranks document passages by similarity.
4. Retrieves the most relevant passages.
5. Passes the retrieved evidence to the research agents.

This enables semantic retrieval instead of relying exclusively on keyword matching.

### C. Multi-Agent Architecture

The core of the project is its specialised multi-agent architecture.

Each agent performs a specific research function.

#### 1. Research Planner Agent

Responsibilities:

- Understand the research question.
- Break complex questions into smaller research tasks.
- Identify the information required to answer each task.
- Produce a structured research plan.

#### 2. Document Retrieval Agent

Responsibilities:

- Search the embedded research documents.
- Retrieve relevant passages.
- Rank evidence using cosine similarity.
- Preserve document names and page references.
- Supply relevant evidence to the research analyst.

#### 3. Research Analyst Agent

Responsibilities:

- Analyse retrieved research passages.
- Identify important findings.
- Examine research methodologies.
- Compare findings across available evidence.
- Identify similarities and differences.
- Extract research limitations.

#### 4. Fact-Checking Agent

Responsibilities:

- Examine generated research claims.
- Compare claims against retrieved passages.
- Identify unsupported statements.
- Detect partially supported claims.
- Identify conflicting evidence.
- Assess whether claims have appropriate source references.

The current fact-checking agent evaluates evidence supplied by the retrieval workflow. It does not independently perform a separate retrieval operation.

#### 5. Report Generation Agent

Responsibilities:

- Consolidate outputs from the research agents.
- Organise findings into a structured report.
- Generate an executive summary.
- Present research findings.
- Include methodology and limitations.
- Highlight research gaps.
- Include available document and page citations.

### D. Multi-Agent Orchestration

The orchestrator coordinates the agents and manages the research workflow.

Current execution sequence:

1. Research Planner Agent.
2. Document Retrieval Agent.
3. Research Analyst Agent.
4. Fact-Checking Agent.
5. Report Generation Agent.

The orchestrator passes outputs between agents and combines their contributions into a final research report.

The current implementation uses sequential agent execution rather than concurrent processing.

### E. Cross-Document Research Comparison

This feature compares evidence retrieved from multiple uploaded research papers.

It examines:

- Similarities between research findings.
- Areas of agreement.
- Conflicting findings.
- Differences in research methodologies.
- Research limitations.
- Knowledge gaps.
- Opportunities for further research.

The comparison agent produces a structured report based on the retrieved passages.

### F. Research Evidence Tracking

The evidence tracking component records the passages retrieved for each research question.

Each evidence record contains:

- Evidence ID.
- Research question.
- Source document.
- Page number.
- Similarity score.
- Retrieved text.

The system stores these records in a Pandas DataFrame.

This provides a traceable record of the evidence used during research.

### G. Evidence Coverage Evaluation

The system measures how many uploaded documents contribute retrieved evidence to a research question.

It calculates:

- Total uploaded documents.
- Number of documents retrieved.
- Evidence coverage percentage.
- Number of retrieved passages.

Evidence coverage measures document representation. It does not establish whether the retrieved passages fully answer the research question.

### H. Research Answer Quality Evaluation

The project includes an LLM-based answer evaluation component.

It assesses generated answers using five criteria:

1. Relevance.
2. Evidence support.
3. Citation quality.
4. Completeness.
5. Consistency.

Each criterion receives a score from 1 to 5.

The evaluator also identifies weaknesses and suggests improvements.

These scores provide preliminary quality assessments. They are not independently validated benchmark measurements.

### I. Single-Agent vs Multi-Agent Comparison

The system includes two research approaches:

Single-Agent RAG:
- Retrieves relevant document passages.
- Sends the evidence to one Gemini generation call.
- Produces a research answer.

Multi-Agent RAG:
- Uses specialised research agents.
- Separates planning, retrieval, analysis, verification, and reporting.
- Produces a consolidated research report.

The comparison component examines both outputs based on:

- Answer relevance.
- Evidence coverage.
- Source attribution.
- Research depth.
- Conflicting evidence identification.
- Factual consistency.
- Overall answer quality.

The comparison is LLM-assisted and does not constitute a controlled experimental benchmark.

### J. Interactive Research Interface

The project includes an interactive interface built with IPyWidgets.

Users enter research questions and select between two operations:

- Run Multi-Agent Research.
- Compare Documents.

The interface displays generated research reports directly inside Google Colab.

### K. Research Report Export

Users can export generated research reports as text files.

Each exported report contains:

- Report title.
- Research question.
- Generated research findings.

The report is saved with a timestamped filename.

### L. Batch Research Processing

The system supports batch execution of multiple research questions.

For each question, it:

1. Runs the multi-agent research workflow.
2. Generates a research report.
3. Records execution status.
4. Stores the result.

Batch results are saved in JSON format.

### M. Research Data Persistence

The project saves important research artefacts, including:

- Extracted document chunks.
- Vector embeddings.
- Document metadata.
- Research evidence records.
- Batch research results.

Supported output formats include JSON, NPY and CSV.

## 4. System Architecture

The system follows a multi-stage RAG architecture.

```text
                USER
                  |
                  v
          Research Question
                  |
                  v
          Research Planner
                  |
                  v
          Document Retrieval
                  |
                  v
          Semantic Search
                  |
                  v
          Retrieved Evidence
                  |
                  v
          Research Analyst
                  |
                  v
          Fact-Checking Agent
                  |
                  v
          Report Generation
                  |
                  v
           Final Research Report
                  |
          +-------+--------+
          |                |
          v                v
   Evidence Tracking   Report Export
          |
          v
   Research Evaluation
```

### Document Processing Pipeline

```text
       Uploaded PDF Papers
                |
                v
         PDF Text Extraction
                |
                v
          Text Cleaning
                |
                v
          Text Chunking
                |
                v
       Sentence Transformer
                |
                v
        Vector Embeddings
                |
                v
         NumPy Storage
                |
                v
        Semantic Retrieval
```

## 5. Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| Google Gemini API | LLM-powered research agents |
| Gemini 2.5 Flash | Research generation and analysis |
| Sentence Transformers | Text embedding generation |
| all-MiniLM-L6-v2 | Embedding model |
| PyMuPDF | PDF text extraction |
| NumPy | Embedding storage and numerical operations |
| Scikit-learn | Cosine similarity calculations |
| Pandas | Metadata and evidence management |
| IPyWidgets | Interactive research interface |
| JSON | Research output storage |

## 6. Installation and Setup

### Step 1. Open Google Colab

Create a new notebook in Google Colab.

### Step 2. Install Dependencies

Run:

```python
%pip install -q \
    google-genai \
    sentence-transformers \
    pymupdf \
    numpy \
    pandas \
    scikit-learn \
    ipywidgets
```

### Step 3. Import Libraries

```python
import os
import re
import json
import uuid
import fitz
import numpy as np
import pandas as pd

from getpass import getpass
from google import genai
from sentence_transformers import SentenceTransformer
from sklearn.metrics.pairwise import cosine_similarity

from google.colab import files
from IPython.display import display, Markdown, clear_output
```

### Step 4. Configure Gemini API

Obtain a Gemini API key through Google AI Studio.

Configure the API:

```python
GEMINI_API_KEY = getpass("Enter your Gemini API key: ")

client = genai.Client(
    api_key=GEMINI_API_KEY
)

GEMINI_MODEL = "gemini-2.5-flash"
```

Using `getpass` prevents the API key from appearing directly in the notebook output.

### Step 5. Upload Research Papers

Run the PDF upload cell:

```python
uploaded = files.upload()

pdf_files = list(uploaded.keys())

print("Uploaded research papers:")

for pdf in pdf_files:
    print(pdf)
```

Upload the five research papers used in the project.

### Step 6. Execute the Notebook

Run the notebook cells in their intended order.

The workflow covers document processing, embedding generation, retrieval, agent creation, orchestration, evaluation, interactive querying, and report export.

## 7. Research Questions

The system supports questions such as:

1. What are the major challenges and limitations of Multi-Agent RAG systems?

2. How does multi-agent collaboration improve accuracy and reliability compared with single-agent RAG?

3. How do multi-agent systems handle conflicting information retrieved from different research papers?

4. What techniques improve factual verification and source attribution in multi-agent RAG architectures?

5. Compare the architectures discussed in the uploaded research papers. Identify their strengths, weaknesses, and differences.

6. Design an improved Multi-Agent RAG architecture based on the approaches discussed in the uploaded papers.

## 8. Evaluation Strategy

The project includes several preliminary evaluation approaches.

| Evaluation Component | Purpose |
|---|---|
| Semantic Retrieval | Measures similarity between questions and document passages |
| Evidence Coverage | Measures how many uploaded documents contribute retrieved evidence |
| Answer Quality Evaluation | Assesses relevance, support, citations, completeness, and consistency |
| Single-Agent Comparison | Compares single-agent and multi-agent generated answers |
| Cross-Document Comparison | Examines agreement and disagreement across research papers |
| Batch Testing | Tests the system against multiple research questions |

These evaluations provide useful development feedback. They do not replace human expert assessment or standardised RAG benchmarks.

## 9. Project Structure

A suggested GitHub repository structure:

```text
Multi-Agent-RAG-Research-Assistant/
│
├── Multi_Agent_RAG_Research_Assistant.ipynb
│
├── README.md
│
├── outputs/
│   ├── document_chunks.json
│   ├── document_embeddings.npy
│   ├── document_metadata.csv
│   ├── research_evidence.csv
│   └── batch_research_results.json
│
├── reports/
│   └── research_reports.txt
│
└── requirements.txt
```

The output files are generated when the corresponding notebook cells execute.

## 10. Current Implementation Limitations

The current implementation has several limitations worth acknowledging.

### Sequential Agent Execution

Agents execute one after another. The system does not currently implement parallel agent execution or independent agent-to-agent communication.

### Basic Semantic Retrieval

The system uses cosine similarity with a general-purpose embedding model.

It does not currently implement advanced reranking, hybrid search, or domain-specific research embeddings.

### Character-Based Chunking

Documents are divided using character-based chunking.

The system does not fully preserve academic document structure, such as sections, tables, equations, and references.

### Fact-Checking Limitations

The fact-checking agent evaluates claims against retrieved evidence supplied by the existing workflow.

It does not independently retrieve additional evidence or verify claims against external scholarly databases.

### Evaluation Limitations

The answer evaluator relies on Gemini to assess generated answers.

The system does not yet include a controlled benchmark using human-labelled answers, RAGAS, or other independently validated evaluation datasets.

### Citation Validation

The system preserves source names and page references. These references still require manual verification against the original PDF.

### Research Scope

The quality of the generated answers depends on the uploaded research papers and the relevance of retrieved passages.

The system does not automatically establish whether its uploaded documents represent the entire body of research on a topic.

## 11. Future Improvements

Potential improvements include:

- Parallel agent execution.
- More advanced agent communication and collaboration.
- Independent retrieval for fact verification.
- Hybrid retrieval combining keyword and vector search.
- Cross-encoder reranking.
- Academic section-aware document chunking.
- Research paper metadata enrichment using scholarly APIs.
- Automated citation validation.
- RAGAS-based evaluation.
- Human feedback and answer rating.
- Streamlit web application.
- Research report export to PDF and DOCX.
- Agent execution logging and monitoring.
- Persistent vector database integration.
- Research knowledge graph integration.
- Multi-model agent collaboration.

These are proposed extensions, not features of the current implementation.

## 12. Responsible AI Considerations

The system is designed to support academic research and information analysis.

Users should consider the following:

- Generated answers require human review.
- Retrieved passages do not automatically establish the truth of a claim.
- Similarity scores are not measures of factual accuracy.
- Generated citations require verification against original documents.
- Conflicting findings should remain visible rather than being silently reconciled.
- The system should distinguish source-supported findings from its own interpretations.
- Research reports should not be treated as substitutes for expert review.

## 13. Learning Outcomes

This project demonstrates practical experience with:

- Retrieval-Augmented Generation.
- Multi-agent AI architectures.
- Large Language Model integration.
- Semantic search.
- Vector embeddings.
- PDF processing.
- Prompt engineering.
- AI agent orchestration.
- Evidence-based generation.
- Cross-document research analysis.
- LLM-based evaluation.
- Python-based interactive applications.
- Research data management.

## 14. Conclusion

The Multi-Agent RAG Research Assistant demonstrates how specialised AI agents and semantic retrieval work together to support academic research.

By separating research planning, document retrieval, analysis, fact-checking, and report generation, the system provides a structured approach to analysing multiple research papers.

Its advanced components extend the workflow with cross-document comparison, evidence tracking, answer quality assessment, single-agent comparison, interactive querying, batch processing, and report export.

The project provides a foundation for further experimentation with more advanced multi-agent architectures and research intelligence systems.

## 15. Author

**Anyasi Ayobamidele Peace**

Data Scientist | Machine Learning Engineer | AI Engineer

GitHub: [AYOBAMIDELE9668](https://github.com/AYOBAMIDELE9668)

## 16. License

This project is intended for educational, research, and portfolio purposes.

A formal open-source license has not yet been selected. Add a license file before granting others explicit reuse rights.
