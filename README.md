# 🔬 pathology-explainer

> Paste a pathology report — get a clear, plain-language explanation patients can actually understand.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![No build step](https://img.shields.io/badge/setup-open%20in%20browser-teal.svg)]()

Patients routinely receive pathology reports filled with terms like *"invasive ductal carcinoma, grade 2, ER+/PR+/HER2−"* with no explanation. **pathology-explainer** bridges that gap — paste the report, get a structured plain-language breakdown including severity, medical term definitions, what happens next, and questions to ask your doctor.

---

## Features

- 📋 **Plain-language summary** of the report's findings
- ⚖️ **Severity indicator** — Routine / Requires Attention / Significant Finding
- 🔬 **Medical terms explained** — every term from the report, defined simply
- 🗓️ **What happens next** — concrete, specific next steps
- 💬 **Questions to ask your doctor** — generated from this specific report
- 🌐 **Multilingual** — English, Arabic, Spanish, French, Mandarin, Urdu, Hindi, Portuguese
- 📄 **Export** — download as Markdown or copy to clipboard
- 🔒 **Privacy-first** — API key and report text never leave your browser except to api.anthropic.com
- ⚡ **Zero setup** — single HTML file, open in any browser

---

## Usage

### Option A — Open directly (recommended)

1. Download `index.html`
2. Open it in any modern browser (Chrome, Firefox, Safari, Edge)
3. Enter your [Anthropic API key](https://console.anthropic.com/)
4. Paste your pathology report
5. Click **Explain This Report**

### Option B — Serve locally

```bash
cd pathology-explainer
python3 -m http.server 8080
# Open http://localhost:8080
```

### Option C — Host on GitHub Pages

Push to a GitHub repo and enable GitHub Pages — the single `index.html` serves as the whole app.

---

## Privacy & Security

| Property | Detail |
|----------|--------|
| **API key storage** | In-memory JS variable only — never written to DOM, localStorage, sessionStorage, cookies, or any server |
| **Report text** | Sent only to `api.anthropic.com` — nowhere else |
| **Key redaction** | If the API returns an error, any key-like strings are redacted before display |
| **XSS prevention** | All user-supplied content rendered via `textContent` — never `innerHTML` |
| **Input limits** | Reports capped at 10,000 chars in prompt; textarea maxlength 12,000 |
| **No telemetry** | Zero analytics, no third-party tracking scripts |
| **No persistent storage** | `localStorage` and `sessionStorage` not used |

---

## Screenshot

```
┌──────────────────────────────────────────────────────┐
│  🔬 Pathology Report Explainer                       │
│  Paste your report and get a clear explanation       │
├──────────────────────────────────────────────────────┤
│  API Key: [sk-ant-...              ] [👁]            │
├──────────────────────────────────────────────────────┤
│  Paste report here…                                  │
│                                                      │
│  [Language ▼]  [Explain This Report]  [Clear]        │
├──────────────────────────────────────────────────────┤
│  ● Significant Finding — active management needed    │
│                                                      │
│  📋 What this report says                           │
│  The biopsy shows a cancer in your right breast...  │
│                                                      │
│  🔬 Medical terms explained                         │
│  Invasive ductal carcinoma — A type of breast...    │
│                                                      │
│  🗓️ What happens next                              │
│  • You will be referred to an oncologist...         │
│                                                      │
│  💬 Questions to ask your doctor                    │
│  • What stage is my cancer?                         │
│                                                      │
│  [Download Markdown]  [Copy Text]  [Explain Another] │
└──────────────────────────────────────────────────────┘
```

---

## Supported Languages

Arabic · English · French · Hindi · Mandarin Chinese · Portuguese · Spanish · Urdu

---

## Tech Stack

- **Vanilla JS + CSS** — no framework, no build step
- **Single file** — `index.html` is the entire application
- **Claude API** — `claude-sonnet-4-20250514` via direct browser fetch
- **Google Fonts** — Lora (serif display) + DM Sans (body)

---

## Medical Disclaimer

This tool is designed to help patients understand the language in their pathology reports. It is **not** a medical opinion, diagnosis, or treatment recommendation. Always discuss your results with your doctor or specialist before making any decisions about your health.

---

## License

MIT — see [LICENSE](LICENSE)

---

*Developed by Dr. Abu Suraih Sakhri*
