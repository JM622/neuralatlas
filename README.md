[index (1).html](https://github.com/user-attachments/files/30235192/index.1.html)
# neuralatlas<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NeuralAtlas — Interactive Computational Neuroscience Simulator</title>
<meta name="description" content="An interactive browser simulator for exploring how neurons communicate: action potentials, excitatory/inhibitory synapses, Hebbian learning, and simplified disease models.">
<style>
  :root {
    --bg: #0a0c11;
    --panel-bg: #12151c;
    --panel-bg-2: #161b25;
    --border: #232b38;
    --border-soft: #1c2330;
    --teal: #4fd1c5;
    --teal-soft: #2f8f86;
    --amber: #e89a54;
    --amber-soft: #b97a44;
    --text: #b9c4d4;
    --text-dim: #6b7688;
    --text-bright: #eafaf7;
    --canvas-bg: #10131a;
    --grid: #181e28;
  }
  * { box-sizing: border-box; }
  html, body {
    margin: 0; padding: 0; height: 100%;
    background: var(--bg);
    color: var(--text);
    font-family: -apple-system, "Segoe UI", "Inter", system-ui, sans-serif;
    overflow: hidden;
  }
  .app {
    display: grid;
    grid-template-columns: 320px 1fr;
    grid-template-rows: 100%;
    height: 100vh;
    width: 100vw;
  }

  /* ---------- Sidebar ---------- */
  #sidebar {
    background: var(--panel-bg);
    border-right: 1px solid var(--border);
    overflow-y: auto;
    padding: 20px 18px 40px;
  }
  #sidebar::-webkit-scrollbar { width: 8px; }
  #sidebar::-webkit-scrollbar-thumb { background: var(--border); border-radius: 4px; }

  .brand {
    font-size: 22px;
    font-weight: 700;
    color: var(--teal);
    letter-spacing: 0.2px;
    margin-bottom: 2px;
  }
  .brand-sub {
    font-size: 11.5px;
    color: var(--text-dim);
    margin-bottom: 22px;
    letter-spacing: 0.3px;
  }
  .section-header {
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 1.2px;
    color: var(--text-dim);
    text-transform: uppercase;
    margin: 22px 0 10px;
    border-top: 1px solid var(--border-soft);
    padding-top: 16px;
  }
  .section-header:first-of-type { border-top: none; padding-top: 0; margin-top: 0; }

  .row3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 8px; }
  .row2 { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }

  button {
    font-family: inherit;
    background: var(--border-soft);
    color: var(--text);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 9px 10px;
    font-size: 13px;
    cursor: pointer;
    transition: background 0.12s, border-color 0.12s, color 0.12s;
  }
  button:hover { background: #212a3a; border-color: var(--teal); color: var(--text-bright); }
  button:active { transform: translateY(1px); }
  button.primary { background: var(--teal-soft); border-color: var(--teal-soft); color: #06110f; font-weight: 600; }
  button.primary:hover { background: var(--teal); border-color: var(--teal); }
  button.toggle-on { background: var(--teal-soft); border-color: var(--teal); color: #06110f; font-weight: 600; }
  button.full { width: 100%; margin-top: 10px; }

  .field { margin-bottom: 14px; }
  .field label {
    display: flex;
    justify-content: space-between;
    font-size: 12.5px;
    color: var(--text);
    margin-bottom: 6px;
  }
  .field label .val { color: var(--teal); font-variant-numeric: tabular-nums; font-family: "SFMono-Regular", Consolas, monospace; }
  input[type="range"] {
    -webkit-appearance: none;
    width: 100%;
    height: 5px;
    border-radius: 3px;
    background: var(--border-soft);
    outline: none;
  }
  input[type="range"]::-webkit-slider-thumb {
    -webkit-appearance: none;
    width: 15px; height: 15px;
    border-radius: 50%;
    background: var(--teal);
    border: 2px solid #06110f;
    cursor: pointer;
    margin-top: -1px;
  }
  input[type="range"]::-moz-range-thumb {
    width: 13px; height: 13px; border-radius: 50%;
    background: var(--teal); border: 2px solid #06110f; cursor: pointer;
  }
  select {
    width: 100%;
    font-family: inherit;
    background: var(--border-soft);
    color: var(--text);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 9px 10px;
    font-size: 13px;
  }
  .hint {
    font-size: 12px;
    line-height: 1.5;
    color: var(--text-dim);
    margin-top: 10px;
  }
  .status-line {
    font-family: "SFMono-Regular", Consolas, monospace;
    font-size: 12.5px;
    color: var(--teal);
    margin-top: 4px;
  }
  .disease-desc {
    font-size: 12px;
    line-height: 1.5;
    color: var(--text-dim);
    margin-top: 8px;
    min-height: 60px;
  }

  /* ---------- Main area ---------- */
  #main {
    display: grid;
    grid-template-rows: 1fr 230px;
    position: relative;
    min-width: 0;
  }
  #canvasWrap { position: relative; background: var(--canvas-bg); }
  canvas#sim { position: absolute; inset: 0; width: 100%; height: 100%; display: block; cursor: grab; }

  #recenterBtn {
    position: absolute; top: 10px; right: 12px;
    width: 34px; height: 34px;
    display: flex; align-items: center; justify-content: center;
    background: rgba(18,21,28,0.85);
    border: 1px solid var(--border);
    border-radius: 8px;
    color: var(--teal);
    font-size: 16px;
    cursor: pointer;
    user-select: none;
  }
  #recenterBtn:hover { border-color: var(--teal); background: rgba(24,29,40,0.95); }

  #statusBar {
    position: absolute; top: 10px; left: 14px;
    font-family: "SFMono-Regular", Consolas, monospace;
    font-size: 12.5px;
    color: var(--text-dim);
    display: flex; gap: 18px;
    pointer-events: none;
    user-select: none;
  }
  #statusBar span.on { color: var(--teal); }
  #statusBar span.tag { color: var(--text-bright); }

  #graphs {
    background: var(--panel-bg-2);
    border-top: 1px solid var(--border);
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1px;
    background-color: var(--border);
  }
  .graph-cell {
    background: var(--panel-bg-2);
    padding: 8px 10px 6px;
    position: relative;
    min-width: 0;
  }
  .graph-title {
    font-size: 10.5px;
    color: var(--text-dim);
    letter-spacing: 0.4px;
    text-transform: uppercase;
    margin-bottom: 4px;
  }
  .graph-cell canvas { width: 100%; height: 160px; display: block; }

  /* ---------- Tooltip ---------- */
  #tooltip {
    position: fixed;
    z-index: 50;
    max-width: 300px;
    background: #eaeee0;
    color: #1a1c22;
    font-size: 12.5px;
    line-height: 1.45;
    padding: 9px 11px;
    border-radius: 6px;
    border: 1px solid #2a2a24;
    box-shadow: 0 6px 18px rgba(0,0,0,0.35);
    pointer-events: none;
    display: none;
  }
  #tooltip b { color: #0d3b36; }

  a.credit { color: var(--text-dim); font-size: 10.5px; }
