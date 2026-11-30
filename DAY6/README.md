# Day 6 — LangGraph Bakery Workflows

This folder contains a Jupyter notebook demonstrating a stateful bakery ordering workflow built with **LangGraph** for the Sweet Crumbs Home Bakery.

## Notebook

- [`task.ipynb`](./task.ipynb) — Builds a menu inquiry and shopping-cart workflow with intent classification, routing, state persistence, and checkout.

## What This Example Covers

- Structured customer intent extraction with Pydantic
- LangGraph state and conditional routing
- Bakery menu and policy enquiries
- Adding validated items to a persistent cart
- Viewing the cart and calculating totals
- Clearing and confirming an order
- In-memory conversation state with a thread ID
- Automatic Mermaid workflow graph rendering
- Local JSON Lines order recording

## Requirements

- Python 3
- Jupyter Notebook or Google Colab
- A Google Gemini API key
- Python packages:
  - `langgraph`
  - `langchain-google-genai`
  - `pydantic`

The notebook installs the required packages automatically:

```python
%pip install -q langgraph langchain-google-genai pydantic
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
4. Try the demo cart commands:

```text
Add 2 plum cakes in 48 hours
View cart
CONFIRM ORDER
CLEAR CART
```

## Menu and Policies

| Item | Price |
|---|---:|
| Plum cake | ₹500 |
| 6 cupcakes | ₹480 |

- Eggless cakes are available.
- Orders require at least 24 hours of advance notice.
- Kakinada delivery must be checked with the owner.
- A maximum of 50 packs is allowed per item.

## Workflow

The graph starts by passing each message through an `understand` node. It classifies the request and routes it to one of these actions:

- `enquiry` — Display the menu and policies
- `add` — Validate and add an item to the cart
- `view` — Show cart contents and the total
- `clear` — Clear the current cart
- `checkout` — Save a pending order locally

Each conversation uses a configurable thread ID so that cart state can be maintained for the associated customer session.

## Order Persistence

Confirmed orders are appended to `confirmed_orders.jsonl` beside the notebook. Each record contains:

- A short generated order ID
- Ordered items and quantities
- The calculated total
- A `pending_owner` status

The demo has a configuration thread named `demo-customer`. The included assertions and demo invocations add two plum cakes and display the cart. Checkout is commented out to avoid creating a local order unintentionally.

## Files

- `task.ipynb` — LangGraph bakery workflow implementation
