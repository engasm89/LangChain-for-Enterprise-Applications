# Free AI API Setup Guide

This guide shows you how to use **FREE** AI APIs with these LangChain notebooks.

## 🎯 Recommended: Groq (Fastest & Free)

### Why Groq?
- ✅ **100% FREE** - No credit card required
- ✅ **Very fast** - Optimized inference
- ✅ **Easy setup** - Drop-in replacement for OpenAI
- ✅ **LangChain support** - Fully compatible

### Setup Steps:

1. **Get your free API key:**
   - Go to: https://console.groq.com
   - Sign up (free, no credit card)
   - Create an API key

2. **Install Groq package:**
   ```bash
   pip install langchain-groq
   ```

3. **Update your `.env` file:**
   ```
   GROQ_API_KEY=your-groq-api-key-here
   ```

4. **Modify the notebooks** to use Groq instead of OpenAI:
   - Replace `from langchain_openai import ChatOpenAI` 
   - With `from langchain_groq import ChatGroq`
   - Replace `ChatOpenAI(...)` with `ChatGroq(...)`
   - Use model: `"llama-3.3-70b-versatile"` or `"mixtral-8x7b-32768"`

## 🌟 Google Gemini (Also Free & Generous)

### Setup Steps:

1. **Get your free API key:**
   - Go to: https://aistudio.google.com/app/apikey
   - Sign in with Google account
   - Create API key (free, generous limits)

2. **Install Gemini package:**
   ```bash
   pip install langchain-google-genai
   ```

3. **Update your `.env` file:**
   ```
   GOOGLE_API_KEY=your-google-api-key-here
   ```

4. **Modify notebooks:**
   - Replace with `from langchain_google_genai import ChatGoogleGenerativeAI`
   - Use `ChatGoogleGenerativeAI(model="gemini-pro")`

## 🔧 Quick Code Changes

### For Groq (Easiest):

In each notebook, find this line:
```python
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
```

Replace with:
```python
from langchain_groq import ChatGroq
from langchain_openai import OpenAIEmbeddings  # Keep embeddings from OpenAI or use HuggingFace
```

Then replace:
```python
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)
```

With:
```python
llm = ChatGroq(model="llama-3.3-70b-versatile", temperature=0)
```

### For Gemini:

```python
from langchain_google_genai import ChatGoogleGenerativeAI

llm = ChatGoogleGenerativeAI(model="gemini-pro", temperature=0)
```

## 📊 Comparison Table

| Provider | Free Tier | Speed | LangChain Support | Best For |
|----------|-----------|-------|-------------------|----------|
| **Groq** | ✅ Yes | ⚡⚡⚡ Very Fast | ✅ Full | Fast inference, free |
| **Gemini** | ✅ Yes (Generous) | ⚡⚡ Fast | ✅ Full | General purpose |
| **Claude** | ⚠️ Limited trial | ⚡⚡ Fast | ✅ Full | High quality |
| **HuggingFace** | ✅ Yes | ⚡ Moderate | ✅ Full | Open source models |
| **Ollama** | ✅ Yes (Local) | ⚡⚡ Fast | ✅ Full | Privacy, offline |

## 🚀 Quick Start with Groq

1. Sign up: https://console.groq.com
2. Get API key
3. Add to `.env`: `GROQ_API_KEY=your-key`
4. Install: `pip install langchain-groq`
5. Update notebooks (see code changes above)

That's it! You're ready to run the notebooks for free! 🎉
