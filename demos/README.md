# LangChain Industry Use Cases - Demo Notebooks

This directory contains executable Jupyter notebooks demonstrating LangChain patterns for industry use cases and production best practices.

## Prerequisites

- Python 3.8 or higher
- Jupyter Notebook or JupyterLab
- OpenAI API key ([Get one here](https://platform.openai.com/api-keys))

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

Or install directly:
```bash
pip install langchain langchain-openai langchain-community langchain-evaluation python-dotenv chromadb pypdf pandas jupyter
```

### 2. Set Up API Keys

Create a `.env` file in this directory (copy from `.env.example`):

```bash
cp .env.example .env
```

Then edit `.env` and add your OpenAI API key:
```
OPENAI_API_KEY=sk-your-actual-key-here
```

Alternatively, you can set the API key directly in each notebook if you prefer.

### 3. Run the Notebooks

Each notebook is self-contained and can be run from start to finish:

- **Module_1_Demo.ipynb**: Industry mini-case walkthrough
  - Demonstrates document ingestion, retrieval, and structured output
  - Shows the core LangChain pattern applicable across industries

- **Module_2_Demo.ipynb**: From business question to governed output
  - Shows multi-source retrieval (data dictionary, documentation, metrics)
  - Generates structured insight reports with citations

- **Module_3_Demo.ipynb**: Production checklist applied
  - Adds output validation, evaluation, and logging
  - Demonstrates production-ready practices

## Directory Structure

```
demos/
├── Module_1/
│   └── Module_1_Demo.ipynb
├── Module_2/
│   └── Module_2_Demo.ipynb
├── Module_3/
│   └── Module_3_Demo.ipynb
├── sample_data/
│   ├── compliance_reports/     # Sample documents for Module 1
│   ├── data_dictionary.json    # Schema definitions for Module 2
│   ├── documentation/          # Business context docs for Module 2
│   └── metrics_data.csv        # Sample metrics for Module 2
├── requirements.txt
├── README.md
└── .env.example
```

## Running the Notebooks

### Option 1: Jupyter Notebook

```bash
jupyter notebook
```

Then navigate to the module folder and open the notebook.

### Option 2: JupyterLab

```bash
jupyter lab
```

### Option 3: VS Code

Open the `.ipynb` file directly in VS Code (requires Jupyter extension).

## Expected Outputs

### Module 1
- Loads 4 compliance report documents
- Creates vector store with document chunks
- Retrieves relevant evidence for queries
- Generates structured compliance reports with citations

### Module 2
- Loads data dictionary, documentation, and metrics data
- Retrieves from multiple sources
- Generates business insight reports with sections and citations
- Shows source attribution for traceability

### Module 3
- Starts with a basic chain
- Adds output schema validation
- Implements evaluation with gold questions
- Adds comprehensive logging and monitoring
- Demonstrates error detection

## Troubleshooting

### API Key Issues
- Make sure your `.env` file is in the `demos/` directory
- Verify the API key is correct and has credits/quota
- Check that `python-dotenv` is installed

### Import Errors
- Run the installation cell in each notebook first
- Make sure you're using Python 3.8+
- Try: `pip install --upgrade langchain langchain-openai`

### ChromaDB Issues
- ChromaDB stores data locally in `chroma_db*` directories
- If you get errors, try deleting these directories and re-running
- Make sure you have write permissions in the notebook directory

### Path Issues
- Make sure you're running notebooks from the correct directory
- Sample data is in `sample_data/` relative to the notebook location
- Module 3 references `../sample_data/` - adjust if needed

## Notes

- Each notebook installs dependencies automatically in the first cell
- Vector stores are created locally (ChromaDB) - no external services needed
- Logs from Module 3 are saved to `langchain_demo.log`
- Vector store directories (`chroma_db*`) can be deleted to start fresh

## Next Steps

After running these demos, you can:
- Modify the sample data to use your own documents
- Experiment with different LLM models
- Adjust retrieval parameters (chunk size, number of results)
- Add your own gold questions for evaluation
- Integrate with your own data sources

## Support

For issues or questions:
- Check the [LangChain documentation](https://python.langchain.com/)
- Review the course materials
- Check the log files for detailed error messages

