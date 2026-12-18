# ThreatCanvas 🔥

**A security review that answers with an interface, not a wall of chat text.**

![ThreatCanvas preview](preview.svg)

👉 **Live demo:** https://papabear-pixel.github.io/threatcanvas-openui/

Built for the [Burn The Chat](https://www.burnthechat.com/) buildathon with [OpenUI](https://www.openui.com/docs) — Application track.

## The idea

Ask a chatbot to review your API and you get paragraphs. ThreatCanvas gives you a screen you can act on:

- a **risk score** and exposure summary as stat cards
- a **risk meter** that falls as you tick fixes off
- a **fix-first checklist**, ordered by impact
- a **control-coverage table** with Missing / Partial / Strong pills

Pick a preset (public API, smart contract, AI agent) or describe your own system — asset, exposure, authentication, data sensitivity — and the interface is generated for that system.

## How OpenUI does the real work

The UI is not hard-coded HTML. ThreatCanvas defines a small component library in the OpenUI style:

`Stack · Row · Heading · Text · StatCard · RiskMeter · Checklist · Table · Callout`

A generator emits **OpenUI Lang** for the review, and a streaming renderer draws each component as its line arrives:

```text
root = Stack([head, stats, meter, fixes, coverage, note])
head = Heading("Public web API — security review", "...")
stats = Row([score, exposure, priority])
score = StatCard("Risk score", "67 / 100", "High risk")
meter = RiskMeter(67, "High")
fixes = Checklist("Fix first", ["Add rate limiting...", "..."])
coverage = Table("Control coverage", ["Control", "Status"], [["Rate limiting", "Missing"]])
note = Callout("Reviewer note", "...")
```

The generated Lang is shown under the canvas. Edit it — change the score, rename a card, delete a row — and hit **Render this Lang** to see your version. That is the renderer proving itself.

The built-in generator is deterministic so the demo runs free with no API key. Swap it for a model behind OpenUI Gateway (the system prompt comes from the same component library) and the renderer does not change at all.

## Run it

One file, no build step, no dependencies:

- Open the [live demo](https://papabear-pixel.github.io/threatcanvas-openui/), or
- open `index.html` in any browser.

## Built by

Peter Maduneme ([@PapaBear-pixel](https://github.com/PapaBear-pixel)) — security reviews deserve better than paragraphs. 🔥
