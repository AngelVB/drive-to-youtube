# Instructions for coding agents

Browser-only React + Vite app that copies videos from Google Drive to YouTube. See `README.md` for setup and structure.

- Check changes with `npm run build`. There is no test suite.
- There is no backend: OAuth tokens stay in the user's browser. Never log them or send them elsewhere.
- UI text is bilingual: update both languages in `src/i18n/index.js`.

## Turning a request into verifiable work

The owner writes quickly, usually in Spanish. Reply in Spanish and translate the request before changing anything.

- **Small, clear and reversible:** do it and say what you checked.
- **Broad or vague** ("better", "complete"): write **Problem · Outcome · Done when · Out of scope · Assumptions** in at most 10 lines, then start.
- **Hard to undo** (deleting, publishing, sending, paying): write the brief, do only the reversible part and wait for an answer.
- **"Done when"** is 2 or 3 yes/no checks. Turn adjectives into something observable and "complete" into a measured number.
- **Ask only what changes the result,** all in one message, with a recommended option for each point.
- **Keep every request** in the message, numbered. Anything you add is an assumption.
- **When closing,** mark each check as met, not met or not checked, with evidence.
- **Approvals** cover only the last thing proposed. A message that answers your question is the answer to that question, not a new request. If several PRs are pending and it is unclear which one is meant, list them and ask.
- **Corrections that could recur:** prevent them through code design first, then a test or lint rule, and only then another line here. Look for existing cases too.
