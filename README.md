# CodePilot AI

**CodePilot AI** is a Chrome Extension that integrates Google Gemini to provide context-aware coding assistance directly within the Maang.in problem-solving interface.

The extension automatically extracts the current problem statement, constraints, examples, and the user's code to generate relevant hints, debugging assistance, and explanations without requiring users to leave the coding environment.

---

## Features

* Context-aware AI assistance using Google Gemini
* Automatic extraction of problem metadata and user code
* Interactive chat interface with Markdown rendering
* Voice input using the Web Speech API
* Persistent chat history using Chrome Storage API
* Export and delete conversation history

---

## Architecture

The extension consists of four primary components:

* **Content Script** – Extracts problem information, injects the chat interface, and manages user interactions.
* **Injected Script** – Intercepts network requests to retrieve structured problem metadata.
* **Popup** – Stores and manages the user's Gemini API key.
* **Background Service Worker** – Handles extension lifecycle events.

---

## Tech Stack

* JavaScript (ES6)
* HTML5
* CSS3
* Chrome Extension API (Manifest V3)
* Google Gemini API
* Web Speech API
* Chrome Storage API

---

## Installation

1. Clone the repository.

```bash
git clone https://github.com/<username>/<repository>.git
```

2. Open `chrome://extensions`.

3. Enable **Developer Mode**.

4. Click **Load unpacked** and select the project folder.

5. Enter a valid Google Gemini API key.

6. Open a problem on Maang.in to start using the extension.

---

## Project Structure

```
.
├── manifest.json
├── background.js
├── content.js
├── inject.js
├── popup/
├── styles/
├── icons/
└── README.md
```

---

## Disclaimer

This project is intended for educational purposes. Chat history and API keys are stored locally using the Chrome Storage API. No user data is transmitted or stored outside of the services required to communicate with the Google Gemini API.



