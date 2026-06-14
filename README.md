# 🪞 MirrorMind — Journal with Memory

> A beautiful, fully offline-capable personal journaling app with an intelligent reflection companion that reads all your entries and helps you understand yourself better.

---

## ✨ Features

### 📝 Rich Journal Editor
- **Titled entries** with auto-generated titles from your text
- **Mood tracking** — tag each entry with one of 8 moods (Happy, Calm, Sad, Frustrated, Anxious, Excited, Tired, Reflective)
- **Custom tags** — add freeform topic tags (press Enter or comma to add)
- **Word count & read time** displayed live as you type
- **Auto-save prompt** when switching entries with unsaved changes

### 💬 Reflection Companion
- Chat with a companion that has read **all your journal entries**
- References your actual words, moods, and tags in responses
- Spots **emotional patterns**, recurring themes, and contradictions
- **Quick-prompt buttons** to get started instantly:
  - *What patterns do you see in my mood?*
  - *What have I been stressed about?*
  - *Summarise my week*
  - *What am I grateful for?*
  - *Give me a writing prompt*
- Full **multi-turn conversation** with message history

### 📊 Stats & Insights (Sidebar)
- Total entries and total words written
- **7-day writing streak** tracker with visual dot calendar
- **Mood breakdown** — animated bar chart of all moods across entries
- **Top topics** — tag cloud showing your most-used tags

### 🗓 Timeline View
- All entries grouped by **month** in a visual timeline
- Mood emoji, word count, date, and tags visible at a glance
- Click any entry to open it in the editor

### 🔍 Full-Text Search
- Search across **titles, body text, and tags** simultaneously
- Results show **highlighted snippets** of matching text
- Click any result to jump straight to that entry

### 🌙 Dark / Light Mode
- One-click theme toggle in the top bar
- Fully styled for both modes with thoughtful color ramps

### 📤 Export
- Export all entries as a single **Markdown file** (one click)
- Includes title, date, mood, tags, and full text per entry

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| UI | Vanilla HTML / CSS / JS — zero dependencies, single file |
| Backend | REST API (chat completions endpoint) |
| Icons | [Tabler Icons](https://tabler.io/icons) webfont |
| State | In-memory JS (entries + chat history per session) |
| Styling | CSS custom properties — light & dark mode |

---

## 📦 Getting Started

### Prerequisites
- An API key for your chosen chat completions provider

### Run Locally

```bash
git clone https://github.com/IKSHITSINHA77/-MirrorMind-AI-Journal-with-Memory.git
cd -MirrorMind-AI-Journal-with-Memory
```

Open `index.html` directly in your browser — or use any static server:

```bash
npx serve .
# or
python3 -m http.server 8080
```

### Configure Your API Key

In `index.html`, find the `sendMessage` function and add your API key to the fetch headers:

```js
headers: {
  'Content-Type': 'application/json',
  'x-api-key': 'YOUR_API_KEY_HERE',
  'anthropic-version': '2023-06-01'
}
```

> ⚠️ Never expose API keys in client-side code in production. Route requests through a backend proxy.

---

## 🗂 Project Structure

```
-MirrorMind-AI-Journal-with-Memory/
├── index.html     # Complete single-file app — editor, chat, timeline, search, stats
└── README.md      # This file
```

---

## 💡 How to Use

1. **Write** — Click "New entry", pick a mood, add tags, and write freely
2. **Save** — Hit the Save button (entries persist for the session)
3. **Reflect** — Switch to the Reflect tab and chat about your entries
4. **Explore** — Use Timeline to browse entries by month, Search to find anything
5. **Stats** — Open the Stats sidebar tab to see your mood trends and writing streak
6. **Export** — Click the download icon to save all entries as Markdown

---

## 🔮 Roadmap Ideas

- [ ] `localStorage` / IndexedDB persistence across browser sessions
- [ ] PDF export with styled layout
- [ ] Daily reminder / notification support (PWA)
- [ ] Mood trend chart (line graph over time)
- [ ] Password-protected entries
- [ ] Voice-to-text entry input
- [ ] Weekly auto-generated reflection summary

---

## 📄 License

MIT — free to fork, remix, and build on.
