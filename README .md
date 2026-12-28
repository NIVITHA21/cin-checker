# CIN and LLPIN checker
Paste CINs and LLPINs, one per line, to check their format and see what each one means.
It runs in the browser. It checks format only, not whether the business exists.

**CIN (21):** listing L/U, industry (5 digits), state (2), year (4), company type (3), registration (6).
**LLPIN:** AAA-1234. No state or year inside.

Decisions: a listed CIN with a private company type is a warning, not an error. The screen shows 500 results; the CSV has all.
State and type codes come from secondary sources, not an official MCA specification.

Built with AI help. Chats are in `ai-chats/`.