</style>
</head>
<body>
<div class="app">

  <div id="sidebar">
    <div class="brand">NeuralAtlas</div>
    <div class="brand-sub">Interactive Computational Neuroscience Simulator</div>

    <div class="section-header">Simulation</div>
    <div class="row3">
      <button id="btnStart" class="primary">Start</button>
      <button id="btnPause">Pause</button>
      <button id="btnReset">Reset</button>
    </div>

    <div class="section-header">Network Parameters</div>

    <div class="field">
      <label>Firing Threshold (mV) <span class="val" id="valThreshold">-55</span></label>
      <input type="range" id="sldThreshold" min="-70" max="-40" step="1" value="-55" title="Firing Threshold: the membrane potential a neuron must reach before it fires. Lower = easier to excite.">
    </div>
    <div class="field">
      <label>Synaptic Weight (new synapses) <span class="val" id="valWeight">0.50</span></label>
      <input type="range" id="sldWeight" min="0" max="1" step="0.01" value="0.5" title="Synaptic Weight: how strongly a presynaptic spike affects the postsynaptic neuron.">
    </div>
    <div class="field">
      <label>Signal Delay (s) <span class="val" id="valDelay">0.35</span></label>
      <input type="range" id="sldDelay" min="0.05" max="1" step="0.01" value="0.35" title="Conduction Delay: time for a spike to travel from one neuron to the next.">
    </div>
    <div class="field">
      <label>Learning Rate <span class="val" id="valLR">0.05</span></label>
      <input type="range" id="sldLR" min="0" max="0.2" step="0.005" value="0.05" title="Hebbian Learning Rate: how fast co-active synapses strengthen (and inactive ones decay).">
    </div>
    <div class="field">
      <label>Simulation Speed <span class="val" id="valSpeed">1.0x</span></label>
      <input type="range" id="sldSpeed" min="0.1" max="3" step="0.1" value="1" title="Multiplier on how fast simulated time advances.">
    </div>

    <div class="section-header">Modes</div>
    <div class="row2">
      <button id="btnLearning" title="When enabled, synapses auto-update via Hebbian learning based on co-firing.">Learning: OFF</button>
      <button id="btnNeuronType" title="Type assigned to the next neuron you place.">New: Excitatory</button>
    </div>

    <div class="section-header">Disease Model</div>
    <select id="selDisease" title="Applies simplified, illustrative changes to demonstrate how a condition disrupts network behavior. Not medically precise.">
      <option>Healthy Brain</option>
      <option>Parkinson's Disease</option>
      <option>Epilepsy</option>
      <option>Alzheimer's Disease</option>
    </select>
    <div class="disease-desc" id="diseaseDesc"></div>

    <div class="section-header">Edit Network</div>
    <div class="row2">
      <button id="btnAddNeuron">Add Neuron</button>
      <button id="btnRemoveNeuron">Remove Selected</button>
    </div>
    <button id="btnStimulate" class="full" title="Manually trigger an action potential in the selected neuron and watch it propagate.">Stimulate Selected Neuron</button>

    <div class="hint">
      Drag from one neuron to another to connect them with a synapse.
      Double-click a neuron to stimulate it directly. Right-drag to
      reposition. Right-click a synapse line to delete it.
    </div>

    <div class="section-header">Status</div>
    <div class="status-line" id="statusLine">Neurons: 0 &nbsp; Synapses: 0</div>
  </div>

  <div id="main">
    <div id="canvasWrap">
      <canvas id="sim"></canvas>
      <div id="statusBar"></div>
      <div id="recenterBtn" title="Recenter view">&#8982;</div>
    </div>
    <div id="graphs">
      <div class="graph-cell">
        <div class="graph-title">Membrane Potential (selected)</div>
        <canvas id="gPotential"></canvas>
      </div>
      <div class="graph-cell">
        <div class="graph-title">Neurons Firing</div>
        <canvas id="gFiring"></canvas>
      </div>
      <div class="graph-cell">
        <div class="graph-title">Avg Synaptic Strength</div>
        <canvas id="gStrength"></canvas>
      </div>
      <div class="graph-cell">
        <div class="graph-title">Network Activity</div>
        <canvas id="gActivity"></canvas>
      </div>
    </div>
  </div>

</div>
<div id="tooltip"></div>

<script>
"use strict";

/* =========================================================================
   ENGINE — ported 1:1 from the Python neuron.py / synapse.py / network.py /
   diseases.py used in the desktop version, so behavior matches exactly.
   ========================================================================= */

const FIRE_FLASH_DURATION = 0.18;
const HISTORY_LENGTH = 400;
const NOISE_STD_DEFAULT = 0.6;
const BASE_TRANSMISSION_GAIN = 24.0;

let _nextNeuronId = 0;

