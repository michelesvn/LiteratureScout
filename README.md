# LiteratureScout

Python-based pipeline for scientific paper retrieval through web scraping, LLM-powered summarization and literature synthesis.

## Overview

LiteratureScout automates the collection, processing and summarization of scientific papers from academic conference proceedings.

The system combines web scraping, keyword-based information retrieval and Large Language Models (LLMs) to generate structured summaries of individual research papers and aggregate them into a preliminary overview of the state of the art within a selected research area.

## Key Features

- Automated retrieval of scientific papers from multiple academic sources.
- Interactive selection of conferences, publication years and research topics.
- Keyword extraction, expansion and relevance-based filtering.
- PDF processing and image conversion for multimodal analysis.
- LLM-powered generation of structured paper summaries.
- Aggregation of individual summaries into comprehensive literature surveys.
- Modular architecture supporting integration of additional academic sources.

## Architecture

The project consists of two main modules:

### Web Scraping

The `scraper` module handles scientific paper retrieval through conference-specific web scrapers. It supports interactive and automated retrieval workflows, keyword processing and organization of downloaded PDF documents by publication year.

### Summarization and Aggregation

The `agentic_summary` module processes retrieved documents using Azure OpenAI models, generates individual paper summaries and combines them into a comprehensive overview of the selected research area.

### Processing Workflow

```text
Research Topics
      |
      v
Keyword Extraction and Expansion
      |
      v
Scientific Paper Retrieval
      |
      v
PDF Processing
      |
      v
LLM-powered Summarization
      |
      v
Summary Aggregation
      |
      v
State-of-the-Art Overview
```

## Supported Academic Sources

| Source | Conferences |
| --- | --- |
| ACM Digital Library | RecSys, KDD, CIKM, SIGIR, UMAP, WWW, WSDM |
| ACL Anthology | ACL, EACL, NAACL, EMNLP |
| AAAI | AAAI |
| IJCAI | IJCAI |
| NeurIPS | NeurIPS |
| DBLP | ICLR, ICML |

Additional sources can be integrated by extending the existing scraper architecture and updating the source configuration.

## Technologies

| Technology | Purpose |
| --- | --- |
| Python | Application development and workflow orchestration |
| Selenium | Browser automation and web scraping |
| Requests | HTTP requests and document retrieval |
| FuzzyWuzzy | Fuzzy string matching |
| Azure OpenAI | LLM integration and document summarization |
| pdf2image | PDF-to-image conversion |
| Pillow | Image processing |
| PyPDF2 | PDF processing |
| FPDF | PDF document generation |
| python-dotenv | Environment variable management |

## Project Structure

```text
LiteratureScout/
├── agentic_summary/
│   ├── __init__.py
│   ├── agentic_aggregation.py
│   ├── agentic_summarization.py
│   ├── config.py
│   └── main.py
├── scraper/
│   ├── spider/
│   │   ├── __init__.py
│   │   ├── AAAI_spider.py
│   │   ├── ACL_spider.py
│   │   ├── ACM_spider.py
│   │   ├── ICLR_spider.py
│   │   ├── ICML_spider.py
│   │   ├── IJCAI_spider.py
│   │   ├── NeurIPS_spider.py
│   │   ├── base_spider.py
│   │   ├── credentials.json
│   │   └── utils.py
│   ├── __init__.py
│   ├── automatic_main.py
│   ├── config.py
│   ├── interactive_main.py
│   ├── keyword_handling.py
│   └── nokeywords_automatic_main.py
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

Input documents and generated summaries are stored in dedicated local output directories.

## Installation

### Prerequisites

- Python 3
- Git
- Google Chrome
- Poppler
- Azure OpenAI access and a compatible model deployment

### Clone the Repository

```bash
git clone https://github.com/michelesvn/LiteratureScout.git
cd LiteratureScout
```

### Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the virtual environment on macOS or Linux:

```bash
source .venv/bin/activate
```

On Windows:

```powershell
.venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Azure OpenAI

Create a local `.env` file containing the following environment variables:

```env
API_KEY=your_api_key
AZURE_ENDPOINT=your_azure_endpoint
DEPLOYMENT_NAME=your_model_deployment
API_VERSION=your_api_version
```

The deployment must support the document analysis capabilities required by the summarization module.

Additional model parameters and processing settings can be adjusted in `agentic_summary/config.py`.

Never commit API keys, passwords or other sensitive credentials to the repository.

## Usage

Run the following commands from the project root directory after installing the dependencies and completing the configuration.

### Interactive Paper Retrieval

```bash
python scraper/interactive_main.py
```

The interactive workflow allows users to select academic sources, publication years and research topics.

### Automated Paper Retrieval

```bash
python scraper/automatic_main.py
```

This script provides an alternative automated retrieval workflow.

A separate retrieval mode without keyword filtering is available through:

```bash
python scraper/nokeywords_automatic_main.py
```

Review the source and retrieval settings before execution.

### Summarization and Literature Synthesis

```bash
python -m agentic_summary.main
```

Select the publication years to process. The application generates individual paper summaries and subsequently aggregates them into a comprehensive literature overview.

## Output

The processing workflow is designed to produce:

- Scientific papers organized by publication year.
- Structured summaries of individual research papers.
- Aggregated summaries covering multiple publications.
- A preliminary state-of-the-art overview in PDF format.

The configured input and output directories are:

```text
scraper/output/
agentic_summary/output/
```

Generated summaries should be reviewed against the original publications to ensure accuracy and completeness.

## Academic Context and Ethical Usage

LiteratureScout was developed as part of the Information Retrieval and Personalization course in the Master's degree programme in Computer Engineering at Politecnico di Bari.

The project explores the integration of information retrieval, web scraping, document processing and Large Language Models within an automated scientific literature analysis workflow.

The software is intended for educational and research purposes. Users must respect the terms of service, access restrictions, copyright and usage policies of the academic sources involved.

The tool must not be used to circumvent paywalls or access controls. LLM-generated summaries are intended to support, rather than replace, critical analysis of scientific literature.

## License

This project is licensed under the Apache License 2.0.

See the [LICENSE](LICENSE) file for details.
