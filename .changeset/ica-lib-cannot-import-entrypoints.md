---
"mattpocock-skills": patch
---

Stop `lib/` implementation files from importing their own package's entry points in the `setup-ts-deep-modules` dependency-cruiser config, so definitions settle in `lib/` instead of public root files.
