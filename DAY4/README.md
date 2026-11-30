# DAY 4 — Bakery Order Management with LangChain

A Python Jupyter Notebook demonstrating structured order validation and LangChain tool integration using Pydantic.

## 📋 Overview

This notebook implements a bakery order system for custom cakes and cupcakes. It defines menu items, validates customer orders, calculates bills, and supports CSV or optional Google Sheets storage.

## ✨ Features

- Pydantic-based order validation
- Menu lookup and bill calculation
- LangChain-compatible tools
- Customer confirmation workflow
- CSV order storage
- Optional Google Sheets integration
- Google Gemini AI integration
- Minimum 24-hour advance notice enforcement

## 🍰 Menu

| Item | Price |
|---|---:|
| Plum Cake | ₹500 |
| 6 Cupcakes | ₹480 |

## 🛠️ Technologies

- Python 3
- Jupyter Notebook / Google Colab
- Pydantic
- LangChain
- LangChain Google GenAI
- Google Gemini
- Google Sheets API
- CSV storage

## 📦 Installation

```bash
pip install -q langchain langchain-google-genai pydantic gspread google-auth
```

## ▶️ Usage

1. Open `task.ipynb` in Google Colab or Jupyter Notebook.
2. Install the required packages.
3. Set your Gemini API key:

```bash
export GOOGLE_API_KEY="your_api_key"
```

4. Run the notebook cells in order.

## 🔧 Example

```python
calculate_bill.invoke({
    "item": "plum cake",
    "quantity": 2
})
# 1000
```

```python
Order(
    customer="Demo",
    item="plum cake",
    quantity=1,
    notice_hours=24
)
```

## 📁 Files

- `task.ipynb` — Main notebook containing the bakery order implementation.

## 🔐 Environment Variables

| Variable | Description |
|---|---|
| `GOOGLE_API_KEY` | API key used to access Google Gemini |
| `GEMINI_MODEL` | Optional Gemini model name; defaults to `gemini-3.5-flash` |

## 📝 Notes

- Eggless cakes are available.
- Orders require 24 hours of advance notice.
- Delivery availability for Kakinada must be checked with the owner.
- Google Sheets storage is disabled by default. Set `USE_SHEETS = True` to enable it.
