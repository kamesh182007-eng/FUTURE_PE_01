# Prompt System — AI Website Copy Generator

All prompts are designed to be run **in sequence, in the same chat**, so later prompts can use the brief and earlier outputs.

---

## Prompt 0 — Client Brief Intake

**Why:** Generic inputs produce generic copy. A fixed brief forces specific details (city, USP, audience) that make the copy feel local and real.

```
You are a senior conversion copywriter who specialises in websites for local businesses.
I will give you a client brief. Store it and confirm you understood it in 3 bullet points.
Do not write any copy yet.

CLIENT BRIEF
- Business name: [ ]
- Business type: [salon / cafe / clinic / agency / other]
- City & area: [ ]
- Services / products (with prices if available): [ ]
- Target customers: [age, gender, lifestyle, what they care about]
- Unique selling point (why choose them): [ ]
- Proof / trust signals: [years in business, certifications, no. of customers, reviews]
- Brand tone: [e.g. warm & premium / fun & casual / calm & professional]
- Main conversion goal: [booking / call / WhatsApp / enquiry form / visit store]
- Contact details: [phone, WhatsApp, address, hours]
```

---

## Prompt 1 — Homepage Copy

**Why:** The homepage must answer 3 questions in 5 seconds: *What is this? Is it for me? What do I do next?* The structure below enforces that.

```
Using the client brief, write the HOMEPAGE copy.

Output exactly these sections with these headings:
1. HERO — Headline (max 12 words: what + for whom + where), Sub-headline (max 25 words),
   Primary CTA button text, Secondary CTA button text
2. VALUE PROPOSITION — 3 short benefit blocks (title max 5 words + 1–2 sentence description)
3. ABOUT SNIPPET — max 60 words, human and local
4. WHY CHOOSE US — 4 bullet points, each starting with a benefit
5. TRUST SECTION — how to present proof (stats line + 2 sample testimonial PLACEHOLDERS
   clearly marked [Replace with real review])
6. FINAL CTA BANNER — headline + 1 line + button text

Rules:
- Reading level: Grade 6–8. Short sentences. Use "you" more than "we".
- Mention the city/area naturally at least twice (local SEO).
- Banned phrases: "we are passionate", "one-stop solution", "best in class", "world-class",
  "look no further", "unleash".
- Never invent awards, numbers or reviews. Use only facts from the brief.

Before giving the final answer, silently check your copy against the rules and fix anything
that breaks them. Then output only the final copy.
```

---

## Prompt 2 — Service Page Copy

**Why:** Most local sites list services as one-word labels. This prompt converts each service into a mini sales pitch: problem → result → details → CTA.

```
Now write the SERVICES PAGE.

Start with:
- Page headline (max 10 words) + intro paragraph (max 50 words)

Then for EACH service in the brief, output:
- Service name
- One-line hook (the result the customer gets)
- Description (50–80 words): customer problem → how we solve it → what it feels like after
- "Ideal for:" (1 line)
- Duration / price line (only if in the brief, otherwise write [Add price])
- Mini CTA (button text, max 4 words)

End with a short FAQ: 4 questions customers really ask before booking this type of business,
with answers of max 40 words each.

Keep the same tone and rules as the homepage.
```

---

## Prompt 3 — CTA Sections & Microcopy

**Why:** CTAs are where conversions happen. Separating them lets the model focus on urgency, friction-removal and clarity.

```
Now write the CTA & CONVERSION copy for the website.

1. BOOKING CTA SECTION — headline, 1–2 supporting lines, button, reassurance line under the
   button (e.g. "Takes 30 seconds. No advance payment.")
2. CONTACT SECTION — headline, short line, phone / WhatsApp / address / hours formatted
3. ENQUIRY FORM — form headline, field labels, placeholder text, submit button text,
   success message after submit
4. STICKY MOBILE CTA BAR — max 5 words + button
5. 3 alternative CTA button texts for A/B testing, with a 1-line reason for each

Rules: action verbs, remove friction (time, cost, effort), no fake scarcity.
```

---

## Prompt 4 — Tone & Industry Adapter

**Why:** Agencies serve many clients. Instead of rewriting prompts, one adapter keeps the proven structure and only swaps tone, vocabulary and business details.

```
Rewrite the full website copy (Homepage, Services, CTAs) for a new business, keeping the
EXACT same section structure and rules.

New business brief: [paste brief using the Prompt 0 format]

Tone guide by business type:
- Salon: warm, confident, a little indulgent — focus on how the customer will look and feel
- Cafe: friendly, cosy, sensory — taste, smell, atmosphere, community
- Clinic: calm, reassuring, trustworthy — safety, expertise, no fear words, no medical promises
- Agency: sharp, results-focused, professional — growth, leads, ROI, clarity

At the end, add a 3-line "Tone notes" section explaining what you changed and why.
```

---

## Prompt Iterations (what changed and why)

| Version | Problem observed | Fix |
|---|---|---|
| v1 — single prompt "write a website for my salon" | Generic, long paragraphs, clichés, invented "10,000+ happy clients" | Split into chain, added brief |
| v2 — chained prompts | Still used "we are passionate about beauty" | Added banned-phrases list |
| v3 — + banned phrases | Headlines too long, city not mentioned | Added word limits + local mention rule |
| v4 (final) — + self-check | Clean, specific, website-ready output | — |