class Neuron {
  constructor(x, y, inhibitory = false, opts = {}) {
    this.id = _nextNeuronId++;
    this.x = x; this.y = y; this.radius = 18;
    this.inhibitory = inhibitory;
    this.v_rest = opts.v_rest ?? -70.0;
    this.v_threshold = opts.v_threshold ?? -55.0;
    this.v_reset = opts.v_reset ?? -75.0;
    this.v = this.v_rest;
    this.leak_tau = opts.leak_tau ?? 0.35;
    this.refractory_period = opts.refractory_period ?? 0.15;
    this.refractory_timer = 0.0;
    this.is_firing = false;
    this.fire_flash_timer = 0.0;
    this.last_fire_time = null;
    this.fire_times = [];
    this.fire_count = 0;
    this._pending_input = 0.0;
    this.history = [];
    this.noise_std = NOISE_STD_DEFAULT;
    this.excitability_bias = 0.0;
    this.spontaneous_rate = 0.0;
  }
  receiveInput(amount) { this._pending_input += amount; }
  inRefractory() { return this.refractory_timer > 0.0; }
  fire(simTime) {
    this.is_firing = true;
    this.fire_flash_timer = FIRE_FLASH_DURATION;
    this.v = this.v_reset;
    this.refractory_timer = this.refractory_period;
    this.last_fire_time = simTime;
    this.fire_times.push(simTime);
    if (this.fire_times.length > 200) this.fire_times.shift();
    this.fire_count += 1;
  }
  update(dt, simTime, rng) {
    if (this.refractory_timer > 0.0) this.refractory_timer = Math.max(0.0, this.refractory_timer - dt);
    if (this.fire_flash_timer > 0.0) {
      this.fire_flash_timer = Math.max(0.0, this.fire_flash_timer - dt);
      if (this.fire_flash_timer === 0.0) this.is_firing = false;
    }
    if (this.leak_tau > 0) this.v += (this.v_rest - this.v) * (dt / this.leak_tau);
    const inputGain = this.inRefractory() ? 0.15 : 1.0;
    this.v += this._pending_input * inputGain;
    this._pending_input = 0.0;
    if (this.noise_std > 0) this.v += rng.gauss(0, this.noise_std) * dt * 2.0;
    let spontaneous = false;
    if (this.spontaneous_rate > 0 && !this.inRefractory()) {
      if (rng.random() < this.spontaneous_rate * dt) spontaneous = true;
    }
    const effectiveThreshold = this.v_threshold + this.excitability_bias;
    let fired = false;
    if (!this.inRefractory() && (this.v >= effectiveThreshold || spontaneous)) {
      this.fire(simTime);
      fired = true;
    }
    this.history.push(this.v);
    if (this.history.length > HISTORY_LENGTH) this.history.shift();
    return fired;
  }
  recentFiringRate(simTime, window = 2.0) {
    if (this.fire_times.length === 0) return 0.0;
    let count = 0;
    for (const t of this.fire_times) if (simTime - t <= window) count++;
    return count / window;
  }
  distanceTo(x, y) { return Math.hypot(this.x - x, this.y - y); }
  containsPoint(x, y) { return this.distanceTo(x, y) <= this.radius; }
}

class Synapse {
  constructor(pre, post, strength = 0.5, delay = 0.35, learningRate = 0.05) {
    this.pre = pre; this.post = post;
    this.strength = strength; this.delay = delay; this.learning_rate = learningRate;
    this.in_transit = [];
    this.coactivation_ema = 0.0;
  }
  get isInhibitory() { return this.pre.inhibitory; }
  signedWeight() { return this.isInhibitory ? -this.strength : this.strength; }
  sendSignal(simTime) {
    const amount = this.signedWeight() * BASE_TRANSMISSION_GAIN;
    this.in_transit.push({ departTime: simTime, arriveTime: simTime + this.delay, amount });
  }
  update(simTime) {
    let delivered = 0.0;
    while (this.in_transit.length > 0 && this.in_transit[0].arriveTime <= simTime) {
      const sig = this.in_transit.shift();
      this.post.receiveInput(sig.amount);
      delivered += sig.amount;
    }
    return delivered;
  }
  travelingPositions(simTime) {
    if (this.delay <= 0) return this.in_transit.map(() => 1.0);
    return this.in_transit.map((sig) => {
      const frac = (simTime - sig.departTime) / this.delay;
      return Math.max(0.0, Math.min(1.0, frac));
    });
  }
  applyHebbian(dt, window = 0.25) {
    const preT = this.pre.last_fire_time, postT = this.post.last_fire_time;
    let strengthened = false;
    if (preT !== null && postT !== null && Math.abs(preT - postT) <= window) {
      this.strength = Math.min(1.0, this.strength + this.learning_rate * dt * 4.0);
      this.coactivation_ema = Math.min(1.0, this.coactivation_ema + 0.15);
      strengthened = true;
    }
    if (!strengthened) {
      this.strength = Math.max(0.0, this.strength - this.learning_rate * dt * 0.4);
      this.coactivation_ema = Math.max(0.0, this.coactivation_ema - 0.02);
    }
    return strengthened;
  }
}

class SeededRng {
  constructor(seed = 1) { this._s = (seed >>> 0) || 1; }
  random() {
    let x = this._s;
    x ^= x << 13; x >>>= 0;
    x ^= x >>> 17;
    x ^= x << 5; x >>>= 0;
    this._s = x;
    return (x % 1000000) / 1000000;
  }
  gauss(mean, std) {
    let u = 0, v = 0;
    while (u === 0) u = this.random();
    while (v === 0) v = this.random();
    const z = Math.sqrt(-2.0 * Math.log(u)) * Math.cos(2.0 * Math.PI * v);
    return mean + z * std;
  }
}

