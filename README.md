# 🪞 MirrorMind — Journal with Memory

> A personal journaling companion that remembers everything you write and helps you reflect on patterns, emotions, and growth.

---

## ✨ Features

- **Persistent Journal Entries** — Write dated entries with word count tracking and a clean sidebar for quick navigation
- **Reflection Chat** — Switch to "Reflect" mode and chat with a companion that has read all your entries
- **Memory-Aware Responses** — References your actual words, spots recurring themes, and notices emotional patterns across time
- **Zero Backend Required** — Runs entirely in-browser; entries live in-session, calls go directly to the API
- **Dark/Light Mode Ready** — Built with semantic CSS variables that adapt to system preference

---

## 🚀 How It Works

```
Write an entry  →  Save it  →  Switch to Reflect  →  Chat with your companion
```

The companion receives your full journal history as context on every message. It can:

- Identify emotional patterns across entries
- Help you process a specific situation in depth
- Surface recurring themes you might be glossing over
- Celebrate wins and progress you've written about

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| UI | Vanilla HTML/CSS/JS (single-file artifact) |
| Backend | REST API (chat completions) |
| Styling | CSS custom properties (design tokens) |
| Icons | [Tabler Icons](https://tabler.io/icons) webfont |
| State | In-memory JS (entries + chat history) |

---

## 📦 Getting Started

### Prerequisites
- An API key for your chosen chat completions provider

### Run Locally

```bash
git clone https://github.com/YOUR_USERNAME/mirrormind.git
cd mirrormind
```

Open `index.html` in your browser — or serve it with any static server:

```bash
npx serve .
# or
python3 -m http.server 8080
```

### Configure API Key

In `index.html`, locate the API call and add your key to the request headers:

```js
headers: {
  "Content-Type": "application/json",
  "x-api-key": "YOUR_API_KEY_HERE"
}
```

> ⚠️ For production, never expose your API key in client-side code. Route requests through a backend proxy instead.

---

## 🗂 Project Structure

```
mirrormind/
├── index.html       # Single-file app (UI + logic + API integration)
└── README.md        # You're reading it
```

---

## 💡 Example Prompts to Try

After writing a few entries, ask your companion:

- *"What patterns do you notice in my mood this week?"*
- *"What have I been stressed about lately?"*
- *"What's one thing I seem to keep putting off?"*
- *"What am I doing well that I might be underselling?"*

---

## 🔮 Roadmap Ideas

- [ ] LocalStorage / IndexedDB persistence across sessions
- [ ] Export entries as Markdown or PDF
- [ ] Mood tagging and timeline visualization
- [ ] Weekly reflection summaries
- [ ] Voice-to-text entry input

---

## 📄 License

MIT — feel free to fork, remix, and make it your own.
