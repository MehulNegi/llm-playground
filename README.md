# LLM Playground

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge&logoColor=white)

A lightweight, browser-based playground for experimenting with Large Language Models, exploring prompt engineering techniques, and analyzing real-time inference performance using the Groq API.

Built entirely with vanilla HTML, CSS, and JavaScript — no frameworks, backend servers, build tools, or external runtime dependencies.

## Features

### LLM Interaction

- Real-time streaming responses using Server-Sent Events (SSE).
- Dynamic model discovery through the Groq API.
- Multi-turn conversations with context retention.
- Configurable temperature, maximum completion tokens, and stop sequences.
- Model-dependent reasoning and web search controls.
- Response cancellation with partial output preservation.
- Markdown rendering and copyable code blocks.
- Web search citations and source links.

### Prompt Engineering Analysis

Automatically identifies prompting techniques as you type:

- Zero-shot prompting
- One-shot prompting
- Few-shot prompting
- Chain-of-thought prompting
- Role prompting
- Negative constraints
- Output format constraints

The rule-based analyzer also displays matched evidence, helping users understand how their prompts are structured.

### Performance Analytics

Monitor inference performance through live metrics:

| Metric | Description |
|---|---|
| Time to First Token | Time until the first content or reasoning token arrives |
| Total Response Time | Total request duration |
| Tokens per Second | Estimated generation throughput |
| Input Tokens | Tokens consumed by the prompt and conversation |
| Reasoning Tokens | Tokens used for model reasoning, when reported |
| Output Tokens | Generated completion tokens excluding reported reasoning |
| Total Tokens | Overall token consumption |
| Remaining Tokens | Remaining token rate-limit balance, when available |

### Developer Tools

- Inspect the exact JSON request payload.
- Generate executable cURL examples.
- Generate Python examples using the OpenAI-compatible client.
- Copy generated code and model responses.
- View response completion reasons.
- Receive descriptive API error messages.

### User Experience

- Minimal dark-themed interface.
- Responsive three-column workspace.
- Synchronized sliders and numerical inputs.
- Optional session-based API key storage.
- Keyboard shortcuts.
- No installation required.

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Responsive layout and styling |
| Vanilla JavaScript | Application logic and state management |
| Groq API | LLM inference and model discovery |
| Fetch API | HTTP requests |
| Server-Sent Events | Real-time response streaming |
| Session Storage | Optional temporary API key persistence |
| Clipboard API | Copying responses and generated code |

## Getting Started

### Prerequisites

- A modern web browser.
- A Groq API key from [Groq Console](https://console.groq.com/keys).

### Installation

Clone the repository:

```bash
git clone https://github.com/MehulNegi/llm-playground.git
cd llm-playground
```

Start a local server:

```bash
python3 -m http.server 8000
```

Open the application at:

```text
http://localhost:8000
```

Alternatively, open `index.html` directly in your browser.

No package installation or compilation is required.

## Usage

1. Enter your Groq API key.
2. Select an available language model.
3. Configure generation parameters.
4. Write a prompt in the prompt editor.
5. Enable reasoning or web search if supported.
6. Submit the prompt.
7. Observe the streamed response, prompt analysis, and performance metrics.

Use the **View code** button to reproduce your current request in Python or cURL.

## Generation Parameters

| Parameter | Range / Options | Default |
|---|---|---|
| Temperature | 0–2 | 0.7 |
| Max completion tokens | 50–1000 | 300 |
| Stop sequences | Up to 4 | None |
| Reasoning | Model dependent | Off |
| Web search | Model dependent | Off |
| Streaming | Enabled | On |

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + Enter` | Submit prompt |
| `Cmd + Enter` | Submit prompt on macOS |
| `Esc` | Stop active generation |

## Architecture

```text
┌─────────────────────────────────────┐
│           LLM Playground            │
│                                     │
│  Parameters    Chat     Analytics  │
│       │          │           ▲      │
│       └────┬─────┘           │      │
│            ▼                 │      │
│      Request Builder         │      │
│            │                 │      │
└────────────┼─────────────────┼──────┘
             ▼                 │
         Groq API              │
             │                 │
             └── SSE Stream ───┘
```

All application logic runs directly in the browser. Requests are sent to Groq's OpenAI-compatible API, and streamed responses are processed incrementally.

## Project Structure

```text
llm-playground/
├── index.html       # Complete application
└── README.md        # Project documentation
```

The entire application is contained in a single HTML file, making it easy to understand, modify, distribute, and deploy.

## Security and Privacy

- No API keys are hardcoded into the application.
- API keys are entered by the user at runtime.
- Optional key persistence uses browser session storage rather than local storage.
- API requests are sent directly to Groq.
- Generated cURL and Python examples use environment variables instead of embedding API keys.
- Model-generated content is rendered without directly injecting raw HTML.
- No custom backend stores conversation data.

This project uses a Bring Your Own Key (BYOK) architecture intended for personal experimentation and educational use. Browser-side credentials are accessible to scripts running on the same origin.

Prompts and conversation history are transmitted to Groq during inference. API usage may be subject to provider rate limits and charges.

## Limitations

- An internet connection and valid Groq API key are required.
- Model availability and capabilities depend on Groq.
- Prompt classification is heuristic and rule-based.
- Some performance metrics depend on API response metadata.
- Conversation history is not persisted across page reloads.
- Reasoning visibility and web search support vary by model.