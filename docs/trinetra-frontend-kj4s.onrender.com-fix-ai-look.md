# Make TRINETRA look designed, not generated

Sitepeel’s AI slop checker measured https://trinetra-frontend-kj4s.onrender.com/ at 76/100 (Looks AI-made). Fix the items below **without changing what the page says**. Work in order: remove first, then restyle. Before you edit, write down your color and type decisions in two lines, then check them against the rules at the end.

## Keep
- Brand colors: brand #7c93ff, background #000000, text #FFFFFF. Keep these hues; they are the site’s own.
- A visual idea of its own: The hero draws a connected risk-score diagram, and the page has a working budget slider demo.
- Copy only this company could write: "Cyber incidents in India, 2025 — up from 20,41,360 in 2024" and "Average cost of a data breach in India, 2025" give real figures with dates.
- One consistent system: One dark palette, serif headings, mono body text and thin rules run consistently through all sections.
- All copy facts, product names, prices, links, logos and real product images.
- Don’t invent testimonials, numbers, customer logos or features.

## Fix, in this order
1. **Gradient text.** Make “Stop guessing where your security budge…” solid text in your ink color. If one word needs emphasis, use weight or size. Found: `h2.text-[34px].font-semibold.leading-[1.05].tracking-tight` “Stop guessing where your security budget goes.” (#ffffff → #7c93ff → #ffffff).
2. **Playfair Display, this year’s default.** Choose a typeface from the brand or subject, not from a “fonts that aren’t Inter” list. Found: “Playfair Display”.
3. **An italic word in heading after heading.** Set headings in one style. Keep italics for at most one line on the page. Found: “Threat”; “vulnerabilities”.
4. **01 / 02 / 03 labels.** Remove the numbers unless the items are steps people follow in order. Found: “01”; “02”.
5. **Grid-line background.** Use a plain background, or a picture that means something. Found: “lines, 64px”.
6. **Soft corners on everything.** Choose one smaller radius for the brand (for example 6–8px) and use it consistently. Found: “8 of 9 cards at 12px, 71% pill buttons”.
7. **No real picture of the product.** Show the real thing near the top: a screenshot, a photo of the work, a short video. Found: “Only one drawn product interface and abstract graphics; no photos of…”.
8. **A headline that could sell anything.** Rewrite the headline to say what the product is and who it is for, in plain words. Found: “See Threat. Measure Risk. Optimize Investment.”.
9. **Copy that repeats itself.** Delete every sentence that adds no new fact. Halve the copy. Found: “No proprietary black box. Every risk score traces back to public, ver…”.
10. **Em dashes everywhere.** Replace most em dashes with periods, commas or colons. Found: “Trinetra turns raw vulnerability data into a live, rupee-denominated…”.
11. **A row of round-number brags.** Keep only numbers you can source, and say where they come from. Found: “29,44,248 31% 263% 40”.

## Rules to check when you’re done
- No 01 / 02 / 03 labels on things that are not steps.
- At most one italic accent on the whole page.
- No background-clip: text gradients anywhere.
- At most one em dash per section.
- The headline names the product or the result concretely.
- No subheading that restates its heading.
- Not 16–24px cards plus pill buttons everywhere.
- Not Space Grotesk, Plus Jakarta Sans, DM Sans, Satoshi, Manrope, Outfit, Sora, Instrument Serif or Fraunces.
- Every number has a unit, a date or a source.
- No decorative grid or dot pattern behind content.
- At least one real picture of the product in the first two screens.
- Don’t swap one default for the next one: no cream-and-terracotta palette, italic serif accent words, tiny mono labels above every heading, or “fresh” fonts like Space Grotesk, Instrument Serif, Fraunces, Satoshi or Plus Jakarta Sans.
- Spend boldness in one place. Removing decoration leaves space: fill it with real content, scale or a product image, not another effect.

## Design brief (measured from the live page)
```
theme: dark
colors:
  background: "#000000"
  text: "#FFFFFF"
  muted: "#A6A6A6"
  brand: "#7c93ff"
  outline-variant: "#262626"
  primary: "#7C93FF"
  secondary: "#3355FF"
typography:
  text: "Space Mono"
  headlines: "Playfair Display"
never: [gradient text, glowing blobs, glassmorphism, colored glows, emoji icons, stock photos, invented proof]
```

For the full design system, generate this site’s DESIGN.md at https://sitepeel.dev/design-md/?url=https%3A%2F%2Ftrinetra-frontend-kj4s.onrender.com%2F and paste it next to this prompt.
When you’re done, check the page again: https://sitepeel.dev/free-tools/ai-slop-checker/?url=https%3A%2F%2Ftrinetra-frontend-kj4s.onrender.com%2F