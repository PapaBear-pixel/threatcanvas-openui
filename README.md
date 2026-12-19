# ThreatCanvas 🔥

Security reviews that answer with an interface, not chat text. Built for Burn The Chat with OpenUI.

Live: https://papabear-pixel.github.io/threatcanvas-openui/

## Real OpenUI flow

1. `src/library.jsx` defines components with `defineComponent` and a library with `createLibrary` from `@openuidev/react-lang`.
2. `library.prompt({preamble, additionalRules, examples})` generates the model system prompt.
3. On Generate, the app sends that system prompt plus the user's system description to OpenUI Gateway (`https://api.thesys.dev/v1/chat/completions`, free `google/gemini-3.6-flash-free` model) using a free Thesys key the user pastes in the browser (sessionStorage only, never committed). Get a key: `npx @openuidev/cli@latest generate-api-key`.
4. The model returns OpenUI Lang.
5. `src/main.jsx` renders it with OpenUI's `<Renderer response library isStreaming />`. Editing the Lang re-renders live.

If no key is supplied or the endpoint fails, the app says so and shows a clearly labeled sample. No fake generation is claimed.

## Run

```bash
npm install
npm run dev
npm run build
```

Components: Stack, Row, Heading, StatCard, RiskMeter, Checklist, Table, Callout.