const Diseases = {
  HEALTHY: "Healthy Brain",
  PARKINSONS: "Parkinson's Disease",
  EPILEPSY: "Epilepsy",
  ALZHEIMERS: "Alzheimer's Disease",
};
Diseases.ALL_MODES = [Diseases.HEALTHY, Diseases.PARKINSONS, Diseases.EPILEPSY, Diseases.ALZHEIMERS];
Diseases.DESCRIPTIONS = {
  [Diseases.HEALTHY]: "Balanced excitatory and inhibitory activity. Signals propagate in a controlled way without runaway feedback.",
  [Diseases.PARKINSONS]: "Simplified model of dopaminergic signal loss: neurons are generally less excitable, but inhibitory neurons develop rhythmic, tremor-like bursting that disrupts smooth signaling.",
  [Diseases.EPILEPSY]: "Inhibitory synapses are weakened and firing thresholds drop, making the network hyperexcitable. Small triggers can cascade into large synchronized 'seizure-like' bursts.",
  [Diseases.ALZHEIMERS]: "Synaptic connections gradually weaken and are pruned over time, and Hebbian learning becomes less effective, modeling progressive loss of connectivity and plasticity.",
};

function applyDiseaseEffects(network, mode, dt) {
  if (mode === Diseases.HEALTHY) {
    for (const n of network.neurons) { n.excitability_bias = 0.0; n.spontaneous_rate = 0.0; }
    return;
  }
  if (mode === Diseases.PARKINSONS) {
    network.neurons.forEach((n, i) => {
      n.excitability_bias = 4.0;
      if (n.inhibitory) {
        const phase = (network.sim_time * 1.2 + i) % (2 * Math.PI);
        n.spontaneous_rate = phase < 0.6 ? 0.8 : 0.0;
      } else n.spontaneous_rate = 0.0;
    });
    return;
  }
  if (mode === Diseases.EPILEPSY) {
    for (const n of network.neurons) { n.excitability_bias = -6.0; n.noise_std = 1.6; n.spontaneous_rate = 0.15; }
    for (const s of network.synapses) if (s.isInhibitory) s.strength = Math.max(0.0, s.strength * 0.995);
    return;
  }
  if (mode === Diseases.ALZHEIMERS) {
    for (const n of network.neurons) { n.excitability_bias = 2.0; n.spontaneous_rate = 0.0; }
    for (const s of network.synapses) {
      s.strength = Math.max(0.0, s.strength - 0.01 * dt);
      s.learning_rate = Math.min(s.learning_rate, 0.015);
    }
    return;
  }
}

const STATS_HISTORY_LENGTH = 300;

class Network {
  constructor(seed = 1) {
    this.neurons = []; this.synapses = []; this.sim_time = 0.0;
    this.rng = new SeededRng(seed);
    this.running = false; this.learning_enabled = false;
    this.disease_mode = Diseases.HEALTHY;
    this.default_threshold = -55.0;
    this.default_signal_delay = 0.35;
    this.default_synapse_strength = 0.5;
    this.learning_rate = 0.05;
    this.sim_speed = 1.0;
    this.time_history = []; this.firing_count_history = [];
    this.avg_strength_history = []; this.activity_history = [];
    this._statsAccumTimer = 0.0; this._statsInterval = 0.15;
    this.selected_neuron = null;
  }
  addNeuron(x, y, inhibitory = false) {
    const n = new Neuron(x, y, inhibitory, { v_threshold: this.default_threshold });
    this.neurons.push(n);
    if (this.selected_neuron === null) this.selected_neuron = n;
    return n;
  }
  removeNeuron(neuron) {
    this.neurons = this.neurons.filter((n) => n !== neuron);
    this.synapses = this.synapses.filter((s) => s.pre !== neuron && s.post !== neuron);
    if (this.selected_neuron === neuron) this.selected_neuron = this.neurons.length ? this.neurons[0] : null;
  }
  addSynapse(pre, post, strength = null, delay = null) {
    if (pre === post) return null;
    for (const s of this.synapses) if (s.pre === pre && s.post === post) return s;
    const syn = new Synapse(pre, post, strength ?? this.default_synapse_strength, delay ?? this.default_signal_delay, this.learning_rate);
    this.synapses.push(syn);
    return syn;
  }
  removeSynapse(synapse) { this.synapses = this.synapses.filter((s) => s !== synapse); }
  synapsesFrom(neuron) { return this.synapses.filter((s) => s.pre === neuron); }
  stimulate(neuron) {
    if (!neuron || neuron.inRefractory()) return false;
    neuron.fire(this.sim_time);
    for (const s of this.synapsesFrom(neuron)) s.sendSignal(this.sim_time);
    return true;
  }
  clear() {
    this.neurons = []; this.synapses = []; this.sim_time = 0.0; this.selected_neuron = null;
    this.time_history = []; this.firing_count_history = [];
    this.avg_strength_history = []; this.activity_history = [];
  }
  resetDynamics() {
    for (const n of this.neurons) {
      n.v = n.v_rest; n.refractory_timer = 0.0; n.is_firing = false; n.fire_flash_timer = 0.0;
      n.fire_times = []; n.fire_count = 0; n.history = [];
    }
    for (const s of this.synapses) s.in_transit = [];
    this.sim_time = 0.0;
    this.time_history = []; this.firing_count_history = [];
    this.avg_strength_history = []; this.activity_history = [];
  }
  buildDefaultDemo(width, height) {
    this.clear();
    const cx = width * 0.5, cy = height * 0.45;
    const n1 = this.addNeuron(cx - 220, cy - 80);
    const n2 = this.addNeuron(cx - 80, cy - 140);
    const n3 = this.addNeuron(cx + 80, cy - 80);
    const n4 = this.addNeuron(cx + 40, cy + 60);
    const n5 = this.addNeuron(cx - 140, cy + 100, true);
    this.addSynapse(n1, n2, 0.7, 0.3);
    this.addSynapse(n2, n3, 0.65, 0.3);
    this.addSynapse(n3, n4, 0.7, 0.35);
    this.addSynapse(n4, n5, 0.6, 0.4);
    this.addSynapse(n5, n2, 0.5, 0.4);
    this.addSynapse(n4, n1, 0.3, 0.5);
    this.selected_neuron = n1;
  }
  update(dt) {
    if (!this.running) return [];
    dt *= this.sim_speed;
    this.sim_time += dt;
    applyDiseaseEffects(this, this.disease_mode, dt);
    for (const s of this.synapses) s.update(this.sim_time);
    const fired = [];
    for (const n of this.neurons) if (n.update(dt, this.sim_time, this.rng)) fired.push(n);
    for (const n of fired) for (const s of this.synapsesFrom(n)) s.sendSignal(this.sim_time);
    if (this.learning_enabled) for (const s of this.synapses) s.applyHebbian(dt);
    this._statsAccumTimer += dt;
    if (this._statsAccumTimer >= this._statsInterval) {
      this._statsAccumTimer = 0.0;
      this._recordStats(fired.length);
    }
    return fired;
  }
  _recordStats(firedCount) {
    const push = (arr, val) => { arr.push(val); if (arr.length > STATS_HISTORY_LENGTH) arr.shift(); };
    push(this.time_history, this.sim_time);
    push(this.firing_count_history, firedCount);
    let avgStrength = 0.0;
    if (this.synapses.length) avgStrength = this.synapses.reduce((a, s) => a + s.strength, 0) / this.synapses.length;
    push(this.avg_strength_history, avgStrength);
    let activity = 0.0;
    if (this.neurons.length) {
      const active = this.neurons.filter((n) => n.recentFiringRate(this.sim_time, 1.0) > 0).length;
      activity = active / this.neurons.length;
    }
    push(this.activity_history, activity);
  }
  neuronAt(x, y) {
    for (let i = this.neurons.length - 1; i >= 0; i--) if (this.neurons[i].containsPoint(x, y)) return this.neurons[i];
    return null;
  }
  synapseNear(x, y, tolerance = 6) {
    for (const s of this.synapses) if (_pointSegmentDistance(x, y, s.pre.x, s.pre.y, s.post.x, s.post.y) <= tolerance) return s;
    return null;
  }
}
function _pointSegmentDistance(px, py, ax, ay, bx, by) {
  const dx = bx - ax, dy = by - ay;
  const lengthSq = dx * dx + dy * dy;
  if (lengthSq === 0) return Math.hypot(px - ax, py - ay);
  let t = ((px - ax) * dx + (py - ay) * dy) / lengthSq;
  t = Math.max(0, Math.min(1, t));
  return Math.hypot(px - (ax + t * dx), py - (ay + t * dy));
}

