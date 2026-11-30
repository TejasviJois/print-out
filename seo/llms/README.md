# LLMs.txt Implementation

The machine-readable AI discovery files are served directly at the web root so AI search engines, retrieval agents, and answer engines can fetch them at standard paths:

- `/llms.txt` → Concise entity & product overview (`https://print.admarkdigitals.com/llms.txt`)
- `/llms-full.txt` → Comprehensive verified technical and product documentation (`https://print.admarkdigitals.com/llms-full.txt`)

## Verification Rules

- Both files must return **HTTP 200** with `Content-Type: text/plain; charset=utf-8`.
- All statements must come strictly from verified project code (`index.html`, `app.js`, `styles.css`, `README.md`) and verified parent company sources (`https://admarkdigitals.com/`).
- No secrets, API keys, private endpoints, or unverified claims may ever be included.
- Update `/llms.txt` and `/llms-full.txt` whenever built-in presets, supported file formats, or product capabilities change.
