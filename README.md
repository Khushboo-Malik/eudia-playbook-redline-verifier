# Eudia Concept — Legal Redline & Playbook Provenance Verifier

> **Unofficial concept by Khushboo Malik for Eudia.**
> I was looking closely at how Eudia automates enterprise legal contract review and thought about how in-house counsel need clear provenance linking every AI redline back to their internal playbook rules. So I built a quick prototype of a redline verifier with confidence-based counsel routing on a sample MSA. Would love to hear what you think!

## What it shows
- **Side-by-side clause redlining:** Highlights counterparty draft risks against proposed fallback language.
- **Playbook provenance:** Maps every AI redline to the exact internal legal playbook section and confidence score.
- **Confidence-gated routing:** Flags low-confidence clauses (<85%) for senior counsel review while letting high-confidence standard edits be accepted in one click.

## Tech
Self-contained static HTML/CSS/JS with mock MSA clauses, hosted on GitHub Pages.