/* =========================================================================
   TOOLTIPS (concept text for canvas neuron hover)
   ========================================================================= */
const CONCEPTS = {
  excitatory: "Excitatory neuron: releases neurotransmitters that push the receiving neuron's potential UP, toward threshold.",
  inhibitory: "Inhibitory neuron: releases neurotransmitters that push the receiving neuron's potential DOWN, away from threshold.",
};

/* =========================================================================
   APP — canvas rendering, UI wiring, interaction, mini-charts
   ========================================================================= */
const PALETTE = {
  bg: "#0a0c11", canvasBg: "#10131a", grid: "#181e28",
  exc: "#4fd1c5", excFire: "#dcfffa",
  inh: "#e89a54", inhFire: "#ffdeb3",
  refractoryTint: "#3c424e",
  synExc: "#3a646e", synInh: "#6e4e3a",
  pulse: "#4fd1c5",
  text: "#a0acbe",
  selectRing: "#4fd1c5",
};

const simCanvas = document.getElementById("sim");
const simCtx = simCanvas.getContext("2d");
const wrap = document.getElementById("canvasWrap");
const statusBar = document.getElementById("statusBar");
const tooltip = document.getElementById("tooltip");

const network = new Network(42);
let dpr = Math.max(1, window.devicePixelRatio || 1);
let W = 0, H = 0; // logical (CSS) size of sim canvas
let glowCache = new Map();

// Pan (camera) offset in world->screen pixels, like dragging a map around.
let panX = 0, panY = 0;
let isPanning = false;
let panStart = null; // { x, y, panX0, panY0 }

function resizeCanvas() {
  const rect = wrap.getBoundingClientRect();
  W = rect.width; H = rect.height;
  dpr = Math.max(1, window.devicePixelRatio || 1);
  simCanvas.width = W * dpr; simCanvas.height = H * dpr;
  simCtx.setTransform(dpr, 0, 0, dpr, 0, 0);
}

function drawGrid() {
  simCtx.fillStyle = PALETTE.canvasBg;
  simCtx.fillRect(-panX, -panY, W, H);
  simCtx.strokeStyle = PALETTE.grid;
  simCtx.lineWidth = 1;
  const step = 40;
  // Visible world-space range given the current pan offset
  const xMin = -panX, xMax = W - panX;
  const yMin = -panY, yMax = H - panY;
  const startX = Math.floor(xMin / step) * step;
  const startY = Math.floor(yMin / step) * step;
  simCtx.beginPath();
  for (let x = startX; x <= xMax; x += step) { simCtx.moveTo(x + 0.5, yMin); simCtx.lineTo(x + 0.5, yMax); }
  for (let y = startY; y <= yMax; y += step) { simCtx.moveTo(xMin, y + 0.5); simCtx.lineTo(xMax, y + 0.5); }
  simCtx.stroke();
}

function initDemo() {
  network.buildDefaultDemo(W, H * 0.9);
}

/* ---------------- interaction state ---------------- */
let placingNeuron = false;
let newNeuronInhibitory = false;
let draggingSynapseFrom = null;
let dragMousePos = null; // world-space
let draggingNeuron = null;
let hoverNeuron = null;
let lastClickTime = 0;
let lastClickNeuron = null;

function localPos(evt) {
  const rect = simCanvas.getBoundingClientRect();
  return [evt.clientX - rect.left, evt.clientY - rect.top];
}
// Screen (canvas-relative) coords -> world coords, accounting for pan.
function toWorld(pos) {
  return [pos[0] - panX, pos[1] - panY];
}
function updateCursor() {
  if (isPanning) simCanvas.style.cursor = "grabbing";
  else if (hoverNeuron) simCanvas.style.cursor = "pointer";
  else simCanvas.style.cursor = "grab";
}

