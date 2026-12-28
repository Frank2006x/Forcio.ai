# Forcio AI

An AI-powered coding tutor that helps developers understand and solve LeetCode problems. Forcio AI combines a split-screen coding workspace with LangGraph agents that fetch problems, analyze patterns, and provide focused guidance.

## Features

- **Study Mode** — Interactive tutoring that adapts to your code and questions without revealing the complete solution.
- **LeetCode problem loading** — Enter a problem slug to fetch the statement, examples, constraints, and difficulty.
- **Multi-language support** — Python, JavaScript, TypeScript, Java, C++, Rust, and Go.
- **AI-assisted conversations** — Keeps recent chat context and tracks the topics and understanding level of a study session.
- **Power Mode pipeline** — A LangGraph prototype for generating strategies, code, tests, and explanations.
- **Modern workspace UI** — Resizable problem, chat, and code panels built with Next.js and Radix UI.

> Power Mode is currently marked as coming soon in the main interface. Its backend graph and API route are available as an implementation prototype.

## Tech Stack

- [Next.js 15](https://nextjs.org/) with the App Router
- [React 19](https://react.dev/) and TypeScript
- [LangChain](https://js.langchain.com/) and [LangGraph](https://langchain-ai.github.io/langgraphjs/)
- [Google Gemini](https://ai.google.dev/) via `@langchain/google-genai`
- [CodeMirror](https://codemirror.net/) for the code editor
- [Tailwind CSS](https://tailwindcss.com/) and [Radix UI](https://www.radix-ui.com/)
- [Zustand](https://zustand.docs.pmnd.rs/) for client state

## Getting Started

### Prerequisites

- Node.js 20 or newer
- npm
- A Google AI API key

### Installation

```bash
git clone https://github.com/Frank2006x/Forcio.ai.git
cd Forcio.ai
npm install
```

### Environment Variables

Create a `.env.local` file in the repository root:

```bash
GOOGLE_API_KEY=your_google_ai_api_key
```

The key is used by the LangGraph agents through the Google Gemini integration.

### Run Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Use `/home` to select a LeetCode problem and learning mode.

## Usage

1. Open the application and choose **Start Learning**.
2. Enter a LeetCode problem slug, such as `two-sum` or `reverse-linked-list`.
3. Select a programming language.
4. Enter Study Mode.
5. Ask questions, review the problem statement, and work in the code editor.

Problem slugs are normalized before requests. The application fetches problem content from the public LeetCode GraphQL endpoint.

## Architecture

The application uses LangGraph state machines to coordinate specialized agents.

### Study Mode

```text
Problem Fetcher -> Problem Analyzer -> Chat Tutor -> Dialogue Manager
```

Study Mode retrieves the problem, identifies relevant patterns, answers the user's questions, and tracks whether the learning session is complete.

### Power Mode

```text
Problem Fetcher -> Problem Analyzer -> Strategist -> Code Generator
       -> Test Validator -> Explainer
```

Power Mode is a linear pipeline that proposes strategies, generates code, validates examples, and prepares a detailed explanation.

See [GRAPH_FLOWS.md](./GRAPH_FLOWS.md) for the complete graph definitions and state shapes.

## API Routes

| Route | Method | Purpose |
| --- | --- | --- |
| `/api/leetcode/study` | `POST` | Fetch or continue a study session |
| `/api/leetcode/power` | `POST` | Run the Power Mode pipeline |
| `/api/leetcode` | `POST` | Deprecated; redirects consumers to a mode-specific route |

Example Study Mode request:

```bash
curl -X POST http://localhost:3000/api/leetcode/study \
  -H "Content-Type: application/json" \
  -d '{
    "problemName": "two-sum",
    "language": "python",
    "code": "",
    "question": "What pattern should I look for?"
  }'
```

## Project Structure

```text
src/
├── app/
│   ├── api/leetcode/       API routes and LangGraph entry points
│   ├── home/               Problem and mode selection
│   └── study/              Study workspace
├── components/             UI and split-panel workspace components
├── core/
│   ├── agents/             LangGraph graphs and specialized agents
│   └── tools/              External tools such as LeetCode fetching
├── store/                  Zustand application state
└── lib/                    Shared utilities
```

## Scripts

```bash
npm run dev     # Start the Next.js development server
npm run build   # Create a production build
npm run start   # Start the production server
npm run lint    # Run ESLint
```

## Production Build

```bash
npm run build
npm run start
```

Deploying to a platform that supports Next.js server routes is recommended, since `/api/leetcode/*` uses server-side runtime code.

## Contributing

Contributions are welcome. Before submitting a pull request:

1. Create a focused branch.
2. Run `npm run lint`.
3. Run `npm run build`.
4. Describe the behavior and include screenshots for UI changes.

## License

This project is licensed under the [MIT License](./LICENSE).
