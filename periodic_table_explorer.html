<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Periodic Table Explorer — M3 Science</title>
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --bg: #ffffff;
  --bg-secondary: #f4f6fa;
  --bg-tertiary: #eef0f5;
  --text-primary: #1a1a1a;
  --text-secondary: #5a5a6a;
  --text-tertiary: #9090a0;
  --border: rgba(0,0,0,0.12);
  --border-strong: rgba(0,0,0,0.22);
  --blue-bg: #e6f1fb;
  --blue-border: #378add;
  --blue-text: #185fa5;
  --green-bg: #eaf3de;
  --green-border: #639922;
  --green-text: #3b6d11;
  --red-bg: #fcebeb;
  --red-border: #e24b4a;
  --red-text: #a32d2d;
  --radius-md: 8px;
  --radius-lg: 12px;
  --font: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #1e1e24;
    --bg-secondary: #26262e;
    --bg-tertiary: #2e2e38;
    --text-primary: #f0f0f5;
    --text-secondary: #a0a0b8;
    --text-tertiary: #606078;
    --border: rgba(255,255,255,0.10);
    --border-strong: rgba(255,255,255,0.20);
    --blue-bg: #0c2340;
    --blue-border: #378add;
    --blue-text: #85b7eb;
    --green-bg: #172d08;
    --green-border: #639922;
    --green-text: #97c459;
    --red-bg: #2e0f0f;
    --red-border: #e24b4a;
    --red-text: #f09595;
  }
}

body {
  font-family: var(--font);
  background: var(--bg-tertiary);
  color: var(--text-primary);
  min-height: 100vh;
  padding: 1.5rem;
}

header {
  max-width: 960px;
  margin: 0 auto 1.5rem;
}

h1 {
  font-size: 22px;
  font-weight: 500;
  color: var(--text-primary);
}

.subtitle {
  font-size: 13px;
  color: var(--text-secondary);
  margin-top: 3px;
}

.container {
  max-width: 960px;
  margin: 0 auto;
  background: var(--bg);
  border-radius: var(--radius-lg);
  border: 0.5px solid var(--border);
  padding: 1.25rem;
}

.mode-bar {
  display: flex;
  gap: 8px;
  margin-bottom: 1.25rem;
}

.mode-btn {
  background: transparent;
  border: 0.5px solid var(--border-strong);
  border-radius: var(--radius-md);
  padding: 7px 18px;
  font-size: 13px;
  font-weight: 500;
  color: var(--text-secondary);
  cursor: pointer;
  font-family: var(--font);
  transition: all 0.15s;
}

.mode-btn.active {
  background: var(--blue-bg);
  color: var(--blue-text);
  border-color: var(--blue-border);
}

.mode-btn:hover:not(.active) {
  background: var(--bg-secondary);
}

.legend {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 1rem;
}

.leg-item {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 11px;
  color: var(--text-secondary);
}

.leg-dot {
  width: 10px;
  height: 10px;
  border-radius: 2px;
  border: 0.5px solid rgba(0,0,0,0.15);
}

.pt-grid {
  display: grid;
  grid-template-columns: repeat(18, 1fr);
  gap: 3px;
  margin-bottom: 1.25rem;
}

.el-cell {
  aspect-ratio: 1;
  border-radius: 4px;
  border: 0.5px solid var(--border);
  cursor: pointer;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  transition: transform 0.12s, box-shadow 0.12s;
  position: relative;
  background: var(--bg-secondary);
}

.el-cell:hover {
  transform: scale(1.18);
  z-index: 10;
  border-color: var(--border-strong);
  box-shadow: 0 2px 8px rgba(0,0,0,0.12);
}

.el-cell.selected {
  border: 2px solid var(--blue-border) !important;
  background: var(--blue-bg) !important;
}

.el-cell .num {
  font-size: 8px;
  color: var(--text-tertiary);
  line-height: 1;
}

.el-cell .sym {
  font-size: 14px;
  font-weight: 500;
  color: var(--text-primary);
  line-height: 1.1;
}