simCanvas.addEventListener("contextmenu", (e) => e.preventDefault());

simCanvas.addEventListener("mousedown", (e) => {
  // Middle-click drags the view no matter what's underneath (standard map UX).
  if (e.button === 1) {
    e.preventDefault();
    isPanning = true;
    panStart = { x: e.clientX, y: e.clientY, panX0: panX, panY0: panY };
    updateCursor();
    return;
  }

  const screenPos = localPos(e);
  const [wx, wy] = toWorld(screenPos);

  if (placingNeuron && e.button === 0) {
    const n = network.addNeuron(wx, wy, newNeuronInhibitory);
    network.selected_neuron = n;
    placingNeuron = false;
    updateStatus();
    return;
  }

  const neuron = network.neuronAt(wx, wy);

  if (e.button === 0) {
    if (neuron) {
      const now = performance.now();
      if (neuron === lastClickNeuron && now - lastClickTime < 350) {
        network.stimulate(neuron);
      }
      lastClickTime = now; lastClickNeuron = neuron;
      network.selected_neuron = neuron;
      draggingSynapseFrom = neuron;
      dragMousePos = [wx, wy];
    } else {
      // Empty space: start panning the view, like dragging a map.
      isPanning = true;
      panStart = { x: e.clientX, y: e.clientY, panX0: panX, panY0: panY };
      updateCursor();
    }
  } else if (e.button === 2) {
    if (neuron) {
      draggingNeuron = neuron;
    } else {
      const syn = network.synapseNear(wx, wy);
      if (syn) network.removeSynapse(syn);
    }
  }
});

window.addEventListener("mouseup", (e) => {
  if (e.button === 1 || (e.button === 0 && isPanning)) {
    isPanning = false;
    panStart = null;
    updateCursor();
  }
  if (e.button === 0 && draggingSynapseFrom) {
    const rect = simCanvas.getBoundingClientRect();
    if (e.clientX >= rect.left && e.clientX <= rect.right && e.clientY >= rect.top && e.clientY <= rect.bottom) {
      const [wx, wy] = toWorld(localPos(e));
      const target = network.neuronAt(wx, wy);
      if (target && target !== draggingSynapseFrom) {
        network.addSynapse(draggingSynapseFrom, target, network.default_synapse_strength, network.default_signal_delay);
      }
    }
    draggingSynapseFrom = null;
    dragMousePos = null;
  }
  if (e.button === 2) draggingNeuron = null;
});

window.addEventListener("mousemove", (e) => {
  const rect = simCanvas.getBoundingClientRect();
  const inside = e.clientX >= rect.left && e.clientX <= rect.right && e.clientY >= rect.top && e.clientY <= rect.bottom;

  if (isPanning && panStart) {
    panX = panStart.panX0 + (e.clientX - panStart.x);
    panY = panStart.panY0 + (e.clientY - panStart.y);
  }

  const [lx, ly] = [e.clientX - rect.left, e.clientY - rect.top];
  const [wx, wy] = toWorld([lx, ly]);

  if (draggingSynapseFrom) dragMousePos = [wx, wy];
  if (draggingNeuron && inside) {
    draggingNeuron.x = wx;
    draggingNeuron.y = wy;
  }

  hoverNeuron = null;
  tooltip.style.display = "none";
  if (inside && !isPanning) {
    const n = network.neuronAt(wx, wy);
    if (n) {
      hoverNeuron = n;
      const kind = n.inhibitory ? "inhibitory" : "excitatory";
      const state = n.inRefractory() ? "refractory" : (n.is_firing ? "firing" : "resting");
      tooltip.innerHTML = `<b>${n.inhibitory ? "Inhibitory" : "Excitatory"} neuron #${n.id}</b> (${state})<br>` +
        `V = ${n.v.toFixed(1)} mV &nbsp;·&nbsp; fires: ${n.fire_count}<br>${CONCEPTS[kind]}`;
      tooltip.style.left = (e.clientX + 16) + "px";
      tooltip.style.top = (e.clientY + 16) + "px";
      tooltip.style.display = "block";
    }
  }
  updateCursor();
});

window.addEventListener("keydown", (e) => {
  if (e.key === "Delete" || e.key === "Backspace") {
    if (document.activeElement && document.activeElement.tagName === "INPUT") return;
    if (network.selected_neuron) network.removeNeuron(network.selected_neuron);
    updateStatus();
  } else if (e.code === "Space") {
    if (document.activeElement && (document.activeElement.tagName === "INPUT" || document.activeElement.tagName === "BUTTON")) return;
    e.preventDefault();
    network.running = !network.running;
    syncTransportButtons();
  }
});

/* ---------------- drawing ---------------- */
function lerpColor(hex1, hex2, t) {
  t = Math.max(0, Math.min(1, t));
  const c1 = hexToRgb(hex1), c2 = hexToRgb(hex2);
  const r = Math.round(c1[0] + (c2[0] - c1[0]) * t);
  const g = Math.round(c1[1] + (c2[1] - c1[1]) * t);
  const b = Math.round(c1[2] + (c2[2] - c1[2]) * t);
  return `rgb(${r},${g},${b})`;
}
function hexToRgb(hex) {
  const h = hex.replace("#", "");
  return [parseInt(h.substr(0, 2), 16), parseInt(h.substr(2, 2), 16), parseInt(h.substr(4, 2), 16)];
}

function getGlow(radius, color) {
  const key = radius + "_" + color;
  if (glowCache.has(key)) return glowCache.get(key);
  const size = radius * 4 * dpr;
  const c = document.createElement("canvas");
  c.width = size; c.height = size;
  const gctx = c.getContext("2d");
  const grad = gctx.createRadialGradient(size / 2, size / 2, 0, size / 2, size / 2, size / 2);
  grad.addColorStop(0, hexToRgba(color, 0.35));
  grad.addColorStop(1, hexToRgba(color, 0));
  gctx.fillStyle = grad;
  gctx.beginPath();
  gctx.arc(size / 2, size / 2, size / 2, 0, Math.PI * 2);
  gctx.fill();
  glowCache.set(key, c);
  return c;
}
function hexToRgba(hex, a) {
  const [r, g, b] = hexToRgb(hex);
  return `rgba(${r},${g},${b},${a})`;
}

