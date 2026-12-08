# FUTURE_PE_01 — AI Website Copy Generator for Local Businesses

**Track:** Prompt Engineering (PE) · **Task:** 1 · **Internship:** Future Interns
**Tools used:** Claude / ChatGPT (copy generation), Lovable / Framer AI (optional preview), GitHub (documentation)

---

## 🎯 Objective
Design a **reusable, structured prompt system** that generates complete, conversion-focused website copy (Homepage + Services + CTA) for local businesses — and adapts tone automatically for different business types (salon, cafe, clinic, agency).

## 🧩 Problem
Small local businesses usually have weak websites: vague headlines, no clear value proposition, and no strong call-to-action. Hiring a copywriter is expensive. A well-engineered prompt system lets anyone produce professional, website-ready copy in minutes.

## 🛠️ Approach (Prompt Logic)
The system uses a **4-stage prompt chain** instead of one giant prompt — each stage has one job, which gives cleaner, more controllable output.

| Stage | Prompt | Purpose |
|------|--------|---------|
| 0 | **Client Brief Intake** | Collects business details in a fixed structure (name, city, services, audience, USP, tone) |
| 1 | **Homepage Copy** | Hero headline, sub-headline, value proposition, trust section, about snippet |
| 2 | **Service Page Copy** | Benefit-led description for every service |
| 3 | **CTA Sections** | Booking, contact, enquiry CTAs + microcopy (buttons, form labels) |
| 4 | **Tone Adapter** | Rewrites the copy for another business type / tone without losing structure |

Prompt-engineering techniques used:
- **Role prompting** — "You are a senior conversion copywriter for local businesses"
- **Structured input** — brief in labelled fields, so output is consistent
- **Output format constraints** — fixed headings, word limits, reading level (Grade 6–8)
- **Few-shot style rules** — "do / don't" lists (no jargon, no fake claims, no clichés)
- **Self-check step** — model reviews its own copy against a checklist before final output

Full prompts → [`PROMPTS.md`](PROMPTS.md)

## 📦 Deliverables
| File | Contents |
|------|----------|
| [`PROMPTS.md`](PROMPTS.md) | All 5 prompts, copy-paste ready, with explanation of each |
| [`outputs/01_salon_full_website_copy.md`](outputs/01_salon_full_website_copy.md) | Complete copy set — Homepage + Services + CTAs (Salon) |
| [`outputs/02_cafe_copy.md`](outputs/02_cafe_copy.md) | Tone adaptation — Cafe |
| [`outputs/03_clinic_copy.md`](outputs/03_clinic_copy.md) | Tone adaptation — Dental Clinic |
| [`outputs/04_agency_copy.md`](outputs/04_agency_copy.md) | Tone adaptation — Digital Marketing Agency |

> Business names used are sample/demo businesses created for this task.

## ✅ Quality Checklist Applied to Every Output
- [x] Headline states *what you do + for whom + where* in under 12 words
- [x] Every service written as a **benefit**, not just a feature
- [x] At least 3 CTAs per page (top, middle, bottom)
- [x] Simple language (Grade 6–8 readability), short paragraphs
- [x] Tone matches business type
- [x] No unverifiable claims ("#1 in India", fake reviews)

## 📚 Key Learnings
1. **Prompt chaining beats one mega-prompt** — splitting homepage/services/CTA gave far more specific and less repetitive copy.
2. **Structured briefs = consistent output.** Free-text inputs produced generic copy; labelled fields fixed that.
3. **Constraints improve quality.** Word limits and "banned clichés" lists removed filler like "we are passionate about…".
4. **Tone is a variable, not a rewrite.** A single tone-adapter prompt reused the same structure across 4 industries.

## 🚀 How to Reuse
1. Copy **Prompt 0** into Claude/ChatGPT and fill in your client's details.
2. Run Prompts 1 → 3 in the same chat.
3. (Optional) Run Prompt 4 to change tone/industry.
4. Paste the output into Lovable / Framer AI to generate a live page.
