# Portfolio Website


## Architecture and flow

```mermaid
flowchart LR
N0["Browser"] --> N1["Static HTML"] --> N2["CSS presentation"]
```

## Actual project structure

```text
portfolio-website/
index.html
script.js
style.css
README.md
```

Braces group actual siblings; nested directories not expanded.

## Engineering review

script.js is empty and not loaded by HTML. Contact anchor typo, inactive work button, spelling errors and placeholder projects. No backend.

## Local review and release checks

From the repository root run python -m http.server 8000 and open http://localhost:8000. No npm installation required.

Verify responsive layout, keyboard navigation, links and assets. Capture genuine screenshots where applicable. No verified public website deployment URL in this audit. Source review only; no runtime tests or application changes performed.
