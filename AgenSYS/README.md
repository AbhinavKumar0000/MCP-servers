# Agensys: The Intelligent OS Interface

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![MCP](https://img.shields.io/badge/Protocol-MCP-green)
![Status](https://img.shields.io/badge/Status-Active-success)
![License](https://img.shields.io/badge/License-MIT-purple)

> **Bridging the gap between Large Language Models and Local Operating Systems.**

## Overview

**Agensys** (Agent + System) is a local **Model Context Protocol (MCP)** server that transforms the Claude Desktop App into an autonomous system administrator.

Instead of running in a sandboxed browser environment, Agensys operates via the standard I/O (stdio) transport layer, giving the AI controlled, safe access to your local hardware. It allows you to "talk" to your computer to perform complex maintenance, diagnostics, and automation tasks.

## Key Capabilities

### System Diagnostics (The Vitals)

- **Real-time Telemetry:** Monitor CPU load, RAM usage, and Battery health instantly.
- **Network Inspector:** Execute real-time bandwidth tests (Download/Upload/Ping) to diagnose connectivity issues.

### Autonomous Maintenance

- **Smart File Organizer:** Intelligently scans messy directories (like Desktop) and categorizes files into structured folders (Images, Docs, Code).
- **Storage Optimization:** Recursively scans drives to identify large files consuming disk space.

### Process Control

- **Resource Watchdog:** Identifies processes causing memory leaks or high CPU spikes.
- **Process Management:** Allows the agent to terminate non-responsive applications by PID upon request.

### Computer Vision

- **Visual Logging:** The agent can capture screenshots of the current state for debugging logs or visual verification.

---

## Architecture & Tech Stack

![alt text](image.png)

- **Core Protocol:** [FastMCP](https://github.com/jlowin/fastmcp) (Anthropic's Model Context Protocol)
- **Runtime:** Python 3.x
- **System Libraries:** \* `psutil` (Cross-platform hardware abstraction)
  - `pyautogui` (GUI Automation)
  - `speedtest-cli` (Network sockets)
  - `shutil` (High-level file operations)

---

## Installation Guide

### 1. Clone the Repository

git clone [https://github.com/yourusername/Agensys.git](https://github.com/yourusername/Agensys.git)

cd Agensys

### 2. Set Up Environment

It is recommended to use a virtual environment to keep dependencies clean.

# Create virtual env

python -m venv venv

# Activate (Windows)

venv\Scripts\activate

# Activate (Mac/Linux)

source venv/bin/activate

### 3. Install DependenciesBash

pip install fastmcp psutil speedtest-cli pyautogui

### 4. Connect to Claude Desktop

Locate your Claude config file:
Windows: %APPDATA%\Claude\claude_desktop_config.json
Mac: ~/Library/Application Support/Claude/claude_desktop_config.json
Add the Agensys server configuration:

JSON{
"mcpServers": {
"agensys": {
"command": "path/to/your/Agensys/venv/Scripts/python",
"args": [
"path/to/your/Agensys/main.py"
]
}
}
}

### 5. Launch

Restart the Claude Desktop App. Look for the icon in the input bar.

## Author

**Abhinav Computer Science Engineer | GenAI & Automation**