function drawScene() {
  drawGrid();

  simCtx.save();
  simCtx.translate(panX, panY);

  // synapses
  for (const s of network.synapses) {
    const color = s.isInhibitory ? PALETTE.synInh : PALETTE.synExc;
    simCtx.strokeStyle = color;
    simCtx.lineWidth = Math.max(1, 1 + s.strength * 4);
    simCtx.beginPath();
    simCtx.moveTo(s.pre.x, s.pre.y);
    simCtx.lineTo(s.post.x, s.post.y);
    simCtx.stroke();

    for (const frac of s.travelingPositions(network.sim_time)) {
      const px = s.pre.x + (s.post.x - s.pre.x) * frac;
      const py = s.pre.y + (s.post.y - s.pre.y) * frac;
      simCtx.fillStyle = PALETTE.pulse;
      simCtx.beginPath();
      simCtx.arc(px, py, 4.5, 0, Math.PI * 2);
      simCtx.fill();
    }
  }

  if (draggingSynapseFrom && dragMousePos) {
    simCtx.strokeStyle = "rgba(150,150,150,0.8)";
    simCtx.lineWidth = 2;
    simCtx.beginPath();
    simCtx.moveTo(draggingSynapseFrom.x, draggingSynapseFrom.y);
    simCtx.lineTo(dragMousePos[0], dragMousePos[1]);
    simCtx.stroke();
  }

  for (const n of network.neurons) drawNeuron(n);

  simCtx.restore();

  // status bar text
  statusBar.innerHTML =
    `<span>t=${network.sim_time.toFixed(1)}s</span>` +
    `<span class="tag ${network.running ? "on" : ""}">${network.running ? "RUNNING" : "PAUSED"}</span>` +
    `<span>Disease: <span class="on">${network.disease_mode}</span></span>` +
    `<span>Learning: <span class="${network.learning_enabled ? "on" : ""}">${network.learning_enabled ? "ON" : "OFF"}</span></span>`;
}

function drawNeuron(n) {
  const base = n.inhibitory ? PALETTE.inh : PALETTE.exc;
  const fireColor = n.inhibitory ? PALETTE.inhFire : PALETTE.excFire;
  let color, radius;

  if (n.is_firing) {
    const flashRatio = n.fire_flash_timer / FIRE_FLASH_DURATION;
    color = lerpColor(base, fireColor, flashRatio);
    radius = n.radius + 4 * flashRatio;
    const glow = getGlow(n.radius + 4, fireColor);
    const gs = glow.width / dpr;
    simCtx.drawImage(glow, n.x - gs / 2, n.y - gs / 2, gs, gs);
  } else if (n.inRefractory()) {
    color = lerpColor(base, PALETTE.refractoryTint, 0.6);
    radius = n.radius;
  } else {
    const span = Math.max(1.0, (n.v_threshold + n.excitability_bias) - n.v_rest);
    const closeness = Math.max(0, Math.min(1, (n.v - n.v_rest) / span));
    color = lerpColor(base, fireColor, closeness * 0.35);
    radius = n.radius;
  }

  simCtx.fillStyle = color;
  simCtx.beginPath();
  simCtx.arc(n.x, n.y, radius, 0, Math.PI * 2);
  simCtx.fill();
  simCtx.strokeStyle = "#0a0a0e";
  simCtx.lineWidth = 2;
  simCtx.stroke();

  if (n === network.selected_neuron) {
    simCtx.strokeStyle = PALETTE.selectRing;
    simCtx.lineWidth = 2;
    simCtx.beginPath();
    simCtx.arc(n.x, n.y, radius + 5, 0, Math.PI * 2);
    simCtx.stroke();
  }

  simCtx.fillStyle = "#0f0f14";
  simCtx.font = "bold 13px -apple-system, Segoe UI, sans-serif";
  simCtx.textAlign = "center";
  simCtx.textBaseline = "middle";
  simCtx.fillText(n.inhibitory ? "\u2212" : "+", n.x, n.y + 1);
}

/* ---------------- mini charts ---------------- */
const chartCanvases = {
  potential: document.getElementById("gPotential"),
  firing: document.getElementById("gFiring"),
  strength: document.getElementById("gStrength"),
  activity: document.getElementById("gActivity"),
};
function fitChartCanvas(c) {
  const rect = c.getBoundingClientRect();
  c.width = rect.width * dpr; c.height = rect.height * dpr;
  const ctx = c.getContext("2d");
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  return { ctx, w: rect.width, h: rect.height };
}

