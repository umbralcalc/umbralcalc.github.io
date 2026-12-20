---
title: What is the probability of bathing water bacterial pollution across England?
abstract: We use public sector information from the Environment Agency (EA) to estimate the probability of bathing water bacterial pollution across England. A simulation model is built to estimate these probabilities by connecting them to the key drivers of pollution. We then review the public bathing advice published by the EA and demonstrate how much the risk of bathing in polluted water is reduced by following this advice.
images:
  - https://pub-afdb1348ec964ca5b530aa758c0bdc56.r2.dev/assets/umbralcalculations/bathing-water-forecaster-code.svg
cites:
  - "[[how_can_simulations_help_me_take_better_actions]]"
  - "[[what_can_a_simulation_do_that_a_prediction_cannot]]"
nocite: |
  @ackerman2003, @crowther2001, @efron1975, @eu2006bwd, @gneiting2007calibration, @gneiting2007scoring, @gordon1993, @helsel2012, @kay2004, @lundberg2017, @searcy2023, @tobin1958, @uhlenbeck1930
---

# What is the probability of bathing water bacterial pollution across England?
<div style="height:0.75em;"></div>
## What are the risks to bathers?

- Study E coli and enterococci-based infections - use Surfers Against Sewage (SAS) self-reporting data to infer health effects loosely - is there any other data to look into?
- Note that rates cannot be estimated safety from the SAS data because swim rates and reporting rates will have biases and be variable throughout the bathing season / year

## What drivers affect the bacterial pollution of bathing water?

- Rainfall transports faecal matter over land into bathing water
- Hours of sunlight will provide UV radiation to destroy bacteria on sufficient exposure
- Ambient temperature and ground hardness will indirectly affect runoff and bacterial survival rates
- Are all of these the best links? Are there other external factors?

## What is the current advice from the Environment Agency?

