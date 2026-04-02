# Keylogger Project (Python + Tkinter + Pynput)

A simple educational keylogger built with **Python**, **Tkinter** (for GUI), and **pynput** (for keyboard event capture).  
This project demonstrates how to capture keystrokes, log them into files, and display them live in a scrollable GUI window.

⚠️ **Disclaimer**: This project is for **educational purposes only**.  
Do not use it for malicious activity. Always run in controlled environments with permission.

---

## ✨ Features
- Start/Stop toggle button to control logging
- Live keystroke viewer inside the GUI
- Scrollable log window
- Logs saved to:
  - `logs.txt` (plain text)
  - `logs.json` (structured JSON)

---

## 🛠️ Requirements
- Python 3.x
- Libraries:
  - `pynput`
  - `tkinter` (comes with Python)
  - `json` (built-in)

Install dependencies:
```bash
pip install pynput



🚀 Usage
1. Clone the repository:

bash
git clone https://github.com/<your-username>/keylogger-project.git
cd keylogger-project

2. Run the script:

bash
python keylogger.py

3. Use the GUI:

Click Start Logging to begin capturing keystrokes.

Click Stop Logging to stop.

Watch keystrokes appear live in the scrollable window.

Logs are saved automatically to logs.txt and logs.json.

📂 Project Structure
Code
keylogger-project/
│
├── keylogger.py   # Main application
├── logs.txt       # Plain text log file
├── logs.json      # JSON log file
└── README.md      # Documentation
📸 Demo
GUI with toggle button

Scrollable keystroke log viewer

Background logging thread

⚠️ Disclaimer
This project is intended for learning purposes only.
Do not deploy or use it without explicit consent in real-world environments.