function drawLineChart(canvas, data, opts = {}) {
  const { ctx, w, h } = fitChartCanvas(canvas);
  ctx.clearRect(0, 0, w, h);
  if (!data.length) {
    ctx.fillStyle = "#4a5468"; ctx.font = "11px sans-serif"; ctx.textAlign = "center";
    ctx.fillText(opts.emptyText || "no data", w / 2, h / 2);
    return;
  }
  const min = opts.min ?? Math.min(...data);
  const max = opts.max ?? Math.max(...data);
  const range = (max - min) || 1;
  const pad = 4;

  if (opts.fill) {
    ctx.beginPath();
    ctx.moveTo(0, h - pad);
    data.forEach((v, i) => {
      const x = (i / (data.length - 1 || 1)) * w;
      const y = h - pad - ((v - min) / range) * (h - pad * 2);
      ctx.lineTo(x, y);
    });
    ctx.lineTo(w, h - pad);
    ctx.closePath();
    ctx.fillStyle = opts.fillColor || "rgba(79,209,197,0.25)";
    ctx.fill();
  }

  ctx.beginPath();
  data.forEach((v, i) => {
    const x = (i / (data.length - 1 || 1)) * w;
    const y = h - pad - ((v - min) / range) * (h - pad * 2);
    if (i === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
  });
  ctx.strokeStyle = opts.color || "#4fd1c5";
  ctx.lineWidth = 1.4;
  ctx.stroke();

  if (opts.hline !== undefined) {
    const y = h - pad - ((opts.hline - min) / range) * (h - pad * 2);
    ctx.strokeStyle = opts.hlineColor || "#e89a54";
    ctx.setLineDash([3, 3]);
    ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(w, y); ctx.stroke();
    ctx.setLineDash([]);
  }
}

function drawBarChart(canvas, data, opts = {}) {
  const { ctx, w, h } = fitChartCanvas(canvas);
  ctx.clearRect(0, 0, w, h);
  if (!data.length) return;
  const max = Math.max(1, ...data) * 1.15;
  const barW = w / data.length;
  ctx.fillStyle = opts.color || "#ffd166";
  data.forEach((v, i) => {
    const barH = (v / max) * (h - 4);
    ctx.fillRect(i * barW, h - barH, Math.max(1, barW - 1), barH);
  });
}

function renderCharts() {
  const n = network.selected_neuron;
  if (n && n.history.length > 1) {
    drawLineChart(chartCanvases.potential, n.history, {
      min: Math.min(n.v_reset, n.v_rest) - 15,
      max: n.v_threshold + 20,
      hline: n.v_threshold + n.excitability_bias,
      color: "#4fd1c5",
    });
  } else {
    drawLineChart(chartCanvases.potential, [], { emptyText: "no neuron selected" });
  }
  drawBarChart(chartCanvases.firing, network.firing_count_history, { color: "#ffd166" });
  drawLineChart(chartCanvases.strength, network.avg_strength_history, { min: 0, max: 1.05, color: "#9b8bff" });
  drawLineChart(chartCanvases.activity, network.activity_history, { min: 0, max: 1.05, color: "#4fd1c5", fill: true });
}

/* ---------------- UI wiring ---------------- */
const el = (id) => document.getElementById(id);

function updateStatus() {
  el("statusLine").textContent = `Neurons: ${network.neurons.length}   Synapses: ${network.synapses.length}`;
}
function syncTransportButtons() {
  el("btnStart").classList.toggle("primary", network.running);
}

el("btnStart").addEventListener("click", () => { network.running = true; syncTransportButtons(); });
el("btnPause").addEventListener("click", () => { network.running = false; syncTransportButtons(); });
el("btnReset").addEventListener("click", () => { network.resetDynamics(); });

el("sldThreshold").addEventListener("input", (e) => {
  network.default_threshold = parseFloat(e.target.value);
  for (const n of network.neurons) n.v_threshold = network.default_threshold;
  el("valThreshold").textContent = network.default_threshold.toFixed(0);
});
el("sldWeight").addEventListener("input", (e) => {
  network.default_synapse_strength = parseFloat(e.target.value);
  el("valWeight").textContent = network.default_synapse_strength.toFixed(2);
});
el("sldDelay").addEventListener("input", (e) => {
  network.default_signal_delay = parseFloat(e.target.value);
  el("valDelay").textContent = network.default_signal_delay.toFixed(2);
});
el("sldLR").addEventListener("input", (e) => {
  network.learning_rate = parseFloat(e.target.value);
  for (const s of network.synapses) s.learning_rate = network.learning_rate;
  el("valLR").textContent = network.learning_rate.toFixed(3);
});
el("sldSpeed").addEventListener("input", (e) => {
  network.sim_speed = parseFloat(e.target.value);
  el("valSpeed").textContent = network.sim_speed.toFixed(1) + "x";
});

el("btnLearning").addEventListener("click", () => {
  network.learning_enabled = !network.learning_enabled;
  el("btnLearning").textContent = "Learning: " + (network.learning_enabled ? "ON" : "OFF");
  el("btnLearning").classList.toggle("toggle-on", network.learning_enabled);
});
el("btnNeuronType").addEventListener("click", () => {
  newNeuronInhibitory = !newNeuronInhibitory;
  el("btnNeuronType").textContent = "New: " + (newNeuronInhibitory ? "Inhibitory" : "Excitatory");
  el("btnNeuronType").classList.toggle("toggle-on", newNeuronInhibitory);
});

el("selDisease").addEventListener("change", (e) => {
  network.disease_mode = e.target.value;
  el("diseaseDesc").textContent = Diseases.DESCRIPTIONS[e.target.value] || "";
});
el("diseaseDesc").textContent = Diseases.DESCRIPTIONS[Diseases.HEALTHY];

el("btnAddNeuron").addEventListener("click", () => { placingNeuron = true; });
el("btnRemoveNeuron").addEventListener("click", () => {
  if (network.selected_neuron) network.removeNeuron(network.selected_neuron);
  updateStatus();
});
el("btnStimulate").addEventListener("click", () => { network.stimulate(network.selected_neuron); });

document.getElementById("recenterBtn").addEventListener("click", () => {
  panX = 0; panY = 0;
});

/* ---------------- main loop ---------------- */
let lastT = performance.now();
let chartTimer = 0;
const CHART_INTERVAL = 300; // ms

function loop(t) {
  const dt = Math.min(0.05, (t - lastT) / 1000);
  lastT = t;

  network.update(dt);
  drawScene();
  updateStatus();

  chartTimer += (t - (loop._lastT || t));
  loop._lastT = t;
  chartTimer += 0; // (kept simple; chart redraw throttled below)
  if (!loop._chartAcc) loop._chartAcc = 0;
  loop._chartAcc += dt * 1000;
  if (loop._chartAcc >= CHART_INTERVAL) {
    loop._chartAcc = 0;
    renderCharts();
  }

  requestAnimationFrame(loop);
}

window.addEventListener("resize", () => {
  resizeCanvas();
});

resizeCanvas();
initDemo();
updateStatus();
renderCharts();
requestAnimationFrame(loop);
</script>
</body>
</html>
