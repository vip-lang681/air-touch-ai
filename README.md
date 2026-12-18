# air-touch-ai
AI Hand Gesture Control for iPhone
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="theme-color" content="#05070d">
<title>AIR TOUCH AI</title>
<style>
  :root {
    --bg: #05070d;
    --panel: rgba(255,255,255,0.06);
    --panel-border: rgba(255,255,255,0.12);
    --text: #eaf2ff;
    --muted: #7f8ba3;
    --left: #00e5ff;
    --right: #ff2bd6;
    --ok: #35ff9a;
  }
  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  html, body {
    margin: 0; padding: 0; min-height: 100%;
    background: radial-gradient(1200px 600px at 50% -10%, #12204a 0%, var(--bg) 60%) fixed;
    color: var(--text);
    font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", "Helvetica Neue", Arial, sans-serif;
    -webkit-text-size-adjust: 100%;
  }
  body {
    padding: env(safe-area-inset-top, 0px) env(safe-area-inset-right, 0px) env(safe-area-inset-bottom, 0px) env(safe-area-inset-left, 0px);
  }
  .app { max-width: 720px; margin: 0 auto; padding: 14px 14px 28px; }

  header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 12px; }
  .brand { display: flex; align-items: center; gap: 10px; }
  .logo {
    width: 30px; height: 30px; border-radius: 9px;
    background: conic-gradient(from 210deg, var(--left), var(--right), var(--left));
    box-shadow: 0 0 18px rgba(0,229,255,0.45);
    position: relative;
  }
  .logo::after { content: ""; position: absolute; inset: 7px; border-radius: 50%; background: var(--bg); }
  h1 { font-size: 19px; letter-spacing: 2.5px; margin: 0; font-weight: 800; }
  h1 span { color: var(--left); }
  .fps {
    font-size: 12px; color: var(--muted); padding: 5px 10px; border-radius: 999px;
    border: 1px solid var(--panel-border); background: var(--panel);
    font-variant-numeric: tabular-nums;
  }

  .stage {
    position: relative; width: 100%; aspect-ratio: 4 / 3; max-height: 62vh;
    margin: 0 auto; border-radius: 20px; overflow: hidden; background: #000;
    border: 1px solid var(--panel-border);
    box-shadow: 0 10px 40px rgba(0,0,0,0.55), 0 0 0 1px rgba(0,229,255,0.08);
  }
  .stage video, .stage canvas {
    position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; display: block;
  }
  .stage.mirror video, .stage.mirror canvas { transform: scaleX(-1); }
  .stage video { background: #000; }

  .overlay {
    position: absolute; inset: 0; display: flex; flex-direction: column;
    align-items: center; justify-content: center; text-align: center; padding: 24px; gap: 8px;
    background: rgba(5,7,13,0.78);
    -webkit-backdrop-filter: blur(6px); backdrop-filter: blur(6px);
    z-index: 5;
  }
  .overlay.hidden { display: none; }
  .overlay h2 { margin: 0; font-size: 20px; }
  .overlay p { margin: 0; color: var(--muted); font-size: 14px; line-height: 1.45; max-width: 320px; }
  .overlay .err { color: #ff6b81; }

  .combo {
    position: absolute; left: 10px; right: 10px; bottom: 10px; z-index: 4;
    padding: 10px 12px; border-radius: 14px; text-align: center;
    background: rgba(5,7,13,0.62);
    -webkit-backdrop-filter: blur(8px); backdrop-filter: blur(8px);
    border: 1px solid var(--panel-border);
    font-weight: 800; font-size: 17px; letter-spacing: 1.2px;
  }
  .combo .l { color: var(--left); }
  .combo .r { color: var(--right); }
  .combo .plus { color: var(--muted); padding: 0 6px; }
  .combo .none { color: var(--muted); font-weight: 600; }

  .toast {
    position: absolute; top: 10px; left: 50%; transform: translateX(-50%);
    z-index: 4; display: flex; gap: 8px; flex-direction: column; align-items: center; pointer-events: none;
  }
  .toast div {
    padding: 6px 12px; border-radius: 999px; font-size: 13px; font-weight: 700; letter-spacing: 1px;
    background: rgba(5,7,13,0.7); border: 1px solid currentColor;
    -webkit-backdrop-filter: blur(6px); backdrop-filter: blur(6px);
    animation: pop 1.2s ease-out forwards;
  }
  @keyframes pop {
    0% { opacity: 0; transform: translateY(-6px) scale(0.96); }
    12% { opacity: 1; transform: translateY(0) scale(1); }
    80% { opacity: 1; }
    100% { opacity: 0; }
  }

  .hands { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 12px; }
  .hand-card {
    padding: 12px; border-radius: 16px; background: var(--panel);
    border: 1px solid var(--panel-border); transition: border-color .2s, box-shadow .2s;
  }
  .hand-card.left.active { border-color: var(--left); box-shadow: 0 0 18px rgba(0,229,255,0.25); }
  .hand-card.right.active { border-color: var(--right); box-shadow: 0 0 18px rgba(255,43,214,0.25); }
  .hc-head { display: flex; align-items: center; gap: 8px; margin-bottom: 8px; }
  .hc-head b { font-size: 13px; letter-spacing: 1.4px; }
  .dot { width: 10px; height: 10px; border-radius: 50%; background: #3a4358; flex: none; }
  .left .dot { --c: var(--left); }
  .right .dot { --c: var(--right); }
  .active .dot { background: var(--c); box-shadow: 0 0 10px var(--c); }
  .status { font-size: 11px; color: var(--muted); margin-left: auto; letter-spacing: .8px; }
  .active .status { color: var(--ok); }
  .row { display: flex; justify-content: space-between; gap: 8px; font-size: 13px; padding: 4px 0; border-top: 1px solid rgba(255,255,255,0.06); }
  .row span:first-child { color: var(--muted); }
  .row span:last-child { font-weight: 700; text-align: right; }
  .left .gesture { color: var(--left); }
  .right .gesture { color: var(--right); }

  .controls { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 12px; }
  button {
    appearance: none; -webkit-appearance: none; font: inherit; color: var(--text);
    padding: 13px 16px; border-radius: 14px; border: 1px solid var(--panel-border);
    background: var(--panel); font-weight: 700; font-size: 14px; letter-spacing: .6px;
    flex: 1 1 auto; min-width: 120px; cursor: pointer; touch-action: manipulation;
  }
  button.primary {
    background: linear-gradient(135deg, var(--left), #5b7cff 55%, var(--right));
    color: #04060c; border: none;
  }
  button:active { transform: scale(0.98); }
  button:disabled { opacity: .45; }

  .hint { margin-top: 12px; font-size: 12px; color: var(--muted); line-height: 1.5; text-align: center; }
</style>
</head>
<body>
<div class="app">
  <header>
    <div class="brand">
      <div class="logo"></div>
      <h1>AIR TOUCH <span>AI</span></h1>
    </div>
    <div class="fps" id="fps">-- FPS</div>
  </header>

  <div class="stage mirror" id="stage">
    <video id="video" playsinline webkit-playsinline muted autoplay></video>
    <canvas id="canvas"></canvas>
    <div class="toast" id="toast"></div>
    <div class="combo" id="combo"><span class="none">NO HANDS</span></div>
    <div class="overlay" id="overlay">
      <h2 id="ovTitle">Two-hand air touch</h2>
      <p id="ovText">Tap Start Camera, allow camera access, and show one or both hands.</p>
    </div>
  </div>

  <div class="hands">
    <div class="hand-card left" id="cardLeft">
      <div class="hc-head"><span class="dot"></span><b>LEFT HAND</b><span class="status" id="stLeft">NOT DETECTED</span></div>
      <div class="row"><span>Gesture</span><span class="gesture" id="gLeft">--</span></div>
      <div class="row"><span>Swipe</span><span id="swLeft">--</span></div>
    </div>
    <div class="hand-card right" id="cardRight">
      <div class="hc-head"><span class="dot"></span><b>RIGHT HAND</b><span class="status" id="stRight">NOT DETECTED</span></div>
      <div class="row"><span>Gesture</span><span class="gesture" id="gRight">--</span></div>
      <div class="row"><span>Swipe</span><span id="swRight">--</span></div>
    </div>
  </div>

  <div class="controls">
    <button class="primary" id="btnStart">Start Camera</button>
    <button id="btnFlip" disabled>Flip Camera</button>
    <button id="btnSwap" disabled>Swap L/R</button>
  </div>

  <div class="hint">Gestures: open palm, fist, pointing, peace, three, rock, thumbs up, pinch.<br>Swipe quickly with either hand. If left and right look reversed, tap Swap L/R.</div>
</div>

<script type="module">
  "use strict";

  const VERSION = "0.10.14";
  const MP_MODULE = "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@" + VERSION + "/+esm";
  const MP_WASM = "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@" + VERSION + "/wasm";
  const MODEL_URL = "https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task";

  const $ = (id) => document.getElementById(id);
  const video = $("video");
  const canvas = $("canvas");
  const ctx = canvas.getContext("2d");
  const stage = $("stage");
  const overlay = $("overlay");
  const ovTitle = $("ovTitle");
  const ovText = $("ovText");
  const comboEl = $("combo");
  const toastEl = $("toast");
  const fpsEl = $("fps");
  const btnStart = $("btnStart");
  const btnFlip = $("btnFlip");
  const btnSwap = $("btnSwap");

  const SIDES = ["Left", "Right"];
  const COLORS = {
    Left: { main: "#00e5ff", glow: "rgba(0,229,255,0.9)", soft: "rgba(0,229,255,0.25)" },
    Right: { main: "#ff2bd6", glow: "rgba(255,43,214,0.9)", soft: "rgba(255,43,214,0.25)" }
  };
  const UI = {
    Left: { card: $("cardLeft"), status: $("stLeft"), gesture: $("gLeft"), swipe: $("swLeft") },
    Right: { card: $("cardRight"), status: $("stRight"), gesture: $("gRight"), swipe: $("swRight") }
  };

  // 21-landmark hand skeleton
  const CONNECTIONS = [
    [0,1],[1,2],[2,3],[3,4],
    [0,5],[5,6],[6,7],[7,8],
    [5,9],[9,10],[10,11],[11,12],
    [9,13],[13,14],[14,15],[15,16],
    [13,17],[17,18],[18,19],[19,20],
    [0,17]
  ];
  const TIPS = [4, 8, 12, 16, 20];

  // Swipe tuning
  const SWIPE_WINDOW_MS = 400;
  const SWIPE_MIN_DIST = 0.22;
  const SWIPE_MIN_SPEED = 0.7;
  const SWIPE_COOLDOWN_MS = 700;
  const SWIPE_SHOW_MS = 1500;
  const TRAIL_LEN = 14;

  const state = {
    landmarker: null,
    delegate: "GPU",
    stream: null,
    facing: "user",
    running: false,
    swapHands: false,
    rafId: 0,
    lastVideoTime: -1,
    lastFrameStamp: 0,
    fpsFrames: 0,
    fpsStart: performance.now(),
    busy: false,
    hist: { Left: [], Right: [] },
    cooldown: { Left: 0, Right: 0 },
    trails: { Left: [], Right: [] },
    swipeUntil: { Left: 0, Right: 0 },
    shown: {
      Left: { status: "", gesture: "", swipe: "" },
      Right: { status: "", gesture: "", swipe: "" }
    },
    comboKey: "",
    detectFailures: 0
  };

  /* ---------- UI helpers ---------- */

  function showOverlay(title, text, isError) {
    ovTitle.textContent = title;
    ovText.textContent = text;
    ovText.className = isError ? "err" : "";
    overlay.classList.remove("hidden");
  }

  function hideOverlay() {
    overlay.classList.add("hidden");
  }

  function setText(side, key, value) {
    if (state.shown[side][key] === value) return;
    state.shown[side][key] = value;
    UI[side][key].textContent = value;
  }

  function setActive(side, active) {
    UI[side].card.classList.toggle("active", active);
    setText(side, "status", active ? "TRACKING" : "NOT DETECTED");
  }

  function pushToast(text, color) {
    const el = document.createElement("div");
    el.textContent = text;
    el.style.color = color;
    toastEl.appendChild(el);
    while (toastEl.children.length > 3) toastEl.removeChild(toastEl.firstChild);
    setTimeout(() => { if (el.parentNode) el.parentNode.removeChild(el); }, 1250);
  }

  function updateCombo(gL, gR) {
    const key = (gL || "") + "|" + (gR || "");
    if (key === state.comboKey) return;
    state.comboKey = key;
    comboEl.textContent = "";
    if (!gL && !gR) {
      const n = document.createElement("span");
      n.className = "none";
      n.textContent = "NO HANDS";
      comboEl.appendChild(n);
      return;
    }
    if (gL) {
      const a = document.createElement("span");
      a.className = "l";
      a.textContent = gL;
      comboEl.appendChild(a);
    }
    if (gL && gR) {
      const p = document.createElement("span");
      p.className = "plus";
      p.textContent = "+";
      comboEl.appendChild(p);
    }
    if (gR) {
      const b = document.createElement("span");
      b.className = "r";
      b.textContent = gR;
      comboEl.appendChild(b);
    }
  }

  /* ---------- Model + camera ---------- */

  async function createLandmarker(delegate) {
    const mod = await import(MP_MODULE);
    const fileset = await mod.FilesetResolver.forVisionTasks(MP_WASM);
    return mod.HandLandmarker.createFromOptions(fileset, {
      baseOptions: { modelAssetPath: MODEL_URL, delegate: delegate },
      runningMode: "VIDEO",
      numHands: 2,
      minHandDetectionConfidence: 0.6,
      minHandPresenceConfidence: 0.5,
      minTrackingConfidence: 0.5
    });
  }

  async function loadModel() {
    if (state.landmarker) return;
    try {
      state.landmarker = await createLandmarker("GPU");
      state.delegate = "GPU";
    } catch (e) {
      console.warn("GPU delegate failed, using CPU", e);
      state.landmarker = await createLandmarker("CPU");
      state.delegate = "CPU";
    }
  }

  function stopStream() {
    if (state.stream) {
      state.stream.getTracks().forEach((t) => t.stop());
      state.stream = null;
    }
    video.srcObject = null;
  }

  async function startCamera() {
    stopStream();
    if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
      throw new Error("Camera is not available. Open the page over HTTPS in Safari.");
    }
    state.stream = await navigator.mediaDevices.getUserMedia({
      video: {
        facingMode: { ideal: state.facing },
        width: { ideal: 640 },
        height: { ideal: 480 }
      },
      audio: false
    });
    video.srcObject = state.stream;
    await new Promise((resolve) => {
      if (video.readyState >= 1) return resolve();
      video.onloadedmetadata = () => resolve();
    });
    await video.play();
    canvas.width = video.videoWidth || 640;
    canvas.height = video.videoHeight || 480;
    if (video.videoWidth && video.videoHeight) {
      stage.style.aspectRatio = video.videoWidth + " / " + video.videoHeight;
    }
    stage.classList.toggle("mirror", state.facing === "user");
    state.lastVideoTime = -1;
    resetTracking();
  }

  function resetTracking() {
    SIDES.forEach((s) => {
      state.hist[s] = [];
      state.trails[s] = [];
      state.cooldown[s] = 0;
    });
  }

  async function start() {
    btnStart.disabled = true;
    try {
      showOverlay("Loading hand model", "This takes a few seconds the first time.", false);
      await loadModel();
      showOverlay("Starting camera", "Allow camera access when Safari asks.", false);
      await startCamera();
      hideOverlay();
      state.running = true;
      btnStart.textContent = "Stop Camera";
      btnFlip.disabled = false;
      btnSwap.disabled = false;
      cancelAnimationFrame(state.rafId);
      state.rafId = requestAnimationFrame(loop);
    } catch (err) {
      console.error(err);
      state.running = false;
      stopStream();
      let msg = (err && err.message) ? err.message : String(err);
      if (err && err.name === "NotAllowedError") {
        msg = "Camera access was denied. In iPhone Settings > Safari > Camera, allow access, then reload.";
      }
      showOverlay("Could not start", msg, true);
      btnStart.textContent = "Start Camera";
    } finally {
      btnStart.disabled = false;
    }
  }

  function stop() {
    state.running = false;
    cancelAnimationFrame(state.rafId);
    stopStream();
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    resetTracking();
    SIDES.forEach((s) => {
      setActive(s, false);
      setText(s, "gesture", "--");
      setText(s, "swipe", "--");
    });
    updateCombo(null, null);
    fpsEl.textContent = "-- FPS";
    btnStart.textContent = "Start Camera";
    btnFlip.disabled = true;
    btnSwap.disabled = true;
    showOverlay("Camera stopped", "Tap Start Camera to track your hands again.", false);
  }

  /* ---------- Geometry + gestures ---------- */

  function makeDist(lm) {
    const w = canvas.width || 640;
    const h = canvas.height || 480;
    return function (a, b) {
      return Math.hypot((lm[a].x - lm[b].x) * w, (lm[a].y - lm[b].y) * h);
    };
  }

  function classify(lm) {
    const d = makeDist(lm);
    const size = Math.max(d(0, 9), 1e-6);

    const ext = {
      index: d(8, 0) > d(6, 0) * 1.1,
      middle: d(12, 0) > d(10, 0) * 1.1,
      ring: d(16, 0) > d(14, 0) * 1.1,
      pinky: d(20, 0) > d(18, 0) * 1.1
    };
    const thumbOut = d(4, 17) > d(3, 17) * 1.05 && d(4, 5) > size * 0.45;
    const count = (ext.index ? 1 : 0) + (ext.middle ? 1 : 0) + (ext.ring ? 1 : 0) + (ext.pinky ? 1 : 0);

    // Pinch: thumb tip close to index tip while the other fingers are not all open
    if (d(4, 8) < size * 0.32 && !(ext.middle && ext.ring && ext.pinky)) return "PINCH";

    if (count === 4) return "OPEN PALM";

    if (count === 0) {
      const thumbUp = thumbOut && lm[4].y < lm[0].y - (size / (canvas.height || 480)) * 0.6;
      return thumbUp ? "THUMBS UP" : "FIST";
    }

    if (ext.index && !ext.middle && !ext.ring && !ext.pinky) return "POINTING";
    if (ext.index && ext.middle && !ext.ring && !ext.pinky) return "PEACE";
    if (ext.index && !ext.middle && !ext.ring && ext.pinky) return "ROCK";
    if (ext.index && ext.middle && ext.ring && !ext.pinky) return "THREE";
    return "HAND";
  }

  /* ---------- Handedness ---------- */

  function assignSides(result) {
    const out = { Left: null, Right: null };
    const landmarks = result.landmarks || [];
    const handed = result.handednesses || result.handedness || [];
    const mirrored = state.facing === "user";
    const items = [];

    for (let i = 0; i < landmarks.length; i++) {
      const cat = handed[i] && handed[i][0] ? handed[i][0].categoryName : "Right";
      // The model reports handedness as if the image were mirrored, so the real hand is the opposite.
      let side = cat === "Left" ? "Right" : "Left";
      if (state.swapHands) side = side === "Left" ? "Right" : "Left";
      const wristX = mirrored ? 1 - landmarks[i][0].x : landmarks[i][0].x;
      items.push({ lm: landmarks[i], side: side, x: wristX });
    }

    if (items.length === 1) {
      out[items[0].side] = items[0].lm;
    } else if (items.length >= 2) {
      let a = items[0];
      let b = items[1];
      if (a.side === b.side) {
        // Both hands got the same label: split by position on screen
        const leftmost = a.x <= b.x ? a : b;
        const rightmost = a.x <= b.x ? b : a;
        leftmost.side = "Left";
        rightmost.side = "Right";
      }
      out[a.side] = a.lm;
      out[b.side] = b.lm;
    }
    return out;
  }

  /* ---------- Swipes ---------- */

  function trackSwipe(side, lm, now) {
    const mirrored = state.facing === "user";
    const x = mirrored ? 1 - lm[9].x : lm[9].x;
    const y = lm[9].y;
    const hist = state.hist[side];
    hist.push({ t: now, x: x, y: y });
    while (hist.length && now - hist[0].t > SWIPE_WINDOW_MS) hist.shift();
    if (hist.length < 4 || now < state.cooldown[side]) return null;

    const first = hist[0];
    const last = hist[hist.length - 1];
    const dt = (last.t - first.t) / 1000;
    if (dt < 0.1) return null;
    const dx = last.x - first.x;
    const dy = last.y - first.y;
    const ax = Math.abs(dx);
    const ay = Math.abs(dy);
    const dist = Math.max(ax, ay);
    if (dist < SWIPE_MIN_DIST || dist / dt < SWIPE_MIN_SPEED) return null;

    let dir;
    if (ax >= ay * 1.5) dir = dx > 0 ? "RIGHT" : "LEFT";
    else if (ay >= ax * 1.5) dir = dy > 0 ? "DOWN" : "UP";
    else return null;

    state.cooldown[side] = now + SWIPE_COOLDOWN_MS;
    state.hist[side] = [];
    return dir;
  }

  const ARROWS = { LEFT: "\u2190", RIGHT: "\u2192", UP: "\u2191", DOWN: "\u2193" };

  /* ---------- Drawing ---------- */

  function drawHand(side, lm, gesture) {
    const w = canvas.width;
    const h = canvas.height;
    const c = COLORS[side];

    ctx.save();
    ctx.lineCap = "round";
    ctx.lineJoin = "round";

    ctx.strokeStyle = c.main;
    ctx.lineWidth = 3;
    ctx.shadowColor = c.glow;
    ctx.shadowBlur = 8;
    ctx.beginPath();
    for (let i = 0; i < CONNECTIONS.length; i++) {
      const a = lm[CONNECTIONS[i][0]];
      const b = lm[CONNECTIONS[i][1]];
      ctx.moveTo(a.x * w, a.y * h);
      ctx.lineTo(b.x * w, b.y * h);
    }
    ctx.stroke();

    ctx.shadowBlur = 0;
    for (let i = 0; i < 21; i++) {
      const isTip = TIPS.indexOf(i) !== -1;
      ctx.beginPath();
      ctx.fillStyle = isTip ? "#ffffff" : c.main;
      ctx.arc(lm[i].x * w, lm[i].y * h, isTip ? 5 : 3.5, 0, Math.PI * 2);
      ctx.fill();
      if (isTip) {
        ctx.beginPath();
        ctx.strokeStyle = c.main;
        ctx.lineWidth = 2;
        ctx.arc(lm[i].x * w, lm[i].y * h, 8, 0, Math.PI * 2);
        ctx.stroke();
      }
    }

    // Index fingertip trail + cursor
    const tip = { x: lm[8].x * w, y: lm[8].y * h };
    const trail = state.trails[side];
    trail.push(tip);
    while (trail.length > TRAIL_LEN) trail.shift();
    for (let i = 1; i < trail.length; i++) {
      ctx.beginPath();
      ctx.strokeStyle = c.soft;
      ctx.lineWidth = (i / trail.length) * 8;
      ctx.moveTo(trail[i - 1].x, trail[i - 1].y);
      ctx.lineTo(trail[i].x, trail[i].y);
      ctx.stroke();
    }
    ctx.beginPath();
    ctx.fillStyle = c.soft;
    ctx.arc(tip.x, tip.y, gesture === "PINCH" ? 12 : 18, 0, Math.PI * 2);
    ctx.fill();

    ctx.restore();
  }

  /* ---------- Main loop ---------- */

  function process(result, now) {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    const hands = assignSides(result);
    const gestures = { Left: null, Right: null };

    SIDES.forEach((side) => {
      const lm = hands[side];
      if (!lm) {
        state.hist[side] = [];
        state.trails[side] = [];
        setActive(side, false);
        setText(side, "gesture", "--");
        if (now > state.swipeUntil[side]) setText(side, "swipe", "--");
        return;
      }

      const g = classify(lm);
      gestures[side] = g;
      drawHand(side, lm, g);
      setActive(side, true);
      setText(side, "gesture", g);

      const dir = trackSwipe(side, lm, now);
      if (dir) {
        const label = ARROWS[dir] + " " + dir;
        setText(side, "swipe", label);
        state.swipeUntil[side] = now + SWIPE_SHOW_MS;
        pushToast(side.toUpperCase() + " HAND  " + label, COLORS[side].main);
      } else if (now > state.swipeUntil[side]) {
        setText(side, "swipe", "--");
      }
    });

    updateCombo(gestures.Left, gestures.Right);
  }

  function updateFps(now) {
    state.fpsFrames++;
    const elapsed = now - state.fpsStart;
    if (elapsed >= 1000) {
      fpsEl.textContent = Math.round((state.fpsFrames * 1000) / elapsed) + " FPS";
      state.fpsFrames = 0;
      state.fpsStart = now;
    }
  }

  async function fallbackToCpu() {
    if (state.busy) return;
    state.busy = true;
    try {
      if (state.landmarker && state.landmarker.close) state.landmarker.close();
      state.landmarker = await createLandmarker("CPU");
      state.delegate = "CPU";
      state.detectFailures = 0;
    } catch (e) {
      console.error(e);
      state.running = false;
      showOverlay("Tracking failed", "The hand model could not run on this device. Reload the page and try again.", true);
      btnStart.textContent = "Start Camera";
    } finally {
      state.busy = false;
    }
  }

  function loop() {
    if (!state.running) return;
    state.rafId = requestAnimationFrame(loop);
    if (state.busy || !state.landmarker) return;
    if (video.readyState < 2 || video.currentTime === state.lastVideoTime) return;
    state.lastVideoTime = video.currentTime;

    let now = performance.now();
    if (now <= state.lastFrameStamp) now = state.lastFrameStamp + 1;
    state.lastFrameStamp = now;

    let result;
    try {
      result = state.landmarker.detectForVideo(video, now);
      state.detectFailures = 0;
    } catch (e) {
      console.warn("detectForVideo failed", e);
      state.detectFailures++;
      if (state.detectFailures >= 3 && state.delegate === "GPU") fallbackToCpu();
      return;
    }
    process(result, now);
    updateFps(now);
  }

  /* ---------- Events ---------- */

  btnStart.addEventListener("click", () => {
    if (state.running) stop();
    else start();
  });

  btnFlip.addEventListener("click", async () => {
    if (!state.running) return;
    btnFlip.disabled = true;
    state.facing = state.facing === "user" ? "environment" : "user";
    try {
      await startCamera();
    } catch (e) {
      console.error(e);
      state.facing = state.facing === "user" ? "environment" : "user";
      try { await startCamera(); } catch (e2) { stop(); showOverlay("Camera error", String(e2.message || e2), true); }
    }
    btnFlip.disabled = !state.running;
  });

  btnSwap.addEventListener("click", () => {
    state.swapHands = !state.swapHands;
    btnSwap.textContent = state.swapHands ? "Swap L/R (on)" : "Swap L/R";
    resetTracking();
  });

  document.addEventListener("visibilitychange", () => {
    if (document.hidden || !state.running) return;
    // Safari can pause the video when the tab is hidden
    video.play().catch(() => {});
  });

  window.addEventListener("pagehide", stopStream);
</script>
</body>
</html>
