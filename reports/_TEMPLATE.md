# Teardown Report — Template & Conventions

This file is the authoritative template for every Product & Strategic Teardown report in `/home/user/CResearch/reports/`. Each agent producing a new report MUST follow this template exactly. For a concrete reference of the final output, see `pinduoduo.html`, `dewu.html`, or `wechat.html`.

## File path
`/home/user/CResearch/reports/<slug>.html` — single self-contained HTML file linking to the shared stylesheet at `assets/styles.css`.

## Target body length
2,500–3,500 words of prose (HTML tags don't count).

## HTML skeleton — adapt content but keep this exact structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{COMPANY} — Teardown</title>
  <link rel="stylesheet" href="assets/styles.css">
</head>
<body>
<div class="wrap">
  <header class="report-head">
    <div class="eyebrow">Product &amp; Strategic Teardown</div>
    <h1>{COMPANY}</h1>
    <p class="subtitle">{one-line positioning, italic}</p>
    <div class="meta">
      <span><strong>Founded:</strong> {year}</span>
      <span><strong>HQ:</strong> {city}</span>
      <span><strong>Status:</strong> {Public/Private + ticker if any}</span>
      <span><strong>Scale:</strong> {latest MAU/GMV}</span>
    </div>
  </header>

  <nav class="toc">
    <div class="toc-title">Contents</div>
    <ol>
      <li><a href="#s1">Snapshot</a></li>
      <li><a href="#s2">Context &amp; Timing</a></li>
      <li><a href="#s3">The Job-to-be-Done</a></li>
      <li><a href="#s4">Product Walkthrough</a></li>
      <li><a href="#s5">What They Got Right</a></li>
      <li><a href="#s6">What They Got Wrong or Missed</a></li>
      <li><a href="#s7">Blind Spots</a></li>
      <li><a href="#s8">Tailwinds, Luck &amp; Ecosystem Advantages</a></li>
      <li><a href="#s9">Moats &amp; Defensibility</a></li>
      <li><a href="#s10">Lessons for Builders</a></li>
    </ol>
  </nav>

  <section id="s1"><h2><span class="num">01</span>Snapshot</h2> ... </section>
  <section id="s2"><h2><span class="num">02</span>Context &amp; Timing</h2> ... </section>
  <section id="s3"><h2><span class="num">03</span>The Job-to-be-Done</h2> ... </section>
  <section id="s4"><h2><span class="num">04</span>Product Walkthrough</h2> ... </section>
  <section id="s5"><h2><span class="num">05</span>What They Got Right</h2>
    <h3>Product execution</h3> ...
    <h3>Strategic execution</h3> ...
  </section>
  <section id="s6"><h2><span class="num">06</span>What They Got Wrong or Missed</h2> ... (ERRC grid table) ... </section>
  <section id="s7"><h2><span class="num">07</span>Blind Spots</h2> ... </section>
  <section id="s8"><h2><span class="num">08</span>Tailwinds, Luck &amp; Ecosystem Advantages</h2> ... </section>
  <section id="s9"><h2><span class="num">09</span>Moats &amp; Defensibility</h2> ... (Helmer 7 Powers table) ... </section>
  <section id="s10"><h2><span class="num">10</span>Lessons for Builders</h2> ... (5–10 .lesson blocks) ... </section>

  <footer class="sources">
    <h2>Sources</h2>
    <ol>
      <li><a href="URL">Source title — publication</a></li>
      ...
    </ol>
  </footer>
</div>
</body>
</html>
```

## Section content requirements

**1. Snapshot** — one paragraph. What the company does + key facts.

**2. Context & Timing** — market state on entry, incumbents, macro/tech/regulatory tailwinds.

**3. The Job-to-be-Done** — Clayton Christensen framing. Be precise about user segment (not demographics). State what the user "fired" to "hire" this product.

**4. Product Walkthrough** — describe onboarding + primary value flows in prose. **Live screenshots are not available — flag this in a `<div class="callout">` at the top of the section.** Apply all 10 Nielsen heuristics with a brief verdict on each, either as a table or as inline `<div class="heuristic">` rows. Note major design decisions and their trade-offs.

**5. What They Got Right** — split into `<h3>Product execution</h3>` and `<h3>Strategic execution</h3>` subsections. For each item explain WHY it worked.

**6. What They Got Wrong or Missed** — unaddressed jobs, UX failures, strategic missteps. Include a 4-row Blue Ocean **ERRC grid** as a `<table>` with rows Eliminate / Reduce / Raise / Create.

**7. Blind Spots** — inferential. Mark each one with `<span class="tag tag-analyst">Analyst view</span>` at the start.

**8. Tailwinds, Luck & Ecosystem Advantages** — be honest about what wasn't skill: timing, inherited assets, regulatory wins, competitor mistakes.

**9. Moats & Defensibility** — Hamilton Helmer's **7 Powers** as a `<table>`. Columns: Power | Applies? | How. For each of: Scale economies, Network effects, Counter-positioning, Switching costs, Branding, Cornered resource, Process power.

**10. Lessons for Builders** — 5–10 transferable principles. Each in a `<div class="lesson">` block with structure:
```html
<div class="lesson">
  <div class="lesson-num">Lesson 01</div>
  <div class="lesson-claim">A bold one-line principle.</div>
  <p>Paragraph tying it back to evidence from earlier sections.</p>
</div>
```

## Confidence tags (use throughout)
- `<span class="tag tag-likely">Likely</span>` — inferred claim
- `<span class="tag tag-analyst">Analyst view</span>` — opinion
- `<span class="tag tag-unknown">Unknown</span>` — data unavailable; state what would be needed

## Citations
- Cite every non-obvious fact with an inline link `[<a href="URL">n</a>]`.
- Final `<footer class="sources">` is a numbered `<ol>` of all sources with full URLs.

## Research approach
- Use WebSearch and WebFetch heavily.
- Triangulate across primary (filings, founder interviews, official docs) and secondary (Stratechery, Acquired, The Generalist, Lenny's Newsletter, CB Insights, Tech in Asia, Pandaily, KrAsia, 36Kr, Caixin).
- Distinguish fact / inference (`Likely`) / opinion (`Analyst view`).
- Mark unanswerable questions `Unknown` rather than guessing.
