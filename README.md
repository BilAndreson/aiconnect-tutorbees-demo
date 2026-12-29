# FAQ helper for a tutoring marketplace (English and German): an AI Connect demo

A one-page demo of [AI Connect](https://github.com/tensorpass/aiconnect) (TensorPass, Apache 2.0).
It adds an FAQ chat to a **static page, with no server and no MCP**. The chat answers from the FAQ on the page
through a `search_faq` tool given to the element's `tools` property. It runs on each visitor's own AI account,
so the site pays nothing per answer.

Live demo: https://bilandreson.github.io/aiconnect-tutorbees-demo/

The FAQ text is sample content, not official TutorBees policy. Visitors can ask in English or German.

## Why I built it
I am a product owner for an online tutoring marketplace. A support FAQ chat is a common first AI feature for a small team.
AI Connect's README shows `tools` for a static site with a book catalog. This demo shows the same pattern for a support FAQ,
which is the first thing most small teams ask for (see tensorpass/aiconnect#2140).

## How it works
1. The FAQ is a plain JavaScript list on the page. Each entry holds the English and the German text, so a team edits one place.
2. `listTools()` declares one tool, `search_faq`.
3. `callTool()` returns the matching FAQ entries, both languages, as a JSON string. No match returns an empty list.
4. The `system` prompt tells the model to search first, answer only from the result, reply in the visitor's language, and say it does not know when nothing matches.

Edit the `FAQ` list in `index.html` to change what the chat knows. A non-technical team can follow `CHECKLIST.md` to update it safely.

## Run it
1. Create a site key: `npx @tensorpass/aiconnect site-key your-domain.example`
2. Put it in `index.html` as `data-site-key`.
3. Serve the folder (`npx serve .`) and open the page.
4. Install AI Wallet, connect an AI account and ask a question.

See `NOTES.md` for first-run notes.