The EA does not close beaches. It tells people when it advises against bathing, and leaves the choice to them. [Its guidance](#ref-ea_understanding_data), together with the [advice it publishes with the UK Health Security Agency](#ref-swim_healthy), comes down to five rules:

1. **Swim where the water is tested.** There are 464 designated bathing waters in England, sampled only in the bathing season, from 15 May to 30 September.
2. **Avoid waters classified as Poor.** Each one is rated Excellent, Good, Sufficient or Poor on its samples from the last four seasons. A Poor rating puts up a sign advising against bathing for the following year. In 2026, [33 waters were rated Poor](#ref-ea_bathing_statistics_2026).
3. **Stay out on days with a pollution risk warning.** At the waters where it can, the EA forecasts the quality each day from the rain, tide, wind, sunlight and time of year. It warns when the average quality is forecast to be worse than a threshold.
4. **Stay out during a pollution incident**, such as a sewage or oil spill.
5. **Be wary after heavy rain**, which washes bacteria off the land and out of sewers. These pages do not say how much rain, or how long to wait.

The season itself acts as a rule about rain. It leaves out the wettest months, October to January, as the chart of rainfall by month shows below. It is not the driest part of the year, though: that is spring. And because the EA does not sample out of season, we cannot say how much more polluted the water is then.

### How good are the daily warnings?

The third rule is the only one that gives a forecast for the day, so it matters most to someone deciding whether to swim today. We checked it against every sample taken from 2021 to 2026 at the 196 bathing waters the EA forecasts, counting only warnings issued before the sample was taken. Out of 18,479 samples, 1,203 were over our cut-offs of 500 _E. coli_ or 200 enterococci per 100 ml:

| | Samples | Over the cut-offs |
| --- | --- | --- |
| Warning in place | 1,122 | 34% |
| No warning | 17,357 | 4.7% |
| All days | 18,479 | 6.5% |

So a warning is worth heeding: the water was about seven times as likely to be over the cut-offs when one was in place. But having no warning is not an all-clear. **Two in three of the polluted samples (68%) were taken with no warning in place.**

Most warnings were followed by a sample within our cut-offs, but that is partly because the EA warns at a lower level, [63 enterococci per 100 ml](#ref-krupska2024). Judged against that level, 63% of its warnings were right.

### Could our forecast do better?

Not as a warning. The EA publishes its forecast at about 08:40. When we let our model give the same number of warnings, using only the rain known by 07:30, it caught 25% of the polluted samples and the EA caught 32%. The EA's forecast also uses wind and sunlight, which ours leaves out.

Our forecast is still useful in two ways:

- **It covers the waters the EA does not forecast.** At 270 of them, from 2024 to 2026, it caught about half of the polluted samples by warning on 9% of days sampled. Much of that comes from knowing which waters are often polluted.
- **It adds to the EA's warnings.** Using both gave better probabilities than the EA's warnings and each water's past record alone, improving the score (log-loss) by 4%.

All of this describes days when a sample was taken, and says how polluted the water was, not how likely a swimmer is to fall ill.

## How much do we lower the risk if we follow this advice?

- Apply the rules to the simulation model before and after - measure and show the impact of this policy on the risks

## Extra notes

Each designated bathing water site is sampled roughly weekly in season for two bacteria, _E. coli_ and intestinal enterococci. Choose a day and time, drag the rainfall sliders, and watch the probability that a sample taken then exceeds the threshold for either one move for every site at once on the map.

Each bacterium has its own forecast, the average of three small simulations fitted to the site's weekly lab history. They differ only in how much recent rain they use: the last one, two or three days. The map shows the higher of the two forecasts.

Each simulation treats the latent bacteria concentration as a censored distribution whose level rises with recent rainfall and shifts through the season and, on the coast, with the tide, then reads the chance of exceeding the threshold off the simulated distribution.

<center><img src="https://pub-afdb1348ec964ca5b530aa758c0bdc56.r2.dev/assets/umbralcalculations/bathing-water-forecaster-code.svg" width="700" alt="The bathing-water forecaster simulation model, as code" /></center>

## Rainfall by calendar month

This is how much rain falls through the year at the gauges nearest to the bathing waters. The line is the median and the band runs from the lower to the upper quartile.

```{=html}
<style>
    .rain-months { --blue: #3c78d8; --ink: #1a1a1a; --slate: #2c3e50; --line: #e0e0e0; position: relative; margin: 1.25rem 0; }
    .rain-months .views { display: flex; flex-wrap: wrap; gap: .5rem; margin-bottom: .75rem; }
    .rain-months button { font: 600 .9rem 'Open Sans', sans-serif; color: var(--slate); background: #fff; border: 1px solid var(--line); border-radius: 0; padding: .4rem .9rem; cursor: pointer; }
    .rain-months button:hover { border-color: var(--blue); }
    .rain-months button[aria-pressed=true] { background: var(--blue); border-color: var(--blue); color: #fff; }
    .rain-months svg { display: block; width: 100%; touch-action: pan-y; }
    .rain-months svg text { font: 12px 'Open Sans', sans-serif; fill: #666; }
    .rain-months svg:focus:not(:focus-visible) { outline: none; }
    .rain-months button:focus-visible, .rain-months svg:focus-visible { outline: 2px solid var(--blue); outline-offset: 2px; }
    .rain-months .tip { position: absolute; visibility: hidden; pointer-events: none; width: 168px; background: #fff; border: 1px solid var(--line); padding: .5rem .75rem; font-size: .8rem; line-height: 1.6; color: #555; }
    .rain-months .tip div { display: flex; justify-content: space-between; }
    .rain-months .tip b { font-weight: 600; color: var(--ink); font-variant-numeric: tabular-nums; }
</style>
<div class="rain-months">
    <div class="views" role="group" aria-label="Rainfall measure">
      <button type="button" data-view="month" aria-pressed="true">Rain per month</button>
      <button type="button" data-view="day" aria-pressed="false">Rain per day</button>
    </div>
    <svg tabindex="0" role="img" aria-label="Median and quartiles of rainfall by calendar month, with the bathing season from 15 May to 30 September shaded. Use the left and right arrow keys to read each month."></svg>
    <div class="tip" aria-live="polite"></div>
</div>
<script>
(() => {
  // Daily totals at the 164 Environment Agency gauges nearest to England's
  // bathing waters, 1988-2026, as [lower quartile, median, upper quartile] in mm.
  // Faulty readings are left out; monthly totals use complete months only.
  const MONTHS = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'];
  const VIEWS = {
    month: { label: 'Rain per month (mm)', max: 150, step: 30, digits: 0,
      q: [[46.2, 77.8, 113.1], [34.4, 56.4, 89.9], [27.4, 46.2, 73.8], [17, 35.6, 65.2], [28.4, 45.5, 68.4], [27.4, 46.4, 75.2],
          [30, 52.2, 80.6], [36.6, 58.8, 87.5], [35.6, 61, 90.8], [55, 84, 125.8], [53.8, 85.8, 131.8], [52.6, 84.8, 127.9]] },
    day: { label: 'Rain per day (mm)', max: 5, step: 1, digits: 1,
      q: [[0, 0.4, 3.4], [0, 0.4, 3], [0, 0.16, 1.8], [0, 0, 1.2], [0, 0, 1.4], [0, 0, 1.4],
          [0, 0, 1.4], [0, 0, 1.8], [0, 0.01, 1.8], [0, 0.4, 3.4], [0, 0.6, 4.2], [0, 0.6, 4]],
      dry: [33.8, 37.5, 48.1, 56.5, 55.7, 55.9, 54.8, 50.9, 49.9, 38.3, 31.8, 33.1] },
  };

  const root = document.currentScript.previousElementSibling;
  const svg = root.querySelector('svg'), tip = root.querySelector('.tip'), buttons = root.querySelectorAll('button');
  const BLUE = '#3c78d8', T = 26, B = 320, H = 350, L = 36;
  let view = 'month', current = -1, W = 0, R = 0, slot = 0, narrow = false;

  const X = i => L + slot * (i + 0.5);
  const Y = v => B - (B - T) * v / VIEWS[view].max;
  const pt = (i, v) => X(i).toFixed(1) + ' ' + Y(v).toFixed(1);

  function draw() {
    // Drawn at the real pixel width, so text stays readable on a phone.
    W = svg.clientWidth;
    if (!W) return;
    narrow = W < 520;
    R = W - (narrow ? 8 : 98);
    slot = (R - L) / 12;
    svg.setAttribute('viewBox', `0 0 ${W} ${H}`);
    svg.style.height = H + 'px';
    const d = VIEWS[view], line = k => 'M' + d.q.map((q, i) => pt(i, q[k])).join('L');

    let g = `<rect x="${X(4)}" y="${T}" width="${slot * 4.5}" height="${B - T}" fill="#b0447a" opacity="0.1"/>`
          + `<text x="${X(4) + slot * 2.25}" y="${T + 18}" text-anchor="middle">Bathing season</text>`
          + `<text x="0" y="12">${d.label}</text>`;
    for (let v = 0; v <= d.max; v += d.step) {
      g += `<line x1="${L}" x2="${R}" y1="${Y(v)}" y2="${Y(v)}" stroke="${v ? '#e8e8e8' : '#ccc'}"/>`
         + `<text x="${L - 8}" y="${Y(v) + 4}" text-anchor="end">${v}</text>`;
    }
    g += `<path d="${line(2)}L${d.q.map((q, i) => pt(i, q[0])).reverse().join('L')}Z" fill="${BLUE}" opacity="0.16"/>`
       + `<path d="${line(0)}" fill="none" stroke="${BLUE}" stroke-width="1.2"/>`
       + `<path d="${line(2)}" fill="none" stroke="${BLUE}" stroke-width="1.2"/>`
       + `<line class="cursor" y1="${T}" y2="${B}" stroke="#bbb" stroke-dasharray="3 3" visibility="hidden"/>`
       + `<path d="${line(1)}" fill="none" stroke="${BLUE}" stroke-width="2.5" stroke-linejoin="round"/>`;
    d.q.forEach((q, i) => {
      g += `<circle cx="${X(i)}" cy="${Y(q[1])}" r="4.5" fill="${BLUE}" stroke="#fff" stroke-width="1.5"/>`
         + `<text x="${X(i)}" y="${B + 20}" text-anchor="middle">${MONTHS[i].slice(0, narrow ? 1 : 3)}</text>`;
    });
    if (!narrow) ['Lower quartile', 'Median', 'Upper quartile'].forEach((name, k) => {
      g += `<text x="${X(11) + 12}" y="${Y(d.q[11][k]) + (view === 'day' && k === 0 ? -6 : 4)}">${name}</text>`;
    });
    svg.innerHTML = g;
    if (current >= 0) show(current);
  }

  function show(i) {
    current = i;
    const d = VIEWS[view], q = d.q[i];
    const mm = v => (v > 0 && v < 0.05 ? '&lt;0.1' : v.toFixed(d.digits)) + ' mm';
    const cursor = svg.querySelector('.cursor');
    cursor.setAttribute('x1', X(i));
    cursor.setAttribute('x2', X(i));
    cursor.setAttribute('visibility', 'visible');
    svg.querySelectorAll('circle').forEach((c, j) => c.setAttribute('r', j === i ? 6.5 : 4.5));
    const rows = [['Upper quartile', mm(q[2])], ['Median', mm(q[1])], ['Lower quartile', mm(q[0])]];
    if (d.dry) rows.push(['Dry days', Math.round(d.dry[i]) + '%']);
    tip.innerHTML = `<b>${MONTHS[i]}</b>` + rows.map(([k, v]) => `<div><span>${k}</span><b>${v}</b></div>`).join('');
    const left = i < 6 ? X(i) + 12 : X(i) - 12 - tip.offsetWidth;
    tip.style.left = Math.max(0, Math.min(W - tip.offsetWidth, left)) + 'px';
    tip.style.top = (svg.getBoundingClientRect().top - root.getBoundingClientRect().top + T + 26) + 'px';
    tip.style.visibility = 'visible';
  }

  function hide() { current = -1; tip.style.visibility = 'hidden'; draw(); }

  function point(e) {
    const x = e.clientX - svg.getBoundingClientRect().left;
    show(Math.max(0, Math.min(11, Math.floor((x - L) / slot))));
  }

  svg.addEventListener('pointermove', point);
  svg.addEventListener('pointerdown', point);
  svg.addEventListener('pointerleave', e => { if (e.pointerType === 'mouse') hide(); });
  svg.addEventListener('blur', hide);
  svg.addEventListener('keydown', e => {
    if (e.key === 'Escape') hide();
    if (e.key !== 'ArrowLeft' && e.key !== 'ArrowRight') return;
    e.preventDefault();
    show(current < 0 ? 0 : (current + (e.key === 'ArrowRight' ? 1 : 11)) % 12);
  });
  buttons.forEach(b => b.addEventListener('click', () => {
    view = b.dataset.view;
    buttons.forEach(o => o.setAttribute('aria-pressed', o === b));
    draw();
  }));
  new ResizeObserver(() => { if (svg.clientWidth !== W) draw(); }).observe(root);
  draw();
})();
</script>
```

## Rain memory by site

Some bathing waters respond to rain much more strongly than others, and for longer. Click a site to see how closely its bacteria counts follow the rain on each of the 14 days before sampling, measured by rank correlation. Points inside the grey band could be chance, and an occasional stray point outside it is expected. Only sites with at least 100 usable samples are shown.

```{=html}
<style>
    .rain-lag { --blue: #3c78d8; --magenta: #b0447a; --ink: #1a1a1a; --slate: #2c3e50; --line: #e0e0e0; margin: 1.25rem 0; }
    .rain-lag .bar { display: flex; flex-wrap: wrap; gap: .5rem; align-items: center; margin-bottom: .75rem; }
    .rain-lag button { font: 600 .85rem 'Open Sans', sans-serif; color: var(--slate); background: #fff; border: 1px solid var(--line); border-radius: 0; padding: .4rem .8rem; cursor: pointer; }
    .rain-lag button:hover { border-color: var(--blue); }
    .rain-lag button[aria-pressed=true] { background: var(--blue); border-color: var(--blue); color: #fff; }
    .rain-lag svg:focus:not(:focus-visible) { outline: none; }
    .rain-lag :focus-visible { outline: 2px solid var(--blue); outline-offset: 1px; }
    .rain-lag .cols { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); gap: 1.5rem; }
    .rain-lag svg { display: block; width: 100%; }
    .rain-lag svg text { font: 12px 'Open Sans', sans-serif; fill: #666; }
    .rain-lag .map { cursor: pointer; touch-action: manipulation; }
    .rain-lag .note { font-size: .8rem; line-height: 1.5; color: #666; }
    .rain-lag .ramp { display: flex; align-items: center; gap: .5rem; margin-top: .25rem; }
    .rain-lag .ramp i { flex: 0 0 90px; height: 10px; background: linear-gradient(90deg, #3c78d8, #9c6fb0, #b0447a); }
    .rain-lag .name { font-family: 'Merriweather', serif; font-weight: 700; font-size: 1.15rem; line-height: 1.3; color: var(--slate); }
    .rain-lag .key { display: flex; flex-wrap: wrap; gap: .1rem .9rem; margin: .5rem 0 .25rem; }
    .rain-lag .key span { display: inline-flex; align-items: center; gap: .35rem; }
    .rain-lag .key svg { width: 18px; height: 10px; }
    .rain-lag .read { min-height: 3em; }
    @media (max-width: 640px) { .rain-lag .cols { grid-template-columns: minmax(0, 1fr); } }
</style>
<div class="rain-lag">
    <div class="bar" role="group" aria-label="Colour the map by">
      <button type="button" data-view="strength" aria-pressed="true">How strongly rain matters</button>
      <button type="button" data-view="memory" aria-pressed="false">How long it lasts</button>
    </div>
    <div class="cols">
      <div>
        <svg class="map" tabindex="0" role="img" aria-label="Map of bathing waters in England. Click a site, or use the left and right arrow keys to step through them."></svg>
        <div class="ramp note"><span class="lo"></span><i></i><span class="hi"></span></div>
        <div class="note what"></div>
      </div>
      <div>
        <div class="name"></div>
        <div class="note meta"></div>
        <div class="key note">
          <span><svg viewBox="0 0 18 10"><path d="M0 5H18" stroke="#3c78d8" stroke-width="2.5"/><circle cx="9" cy="5" r="4" fill="#3c78d8"/></svg>E. coli</span>
          <span><svg viewBox="0 0 18 10"><path d="M0 5H18" stroke="#b0447a" stroke-width="2.5"/><rect x="5.5" y="1.5" width="7" height="7" fill="#b0447a"/></svg>Enterococci</span>
          <span><svg viewBox="0 0 18 10"><path d="M0 5H18" stroke="#888" stroke-width="1.5" stroke-dasharray="3 3"/></svg>Typical site, E. coli</span>
          <span><svg viewBox="0 0 18 10"><rect width="18" height="10" fill="#e9e9e9"/></svg>Could be chance</span>
        </div>
        <svg class="lags" tabindex="0" role="img" aria-label="Rank correlation with rainfall by days before the sample. Use the left and right arrow keys to read each day."></svg>
        <div class="note read" aria-live="polite"></div>
      </div>
    </div>
</div>
<script>
(() => {
  // Spearman rank correlation between each lab count and one day's rain at the
  // nearest gauge, for rain days ending 1 to 14 days back (day 1 ends at about
  // 10am on the sampling day). Correlations are stored x100.
  // Each site: [name, lat, lon, samples, [E. coli by day], [enterococci by day]]
  const SITES = [["Ainsdale",53.608,-3.064,285,[23,8,3,1,0,-6,-3,8,17,2,-3,9,10,-3],[22,7,2,5,1,0,4,11,12,-4,1,4,14,0]],["Allonby",54.768,-3.435,284,[35,27,13,10,1,7,9,10,10,12,18,19,7,7],[32,22,5,-2,-4,3,2,7,2,9,11,12,7,5]],["Amble Links",55.326,-1.552,268,[11,19,12,6,0,22,5,5,5,-2,4,2,8,12],[9,9,5,3,-3,13,-1,6,11,0,3,-8,-5,9]],["Anderby",53.26,0.326,186,[31,17,9,-11,0,3,4,1,-1,-4,0,-1,8,-2],[9,10,6,-6,-8,12,8,-3,10,16,-4,-8,9,10]],["Bamburgh Castle",55.611,-1.708,184,[3,7,14,3,14,15,10,-1,-5,-8,4,12,13,12],[22,7,4,5,12,14,0,2,-10,-5,0,3,3,13]],["Bantham",50.279,-3.879,272,[42,35,27,14,10,13,8,6,5,9,-1,9,0,-3],[38,29,18,10,2,11,10,-2,2,3,-1,8,-3,-3]],["Beadnell",55.549,-1.632,238,[16,9,7,5,15,7,-1,-4,-8,-1,0,-5,-2,4],[15,5,8,0,9,5,-3,-5,-1,-3,-6,-9,4,11]],["Beer",50.697,-3.09,102,[26,39,24,29,43,11,13,10,3,12,-9,7,4,19],[16,33,24,23,33,9,10,14,9,7,-11,1,-5,11]],["Bembridge",50.686,-1.07,280,[32,22,10,17,10,2,-6,2,-4,5,2,-1,-3,2],[28,13,12,14,9,-2,-7,-1,-7,2,-4,-1,4,2]],["Berrow North of Unity Farm",51.282,-3.018,284,[23,22,25,15,7,10,21,23,18,7,3,4,6,10],[18,26,24,15,4,6,21,13,8,0,5,-2,-5,-1]],["Bexhill",50.837,0.47,284,[27,6,5,15,12,10,2,-5,-10,1,-3,-9,0,-4],[31,4,-1,10,12,9,2,-2,-6,-4,-5,-6,0,-7]],["Bigbury-on-Sea North",50.283,-3.897,208,[26,24,11,9,11,0,-3,-2,7,11,6,19,6,1],[25,20,13,5,-1,-8,0,-14,-16,-1,3,17,-1,0]],["Bigbury-on-Sea South",50.282,-3.895,258,[27,24,16,14,11,14,5,3,8,6,-6,8,-2,1],[30,12,8,8,11,23,7,5,2,1,1,5,-4,-4]],["Birling Gap",50.743,0.201,199,[11,14,1,5,11,-4,-9,-3,5,2,-4,-3,-5,-3],[7,4,5,-2,4,-9,-14,1,1,4,-5,-2,2,4]],["Bispham",53.849,-3.055,286,[25,18,12,11,15,6,15,14,10,8,9,7,0,15],[33,21,12,20,13,3,15,13,15,6,8,11,3,8]],["Blackpool Central",53.803,-3.056,235,[19,7,4,7,4,13,12,8,8,11,9,15,3,22],[18,12,7,6,0,8,5,5,8,8,5,9,2,18]],["Blackpool North",53.816,-3.057,240,[16,10,5,14,4,16,11,3,3,5,2,7,3,21],[18,14,4,9,-5,3,2,5,6,5,0,7,-3,18]],["Blackpool Sands",50.319,-3.61,188,[22,15,2,9,7,5,0,-3,-13,0,-1,6,-6,10],[15,9,8,8,0,7,-2,3,-6,1,0,5,5,4]],["Blackpool South",53.791,-3.059,235,[16,16,5,7,10,11,10,8,5,5,3,13,-4,16],[15,13,3,4,1,11,6,8,4,3,6,9,-1,11]],["Blue Anchor West",51.182,-3.401,289,[16,9,6,10,8,13,12,6,6,4,2,0,0,-6],[12,16,9,5,-1,1,2,-4,-7,-2,-4,-1,-8,-1]],["Blyth South Beach",55.109,-1.497,265,[27,24,9,12,7,8,9,6,2,3,-1,-7,-3,-4],[28,24,11,7,4,5,8,6,-1,3,-13,-5,3,1]],["Bognor Regis (Aldwick)",50.779,-0.691,283,[29,-1,6,4,6,-2,-5,-5,-6,10,-10,-7,-1,-4],[39,8,10,9,2,4,4,-3,-9,4,-12,-12,-2,1]],["Bognor Regis East",50.782,-0.669,282,[29,7,12,11,5,1,-4,-7,-2,4,-10,-9,-7,-12],[41,15,19,18,8,3,1,0,2,6,-2,-2,-5,-5]],["Booby's Bay",50.539,-5.026,136,[6,0,-1,-4,10,-2,3,-12,-2,-7,-6,2,-12,-5],[4,2,-2,-11,7,-4,3,-7,-7,-7,-3,-15,-9,-7]],["Botany Bay, Broadstairs",51.389,1.435,272,[-10,0,6,-5,2,9,4,7,6,-3,13,5,5,1],[-2,0,12,-6,-1,5,4,-2,-3,-5,6,5,-2,5]],["Bournemouth Alum Chine",50.711,-1.895,232,[10,7,5,-3,5,-4,-18,-7,-11,-3,-10,-10,-2,7],[19,13,2,-15,-10,-8,-17,-7,-6,-15,-10,-9,-7,1]],["Bournemouth Boscombe Pier",50.719,-1.844,269,[27,12,11,1,9,2,-11,-10,-11,-12,-2,-1,-6,-7],[34,23,9,-12,-5,0,-8,-3,0,-7,-4,-1,-1,-3]],["Bournemouth Durley Chine",50.713,-1.889,237,[21,13,12,-7,1,5,-20,-15,-16,-12,-9,-11,-6,5],[10,6,3,-15,-10,-3,-17,-9,-4,-15,-11,-12,-3,1]],["Bournemouth Fisherman`s Walk",50.721,-1.817,175,[36,20,14,-4,-6,-8,-2,-11,-14,1,-5,3,1,4],[30,16,6,-7,-2,-6,-3,-5,-14,-5,-4,-6,-7,-4]],["Bournemouth Hengistbury West",50.717,-1.771,174,[30,29,15,-2,0,1,9,6,0,-7,2,7,4,4],[31,29,7,-3,1,3,3,-4,-6,-9,-3,-10,5,-9]],["Bournemouth Manor Steps",50.72,-1.832,141,[25,4,-3,-12,-5,-7,-3,-3,-9,-23,-14,-11,-18,-15],[26,14,8,-6,-3,-16,1,-3,-1,-2,-8,-6,-4,-2]],["Bournemouth Pier",50.715,-1.876,268,[6,0,5,2,1,-7,-6,-11,-5,-8,-8,-14,-5,9],[11,-2,5,-5,0,2,-11,-16,-9,-13,-9,-3,-7,1]],["Bournemouth Southbourne",50.719,-1.792,175,[30,21,11,0,6,-5,5,1,-15,-10,-10,-2,-4,-2],[33,24,3,-2,1,3,2,-2,-10,-12,3,3,-3,-5]],["Bovisand",50.336,-4.12,263,[29,10,16,11,4,1,2,4,2,14,3,8,8,5],[27,9,8,7,6,6,3,1,3,18,3,9,6,3]],["Bowleaze Cove",50.636,-2.422,280,[27,16,8,8,-4,-6,-4,7,2,-2,1,-13,-14,-4],[28,17,9,6,-6,-1,0,7,4,-10,6,0,-1,-1]],["Bracklesham Bay",50.761,-0.861,131,[-3,17,3,3,1,9,2,-4,-6,-10,-10,-9,-13,-3],[9,-2,7,6,-2,-3,-1,3,-4,5,-11,-16,-8,-14]],["Breakwater Beach (Shoalstone)",50.4,-3.505,193,[6,3,-8,8,-1,0,1,0,13,0,3,8,-14,-4],[16,11,-4,-5,-5,0,-4,-1,8,1,6,-2,-10,-2]],["Brean",51.321,-3.012,281,[25,19,24,16,17,9,13,17,13,9,5,0,0,11],[30,21,24,22,14,5,11,11,16,9,3,-7,-2,7]],["Bridlington North Beach",54.087,-0.183,283,[18,12,12,-5,-4,1,-1,5,15,2,3,2,3,2],[23,12,11,-3,0,2,-6,3,9,2,1,-3,-1,8]],["Bridlington South Beach",54.077,-0.199,291,[21,0,-4,-4,6,-1,-2,5,10,6,0,-7,3,-4],[19,-1,-2,0,5,-5,-4,4,8,3,-6,-10,-6,1]],["Brightlingsea",51.806,1.011,231,[25,23,13,18,4,10,8,7,2,2,-7,-4,-6,1],[19,22,17,23,3,10,9,20,-2,10,-5,-5,-3,10]],["Brighton Central",50.82,-0.146,239,[-4,1,-5,-4,-3,-1,-10,-14,2,-5,-5,-7,-11,-5],[5,0,-3,-9,-15,-3,-18,-20,-5,-14,-13,-9,-6,-19]],["Brighton Kemptown",50.816,-0.122,262,[20,15,13,8,11,17,8,2,-6,2,2,-2,4,3],[23,15,18,13,10,17,7,7,2,7,7,3,4,4]],["Broadsands",50.406,-3.554,229,[-6,6,10,3,-3,0,4,2,-1,-2,-3,2,-5,3],[-2,2,-1,-3,-7,-2,4,5,5,4,2,11,-3,6]],["Broadstairs, Stone Bay",51.366,1.445,263,[7,4,15,-5,-3,7,2,-3,-11,-18,-2,-3,-13,-5],[7,-2,3,-5,5,6,5,-3,-4,-1,-9,-3,-4,-3]],["Broadstairs, Viking Bay",51.358,1.443,283,[8,14,12,10,7,14,0,4,11,8,2,-2,-6,-9],[13,13,20,11,11,15,-2,4,3,5,6,1,-5,-8]],["Budleigh Salterton",50.629,-3.318,285,[29,20,7,4,14,10,1,0,-1,5,5,13,4,7],[29,14,6,9,7,2,-4,-11,-1,-2,4,3,6,1]],["Caister Point",52.646,1.737,283,[13,23,4,12,10,-3,5,7,-8,0,-4,-4,-7,8],[5,8,-1,5,-6,1,7,10,2,8,0,-3,-8,0]],["Calshot",50.809,-1.318,212,[21,11,24,-5,7,5,-7,3,-1,11,7,8,10,6],[15,5,12,-11,2,-2,-23,-1,-10,7,5,9,15,1]],["Camber",50.933,0.796,282,[26,24,15,6,13,5,10,2,2,6,9,3,12,3],[21,27,18,4,11,9,11,6,-2,0,6,0,7,-1]],["Carbis Bay",50.199,-5.465,187,[10,1,4,2,14,-2,9,1,-2,-5,3,9,8,0],[28,9,17,4,10,6,2,-5,-5,3,-3,-1,6,-4]],["Cawsand",50.331,-4.201,249,[20,11,4,2,6,9,9,-3,-2,5,9,17,11,10],[12,5,0,5,-1,-4,-1,-1,-1,-6,4,18,8,11]],["Cayton Bay",54.245,-0.363,172,[13,-3,2,5,9,12,0,1,-1,15,-1,7,5,-4],[-8,16,2,-3,0,-10,-16,-4,-12,6,-13,-2,2,-10]],["Challaborough",50.288,-3.898,262,[26,22,13,14,22,15,2,1,13,13,3,4,5,5],[26,13,5,8,14,10,3,-3,-1,5,-1,2,4,3]],["Chapel Porth",50.3,-5.235,160,[6,0,8,8,6,2,1,8,1,1,-4,-6,11,11],[8,14,4,9,4,8,11,-1,-7,2,4,6,5,3]],["Chapel St Leonards",53.224,0.34,224,[26,21,17,-3,5,5,13,7,2,12,-1,9,9,-2],[26,24,19,4,7,10,-4,0,-2,1,3,1,8,3]],["Charlestown",50.331,-4.755,179,[10,12,12,7,1,-4,18,11,-2,3,5,-4,-2,7],[18,0,10,8,0,2,20,5,-1,10,20,14,8,9]],["Charmouth West",50.734,-2.905,272,[35,23,31,17,15,22,2,5,7,17,14,-4,7,3],[41,30,23,11,6,17,0,-1,5,14,10,-1,9,-1]],["Christchurch Avon Beach",50.729,-1.734,233,[30,19,5,17,19,12,23,18,16,20,14,5,7,18],[23,18,-6,1,2,8,10,10,14,14,9,2,8,14]],["Christchurch Bay",50.734,-1.663,173,[38,27,20,10,23,10,9,7,3,8,-16,8,2,-5],[34,19,18,5,17,19,12,6,-4,1,-4,0,2,0]],["Christchurch Friar`s Cliff",50.732,-1.729,234,[31,18,13,19,20,6,16,15,12,12,14,10,0,2],[36,22,4,0,6,0,12,15,9,6,4,-5,-2,1]],["Christchurch Highcliffe Castle",50.736,-1.714,231,[38,24,7,12,13,3,3,5,-2,2,-4,0,-4,3],[37,10,3,3,13,6,9,1,-4,-3,4,12,-4,-3]],["Christchurch Mudeford Sandbank East",50.719,-1.742,234,[22,23,14,1,1,3,10,-2,1,0,-7,1,-2,7],[26,33,8,-6,3,3,7,2,0,-9,-11,-12,-11,-3]],["Church Cove",50.039,-5.268,186,[32,33,19,8,16,28,11,5,15,3,11,6,1,12],[26,24,16,2,8,26,12,15,11,3,6,14,-9,6]],["Church Ope Cove",50.538,-2.428,167,[23,12,0,7,16,0,-1,-1,-7,-9,-9,-9,-1,-4],[3,10,-3,3,4,-14,-9,-3,-1,-5,4,-2,-7,-14]],["Clacton",51.793,1.171,255,[37,33,17,8,7,5,9,11,-6,0,-7,3,3,1],[26,24,18,19,6,5,10,6,-8,1,-11,-6,2,-5]],["Clacton Beach Martello Tower",51.78,1.14,281,[19,15,13,1,1,7,-3,2,3,-2,1,6,-2,-11],[21,16,14,7,6,7,-4,2,-10,-11,-1,-6,-6,-10]],["Cleethorpes",53.557,-0.022,291,[18,23,16,6,7,2,-3,10,11,-3,-4,-5,-6,-3],[8,15,11,1,4,-1,-3,4,7,-1,-3,0,-3,-1]],["Clevedon Beach",51.442,-2.861,283,[36,33,30,17,17,16,22,16,1,5,13,4,4,-4],[35,28,25,9,-3,1,15,17,3,5,6,-7,-5,-4]],["Cleveleys",53.881,-3.048,284,[24,22,15,10,14,7,15,21,12,8,8,13,4,9],[31,23,18,16,10,4,11,23,17,9,7,10,5,7]],["Colwick Country Park (West Lake)",52.945,-1.098,249,[-1,5,6,-7,-13,6,-1,-3,-10,-2,-6,-6,-13,5],[-3,4,4,0,-3,1,2,1,1,-1,8,0,-9,5]],["Combe Martin",51.207,-4.038,100,[57,57,26,4,1,10,9,4,26,10,-2,7,3,11],[52,45,27,6,1,14,1,-4,20,7,-4,14,1,14]],["Constantine Bay",50.533,-5.023,182,[11,11,14,10,1,7,13,11,11,14,9,-10,10,2],[19,6,8,5,-1,-4,-5,-14,-19,-9,16,0,-10,-5]],["Cotswold Country Park and Beach",51.661,-1.961,259,[2,-11,-11,-3,-14,-2,-7,-2,-4,-2,-8,-6,-8,-11],[4,-4,-7,-3,-5,-4,-4,-4,5,0,-4,-3,-2,0]],["Coverack",50.024,-5.097,260,[24,17,11,-4,2,13,13,9,-3,3,-1,11,-3,-1],[26,18,13,1,1,9,1,-6,3,4,4,10,1,1]],["Cowes",50.768,-1.309,266,[21,6,2,6,9,2,13,6,9,15,8,-5,-2,-3],[24,16,9,11,18,5,8,2,16,9,-1,-7,-12,-16]],["Crackington Haven",50.742,-4.634,273,[32,23,19,13,11,9,13,4,-5,6,-4,-6,5,0],[43,20,12,14,9,9,16,8,-9,2,-5,-9,5,-3]],["Crantock",50.407,-5.119,283,[23,21,12,8,18,8,-9,-5,3,13,7,6,-2,7],[22,16,8,7,15,13,-4,-4,8,13,7,3,1,8]],["Crimdon",54.728,-1.249,289,[37,24,13,9,15,6,11,7,5,2,12,-4,8,5],[33,18,13,5,13,3,3,2,-3,2,13,-9,-6,-3]],["Crinnis Beach",50.336,-4.734,103,[18,-4,7,7,-8,-5,-8,-8,1,-2,19,-2,-4,-2],[15,5,8,10,5,-15,-5,0,5,-3,9,6,0,2]],["Cromer",52.933,1.302,275,[22,23,4,3,2,0,9,1,0,-4,-4,4,5,-2],[23,10,5,7,6,18,12,4,6,-2,-10,4,6,1]],["Crooklets",50.836,-4.554,280,[44,36,21,17,12,13,19,12,12,9,8,-9,0,-7],[42,32,16,17,11,3,16,6,4,9,-1,-3,-1,-6]],["Croyde Bay",51.132,-4.239,100,[29,13,17,9,22,21,16,25,13,32,5,2,25,15],[13,-6,14,4,7,1,6,-6,9,17,6,-9,9,12]],["Danes Dyke, Flamborough",54.104,-0.142,251,[17,14,7,-11,-1,6,4,1,-7,-8,-3,-11,-17,-7],[24,9,-2,-6,-1,4,11,5,3,-4,1,-6,-16,-7]],["Dartmouth Castle Cove",50.342,-3.565,238,[24,17,25,28,13,6,14,8,4,-2,7,0,1,-1],[26,21,10,14,3,3,9,8,11,-3,4,0,-5,4]],["Dawlish Coryton Cove",50.575,-3.469,196,[29,12,2,2,5,3,14,5,9,4,18,11,3,0],[27,12,5,-10,4,8,2,15,-2,6,8,5,9,16]],["Dawlish Town",50.581,-3.464,221,[30,13,16,5,14,9,14,6,-5,4,9,9,6,1],[25,12,12,2,11,5,7,0,-4,2,0,2,3,4]],["Dawlish Warren",50.6,-3.439,138,[27,21,-1,5,13,16,16,8,-1,-2,0,-6,-10,5],[37,22,5,12,23,17,14,9,-1,9,1,-13,-5,2]],["Daymer Bay",50.561,-4.926,265,[31,28,26,23,13,6,11,11,12,10,8,-4,4,-2],[27,24,20,15,3,7,3,-3,7,2,2,-6,0,-6]],["Deal Castle",51.225,1.405,263,[20,2,4,3,4,14,7,3,-1,4,8,2,-8,-2],[17,1,11,5,1,1,-4,1,-6,-2,5,-9,1,0]],["Dovercourt",51.929,1.274,143,[7,-7,-12,-12,-14,8,-1,-1,-16,-4,-8,-11,-16,-4],[11,0,2,4,2,1,3,-1,-12,11,-5,-4,-2,-12]],["Downderry",50.361,-4.371,211,[36,22,10,18,8,-7,11,1,-2,2,3,-1,-3,-5],[33,9,8,19,5,3,17,2,4,4,3,-10,-5,-2]],["Druridge Bay North",55.291,-1.569,263,[13,3,6,7,-5,15,6,2,9,0,3,-3,-5,19],[14,13,10,4,0,24,19,9,10,7,-3,-3,-4,7]],["Druridge Bay South",55.24,-1.544,179,[-9,-2,-1,4,-10,8,5,-5,0,-11,6,6,2,10],[-10,-7,-12,-5,-1,-7,-8,-13,-8,-3,-2,2,-5,7]],["Dunster Beach",51.192,-3.427,289,[20,13,10,6,8,5,4,8,5,4,0,-2,0,-6],[18,10,-2,1,1,0,5,-2,-1,2,-4,-9,-10,-7]],["Duporth",50.327,-4.762,100,[-2,-8,3,-7,1,-7,17,0,2,2,9,13,-13,-13],[1,-15,-6,-7,8,6,11,-10,8,-7,17,-1,-3,-19]],["Durdle Door East",50.622,-2.274,164,[22,-9,6,7,1,-10,-15,0,-5,0,7,-9,1,7],[14,7,0,5,0,-12,-17,-6,-16,-20,-9,3,-12,-15]],["Durdle Door West",50.622,-2.277,166,[1,-12,2,-3,-5,-2,-6,-6,-5,3,0,-11,4,6],[15,6,7,8,2,-7,-3,0,-4,-6,-14,1,-3,1]],["Dymchurch",51.025,0.997,283,[12,17,4,8,1,14,5,4,3,-1,2,-1,6,7],[19,17,8,11,5,13,6,7,3,-2,8,2,3,7]],["East Looe",50.353,-4.451,245,[17,-2,-6,-12,-8,-6,-5,0,-6,2,10,-3,3,-5],[15,-6,-5,-13,-23,-11,-8,0,-8,-3,3,-2,6,-11]],["East Runton",52.937,1.276,189,[13,7,2,10,-9,-4,2,-2,-11,-1,-10,-8,-2,-4],[17,12,-3,4,-9,-7,5,-4,-6,-4,-21,-15,-1,-5]],["Eastbourne",50.762,0.288,283,[24,7,-3,2,3,-3,-7,3,-1,5,-2,-5,-15,-1],[24,3,3,6,8,-2,-8,-8,-1,0,-8,1,-10,0]],["Eastney",50.785,-1.045,230,[24,2,6,-1,-2,2,4,-5,-6,-4,-6,3,-6,-3],[22,11,15,4,-3,13,-4,0,-6,-2,-6,-7,-1,2]],["Exmouth",50.611,-3.402,283,[26,21,18,15,21,9,-1,3,-1,2,2,7,0,9],[35,21,14,18,16,7,-10,-5,-1,3,2,2,1,0]],["Eypemouth",50.716,-2.785,168,[36,24,22,11,-3,7,11,-13,-5,8,-2,-7,0,3],[30,29,31,7,-5,8,3,-7,1,5,-5,-4,5,2]],["Felixstowe North",51.96,1.355,220,[23,14,10,1,-3,5,0,5,4,-2,-18,-2,-4,-7],[29,23,16,0,-3,12,6,5,1,-6,-24,-3,-3,-11]],["Felixstowe South",51.954,1.342,191,[4,-11,-11,-9,-7,-1,0,-3,-4,-11,-22,-8,-7,-5],[9,-8,1,-8,3,8,-3,10,3,-4,-13,-4,-7,-8]],["Felpham",50.786,-0.653,283,[29,17,24,6,2,0,-1,-10,-13,6,-6,-3,-3,-7],[37,24,21,11,7,-3,-1,-6,-12,4,-2,-2,-2,-4]],["Filey",54.208,-0.284,280,[28,9,14,5,6,9,7,5,11,5,7,10,-2,3],[31,10,10,-7,-2,3,0,3,0,-3,6,4,0,3]],["Fistral North",50.418,-5.099,192,[12,11,9,1,-4,-4,10,0,2,11,13,3,2,4],[-1,3,-3,0,0,-3,4,-6,-3,-9,-1,-7,-10,-10]],["Fistral South",50.414,-5.102,155,[3,6,8,12,4,4,0,-7,18,-8,-5,-13,-14,1],[6,2,15,-7,-7,1,-1,-15,7,-13,-19,-18,-17,-9]],["Flamborough South Landing",54.104,-0.118,272,[31,15,2,-7,-7,2,-4,4,9,3,-2,-7,-13,8],[29,12,1,-1,2,13,-4,5,3,6,-3,-8,-10,12]],["Fleetwood",53.927,-3.02,289,[38,28,28,26,9,18,14,7,11,8,15,15,7,18],[38,29,23,20,1,11,0,-1,2,7,-1,0,2,7]],["Folkestone",51.082,1.191,280,[24,20,7,-3,4,12,17,7,-6,-6,-5,-9,-7,-16],[23,18,9,0,-2,11,12,0,-5,-7,-6,-2,-2,-13]],["Formby",53.548,-3.106,259,[9,13,-5,4,9,14,8,4,13,-4,10,5,8,8],[1,6,-8,2,5,3,9,3,10,0,-3,-3,7,5]],["Fraisthorpe",54.049,-0.214,284,[15,8,-2,-2,6,10,6,1,7,3,3,-3,-8,4],[13,-2,0,-3,5,6,3,1,5,-2,5,0,-6,-2]],["Frensham Great Pond",51.157,-0.792,263,[2,7,8,-6,-10,-13,-12,-1,6,-1,9,-9,-3,-1],[-2,6,3,-7,-3,-15,-10,-3,0,5,9,-3,0,-3]],["Frinton",51.828,1.248,162,[26,16,6,10,1,26,9,7,-6,1,-5,5,-7,-7],[27,18,10,16,15,32,17,14,-15,-4,-7,3,5,-4]],["Godrevy Towans",50.233,-5.392,133,[15,22,1,10,-3,16,5,-11,-10,-8,-10,13,14,10],[26,22,7,10,2,0,7,-8,-15,-15,-18,2,0,-2]],["Goodrington",50.424,-3.559,285,[10,5,-6,-6,1,1,2,-9,7,-9,6,1,0,-1],[5,6,-7,-9,0,1,-7,-12,8,1,8,-5,-1,-11]],["Gorleston Beach",52.57,1.733,179,[34,20,12,0,-1,8,23,13,11,-2,-3,-4,-2,-1],[34,12,1,2,-5,-7,11,1,2,-5,-13,-5,0,-5]],["Gorran Haven Little Perhaver",50.241,-4.788,278,[18,-4,6,3,-11,1,-3,4,6,4,4,6,8,-1],[21,6,6,3,-5,1,5,6,4,-3,-3,-2,2,-4]],["Great Western",50.416,-5.077,263,[29,6,6,1,10,5,8,6,3,10,11,0,-4,-2],[15,5,11,4,-1,-4,1,-7,-2,0,-5,-10,5,-4]],["Great Yarmouth North",52.632,1.743,263,[23,6,-3,7,-7,5,-3,4,5,6,-3,1,-2,2],[19,15,1,6,-5,3,4,1,-5,-1,-11,-7,-8,7]],["Great Yarmouth Pier",52.605,1.74,263,[22,16,1,7,-1,9,5,10,13,2,-17,-6,-12,-2],[15,17,1,2,-13,3,7,10,2,1,-17,-8,-5,-2]],["Great Yarmouth South",52.596,1.739,262,[25,21,8,5,-6,4,0,10,12,-5,-15,-2,-3,1],[25,21,-3,3,-14,3,7,6,3,3,-13,-11,-7,1]],["Gurnard",50.761,-1.325,276,[33,15,17,14,7,-3,8,5,9,16,10,6,1,3],[34,12,11,12,8,-3,6,3,9,-1,3,-2,3,-1]],["Gwithian Towans",50.228,-5.392,269,[14,7,4,-2,2,4,-5,5,-7,2,-4,6,8,1],[25,12,-2,3,6,12,2,8,-4,9,10,0,10,-4]],["Gwynver",50.089,-5.689,127,[3,-8,-8,-8,-11,-10,-12,-12,-11,-12,-12,-12,2,2],[7,-2,-2,-4,-7,-10,-12,-12,-11,-12,-12,-12,-11,-13]],["Gyllyngvase",50.145,-5.067,192,[13,8,17,11,-3,7,10,4,5,-1,-3,7,-3,2],[11,2,1,-6,-6,14,19,1,-2,-2,-6,2,-8,-2]],["Hampstead Heath (Ladies Pond)",51.567,-0.16,264,[35,19,16,15,5,9,2,-4,2,1,-5,-14,-9,5],[34,21,22,20,1,11,0,-12,1,-2,-9,-7,-2,4]],["Hampstead Heath (Mens Pond)",51.563,-0.157,254,[13,8,8,8,1,6,4,-3,8,1,-1,-5,3,1],[18,5,6,18,1,-1,3,-5,4,-8,4,5,-1,-3]],["Hampstead Heath (Mixed Pond)",51.561,-0.166,254,[24,12,16,14,-3,3,4,-4,7,9,-4,-4,-1,0],[24,15,11,18,-3,7,6,-12,2,-3,-4,-10,-1,3]],["Harlyn Bay",50.54,-4.997,278,[20,14,3,0,0,4,-7,-1,1,-1,2,-1,-6,5],[7,5,0,1,-5,4,4,-2,2,0,5,0,2,8]],["Hartland Quay",50.996,-4.534,175,[27,26,8,11,20,13,9,8,12,14,9,-1,-9,4],[22,19,0,-10,1,-6,6,-4,-5,0,2,-17,-3,-5]],["Hastings Pelham Beach",50.854,0.586,284,[29,14,3,16,16,7,-1,-10,-8,1,-4,-2,-7,-3],[31,9,3,14,12,7,-4,-7,-6,4,-7,-4,-9,-4]],["Haverigg",54.189,-3.289,290,[34,25,24,13,17,9,13,12,19,10,13,20,10,10],[40,18,19,9,11,8,8,1,9,4,5,8,1,9]],["Hayle Towans",50.205,-5.417,179,[14,12,17,9,14,-5,2,3,3,17,5,13,11,-1],[20,2,9,9,12,-13,1,-4,-4,14,-3,9,8,-4]],["Hayling Beachlands Central",50.784,-0.989,200,[21,7,3,-4,-1,10,10,-19,-6,-3,-5,-5,6,-3],[8,7,3,-5,-4,12,3,-8,-6,-6,-7,-13,3,2]],["Hayling Beachlands West",50.784,-1.001,200,[25,22,13,0,1,11,8,-14,-5,0,-4,2,7,-3],[7,4,13,-9,-15,0,-3,-10,-1,-4,-6,-7,-1,-3]],["Hayling Eastoke",50.781,-0.967,200,[19,12,-2,-1,3,9,14,-3,6,-4,-7,-1,6,-6],[18,12,10,10,0,6,5,-7,-4,-9,-6,-9,-1,-11]],["Heacham",52.909,0.472,285,[16,12,19,3,7,0,-1,7,2,-3,-6,3,10,0],[14,3,4,-9,-1,-2,-3,10,-6,-11,-5,-10,-3,0]],["Hemsby",52.695,1.71,193,[4,3,-5,10,-2,6,1,2,-10,5,-11,-12,-12,-5],[7,1,-3,1,-6,-1,8,1,-9,6,-6,-6,-12,-3]],["Henleaze Lake",51.495,-2.606,240,[21,19,24,5,8,9,0,1,-8,-5,6,-4,2,-6],[25,21,27,10,16,-4,3,3,-7,-3,3,-4,4,-2]],["Herne Bay",51.374,1.14,288,[27,15,17,15,3,3,5,14,11,9,14,2,3,1],[33,18,17,11,10,8,-6,-3,3,-5,-2,-1,4,11]],["Herne Bay Central",51.372,1.119,283,[21,1,3,9,-8,5,-6,2,1,-6,3,1,-8,1],[29,2,5,9,3,11,0,-6,4,-3,-2,-2,-10,0]],["Highcliffe",50.737,-1.698,223,[36,22,25,11,20,16,12,9,9,13,7,11,4,0],[36,24,21,9,12,4,4,-1,-6,5,-5,1,-4,-1]],["Hillhead",50.813,-1.225,277,[46,22,23,14,10,10,4,-1,-9,2,-5,-5,-1,-7],[37,20,17,4,0,4,3,-4,-6,8,-11,-7,-2,6]],["Hive",50.696,-2.723,168,[35,29,12,12,-2,3,4,-4,3,8,-1,4,3,-5],[28,27,16,19,5,15,10,-1,2,10,-5,6,2,-4]],["Holland",51.813,1.226,222,[28,30,22,13,-1,11,10,7,-2,3,-1,-1,0,-9],[32,28,24,11,-4,13,10,4,-9,-4,-2,-8,-3,0]],["Holywell Bay",50.392,-5.146,272,[17,20,8,15,14,10,6,6,12,3,4,-3,9,4],[16,14,4,14,14,5,6,2,0,-6,-8,-6,5,8]],["Hope Cove",50.243,-3.859,268,[43,18,16,5,-1,10,1,3,4,4,-1,2,2,2],[38,6,16,4,4,10,2,-7,-10,9,11,-5,2,4]],["Hornsea",53.914,-0.16,282,[20,6,5,-2,5,13,4,-1,13,-4,1,-11,1,-3],[16,12,10,7,8,9,-2,7,11,9,4,-5,4,-1]],["Hove",50.823,-0.167,243,[11,7,12,3,7,3,-6,-4,5,-7,-7,2,-7,-7],[14,-4,-1,-7,-9,-1,-8,-13,0,-18,-18,-11,-8,-8]],["Humberston Fitties",53.535,0.008,288,[22,27,24,7,18,-2,-4,4,7,-3,2,4,0,2],[19,23,19,13,12,7,-3,8,6,-5,0,2,1,-1]],["Hunstanton (Old Hunstanton)",52.954,0.496,278,[18,21,11,3,9,8,4,0,-5,-5,-2,4,5,-5],[14,15,5,-9,-1,-3,-1,0,2,-2,-5,3,2,5]],["Hunstanton Main Beach",52.937,0.484,283,[20,13,13,1,7,8,10,4,-6,-7,-4,-3,-2,-8],[26,17,9,-2,6,6,5,3,6,1,2,4,1,0]],["Huttoft and Marsh Yard",53.273,0.318,180,[12,29,9,-11,0,8,-3,-2,2,-1,0,7,5,4],[19,19,20,7,-4,16,17,6,0,7,2,9,8,-3]],["Hythe",51.065,1.081,256,[8,10,1,4,1,2,-6,-6,-9,-4,-9,-3,8,4],[9,19,8,4,6,4,-1,13,-4,-4,-6,-8,3,3]],["Ilfracombe Hele",51.211,-4.097,281,[27,17,5,-1,9,17,13,11,4,8,2,-3,-5,-3],[42,25,11,11,13,20,15,9,5,-3,1,-1,-1,0]],["Ilfracombe Tunnels Beach",51.21,-4.127,235,[22,11,0,1,6,3,-1,1,7,-8,-3,-7,2,5],[31,12,-2,2,2,10,4,-9,2,-5,2,4,4,8]],["Ingoldmells",53.194,0.354,207,[28,26,22,0,4,10,-6,4,0,-4,-8,4,-10,-5],[28,23,6,2,3,-3,6,8,-3,0,-6,-3,-11,-12]],["Jaywick",51.773,1.113,272,[18,16,6,10,5,14,3,3,-9,-11,-4,0,-2,1],[17,11,7,11,16,23,14,12,0,-3,-5,4,4,3]],["Joss Bay, Broadstairs",51.379,1.446,272,[12,-3,0,-3,-3,6,-2,-3,-9,0,2,0,-8,0],[15,6,7,1,1,14,6,4,-1,6,0,1,-3,0]],["Kennack Sands",50.005,-5.164,188,[31,16,14,9,5,19,10,11,11,2,-1,12,0,2],[24,23,18,8,11,21,11,17,9,6,10,15,6,8]],["Kimmeridge Bay",50.611,-2.131,171,[21,23,11,1,17,11,7,4,-2,10,14,-10,8,18],[32,18,-6,2,16,13,5,7,7,18,3,-6,10,7]],["Kingsand",50.334,-4.199,264,[37,19,15,1,10,16,2,-5,2,3,10,13,17,8],[18,11,4,2,9,5,0,-4,0,-4,0,4,4,4]],["Lancing, Beach Green",50.82,-0.322,280,[33,27,25,16,12,6,-2,4,-1,3,1,-4,-2,-9],[33,23,10,1,7,2,1,-4,-1,-1,5,3,-2,-4]],["Lee-on-Solent",50.801,-1.204,210,[49,22,12,-6,7,-5,-6,-2,5,4,-10,-16,-7,-5],[42,26,8,-7,4,-10,-5,-3,0,-2,-8,-10,-8,3]],["Leigh Bell Wharf",51.539,0.653,221,[21,-1,-2,-18,-3,-3,-11,-4,3,8,2,-7,-1,-7],[10,10,1,0,-10,-2,-7,-12,1,7,-5,-6,2,-10]],["Lepe",50.784,-1.355,211,[23,6,20,6,5,3,-3,-9,-14,0,-8,-3,-10,-8],[31,14,21,6,6,3,-5,1,-6,-1,-6,6,5,-4]],["Leysdown",51.4,0.922,283,[21,10,13,12,-1,2,8,-1,-5,3,-6,3,0,5],[9,7,11,14,3,-1,10,3,-7,5,-2,1,-1,6]],["Littlehampton",50.802,-0.539,286,[32,24,11,23,19,14,5,7,-10,4,2,11,3,0],[28,20,4,19,9,10,4,11,-10,4,-6,4,3,1]],["Littlestone",50.977,0.967,281,[1,7,6,3,14,8,8,-5,-3,4,2,1,-4,0],[8,10,5,8,9,13,7,-3,-3,-5,-4,4,4,-1]],["Long Rock",50.128,-5.505,267,[43,25,14,8,5,6,4,7,3,0,-3,-1,-1,4],[44,19,9,7,4,0,-3,3,2,-3,-5,-5,1,2]],["Low Newton",55.513,-1.616,198,[8,7,7,14,10,19,13,13,-3,-5,-2,-1,1,8],[-2,7,3,4,6,17,13,0,-4,-15,2,0,-6,11]],["Lowestoft (North of Claremont Pier)",52.468,1.749,213,[30,16,6,8,-6,-1,11,2,1,-4,-7,-7,9,4],[26,21,8,5,-7,4,13,5,3,-6,-19,-4,-2,-2]],["Lowestoft (South of Claremont Pier)",52.464,1.745,218,[26,13,-1,-1,-7,-2,17,-11,-14,-5,-22,-10,-6,-4],[31,21,6,10,0,4,8,3,4,-5,-15,-2,-3,0]],["Lulworth Cove",50.619,-2.249,255,[25,14,10,3,1,-10,-9,-7,-7,-2,-3,-6,4,4],[19,1,-1,-9,-7,-15,-21,-11,-14,-13,-13,-15,-3,3]],["Lusty Glaze",50.422,-5.065,180,[7,7,4,13,19,12,-4,5,1,3,11,-12,-11,3],[10,9,-3,0,11,20,-4,4,-7,5,1,-5,-4,-7]],["Lyme Regis Church Cliff Beach",50.725,-2.93,140,[18,7,17,-1,12,8,-9,-6,6,-3,1,-1,-1,5],[9,3,4,-6,9,-10,-10,-9,-5,-7,5,1,-6,-3]],["Lyme Regis Front Beach",50.722,-2.938,282,[30,13,11,12,13,3,-3,0,2,8,8,3,3,5],[23,8,7,0,4,-2,-3,-5,3,0,5,2,-6,8]],["Lynmouth",51.232,-3.824,268,[36,14,7,7,8,-1,-2,-2,6,2,10,11,-1,4],[29,4,5,-8,-1,4,-2,1,-2,-5,-1,3,-9,-2]],["Mablethorpe Town",53.344,0.264,272,[20,16,9,9,10,0,0,-1,-10,1,2,-3,4,-15],[19,8,4,3,-2,-5,-6,8,2,10,8,2,1,7]],["Maenporth",50.125,-5.094,269,[5,4,15,5,-3,-1,-3,9,7,5,7,12,0,2],[14,0,6,-2,-8,-3,-2,6,6,2,4,9,-7,-2]],["Marazion",50.126,-5.481,272,[32,10,7,5,7,-5,-6,9,6,6,-3,6,3,-1],[32,10,6,3,-2,-3,-9,7,0,-2,-7,0,3,0]],["Margate Fulsam Rock",51.393,1.387,277,[16,5,7,-3,-6,5,-4,-10,-4,-4,6,2,6,-7],[20,10,12,3,-2,3,-9,-2,-1,4,3,1,11,-5]],["Margate The Bay",51.388,1.376,283,[1,-2,-9,4,4,-2,3,2,-5,1,4,1,-1,-9],[11,6,-3,10,1,3,8,3,5,9,12,17,15,2]],["Marsden",54.978,-1.377,277,[26,6,11,5,6,13,8,7,8,17,1,0,-3,-12],[21,3,4,4,-2,2,3,9,17,17,7,-1,2,-5]],["Marske Sands",54.6,-1.017,269,[37,13,10,8,5,12,-2,12,5,-7,0,-2,2,3],[39,9,3,12,9,8,-3,2,2,0,0,1,6,3]],["Mawgan Porth",50.467,-5.033,278,[24,12,9,8,3,1,-4,-12,-10,0,-12,-11,-11,6],[27,10,5,3,-6,-3,-9,-13,-7,-4,-10,-10,-11,-3]],["Meols",53.407,-3.16,279,[20,14,4,-1,0,-1,-2,12,10,8,-5,-4,-5,-3],[30,14,2,-1,0,-5,-1,8,13,9,-5,-5,-5,-5]],["Mexico Towans",50.201,-5.424,132,[12,3,14,12,2,-1,13,1,12,-6,4,8,11,9],[16,15,17,11,19,10,17,-6,8,5,-3,6,15,16]],["Middleton-on-sea",50.79,-0.604,256,[28,20,23,11,17,1,1,3,2,-1,-8,4,-7,0],[27,16,25,15,11,8,5,4,-8,1,-5,5,-2,-13]],["Milford-on-sea",50.725,-1.611,130,[49,28,27,15,30,28,24,12,7,5,5,9,13,9],[44,26,25,11,22,13,3,-7,-7,-7,2,3,-2,-7]],["Mill Bay",50.23,-3.767,205,[29,13,12,10,7,2,-7,-3,3,2,10,-3,-9,-6],[22,1,1,2,-3,3,-6,0,1,7,20,-1,-5,-9]],["Millendreath",50.361,-4.436,238,[30,11,11,2,5,0,2,3,6,-1,1,-1,6,3],[19,8,9,-5,2,-3,3,-2,5,2,-3,-11,5,-2]],["Minehead Terminus",51.208,-3.467,282,[19,7,10,6,5,0,-2,0,-2,-2,2,-2,-10,-6],[25,11,15,9,7,6,4,6,4,-3,1,-5,-16,-11]],["Minnis Bay, Birchington",51.38,1.284,263,[6,1,11,9,-1,3,4,10,9,11,4,9,9,5],[11,15,12,8,-6,-2,-5,8,10,14,1,11,1,-3]],["Minster Leas",51.433,0.805,244,[22,1,-4,-1,-1,0,7,0,-5,-9,-15,-8,-9,-3],[21,4,-3,6,1,2,3,3,-4,-11,-12,-2,-1,3]],["Morecambe North",54.077,-2.861,290,[25,27,24,22,19,13,18,7,12,6,16,21,22,4],[29,21,16,18,18,13,13,8,3,0,8,7,10,-7]],["Morecambe South",54.073,-2.876,294,[29,29,31,25,25,9,16,13,12,6,13,14,14,6],[32,29,17,16,23,12,17,10,15,9,10,11,10,-3]],["Moreton",53.418,-3.119,276,[10,5,-4,4,-2,-2,3,8,9,5,-5,-6,-8,1],[17,4,-2,5,-10,1,8,6,4,3,1,6,2,1]],["Mothecombe",50.31,-3.953,281,[28,23,25,28,4,9,12,7,7,4,-6,-2,8,6],[32,22,15,22,7,11,8,9,0,0,4,4,6,1]],["Mother Ivey`s Bay",50.544,-5.015,184,[17,16,8,-1,5,13,17,2,-6,0,-12,1,-1,-1],[15,1,-4,-13,-10,-1,0,-4,-11,-2,-5,5,-5,4]],["Mundesley",52.877,1.442,216,[12,16,-1,4,2,8,12,13,11,6,2,10,0,2],[14,15,8,17,5,7,14,6,4,1,-4,1,3,-3]],["Ness Cove",50.536,-3.498,194,[26,27,9,8,4,0,-1,10,-3,2,7,-7,6,1],[7,6,5,4,4,1,-7,6,-7,-11,-10,-5,0,-8]],["Newbiggin North",55.184,-1.51,273,[22,14,15,12,3,18,15,8,3,3,-7,-6,-3,0],[8,10,6,3,2,11,7,-7,-5,3,-3,1,5,-3]],["Newbiggin South",55.179,-1.515,258,[25,11,15,12,0,7,8,10,-5,-2,-1,-4,5,11],[20,9,5,4,-5,-8,-3,4,8,-2,-6,-2,9,0]],["Norman`s Bay",50.823,0.387,223,[17,7,2,7,9,13,-15,-2,1,3,-3,-11,-9,3],[18,6,-3,11,8,14,-6,-1,5,9,0,0,2,2]],["Northcott Mouth",50.848,-4.557,146,[26,34,14,14,16,11,15,2,0,3,1,-5,2,-11],[18,18,1,7,9,5,-1,-5,6,1,0,-5,1,-1]],["Pagham",50.768,-0.736,281,[29,6,2,4,-3,-1,-1,-11,-9,-2,-7,-3,-2,-5],[25,3,3,2,7,0,8,-7,-8,-2,-9,2,3,-2]],["Par Sands",50.347,-4.693,205,[49,33,21,1,0,-2,18,10,9,12,16,3,11,2],[45,23,13,-5,-2,-2,13,3,10,10,18,9,7,4]],["Pendower",50.206,-4.948,188,[30,11,10,3,7,13,6,5,1,15,12,5,4,12],[27,8,4,-6,3,9,1,7,1,0,-5,8,1,9]],["Pentewan",50.288,-4.783,279,[15,5,-1,2,-9,4,-6,-7,-7,-2,1,-8,-10,-14],[19,6,-4,7,-2,7,2,-3,0,1,-1,-7,-14,-7]],["Penzance",50.115,-5.536,275,[35,6,5,-4,-6,-5,0,-2,-9,-2,14,4,-1,-10],[38,16,10,1,1,0,-4,6,-4,2,14,2,1,-6]],["Perranporth",50.349,-5.155,279,[18,5,17,9,10,14,6,7,8,7,4,9,3,5],[28,5,14,2,-2,7,8,9,11,-1,5,18,3,12]],["Perranporth Penhale Sands",50.359,-5.151,183,[11,13,4,13,0,1,3,7,0,-7,1,4,1,7],[-4,-7,-9,13,1,2,6,19,3,-6,-3,-2,10,-4]],["Perranuthnoe",50.112,-5.442,189,[21,-2,8,15,2,8,8,11,6,-1,4,9,12,9],[26,1,-2,-1,6,5,-3,-1,-4,-4,2,-8,-8,-1]],["Pevensey Bay",50.81,0.35,261,[4,-3,-7,-1,-1,2,-12,-4,-7,-12,-5,-7,-2,-4],[11,1,-6,18,8,13,-6,-5,-3,1,-2,-2,-6,-5]],["Plymouth Hoe East",50.364,-4.141,267,[43,30,20,21,19,13,7,12,7,18,3,9,1,-5],[50,31,5,19,10,9,3,9,-3,2,-7,7,9,-4]],["Plymouth Hoe West",50.364,-4.146,250,[25,18,7,14,10,11,4,4,-1,9,0,2,6,-3],[27,18,12,21,6,8,1,6,6,13,-2,10,5,-9]],["Poldhu Cove",50.034,-5.261,240,[21,33,20,9,18,15,13,18,14,5,6,5,-1,0],[37,21,11,11,12,16,10,10,6,17,9,5,-6,-8]],["Polkerris",50.338,-4.682,194,[45,23,15,15,-1,-2,3,13,12,4,15,6,8,3],[38,18,6,3,-4,-5,7,12,9,5,8,11,8,2]],["Polstreath",50.274,-4.784,186,[27,17,29,19,18,8,8,13,7,-4,-7,9,5,0],[24,7,15,9,1,-2,6,0,-3,-5,-9,10,5,8]],["Polurrian Cove",50.023,-5.256,186,[27,15,14,3,-2,10,9,11,5,7,6,20,0,6],[32,14,17,0,2,13,6,9,6,11,4,17,-1,1]],["Polzeath",50.575,-4.916,280,[33,24,21,14,14,10,6,7,11,9,8,0,8,5],[24,5,8,8,4,9,3,2,1,5,4,-2,5,-1]],["Poole Branksome Chine",50.706,-1.91,192,[11,-9,-11,1,-9,6,-5,-9,0,4,6,1,2,7],[15,-7,-4,-10,-24,-4,-12,-10,4,8,10,1,-1,0]],["Poole Canford Cliffs Chine",50.7,-1.921,174,[6,-8,-3,3,-2,-6,0,-3,2,10,11,-5,8,1],[2,-5,1,12,0,8,-1,-13,-15,-7,-7,-1,1,-6]],["Poole Harbour Lake",50.714,-2.025,267,[35,31,26,20,11,10,7,1,-6,-4,2,-5,-1,1],[35,30,15,8,2,9,3,0,-8,-10,-4,-7,-5,-8]],["Poole Harbour Rockley Sands",50.719,-2.04,252,[34,34,15,13,13,15,13,6,-12,-8,6,9,5,5],[32,26,17,20,10,18,15,7,5,-2,7,4,8,-1]],["Poole Sandbanks Peninsular",50.689,-1.937,174,[2,6,-4,0,9,-5,0,-3,-16,-1,1,-5,-9,7],[4,12,9,3,4,2,1,0,-4,1,-4,-7,4,16]],["Poole Shore Road Beach",50.695,-1.929,174,[-8,-6,3,18,15,4,-5,-7,-4,5,-3,-8,-1,12],[-1,-10,-7,13,-1,-10,-3,-9,-4,2,-7,-8,-5,13]],["Porlock Weir",51.219,-3.626,178,[12,-3,6,0,-4,0,3,-7,-14,-9,-6,-7,-5,-5],[7,8,-11,-2,0,-8,0,8,-11,-2,-12,-18,-2,11]],["Porth",50.425,-5.057,291,[29,13,12,13,-1,1,3,-1,8,10,-7,3,-8,3],[30,7,11,16,9,3,2,-4,2,5,-8,0,-5,-1]],["Porthallow",50.069,-5.079,264,[5,3,3,-2,-9,-1,-1,-3,-5,3,2,15,0,-6],[11,0,12,5,5,6,-3,2,-3,4,6,11,-6,-1]],["Porthcothan",50.509,-5.024,264,[24,20,6,8,11,8,5,-4,7,13,0,0,4,1],[27,21,12,15,6,5,-2,-3,7,10,-2,2,5,6]],["Porthcurnick",50.186,-4.973,258,[21,10,15,4,15,10,9,13,-5,-2,0,13,0,-1],[26,8,11,12,7,7,5,-1,-11,-5,-8,11,4,-10]],["Porthcurno",50.043,-5.65,181,[17,6,9,8,13,11,2,6,0,2,15,18,9,16],[23,2,-7,-13,-9,0,12,6,10,12,11,4,7,-1]],["Porthgwidden",50.217,-5.477,186,[3,0,2,0,4,1,-2,9,8,0,-7,1,11,5],[-1,-5,-7,-1,7,5,12,1,8,-1,0,-7,4,3]],["Porthkidney Sands",50.194,-5.439,194,[1,-3,6,9,8,2,7,6,7,14,12,9,8,8],[6,3,5,5,6,-2,-5,5,-2,3,10,13,-1,4]],["Porthleven Sands",50.081,-5.315,225,[32,9,10,7,5,7,13,7,9,2,10,1,-7,7],[13,-9,-3,-7,-9,-3,-3,-6,8,2,2,-4,1,8]],["Porthluney",50.237,-4.843,294,[39,21,20,4,6,19,10,10,6,6,2,10,3,-4],[43,27,20,4,2,18,8,12,4,5,4,9,3,-7]],["Porthmeor",50.215,-5.483,187,[2,1,11,2,2,8,-1,-6,-11,-8,6,6,-7,-13],[12,7,15,9,13,4,14,0,-6,-4,11,-5,-5,-8]],["Porthminster",50.209,-5.476,282,[14,7,10,5,11,-1,6,5,0,-2,1,5,5,-1],[15,10,4,4,3,4,-3,2,6,3,6,1,14,8]],["Porthoustock",50.056,-5.064,190,[3,-13,2,7,-6,1,-1,1,-6,6,3,7,-2,-2],[8,-11,8,-4,-1,1,5,3,0,12,1,5,-1,-3]],["Porthpean",50.324,-4.766,108,[7,-6,9,5,2,2,10,1,-5,-1,15,-3,-2,-3],[-16,-26,-18,-16,1,13,15,-9,-5,-4,-3,-3,-5,-11]],["Porthtowan",50.288,-5.242,170,[22,15,19,15,5,3,-1,0,5,-5,8,6,7,-7],[22,13,11,14,9,2,-5,-1,-1,2,7,-8,-4,-12]],["Portland Harbour Castle Cove",50.596,-2.46,171,[7,1,9,0,3,6,6,13,-8,-5,9,1,-6,-6],[12,8,1,0,2,7,-6,7,-3,-12,1,-13,-13,-2]],["Portland Harbour Sandsfoot Castle",50.594,-2.464,260,[26,18,5,14,9,7,-1,2,-8,-9,4,-7,-19,2],[38,31,11,13,7,5,0,9,-4,-5,5,-5,-16,-4]],["Portmellon",50.262,-4.786,279,[19,4,16,12,5,7,-8,-7,-2,4,-13,0,-4,-16],[22,10,9,8,1,10,-3,-7,-5,1,-10,11,4,-10]],["Portreath",50.261,-5.294,168,[19,13,0,4,8,-1,4,-18,2,7,5,0,1,5],[10,19,1,11,14,6,6,-8,6,3,13,12,2,7]],["Portwrinkle",50.361,-4.308,174,[29,0,-5,15,5,11,7,3,12,1,9,12,18,8],[21,10,2,-3,8,4,9,6,-5,-10,-5,4,12,2]],["Praa Sands East",50.099,-5.379,189,[20,1,-4,-5,-12,-6,-2,6,2,1,-3,3,4,13],[11,2,-2,-3,-4,-7,4,4,8,2,8,-4,3,12]],["Praa Sands West",50.103,-5.391,183,[30,6,5,3,-3,3,0,18,13,4,-6,3,3,10],[25,7,2,1,-9,7,3,11,9,0,4,-1,-2,11]],["Ramsgate Sands",51.332,1.425,249,[3,-6,2,-4,-16,-3,-11,-9,-12,-6,-5,-8,-6,0],[-1,-4,2,10,1,2,-4,0,0,0,-1,-3,7,-2]],["Ramsgate Western Undercliffe",51.327,1.406,284,[20,13,7,15,5,-3,-7,-7,10,-1,-6,-4,-2,-5],[22,13,8,10,-2,-1,-1,3,11,5,-5,-6,-1,-5]],["Readymoney Cove",50.33,-4.645,206,[17,-5,3,-3,-2,5,-3,-7,-1,-2,5,1,-3,-1],[27,-6,-2,3,0,13,2,5,8,7,8,12,10,-4]],["Redcar Coatham",54.622,-1.082,283,[16,12,11,16,14,10,1,11,11,16,5,3,-1,13],[18,5,5,9,5,9,-7,10,5,11,0,-9,-7,0]],["Redcar Granville",54.617,-1.052,281,[30,14,12,6,3,13,-5,5,12,7,4,-5,3,8],[30,15,13,12,12,19,-11,0,8,1,4,-1,-2,6]],["Redcar Lifeboat Station",54.62,-1.061,273,[26,10,5,9,4,6,-4,6,5,11,3,-1,0,7],[22,2,0,3,10,12,4,8,8,4,-4,-2,-1,1]],["Redcar Stray",54.606,-1.034,264,[28,4,6,15,17,20,5,14,5,-1,7,-6,7,8],[38,-1,6,8,9,9,-2,5,3,-1,0,-9,12,7]],["Reighton",54.169,-0.25,276,[19,8,13,1,-5,0,1,-6,5,11,5,8,-2,-1],[12,3,6,2,4,3,1,-13,3,5,4,6,7,6]],["Ringstead Bay",50.631,-2.351,192,[14,17,-2,6,-1,-2,10,10,0,-12,5,7,6,10],[17,5,-15,-3,3,8,10,10,3,-1,20,5,5,5]],["Robin Hoods Bay",54.43,-0.532,281,[26,11,3,2,6,-3,-2,-4,1,0,3,7,-9,-4],[26,3,2,7,-2,-11,-5,-3,-1,0,3,6,-1,-1]],["Roker - Sunderland",54.926,-1.365,281,[16,22,15,16,10,13,16,2,8,11,-3,8,5,7],[20,20,14,13,10,7,2,-4,8,13,5,1,3,6]],["Runswick Bay",54.532,-0.749,285,[13,2,6,-2,11,-4,1,-13,3,-7,2,9,-2,-12],[16,4,0,1,12,0,3,0,6,0,2,3,2,-8]],["Ryde",50.731,-1.15,279,[29,15,24,21,18,6,-1,10,-1,-1,0,-3,-4,0],[28,18,20,10,9,8,4,4,-9,-5,-3,-8,2,1]],["Salcombe North Sands",50.23,-3.781,278,[32,16,7,3,1,0,-5,9,0,1,5,-9,-6,-10],[40,7,8,5,-4,2,-1,4,-1,4,5,6,-2,4]],["Salcombe South Sands",50.226,-3.784,277,[21,6,5,-4,-8,-6,-6,-3,-10,-1,2,-12,-8,-7],[33,5,8,-4,-8,-1,-7,-4,-8,-3,-1,-11,-12,-5]],["Saltburn",54.587,-0.97,285,[19,13,14,16,13,6,-2,10,4,0,2,-5,11,2],[25,11,10,-1,10,11,-2,8,-2,1,9,-7,9,4]],["Saltdean",50.799,-0.042,166,[19,-1,10,6,2,7,-14,1,5,7,-5,-2,6,12],[9,-4,3,-19,-9,-5,2,-10,0,1,-11,9,5,3]],["Sandown",50.655,-1.151,279,[31,17,19,9,5,1,0,-1,-5,5,-3,-2,-1,-6],[30,14,19,12,3,-3,2,-2,-3,3,2,-2,5,-2]],["Sandsend",54.501,-0.667,288,[28,15,16,9,10,12,0,0,5,6,4,4,1,-4],[33,12,14,0,7,5,5,-7,0,1,2,-1,-7,-3]],["Sandwich Bay",51.283,1.38,263,[5,-2,-1,10,2,13,5,-13,-6,4,6,-1,-6,2],[10,-5,-4,4,2,11,6,-6,-3,7,13,-2,-4,5]],["Sandy Bay",50.61,-3.368,283,[22,17,11,13,11,3,-2,-9,-7,7,-2,-6,-2,-6],[26,16,7,19,14,6,0,-1,-4,-1,-4,-8,-1,-7]],["Sandymouth",50.861,-4.557,260,[23,40,27,14,14,8,10,3,5,9,7,4,-1,-1],[23,35,15,8,10,15,11,-5,9,3,2,3,6,-3]],["Scarborough North Bay",54.293,-0.407,281,[19,17,15,-4,1,10,3,-1,9,-2,6,8,-1,3],[12,12,3,-6,7,14,10,5,8,4,13,3,2,3]],["Scarborough South Bay",54.282,-0.395,292,[8,6,0,0,5,3,0,-3,3,7,4,6,-1,-1],[8,7,-1,-4,7,4,0,-6,4,-2,-3,-1,0,0]],["Sea Palling",52.791,1.604,199,[17,-6,-9,3,-2,-2,4,-8,-13,-4,-8,-6,-5,8],[19,8,-1,11,-5,-1,8,9,-12,-4,-13,-6,-5,4]],["Seabrook",51.071,1.122,265,[21,20,3,8,0,-8,-6,-4,-1,5,-6,4,8,10],[10,15,2,3,-10,-1,-3,-11,-8,-1,-11,-14,3,13]],["Seaburn - Sunderland",54.938,-1.366,285,[19,9,17,9,5,10,16,13,7,16,-5,7,14,14],[23,9,8,11,2,5,0,3,11,11,-9,6,5,17]],["Seaford",50.771,0.095,202,[18,11,5,12,18,9,-7,1,5,0,5,-7,2,12],[21,3,4,3,9,13,-8,-14,5,6,-11,-8,-2,2]],["Seagrove",50.716,-1.107,260,[29,25,20,16,-1,0,0,0,-10,-2,-4,-9,-3,0],[37,35,19,11,-4,-1,3,1,-9,-1,-3,-6,2,7]],["Seaham Beach",54.848,-1.338,287,[29,20,22,22,20,14,3,9,4,1,19,4,4,-2],[31,19,16,11,11,15,-1,5,8,2,17,4,6,-5]],["Seaham Hall Beach",54.85,-1.341,288,[31,27,23,21,18,14,5,10,4,2,11,4,-1,-5],[27,19,15,15,20,15,1,11,8,-1,13,9,5,-2]],["Seahouses North",55.59,-1.667,184,[-3,9,2,3,5,8,2,-4,6,-7,-3,7,-5,20],[8,13,-2,-2,4,0,12,-3,4,-1,6,1,-2,12]],["Seascale",54.395,-3.489,284,[35,43,29,25,19,7,8,3,2,5,10,12,10,1],[33,31,19,10,10,-2,5,-1,4,3,12,5,5,-1]],["Seaton (Cornwall)",50.364,-4.386,228,[38,23,9,10,-3,1,22,12,5,-3,0,-4,-2,0],[31,23,8,7,-6,-11,10,5,2,-4,3,2,1,-3]],["Seaton (Devon)",50.703,-3.071,122,[29,27,13,5,20,12,-10,2,-7,7,0,-1,11,8],[8,14,20,5,13,5,-14,3,0,3,0,-1,-2,11]],["Seaton Carew Centre",54.66,-1.181,282,[38,15,19,11,17,5,4,7,7,-4,9,-9,-1,3],[36,4,10,7,12,5,6,3,5,-3,10,-2,-3,5]],["Seaton Carew North",54.665,-1.186,291,[31,13,13,7,15,9,4,1,9,-5,5,-1,-1,5],[24,5,6,6,8,0,-4,-6,3,-1,4,-4,1,6]],["Seaton Carew North Gare",54.65,-1.165,232,[28,15,22,22,21,12,7,14,6,0,17,1,4,6],[21,14,11,6,9,1,-1,13,12,-6,11,-1,11,7]],["Seaton Sluice",55.087,-1.478,271,[18,22,4,2,0,7,5,1,2,-2,3,8,6,9],[7,15,7,0,-4,-10,-2,3,6,-2,-1,0,0,-1]],["Seatown",50.722,-2.825,191,[16,17,14,6,4,7,-4,-13,-2,9,0,3,7,13],[16,21,15,5,8,5,-3,-5,8,5,-5,-4,8,-5]],["Selsey",50.736,-0.77,178,[22,17,6,21,9,9,-4,6,-1,9,-8,-7,-5,9],[42,19,18,21,20,12,8,-5,15,1,-1,-3,0,-5]],["Sennen",50.079,-5.698,184,[31,2,2,3,2,1,-2,0,2,5,8,-3,-6,6],[19,6,9,14,11,-2,6,10,4,9,10,-4,-6,8]],["Shaldon",50.54,-3.502,220,[20,22,20,18,7,9,1,1,1,11,3,-3,4,2],[27,21,29,22,5,7,7,7,-5,2,1,1,8,4]],["Shanklin",50.627,-1.173,283,[32,19,11,6,3,-5,-2,2,2,-1,3,2,2,7],[36,25,16,10,10,-3,6,-2,-3,-4,7,8,3,1]],["Sharrow",50.348,-4.26,137,[13,6,-6,7,-4,4,6,-5,-16,-10,14,5,18,6],[4,-11,-14,3,-12,-3,10,0,0,-2,8,0,16,7]],["Sheerness",51.443,0.76,263,[13,3,-8,-3,-1,-7,4,1,10,-1,-13,-7,-10,1],[13,5,-8,-2,8,3,1,5,9,3,-10,-9,2,12]],["Shell Bay North",50.678,-1.949,172,[11,4,20,15,19,21,7,3,9,-8,3,-3,-20,-5],[-1,-3,0,3,4,13,-3,0,-6,-13,-7,3,-10,-11]],["Sheringham",52.946,1.209,265,[25,27,6,2,-16,2,8,-6,-1,0,1,9,-2,3],[16,11,-3,1,3,0,4,-2,1,-8,-12,-4,4,-4]],["Shoebury East",51.532,0.804,279,[20,14,13,-2,-4,-4,-10,-1,3,8,-4,-11,0,-3],[19,3,9,-3,-6,3,-11,-1,3,4,-2,-14,-7,4]],["Shoeburyness",51.523,0.774,279,[25,26,10,1,-4,6,3,6,7,3,-3,-2,-4,8],[30,17,10,-4,-6,2,0,-3,4,-4,-3,-13,-9,-10]],["Shoreham Beach",50.827,-0.271,224,[11,26,10,8,7,-3,3,-4,-8,-5,10,-4,1,-2],[1,11,7,4,8,0,-4,-2,-8,-7,-5,-11,-11,-5]],["Shorthorn Beach",50.338,-4.723,179,[34,22,9,6,0,-10,-4,-5,-8,-7,5,-7,-6,-2],[30,22,9,11,6,-3,3,-4,-10,-14,1,-8,-11,11]],["Sidmouth Town",50.676,-3.243,100,[16,18,6,5,16,8,15,-3,14,-1,-6,-1,-12,-2],[21,14,4,3,7,2,0,-16,-4,-8,-12,15,-3,16]],["Silecroft",54.219,-3.351,263,[28,27,12,18,13,7,9,4,8,-1,12,10,15,9],[19,11,2,2,-3,-5,5,-4,9,-1,1,-4,-1,0]],["Skegness",53.144,0.35,242,[-1,11,12,4,3,8,1,-6,2,10,-3,0,-1,8],[8,4,6,0,-8,-10,-5,-1,-3,3,-9,-3,3,-3]],["Skipsea",53.962,-0.19,229,[26,-1,-4,4,4,2,-1,10,9,-3,-2,-3,6,10],[20,1,-9,1,11,5,-3,11,3,3,5,-5,1,10]],["Slapton Sands Monument",50.286,-3.645,182,[22,-5,12,9,12,1,11,16,-8,-4,9,10,0,-1],[14,-1,1,3,-4,-9,4,20,-1,-2,-4,6,-10,-2]],["Slapton Sands Torcross",50.266,-3.652,182,[18,-1,1,12,13,5,0,18,-1,5,5,-2,-7,-5],[16,-8,9,19,3,-7,-3,5,-3,0,4,-6,-11,2]],["South Shields",55,-1.409,282,[19,16,1,15,3,7,13,0,-5,3,-7,7,0,4],[12,12,2,4,0,-11,10,7,7,1,-4,-9,-6,-2]],["Southend Chalkwell",51.537,0.673,218,[28,24,26,4,8,4,-3,2,0,2,-5,-11,1,-1],[34,30,28,0,8,-2,-1,1,-1,-4,1,-11,-2,1]],["Southend Jubilee",51.528,0.723,285,[33,24,18,-3,0,15,6,7,1,10,5,-7,-2,1],[34,23,16,-4,-2,8,-4,10,-4,4,0,-14,-6,-1]],["Southend Thorpe Bay",51.529,0.754,282,[26,28,28,3,2,13,5,2,3,6,4,-2,-7,-4],[27,13,10,-10,-5,5,5,-4,-3,5,-6,-11,-5,3]],["Southend Three Shells",51.533,0.712,273,[26,17,19,9,1,10,4,2,1,13,2,-6,1,-1],[26,15,14,6,11,8,6,6,12,10,3,-11,-4,-2]],["Southend Westcliff Bay",51.535,0.687,246,[28,13,13,7,3,9,4,9,3,-2,1,-6,-10,0],[29,15,8,-5,1,11,10,2,8,5,2,-7,-5,-3]],["Southport",53.653,-3.027,293,[23,9,11,6,6,8,3,14,13,-3,0,9,11,11],[18,4,6,-2,6,6,4,16,13,-2,-1,3,5,2]],["Southsea East",50.779,-1.079,280,[10,13,14,5,4,-6,-1,-8,-5,-4,-6,-18,-6,5],[8,7,13,3,4,-8,-3,-8,-7,-2,-1,-13,0,11]],["Southwick",50.829,-0.236,210,[11,13,9,7,16,17,11,-4,9,0,2,1,0,-11],[19,13,11,2,9,18,7,-9,3,0,3,1,-4,-2]],["Southwold The Denes",52.319,1.679,198,[19,7,0,-1,3,-7,-9,-1,9,-1,-1,4,4,-4],[25,15,9,4,10,-2,-6,0,11,-3,-6,2,-2,-6]],["Southwold The Pier",52.331,1.687,191,[13,17,4,5,-3,-2,0,2,7,-1,-5,-10,-6,-12],[21,24,14,8,0,-3,0,5,5,-3,-8,-12,-11,-12]],["Spittal",55.757,-1.989,285,[16,23,12,13,10,20,11,12,9,8,8,7,15,8],[21,24,13,16,11,15,9,10,6,5,12,8,7,6]],["St Annes",53.749,-3.04,295,[25,25,23,18,15,15,13,8,13,13,16,13,9,22],[15,19,10,6,4,6,1,5,7,8,1,1,3,10]],["St Annes North",53.76,-3.051,294,[30,29,29,22,19,16,14,7,13,12,18,22,17,20],[28,24,17,9,5,1,-1,3,5,7,3,12,11,13]],["St Bees",54.49,-3.609,274,[29,28,10,9,1,1,5,5,0,-2,15,10,8,16],[21,9,9,11,-2,-4,1,2,-1,-6,9,7,6,14]],["St Helens",50.699,-1.099,265,[13,5,9,13,15,6,9,-1,-2,-13,-2,5,1,0],[16,8,10,17,12,0,1,-1,-5,-8,-1,-7,-7,-3]],["St Leonards",50.85,0.551,280,[36,10,13,23,14,12,2,6,-4,11,-2,-4,-4,1],[31,5,8,12,17,6,-5,1,-5,7,2,0,-1,-1]],["St Margaret`s Bay",51.151,1.386,256,[23,23,13,6,4,1,5,7,6,3,-3,2,2,-6],[33,19,6,4,9,-3,13,0,-4,4,-4,3,-4,-5]],["St Mary's Bay (Devon)",50.385,-3.504,197,[15,10,6,4,-6,1,17,7,5,-10,-5,12,0,3],[9,14,6,-3,1,5,24,11,3,-4,2,9,-5,6]],["St Mary's Bay (Kent)",51.011,0.982,289,[15,21,7,3,6,9,8,-2,-7,-4,-4,-6,-4,1],[11,15,-8,-3,4,9,4,-8,-9,-8,-5,-9,-8,-6]],["St Mildred's Bay, Westgate",51.385,1.343,277,[3,3,7,6,-2,10,1,0,8,5,2,7,3,3],[11,14,2,8,9,11,10,4,4,7,-2,9,5,1]],["Stokes Bay",50.778,-1.15,279,[30,6,9,2,-1,5,7,-1,-3,2,3,-4,2,1],[34,5,11,3,0,6,8,5,0,3,3,-7,0,6]],["Studland Knoll House",50.652,-1.953,173,[2,-6,3,13,18,19,4,7,3,7,6,0,1,16],[12,-4,12,9,3,2,2,4,-11,2,4,0,0,3]],["Summerleaze",50.831,-4.552,280,[37,34,20,20,11,4,11,8,7,14,12,7,7,2],[38,28,17,14,15,4,9,5,2,11,1,0,1,1]],["Sutton-on-Sea",53.315,0.284,201,[16,24,12,3,6,-4,-8,5,-1,14,0,-2,4,-1],[22,11,14,3,3,7,6,11,12,11,-5,7,4,4]],["Swanage Central",50.613,-1.958,263,[30,24,21,16,6,3,4,-3,-6,-4,-9,-6,-14,-13],[32,19,21,18,-4,10,1,-9,-11,-2,-9,-11,-11,-8]],["Swanpool",50.141,-5.076,275,[23,6,6,7,-4,1,-2,-1,2,6,-5,3,-12,-1],[20,9,10,6,0,-3,1,8,10,-4,-1,7,-8,0]],["Tankerton",51.365,1.046,269,[26,20,16,8,-6,5,9,10,7,5,0,-3,-4,6],[31,17,17,11,1,6,9,4,2,2,-7,-1,-2,11]],["Teignmouth Holcombe",50.562,-3.475,196,[29,22,-2,7,-5,6,1,4,-3,2,11,1,-13,-7],[25,17,6,-7,-9,-1,-6,-2,-9,4,-1,-7,-6,-3]],["Teignmouth Town",50.545,-3.493,220,[26,4,-2,9,8,7,3,1,5,5,10,0,-4,-8],[30,17,4,9,10,2,5,2,-1,-5,13,1,4,0]],["The Serpentine - Hyde Park",51.505,-0.169,290,[8,-2,-4,-5,0,-3,-6,-4,-1,-6,-10,-9,4,-4],[18,1,-1,-4,3,-8,-12,-11,-5,-5,-7,-7,2,-4]],["Thurlestone North",50.264,-3.862,266,[32,32,14,8,3,0,2,1,4,9,-10,1,3,-3],[33,28,17,11,6,1,9,-1,-1,3,-1,0,-1,-4]],["Thurlestone South",50.26,-3.858,261,[45,32,20,11,9,7,6,-5,0,1,-10,3,3,-12],[35,16,10,6,8,-4,-1,-7,-1,-5,-10,1,1,-11]],["Tolcarne",50.418,-5.073,188,[12,2,-6,13,2,5,-4,7,12,-6,2,-10,-6,-5],[5,15,2,4,-3,-3,0,-17,-12,-4,10,-10,-3,6]],["Towan",50.415,-5.084,284,[15,6,1,4,3,0,7,1,5,-11,0,-8,-13,5],[1,6,0,-8,0,-5,2,-4,-4,-6,-5,-5,-1,3]],["Trebarwith Strand",50.645,-4.762,250,[22,13,7,8,7,9,19,7,9,3,-3,-9,2,4],[30,9,12,9,4,8,25,14,10,14,3,-4,4,1]],["Tregonhawke",50.341,-4.243,121,[22,4,10,-6,-6,8,6,1,16,9,4,-5,4,-15],[8,6,16,0,11,22,8,10,9,8,7,1,1,5]],["Trevaunance Cove",50.32,-5.201,288,[14,9,12,9,8,-2,3,-3,12,4,5,2,-3,-3],[2,-1,6,5,2,6,5,7,14,3,8,-4,-6,1]],["Trevone Bay",50.546,-4.977,282,[23,12,0,2,-4,-5,-2,-7,-3,2,-11,-2,-4,3],[12,3,5,-2,-2,1,3,-13,-5,0,-13,-6,-3,1]],["Treyarnon Bay",50.526,-5.023,192,[27,18,10,4,-3,10,2,1,-2,8,1,1,-3,5],[23,7,4,-3,-13,1,-9,-5,-10,4,-4,-5,5,3]],["Tynemouth Cullercoats",55.035,-1.431,291,[9,6,5,9,0,0,7,-1,1,8,3,5,6,5],[12,5,2,4,3,2,4,0,0,6,-3,0,1,3]],["Tynemouth King Edwards Bay",55.019,-1.419,179,[12,22,2,14,5,7,1,-3,-1,12,0,5,-3,9],[13,11,1,-3,6,4,4,1,18,3,-16,-5,3,8]],["Tynemouth Long Sands North",55.03,-1.429,231,[15,10,5,1,-4,-6,7,1,4,4,-6,-4,10,7],[3,7,-3,-4,-9,-2,5,-2,-3,1,-11,-4,0,6]],["Tynemouth Long Sands South",55.024,-1.423,179,[-1,21,10,17,5,-5,6,6,0,-1,-10,-1,3,13],[1,7,-9,7,-11,-7,-8,3,5,-5,-12,-4,-4,9]],["Upton Towans",50.215,-5.403,132,[13,14,21,9,6,-10,-3,-14,-1,-12,-13,4,15,7],[11,15,6,10,2,-1,-1,4,-9,-14,-6,14,8,5]],["Vault Beach",50.235,-4.788,186,[8,3,13,12,12,16,10,0,-7,2,1,1,-7,-18],[6,4,3,5,-5,-3,10,-10,-13,-10,-2,12,-2,-11]],["Ventnor",50.593,-1.21,267,[17,7,2,0,0,-6,-12,3,-6,3,-4,-1,-10,-8],[12,6,-2,-9,-8,-7,-8,-5,-10,6,-4,10,-1,-2]],["Wallasey",53.434,-3.077,281,[12,2,-5,2,-3,0,3,9,7,0,-4,-5,3,9],[21,0,-5,-1,-8,-6,-2,8,8,5,-4,-6,1,1]],["Walney Biggar Bank",54.095,-3.258,290,[8,17,11,7,14,-7,5,8,11,7,11,7,14,1],[17,2,9,3,3,-9,1,-4,5,-3,5,9,11,-3]],["Walney Sandy Gap",54.102,-3.263,282,[6,13,6,6,10,-1,2,6,6,8,15,10,12,4],[4,3,3,3,4,-6,-4,4,1,7,10,6,12,2]],["Walney West Shore",54.121,-3.272,281,[16,11,10,7,7,-3,5,7,12,9,17,11,13,7],[20,6,2,3,4,-3,2,4,10,15,15,10,10,6]],["Walpole Bay, Margate",51.392,1.399,282,[14,1,8,-2,-3,4,3,2,3,-1,-6,0,-6,9],[18,4,9,3,-3,11,4,6,-7,4,-1,2,2,0]],["Walton",51.847,1.273,223,[27,15,11,17,-1,6,12,4,-9,0,-14,-3,-5,-9],[29,15,3,14,-1,9,3,9,1,3,-13,0,-9,-8]],["Warkworth",55.351,-1.593,184,[19,20,29,10,0,15,18,10,2,-14,-9,6,11,11],[6,18,15,4,-5,8,4,7,8,-5,-8,7,5,10]],["Watergate Bay",50.444,-5.043,192,[2,-2,-10,-3,-11,-4,6,-3,8,6,8,4,-8,1],[5,-10,-10,5,0,-6,-3,0,3,1,9,8,-3,5]],["Wells",52.974,0.849,279,[-2,9,-4,6,5,5,0,-4,-14,-2,-12,-4,-6,-3],[4,12,-1,3,4,6,-2,1,-14,1,-12,-1,-9,4]],["Wembury",50.318,-4.085,278,[53,33,17,7,13,12,11,5,0,10,5,8,3,-4],[41,22,8,10,5,7,4,3,-4,3,3,1,1,-7]],["West Bay (West)",50.711,-2.767,207,[39,33,26,8,1,7,4,-3,-3,0,4,2,13,9],[19,13,22,12,8,6,-1,0,-7,-12,-8,-12,-4,-9]],["West Bay, Westgate",51.383,1.332,280,[6,3,9,-12,-12,2,-11,-4,-4,-6,-8,5,-3,-9],[11,16,15,0,2,9,-4,3,-6,6,5,12,5,-6]],["West Beach, Whitstable",51.354,1.012,278,[21,11,17,18,7,10,8,-6,-2,6,1,2,0,8],[24,7,8,10,0,14,5,-9,-10,4,1,2,-1,-4]],["West Kirby",53.37,-3.193,282,[19,21,7,4,8,-2,4,9,10,13,7,11,7,13],[14,11,8,-2,-1,4,7,12,5,6,0,0,3,8]],["West Mersea",51.77,0.93,274,[8,3,5,15,5,0,-5,-6,-4,-11,-14,-11,-2,-4],[17,9,5,10,2,-2,-2,-5,2,-9,-9,-10,-1,-1]],["West Runton",52.942,1.253,185,[28,15,1,6,-10,0,5,-2,0,-2,-2,1,0,6],[24,12,2,13,-10,-1,7,4,-10,-3,-14,-1,0,0]],["West Wittering",50.776,-0.912,122,[6,-2,-15,0,-7,-1,3,6,-8,-1,-5,-4,4,-4],[14,2,-4,-12,-8,-2,-14,1,-5,5,-7,-7,4,1]],["Westbrook Bay, Margate",51.386,1.363,257,[12,13,8,9,-3,12,9,6,0,3,0,-4,-4,-3],[13,15,8,17,-6,6,10,13,6,-6,8,3,1,3]],["Weston Main",51.341,-2.983,286,[14,14,7,1,8,-5,-1,5,1,2,9,-8,0,-1],[15,19,9,5,5,-3,-4,3,-3,0,7,-8,3,-3]],["Weston-super-Mare Sand Bay",51.364,-2.966,284,[30,18,10,10,14,9,5,5,11,2,5,-3,2,9],[26,13,5,3,3,6,6,8,10,6,-3,-4,-2,1]],["Weston-super-Mare Uphill Slipway",51.325,-2.99,288,[27,22,7,9,12,9,3,0,10,7,2,-5,4,2],[28,19,4,13,6,9,11,2,7,4,4,1,2,4]],["Westward Ho!",51.044,-4.236,282,[20,13,9,14,17,4,16,10,16,11,7,-9,6,-3],[27,5,13,11,8,6,1,5,18,6,3,-7,4,5]],["Weymouth Central",50.614,-2.452,245,[13,3,8,11,7,8,4,2,2,-3,-4,0,8,9],[3,-6,-13,4,1,1,0,0,8,3,-1,7,0,10]],["Weymouth Lodmoor",50.626,-2.442,182,[26,8,-1,13,-4,4,-10,4,-2,-6,-4,-3,-1,11],[19,6,5,14,1,-1,6,-7,7,-2,-7,1,-4,1]],["Wherry Town",50.109,-5.545,276,[25,5,5,10,-3,1,11,3,9,7,9,11,-3,-6],[14,-2,1,8,-5,-5,0,1,9,12,16,5,1,-4]],["Whitby",54.492,-0.625,208,[26,16,18,5,7,-1,4,12,1,5,3,-5,7,10],[19,10,7,3,7,-5,-15,-3,-7,-10,-10,-8,-4,2]],["Whitecliff Bay",50.672,-1.094,265,[22,12,12,4,-6,0,-8,-7,-9,-6,-7,-14,-11,-8],[22,12,9,-1,0,4,-6,-7,-4,-3,-6,-5,-6,-10]],["Whitley Bay",55.049,-1.445,233,[25,12,3,11,7,-1,1,-3,13,18,-6,6,5,-5],[29,18,3,1,2,-9,-2,-3,11,9,-6,-4,14,5]],["Widemouth Sand",50.793,-4.558,195,[31,23,2,6,1,-4,-8,-5,0,14,9,6,-2,6],[25,13,-3,6,1,-9,-6,-5,-6,7,-1,-4,3,-4]],["Wilsthorpe",54.066,-0.208,284,[20,17,-1,2,3,13,4,8,8,-7,-2,-5,-2,-1],[21,8,-10,3,4,3,-3,3,9,-8,2,-5,2,4]],["Winchelsea",50.906,0.718,282,[18,18,6,6,0,10,8,-1,5,7,4,-2,0,3],[15,19,7,1,8,5,12,-2,3,11,6,3,8,9]],["Windermere, Fellfoot",54.275,-2.954,282,[13,8,9,4,8,9,-3,-2,4,8,-2,5,-2,5],[12,5,9,5,9,14,-5,-3,3,-1,-8,0,-6,5]],["Windermere, Lakeside YMCA",54.3,-2.961,282,[17,28,22,20,23,17,9,1,7,4,6,6,12,10],[12,15,9,6,4,6,2,-11,1,-7,-2,-1,1,10]],["Windermere, Millerground Landing",54.381,-2.923,118,[32,38,24,7,10,10,8,0,-5,4,8,11,1,14],[32,38,16,0,1,14,-4,-6,-5,-5,0,-1,-5,6]],["Windermere, Rayrigg Meadow",54.378,-2.922,118,[19,30,25,22,1,7,8,3,3,1,2,6,-4,10],[21,23,10,-11,-3,5,-1,4,-12,2,5,1,-6,5]],["Withernsea",53.731,0.036,277,[11,15,11,0,2,12,-1,1,15,7,0,1,-3,-3],[10,7,-3,2,7,19,-5,4,6,-5,-4,-1,-6,3]],["Worthing",50.807,-0.385,279,[24,21,19,10,6,9,1,0,-4,-8,-2,-1,5,-1],[22,10,9,4,3,7,1,-1,-11,-10,-8,-7,-2,-12]],["Yaverland",50.662,-1.133,279,[31,19,17,3,3,7,-4,2,-8,-2,-1,-11,-9,-8],[20,10,6,0,-1,-1,-6,-1,-3,3,-2,-5,-8,-6]]];
  const TYPICAL = [22,13,9,7,5,6,4,2,2,2,1,0,0,1];
  // Simplified Great Britain coastline, [lon, lat].
  const COAST = [[-3.09,58.711],[-3.862,58.59],[-4.026,58.624],[-4.246,58.565],[-5.032,58.65],[-5.065,58.564],[-5.164,58.495],[-5.153,58.446],[-5.243,58.389],[-5.24,58.301],[-5.433,58.276],[-5.383,58.129],[-5.474,58.133],[-5.532,57.982],[-5.864,57.874],[-5.831,57.613],[-5.889,57.534],[-5.897,57.374],[-5.949,57.347],[-5.982,57.418],[-5.949,57.598],[-6.119,57.469],[-6.078,57.545],[-6.108,57.603],[-6.312,57.739],[-6.468,57.657],[-6.419,57.59],[-6.441,57.548],[-6.515,57.615],[-6.669,57.632],[-6.696,57.529],[-6.812,57.466],[-6.823,57.418],[-6.754,57.364],[-6.54,57.324],[-6.29,57.117],[-6.034,57.135],[-6.067,57.05],[-6.037,57.011],[-5.836,57.056],[-5.952,56.896],[-5.842,56.858],[-6.262,56.744],[-6.257,56.695],[-6.18,56.665],[-6.342,56.621],[-6.515,56.44],[-6.364,56.472],[-6.419,56.428],[-6.213,56.423],[-6.243,56.362],[-6.485,56.356],[-6.504,56.277],[-6.295,56.239],[-5.776,56.307],[-5.595,56.438],[-5.49,56.453],[-5.853,56.228],[-5.768,56.202],[-5.787,56.136],[-5.908,56.1],[-6.062,55.965],[-6.476,55.895],[-6.564,55.682],[-6.534,55.65],[-6.356,55.701],[-6.317,55.661],[-6.375,55.575],[-6.301,55.557],[-6.001,55.642],[-6.004,55.761],[-5.924,55.784],[-5.647,56.093],[-5.773,55.931],[-5.691,55.868],[-5.669,55.752],[-5.839,55.681],[-5.757,55.564],[-5.773,55.457],[-5.839,55.404],[-5.82,55.284],[-5.537,55.263],[-5.435,55.608],[-5.372,55.465],[-5.268,55.415],[-5.078,55.423],[-5.056,55.564],[-5.114,55.67],[-5.29,55.761],[-5.257,55.815],[-4.881,55.622],[-4.738,55.6],[-4.68,55.502],[-5.221,54.984],[-5.21,54.861],[-5.087,54.78],[-5.015,54.658],[-4.826,54.617],[-4.897,54.796],[-4.839,54.826],[-4.389,54.652],[-4.326,54.691],[-4.32,54.815],[-4.18,54.744],[-4.005,54.747],[-3.59,54.851],[-3.527,54.943],[-3.337,54.938],[-3.546,54.744],[-3.678,54.499],[-3.48,54.345],[-3.491,54.3],[-3.304,54.158],[-3.312,54.093],[-3.235,54.03],[-3.051,54.092],[-3.04,54.135],[-2.873,54.162],[-2.862,54.113],[-2.95,54.034],[-2.925,53.963],[-3.076,53.927],[-3.087,53.734],[-2.988,53.711],[-3.156,53.547],[-3.095,53.472],[-3.26,53.398],[-3.211,53.331],[-3.296,53.377],[-3.562,53.319],[-3.856,53.359],[-3.917,53.346],[-3.895,53.303],[-4.178,53.319],[-4.238,53.419],[-4.436,53.442],[-4.598,53.423],[-4.612,53.334],[-4.735,53.321],[-4.73,53.282],[-4.373,53.086],[-4.757,52.872],[-4.842,52.763],[-4.82,52.726],[-4.606,52.803],[-4.524,52.761],[-4.433,52.808],[-4.447,52.838],[-4.191,52.886],[-4.092,52.71],[-4.161,52.658],[-4.092,52.513],[-4.153,52.377],[-4.287,52.253],[-4.812,52.078],[-5.103,52.037],[-5.122,51.987],[-5.383,51.876],[-5.37,51.836],[-5.147,51.844],[-5.155,51.797],[-5.334,51.754],[-5.337,51.698],[-5.1,51.637],[-5.109,51.606],[-4.897,51.575],[-4.853,51.618],[-4.655,51.621],[-4.658,51.7],[-4.548,51.719],[-4.389,51.69],[-4.356,51.563],[-4.257,51.521],[-3.842,51.584],[-3.755,51.476],[-3.557,51.377],[-3.167,51.38],[-3.046,51.5],[-2.741,51.538],[-2.988,51.409],[-3.054,51.336],[-3.06,51.234],[-4.219,51.24],[-4.296,51.148],[-4.254,51.093],[-4.293,51.048],[-4.37,51.014],[-4.554,51.047],[-4.601,50.929],[-4.581,50.813],[-4.809,50.637],[-5.051,50.557],[-5.078,50.463],[-5.175,50.426],[-5.177,50.361],[-5.438,50.226],[-5.51,50.244],[-5.71,50.168],[-5.74,50.061],[-5.702,50.015],[-5.485,50.098],[-5.334,50.05],[-5.262,49.939],[-5.177,49.939],[-5.087,49.979],[-5.045,50.091],[-4.785,50.202],[-4.708,50.303],[-4.406,50.333],[-3.908,50.259],[-3.928,50.228],[-3.705,50.18],[-3.496,50.333],[-3.461,50.4],[-3.527,50.433],[-3.439,50.437],[-3.472,50.517],[-3.417,50.583],[-2.903,50.7],[-2.681,50.648],[-2.488,50.554],[-2.464,50.492],[-2.379,50.554],[-2.42,50.608],[-2.082,50.554],[-1.939,50.578],[-1.884,50.672],[-1.689,50.705],[-1.601,50.691],[-1.637,50.646],[-1.425,50.613],[-1.324,50.548],[-1.162,50.583],[-1.041,50.691],[-1.088,50.752],[-0.937,50.759],[-0.786,50.705],[-0.711,50.75],[-0.176,50.808],[0.272,50.714],[0.387,50.806],[0.604,50.823],[0.758,50.903],[1.003,50.896],[1.008,50.995],[1.425,51.148],[1.414,51.303],[1.472,51.391],[0.994,51.365],[0.758,51.469],[0.981,51.613],[0.989,51.751],[1.203,51.77],[1.343,51.851],[1.329,51.907],[1.607,52.076],[1.664,52.268],[1.788,52.458],[1.794,52.6],[1.717,52.751],[1.274,52.962],[1.057,52.988],[0.47,52.975],[0.363,52.848],[0.272,52.841],[0.113,52.924],[0.417,53.134],[0.19,53.503],[0.036,53.589],[0.165,53.573],[0.135,53.674],[-0.173,54.005],[-0.159,54.069],[-0.033,54.132],[-0.211,54.201],[-0.706,54.561],[-1.121,54.661],[-1.241,54.761],[-1.324,54.962],[-1.489,55.154],[-1.461,55.193],[-1.535,55.281],[-1.524,55.346],[-1.568,55.373],[-1.535,55.427],[-1.596,55.547],[-1.772,55.702],[-1.868,55.707],[-2.082,55.909],[-2.554,56.023],[-2.579,56.069],[-2.881,56.057],[-2.947,55.989],[-3.065,55.963],[-3.233,55.995],[-3.249,56.028],[-3.101,56.034],[-3.134,56.098],[-2.931,56.191],[-2.791,56.176],[-2.554,56.281],[-2.774,56.352],[-2.769,56.453],[-2.483,56.588],[-2.488,56.652],[-2.178,56.888],[-2.178,56.963],[-2.021,57.139],[-2.054,57.181],[-1.958,57.309],[-1.75,57.452],[-1.805,57.62],[-2.093,57.726],[-2.417,57.694],[-2.865,57.723],[-3.038,57.684],[-3.296,57.745],[-3.87,57.61],[-4.043,57.61],[-3.73,57.883],[-3.958,57.87],[-3.958,57.938],[-3.131,58.308],[-3.01,58.456],[-3.095,58.507],[-2.991,58.65],[-3.09,58.711]];

  const root = document.currentScript.previousElementSibling, $ = s => root.querySelector(s);
  const map = $('.map'), lags = $('.lags');
  const DAYS = TYPICAL.length, noise = s => 196 / Math.sqrt(s[3]);
  // Days in a row, from day 1, on which E. coli stands clear of chance.
  const memory = s => { const k = s[4].findIndex(v => v <= noise(s)); return k < 0 ? DAYS : k; };
  const VIEWS = {
    strength: { value: s => s[4][0] / 40, lo: '0', hi: '0.4 or more', what: 'Rank correlation of E. coli with the last day of rain before the sample.' },
    memory: { value: s => memory(s) / 5, lo: '0 days', hi: '5 or more', what: 'Days in a row, counting back from the sample, that rain still shows up in E. coli.' },
  };
  let view = 'strength', site = Math.max(0, SITES.findIndex(s => s[0] === 'Wembury')), day = 0, dots = [], W = 0;

  const RAMP = [[60, 120, 216], [156, 111, 176], [176, 68, 122]];
  function colour(t) {
    t = 2 * Math.max(0, Math.min(1, t));
    const i = Math.min(1, Math.floor(t));
    return `rgb(${RAMP[i].map((c, k) => Math.round(c + (RAMP[i + 1][k] - c) * (t - i)))})`;
  }

  const lats = SITES.map(s => s[1]), lons = SITES.map(s => s[2]);
  const north = Math.max(...lats) + 0.15, south = Math.min(...lats) - 0.2, west = Math.min(...lons) - 0.15, east = Math.max(...lons) + 0.15;
  const squash = Math.cos((north + south) / 2 * Math.PI / 180);

  function drawMap() {
    const w = map.clientWidth, k = w / ((east - west) * squash), h = (north - south) * k;
    const xy = (lon, lat) => [(lon - west) * squash * k, (north - lat) * k];
    map.setAttribute('viewBox', `0 0 ${w} ${h}`);
    map.style.height = h + 'px';
    dots = SITES.map(s => xy(s[2], s[1]));
    const v = VIEWS[view], order = SITES.map((s, i) => i).sort((a, b) => v.value(SITES[a]) - v.value(SITES[b]));
    const dot = (i, r, edge, width) => `<circle cx="${dots[i][0].toFixed(1)}" cy="${dots[i][1].toFixed(1)}" r="${r}" fill="${colour(v.value(SITES[i]))}" stroke="${edge}" stroke-width="${width}"><title>${SITES[i][0].replace(/&/g, '&amp;').replace(/</g, '&lt;')}</title></circle>`;
    map.innerHTML = `<path d="M${COAST.map(c => xy(...c).map(n => n.toFixed(1)).join(' ')).join('L')}Z" fill="#edf0f4" stroke="#cfd6df" stroke-width="0.8"/>`
      + order.map(i => dot(i, 3.8, '#fff', 0.7)).join('') + dot(site, 7, '#1a1a1a', 2);
    $('.lo').textContent = v.lo;
    $('.hi').textContent = v.hi;
    $('.what').textContent = v.what;
  }

  function drawLags() {
    const s = SITES[site], w = lags.clientWidth, H = 290, L = 34, R = w - 8, T = 24, B = 244;
    const step = (R - L) / DAYS, X = i => L + step * (i + 0.5), Y = v => B - (B - T) * (v + 30) / (60 + 30);
    const path = a => 'M' + a.map((v, i) => X(i).toFixed(1) + ' ' + Y(v).toFixed(1)).join('L');
    const n = noise(s);
    lags.setAttribute('viewBox', `0 0 ${w} ${H}`);
    lags.style.height = H + 'px';
    let g = `<text x="0" y="12">Rank correlation with rain</text><rect x="${L}" y="${Y(n)}" width="${R - L}" height="${Y(-n) - Y(n)}" fill="#e9e9e9" opacity="0.75"/>`;
    for (let v = -20; v <= 60; v += 20) g += `<line x1="${L}" x2="${R}" y1="${Y(v)}" y2="${Y(v)}" stroke="${v ? '#e8e8e8' : '#aaa'}"/><text x="${L - 6}" y="${Y(v) + 4}" text-anchor="end">${(v / 100).toFixed(1).replace('-', '−')}</text>`;
    for (let i = 0; i < DAYS; i++) if (w > 420 || i % 2 === 0) g += `<text x="${X(i)}" y="${B + 18}" text-anchor="middle">${i + 1}</text>`;
    g += `<text x="${(L + R) / 2}" y="${H - 6}" text-anchor="middle">Days before the sample</text>`
       + `<line x1="${X(day)}" x2="${X(day)}" y1="${T}" y2="${B}" stroke="#bbb" stroke-dasharray="3 3"/>`
       + `<path d="${path(TYPICAL)}" fill="none" stroke="#888" stroke-width="1.5" stroke-dasharray="3 3"/>`
       + `<path d="${path(s[5])}" fill="none" stroke="#b0447a" stroke-width="2"/><path d="${path(s[4])}" fill="none" stroke="#3c78d8" stroke-width="2.5"/>`;
    s[5].forEach((v, i) => { const r = i === day ? 5 : 3.5; g += `<rect x="${X(i) - r}" y="${Y(v) - r}" width="${2 * r}" height="${2 * r}" fill="#b0447a" stroke="#fff"/>`; });
    s[4].forEach((v, i) => { g += `<circle cx="${X(i)}" cy="${Y(v)}" r="${i === day ? 6 : 4}" fill="#3c78d8" stroke="#fff"/>`; });
    lags.innerHTML = g;
    const f = v => (v / 100).toFixed(2).replace('-', '−'), m = memory(s);
    $('.name').textContent = s[0];
    $('.meta').textContent = `${s[3]} samples. ` + (m ? `Rain shows up in E. coli for ${m} day${m > 1 ? 's' : ''} in a row.` : 'No clear E. coli response to the last day of rain.');
    $('.read').textContent = `Rain ${day + 1} day${day ? 's' : ''} before: E. coli ${f(s[4][day])}, enterococci ${f(s[5][day])}. Within ±${f(n)} could be chance.`;
  }

  function choose(i) { site = i; drawMap(); drawLags(); }

  // The nearest dot wins, so crowded stretches of coast don't need precise aim.
  map.addEventListener('click', e => {
    const b = map.getBoundingClientRect(), x = e.clientX - b.left, y = e.clientY - b.top;
    let best = -1, d = 30 * 30;
    dots.forEach(([a, c], i) => { const q = (a - x) ** 2 + (c - y) ** 2; if (q < d) { d = q; best = i; } });
    if (best >= 0) choose(best);
  });
  map.addEventListener('keydown', e => {
    if (e.key !== 'ArrowLeft' && e.key !== 'ArrowRight') return;
    e.preventDefault();
    choose((site + (e.key === 'ArrowRight' ? 1 : SITES.length - 1)) % SITES.length);
  });
  function setDay(i) { i = Math.max(0, Math.min(DAYS - 1, i)); if (i !== day) { day = i; drawLags(); } }
  const point = e => setDay(Math.floor((e.clientX - lags.getBoundingClientRect().left - 34) / ((lags.clientWidth - 42) / DAYS)));
  lags.addEventListener('pointermove', point);
  lags.addEventListener('pointerdown', point);
  lags.addEventListener('keydown', e => {
    if (e.key !== 'ArrowLeft' && e.key !== 'ArrowRight') return;
    e.preventDefault();
    setDay(day + (e.key === 'ArrowRight' ? 1 : -1));
  });
  root.querySelectorAll('button').forEach(b => b.addEventListener('click', () => {
    view = b.dataset.view;
    root.querySelectorAll('button').forEach(o => o.setAttribute('aria-pressed', o === b));
    drawMap();
  }));
  const draw = () => { W = root.clientWidth; if (W) { drawMap(); drawLags(); } };
  new ResizeObserver(() => { if (root.clientWidth !== W) draw(); }).observe(root);
  draw();
})();
</script>
```

## Simulation forecast map

```{=html}
<style>
    .bathing-water { --blue: #3c78d8; --magenta: #b0447a; --ink: #1a1a1a; --slate: #2c3e50; --line: #e0e0e0; }
    .bathing-water .muted { color: #777; font-size: .9rem; }

    /* Controls */
    .bathing-water .controls {
      display: grid; grid-template-columns: 1fr 1fr; gap: 1.25rem 2rem;
      background: #f7f9fc; border: 1px solid var(--line); border-radius: 0; padding: 1.25rem; margin: 1.25rem 0;
    }
    .bathing-water .control label { display: block; font-weight: 600; color: var(--slate); margin-bottom: .35rem; font-size: .95rem; }
    .bathing-water .control .val { color: var(--blue); font-weight: 600; }
    .bathing-water input[type=range] { width: 100%; accent-color: var(--blue); }

    .bathing-water input[type=date], .bathing-water input[type=time] { font: 600 .95rem 'Open Sans', sans-serif; color: var(--blue); background: #fff; border: 1px solid var(--line); border-radius: 0; padding: .2rem .4rem; margin-left: .35rem; }
    @media (max-width: 640px) { .bathing-water .controls { grid-template-columns: minmax(0, 1fr); } }

    .bathing-water .limits { grid-column: 1 / -1; font-size: .9rem; line-height: 1.5; color: #777; border-left: 3px solid var(--line); padding-left: .75rem; }
    .bathing-water .limits.over { color: var(--ink); border-left-color: var(--magenta); }
    .bathing-water .limits.over b { color: var(--magenta); }

    /* Map */
    .bathing-water .maprow { display: grid; grid-template-columns: minmax(0, 1fr); gap: 1rem; }
    .bathing-water svg { display: block; width: 100%; height: auto; }
    .bathing-water .legend { display: flex; align-items: center; gap: .5rem; font-size: .85rem; color: #555; margin-top: .25rem; }
    .bathing-water .legend .bar { height: 12px; width: 160px; background: linear-gradient(90deg, var(--blue), #9c6fb0, var(--magenta)); }

    .bathing-water .dot { cursor: pointer; transition: stroke-width .1s; }
    .bathing-water .dot:hover { stroke: var(--ink); stroke-width: 1.5; }
    .bathing-water .dot.sel { stroke: var(--ink); stroke-width: 2; }

    .bathing-water .measure label { font-weight: 600; color: var(--slate); font-size: .95rem; }
    .bathing-water .measure select { font: 600 .95rem 'Open Sans', sans-serif; color: var(--blue); background: #fff; border: 1px solid var(--line); border-radius: 0; padding: .3rem .4rem; max-width: 100%; }

    /* Site panel */
    .bathing-water .panel { border: 1px solid var(--line); padding: 1.25rem 1.5rem; margin-top: 1rem; }
    .bathing-water .panel .head { display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: .5rem; }
    .bathing-water .panel h3 { font-size: 1.3rem; color: var(--slate); }
    .bathing-water .readout { text-align: right; }
    .bathing-water .readout .big { font-family: 'Merriweather', serif; font-size: 2.4rem; font-weight: 700; line-height: 1; }
    .bathing-water .readout .lbl { font-size: .8rem; color: #777; }

    /* Attribution bars */
    .bathing-water .attrib { margin: 1rem 0 .25rem; }
    .bathing-water .attrib .row { display: grid; grid-template-columns: 80px 1fr 70px; align-items: center; gap: .6rem; margin-bottom: .4rem; font-size: .9rem; }
    .bathing-water .attrib .name { color: var(--slate); font-weight: 600; }
    .bathing-water .attrib .track { background: #eef1f5; height: 16px; position: relative; overflow: hidden; }
    .bathing-water .attrib .fill { position: absolute; top: 0; height: 100%; }
    .bathing-water .attrib .pct { text-align: right; font-variant-numeric: tabular-nums; color: #555; }

    /* Chance of a count above each level */
    .bathing-water table.levels { width: 100%; margin: 1rem 0 .25rem; border-collapse: collapse; font-size: .9rem; font-variant-numeric: tabular-nums; }
    .bathing-water .levels th, .bathing-water .levels td { padding: .35rem .25rem; border: 0; border-bottom: 1px solid var(--line); background: none; text-align: right; color: #555; }
    .bathing-water .levels th { font-weight: 600; color: var(--slate); }
    .bathing-water .levels th:first-child { text-align: left; }
</style>
<div class="bathing-water">
    <div class="controls">
      <div class="control">
        <label for="rain">Rain in the last day <span class="val" id="rainVal">4.0 mm</span></label>
        <input type="range" id="rain" min="0" max="50" step="0.5" value="4" />
        <div class="muted">At the site's nearest rain gauge</div>
      </div>
      <div class="control">
        <label for="earlier">Rain in the two days before that <span class="val" id="earlierVal">4.0 mm</span></label>
        <input type="range" id="earlier" min="0" max="50" step="0.5" value="4" />
        <div class="muted">Total, split evenly over the two days</div>
      </div>
      <div class="control">
        <label for="date">Day <input type="date" id="date" /></label>
        <input type="range" id="day" min="0" max="152" step="1" aria-label="Day of the bathing season" />
        <div class="muted" id="dateNote" role="status"></div>
      </div>
      <div class="control">
        <label for="time">Time <input type="time" id="time" min="08:00" max="18:00" /></label>
        <input type="range" id="minutes" min="480" max="1080" step="15" value="720" aria-label="Time of day" />
        <div class="muted" id="timeNote" role="status"></div>
      </div>
      <div class="control limits" id="limits" role="status"></div>
    </div>

    <div class="maprow">
      <div class="measure"><label for="measure">Show the chance of</label> <select id="measure"></select></div>
      <svg id="map" viewBox="0 0 600 620" role="img" aria-label="Map of bathing waters coloured by exceedance probability"></svg>
      <div class="legend">
        <span>0%</span><span class="bar"></span><span id="scaleTop"></span>
        <span style="margin-left:auto" id="mapNote" class="muted"></span>
      </div>
    </div>
</div>
```

## Site forecast explainer

```{=html}
<div class="bathing-water">
    <p class="muted" style="margin-bottom:.5rem">Click any point on the map. The forecast below decomposes exactly into a baseline level plus the pushes from recent rain, the season and, on the coast, the tide.</p>

    <div class="panel" id="panel">
      <div class="head">
        <div>
          <h3 id="sName">—</h3>
          <div class="muted" id="sMeta">—</div>
        </div>
        <div class="readout">
          <div class="big" id="sP" style="color:var(--magenta)">—</div>
          <div class="lbl">chance that either exceeds</div>
        </div>
      </div>

      <div class="muted" id="sParts"></div>
      <div class="muted" id="sTide"></div>
      <div class="muted" id="caution"></div>

      <div class="attrib" id="attrib"></div>
      <div class="muted"><span style="color:var(--blue)">Blue</span> raises the chance, <span style="color:var(--magenta)">magenta</span> lowers it.</div>

      <table class="levels" id="levels" aria-describedby="levelsNote"></table>
      <div class="muted" id="levelsNote" style="margin-bottom:1rem">Chance of a count above each level, per 100 ml. The lab cannot usually measure counts below 10. The chances for the highest levels tend to run a little high.</div>

      <svg id="curve" viewBox="0 0 600 200" role="img" aria-label="Exceedance probability versus rainfall"></svg>
      <div class="muted">
        Curve: P(exceed) vs rain in the last day, at the chosen earlier rain, day and time.
        Ticks are this site's recent resolved samples, placed by their last day of rain —
        <span style="color:var(--magenta)">▲ either exceeded</span>,
        <span style="color:var(--blue)">▼ both within limits</span>.
        Shading marks more rain than the model can be trusted with.
      </div>
    </div>
</div>
<br>
```

The model is a censored log-normal on each lab count, driven by recent rainfall, a seasonal term and, on the coast, the tide. The effect of rain levels off, so each extra millimetre counts for less than the one before. How long rain keeps affecting a site is uncertain, so each bacterium's forecast averages three versions of the model, which use the rain over the last one, two and three days.

The tide comes in twice. Counts tend to be higher around spring tides, when the sea rises and falls furthest, and a little higher near high water, though at some beaches it is the other way round. The tide follows the moon and sun, so it can be worked out for any day and time you choose. The rain cannot: set the sliders to what has fallen, or to what is forecast. On coastal samples from 2021 to 2026, adding the season and the tide to the rain improved the forecast's score (log-loss) by 5.5%.

The tide times shown are estimates for a stretch of coast. They are good enough for this forecast, but **not for planning safe access to a beach**. Use published tide tables for that.

A sample exceeds if it has more than 500 _E. coli_ or more than 200 enterococci per 100 ml. These are working cut-offs, not legal limits for a single sample. The chance that either exceeds is taken as the higher of the two forecasts, because the two bacteria tend to rise together: in testing, this beat treating them as even partly independent. Exceedances are _rare_ (about 5% of samples) and the truth is observed only weekly.

## How far to trust the forecast

Tested on samples it had not seen, the forecast is right on average: it gave a 5% chance, and 5% of samples exceeded. It is less exact after heavy rain:

| Rain in the last day | Average forecast | Actually exceeded |
| -------------------- | ---------------- | ----------------- |
| Under 20 mm          | 4.3%             | 4.5%              |
| 20 to 30 mm          | 22%              | 26%               |
| 30 to 40 mm          | 32%              | 38%               |
| 40 mm or more        | 48%              | 41%               |

It runs a little low between 20 and 40 mm, then too high beyond that. Read the highest probabilities as "high risk" rather than as exact odds: forecasts of 50% or more averaged 65.5%, and 62.5% of those samples exceeded.

There are two main reasons:

- **Pollution levels off sooner than the model does.** The share of samples that exceed barely climbs beyond around 30 mm in a day, but the model keeps climbing. If every extra millimetre had the same effect, its forecasts for the wettest days would average 61%. Letting the effect of rain level off brings that down to 48%.
- **Very wet samples are rare.** A typical site has about 250 samples, and only three of them followed a day with 20 mm or more. A few unusual results can make a site look more or less sensitive to rain than it is.

So keep the first slider to **40 mm or less in the last day**. Fewer than 1 in 1,000 of the samples we tested came after more rain than this. The map shows a warning when you go past it.

The link to this project can be found [here](#ref-bathing_water_forecaster).

**Data and license:** Contains public sector information from the Environment Agency ([Bathing Water Quality and Hydrology APIs](#ref-ea_open_data)) licensed under the [Open Government Licence v3.0](#ref-ogl3). The tide is calculated from constants fitted to sea levels from [Open-Meteo](#ref-open_meteo_marine), licensed under [CC BY 4.0](#ref-cc_by_4). Not affiliated with or endorsed by the Environment Agency, and not an official source of advice on bathing-water safety; for that, consult the EA's [Swimfo](#ref-ea_swimfo) service.

```{=html}
<p><span id="genNote"></span></p>
<script>
  // Simplified Great Britain coastline (Douglas–Peucker, ~3 km), [lon, lat].
  const UK_OUTLINE = /*__UK_OUTLINE__*/[[-3.09,58.711],[-3.862,58.59],[-4.026,58.624],[-4.246,58.565],[-5.032,58.65],[-5.065,58.564],[-5.164,58.495],[-5.153,58.446],[-5.243,58.389],[-5.24,58.301],[-5.433,58.276],[-5.383,58.129],[-5.474,58.133],[-5.532,57.982],[-5.864,57.874],[-5.831,57.613],[-5.889,57.534],[-5.897,57.374],[-5.949,57.347],[-5.982,57.418],[-5.949,57.598],[-6.119,57.469],[-6.078,57.545],[-6.108,57.603],[-6.312,57.739],[-6.468,57.657],[-6.419,57.59],[-6.441,57.548],[-6.515,57.615],[-6.669,57.632],[-6.696,57.529],[-6.812,57.466],[-6.823,57.418],[-6.754,57.364],[-6.54,57.324],[-6.29,57.117],[-6.034,57.135],[-6.067,57.05],[-6.037,57.011],[-5.836,57.056],[-5.952,56.896],[-5.842,56.858],[-6.262,56.744],[-6.257,56.695],[-6.18,56.665],[-6.342,56.621],[-6.515,56.44],[-6.364,56.472],[-6.419,56.428],[-6.213,56.423],[-6.243,56.362],[-6.485,56.356],[-6.504,56.277],[-6.295,56.239],[-5.776,56.307],[-5.595,56.438],[-5.49,56.453],[-5.853,56.228],[-5.768,56.202],[-5.787,56.136],[-5.908,56.1],[-6.062,55.965],[-6.476,55.895],[-6.564,55.682],[-6.534,55.65],[-6.356,55.701],[-6.317,55.661],[-6.375,55.575],[-6.301,55.557],[-6.001,55.642],[-6.004,55.761],[-5.924,55.784],[-5.647,56.093],[-5.773,55.931],[-5.691,55.868],[-5.669,55.752],[-5.839,55.681],[-5.757,55.564],[-5.773,55.457],[-5.839,55.404],[-5.82,55.284],[-5.537,55.263],[-5.435,55.608],[-5.372,55.465],[-5.268,55.415],[-5.078,55.423],[-5.056,55.564],[-5.114,55.67],[-5.29,55.761],[-5.257,55.815],[-4.881,55.622],[-4.738,55.6],[-4.68,55.502],[-5.221,54.984],[-5.21,54.861],[-5.087,54.78],[-5.015,54.658],[-4.826,54.617],[-4.897,54.796],[-4.839,54.826],[-4.389,54.652],[-4.326,54.691],[-4.32,54.815],[-4.18,54.744],[-4.005,54.747],[-3.59,54.851],[-3.527,54.943],[-3.337,54.938],[-3.546,54.744],[-3.678,54.499],[-3.48,54.345],[-3.491,54.3],[-3.304,54.158],[-3.312,54.093],[-3.235,54.03],[-3.051,54.092],[-3.04,54.135],[-2.873,54.162],[-2.862,54.113],[-2.95,54.034],[-2.925,53.963],[-3.076,53.927],[-3.087,53.734],[-2.988,53.711],[-3.156,53.547],[-3.095,53.472],[-3.26,53.398],[-3.211,53.331],[-3.296,53.377],[-3.562,53.319],[-3.856,53.359],[-3.917,53.346],[-3.895,53.303],[-4.178,53.319],[-4.238,53.419],[-4.436,53.442],[-4.598,53.423],[-4.612,53.334],[-4.735,53.321],[-4.73,53.282],[-4.373,53.086],[-4.757,52.872],[-4.842,52.763],[-4.82,52.726],[-4.606,52.803],[-4.524,52.761],[-4.433,52.808],[-4.447,52.838],[-4.191,52.886],[-4.092,52.71],[-4.161,52.658],[-4.092,52.513],[-4.153,52.377],[-4.287,52.253],[-4.812,52.078],[-5.103,52.037],[-5.122,51.987],[-5.383,51.876],[-5.37,51.836],[-5.147,51.844],[-5.155,51.797],[-5.334,51.754],[-5.337,51.698],[-5.1,51.637],[-5.109,51.606],[-4.897,51.575],[-4.853,51.618],[-4.655,51.621],[-4.658,51.7],[-4.548,51.719],[-4.389,51.69],[-4.356,51.563],[-4.257,51.521],[-3.842,51.584],[-3.755,51.476],[-3.557,51.377],[-3.167,51.38],[-3.046,51.5],[-2.741,51.538],[-2.988,51.409],[-3.054,51.336],[-3.06,51.234],[-4.219,51.24],[-4.296,51.148],[-4.254,51.093],[-4.293,51.048],[-4.37,51.014],[-4.554,51.047],[-4.601,50.929],[-4.581,50.813],[-4.809,50.637],[-5.051,50.557],[-5.078,50.463],[-5.175,50.426],[-5.177,50.361],[-5.438,50.226],[-5.51,50.244],[-5.71,50.168],[-5.74,50.061],[-5.702,50.015],[-5.485,50.098],[-5.334,50.05],[-5.262,49.939],[-5.177,49.939],[-5.087,49.979],[-5.045,50.091],[-4.785,50.202],[-4.708,50.303],[-4.406,50.333],[-3.908,50.259],[-3.928,50.228],[-3.705,50.18],[-3.496,50.333],[-3.461,50.4],[-3.527,50.433],[-3.439,50.437],[-3.472,50.517],[-3.417,50.583],[-2.903,50.7],[-2.681,50.648],[-2.488,50.554],[-2.464,50.492],[-2.379,50.554],[-2.42,50.608],[-2.082,50.554],[-1.939,50.578],[-1.884,50.672],[-1.689,50.705],[-1.601,50.691],[-1.637,50.646],[-1.425,50.613],[-1.324,50.548],[-1.162,50.583],[-1.041,50.691],[-1.088,50.752],[-0.937,50.759],[-0.786,50.705],[-0.711,50.75],[-0.176,50.808],[0.272,50.714],[0.387,50.806],[0.604,50.823],[0.758,50.903],[1.003,50.896],[1.008,50.995],[1.425,51.148],[1.414,51.303],[1.472,51.391],[0.994,51.365],[0.758,51.469],[0.981,51.613],[0.989,51.751],[1.203,51.77],[1.343,51.851],[1.329,51.907],[1.607,52.076],[1.664,52.268],[1.788,52.458],[1.794,52.6],[1.717,52.751],[1.274,52.962],[1.057,52.988],[0.47,52.975],[0.363,52.848],[0.272,52.841],[0.113,52.924],[0.417,53.134],[0.19,53.503],[0.036,53.589],[0.165,53.573],[0.135,53.674],[-0.173,54.005],[-0.159,54.069],[-0.033,54.132],[-0.211,54.201],[-0.706,54.561],[-1.121,54.661],[-1.241,54.761],[-1.324,54.962],[-1.489,55.154],[-1.461,55.193],[-1.535,55.281],[-1.524,55.346],[-1.568,55.373],[-1.535,55.427],[-1.596,55.547],[-1.772,55.702],[-1.868,55.707],[-2.082,55.909],[-2.554,56.023],[-2.579,56.069],[-2.881,56.057],[-2.947,55.989],[-3.065,55.963],[-3.233,55.995],[-3.249,56.028],[-3.101,56.034],[-3.134,56.098],[-2.931,56.191],[-2.791,56.176],[-2.554,56.281],[-2.774,56.352],[-2.769,56.453],[-2.483,56.588],[-2.488,56.652],[-2.178,56.888],[-2.178,56.963],[-2.021,57.139],[-2.054,57.181],[-1.958,57.309],[-1.75,57.452],[-1.805,57.62],[-2.093,57.726],[-2.417,57.694],[-2.865,57.723],[-3.038,57.684],[-3.296,57.745],[-3.87,57.61],[-4.043,57.61],[-3.73,57.883],[-3.958,57.87],[-3.958,57.938],[-3.131,58.308],[-3.01,58.456],[-3.095,58.507],[-2.991,58.65],[-3.09,58.711]];

  fetch('/data/bathing-water-forecaster.json')
    .then(r => { if (!r.ok) throw new Error('HTTP ' + r.status); return r.json(); })
    .then(start)
    .catch(err => {
      console.error('bathing water forecast:', err);
      document.getElementById('mapNote').textContent = 'The forecast data could not be loaded.';
    });

  function start(DATA) {
    // Each bacterium's fits and cut; a site has no entFits where enterococci are
    // almost never detected.
    const BACTERIA = [
      { name: 'E. coli', fits: 'fits', cut: DATA.threshold },
      { name: 'enterococci', fits: 'entFits', cut: DATA.entThreshold },
    ];
    document.getElementById('genNote').textContent = ' Model fit ' + DATA.generated + '.';

    // --- maths ---
    function erf(x) {
      const t = 1 / (1 + 0.3275911 * Math.abs(x));
      const y = 1 - (((((1.061405429 * t - 1.453152027) * t) + 1.421413741) * t - 0.284496736) * t + 0.254829592) * t * Math.exp(-x * x);
      return x >= 0 ? y : -y;
    }
    const SQRT2 = Math.SQRT2;
    function ncdf(x) { return 0.5 * (1 + erf(x / SQRT2)); }
    function seasonTerms(doy) { const a = 2 * Math.PI * doy / 365.25; return [Math.sin(a), Math.cos(a)]; }
    // Rain total over the last `days` days, from the last day's rain and the total
    // over the two days before it, split evenly.
    function rainOver(days, rain, earlier) { return rain + earlier * Math.min(days - 1, 2) / 2; }
    // Rain's effect levels off: each further mm counts for less than the one before.
    function rainEffect(mm) { return DATA.rainScale * Math.log1p(mm / DATA.rainScale); }

    // --- tide: the same calculation as internal/tide in the project's repository ---
    // Each harmonic's speed, as multiples of the hour angle of the mean sun and the mean
    // longitudes of the moon, sun, lunar perigee and solar perigee, with its 18.6-year
    // modulation (amplitude factor, phase in degrees) for the longitude n of the moon's node.
    const steady = () => [1, 0];
    const m2 = n => [1 - 0.037 * Math.cos(n), -2.1 * Math.sin(n)];
    const power = k => n => { const [f, u] = m2(n); return [f ** k, k * u]; };
    const o1 = n => [1.009 + 0.187 * Math.cos(n) - 0.015 * Math.cos(2 * n), 10.8 * Math.sin(n) - 1.3 * Math.sin(2 * n)];
    const k1 = n => [1.006 + 0.115 * Math.cos(n) - 0.009 * Math.cos(2 * n), -8.9 * Math.sin(n) + 0.7 * Math.sin(2 * n)];
    const k2 = n => [1.024 + 0.286 * Math.cos(n) + 0.008 * Math.cos(2 * n), -17.7 * Math.sin(n) + 0.7 * Math.sin(2 * n)];
    const HARMONICS = {
      M2: [[2, -2, 2, 0, 0], m2], S2: [[2, 0, 0, 0, 0], steady], N2: [[2, -3, 2, 1, 0], m2], K2: [[2, 0, 2, 0, 0], k2],
      NU2: [[2, -3, 4, -1, 0], m2], MU2: [[2, -4, 4, 0, 0], m2], '2N2': [[2, -4, 2, 2, 0], m2], L2: [[2, -1, 2, -1, 0], m2],
      T2: [[2, 0, -1, 0, 1], steady], K1: [[1, 0, 1, 0, 0], k1], O1: [[1, -2, 1, 0, 0], o1], P1: [[1, 0, -1, 0, 0], steady],
      Q1: [[1, -3, 1, 1, 0], o1], M4: [[4, -4, 4, 0, 0], power(2)], MS4: [[4, -2, 2, 0, 0], m2], MN4: [[4, -5, 4, 1, 0], power(2)],
      M6: [[6, -6, 6, 0, 0], power(3)], '2MS6': [[6, -4, 4, 0, 0], power(2)], S4: [[4, 0, 0, 0, 0], steady],
    };
    const MINUTE = 60000, EPOCH = Date.UTC(2000, 0, 1, 12);
    // The harmonic basis at a time (ms since 1970, UTC); sea level is its dot product
    // with a place's constants.
    function tideBasis(ms) {
      const days = (ms - EPOCH) / 86400000, c = days / 36525, hours = (days + 0.5 - Math.floor(days + 0.5)) * 24;
      const args = [15 * hours + 180, 218.3164477 + 481267.88123421 * c, 280.46646 + 36000.76983 * c,
                    83.3532465 + 4069.0137287 * c, 282.93735 + 1.71946 * c];
      const node = (125.04452 - 1934.136261 * c) * Math.PI / 180, row = [1];
      for (const name of DATA.constituents) {
        const [speed, nodal] = HARMONICS[name], [f, u] = nodal(node);
        const v = ((speed.reduce((sum, m, i) => sum + m * args[i], u)) % 360) * Math.PI / 180;
        row.push(f * Math.cos(v), f * Math.sin(v));
      }
      return row;
    }
    const seaLevel = (basis, place) => basis.reduce((z, x, i) => z + x * place.constants[i], 0);
    // At every place around one time: the tidal range against what is usual there, in
    // standard deviations, and how high the tide stands, from -1 (low water) to 1 (high).
    let tides = { ms: NaN, at: {} };
    function tideAt(s, ms) {
      if (!s.tide) return { range: 0, level: 0 };
      if (tides.ms !== ms) {
        const bases = Array.from({ length: 39 }, (_, i) => tideBasis(ms + (i - 19) * 20 * MINUTE));
        tides = { ms, at: {} };
        for (const [key, place] of Object.entries(DATA.tides)) {
          const z = bases.map(b => seaLevel(b, place)), lo = Math.min(...z), hi = Math.max(...z);
          tides.at[key] = { range: (hi - lo - place.rangeMean) / place.rangeSD, level: 2 * (z[19] - lo) / (hi - lo) - 1 };
        }
      }
      return tides.at[s.tide];
    }
    // The tide in words: which way it is going, and the nearest high and low water.
    function describeTide(s, ms) {
      const place = DATA.tides[s.tide], STEP = 5, N = 96; // eight hours either side
      const z = Array.from({ length: 2 * N + 1 }, (_, i) => seaLevel(tideBasis(ms + (i - N) * STEP * MINUTE), place));
      const mid = (Math.min(...z) + Math.max(...z)) / 2;
      const nearest = sign => {
        let best = null;
        for (let i = 1; i < 2 * N; i++) {
          const turn = sign * (z[i] - z[i - 1]) > 0 && sign * (z[i] - z[i + 1]) >= 0 && sign * (z[i] - mid) > 0;
          if (turn && (best === null || Math.abs(i - N) < Math.abs(best - N))) best = i;
        }
        return best === null ? '' : clock(Math.round((minutes() + (best - N) * STEP) / 10) * 10);
      };
      const high = nearest(1), low = nearest(-1);
      // The size of the day's tides, judged at midday so that it holds all day.
      const noon = ms + (720 - minutes()) * MINUTE;
      const around = Array.from({ length: 39 }, (_, i) => seaLevel(tideBasis(noon + (i - 19) * 20 * MINUTE), place));
      const range = (Math.max(...around) - Math.min(...around) - place.rangeMean) / place.rangeSD;
      return `Tide ${z[N + 1] > z[N - 1] ? 'rising' : 'falling'}`
        + (high && `, high water about ${high}`) + (low && `, low water about ${low}`)
        + (range > 0.75 ? ', bigger tides than usual (springs)' : range < -0.75 ? ', smaller tides than usual (neaps)' : '') + '.';
    }

    // A bacterium has one fit per rain window; its forecast is their mean probability.
    // Conditions c are the rain, the seasonal terms si and co, and the tide.
    function pOne(s, b, c) {
      let sum = 0;
      s[b.fits].forEach((f, k) => {
        const x = [1, rainEffect(rainOver(DATA.windows[k], c.rain, c.earlier)), c.si, c.co, c.range, c.level];
        const m = f.beta.reduce((t, beta, i) => t + beta * x[i], 0);
        sum += ncdf((m - Math.log(b.cut)) / f.sigma);
      });
      return sum / s[b.fits].length;
    }
    // The two rise together, so the chance that either exceeds is the higher of them.
    function pAt(s, c) { return Math.max(...BACTERIA.filter(b => s[b.fits]).map(b => pOne(s, b, c))); }
    // Mean seasonal terms over the bathing season (doy 121–273). The season
    // contribution is measured against this — a typical bathing-season day — rather
    // than the annual average the slider never shows, so the bar reads "dirtier /
    // cleaner than a normal summer day" and crosses zero across the range.
    const SEASON0 = (() => { let si = 0, co = 0, n = 0; for (let doy = 121; doy <= 273; doy++) { const [a, b] = seasonTerms(doy); si += a; co += b; n++; } return [si / n, co / n]; })();
    // The conditions chosen with the controls, at one site.
    function chosen(s) {
      const [si, co] = seasonTerms(dayOfYear());
      return { rain: rain(), earlier: earlier(), si, co, ...tideAt(s, instant()) };
    }

    // colour ramp blue -> mid -> magenta, emphasising the low range where most sites live
    function lerp(a, b, t) { return a + (b - a) * t; }
    function hex(c) { return c.map(v => Math.round(v).toString(16).padStart(2, '0')).join(''); }
    const C_BLUE = '#3c78d8', C_MAG = '#b0447a';
    const BLUE = [60, 120, 216], MID = [156, 111, 176], MAG = [176, 68, 122];
    function colour(p, top = 0.25) {
      let t = Math.min(1, p / top); // saturate at the top of the scale
      let c = t < 0.5 ? [lerp(BLUE[0], MID[0], t*2), lerp(BLUE[1], MID[1], t*2), lerp(BLUE[2], MID[2], t*2)]
                      : [lerp(MID[0], MAG[0], (t-0.5)*2), lerp(MID[1], MAG[1], (t-0.5)*2), lerp(MID[2], MAG[2], (t-0.5)*2)];
      return '#' + hex(c);
    }

    // --- map projection ---
    const sites = DATA.sites.filter(s => s.lat && s.long);
    const lats = sites.map(s => s.lat), lons = sites.map(s => s.long);
    const latMin = Math.min(...lats) - 0.3, latMax = Math.max(...lats) + 0.3;
    const lonMin = Math.min(...lons) - 0.3, lonMax = Math.max(...lons) + 0.3;
    const cosLat = Math.cos((latMin + latMax) / 2 * Math.PI / 180);
    const W = 600, PAD = 20;
    const spanLon = (lonMax - lonMin) * cosLat, spanLat = (latMax - latMin);
    const H = Math.round((W - 2 * PAD) * spanLat / spanLon) + 2 * PAD;
    const mapSvg = document.getElementById('map');
    mapSvg.setAttribute('viewBox', `0 0 ${W} ${H}`);
    function projX(lon) { return PAD + (lon - lonMin) * cosLat / spanLon * (W - 2 * PAD); }
    function projY(lat) { return PAD + (latMax - lat) / spanLat * (H - 2 * PAD); }
    function px(s) { return projX(s.long); }
    function py(s) { return projY(s.lat); }
    // Grey GB landmass drawn behind the points, projected with the same mapping so
    // it registers with the dots (Scotland falls above the England-framed viewBox).
    const outlinePath = 'M' + UK_OUTLINE.map(([lon, lat]) => projX(lon).toFixed(1) + ' ' + projY(lat).toFixed(1)).join(' L') + ' Z';

    let selected = sites.find(s => s.point === '04700') || sites[0];

    function rain() { return parseFloat(document.getElementById('rain').value); }
    function earlier() { return parseFloat(document.getElementById('earlier').value); }
    function minutes() { return parseInt(document.getElementById('minutes').value, 10); }

    // The day is kept as days after 1 May, with the year from the date field.
    const SEASON_DAYS = 153;
    const now = new Date();
    let year = now.getFullYear();
    let today = Math.round((Date.UTC(year, now.getMonth(), now.getDate()) - Date.UTC(year, 4, 1)) / 86400000);
    if (today < 0 || today >= SEASON_DAYS) { // out of season, start from the next mid-July
      if (today >= SEASON_DAYS) year++;
      today = 75;
    }
    document.getElementById('day').value = today;
    function midnight() { return Date.UTC(year, 4, 1 + parseInt(document.getElementById('day').value, 10)); }
    function dayOfYear() { return (midnight() - Date.UTC(year, 0, 1)) / 86400000 + 1; }
    // The controls are in UK time, which all season is summer time, an hour ahead of UTC.
    function instant() { return midnight() + (minutes() - 60) * MINUTE; }
    function clock(m) {
      m = (m + 1440) % 1440;
      return String(Math.floor(m / 60)).padStart(2, '0') + ':' + String(m % 60).padStart(2, '0');
    }

    // Beyond this much rain in the last day (mm) the backtest over-predicts and few
    // samples exist: see cmd/calibration in the project's
    // repository.
    const MAX_DAY = 40;

    function drawLimits() {
      const el = document.getElementById('limits'), over = rain() > MAX_DAY;
      const html = over
        ? '<b>Too wet to trust.</b> Few samples were taken after this much rain, and the forecast runs too high.'
        : `Best kept to ${MAX_DAY} mm or less in the last day.`;
      if (el.dataset.over === String(over)) return; // only announce a change
      el.dataset.over = over;
      el.classList.toggle('over', over);
      el.innerHTML = html;
    }

    // What the map can show: the chance that either bacterium passes its cut, or that
    // one of them passes a given count. Low counts are passed far more often, so each
    // has its own colour scale, up to the chance in `top`.
    const scaleTop = count => count <= 10 ? 1 : count <= 100 ? 0.5 : 0.25;
    const MEASURES = [
      { label: `either over its cut-off (E. coli ${DATA.threshold}, enterococci ${DATA.entThreshold})`, top: 0.25, usable: () => true, p: pAt },
      ...BACTERIA.flatMap(b => DATA.levels.map(l => ({
        label: `${b.name} over ${l.toLocaleString('en-GB')}`, top: scaleTop(l), usable: s => s[b.fits], p: (s, c) => pOne(s, { ...b, cut: l }, c),
      }))),
    ];
    const measureEl = document.getElementById('measure');
    measureEl.innerHTML = MEASURES.map((m, i) => `<option value="${i}">${m.label}</option>`).join('');
    measureEl.value = 0; // browsers may restore an earlier choice on reload
    measureEl.addEventListener('change', drawMap);

    function drawMap() {
      const measure = MEASURES[measureEl.value];
      document.getElementById('scaleTop').textContent = measure.top < 1 ? `${100 * measure.top}% or more` : '100%';
      let html = `<path d="${outlinePath}" fill="#edf0f4" stroke="#cfd6df" stroke-width="0.8" stroke-linejoin="round"/>`;
      // ordered so higher-risk dots draw on top
      const ordered = sites.filter(measure.usable).map(s => ({ s, p: measure.p(s, chosen(s)) })).sort((a, b) => a.p - b.p);
      for (const { s, p } of ordered) {
        const sel = s.point === selected.point ? ' sel' : '';
        html += `<circle class="dot${sel}" data-pt="${s.point}" cx="${px(s).toFixed(1)}" cy="${py(s).toFixed(1)}" r="${s.point===selected.point?6:4.5}" fill="${colour(p, measure.top)}" stroke="#fff" stroke-width="0.8"><title>${s.name}: ${(100*p).toFixed(1)}%</title></circle>`;
      }
      mapSvg.innerHTML = html;
      mapSvg.querySelectorAll('.dot').forEach(el => el.addEventListener('click', () => {
        selected = sites.find(s => s.point === el.getAttribute('data-pt'));
        drawAll();
      }));
      const hi = ordered[ordered.length - 1];
      document.getElementById('mapNote').textContent =
        `${ordered.length} sites · highest now: ${hi.s.name} (${(100*hi.p).toFixed(0)}%)`;
    }

    function drawAttrib() {
      const s = selected, c = chosen(s), usual = { rain: 0, earlier: 0, si: SEASON0[0], co: SEASON0[1], range: 0, level: 0 };
      const pBase = pAt(s, usual);                                          // dry, typical-season day, mid-tide
      const pRain = pAt(s, { ...usual, rain: c.rain, earlier: c.earlier }); // + rain
      const pSeason = pAt(s, { ...c, range: 0, level: 0 });                 // + this day's season
      const pFull = pAt(s, c);                                              // + the tide
      const rows = [
        { name: 'baseline', v: pBase },
        { name: 'rain', v: pRain - pBase },
        { name: 'season', v: pSeason - pRain },
      ];
      if (s.tide) rows.push({ name: 'tide', v: pFull - pSeason });
      // The waterfall runs 0 → pBase → pRain → pSeason → pFull; a negative push makes an
      // earlier step exceed pFull, so the bars must be scaled by the furthest reach,
      // not the final value, or they overflow the track and the page.
      const scale = Math.max(0.02, pBase, pRain, pSeason, pFull);
      const clamp = x => Math.max(0, Math.min(100, x));
      let html = '';
      let acc = 0;
      for (const row of rows) {
        const leftRaw = row.name === 'baseline' ? 0 : (row.v >= 0 ? acc : acc + row.v) / scale * 100;
        const left = clamp(leftRaw);
        const width = clamp(Math.min(Math.abs(row.v) / scale * 100, 100 - left));
        html += `<div class="row"><span class="name">${row.name}</span>`
             + `<span class="track"><span class="fill" style="left:${left.toFixed(1)}%;width:${width.toFixed(1)}%;background:var(--${row.v >= 0 ? 'blue' : 'magenta'})"></span></span>`
             + `<span class="pct">${row.v >= 0 ? '+' : '−'}${(100*Math.abs(row.v)).toFixed(1)}%</span></div>`;
        acc += row.v;
      }
      document.getElementById('attrib').innerHTML = html;
    }

    // The same forecasts read at other counts than the cuts.
    function drawLevels() {
      const s = selected, c = chosen(s);
      const pct = p => p < 0.001 ? '&lt;0.1%' : (100 * p).toFixed(1) + '%';
      document.getElementById('levels').innerHTML =
        `<thead><tr><th scope="col">Count</th>${DATA.levels.map(l => `<th scope="col">over ${l.toLocaleString('en-GB')}</th>`).join('')}</tr></thead><tbody>`
        + BACTERIA.map(b => `<tr><th scope="row">${b.name}</th>` + (s[b.fits]
          ? DATA.levels.map(l => `<td>${pct(pOne(s, { ...b, cut: l }, c))}</td>`).join('')
          : `<td colspan="${DATA.levels.length}">rarely detected here</td>`) + '</tr>').join('') + '</tbody>';
    }

    function drawCurve() {
      const s = selected, c = chosen(s), rNow = c.rain, pRainy = x => pAt(s, { ...c, rain: x });
      const svg = document.getElementById('curve');
      const W = 600, H = 200, L = 44, R = 12, T = 12, B = 28;
      const maxRain = 50;
      let pmax = 0.0001;
      for (let x = 0; x <= maxRain; x += 1) pmax = Math.max(pmax, pRainy(x));
      pmax = Math.min(1, pmax * 1.15);
      const X = r => L + r / maxRain * (W - L - R);
      const Y = p => T + (1 - p / pmax) * (H - T - B);
      let path = '';
      for (let x = 0; x <= maxRain; x += 1) path += (x === 0 ? 'M' : 'L') + X(x).toFixed(1) + ' ' + Y(pRainy(x)).toFixed(1) + ' ';
      // rain beyond the trusted limit
      const xLim = MAX_DAY;
      const shade = `<rect x="${X(xLim).toFixed(1)}" y="${T}" width="${(X(maxRain) - X(xLim)).toFixed(1)}" height="${H-T-B}" fill="#f3f3f3"/>`
                  + `<text x="${W-R-6}" y="${H-B-18}" font-size="10" fill="#777" text-anchor="end">too wet to trust</text>`;
      // axes + gridlines
      let g = shade + `<line x1="${L}" y1="${T}" x2="${L}" y2="${H-B}" stroke="#ccc"/><line x1="${L}" y1="${H-B}" x2="${W-R}" y2="${H-B}" stroke="#ccc"/>`;
      for (const pv of [0.25, 0.5, 0.75, 1].map(f => f * pmax)) {
        g += `<text x="${L-6}" y="${(Y(pv)+3).toFixed(1)}" font-size="10" fill="#888" text-anchor="end">${Math.round(100*pv)}%</text>`;
        g += `<line x1="${L}" y1="${Y(pv).toFixed(1)}" x2="${W-R}" y2="${Y(pv).toFixed(1)}" stroke="#f0f0f0"/>`;
      }
      for (const rv of [0, 10, 20, 30, 40, 50]) g += `<text x="${X(rv).toFixed(1)}" y="${H-10}" font-size="10" fill="#888" text-anchor="middle">${rv}</text>`;
      g += `<text x="${(W+L)/2}" y="${H-1}" font-size="10" fill="#888" text-anchor="middle">rain in the last day (mm)</text>`;
      // samples as ticks
      let ticks = '';
      for (const sm of (s.samples || [])) {
        const x = X(Math.min(sm.rain, maxRain));
        const exceeded = sm.state === 1 || sm.entState === 1, unsure = sm.state === -1 || sm.entState === -1;
        if (exceeded) ticks += `<path d="M${x.toFixed(1)} ${T+4} l4 8 l-8 0 z" fill="${C_MAG}" opacity="0.85"/>`;
        else ticks += `<path d="M${x.toFixed(1)} ${H-B-4} l4 -8 l-8 0 z" fill="${C_BLUE}" opacity="${unsure ? 0.35 : 0.7}"/>`;
      }
      // current rain marker
      const cx = X(Math.min(rNow, maxRain)), cy = Y(pRainy(rNow));
      const marker = `<line x1="${cx.toFixed(1)}" y1="${T}" x2="${cx.toFixed(1)}" y2="${H-B}" stroke="#bbb" stroke-dasharray="3 3"/>`
                   + `<circle cx="${cx.toFixed(1)}" cy="${cy.toFixed(1)}" r="5" fill="${C_MAG}" stroke="#fff" stroke-width="1.5"/>`;
      svg.innerHTML = g + `<path d="${path}" fill="none" stroke="${C_BLUE}" stroke-width="2.5"/>` + ticks + marker;
    }

    function drawPanel() {
      const s = selected, c = chosen(s), p = pAt(s, c);
      document.getElementById('sName').textContent = s.name;
      document.getElementById('sMeta').textContent =
        `Site ${s.point} · nearest gauge ${s.gauge} · fitted on ${s.n} samples`;
      const el = document.getElementById('sP');
      el.textContent = (100 * p).toFixed(1) + '%';
      el.style.color = colour(p);
      document.getElementById('sParts').textContent = BACTERIA.map(b => `${b.name} over ${b.cut}: ` +
        (s[b.fits] ? (100 * pOne(s, b, c)).toFixed(1) + '%' : 'rarely detected here')).join(' · ');
      document.getElementById('sTide').textContent = s.tide ? describeTide(s, instant()) : 'No tide here.';
      document.getElementById('caution').textContent = rain() > MAX_DAY
        ? 'This is more rain than the model can be trusted with, so the true chance is probably lower.'
        : p >= 0.5 ? 'Read this as high risk, not exact odds: in testing, forecasts of 50% or more came true 62% of the time.' : '';
      drawAttrib(); drawLevels(); drawCurve();
    }

    function drawAll() { drawLimits(); drawMap(); drawPanel(); }

    for (const id of ['rain', 'earlier']) document.getElementById(id).addEventListener('input', e => {
      document.getElementById(id + 'Val').textContent = parseFloat(e.target.value).toFixed(1) + ' mm';
      drawAll();
    });

    // The date and time fields and their sliders show the same thing. A field takes effect
    // once it holds a day and time the forecast covers, and goes back if left on another.
    const dateEl = document.getElementById('date'), timeEl = document.getElementById('time');
    const NOTES = {
      dateNote: ['May to September, the bathing season', 'The forecast only covers 1 May to 30 September'],
      timeNote: ['UK time. Most samples are taken from 10am to 3pm', 'The forecast only covers 8am to 6pm'],
    };
    function note(id, bad) {
      const el = document.getElementById(id);
      if (el.textContent !== NOTES[id][+bad]) el.textContent = NOTES[id][+bad];
    }
    function fillDate() { dateEl.value = new Date(midnight()).toISOString().slice(0, 10); }
    function fillTime() { timeEl.value = clock(minutes()); }
    document.getElementById('day').addEventListener('input', () => { fillDate(); note('dateNote', false); drawAll(); });
    document.getElementById('minutes').addEventListener('input', () => { fillTime(); note('timeNote', false); drawAll(); });
    dateEl.addEventListener('input', () => {
      const [y, m, d] = dateEl.value.split('-').map(Number);
      if (!y || y < 1000) return; // still typing
      const i = Math.round((Date.UTC(y, m - 1, d) - Date.UTC(y, 4, 1)) / 86400000), bad = i < 0 || i >= SEASON_DAYS;
      note('dateNote', bad);
      if (bad) return;
      year = y;
      document.getElementById('day').value = i;
      drawAll();
    });
    timeEl.addEventListener('input', () => {
      if (!timeEl.value) return;
      const [h, m] = timeEl.value.split(':').map(Number), t = 60 * h + m, bad = t < 480 || t > 1080;
      note('timeNote', bad);
      if (bad) return;
      document.getElementById('minutes').value = t;
      drawAll();
    });
    dateEl.addEventListener('blur', fillDate);
    timeEl.addEventListener('blur', fillTime);
    fillDate(); fillTime(); note('dateNote', false); note('timeNote', false);

    drawAll();
  }
</script>
```

## References and further reading

::: {#refs}
:::
