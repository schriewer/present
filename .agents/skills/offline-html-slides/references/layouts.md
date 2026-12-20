# Twelve layouts

Keep one visible h1 on the title and an h2 on every other slide. Use the four working sections in template.html for **title**, **comparison**, **progressive reveal** and **closing**. Replace all examples, notes and timings. These eight additional sections use the same embedded stylesheet. The examples describe a fictional pilot. Replace every claim and number with supported content.

## Executive summary, section divider and key statement

Use a summary when the audience needs the decision first. A divider signals a change of topic. Reserve a statement for the point the audience should remember.

```html
<section class="slide">
  <h2>Für den Pilot fehlt noch die Freigabe</h2>
  <dl class="summary">
    <dt>Ziel</dt><dd>Den Rückweg im Test prüfen</dd>
    <dt>Offen</dt><dd>Termin mit dem Betrieb abstimmen</dd>
    <dt>Entscheidung</dt><dd>Ein Testfenster reservieren</dd>
  </dl>
</section>
<section class="slide divider">
  <p class="kicker">Teil 2</p><h2>So prüfen wir den Rückweg</h2>
</section>
<section class="slide statement">
  <h2>Wir starten erst nach einer erfolgreichen Probe.</h2>
</section>
```

## Architecture, process and timeline

Use the architecture layout for system boundaries. Use a process for ordered actions and a timeline for milestones. Keep each row to three or four short labels.

```html
<section class="slide">
  <h2>Der Test verwendet eine eigene Datenbank</h2>
  <svg class="diagram" viewBox="0 0 900 160" role="img" aria-label="Die Testanwendung liest aus der Testdatenbank.">
    <g fill="var(--tint)" stroke="var(--accent)" stroke-width="2">
      <rect x="10" y="24" width="300" height="112" rx="8"/>
      <rect x="590" y="24" width="300" height="112" rx="8"/>
    </g>
    <path d="M310 80H580m-16-12 16 12-16 12" fill="none" stroke="currentColor" stroke-width="3"/>
    <g fill="currentColor" text-anchor="middle" font-size="26">
      <text x="160" y="89">Testanwendung</text>
      <text x="450" y="61">liest aus</text>
      <text x="740" y="89">Testdatenbank</text>
    </g>
  </svg>
</section>
<section class="slide">
  <h2>Die Probe endet mit einem Datenvergleich</h2>
  <ol class="flow"><li>Stand sichern</li><li>Stand wiederherstellen</li><li>Daten abgleichen</li></ol>
</section>
<section class="slide">
  <h2>Die Freigabe folgt auf die Auswertung</h2>
  <ol class="timeline">
    <li><strong>Vorab</strong>Test vorbereiten</li>
    <li><strong>Testtag</strong>Probe durchführen</li>
    <li><strong>Danach</strong>Ergebnis bewerten</li>
  </ol>
</section>
```

## Data visualization and decision matrix

For percentage bars set --value between 0% and 100%. Always show the numeric value in text and identify the denominator. For a matrix include row and column headers. Split wide tables across slides.

```html
<section class="slide">
  <h2>Drei von vier Prüfungen sind abgeschlossen</h2>
  <div class="bars">
    <div style="--value:75%">Abgeschlossen · 3 von 4 (75 %)</div>
    <div style="--value:25%">Offen · 1 von 4 (25 %)</div>
  </div>
  <p>Fiktives Rechenbeispiel</p>
</section>
<section class="slide">
  <h2>Der kleinere Pilot begrenzt den Testumfang</h2>
  <table class="matrix">
    <thead><tr><th scope="col">Kriterium</th><th scope="col">Pilot</th><th scope="col">Gesamtstart</th></tr></thead>
    <tbody>
      <tr><th scope="row">Umfang</th><td>Ein Team</td><td>Alle Teams</td></tr>
      <tr><th scope="row">Rückkehr</th><td>Einzeln</td><td>Gemeinsam</td></tr>
    </tbody>
  </table>
</section>
```
