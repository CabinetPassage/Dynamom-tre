[index 2.html](https://github.com/user-attachments/files/35746516/index.2.html)
# Dynamom-tre<!doctype html>
<html lang="fr">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="claude:viewport-fit-sides" content="cover">
<title>Dynamomètre Activ5</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Space+Grotesk:wght@500;600&display=swap">
<style>
/* Layout: one narrow column, readout and chart first, controls under the thumb, history and settings after. */
:root {
  --bg: #f1f5f6;
  --surface: #ffffff;
  --fg: #12262b;
  --muted: #566b71;
  --line: #d3dee1;
  --accent: #00798c;
  --accent-fg: #ffffff;
  --accent-soft: #dff0f3;
  --peak: #b4530b;
  --ok: #1f7a46;
  --bad: #b42318;
  --font-body: "Inter", system-ui, -apple-system, "Segoe UI", sans-serif;
  --font-num: "Space Grotesk", "Inter", system-ui, sans-serif;
  color-scheme: light;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg: #0d1a1d; --surface: #14252a; --fg: #e5eff1; --muted: #8fa7ad; --line: #26393e;
    --accent: #43c3d8; --accent-fg: #06262c; --accent-soft: #173238; --peak: #f2a352; --ok: #55c785; --bad: #ff8a7a;
    color-scheme: dark;
  }
}
:root[data-theme="dark"] {
  --bg: #0d1a1d; --surface: #14252a; --fg: #e5eff1; --muted: #8fa7ad; --line: #26393e;
  --accent: #43c3d8; --accent-fg: #06262c; --accent-soft: #173238; --peak: #f2a352; --ok: #55c785; --bad: #ff8a7a;
  color-scheme: dark;
}
* { box-sizing: border-box; }
[hidden] { display: none !important; }
body {
  margin: 0; background: var(--bg); color: var(--fg);
  font: 15px/1.5 var(--font-body);
  padding-block: 20px 48px;
  padding-left: max(16px, env(safe-area-inset-left, 0px));
  padding-right: max(16px, env(safe-area-inset-right, 0px));
}
main { max-width: 720px; margin: 0 auto; display: flex; flex-direction: column; gap: 16px; }
header { display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap; }
h1 { font: 600 22px/1.2 var(--font-num); margin: 0; letter-spacing: -0.01em; }
h2 { font: 600 12px/1.2 var(--font-body); margin: 0 0 10px; text-transform: uppercase; letter-spacing: 0.08em; color: var(--muted); }
.status { display: inline-flex; align-items: center; gap: 8px; font-size: 13px; color: var(--muted); min-width: 0; }
.dot { width: 9px; height: 9px; border-radius: 50%; background: var(--muted); flex: none; }
.status[data-state="on"] .dot { background: var(--ok); }
.status[data-state="busy"] .dot { background: var(--peak); }
.status[data-state="demo"] .dot { background: var(--accent); }
.card { background: var(--surface); border: 1px solid var(--line); border-radius: 10px; padding: 16px; min-width: 0; }
.readout { display: grid; grid-template-columns: 1.4fr 1fr; gap: 16px; align-items: end; }
.label { font-size: 12px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.08em; }
.big { font: 600 64px/1 var(--font-num); font-variant-numeric: tabular-nums; letter-spacing: -0.02em; }
.big small, .mid small { font: 500 16px var(--font-body); color: var(--muted); letter-spacing: 0; margin-left: 6px; }
.mid { font: 600 36px/1 var(--font-num); font-variant-numeric: tabular-nums; color: var(--peak); }
.readout > div { min-width: 0; display: flex; flex-direction: column; gap: 6px; }
canvas { display: block; width: 100%; height: 220px; }
.actions { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
button {
  font: 600 15px var(--font-body); min-height: 48px; padding: 0 16px; border-radius: 8px; cursor: pointer;
  border: 1px solid var(--line); background: var(--surface); color: var(--fg);
}
button.primary { background: var(--accent); color: var(--accent-fg); border-color: var(--accent); }
button:disabled { opacity: 0.45; cursor: default; }
button:focus-visible, input:focus-visible, select:focus-visible, summary:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
.row { display: flex; gap: 10px; flex-wrap: wrap; }
.row > button { flex: 1 1 140px; }
.table-wrap { overflow-x: auto; }
table { width: 100%; border-collapse: collapse; font-variant-numeric: tabular-nums; }
th, td { text-align: right; padding: 8px 10px; border-bottom: 1px solid var(--line); white-space: nowrap; }
th { font-size: 12px; font-weight: 500; color: var(--muted); }
th:first-child, td:first-child { text-align: left; }
td.pk { color: var(--peak); font-weight: 600; }
.empty { color: var(--muted); margin: 0; }
.fields { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
.fields label { display: flex; flex-direction: column; gap: 4px; font-size: 13px; color: var(--muted); min-width: 0; }
input, select { font: 500 16px var(--font-body); min-height: 44px; padding: 0 10px; border-radius: 8px; border: 1px solid var(--line); background: var(--bg); color: var(--fg); width: 100%; }
.note { font-size: 13px; color: var(--muted); margin: 10px 0 0; }
.msg { border-radius: 8px; padding: 12px 14px; font-size: 14px; background: var(--accent-soft); }
.msg.err { background: transparent; border: 1px solid var(--bad); color: var(--bad); }
details summary { cursor: pointer; font-size: 13px; color: var(--muted); }
pre { margin: 10px 0 0; max-height: 200px; overflow: auto; font: 12px/1.5 ui-monospace, Menlo, Consolas, monospace; white-space: pre-wrap; word-break: break-all; }
.link { background: none; border: 0; min-height: 0; padding: 0; color: var(--accent); text-decoration: underline; font-weight: 500; font-size: 13px; }
.bar { position: relative; height: 34px; border-radius: 17px; background: var(--line); overflow: hidden; }
.bar > i { position: absolute; inset: 0 auto 0 0; width: 0; background: var(--accent); opacity: 0.35; }
.bar > span { position: absolute; inset: 0; display: grid; place-items: center; font-size: 13px; font-weight: 500; color: var(--muted); font-variant-numeric: tabular-nums; }
.sub { font-size: 13px; color: var(--muted); }
.sub b { color: var(--fg); font-variant-numeric: tabular-nums; }
@media (max-width: 420px) { .big { font-size: 52px; } .mid { font-size: 30px; } }
@media (prefers-reduced-motion: no-preference) { .dot { transition: background 0.2s; } }
</style>

<main>
  <header>
    <h1>Dynamomètre Activ5</h1>
    <div class="status" id="status" data-state="off"><span class="dot"></span><span id="statusText">Non connecté</span></div>
  </header>

  <div class="msg" id="msg" hidden></div>

  <div class="bar" id="bar"><i id="barFill"></i><span id="barText">5 secondes</span></div>

  <section class="card readout" aria-live="off">
    <div>
      <span class="label">Force</span>
      <span class="big"><span id="live">–</span><small id="unitLive"></small></span>
    </div>
    <div>
      <span class="label">Pic de la série</span>
      <span class="mid"><span id="peak">–</span><small id="unitPeak"></small></span>
      <span class="sub" id="ratioLine" hidden>Ratio F/P <b id="ratio">–</b></span>
    </div>
  </section>

  <section class="card">
    <canvas id="chart" aria-label="Force des 10 dernières secondes"></canvas>
  </section>

  <section class="actions">
    <button id="btnStart" disabled>Commencer</button>
    <button id="btnStop" disabled>Arrêter</button>
  </section>
  <div class="actions">
    <button class="primary" id="btnConnect">Connecter le dynamomètre</button>
    <button id="btnDemo">Essai sans appareil</button>
  </div>

  <section class="card">
    <h2>Séries</h2>
    <div class="table-wrap" id="tableWrap" hidden>
      <table>
        <thead><tr><th>Série</th><th>Pic</th><th>Moyenne</th><th>Durée</th><th>F/P</th></tr></thead>
        <tbody id="rows"></tbody>
      </table>
    </div>
    <p class="empty" id="noRows">Aucune série. Appuyez sur Commencer, serrez, puis Arrêter.</p>
    <div class="row" style="margin-top:12px">
      <button id="btnCopy" disabled>Copier en CSV</button>
      <button id="btnDownload" disabled>Télécharger le CSV</button>
      <button id="btnClear" disabled>Effacer les séries</button>
    </div>
    <p class="note">Moyenne et durée portent sur l'effort : les mesures supérieures à 10 % du pic de la série.</p>
  </section>

  <section class="card">
    <h2>Test</h2>
    <div class="fields">
      <label for="duration">Durée du test
        <select id="duration"><option value="0">Manuelle</option><option value="3">3 secondes</option><option value="5" selected>5 secondes</option><option value="10">10 secondes</option></select>
      </label>
      <label for="weight">Poids du patient
        <input id="weight" type="text" inputmode="decimal" autocomplete="off" placeholder="facultatif">
      </label>
    </div>
    <p class="note">Avec un poids (dans la même unité que l'affichage), la page calcule le ratio force/poids. Le poids n'est pas enregistré : il est à ressaisir à chaque ouverture. À la fin de la durée choisie, le test s'arrête seul.</p>
  </section>

  <section class="card">
    <h2>Unité</h2>
    <div class="fields">
      <label for="unit">Unité affichée
        <input id="unit" type="text" maxlength="6" autocomplete="off" placeholder="unité">
      </label>
      <label for="factor">Facteur (valeur reçue × facteur)
        <input id="factor" type="text" inputmode="decimal" autocomplete="off" value="0.1">
      </label>
    </div>
    <p class="note">L'appareil envoie des dixièmes de kg sous forme d'entiers : 227 reçu correspond à 22,7 kg (facteur 0,1, vérifié sur une mesure de l'ancienne application). Modifiez le facteur seulement après un nouvel étalonnage. Les séries déjà enregistrées se recalculent.</p>
  </section>

  <section class="card">
    <details>
      <summary>Trames reçues (diagnostic)</summary>
      <pre id="log"></pre>
    </details>
  </section>
</main>

<script>
(function () {
  "use strict";
  var SERVICE = 0x5000, CH_DATA = 0x5a01, CH_CMD = 0x5a02;
  // Commandes relevées dans la capture de l'application d'origine (texte ASCII + 0x13).
  var CMD_PREP = "ATVGTIME\x13", CMD_START = "AISOM!\x13", CMD_STOP = "ASTOP!\x13";
  var WINDOW_MS = 10000;

  var $ = function (id) { return document.getElementById(id); };
  var els = {
    status: $("status"), statusText: $("statusText"), msg: $("msg"), live: $("live"), peak: $("peak"),
    unitLive: $("unitLive"), unitPeak: $("unitPeak"), chart: $("chart"), btnConnect: $("btnConnect"),
    btnStart: $("btnStart"), btnStop: $("btnStop"), btnDemo: $("btnDemo"), rows: $("rows"),
    tableWrap: $("tableWrap"), noRows: $("noRows"), btnCopy: $("btnCopy"), btnDownload: $("btnDownload"),
    btnClear: $("btnClear"), unit: $("unit"), factor: $("factor"), log: $("log"), bar: $("bar"), barFill: $("barFill"), barText: $("barText"), duration: $("duration"), weight: $("weight"), ratio: $("ratio"), ratioLine: $("ratioLine")
  };

  var state = {
    device: null, chCmd: null, chData: null, connected: false, demo: false, running: false,
    buf: "", samples: [], cur: null, sets: [], liveRaw: null, unit: "", factor: 1, demoTimer: null, duration: 5000, weight: 0, timer: null
  };

  /* ---------- stockage léger (jamais bloquant) ---------- */
  function load(k, d) { try { var v = localStorage.getItem(k); return v === null ? d : v; } catch (e) { return d; } }
  function save(k, v) { try { localStorage.setItem(k, v); } catch (e) {} }

  /* ---------- affichage ---------- */
  function setStatus(kind, text) { els.status.dataset.state = kind; els.statusText.textContent = text; }
  function showMsg(text, isErr) { els.msg.hidden = !text; els.msg.textContent = text || ""; els.msg.className = "msg" + (isErr ? " err" : ""); }
  function scaled(v) { return v * state.factor; }
  function fmt(v) {
    if (v === null || v === undefined || isNaN(v)) return "–";
    var s = scaled(v), d = Math.abs(s) >= 100 ? 0 : (Math.abs(s) >= 10 ? 1 : 2);
    return String(parseFloat(s.toFixed(d)));
  }
  function ratio(v) { return state.weight > 0 ? (scaled(v) / state.weight * 100).toFixed(1).replace(".", ",") + " %" : "–"; }
  function fmtPlain(v) { var s = scaled(v); return String(Math.round(s * 100) / 100); }
  function log(line) {
    var t = els.log.textContent.split("\n"); t.push(line); if (t.length > 120) t = t.slice(-120);
    els.log.textContent = t.join("\n");
  }
  function refreshButtons() {
    var ready = state.connected || state.demo;
    els.btnStart.disabled = !ready || state.running;
    els.btnStop.disabled = !state.running;
    els.btnConnect.textContent = state.connected ? "Déconnecter" : "Connecter le dynamomètre";
    els.btnConnect.disabled = state.demo;
    els.btnConnect.className = ready ? "" : "primary";
    els.btnStart.className = ready && !state.running ? "primary" : "";
    els.btnDemo.textContent = state.demo ? "Arrêter l'essai" : "Essai sans appareil";
    els.btnDemo.disabled = state.connected;
    var has = state.sets.length > 0;
    els.btnCopy.disabled = els.btnDownload.disabled = els.btnClear.disabled = !has;
  }
  function renderUnits() {
    var u = state.unit;
    els.unitLive.textContent = u; els.unitPeak.textContent = u;
  }
  function renderLive() {
    els.live.textContent = state.liveRaw === null ? "–" : fmt(state.liveRaw);
    var pk = state.cur ? state.cur.peak : (state.sets.length ? state.sets[state.sets.length - 1].peak : null);
    els.peak.textContent = pk === null ? "–" : fmt(pk);
    els.ratioLine.hidden = !(state.weight > 0) || pk === null;
    els.ratio.textContent = pk === null ? "–" : ratio(pk);
  }
  function effort(set) {
    var thr = set.peak * 0.1, vals = set.values.filter(function (v) { return v >= thr && v > 0; });
    if (!vals.length) return { mean: 0, dur: 0 };
    var sum = vals.reduce(function (a, b) { return a + b; }, 0);
    var dt = set.values.length > 1 ? set.ms / (set.values.length - 1) : 100;
    return { mean: sum / vals.length, dur: vals.length * dt / 1000 };
  }
  function renderRows() {
    els.rows.textContent = "";
    state.sets.forEach(function (s, i) {
      var e = effort(s), tr = document.createElement("tr");
      [["Série " + (i + 1), ""], [fmt(s.peak), "pk"], [fmt(e.mean), ""], [e.dur.toFixed(1) + " s", ""], [ratio(s.peak), ""]].forEach(function (c) {
        var td = document.createElement("td"); td.textContent = c[0]; if (c[1]) td.className = c[1]; tr.appendChild(td);
      });
      els.rows.appendChild(tr);
    });
    els.tableWrap.hidden = !state.sets.length;
    els.noRows.hidden = state.sets.length > 0;
    refreshButtons();
  }

  /* ---------- graphique ---------- */
  function css(name) { return getComputedStyle(document.documentElement).getPropertyValue(name).trim(); }
  function draw() {
    var c = els.chart, dpr = window.devicePixelRatio || 1, w = c.clientWidth, h = c.clientHeight;
    if (!w || !h) return;
    if (c.width !== Math.round(w * dpr) || c.height !== Math.round(h * dpr)) { c.width = Math.round(w * dpr); c.height = Math.round(h * dpr); }
    var g = c.getContext("2d"); g.setTransform(dpr, 0, 0, dpr, 0, 0); g.clearRect(0, 0, w, h);
    var now = performance.now(), t0 = now - WINDOW_MS;
    var pts = state.samples.filter(function (s) { return s.t >= t0; });
    var maxRaw = 10; pts.forEach(function (p) { if (p.v > maxRaw) maxRaw = p.v; });
    var peak = state.cur ? state.cur.peak : 0; if (peak > maxRaw) maxRaw = peak;
    var top = niceMax(scaled(maxRaw * 1.1)) / (state.factor || 1);
    var L = 44, R = 8, T = 10, B = 22, pw = w - L - R, ph = h - T - B;
    var X = function (t) { return L + (t - t0) / WINDOW_MS * pw; };
    var Y = function (v) { return T + ph - (v / top) * ph; };
    g.font = "11px " + css("--font-body"); g.textBaseline = "middle";
    var muted = css("--muted"), line = css("--line"), accent = css("--accent"), pk = css("--peak");
    for (var i = 0; i <= 5; i++) {
      var v = top * i / 5, y = Y(v);
      g.strokeStyle = line; g.lineWidth = 1; g.beginPath(); g.moveTo(L, y); g.lineTo(w - R, y); g.stroke();
      g.fillStyle = muted; g.textAlign = "right"; g.fillText(fmtPlain(v), L - 6, y);
    }
    g.textAlign = "center"; g.textBaseline = "alphabetic";
    [0, 5, 10].forEach(function (s) { g.fillStyle = muted; g.fillText(s === 10 ? "maintenant" : "−" + (10 - s) + " s", Math.min(Math.max(L + s / 10 * pw, L + 18), w - R - 22), h - 6); });
    if (peak > 0) {
      g.strokeStyle = pk; g.setLineDash([5, 4]); g.beginPath(); g.moveTo(L, Y(peak)); g.lineTo(w - R, Y(peak)); g.stroke(); g.setLineDash([]);
    }
    if (pts.length > 1) {
      g.beginPath(); g.moveTo(X(pts[0].t), Y(0));
      pts.forEach(function (p) { g.lineTo(X(p.t), Y(p.v)); });
      g.lineTo(X(pts[pts.length - 1].t), Y(0)); g.closePath(); g.globalAlpha = 0.15; g.fillStyle = accent; g.fill(); g.globalAlpha = 1;
      g.beginPath(); pts.forEach(function (p, k) { k ? g.lineTo(X(p.t), Y(p.v)) : g.moveTo(X(p.t), Y(p.v)); });
      g.strokeStyle = accent; g.lineWidth = 2.5; g.lineJoin = "round"; g.stroke();
      var last = pts[pts.length - 1]; g.fillStyle = accent; g.beginPath(); g.arc(X(last.t), Y(last.v), 4, 0, 6.2832); g.fill();
    }
  }
  function niceMax(v) {
    var p = Math.pow(10, Math.floor(Math.log10(v || 1))), n = v / p;
    var m = n <= 1 ? 1 : n <= 2 ? 2 : n <= 2.5 ? 2.5 : n <= 5 ? 5 : 10;
    return m * p;
  }
  function updateBar() {
    var d = state.duration;
    els.bar.hidden = !d;
    if (!d) return;
    var run = state.running && state.cur, el = run ? performance.now() - state.cur.t0 : 0, p = run ? Math.min(1, el / d) : 0;
    els.barFill.style.width = (p * 100) + "%";
    els.barText.textContent = run ? Math.max(0, (d - el) / 1000).toFixed(1).replace(".", ",") + " s" : (d / 1000) + " secondes";
  }
  (function loop() { draw(); updateBar(); requestAnimationFrame(loop); })();

  /* ---------- données reçues ---------- */
  function onText(s) {
    log(JSON.stringify(s));
    state.buf += s;
    var re = /IS(-?\d+(?:\.\d+)?)\/IS/, m;
    while ((m = re.exec(state.buf))) {
      pushValue(parseFloat(m[1]));
      state.buf = state.buf.slice(m.index + m[0].length);
    }
    if (state.buf.length > 80) state.buf = state.buf.slice(-40);
    if (s.indexOf("BATOK") >= 0 && state.connected) setStatus("on", "Connecté · batterie OK");
    else if (/BAT[A-Z]+/.test(s) && s.indexOf("BATOK") < 0 && state.connected) { var b = /BAT[A-Z]+/.exec(s)[0]; setStatus("busy", "Connecté · " + b); }
  }
  function pushValue(v) {
    var now = performance.now();
    state.liveRaw = v;
    state.samples.push({ t: now, v: v });
    if (state.samples.length > 400) state.samples = state.samples.slice(-300);
    if (state.cur) {
      state.cur.values.push(v); if (v > state.cur.peak) state.cur.peak = v; state.cur.ms = now - state.cur.t0;
    }
    renderLive();
  }
  function onNotify(ev) {
    var dv = ev.target.value, s = "";
    for (var i = 0; i < dv.byteLength; i++) s += String.fromCharCode(dv.getUint8(i));
    onText(s);
  }

  /* ---------- séries ---------- */
  function beginSet() { state.cur = { t0: performance.now(), ms: 0, peak: 0, values: [] }; state.running = true; if (state.duration) state.timer = setTimeout(stop, state.duration); renderLive(); refreshButtons(); }
  function endSet() {
    clearTimeout(state.timer);
    if (state.cur && state.cur.values.length && state.cur.peak > 0) { state.sets.push(state.cur); }
    state.cur = null; state.running = false; renderRows(); renderLive();
  }

  /* ---------- Bluetooth ---------- */
  function write(ch, text) {
    var data = new Uint8Array(text.length); for (var i = 0; i < text.length; i++) data[i] = text.charCodeAt(i);
    return ch.writeValueWithResponse ? ch.writeValueWithResponse(data) : ch.writeValue(data);
  }
  function explain(e) {
    var n = e && e.name, m = (e && e.message) || String(e);
    if (n === "NotFoundError" && /cancel/i.test(m)) return "Connexion annulée.";
    if (n === "SecurityError" || n === "NotAllowedError") return "Le Bluetooth est bloqué dans cette page. Ouvrez la page directement dans Chrome (Android) ou Bluefy (iPhone), pas dans un aperçu intégré.";
    if (n === "NetworkError") return "Connexion impossible. Vérifiez que le dynamomètre est allumé, proche, et que l'application Active Force est fermée.";
    return "Erreur : " + m;
  }
  async function connect() {
    if (!navigator.bluetooth) {
      showMsg("Ce navigateur ne gère pas le Bluetooth web. Sur Android, utilisez Chrome. Sur iPhone, installez le navigateur gratuit Bluefy et ouvrez cette page dedans.", true); return;
    }
    showMsg("");
    try {
      setStatus("busy", "Recherche…");
      var dev = await navigator.bluetooth.requestDevice({
        filters: [{ namePrefix: "ACTIV5" }, { services: [SERVICE] }], optionalServices: [SERVICE]
      });
      setStatus("busy", "Connexion à " + (dev.name || "l'appareil") + "…");
      dev.addEventListener("gattserverdisconnected", onDisconnected);
      var server = await dev.gatt.connect();
      var svc = await server.getPrimaryService(SERVICE);
      state.chData = await svc.getCharacteristic(CH_DATA);
      state.chCmd = await svc.getCharacteristic(CH_CMD);
      state.chData.addEventListener("characteristicvaluechanged", onNotify);
      await state.chData.startNotifications();
      state.device = dev; state.connected = true;
      setStatus("on", "Connecté · " + (dev.name || "Activ5"));
      refreshButtons();
    } catch (e) {
      setStatus("off", "Non connecté"); showMsg(explain(e), true);
      if (e && e.name !== "NotFoundError") log("ERREUR " + e.name + " " + e.message);
    }
  }
  function onDisconnected() {
    if (state.running) endSet();
    state.connected = false; state.device = null; state.chCmd = state.chData = null;
    setStatus("off", "Non connecté"); refreshButtons();
  }
  async function disconnect() {
    try { if (state.running) { await write(state.chCmd, CMD_STOP); } } catch (e) {}
    try { if (state.device && state.device.gatt.connected) state.device.gatt.disconnect(); } catch (e) {}
    onDisconnected();
  }
  async function start() {
    showMsg("");
    if (state.demo) { beginSet(); runDemo(); return; }
    try {
      await write(state.chCmd, CMD_PREP);
      await write(state.chCmd, CMD_START);
      beginSet();
    } catch (e) { showMsg(explain(e), true); }
  }
  async function stop() {
    if (!state.running) return;
    if (state.demo) { clearTimeout(state.demoTimer); endSet(); state.liveRaw = null; renderLive(); return; }
    try { await write(state.chCmd, CMD_STOP); } catch (e) { showMsg(explain(e), true); }
    endSet(); state.liveRaw = null; renderLive();
  }

  /* ---------- essai sans appareil : rejoue un vrai effort enregistré ---------- */
  var DEMO = [0,0,0,0,0,18,67,122,163,187,202,209,213,214,214,207,203,205,211,211,212,216,213,212,215,223,226,227,218,112,30,7,0,0,0,0];
  function runDemo() {
    var i = 0;
    (function tick() {
      if (!state.demo || !state.running) return;
      if (i >= DEMO.length) { stop(); return; }
      var v = DEMO[i++]; onText("\x12IS" + v + "/IS\x13" + (v < 100 ? "0" : "") + ";04;BATOK\x13");
      state.demoTimer = setTimeout(tick, 105);
    })();
  }
  function toggleDemo() {
    state.demo = !state.demo;
    if (state.demo) { setStatus("demo", "Essai : mesure enregistrée, pas l'appareil"); }
    else { if (state.running) { clearTimeout(state.demoTimer); endSet(); } state.liveRaw = null; setStatus("off", "Non connecté"); renderLive(); }
    refreshButtons();
  }

  /* ---------- export ---------- */
  function csv() {
    var head = "serie;pic_brut;moyenne_brute;duree_s;pic;moyenne;unite;facteur;poids;ratio_fp_pct";
    var lines = state.sets.map(function (s, i) {
      var e = effort(s);
      return [i + 1, s.peak, e.mean.toFixed(1), e.dur.toFixed(2), fmtPlain(s.peak), fmtPlain(e.mean), state.unit, state.factor, state.weight || "", state.weight > 0 ? (scaled(s.peak) / state.weight * 100).toFixed(1) : ""].join(";");
    });
    return [head].concat(lines).join("\n");
  }
  function copyCsv() {
    var text = csv();
    var done = function () { showMsg("CSV copié. Collez-le dans un tableur ou un message."); };
    if (navigator.clipboard && navigator.clipboard.writeText) navigator.clipboard.writeText(text).then(done, function () { showMsg("Copie refusée. Utilisez Télécharger le CSV.", true); });
    else showMsg("Copie indisponible. Utilisez Télécharger le CSV.", true);
  }
  function downloadCsv() {
    try {
      var a = document.createElement("a"), url = URL.createObjectURL(new Blob(["﻿" + csv()], { type: "text/csv" }));
      a.href = url; a.download = "series-dynamometre.csv"; document.body.appendChild(a); a.click(); a.remove();
      setTimeout(function () { URL.revokeObjectURL(url); }, 2000);
    } catch (e) { showMsg("Téléchargement indisponible ici. Utilisez Copier en CSV.", true); }
  }

  /* ---------- branchements ---------- */
  els.btnConnect.addEventListener("click", function () { state.connected ? disconnect() : connect(); });
  els.btnStart.addEventListener("click", start);
  els.btnStop.addEventListener("click", stop);
  els.btnDemo.addEventListener("click", toggleDemo);
  els.btnCopy.addEventListener("click", copyCsv);
  els.btnDownload.addEventListener("click", downloadCsv);
  els.btnClear.addEventListener("click", function () { state.sets = []; renderRows(); renderLive(); });
  function readSettings() {
    state.unit = els.unit.value.trim();
    state.duration = (parseInt(els.duration.value, 10) || 0) * 1000;
    var w = parseFloat(String(els.weight.value).replace(",", "."));
    state.weight = w > 0 ? w : 0;
    save("dyno.duration", els.duration.value);
    var f = parseFloat(String(els.factor.value).replace(",", "."));
    state.factor = f > 0 ? f : 1;
    save("dyno.unit", state.unit); save("dyno.factor", String(state.factor));
    renderUnits(); renderRows(); renderLive();
  }
  els.unit.addEventListener("input", readSettings);
  els.factor.addEventListener("input", readSettings);
  els.duration.addEventListener("input", readSettings);
  els.weight.addEventListener("input", readSettings);
  els.unit.value = load("dyno.unit", "kg"); els.factor.value = load("dyno.factor", "0.1");
  els.duration.value = load("dyno.duration", "5"); if (!els.duration.value) els.duration.value = "5";
  readSettings();
  setStatus("off", "Non connecté"); refreshButtons();
})();
</script>

</html>
