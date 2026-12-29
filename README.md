# TutorBees FAQ helper: an AI Connect demo

A one-page demo of [AI Connect](https://github.com/tensorpass/aiconnect) (TensorPass, Apache 2.0) on an online-tutoring site.
It adds an FAQ chat that runs on each visitor's own AI account, so the site pays nothing per answer and holds no provider key.

## Why I built it
I am a product owner for an online tutoring marketplace. A support FAQ chat is a common first AI feature for a small team,
and the "no per-answer cost" model is what makes it realistic for a small business. This demo checks how fast a non-engineer can get it running.

## Run it
1. Create a site key: `npx @tensorpass/aiconnect site-key your-domain.example`
2. Put the key in `index.html` as `data-site-key`.
3. Serve the folder (`npx serve .`) and open the page.
4. Install AI Wallet and connect an AI account, then ask a question in the chat.

## Product notes (first-run experience)
See `NOTES.md`.
