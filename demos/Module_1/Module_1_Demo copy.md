{
  "cells": [
    {
      "cell_type": "markdown",
      "metadata": {},
      "source": [
        "# Module 1: Industry Mini-Case Walkthrough\n",
        "\n",
        "This demo demonstrates the core LangChain pattern: **retrieval, synthesis, and structured output** that applies across regulated industries (healthcare, finance, retail, manufacturing).\n",
        "\n",
        "## What You'll Learn\n",
        "- How to ingest and process documents\n",
        "- How to retrieve relevant evidence using LangChain\n",
        "- How to generate structured outputs with citations\n",
        "- How this pattern applies across different industries\n"
      ]
    },
    {
      "cell_type": "markdown",
      "metadata": {},
      "source": [
        "## Step 1: Installation\n",
        "\n",
        "First, let's install all required dependencies. Run this cell to install everything needed for this demo.\n"
      ]
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {},
      "outputs": [],
      "source": [
        "!pip install -q langchain langchain-openai langchain-community python-dotenv chromadb pypdf\n"
      ]
    },
    {
      "cell_type": "markdown",
      "metadata": {},
      "source": [
        "## Step 2: Setup and Configuration\n",
        "\n",
        "Set up environment variables and import necessary libraries.\n"
      ]
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {},
      "outputs": [],
      "source": [
        "import os\n",
        "from pathlib import Path\n",
        "from dotenv import load_dotenv\n",
        "\n",
        "# Load environment variables from .env file\n",
        "load_dotenv()\n",
        "\n",
        "# Set OpenAI API key (get from https://platform.openai.com/api-keys)\n",
        "# You can also set it directly: os.environ[\"OPENAI_API_KEY\"] = \"your-key-here\"\n",
        "if not os.getenv(\"OPENAI_API_KEY\"):\n",
        "    print(\"⚠️  WARNING: OPENAI_API_KEY not found in environment variables!\")\n",
        "    print(\"Please set it in a .env file or directly in this notebook.\")\n",
        "else:\n",
        "    print(\"✅ OpenAI API key loaded successfully\")\n"
      ]
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {},
      "outputs": [],
      "source": [
        "from langchain_openai import ChatOpenAI, OpenAIEmbeddings\n",
        "from langchain_community.document_loaders import TextLoader\n",
        "from langchain.text_splitter import RecursiveCharacterTextSplitter\n",
        "from langchain_community.vectorstores import Chroma\n",
        "from langchain.chains import create_retrieval_chain\n",
        "from langchain.chains.combine_documents import create_stuff_documents_chain\n",
        "from langchain_core.prompts import ChatPromptTemplate\n",
        "from langchain_core.pydantic_v1 import BaseModel, Field\n",
        "from typing import List\n",
        "import json\n",
        "\n",
        "print(\"✅ All libraries imported successfully\")\n"
      ]
    },
    {
      "cell_type": "markdown",
      "metadata": {},
      "source": [
        "## Step 3: Load Sample Documents\n",
        "\n",
        "We'll work with sample compliance reports that could apply to any regulated industry (healthcare, finance, retail, manufacturing).\n"
      ]
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {},
      "outputs": [],
      "source": [
        "# Get the path to sample data (relative to demos directory)\n",
        "base_path = Path(\"../sample_data/compliance_reports\")\n",
        "if not base_path.exists():\n",
        "    base_path = Path(\"sample_data/compliance_reports\")\n",
        "documents_path = base_path\n",
        "\n",
        "# Load all text files from the compliance_reports directory\n",
        "documents = []\n",
        "for file_path in documents_path.glob(\"*.txt\"):\n",
        "    loader = TextLoader(str(file_path), encoding=\"utf-8\")\n",
        "    docs = loader.load()\n",
        "    # Add metadata about the source file\n",
        "    for doc in docs:\n",
        "        doc.metadata[\"source\"] = file_path.name\n",
        "    documents.extend(docs)\n",
        "\n",
        "print(f\"✅ Loaded {len(documents)} documents\")\n",
        "print(f\"📄 Document sources: {[doc.metadata['source'] for doc in documents]}\")\n"
      ]
    },
    {
      "cell_type": "markdown",
      "metadata": {},
      "source": [
        "## Step 4: Split Documents into Chunks\n",
        "\n",
        "Split documents into smaller chunks for better retrieval.\n"
      ]
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {},
      "outputs": [],
      "source": [
        "text_splitter = RecursiveCharacterTextSplitter(\n",
        "    chunk_size=1000,\n",
        "    chunk_overlap=200,\n",
        "    length_function=len,\n",
        ")\n",
        "\n",
        "chunks = text_splitter.split_documents(documents)\n",
        "print(f\"✅ Split documents into {len(chunks)} chunks\")\n",
        "print(f\"📊 Average chunk size: {sum(len(chunk.page_content) for chunk in chunks) / len(chunks):.0f} characters\")\n"
      ]
    },
    {
      "cell_type": "markdown",
      "metadata": {},
      "source": [
        "## Step 5: Create Vector Store\n",
        "\n",
        "Create a vector store to enable semantic search over the documents.\n"
      ]
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {},
      "outputs": [],
      "source": [
        "# Initialize embeddings\n",
        "embeddings = OpenAIEmbeddings()\n",
        "\n",
        "# Create vector store (using ChromaDB - stores locally)\n",
        "vectorstore = Chroma.from_documents(\n",
        "    documents=chunks,\n",
        "    embedding=embeddings,\n",
        "    persist_directory=\"./chroma_db\"\n",
        ")\n",
        "\n",
        "# Create retriever\n",
        "retriever = vectorstore.as_retriever(search_kwargs={\"k\": 4})\n",
        "\n",
        "print(\"✅ Vector store created successfully\")\n",
        "print(f\"📚 Stored {len(chunks)} document chunks\")\n"
      ]
    },
    {
      "cell_type": "markdown",
      "metadata": {},
      "source": [
        "## Step 6: Test Retrieval\n",
        "\n",
        "Let's test the retrieval system to see how it finds relevant evidence.\n"
      ]
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {},
      "outputs": [],
      "source": [
        "# Test query\n",
        "test_query = \"What are the compliance rates and key findings?\"\n",
        "\n",
        "# Retrieve relevant chunks\n",
        "retrieved_docs = retriever.invoke(test_query)\n",
        "\n",
        "print(f\"🔍 Retrieved {len(retrieved_docs)} relevant chunks for query: '{test_query}'\\n\")\n",
        "print(\"=\" * 80)\n",
        "\n",
        "for i, doc in enumerate(retrieved_docs, 1):\n",
        "    print(f\"\\n📄 Chunk {i} (Source: {doc.metadata.get('source', 'Unknown')})\")\n",
        "    print(\"-\" * 80)\n",
        "    print(doc.page_content[:500] + \"...\" if len(doc.page_content) > 500 else doc.page_content)\n",
        "    print()\n"
      ]
    },
    {
      "cell_type": "markdown",
      "metadata": {},
      "source": [
        "## Step 7: Define Structured Output Schema\n",
        "\n",
        "Define the structure we want for our compliance report response using Pydantic.\n"
      ]
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {},
      "outputs": [],
      "source": [
        "class ComplianceFinding(BaseModel):\n",
        "    \"\"\"A single compliance finding from the documents.\"\"\"\n",
        "    finding: str = Field(description=\"The specific compliance finding or metric\")\n",
        "    source_document: str = Field(description=\"The name of the source document\")\n",
        "    compliance_status: str = Field(description=\"Status: 'compliant', 'non-compliant', or 'needs_attention'\")\n",
        "    details: str = Field(description=\"Additional details about the finding\")\n",
        "\n",
        "class ComplianceReport(BaseModel):\n",
        "    \"\"\"Structured compliance report with findings and summary.\"\"\"\n",
        "    summary: str = Field(description=\"Executive summary of compliance status\")\n",
        "    findings: List[ComplianceFinding] = Field(description=\"List of specific compliance findings\")\n",
        "    overall_status: str = Field(description=\"Overall compliance status\")\n",
        "    recommendations: List[str] = Field(description=\"Recommendations based on findings\")\n",
        "\n",
        "print(\"✅ Structured output schema defined\")\n"
      ]
    },
    {
      "cell_type": "markdown",
      "metadata": {},
      "source": [
        "## Step 8: Create the LangChain Chain\n",
        "\n",
        "Create a chain that retrieves relevant documents and generates structured output.\n"
      ]
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {},
      "outputs": [],
      "source": [
        "# Initialize the LLM with structured output\n",
        "llm = ChatOpenAI(\n",
        "    model=\"gpt-4o-mini\",\n",
        "    temperature=0,\n",
        ").with_structured_output(ComplianceReport)\n",
        "\n",
        "# Create prompt template\n",
        "prompt = ChatPromptTemplate.from_messages([\n",
        "    (\"system\", \"\"\"You are a compliance analyst. Analyze the provided documents and extract compliance information.\n",
        "    \n",
        "    For each finding, include:\n",
        "    - The specific finding or metric\n",
        "    - The source document name\n",
        "    - Compliance status (compliant, non-compliant, or needs_attention)\n",
        "    - Relevant details\n",
        "    \n",
        "    Provide an overall summary and recommendations based on the findings.\"\"\"),\n",
        "    (\"human\", \"Question: {input}\\n\\nContext: {context}\")\n",
        "])\n",
        "\n",
        "# Create document chain\n",
        "document_chain = create_stuff_documents_chain(llm, prompt)\n",
        "\n",
        "# Create retrieval chain\n",
        "chain = create_retrieval_chain(retriever, document_chain)\n",
        "\n",
        "print(\"✅ LangChain retrieval chain created\")\n"
      ]
    },
    {
      "cell_type": "markdown",
      "metadata": {},
      "source": [
        "## Step 9: Run the Chain and Generate Structured Output\n",
        "\n",
        "Now let's run a query and see the structured output with citations.\n"
      ]
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {},
      "outputs": [],
      "source": [
        "# Define the query\n",
        "query = \"What are the key compliance findings across all reports? Include compliance rates, safety metrics, and any areas needing attention.\"\n",
        "\n",
        "# Run the chain\n",
        "result = chain.invoke({\"input\": query})\n",
        "\n",
        "# Extract the structured output\n",
        "report = result[\"answer\"]\n",
        "\n",
        "print(\"=\" * 80)\n",
        "print(\"📊 STRUCTURED COMPLIANCE REPORT\")\n",
        "print(\"=\" * 80)\n",
        "print(f\"\\n📋 Summary: {report.summary}\\n\")\n",
        "print(f\"✅ Overall Status: {report.overall_status}\\n\")\n",
        "print(\"🔍 Findings:\")\n",
        "print(\"-\" * 80)\n",
        "\n",
        "for i, finding in enumerate(report.findings, 1):\n",
        "    print(f\"\\n{i}. {finding.finding}\")\n",
        "    print(f\"   📄 Source: {finding.source_document}\")\n",
        "    print(f\"   ⚠️  Status: {finding.compliance_status}\")\n",
        "    print(f\"   📝 Details: {finding.details}\")\n",
        "\n",
        "print(\"\\n💡 Recommendations:\")\n",
        "print(\"-\" * 80)\n",
        "for i, rec in enumerate(report.recommendations, 1):\n",
        "    print(f\"{i}. {rec}\")\n"
      ]
    },
    {
      "cell_type": "markdown",
      "metadata": {},
      "source": [
        "## Step 10: View Raw Output with Citations\n",
        "\n",
        "Let's also see the raw output to understand how citations are tracked.\n"
      ]
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {},
      "outputs": [],
      "source": [
        "# Show the retrieved context that was used\n",
        "print(\"=\" * 80)\n",
        "print(\"📚 SOURCES USED IN GENERATION\")\n",
        "print(\"=\" * 80)\n",
        "\n",
        "for i, doc in enumerate(result[\"context\"], 1):\n",
        "    print(f\"\\n📄 Source {i}: {doc.metadata.get('source', 'Unknown')}\")\n",
        "    print(f\"   Preview: {doc.page_content[:200]}...\")\n"
      ]
    },
    {
      "cell_type": "markdown",
      "metadata": {},
      "source": [
        "## Summary\n",
        "\n",
        "This demo demonstrated the core LangChain pattern:\n",
        "\n",
        "1. **Document Ingestion**: Loaded compliance reports from multiple sources\n",
        "2. **Retrieval**: Used semantic search to find relevant evidence\n",
        "3. **Synthesis**: Combined retrieved information into a coherent response\n",
        "4. **Structured Output**: Generated a well-formatted report with citations\n",
        "\n",
        "This same pattern applies across industries:\n",
        "- **Healthcare**: Patient records → Clinical insights → Structured reports\n",
        "- **Finance**: Audit documents → Compliance findings → Regulatory reports\n",
        "- **Retail**: Quality inspections → Product metrics → Quality reports\n",
        "- **Manufacturing**: Process logs → Performance data → Production reports\n",
        "\n",
        "The infrastructure might change (different document types, vector stores), but the LangChain pattern remains consistent!\n"
      ]
    }
  ],
  "metadata": {
    "language_info": {
      "name": "python"
    }
  },
  "nbformat": 4,
  "nbformat_minor": 2
}
