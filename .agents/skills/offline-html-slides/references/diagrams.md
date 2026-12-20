# Technical slides

Start with the question the visual answers. Use an ordered list for a sequence and the inline SVG from [layouts.md](layouts.md) for relationships. Label each connection with a verb. Distinguish observed, planned and hypothetical states in words. Keep arrows clear of labels and provide the same conclusion in the accessible description. Give repeated SVG IDs unique prefixes. Avoid remote images, external use references, embedded scripts and foreignObject.

For a code walkthrough, escape HTML, show the smallest working excerpt and reveal one marked line at a time. Keep whitespace between lines outside the spans so nothing jumps.

```html
<section class="slide">
  <h2>Die Prüfung läuft vor der Freigabe</h2>
  <pre><code>const ready = await check();
<mark data-reveal>if (!ready) return;</mark>
<mark data-reveal>await release();</mark></code></pre>
  <p>Vereinfachtes Beispiel</p>
</section>
```

Use short lines that fit without horizontal scrolling. For a chart, check units, the zero baseline, rounding and source against the original. Never encode status only by color.
