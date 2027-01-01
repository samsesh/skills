---
"mattpocock-skills": patch
---

`wizard` now accepts pasted secrets longer than the terminal's canonical line buffer in `ask_secret`, and `write_env` refuses multiline values instead of corrupting `.env` ([#1440](https://github.com/mattpocock/skills/issues/1440), [#1360](https://github.com/mattpocock/skills/issues/1360)).
