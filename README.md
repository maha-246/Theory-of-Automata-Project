# DFA Simulator: Theory of Automata Project

A small web app for a Theory of Automata course. You type a string, and the app checks it with a DFA (deterministic finite automaton) and tells you if the string is **Accepted** or **Rejected**.

Built in 2023.

## What it does

The DFA accepts the language **(0 + 1)\***: any string made only of 0s and 1s.

| Input | Result |
|---|---|
| `0101` | Accepted |
| `111000` | Accepted |
| *(empty string)* | Accepted |
| `012` | Rejected |
| `abc` | Rejected |

The page also shows the DFA's states (q0 to q3).

## How it works

1. You type a string on the web page and click **Check String**.
2. The page sends the string to a Flask backend (`POST /process`).
3. The backend reads the string one character at a time. If any character is not `0` or `1`, the string is rejected.
4. The page shows the result.

## Tech stack

| Part | Tools |
|---|---|
| Frontend | HTML, CSS, JavaScript (Fetch API) |
| Backend | Python, Flask |

## Files

```
├── index.html   # Page with the input box and DFA states
├── style.css    # Styles
├── script.js    # Sends the string to the backend and shows the result
└── app.py       # Flask backend with the DFA logic
```

## How to run it

```bash
pip install flask
python app.py
```

The backend runs at `http://127.0.0.1:5000`.

> **Note:** `app.py` only has the `/process` route, so it doesn't serve the web page yet. To use the page, add a route that returns `index.html` (or move the files into Flask's `templates` and `static` folders), then open `http://127.0.0.1:5000`.

## Ideas to improve it

- Serve the page from Flask so it runs with one command
- Draw the transitions between states, and highlight each step as the string is read
- Support other languages, such as strings that end in `01`
