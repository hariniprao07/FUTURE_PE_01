# FUTURE_PE_01

# FUTURE_PE_01: AI Website Copy Generator for Local Businesses

## Project Overview
This project is Task 1 of the **Future Interns – Prompt Engineering Internship (2026)**. It features a reusable, structured prompt engineering framework designed to generate conversion-focused, website-ready copy for local service businesses—eliminating generic AI phrasing and weak calls-to-action.

## Business Chosen
* **Client Persona:** Velvet & Vine Hair Studio (Indiranagar, Bengaluru)
* **Secondary Validation (Tone Adaptation):** ClearSmile Dental Clinic (Koramangala, Bengaluru)

## Tools Used
* **Prompt Engineering & Copy Generation:** ChatGPT / Claude / Google Gemini
* **AI Website Prototyping:** Lovable (`lovable.dev`) / Framer AI
* **Documentation & Delivery:** Google Docs, GitHub

## Prompt Logic & Architecture
The master prompt (`prompts/01_master_copy_prompt.md`) is built around four core prompt engineering principles:
1. **Role Priming:** Assigns a specialized local-business conversion copywriter persona.
2. **Variable Injection:** Uses modular placeholders (`{{BUSINESS_NAME}}`, `{{TONE}}`, `{{LOCATION}}`, `{{USPS}}`) so the prompt can be reused across salons, cafes, clinics, and agencies without rewriting.
3. **Negative Constraints (Anti-Cliché Guardrails):** Explicitly bans overused AI filler words to ensure natural, human-sounding copy.
4. **Structured Web Output:** Forces scannable H1/H2/H3 formatting, benefit-led bullets, and location/urgency CTAs ready to paste directly into website builders.

## Repository Structure
* `prompts/01_master_copy_prompt.md` — Reusable structured prompt framework
* `prompts/02_lovable_website_prompt.md` — Prompt used to build the live visual prototype in Lovable
* `outputs/velvet_and_vine_website_copy.md` — Complete website copy set (Homepage, Services, CTAs)
* `outputs/tone_adaptation_demo_clinic.md` — Demonstration of tone switching (Friendly vs. Professional)
* `assets/` — Screenshots of the generated website prototype

## How to Use
1. Copy the prompt from `prompts/01_master_copy_prompt.md`.
2. Replace the `{{VARIABLES}}` with any local business's details.
3. Run in ChatGPT, Claude, or Gemini, then paste the output into Lovable or Framer AI to launch a live site.
