# Day 5 — Memory and Retrieval-Augmented Generation

This folder contains a Jupyter notebook for **Sweet Crumbs Home Bakery** that demonstrates customer memory and retrieval-augmented generation (RAG).

## Notebook

- [`task.ipynb`](./task.ipynb) — Implements a small bakery assistant using persistent customer preferences, session conversation history, TF-IDF document retrieval, and Gemini through LangChain.

## What This Example Covers

- Persistent customer preferences stored in `customer_preferences.json`
- Session-specific conversation history
- Preference and memory management with `remember()` and `forget()`
- TF-IDF document indexing and cosine-similarity retrieval
- Contextual prompts built from retrieved bakery facts
- Responses generated with `ChatGoogleGenerativeAI`
- Basic assertions for retrieval and customer isolation

## Requirements

- Python 3
- Jupyter Notebook or Google Colab
- A Google Gemini API key
- Python packages:
  - `langchain-google-genai`
  - `langchain-core`
  - `scikit-learn`

The notebook installs the required LangChain and scikit-learn packages automatically:

```python
%pip install -q langchain-google-genai scikit-learn
```

## Configuration

Set the Google API key in one of these ways:

- Add `GOOGLE_API_KEY` as an environment variable
- Store it in Google Colab as `GOOGLE_API_KEY` userdata
- Enter it when prompted by the notebook

An optional `GEMINI_MODEL` environment variable can be set to use a different Gemini model. If omitted, the notebook uses `gemini-3.5-flash`.

## Running the Notebook

1. Open `task.ipynb` in Jupyter or Google Colab.
2. Run the cells from top to bottom.
3. Enter a Gemini API key if prompted.
4. The demonstration stores the `demo_customer` preference and asks questions about:
   - Plum cake pricing
   - Kakinada delivery
   - The customer's saved preference

Example:

```python
remember("demo_customer", "Prefers eggless cakes")

print(ask("demo_customer", "How much is a plum cake?"))
print(ask("demo_customer", "Can you deliver to Kakinada?"))
print(ask("demo_customer", "What is my saved preference?"))
```

## How It Works

1. Bakery facts are converted into a TF-IDF index.
2. Each question is matched against the indexed facts using cosine similarity.
3. The most relevant facts are placed into the Gemini prompt.
4. Recent conversation messages provide session context.
5. A saved customer preference is included when available.
6. The assistant is instructed to answer only from retrieved facts and check with the owner when uncertain.

## Data Persistence

Customer preferences are persisted in `customer_preferences.json`, created alongside the notebook when `remember()` is called. Conversation history is maintained in memory for the current Python session.
