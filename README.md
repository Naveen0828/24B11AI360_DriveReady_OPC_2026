# 24B11AI360 — DriveReady OPC 2026

A six-day collection of Jupyter Notebook exercises exploring LangChain, Groq, Google Gemini, agentic workflows, retrieval-augmented generation (RAG), and stateful bakery assistants. The examples use a shared **Sweet Crumbs Home Bakery** scenario to demonstrate progressively more capable AI applications.

## Repository Structure

| Directory | Topic |
|---|---|
| [`DAY1`](DAY1/) | Groq and LangChain chat assistant basics |
| [`DAY2`](DAY2/) | Agentic chatbot with conversation history |
| [`DAY3`](DAY3/) | LangChain prompts, Groq, and CSV testing |
| [`DAY4`](DAY4/) | Pydantic order validation and bakery tools |
| [`DAY5`](DAY5/) | Customer memory and TF-IDF RAG |
| [`DAY6`](DAY6/) | Stateful LangGraph ordering workflow |

## Topics Covered

- Groq and Google Gemini model integration
- LangChain chat models, prompts, parsers, and tools
- System prompts and structured prompt design
- English and Telugu conversational responses
- Conversation history and context management
- Pydantic data validation
- Bill calculation and order confirmation
- Customer preference persistence
- TF-IDF retrieval with cosine similarity
- LangGraph state, routing, and cart workflows
- CSV and JSON Lines data persistence
- Google Colab Secrets and API-key handling

## Getting Started

### Prerequisites

- Python 3
- Google Colab or Jupyter Notebook
- A Groq API key, Google Gemini API key, or both, depending on the exercise
- Internet access for installing packages and calling model APIs

### Run a Notebook

1. Open the repository on GitHub or clone it:

```bash
git clone https://github.com/Naveen0828/24B11AI360_DriveReady_OPC_2026.git
cd 24B11AI360_DriveReady_OPC_2026
```

2. Open a notebook in Google Colab or Jupyter Notebook.
3. Install dependencies using the notebook setup cells.
4. Configure the required API key in Colab **Secrets** or as an environment variable.
5. Run each cell from top to bottom.

> Never commit API keys or other secrets to the repository.

## API Configuration

### Groq

For notebooks that use Groq, add a Colab secret named:

```text
GROQ_API_KEY
```

### Google Gemini

For notebooks that use Gemini, add a Colab secret or environment variable named:

```text
GOOGLE_API_KEY
```

An optional `GEMINI_MODEL` variable can be used to select another model.

## Example Daily Progression

1. **DAY1:** Connect a chat model and define bakery-specific instructions.
2. **DAY2:** Preserve conversation context and build an interactive chatbot.
3. **DAY3:** Create structured LangChain prompts and run CSV-based tests.
4. **DAY4:** Validate structured orders and calculate bills with Pydantic tools.
5. **DAY5:** Retrieve bakery facts and remember customer preferences.
6. **DAY6:** Route customer intents through a stateful LangGraph cart workflow.

## Shared Bakery Scenario

The notebooks demonstrate the following example business rules:

- Plum cake: ₹500
- Chocolate cake: ₹650
- Cupcakes: ₹80 each
- Six cupcakes: ₹480
- Eggless cakes are available
- Cake orders require at least 24 hours of notice
- Kakinada delivery availability must be confirmed with the owner
- Unknown delivery or availability details are referred to the owner

Exact behavior and supported features may vary between exercises.

## Notes

- These notebooks are intended for learning and demonstration.
- API usage may incur provider costs or be subject to rate limits.
- Persistent files created by notebooks may include `customer_preferences.json` or `confirmed_orders.jsonl`.
- Google Sheets support, when included, is optional and disabled unless explicitly enabled.

## Contributing

1. Create a branch for your changes.
2. Update or add a notebook and relevant documentation.
3. Remove all keys, credentials, generated data, and personal information.
4. Open a pull request describing the exercise and expected behavior.

## License

No license is currently specified. Add a license before using or redistributing this repository beyond personal or educational use.
