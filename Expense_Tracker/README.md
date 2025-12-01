# 💰 Frugal-MCP: Intelligent Expense Tracker

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![SQLite](https://img.shields.io/badge/Database-SQLite3-green)
![MCP](https://img.shields.io/badge/Protocol-MCP-orange)
![License](https://img.shields.io/badge/License-MIT-purple)

> **A conversational database interface that lets you track, query, and analyze your finances using natural language.**

## Overview

**Frugal-MCP** is a lightweight, serverless financial assistant built on the **Model Context Protocol (MCP)**.

Unlike traditional finance apps that require manual form entry, Frugal-MCP allows you to log expenses and generate reports simply by talking to **Claude**. It uses a persistent SQLite database to store transactions and dynamic resources to manage categories, proving how LLMs can reliably interact with structured data.

## Key Features

### Natural Language Logging

- **Context-Aware Entry:** Log expenses casually.
  - _User:_ "I spent 500 rupees on Pizza at Domino's today."
  - _Agent:_ Extracts `amount=500`, `category=Food`, `note=Domino's`, `date=Today`.
- **SQL Injection Protection:** Uses parameterized queries to ensure data safety.

### Intelligent Reporting

- **Dynamic Summarization:** Ask for totals by category or time range without writing a single SQL query.
- **Granular History:** Retrieve specific transactions based on dates or keywords.

### Dynamic Context (Resources)

- **Categories Resource:** Exposes a `categories.json` file as a live resource (`expense://categories`) to the LLM, ensuring it always knows which categories are valid (e.g., Food, Transport, Bills).

---

## Architecture

![alt text](image.png)

- Core Framework: FastMCP

- Database: SQLite3 (Serverless, local file storage)

- Configuration: JSON resource file

## Configure Claude Desktop

{
"mcpServers": {
"frugal-tracker": {
"command": "path/to/your/venv/Scripts/python",
"args": [
"path/to/your/Frugal-MCP/tracker.py"
]
}
}
}

## Author

**Abhinav Kumar| Computer Science Engineer**
