# 🛡️ Sanctuary Ledger

> **Intelligent loot lifecycle tracking and build management for Diablo 4, powered by Vision AI.**

Sanctuary Ledger is an open-source, lightweight desktop companion built to bridge the gap between static theorycrafting and live inventory execution. Because Diablo 4 lacks a public inventory API, this tool leverages multimodal Vision LLMs to instantly transform raw item screenshots into structured data, maintaining a historical record of your "chase loot" to take the guesswork out of incremental gear upgrades.

## ✨ Core Features

* **👁️ Vision-Driven Loot Ingestion:** Drop a screenshot or let the app watch your game capture directory. The backend pipes tooltips to a Vision LLM and returns clean, structured data—no brittle OCR configurations or game hooks required.
* **📈 Chase Item Lifecycle Tracking:** Maintain a local, historical ledger of every instance of a specific item or legendary aspect you find. Clearly log whether an item was *Equipped*, *Stashed*, or *Salvaged*.
* **⚖️ Delta Upgrade Engine:** Compare new drops against your current gear and historical logs. The engine calculates marginal stat differences based on your build's specific affix weights (e.g., *"+2.5% Critical Strike Chance upgrade, but loses 12 Intelligence"*).
* **🔮 Multi-Build Sandbox:** Plan and save multiple build profiles per character class. Dynamically toggle between builds to instantly update your active chase loot filters and stat priorities.
* **🔒 Local & Secure:** Your data belongs to you. Sanctuary Ledger runs completely locally using a fast, lightweight SQLite database.

## 🏗️ Architecture & Tech Stack

```
+-------------------------------------------------------------+
|                     User Local Machine                      |
|                                                             |
|  +------------------+    Screenshots     +---------------+  |
|  | Diablo 4 Client  | -----------------> | Cache Watcher |  |
|  +------------------+                    +---------------+  |
|                                                  |          |
|  +------------------+    JSON Data               v          |
|  |  Local SQLite    | <----------------- +---------------+  |
|  |    Database      |                    |  App Backend  |  |
|  +------------------+                    |    (Python)   |  |
|                                          +---------------+  |
+--------------------------------------------------|----------+
                                                   | Image Payload
                                                   v
                                           +---------------+
                                           | Google Gemini |
                                           |   API Flash   |
                                           +---------------+

```

* **Backend Engine:** Python (FastAPI / Watchdog library for directory monitoring)
* **Vision Ingestion:** Google Gemini 1.5 Flash (via Google AI Studio's generous free tier) utilizing strict `response_schema` JSON outputs.
* **Database:** SQLite (Zero cloud infrastructure, serverless, ultra-fast local state)

## 🚀 Getting Started

### Prerequisites

* Python 3.11+
* A free Gemini API Key from [Google AI Studio](https://aistudio.google.com/)

### Quick Start (Development Setup)

1. **Clone the repo**
```bash
git clone https://github.com/yourusername/sanctuary-ledger.git
cd sanctuary-ledger

```


2. **Set up virtual environment & install dependencies**

```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: .\venv\Scripts\activate
   pip install -r requirements.txt

```

3. **Configure environment variables**
Create a `.env` file in the root directory:

```env
   GEMINI_API_KEY=your_free_ai_studio_api_key_here
   D4_SCREENSHOT_DIR="/path/to/Documents/Diablo IV/Screenshots"
   DATABASE_URL="sqlite:///./sanctuary_ledger.db"

```

4. **Boot the backend ingestion pipeline**

```bash
   uvicorn app.main:app --reload

```

## 🗺️ Roadmap

* [ ] **Phase 1:** Prompt engineering & JSON schema definition for Gemini 1.5 Flash item parser.
* [ ] **Phase 2:** Directory-watcher integration to automatically trigger parsing on new screenshots.
* [ ] **Phase 3:** SQLite database schema setup for builds, stat priorities, and item lifecycles.
* [ ] **Phase 4:** Upgrade analysis engine script implementation.
* [ ] **Phase 5:** Minimalist UI/Overlay construction.

## 🤝 Contributing

Contributions make the open-source community an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**. Please review our `CONTRIBUTING.md` for guidelines on submitting pull requests.

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

*Disclaimer: Sanctuary Ledger is an independent community project. All game assets, item designs, and imagery are the property of Blizzard Entertainment.*

```

```
