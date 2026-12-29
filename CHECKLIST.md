# How to update the FAQ safely

For a support team without developers. Takes about 5 minutes.

1. **Open `index.html`** and find the list that starts with `const FAQ = [`.
2. **Edit or add one entry at a time.** Each entry has an English part (`en`) and a German part (`de`), each with a question (`q`) and an answer (`a`). Always change both languages together, so they say the same thing.
3. **Keep answers short and factual.** Write only what is approved: prices, dates, policies and promises need sign-off first. The chat repeats exactly what the entry says.
4. **Keep the punctuation.** Every entry ends with `},` and text stays inside the quotes. For an apostrophe inside English text, write it as `\'`.
5. **Save, then open the page** and check the FAQ list shows your change in both languages.
6. **Test the chat with 3 questions:**
   - one that your new or changed entry should answer (check it answers in the right language),
   - one in the other language,
   - one the FAQ does not cover (check it says it does not know and suggests contacting support).
7. **If anything looks wrong, undo the change** and ask a developer. Do not publish half-tested edits.

## What the chat does with a question outside the FAQ
The `search_faq` tool returns no entries, and the system prompt tells the model to say it does not know and suggest support.
