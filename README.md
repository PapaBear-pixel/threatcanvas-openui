# ThreatCanvas 🔥

Security reviews are usually a wall of chat text that is hard to scan, share, or act on. ThreatCanvas turns a plain-English description of your system into a live security-review interface — risk meter, checklist, tables and callouts — so a builder or reviewer can see the risks and next steps at a glance instead of reading paragraphs.

Built for Burn The Chat with OpenUI.

**Live demo:** https://papabear-pixel.github.io/threatcanvas-openui/

![ThreatCanvas — security review rendered as a live interface with risk score and fix-first checklist](docs/screenshot.png)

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
