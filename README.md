# Interactive Network Requirement Extraction & Validation Tool

An interactive NLP-powered application designed to automatically extract, validate, and audit network requirements from dense technical documentation. Built with Python and Streamlit, this tool bridges the gap between raw technical texts and actionable, verified engineering requirements.

## 📖 Overview

Parsing technical project datasets and documentation for network requirements is traditionally a manual, error-prone process. This tool leverages Natural Language Processing (NLP) and Large Language Models (LLMs) to automatically parse text, extract core network requirements, and present them in a clean, interactive user interface. 

Users can actively review, edit, and audit these requirements, while built-in verification workflows assess extraction accuracy and ensure comprehensive coverage against baseline datasets.

## ✨ Key Features

* **LLM-Powered Extraction:** Automatically parses unstructured technical texts to identify and categorize network constraints, topologies, and performance requirements.
* **Interactive Auditing Dashboard:** A clean Streamlit UI allowing users to review, modify, manually add, or delete extracted requirements.
* **Verification Workflows:** Compares extracted data against technical project ground-truth datasets to highlight discrepancies and validation errors.
* **Coverage Metrics:** Calculates and visualizes requirement coverage and extraction accuracy to ensure no critical constraints are missed.
* **Data Validation:** Enforces strict formatting and logic checks on extracted requirements before they are exported for downstream engineering use.

## 🛠 Tech Stack

* **Language:** Python 3.9+
* **Frontend/UX Prototyping:** Streamlit
* **AI/NLP:** LLM APIs (e.g., OpenAI / HuggingFace), LangChain (or standard NLP pipelines)
* **Data Validation:** Pydantic, Pandas
* **Data Visualization:** Streamlit native charts / Altair

## 🚀 Getting Started

### Prerequisites
* Python 3.9 or higher
* Git

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/network-requirement-extractor.git](https://github.com/yourusername/network-requirement-extractor.git)
   cd network-requirement-extractor