.cat-nonmetal  { background: #eaf3de; border-color: #aad080; }
.cat-noble     { background: #e6f1fb; border-color: #85b7eb; }
.cat-alkali    { background: #faeeda; border-color: #f0b84a; }
.cat-alkaline  { background: #fbeaf0; border-color: #ed93b1; }
.cat-metalloid { background: #eeedfe; border-color: #afa9ec; }
.cat-metal     { background: #f1efe8; border-color: #b4b2a9; }

@media (prefers-color-scheme: dark) {
  .cat-nonmetal  { background: #1e3010; border-color: #639922; }
  .cat-noble     { background: #0c2340; border-color: #185fa5; }
  .cat-alkali    { background: #2e1e08; border-color: #ba7517; }
  .cat-alkaline  { background: #2a1020; border-color: #993556; }
  .cat-metalloid { background: #1a1840; border-color: #534ab7; }
  .cat-metal     { background: #22221e; border-color: #5f5e5a; }
}

.panel {
  border: 0.5px solid var(--border);
  border-radius: var(--radius-lg);
  background: var(--bg-secondary);
  padding: 1.25rem;
  min-height: 200px;
}

.panel-placeholder {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 200px;
  color: var(--text-tertiary);
  font-size: 14px;
}

.el-header {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  margin-bottom: 1rem;
}

.el-badge {
  width: 68px;
  height: 68px;
  border-radius: var(--radius-md);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  border: 1.5px solid var(--border);
}

.el-badge .b-num { font-size: 11px; color: var(--text-secondary); }
.el-badge .b-sym { font-size: 30px; font-weight: 500; color: var(--text-primary); line-height: 1; }
.el-badge .b-mass { font-size: 11px; color: var(--text-secondary); }

.el-name { font-size: 20px; font-weight: 500; }
.el-cat  { font-size: 12px; color: var(--text-secondary); margin-top: 3px; }
.el-config { font-size: 15px; font-weight: 500; color: var(--blue-text); margin-top: 6px; }
.el-fact { font-size: 13px; color: var(--text-secondary); margin-top: 6px; line-height: 1.55; }

.bohr-area {
  border-top: 0.5px solid var(--border);
  padding-top: 0.85rem;
  display: flex;
  align-items: center;
  gap: 1.5rem;
}

.shell-breakdown { flex: 1; }
.shell-breakdown .label { font-size: 12px; color: var(--text-secondary); margin-bottom: 6px; }
.shell-row { font-size: 13px; color: var(--text-primary); margin-bottom: 3px; }
.outer-note { font-size: 12px; color: var(--text-secondary); margin-top: 8px; }
.outer-note strong { color: var(--text-primary); }

.quiz-wrap { display: flex; flex-direction: column; gap: 1rem; }
.quiz-score { font-size: 13px; color: var(--text-secondary); }
.quiz-q { font-size: 15px; font-weight: 500; margin-top: 6px; }
.quiz-sub { font-size: 13px; color: var(--text-secondary); margin-top: 3px; }

.quiz-options {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
  margin-top: 0.25rem;
}

.quiz-opt {
  background: transparent;
  border: 0.5px solid var(--border-strong);
  border-radius: var(--radius-md);
  padding: 10px 14px;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  text-align: left;
  color: var(--text-primary);
  font-family: var(--font);
  transition: background 0.12s;
}

.quiz-opt:hover:not(:disabled) { background: var(--bg-tertiary); }
.quiz-opt.correct { background: var(--green-bg); border-color: var(--green-border); color: var(--green-text); }
.quiz-opt.wrong   { background: var(--red-bg);   border-color: var(--red-border);   color: var(--red-text); }
.quiz-opt:disabled { cursor: default; }

.quiz-feedback {
  font-size: 13px;
  padding: 8px 12px;
  border-radius: var(--radius-md);
}

.quiz-feedback.ok  { background: var(--green-bg); color: var(--green-text); }
.quiz-feedback.bad { background: var(--red-bg);   color: var(--red-text); }

.next-btn {
  align-self: flex-start;
  background: transparent;
  border: 0.5px solid var(--border-strong);
  border-radius: var(--radius-md);
  padding: 7px 18px;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  color: var(--text-primary);
  font-family: var(--font);
}

.next-btn:hover { background: var(--bg-secondary); }

.quiz-done { text-align: center; padding: 2.5rem 1rem; }
.quiz-done .big { font-size: 40px; font-weight: 500; }
.quiz-done .sub { font-size: 14px; color: var(--text-secondary); margin-top: 8px; }

.restart-btn {
  margin-top: 1.25rem;
  background: var(--blue-bg);
  border: 1px solid var(--blue-border);
  border-radius: var(--radius-md);
  padding: 9px 24px;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  color: var(--blue-text);
  font-family: var(--font);
}

.restart-btn:hover { opacity: 0.85; }

footer {
  max-width: 960px;
  margin: 1rem auto 0;
  font-size: 11px;
  color: var(--text-tertiary);
  text-align: center;
}
</style>
</head>
<body>

<header>
  <h1>Periodic Table Explorer</h1>
  <p class="subtitle">M3 Science — Atoms &amp; Periodic Table Unit &nbsp;·&nbsp; First 18 Elements</p>
</header>

<div class="container">
  <div class="mode-bar">
    <button class="mode-btn active" id="btn-explore" onclick="setMode('explore')">Explore</button>
    <button class="mode-btn" id="btn-quiz" onclick="setMode('quiz')">Quiz mode</button>
  </div>

  <div id="explore-view">
    <div class="legend">
      <div class="leg-item"><div class="leg-dot" style="background:#c0dd97"></div>Non-metal</div>
      <div class="leg-item"><div class="leg-dot" style="background:#85b7eb"></div>Noble gas</div>
      <div class="leg-item"><div class="leg-dot" style="background:#f0b84a"></div>Alkali metal</div>
      <div class="leg-item"><div class="leg-dot" style="background:#ed93b1"></div>Alkaline earth</div>
      <div class="leg-item"><div class="leg-dot" style="background:#afa9ec"></div>Metalloid</div>
      <div class="leg-item"><div class="leg-dot" style="background:#b4b2a9"></div>Metal</div>
    </div>
    <div class="pt-grid" id="pt-grid"></div>
    <div class="panel" id="info-panel">
      <div class="panel-placeholder">Click any element to explore it</div>
    </div>
  </div>

  <div id="quiz-view" style="display:none;">
    <div class="panel" id="quiz-panel"></div>
  </div>
</div>

<footer>Built for M3 Science — Atoms &amp; Periodic Table Unit</footer>

<script>
const ELEMENTS = [
  {n:1,  sym:"H",  name:"Hydrogen",   mass:"1.008",  cat:"nonmetal",  config:"1",       shells:[1],     fact:"The lightest and most abundant element in the universe — it makes up about 75% of all normal matter."},
  {n:2,  sym:"He", name:"Helium",     mass:"4.003",  cat:"noble",     config:"2",       shells:[2],     fact:"So unreactive it was discovered on the sun via spectroscopy before it was found on Earth."},
  {n:3,  sym:"Li", name:"Lithium",    mass:"6.941",  cat:"alkali",    config:"2, 1",    shells:[2,1],   fact:"Used in rechargeable batteries — including the one powering the device you're using right now."},
  {n:4,  sym:"Be", name:"Beryllium",  mass:"9.012",  cat:"alkaline",  config:"2, 2",    shells:[2,2],   fact:"Extremely light and stiff — used in spacecraft and satellites where strength and low weight matter."},
  {n:5,  sym:"B",  name:"Boron",      mass:"10.81",  cat:"metalloid", config:"2, 3",    shells:[2,3],   fact:"Found in borax, a natural mineral used as a cleaning agent for thousands of years."},
  {n:6,  sym:"C",  name:"Carbon",     mass:"12.01",  cat:"nonmetal",  config:"2, 4",    shells:[2,4],   fact:"The basis of all known life. Diamond and graphite are both pure carbon — just arranged differently."},
  {n:7,  sym:"N",  name:"Nitrogen",   mass:"14.01",  cat:"nonmetal",  config:"2, 5",    shells:[2,5],   fact:"Makes up 78% of Earth's atmosphere and is essential for amino acids, proteins, and DNA."},
  {n:8,  sym:"O",  name:"Oxygen",     mass:"16.00",  cat:"nonmetal",  config:"2, 6",    shells:[2,6],   fact:"The third most abundant element in the universe, and essential for almost all life on Earth."},
  {n:9,  sym:"F",  name:"Fluorine",   mass:"19.00",  cat:"nonmetal",  config:"2, 7",    shells:[2,7],   fact:"The most reactive element — it reacts with nearly every other element, including some noble gases."},
  {n:10, sym:"Ne", name:"Neon",       mass:"20.18",  cat:"noble",     config:"2, 8",    shells:[2,8],   fact:"The classic glowing red-orange colour in neon signs is actually neon. Other colours use different gases."},
  {n:11, sym:"Na", name:"Sodium",     mass:"22.99",  cat:"alkali",    config:"2, 8, 1", shells:[2,8,1], fact:"Pure sodium reacts violently with water. But bonded with chlorine it becomes ordinary table salt."},
  {n:12, sym:"Mg", name:"Magnesium",  mass:"24.31",  cat:"alkaline",  config:"2, 8, 2", shells:[2,8,2], fact:"Burns with a brilliant white flame — used in fireworks and flares. Also found in chlorophyll."},
  {n:13, sym:"Al", name:"Aluminium",  mass:"26.98",  cat:"metal",     config:"2, 8, 3", shells:[2,8,3], fact:"The most abundant metal in Earth's crust. Until the 19th century it was rarer and more valuable than gold."},
  {n:14, sym:"Si", name:"Silicon",    mass:"28.09",  cat:"metalloid", config:"2, 8, 4", shells:[2,8,4], fact:"The second most abundant element in Earth's crust — and the foundation of all modern computer chips."},
  {n:15, sym:"P",  name:"Phosphorus", mass:"30.97",  cat:"nonmetal",  config:"2, 8, 5", shells:[2,8,5], fact:"Essential for DNA and cell membranes. White phosphorus glows faintly in the dark — that is where the name comes from (Greek: light-bearer)."},
  {n:16, sym:"S",  name:"Sulfur",     mass:"32.07",  cat:"nonmetal",  config:"2, 8, 6", shells:[2,8,6], fact:"One of the earliest known elements — mentioned in ancient texts as brimstone. Volcanoes release it in large quantities."},
  {n:17, sym:"Cl", name:"Chlorine",   mass:"35.45",  cat:"nonmetal",  config:"2, 8, 7", shells:[2,8,7], fact:"A powerful disinfectant used to make drinking water safe worldwide. Just one electron short of a full outer shell."},
  {n:18, sym:"Ar", name:"Argon",      mass:"39.95",  cat:"noble",     config:"2, 8, 8", shells:[2,8,8], fact:"Makes up almost 1% of Earth's atmosphere. Its outer shell is completely full — perfectly stable and unreactive."},
];

const CAT_LABELS = {
  nonmetal:"Non-metal", noble:"Noble gas", alkali:"Alkali metal",
  alkaline:"Alkaline earth metal", metalloid:"Metalloid", metal:"Metal"
};

const CAT_COLORS = {
  nonmetal:"#eaf3de", noble:"#e6f1fb", alkali:"#faeeda",
  alkaline:"#fbeaf0", metalloid:"#eeedfe", metal:"#f1efe8"
};

const GRID_POS = {
  1:{r:1,c:1}, 2:{r:1,c:18},
  3:{r:2,c:1}, 4:{r:2,c:2},
  5:{r:2,c:13}, 6:{r:2,c:14}, 7:{r:2,c:15}, 8:{r:2,c:16}, 9:{r:2,c:17}, 10:{r:2,c:18},
  11:{r:3,c:1}, 12:{r:3,c:2},
  13:{r:3,c:13}, 14:{r:3,c:14}, 15:{r:3,c:15}, 16:{r:3,c:16}, 17:{r:3,c:17}, 18:{r:3,c:18},
};

function buildGrid() {
  const grid = document.getElementById('pt-grid');
  const map = {};
  ELEMENTS.forEach(el => {
    const p = GRID_POS[el.n];
    map[`${p.r}-${p.c}`] = el;
  });
  for (let r = 1; r <= 3; r++) {
    for (let c = 1; c <= 18; c++) {
      const el = map[`${r}-${c}`];
      const div = document.createElement('div');
      if (el) {
        div.className = `el-cell cat-${el.cat}`;
        div.innerHTML = `<span class="num">${el.n}</span><span class="sym">${el.sym}</span>`;
        div.title = el.name;
        div.dataset.n = el.n;
        div.onclick = () => selectElement(el, div);
      } else {
        div.style.cssText = 'aspect-ratio:1;visibility:hidden;';
      }
      grid.appendChild(div);
    }
  }
}

function drawBohr(shells) {
  const size = 124;
  const cx = size / 2, cy = size / 2;
  const radii = [0, 22, 36, 50];
  let svg = `<svg width="${size}" height="${size}" viewBox="0 0 ${size} ${size}" style="flex-shrink:0;">`;
  svg += `<circle cx="${cx}" cy="${cy}" r="9" fill="#e6f1fb" stroke="#378add" stroke-width="1.5"/>`;
  svg += `<text x="${cx}" y="${cy+3.5}" text-anchor="middle" font-size="7" fill="#185fa5" font-weight="500" font-family="-apple-system,sans-serif">n</text>`;
  shells.forEach((count, i) => {
    if (count === 0) return;
    const r = radii[i + 1];
    svg += `<circle cx="${cx}" cy="${cy}" r="${r}" fill="none" stroke="#cccccc" stroke-width="0.75" stroke-dasharray="2,2"/>`;
    for (let e = 0; e < count; e++) {
      const angle = (2 * Math.PI * e / count) - Math.PI / 2;
      const ex = cx + r * Math.cos(angle);
      const ey = cy + r * Math.sin(angle);
      svg += `<circle cx="${ex.toFixed(2)}" cy="${ey.toFixed(2)}" r="4" fill="#e6f1fb" stroke="#378add" stroke-width="1"/>`;
      svg += `<text x="${ex.toFixed(2)}" y="${(ey+3).toFixed(2)}" text-anchor="middle" font-size="5.5" fill="#185fa5" font-family="-apple-system,sans-serif">e</text>`;
    }
  });
  svg += `</svg>`;
  return svg;
}

function selectElement(el, div) {
  document.querySelectorAll('.el-cell').forEach(c => c.classList.remove('selected'));
  div.classList.add('selected');
  const panel = document.getElementById('info-panel');
  const outerCount = el.shells[el.shells.length - 1];
  panel.innerHTML = `
    <div class="el-header">
      <div class="el-badge" style="background:${CAT_COLORS[el.cat]};">
        <span class="b-num">${el.n}</span>
        <span class="b-sym">${el.sym}</span>
        <span class="b-mass">${el.mass}</span>
      </div>
      <div style="flex:1;">
        <div class="el-name">${el.name}</div>
        <div class="el-cat">${CAT_LABELS[el.cat]}</div>
        <div class="el-config">Electron configuration: ${el.config}</div>
        <div class="el-fact">${el.fact}</div>
      </div>
    </div>
    <div class="bohr-area">
      ${drawBohr(el.shells)}
      <div class="shell-breakdown">
        <div class="label">Shell breakdown</div>
        ${el.shells.map((s,i) => `<div class="shell-row">Shell ${i+1}: <strong>${s}</strong> electron${s!==1?'s':''}</div>`).join('')}
        <div class="outer-note">Outer shell: <strong>${outerCount}</strong> electron${outerCount!==1?'s':''}</div>
      </div>
    </div>
  `;
}

let quizQuestions = [], quizIndex = 0, quizScore = 0, quizAnswered = false;

function shuffle(arr) { return [...arr].sort(() => Math.random() - 0.5); }

function makeQuestion(el) {
  const type = ['config','name','outer'][Math.floor(Math.random() * 3)];
  const others = ELEMENTS.filter(e => e.n !== el.n);
  const wrongs = shuffle(others).slice(0, 3);
  if (type === 'config') {
    const opts = shuffle([el.config, ...wrongs.map(e => e.config)]);
    return { q:`What is the electron configuration of ${el.sym} (${el.name})?`, sub:`Atomic number: ${el.n}`, opts, ans: el.config };
  } else if (type === 'name') {
    const opts = shuffle([el.name, ...wrongs.map(e => e.name)]);
    return { q:`Which element has the electron configuration: ${el.config}?`, sub:`Atomic number: ${el.n}`, opts, ans: el.name };
  } else {
    const outer = el.shells[el.shells.length - 1];
    const wVals = shuffle(others.map(e => e.shells[e.shells.length-1])).filter((v,i,a) => a.indexOf(v)===i && v!==outer).slice(0,3);
    const opts = shuffle([outer, ...wVals]).map(String);
    return { q:`How many electrons does ${el.sym} (${el.name}) have in its outer shell?`, sub:`Configuration: ${el.config}`, opts, ans: String(outer) };
  }
}

function startQuiz() {
  quizQuestions = shuffle(ELEMENTS).slice(0, 10).map(el => makeQuestion(el));
  quizIndex = 0; quizScore = 0; quizAnswered = false;
  renderQuiz();
}

function renderQuiz() {
  const panel = document.getElementById('quiz-panel');
  if (quizIndex >= quizQuestions.length) {
    const pct = quizScore / quizQuestions.length;
    const msg = pct === 1 ? 'Perfect score!' : pct >= 0.7 ? 'Great work!' : pct >= 0.5 ? 'Good effort — keep practising!' : 'Keep going — you will get there!';
    panel.innerHTML = `<div class="quiz-done">
      <div class="big">${quizScore} / ${quizQuestions.length}</div>
      <div class="sub">${msg}</div>
      <button class="restart-btn" onclick="startQuiz()">Try again</button>
    </div>`;
    return;
  }
  const q = quizQuestions[quizIndex];
  panel.innerHTML = `<div class="quiz-wrap">
    <div>
      <div class="quiz-score">Question ${quizIndex+1} of ${quizQuestions.length} &nbsp;·&nbsp; Score: ${quizScore}</div>
      <div class="quiz-q">${q.q}</div>
      <div class="quiz-sub">${q.sub}</div>
    </div>
    <div class="quiz-options" id="quiz-opts"></div>
    <div id="quiz-feedback" style="display:none;"></div>
    <button class="next-btn" id="next-btn" style="display:none;" onclick="nextQuestion()">Next question</button>
  </div>`;
  const optsDiv = document.getElementById('quiz-opts');
  q.opts.forEach(opt => {
    const btn = document.createElement('button');
    btn.className = 'quiz-opt';
    btn.textContent = opt;
    btn.onclick = () => answerQuestion(opt, q.ans);
    optsDiv.appendChild(btn);
  });
}

function answerQuestion(chosen, ans) {
  if (quizAnswered) return;
  quizAnswered = true;
  const correct = chosen === ans;
  if (correct) quizScore++;
  document.querySelectorAll('.quiz-opt').forEach(btn => {
    btn.disabled = true;
    if (btn.textContent === ans) btn.classList.add('correct');
    else if (btn.textContent === chosen && !correct) btn.classList.add('wrong');
  });
  const fb = document.getElementById('quiz-feedback');
  fb.style.display = 'block';
  fb.className = `quiz-feedback ${correct ? 'ok' : 'bad'}`;
  fb.textContent = correct ? 'Correct!' : `Not quite — the answer is: ${ans}`;
  document.getElementById('next-btn').style.display = 'inline-block';
}

function nextQuestion() {
  quizIndex++;
  quizAnswered = false;
  renderQuiz();
}

function setMode(m) {
  document.getElementById('btn-explore').classList.toggle('active', m === 'explore');
  document.getElementById('btn-quiz').classList.toggle('active', m === 'quiz');
  document.getElementById('explore-view').style.display = m === 'explore' ? 'block' : 'none';
  document.getElementById('quiz-view').style.display = m === 'quiz' ? 'block' : 'none';
  if (m === 'quiz') startQuiz();
}

buildGrid();
</script>
</body>
</html>
