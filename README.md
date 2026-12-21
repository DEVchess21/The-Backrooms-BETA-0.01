<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no" />
<title>THE BACKROOMS // LEVEL 0 — A.S.Y.C.A. 3D</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; -webkit-user-select: none; }
  html, body {
    width: 100%; height: 100%; overflow: hidden;
    background: #080705; color: #e8dfb8; font-family: "Courier New", Courier, monospace;
  }
  #view { position: fixed; inset: 0; width: 100%; height: 100%; display: block; z-index: 1; touch-action: none; }

  #static-overlay {
    position: fixed; inset: 0; pointer-events: none; z-index: 11; opacity: 0;
    background:
      repeating-linear-gradient(0deg, rgba(255,255,255,0.06) 0px, rgba(0,0,0,0.16) 2px, transparent 3px),
      repeating-linear-gradient(90deg, rgba(255,40,40,0.05) 0px, rgba(0,255,180,0.04) 2px, transparent 4px);
    mix-blend-mode: screen;
    transition: opacity 0.12s linear;
  }
  #static-canvas {
    position: fixed; inset: 0; width: 100%; height: 100%;
    pointer-events: none; z-index: 11; opacity: 0;
    transition: opacity 0.15s linear;
  }

  #hud { position: fixed; inset: 0; pointer-events: none; z-index: 12; display: none; }
  #top-bar {
    position: fixed; top: 8px; left: 12px; right: 12px;
    display: flex; justify-content: space-between; align-items: center; gap: 6px; flex-wrap: wrap;
    font-size: 11px; letter-spacing: 1px;
  }
  #top-chips { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
  .panel-chip {
    padding: 4px 8px;
    background: linear-gradient(180deg, rgba(44,39,27,0.92), rgba(22,20,14,0.95));
    border: 1px solid #8a7846; border-top-color: #cbb676; border-radius: 3px;
  }

  /* Collapsed command button (🎦) inside top bar */
  #cmd-wrap { position: relative; pointer-events: auto; z-index: 25; }
  #btn-cmd-toggle {
    width: 30px; height: 26px;
    display: flex; align-items: center; justify-content: center;
    font-size: 14px; line-height: 1;
    background: linear-gradient(180deg, rgba(44,39,27,0.94), rgba(20,18,12,0.96));
    border: 1px solid #8a7846; border-top-color: #cbb676; border-radius: 3px;
    cursor: pointer; touch-action: manipulation;
  }
  #btn-cmd-toggle.open { border-color: #facc15; box-shadow: 0 0 8px rgba(250, 204, 21, 0.4); }
  #cmd-popover {
    display: none; position: absolute; right: 0; top: 32px;
    background: rgba(14, 12, 8, 0.96); border: 1px solid #cbb676; border-radius: 4px; padding: 3px;
  }
  #cmd-popover.open { display: flex; }
  #cmd-input {
    width: 164px; padding: 5px 8px; font-family: inherit; font-size: 11px;
    color: #f6f0d8; background: transparent; border: none; outline: none;
    user-select: text; -webkit-user-select: text;
  }

  /* Top-left Health Bar */
  #hp-bar-wrap {
    position: fixed; left: 12px; top: 38px; width: 164px; height: 15px;
    background: rgba(20, 8, 8, 0.92); border: 1px solid #ef4444; border-radius: 3px;
    overflow: hidden; z-index: 16;
  }
  #hp-bar-fill { width: 100%; height: 100%; background: linear-gradient(90deg, #991b1b, #ef4444); transition: width 0.12s linear; }
  #hp-bar-text {
    position: fixed; left: 16px; top: 39px; font-size: 10px; font-weight: bold;
    color: #fef2f2; z-index: 17; pointer-events: none;
  }

  /* Fixed world-oriented radar */
  #radar-canvas {
    position: fixed; left: 12px; top: 62px; width: 124px; height: 124px;
    border-radius: 50%; border: 2px solid #8a7846;
    background: radial-gradient(circle, rgba(11,26,19,0.95) 0%, rgba(5,10,8,0.98) 100%);
    pointer-events: auto; z-index: 15; display: none; cursor: pointer;
    transition: width 0.2s, height 0.2s, left 0.2s, top 0.2s, transform 0.2s, border-radius 0.2s;
  }
  #radar-canvas.fullscreen {
    left: 50%; top: 50%; transform: translate(-50%, -50%);
    width: min(76vw, 420px); height: min(76vw, 420px);
    border-radius: 12px; border: 3px solid #cbb676;
    box-shadow: 0 0 0 9999px rgba(4, 6, 5, 0.72), 0 0 40px rgba(0, 0, 0, 0.85);
    z-index: 26;
  }
  @keyframes radarBlinkSlow {
    0%, 100% { opacity: 1; border-color: #eab308; box-shadow: 0 0 14px rgba(234, 179, 8, 0.38); }
    50% { opacity: 0.35; border-color: #ef4444; box-shadow: 0 0 4px rgba(239, 68, 68, 0.15); }
  }
  @keyframes radarBlinkFast {
    0%, 100% { opacity: 1; border-color: #ef4444; box-shadow: 0 0 22px rgba(239, 68, 68, 0.78); }
    50% { opacity: 0.2; border-color: #f59e0b; box-shadow: 0 0 2px rgba(245, 158, 11, 0.12); }
  }
  #radar-canvas.blink-warn { animation: radarBlinkSlow 0.75s ease-in-out infinite; }
  #radar-canvas.blink-urgent { animation: radarBlinkFast 0.32s ease-in-out infinite; }

  #status-msg {
    position: fixed; top: 68px; left: 50%; transform: translateX(-50%);
    padding: 5px 14px; background: rgba(16,15,10,0.92); border: 1px solid #cbb676;
    border-radius: 3px; font-size: 12px; opacity: 0; transition: opacity 0.2s; z-index: 18;
    text-align: center; max-width: 72vw;
  }
  #telegraph-msg {
    position: fixed; top: 102px; left: 50%; transform: translateX(-50%);
    padding: 4px 12px; background: rgba(45, 6, 12, 0.92); border: 1px solid #f87171;
    border-radius: 3px; font-size: 14px; font-weight: bold; color: #fecaca;
    display: none; z-index: 19; pointer-events: none;
  }
  #guide-dist-hud {
    position: fixed; left: 50%; top: 132px; transform: translateX(-50%);
    display: none; font-size: 11px; letter-spacing: 1px; color: #fed7aa;
    background: rgba(24, 14, 6, 0.9); border: 1px solid #f97316;
    padding: 3px 10px; border-radius: 3px; pointer-events: none; z-index: 17;
  }
  #crosshair {
    position: fixed; left: 50%; top: 50%; transform: translate(-50%, -50%);
    width: 16px; height: 16px; pointer-events: none; z-index: 13;
  }
  #crosshair::before, #crosshair::after { content: ''; position: absolute; background: rgba(232,223,184,0.75); }
  #crosshair::before { left: 7px; top: 0; width: 2px; height: 16px; }
  #crosshair::after { top: 7px; left: 0; width: 16px; height: 2px; }

  #interact-box {
    position: fixed; left: 50%; bottom: 136px; transform: translateX(-50%);
    min-width: 260px; text-align: center; pointer-events: none; z-index: 14; display: none;
    flex-direction: column; align-items: center; gap: 6px;
  }
  #interact-label { padding: 5px 12px; background: rgba(18,16,11,0.92); border: 1px solid #cbb676; font-size: 12px; }
  #charge-bar { width: 260px; height: 8px; background: rgba(255,255,255,0.12); border: 1px solid #cbb676; }
  #charge-fill { width: 0%; height: 100%; background: #6ee7b7; }

  /* Split skill HUD above PINCC & Stamina bars */
  #skills-left {
    position: fixed; left: max(136px, calc(50% - 185px)); bottom: 58px;
    display: flex; align-items: center; gap: 8px; pointer-events: auto; z-index: 19;
  }
  #skills-right {
    position: fixed; right: max(196px, calc(50% - 185px)); bottom: 58px;
    display: flex; align-items: center; gap: 8px; pointer-events: auto; z-index: 19;
  }
  #btn-stop-guide {
    display: none; padding: 5px 12px; font-family: inherit; font-size: 11px; letter-spacing: 2px;
    font-weight: bold; color: #fef2f2;
    background: linear-gradient(180deg, #991b1b, #450a0a);
    border: 1px solid #f87171; border-radius: 4px; cursor: pointer;
    pointer-events: auto; touch-action: manipulation;
  }
  .item-mini-btn {
    position: relative; display: flex; align-items: center; justify-content: center;
    width: 44px; height: 38px; font-size: 19px; line-height: 1;
    background: linear-gradient(180deg, rgba(44,39,27,0.94), rgba(20,18,12,0.96));
    border: 1px solid #cbb676; border-radius: 5px; cursor: pointer;
    pointer-events: auto; touch-action: manipulation;
  }
  .item-mini-btn.perm { border-color: #a855f7; background: linear-gradient(180deg, rgba(76,29,149,0.95), rgba(30,10,56,0.96)); }
  .item-mini-btn.ready-cling { box-shadow: 0 0 12px rgba(192, 132, 252, 0.85); border-color: #e9d5ff; }
  .item-mini-btn.cooldown { opacity: 0.65; border-color: #64748b; }
  .item-cd-txt {
    position: absolute; inset: 0; display: flex; align-items: center; justify-content: center;
    background: rgba(5, 5, 8, 0.74); color: #f8fafc; font-size: 10px; font-weight: bold; border-radius: 4px;
  }
  .item-count-box {
    position: absolute; right: -5px; bottom: -5px;
    min-width: 16px; height: 15px; padding: 0 3px;
    border-radius: 2px; background: #14120c; border: 1px solid #cbb676;
    color: #f6f0d8; font-size: 9px; font-weight: bold;
    display: flex; align-items: center; justify-content: center;
  }

  /* 4-segment purple PINCC bar */
  #pincc-label-top {
    position: fixed; left: 50%; bottom: 43px; transform: translateX(-50%);
    font-size: 10px; letter-spacing: 1px; color: #e9d5ff; z-index: 18; pointer-events: none;
  }
  #pincc-seg-wrap {
    position: fixed; left: 50%; bottom: 31px; transform: translateX(-50%);
    width: min(360px, 74vw); height: 9px;
    display: grid; grid-template-columns: repeat(4, 1fr); gap: 4px; z-index: 18; pointer-events: none;
  }
  .pincc-seg { background: rgba(24, 10, 42, 0.92); border: 1px solid #a855f7; border-radius: 2px; overflow: hidden; }
  .pincc-seg-fill { width: 0%; height: 100%; background: linear-gradient(90deg, #7e22ce, #d8b4fe); }

  /* 2-mode clickable Stamina bar */
  #stamina-wrap {
    position: fixed; left: 50%; bottom: 13px; transform: translateX(-50%);
    width: min(360px, 74vw); height: 13px; background: #14120c; border: 1px solid #8a7846;
    pointer-events: auto; cursor: pointer; z-index: 18; touch-action: manipulation;
  }
  #stamina-wrap.sprint-mode { border-color: #facc15; box-shadow: 0 0 10px rgba(250, 204, 21, 0.35); }
  #stamina-fill { width: 100%; height: 100%; background: #d8c78e; }
  #stamina-pct {
    position: fixed; left: 50%; bottom: 13px; transform: translateX(-50%);
    font-size: 10px; font-weight: bold; color: #12100a; z-index: 19; pointer-events: none;
  }

  #joy-zone {
    position: fixed; left: 16px; bottom: 68px; width: 106px; height: 106px;
    border-radius: 50%; border: 2px solid #8a7846; background: rgba(24,21,14,0.82);
    pointer-events: auto; z-index: 16; touch-action: none;
  }
  #joy-zone.locked { opacity: 0.45; border-color: #a855f7; }
  #joy-knob {
    position: absolute; left: 50%; top: 50%; width: 38px; height: 38px;
    transform: translate(-50%, -50%);
    border-radius: 50%; background: #cbb676; border: 2px solid #fff5d1;
  }
  #action-btns {
    position: fixed; right: 14px; bottom: 78px;
    display: flex; flex-direction: column; gap: 7px; width: 174px; z-index: 16; pointer-events: auto;
  }
  .act-btn {
    width: 100%; padding: 9px 11px; font-family: inherit; font-size: 11px; letter-spacing: 1px;
    background: linear-gradient(180deg, #353022, #1b1811); color: #e8dfb8;
    border: 1px solid #8a7846; border-top-color: #cbb676; border-radius: 3px; cursor: pointer;
    touch-action: manipulation;
  }
  .act-btn.active { background: linear-gradient(180deg, #e3d198, #b39b56); color: #12100a; font-weight: bold; }
  #torch-row { display: flex; justify-content: space-between; font-size: 11px; }
  #torch-bar { width: 100%; height: 5px; margin-top: 5px; background: rgba(0,0,0,0.55); }
  #torch-fill { width: 100%; height: 100%; background: #6ee7b7; }
  #btn-interact { display: none; border-color: #34d399; color: #6ee7b7; }

  #shop-modal {
    position: fixed; inset: 0; z-index: 30; display: none; align-items: center; justify-content: center;
    background: rgba(0,0,0,0.78);
  }
  .shop-box {
    width: min(92vw, 390px); padding: 20px; background: #1a1710; border: 2px solid #cbb676;
    display: flex; flex-direction: column; gap: 10px;
  }
  .shop-item { display: flex; justify-content: space-between; align-items: center; gap: 10px; font-size: 12px; }
  .shop-item button { width: auto; padding: 8px 12px; }

  #jumpscare {
    position: fixed; inset: 0; z-index: 40; display: none; align-items: center; justify-content: center;
    flex-direction: column; background: #040203;
  }
  #win-overlay {
    position: fixed; inset: 0; z-index: 45; display: none; align-items: center; justify-content: center;
    flex-direction: column; gap: 12px; background: rgba(4,12,8,0.95);
  }
  #start-screen {
    position: fixed; inset: 0; z-index: 300; display: flex; flex-direction: column;
    align-items: center; justify-content: center; gap: 16px; padding: 20px;
    background: radial-gradient(circle at center, rgba(37,33,19,0.72) 0%, rgba(10,9,6,0.9) 82%);
  }
  .crt-title-box {
    width: min(92vw, 560px); padding: 24px; text-align: center;
    background: rgba(20,18,12,0.92); border: 3px solid #6b5d34; border-radius: 6px;
  }
  #btn-start {
    padding: 13px 32px; font-family: inherit; font-size: 14px; letter-spacing: 2px;
    background: linear-gradient(180deg, #ead9a0, #bfa55d); color: #12100a; border: none; border-radius: 3px;
    cursor: pointer; font-weight: bold; touch-action: manipulation;
  }
</style>
</head>
<body>
  <canvas id="view"></canvas>
  <canvas id="static-canvas"></canvas>
  <div id="static-overlay"></div>

  <div id="hud">
    <div id="top-bar">
      <div id="top-chips">
        <div class="panel-chip">A.S.Y.C.A. // LV.0</div>
        <div class="panel-chip" id="hud-cycle">SAFE</div>
        <div class="panel-chip" id="hud-teeth">TEETH: SAFE</div>
        <div class="panel-chip" id="hud-cards">CARDS: 0/9</div>
        <div class="panel-chip" id="hud-pin">PIN: 100/100 [ON]</div>
      </div>
      <div id="cmd-wrap">
        <button id="btn-cmd-toggle" type="button" aria-label="CMD">🎦</button>
        <div id="cmd-popover">
          <input id="cmd-input" type="text" placeholder="/ABC123" autocomplete="off" spellcheck="false" />
        </div>
      </div>
    </div>

    <div id="hp-bar-wrap"><div id="hp-bar-fill"></div></div>
    <div id="hp-bar-text">HP 100/100</div>

    <div id="status-msg"></div>
    <div id="telegraph-msg">👁❗️</div>
    <div id="crosshair"></div>
    <div id="guide-dist-hud">SHOP $ --m</div>

    <div id="interact-box">
      <div id="interact-label"></div>
      <div id="charge-bar"><div id="charge-fill"></div></div>
    </div>

    <canvas id="radar-canvas" width="220" height="220"></canvas>
    <div id="joy-zone"><div id="joy-knob"></div></div>

    <div id="action-btns">
      <button class="act-btn active" id="btn-torch">
        <div id="torch-row"><span>ĐÈN PIN [F]</span><span id="torch-pct">100/100</span></div>
        <div id="torch-bar"><div id="torch-fill"></div></div>
      </button>
      <button class="act-btn" id="btn-sprint-mode">CHẾ ĐỘ: ĐI BỘ</button>
      <button class="act-btn" id="btn-radar">RADAR [R]</button>
      <button class="act-btn" id="btn-interact">TƯƠNG TÁC [E]</button>
    </div>

    <div id="skills-left">
      <button class="item-mini-btn perm" id="btn-walljump" type="button" title="Bật tường [V]">
        <span>🛐</span>
        <span class="item-cd-txt" id="wj-cd-txt" style="display:none;"></span>
      </button>
    </div>

    <div id="skills-right">
      <button id="btn-stop-guide" type="button">STOP</button>
      <button class="item-mini-btn" id="btn-drink" type="button" title="Uống nước tốc độ [Q]">
        <span>⬆️</span>
        <span class="item-count-box" id="drink-badge">0</span>
      </button>
      <button class="item-mini-btn" id="btn-cross" type="button" title="Thánh giá [X]">
        <span>✝️</span>
        <span class="item-count-box" id="cross-badge">1</span>
      </button>
    </div>

    <div id="pincc-label-top">PINCC • 0%/80</div>
    <div id="pincc-seg-wrap">
      <div class="pincc-seg"><div class="pincc-seg-fill" id="pseg-0"></div></div>
      <div class="pincc-seg"><div class="pincc-seg-fill" id="pseg-1"></div></div>
      <div class="pincc-seg"><div class="pincc-seg-fill" id="pseg-2"></div></div>
      <div class="pincc-seg"><div class="pincc-seg-fill" id="pseg-3"></div></div>
    </div>

    <div id="stamina-wrap" title="Bấm để đổi Chạy / Đi bộ"><div id="stamina-fill"></div></div>
    <div id="stamina-pct">100%</div>
  </div>

  <div id="shop-modal">
    <div class="shop-box">
      <h3 style="letter-spacing:2px;color:#f59e0b;">QUẦY CỬA HÀNG LEVEL 0</h3>
      <div id="shop-pincc-info" style="font-size:11px;color:#d8b4fe;">PINCC • 0%/80</div>
      <div class="shop-item"><span>⬆️ Nước tốc độ (40 PINCC)</span><button class="act-btn" id="buy-water">MUA</button></div>
      <div class="shop-item"><span>✝️ Thánh giá (60 PINCC)</span><button class="act-btn" id="buy-cross">MUA</button></div>
      <button class="act-btn" id="close-shop">ĐÓNG</button>
    </div>
  </div>

  <div id="jumpscare">
    <canvas id="js-canvas" width="420" height="420"></canvas>
    <div style="font-size:15px;letter-spacing:4px;color:#f4d6d6;margin-top:8px;">BỊ CẮN!</div>
    <div style="display:flex;gap:10px;margin-top:14px;">
      <button class="act-btn" id="btn-continue" style="width:auto;padding:11px 20px;">TIẾP TỤC</button>
      <button class="act-btn" id="btn-respawn" style="width:auto;padding:11px 20px;border-color:#34d399;color:#6ee7b7;">HỒI SINH</button>
    </div>
  </div>

  <div id="win-overlay">
    <h2 style="letter-spacing:4px;color:#6ee7b7;">THOÁT LEVEL 0</h2>
    <button class="act-btn" style="width:auto;padding:11px 24px;" onclick="location.reload()">CHƠI LẠI</button>
  </div>

  <div id="start-screen">
    <div class="crt-title-box">
      <div style="font-size:11px;letter-spacing:4px;color:#cbb676;margin-bottom:6px;">A.S.Y.C.A. ARCHIVE // TAPE 00</div>
      <h1 style="font-size:clamp(24px,5vw,42px);letter-spacing:6px;color:#f6f0d8;">THE BACKROOMS</h1>
      <div id="boot-note" style="font-size:11px;color:#cbb676;margin-top:8px;">Đang khởi tạo Three.js r128 WebGL...</div>
    </div>
    <button id="btn-start" type="button">VÀO PHÒNG</button>
  </div>

<script>
(() => {
  'use strict';

  const canvas = document.getElementById('view');
  const staticCanvas = document.getElementById('static-canvas');
  const sctx = staticCanvas.getContext('2d');
  const staticOverlay = document.getElementById('static-overlay');
  const hud = document.getElementById('hud');
  const radarCanvas = document.getElementById('radar-canvas');
  const rctx = radarCanvas.getContext('2d');
  const jsCanvas = document.getElementById('js-canvas');
  const jsCtx = jsCanvas.getContext('2d');
  const statusEl = document.getElementById('status-msg');
  const telegraphEl = document.getElementById('telegraph-msg');
  const bootNote = document.getElementById('boot-note');
  const guideDistHud = document.getElementById('guide-dist-hud');
  const btnStopGuide = document.getElementById('btn-stop-guide');

  let statusTimer = 0;
  function showStatus(msg) {
    statusEl.textContent = msg;
    statusEl.style.opacity = '1';
    statusTimer = 2.5;
  }
  function haptic(ms = 14) {
    try { if (navigator.vibrate) navigator.vibrate(ms); } catch (_) {}
  }

  // World & balance constants (200x200 scale braided open-room map)
  const MAP_N = 45, CELL = 7.8, WALL_H = 6.8, EYE_H = 2.55;
  const WALL_RENDER_SIZE = CELL + 0.06;
  const MAP_WORLD = MAP_N * CELL;
  const SMILER_SEARCH_RANGE = MAP_WORLD / 6;
  const SMILER_PROX_RANGE = MAP_WORLD / 5.5;
  const SMILER_PUDDLE_RANGE = MAP_WORLD / 5;
  const SOUND_HEAR_RANGE = MAP_WORLD / 3.2;
  const MAX_TORCH = 100, TORCH_RECHARGE = 50, TORCH_CHARGE_TIME = 15;
  const MAX_PINCC = 80, PINCC_RECHARGE = 20, PINCC_CHARGE_TIME = 20;
  const POSTER_VIEW_TIME = 5.0;
  const DRINK_CHANNEL_TIME = 5.0;
  const WALLJUMP_CD_SUCCESS = 13.0, WALLJUMP_CD_FAIL = 20.0;

  function shuffle(arr) {
    const a = arr.slice();
    for (let i = a.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [a[i], a[j]] = [a[j], a[i]];
    }
    return a;
  }

  // Fresh braided open-room maze with corner-pillar protection & 3 braiding passes
  const grid = Array.from({ length: MAP_N }, () => Array(MAP_N).fill(1));
  const matGrid = Array.from({ length: MAP_N }, () => Array(MAP_N).fill('carpet'));
  const stack = [[1, 1]];
  grid[1][1] = 0;
  const dirs = [[2, 0], [-2, 0], [0, 2], [0, -2]];
  while (stack.length) {
    const [r, c] = stack[stack.length - 1];
    const cand = dirs
      .map(([dr, dc]) => [r + dr, c + dc, r + dr / 2, c + dc / 2])
      .filter(([nr, nc]) => nr > 0 && nc > 0 && nr < MAP_N - 1 && nc < MAP_N - 1 && grid[nr][nc] === 1);
    if (!cand.length) { stack.pop(); continue; }
    const [nr, nc, mr, mc] = cand[Math.floor(Math.random() * cand.length)];
    grid[mr][mc] = 0; grid[nr][nc] = 0; stack.push([nr, nc]);
  }

  const rooms = [
    [5, 5, 6, 6], [5, 33, 6, 6], [33, 5, 6, 6], [33, 33, 6, 6], [19, 19, 7, 7]
  ];
  for (const [r0, c0, h, w] of rooms) {
    for (let r = r0; r < r0 + h; r++) {
      for (let c = c0; c < c0 + w; c++) {
        if (r > 0 && c > 0 && r < MAP_N - 1 && c < MAP_N - 1) grid[r][c] = 0;
      }
    }
  }

  for (let pass = 0; pass < 3; pass++) {
    for (let r = 2; r < MAP_N - 2; r++) {
      for (let c = 2; c < MAP_N - 2; c++) {
        if (grid[r][c] !== 0) continue;
        let openN = 0;
        const bridges = [];
        for (const [dr, dc] of [[1, 0], [-1, 0], [0, 1], [0, -1]]) {
          const nr = r + dr, nc = c + dc;
          if (grid[nr][nc] === 0) openN++;
          else if (nr > 1 && nc > 1 && nr < MAP_N - 2 && nc < MAP_N - 2) bridges.push([nr, nc]);
        }
        if (openN === 1 && bridges.length) {
          const [br, bc] = bridges[Math.floor(Math.random() * bridges.length)];
          grid[br][bc] = 0;
        }
      }
    }
  }

  for (let r = 0; r < MAP_N; r++) {
    for (let c = 0; c < MAP_N; c++) {
      if (r % 6 < 2 && c % 6 < 2) matGrid[r][c] = 'stone';
      else if ((r + c) % 9 === 0) matGrid[r][c] = 'metal';
      else if ((r * 3 + c) % 5 === 0) matGrid[r][c] = 'wood';
    }
  }

  const openCells = [];
  for (let r = 1; r < MAP_N - 1; r++) {
    for (let c = 1; c < MAP_N - 1; c++) {
      if (grid[r][c] === 0) openCells.push({ r, c, x: (c + 0.5) * CELL, z: (r + 0.5) * CELL });
    }
  }

  const isWall = (x, z) => {
    if (!Number.isFinite(x) || !Number.isFinite(z)) return true;
    const c = Math.floor(x / CELL), r = Math.floor(z / CELL);
    return r < 0 || c < 0 || r >= MAP_N || c >= MAP_N || grid[r][c] === 1;
  };
  const canMove = (x, z, rad = 1.05) => [
    [x + rad, z], [x - rad, z], [x, z + rad], [x, z - rad],
    [x + rad * 0.7, z + rad * 0.7], [x - rad * 0.7, z + rad * 0.7],
    [x + rad * 0.7, z - rad * 0.7], [x - rad * 0.7, z - rad * 0.7]
  ].every(([px, pz]) => !isWall(px, pz));

  // Smooth wall sliding using binary-search axis clamping (zero wall-proximity camera shake)
  function moveWithSlide(obj, dx, dz, rad = 1.05) {
    let hitWall = false;
    if (dx !== 0) {
      const nx = obj.x + dx;
      if (canMove(nx, obj.z, rad)) {
        obj.x = nx;
      } else {
        hitWall = true;
        let lo = 0, hi = 1;
        for (let i = 0; i < 6; i++) {
          const mid = (lo + hi) * 0.5;
          if (canMove(obj.x + dx * mid, obj.z, rad)) lo = mid;
          else hi = mid;
        }
        obj.x += dx * lo;
      }
    }
    if (dz !== 0) {
      const nz = obj.z + dz;
      if (canMove(obj.x, nz, rad)) {
        obj.z = nz;
      } else {
        hitWall = true;
        let lo = 0, hi = 1;
        for (let i = 0; i < 6; i++) {
          const mid = (lo + hi) * 0.5;
          if (canMove(obj.x, obj.z + dz * mid, rad)) lo = mid;
          else hi = mid;
        }
        obj.z += dz * lo;
      }
    }
    return hitWall;
  }

  const hasLOS = (x1, z1, x2, z2) => {
    const d = Math.hypot(x2 - x1, z2 - z1), steps = Math.max(1, Math.ceil(d / 0.8));
    for (let i = 1; i < steps; i++) {
      const t = i / steps;
      if (isWall(x1 + (x2 - x1) * t, z1 + (z2 - z1) * t)) return false;
    }
    return true;
  };
  function bfsPath(sr, sc, gr, gc) {
    if (sr === gr && sc === gc) return [{ r: sr, c: sc }];
    if (gr < 0 || gc < 0 || gr >= MAP_N || gc >= MAP_N || grid[gr][gc] === 1) return [];
    const visited = new Uint8Array(MAP_N * MAP_N);
    const parent = new Int32Array(MAP_N * MAP_N).fill(-1);
    const q = [sr * MAP_N + sc];
    visited[sr * MAP_N + sc] = 1;
    let head = 0;
    const goalIdx = gr * MAP_N + gc;
    while (head < q.length) {
      const cur = q[head++];
      if (cur === goalIdx) break;
      const cr = Math.floor(cur / MAP_N), cc = cur % MAP_N;
      for (const [dr, dc] of [[1, 0], [-1, 0], [0, 1], [0, -1]]) {
        const nr = cr + dr, nc = cc + dc;
        if (nr <= 0 || nc <= 0 || nr >= MAP_N - 1 || nc >= MAP_N - 1 || grid[nr][nc] === 1) continue;
        const ni = nr * MAP_N + nc;
        if (!visited[ni]) { visited[ni] = 1; parent[ni] = cur; q.push(ni); }
      }
    }
    if (!visited[goalIdx]) return [];
    const path = [];
    for (let cur = goalIdx; cur !== -1; cur = parent[cur]) path.push({ r: Math.floor(cur / MAP_N), c: cur % MAP_N });
    path.reverse();
    return path;
  }

  const randOpen = (ex, minD) => {
    const pool = shuffle(openCells);
    for (const pt of pool) {
      if (ex.every(e => Math.hypot(pt.x - e.x, pt.z - e.z) >= minD)) return pt;
    }
    return pool[0];
  };

  // Strict non-overlapping wall face reservation
  const reservedWallFaces = new Set();
  function findFreeWallFace(r, c, offsetFromCenter) {
    const sides = shuffle([
      { dr: -1, dc: 0, nx: 0, nz: -1, yaw: 0 },
      { dr: 1,  dc: 0, nx: 0, nz: 1,  yaw: Math.PI },
      { dr: 0,  dc: -1, nx: -1, nz: 0, yaw: Math.PI / 2 },
      { dr: 0,  dc: 1,  nx: 1,  nz: 0, yaw: -Math.PI / 2 }
    ]);
    for (const s of sides) {
      const wr = r + s.dr, wc = c + s.dc;
      if (wr < 0 || wc < 0 || wr >= MAP_N || wc >= MAP_N || grid[wr][wc] !== 1) continue;
      const key = `${wr}_${wc}_${s.dr}_${s.dc}`;
      if (reservedWallFaces.has(key)) continue;
      reservedWallFaces.add(key);
      return {
        x: (c + 0.5) * CELL + s.nx * offsetFromCenter,
        z: (r + 0.5) * CELL + s.nz * offsetFromCenter,
        nx: s.nx, nz: s.nz, yaw: s.yaw
      };
    }
    return null;
  }

  // Audio
  const AudioSys = {
    ctx: null,
    init() {
      try {
        const AC = window.AudioContext || window.webkitAudioContext;
        if (!this.ctx && AC) this.ctx = new AC();
        if (this.ctx && this.ctx.state === 'suspended') this.ctx.resume().catch(() => {});
      } catch (_) {}
    },
    step(mat, sprint, pan) {
      try {
        if (!this.ctx || this.ctx.state !== 'running') return;
        const now = this.ctx.currentTime;
        const cfg = { carpet: [78, 34, 0.1], stone: [190, 75, 0.11], metal: [340, 160, 0.09], wood: [135, 58, 0.1] }[mat] || [82, 36, 0.1];
        const osc = this.ctx.createOscillator();
        osc.type = mat === 'metal' ? 'square' : 'triangle';
        osc.frequency.setValueAtTime(sprint ? cfg[0] * 1.2 : cfg[0], now);
        osc.frequency.exponentialRampToValueAtTime(cfg[1], now + 0.11);
        const g = this.ctx.createGain();
        g.gain.setValueAtTime(sprint ? cfg[2] * 1.35 : cfg[2], now);
        g.gain.exponentialRampToValueAtTime(0.001, now + 0.13);
        const p = this.ctx.createStereoPanner ? this.ctx.createStereoPanner() : null;
        if (p) p.pan.value = Math.max(-1, Math.min(1, pan));
        (p ? osc.connect(g).connect(p) : osc.connect(g)).connect(this.ctx.destination);
        osc.start(now); osc.stop(now + 0.14);
      } catch (_) {}
    },
    cue(freq = 140, dur = 0.45) {
      try {
        if (!this.ctx || this.ctx.state !== 'running') return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        osc.type = 'sawtooth';
        osc.frequency.setValueAtTime(freq, now);
        osc.frequency.exponentialRampToValueAtTime(42, now + dur);
        const g = this.ctx.createGain();
        g.gain.setValueAtTime(0.16, now);
        g.gain.exponentialRampToValueAtTime(0.001, now + dur);
        osc.connect(g).connect(this.ctx.destination);
        osc.start(now); osc.stop(now + dur + 0.02);
      } catch (_) {}
    },
    doorsScreechAndSeal() {
      try {
        if (!this.ctx || this.ctx.state !== 'running') return;
        const now = this.ctx.currentTime;
        const osc1 = this.ctx.createOscillator();
        osc1.type = 'sawtooth';
        osc1.frequency.setValueAtTime(920, now);
        osc1.frequency.exponentialRampToValueAtTime(190, now + 0.75);
        const g1 = this.ctx.createGain();
        g1.gain.setValueAtTime(0.18, now);
        g1.gain.exponentialRampToValueAtTime(0.001, now + 0.78);
        osc1.connect(g1).connect(this.ctx.destination);
        osc1.start(now); osc1.stop(now + 0.8);

        const osc2 = this.ctx.createOscillator();
        osc2.type = 'sine';
        osc2.frequency.setValueAtTime(160, now + 0.55);
        osc2.frequency.exponentialRampToValueAtTime(52, now + 1.45);
        const g2 = this.ctx.createGain();
        g2.gain.setValueAtTime(0.24, now + 0.55);
        g2.gain.exponentialRampToValueAtTime(0.001, now + 1.5);
        osc2.connect(g2).connect(this.ctx.destination);
        osc2.start(now + 0.55); osc2.stop(now + 1.52);
      } catch (_) {}
    }
  };

  // Player state
  const spawn = openCells[Math.floor(Math.random() * openCells.length)];
  const player = {
    x: spawn.x, z: spawn.z, yaw: Math.random() * Math.PI * 2, pitch: 0, roll: 0, targetRoll: 0,
    hp: 100, stamina: 100, battery: MAX_TORCH, pincc: 0, flashlightOn: true,
    sprintMode: false, exhaustLock: 0,
    stepDist: 0, stepSide: -1, speedBuff: 0,
    waterCount: 0, crossCount: 1, drinkingTimer: 0,
    wallJumpCd: 0, wallDashTimer: 0, wallDashDirX: 0, wallDashDirZ: 0,
    wallHopY: 0, wallSlideTimer: 0, wallNormalX: 0, wallNormalZ: 0, wallSide: 0,
    shakeTimer: 0, shakeIntensity: 0,
    bleedDropsLeft: 0, bleedTimer: 0,
    knockVx: 0, knockVz: 0, knockTimer: 0, biteLockTimer: 0
  };

  const shopPt = randOpen([player], CELL * 10);
  const shopWall = findFreeWallFace(shopPt.r, shopPt.c, CELL * 0.45) || { x: shopPt.x, z: shopPt.z, yaw: 0 };
  const exitPt = randOpen([player, shopPt], CELL * 12);
  const exitWall = findFreeWallFace(exitPt.r, exitPt.c, CELL * 0.45) || { x: exitPt.x, z: exitPt.z, yaw: 0 };

  const outlets = [];
  for (const pt of shuffle(openCells)) {
    if (outlets.length >= 10) break;
    if (Math.hypot(pt.x - player.x, pt.z - player.z) < CELL * 4) continue;
    const w = findFreeWallFace(pt.r, pt.c, CELL * 0.475);
    if (!w) continue;
    outlets.push({ id: outlets.length + 1, x: w.x, z: w.z, yaw: w.yaw, charged: false, cd: 0, progress: 0, mesh: null, timerSprite: null });
  }

  const generators = [];
  for (const pt of shuffle(openCells)) {
    if (generators.length >= 5) break;
    if (Math.hypot(pt.x - player.x, pt.z - player.z) < CELL * 6) continue;
    const w = findFreeWallFace(pt.r, pt.c, CELL * 0.44);
    if (!w) continue;
    generators.push({ id: generators.length + 1, x: w.x, z: w.z, yaw: w.yaw, power: 40, cd: 0, progress: 0, mesh: null, timerSprite: null });
  }

  const cards = Array.from({ length: 9 }, (_, i) => {
    const pt = randOpen([player], CELL * 4);
    return { id: i + 1, x: pt.x, z: pt.z, collected: false, mesh: null };
  });

  const mapPosters = [];
  for (const pt of shuffle(openCells)) {
    if (mapPosters.length >= 18) break;
    if (Math.hypot(pt.x - player.x, pt.z - player.z) < CELL * 2.5) continue;
    const w = findFreeWallFace(pt.r, pt.c, CELL * 0.486);
    if (!w) continue;
    mapPosters.push({ id: mapPosters.length + 1, x: w.x, z: w.z, yaw: w.yaw, progress: 0, mesh: null });
  }

  const bloodDrops = [];
  const bloodPuddles = [];

  const entities = Array.from({ length: 3 }, () => {
    const pt = randOpen([player], CELL * 12);
    return {
      x: pt.x, z: pt.z, alive: true, banishing: false,
      chasing: false, chaseTimer: 0, chaseCooldown: 0,
      crossStunTimer: 0, stunTimer: 0, stunCd: 0, noLightTimer: 0, tpTimer: 120,
      telegraphTimer: 0, lungeTimer: 0, lungeCd: 0, lungeTargetX: pt.x, lungeTargetZ: pt.z,
      soundTarget: null, path: [], pathTimer: 0,
      sprite: null, matNormal: null, matTeeth: null, matPurify: null
    };
  });

  const crossEffects = [];
  let shopGuideActive = false;
  let posterCooldownAll = 0;
  let shopPathCache = [];
  let shopPathTimer = 0;

  // Procedural textures
  function makeWallTextures(T) {
    const c = document.createElement('canvas'); c.width = 256; c.height = 256;
    const g = c.getContext('2d');
    const rc = document.createElement('canvas'); rc.width = 256; rc.height = 256;
    const rg = rc.getContext('2d');

    g.fillStyle = '#8b7a42'; g.fillRect(0, 0, 256, 256);
    rg.fillStyle = '#d4d4d4'; rg.fillRect(0, 0, 256, 256);

    for (let p = 0; p < 256; p += 64) {
      g.fillStyle = 'rgba(42,34,14,0.36)'; g.fillRect(p, 0, 2, 256);
      g.fillStyle = 'rgba(232,214,152,0.16)'; g.fillRect(p + 2, 0, 2, 256);
    }
    for (let i = 0; i < 650; i++) {
      const x = Math.random() * 256, y = Math.random() * 256, h = 6 + Math.random() * 26;
      g.fillStyle = Math.random() > 0.45 ? 'rgba(34,27,10,0.18)' : 'rgba(202,182,118,0.12)';
      g.fillRect(x, y, 2, h);
      rg.fillStyle = Math.random() > 0.5 ? '#b0b0b0' : '#f0f0f0';
      rg.fillRect(x, y, 2, h);
    }
    g.fillStyle = '#5c4e26'; g.fillRect(0, 122, 256, 12);
    g.fillStyle = '#332b15'; g.fillRect(0, 224, 256, 32);
    rg.fillStyle = '#8a8a8a'; rg.fillRect(0, 122, 256, 12); rg.fillRect(0, 224, 256, 32);

    const map = new T.CanvasTexture(c);
    map.wrapS = map.wrapT = T.RepeatWrapping;
    const roughnessMap = new T.CanvasTexture(rc);
    roughnessMap.wrapS = roughnessMap.wrapT = T.RepeatWrapping;
    return { map, roughnessMap };
  }
  function makeFloorTex(T) {
    const c = document.createElement('canvas'); c.width = 256; c.height = 256;
    const g = c.getContext('2d');
    g.fillStyle = '#473e22'; g.fillRect(0, 0, 256, 256);
    for (let i = 0; i < 1200; i++) {
      g.fillStyle = Math.random() > 0.5 ? 'rgba(20,17,8,0.25)' : 'rgba(128,115,72,0.14)';
      g.fillRect(Math.random() * 256, Math.random() * 256, 2, 2);
    }
    const tex = new T.CanvasTexture(c);
    tex.wrapS = tex.wrapT = T.RepeatWrapping; tex.repeat.set(MAP_N * 2, MAP_N * 2);
    return tex;
  }
  function makeCeilTex(T) {
    const c = document.createElement('canvas'); c.width = 256; c.height = 256;
    const g = c.getContext('2d');
    g.fillStyle = '#2d2818'; g.fillRect(0, 0, 256, 256);
    g.strokeStyle = 'rgba(12,10,6,0.65)'; g.lineWidth = 4;
    for (let p = 0; p <= 256; p += 64) g.strokeRect(p + 2, 2, 60, 252);
    g.fillStyle = 'rgba(246,236,192,0.22)'; g.fillRect(88, 112, 80, 32);
    const tex = new T.CanvasTexture(c);
    tex.wrapS = tex.wrapT = T.RepeatWrapping; tex.repeat.set(MAP_N, MAP_N);
    return tex;
  }
  function makeOutletTex(T) {
    const c = document.createElement('canvas'); c.width = 128; c.height = 128;
    const g = c.getContext('2d');
    g.fillStyle = '#0c233a'; g.fillRect(0, 0, 128, 128);
    g.strokeStyle = '#38bdf8'; g.lineWidth = 10; g.strokeRect(5, 5, 118, 118);
    g.fillStyle = '#bae6fd'; g.fillRect(32, 28, 20, 32); g.fillRect(76, 28, 20, 32);
    g.beginPath(); g.arc(64, 90, 12, 0, Math.PI * 2); g.fill();
    return new T.CanvasTexture(c);
  }
  function makeGenTex(T) {
    const c = document.createElement('canvas'); c.width = 256; c.height = 256;
    const g = c.getContext('2d');
    g.fillStyle = '#4c1d95'; g.fillRect(0, 0, 256, 256);
    g.fillStyle = '#18141c'; g.fillRect(0, 104, 256, 48);
    g.fillStyle = '#f59e0b';
    for (let x = -32; x < 288; x += 28) {
      g.beginPath(); g.moveTo(x, 152); g.lineTo(x + 14, 152); g.lineTo(x + 28, 104); g.lineTo(x + 14, 104); g.closePath(); g.fill();
    }
    g.fillStyle = '#d8b4fe'; g.fillRect(28, 36, 200, 44);
    return new T.CanvasTexture(c);
  }
  function makeMapPosterTex(T) {
    const c = document.createElement('canvas'); c.width = 256; c.height = 256;
    const g = c.getContext('2d');
    g.fillStyle = '#e7dec3'; g.fillRect(0, 0, 256, 256);
    g.strokeStyle = '#3b2f1b'; g.lineWidth = 10; g.strokeRect(8, 8, 240, 240);
    g.fillStyle = '#f97316';
    g.beginPath(); g.arc(128, 128, 56, 0, Math.PI * 2); g.fill();
    g.fillStyle = '#fff7ed'; g.font = 'bold 86px "Courier New", monospace';
    g.textAlign = 'center'; g.textBaseline = 'middle'; g.fillText('$', 128, 132);
    return new T.CanvasTexture(c);
  }
  function makeSmokeSpriteTex(T) {
    const c = document.createElement('canvas'); c.width = 192; c.height = 192;
    const g = c.getContext('2d');
    const grad = g.createRadialGradient(96, 96, 10, 96, 96, 92);
    grad.addColorStop(0, 'rgba(233,213,255,0.92)');
    grad.addColorStop(0.42, 'rgba(168,85,247,0.68)');
    grad.addColorStop(0.78, 'rgba(107,33,168,0.28)');
    grad.addColorStop(1, 'rgba(59,7,100,0)');
    g.fillStyle = grad; g.fillRect(0, 0, 192, 192);
    return new T.CanvasTexture(c);
  }
  function makeArcaneRingTex(T) {
    const c = document.createElement('canvas'); c.width = 256; c.height = 256;
    const g = c.getContext('2d');
    g.clearRect(0, 0, 256, 256);
    g.strokeStyle = '#e9d5ff'; g.lineWidth = 6;
    g.beginPath(); g.arc(128, 128, 114, 0, Math.PI * 2); g.stroke();
    g.strokeStyle = '#c084fc'; g.lineWidth = 4;
    g.beginPath(); g.arc(128, 128, 80, 0, Math.PI * 2); g.stroke();
    g.strokeStyle = '#d8b4fe'; g.lineWidth = 3;
    g.beginPath(); g.arc(128, 128, 46, 0, Math.PI * 2); g.stroke();
    return new T.CanvasTexture(c);
  }
  function makeCrossSpriteTex(T) {
    const c = document.createElement('canvas'); c.width = 256; c.height = 256;
    const g = c.getContext('2d');
    const glow = g.createRadialGradient(128, 128, 14, 128, 128, 118);
    glow.addColorStop(0, 'rgba(243,232,255,0.98)');
    glow.addColorStop(0.45, 'rgba(192,132,252,0.72)');
    glow.addColorStop(1, 'rgba(88,28,135,0)');
    g.fillStyle = glow;
    g.fillRect(0, 0, 256, 256);
    g.font = 'bold 156px sans-serif';
    g.textAlign = 'center'; g.textBaseline = 'middle';
    g.fillStyle = '#faf5ff';
    g.shadowColor = '#c084fc';
    g.shadowBlur = 26;
    g.fillText('✝️', 128, 134);
    return new T.CanvasTexture(c);
  }
  function makeTimerTex(T, text, color) {
    const c = document.createElement('canvas'); c.width = 160; c.height = 64;
    const g = c.getContext('2d');
    g.fillStyle = 'rgba(12, 10, 18, 0.85)'; g.fillRect(4, 4, 152, 56);
    g.strokeStyle = color; g.lineWidth = 4; g.strokeRect(4, 4, 152, 56);
    g.fillStyle = color; g.font = 'bold 28px "Courier New", monospace';
    g.textAlign = 'center'; g.textBaseline = 'middle'; g.fillText(text, 80, 34);
    return new T.CanvasTexture(c);
  }
  function makeSmilerTex(T, mode) {
    const c = document.createElement('canvas'); c.width = 512; c.height = 512;
    const g = c.getContext('2d');
    const bg = g.createRadialGradient(256, 256, 30, 256, 256, 230);
    bg.addColorStop(0, '#020202'); bg.addColorStop(0.75, '#070606'); bg.addColorStop(1, 'rgba(0,0,0,0)');
    g.fillStyle = bg; g.fillRect(0, 0, 512, 512);

    if (mode === 'purify') {
      g.fillStyle = '#d8b4fe';
      g.beginPath(); g.arc(196, 206, 28, 0, Math.PI * 2); g.arc(316, 206, 28, 0, Math.PI * 2); g.fill();
      g.strokeStyle = '#ffffff'; g.lineWidth = 16; g.lineCap = 'round';
      g.beginPath(); g.arc(256, 368, 86, Math.PI * 1.18, Math.PI * 1.82); g.stroke();
      g.fillStyle = '#2e1065';
      g.beginPath(); g.ellipse(256, 336, 44, 34, 0, 0, Math.PI * 2); g.fill();
      return new T.CanvasTexture(c);
    }

    const teeth = mode === 'teeth';
    g.fillStyle = teeth ? '#000000' : '#f7f7f2';
    g.beginPath(); g.arc(196, 210, teeth ? 32 : 25, 0, Math.PI * 2); g.arc(316, 210, teeth ? 32 : 25, 0, Math.PI * 2); g.fill();
    g.fillStyle = teeth ? '#3a0406' : '#520709';
    g.beginPath();
    g.moveTo(118, 270); g.quadraticCurveTo(256, teeth ? 410 : 370, 394, 270);
    g.quadraticCurveTo(256, 326, 118, 270); g.fill();
    if (teeth) {
      g.fillStyle = '#f3efe0';
      for (let i = 0; i < 9; i++) {
        const tx = 152 + i * 26;
        g.beginPath(); g.moveTo(tx - 9, 286); g.lineTo(tx + 9, 286); g.lineTo(tx, 336); g.closePath(); g.fill();
        g.beginPath(); g.moveTo(tx - 8, 354); g.lineTo(tx + 8, 354); g.lineTo(tx, 314); g.closePath(); g.fill();
      }
    }
    return new T.CanvasTexture(c);
  }

  function drawJS() {
    jsCtx.fillStyle = '#030202'; jsCtx.fillRect(0, 0, 420, 420);
    jsCtx.fillStyle = '#000'; jsCtx.beginPath(); jsCtx.arc(150, 165, 30, 0, Math.PI * 2); jsCtx.arc(270, 165, 30, 0, Math.PI * 2); jsCtx.fill();
    jsCtx.fillStyle = '#520709'; jsCtx.beginPath(); jsCtx.moveTo(75, 235); jsCtx.quadraticCurveTo(210, 365, 345, 235); jsCtx.fill();
    jsCtx.fillStyle = '#fff';
    for (let i = 0; i < 8; i++) {
      const x = 115 + i * 27;
      jsCtx.beginPath(); jsCtx.moveTo(x - 8, 248); jsCtx.lineTo(x + 8, 248); jsCtx.lineTo(x, 298); jsCtx.fill();
    }
  }
  drawJS();

  let staticFrame = 0;
  function renderStaticNoise(intensity) {
    if (intensity <= 0.02) {
      staticCanvas.style.opacity = '0'; staticOverlay.style.opacity = '0'; return;
    }
    staticOverlay.style.opacity = String(Math.min(0.88, intensity * 0.9));
    staticCanvas.style.opacity = String(Math.min(0.55, intensity * 0.6));
    if (++staticFrame % 2 !== 0) return;
    const sw = staticCanvas.width = 160, sh = staticCanvas.height = 90;
    const img = sctx.createImageData(sw, sh);
    const data = img.data;
    for (let i = 0; i < sw * sh; i++) {
      const v = Math.random() > 0.5 ? 255 : 0, idx = i * 4;
      data[idx] = v; data[idx + 1] = v; data[idx + 2] = v;
      data[idx + 3] = Math.random() < intensity * 0.65 ? Math.floor(Math.random() * 140) : 0;
    }
    sctx.putImageData(img, 0, 0);
  }

  // Pure Three.js r128 WebGL engine with multi-CDN fallback & context recovery
  let scene = null, camera = null, renderer = null, spotLight = null, use3D = false, threeReady = false;
  let arrow3D = null, smokeSpriteTex = null, arcaneRingTex = null, crossSpriteTex = null, THREE_LIB = null;

  function loadThreeMirror(urls, cb) {
    if (window.THREE) { cb(window.THREE); return; }
    let idx = 0;
    const next = () => {
      if (window.THREE) { cb(window.THREE); return; }
      if (idx >= urls.length) { cb(null); return; }
      const s = document.createElement('script');
      s.src = urls[idx++]; s.async = true;
      const timer = setTimeout(() => { s.onload = s.onerror = null; next(); }, 4500);
      s.onload = () => { clearTimeout(timer); cb(window.THREE || null); };
      s.onerror = () => { clearTimeout(timer); next(); };
      document.head.appendChild(s);
    };
    next();
  }

  function init3D(T) {
    if (!T) return false;
    THREE_LIB = T;
    try {
      if (renderer) { renderer.dispose(); renderer = null; }
      renderer = new T.WebGLRenderer({ canvas, antialias: false, powerPreference: 'default', preserveDrawingBuffer: false });
      renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.5));
      renderer.setSize(window.innerWidth, window.innerHeight);

      canvas.addEventListener('webglcontextlost', e => { e.preventDefault(); use3D = false; }, false);
      canvas.addEventListener('webglcontextrestored', () => { threeReady = init3D(THREE_LIB); }, false);

      scene = new T.Scene();
      scene.background = new T.Color(0x090805);
      scene.fog = new T.FogExp2(0x0b0a06, 0.032);

      camera = new T.PerspectiveCamera(72, window.innerWidth / window.innerHeight, 0.1, 450);
      scene.add(new T.AmbientLight(0x7c7046, 1.08));

      spotLight = new T.SpotLight(0xfff1c7, 3.1, 64, Math.PI / 4.6, 0.45, 1.15);
      scene.add(spotLight); scene.add(spotLight.target);

      const wallTex = makeWallTextures(T);
      const floorTex = makeFloorTex(T);
      const ceilTex = makeCeilTex(T);
      const outletTex = makeOutletTex(T);
      const genTex = makeGenTex(T);
      const posterTex = makeMapPosterTex(T);
      smokeSpriteTex = makeSmokeSpriteTex(T);
      arcaneRingTex = makeArcaneRingTex(T);
      crossSpriteTex = makeCrossSpriteTex(T);

      const wallPos = [];
      for (let r = 0; r < MAP_N; r++) {
        for (let c = 0; c < MAP_N; c++) {
          if (grid[r][c] === 1) wallPos.push([(c + 0.5) * CELL, WALL_H * 0.5, (r + 0.5) * CELL]);
        }
      }
      const wallInst = new T.InstancedMesh(
        new T.BoxGeometry(WALL_RENDER_SIZE, WALL_H, WALL_RENDER_SIZE),
        new T.MeshStandardMaterial({ map: wallTex.map, roughnessMap: wallTex.roughnessMap, roughness: 0.92 }),
        wallPos.length
      );
      wallInst.frustumCulled = false;
      const d = new T.Object3D();
      wallPos.forEach(([x, y, z], i) => { d.position.set(x, y, z); d.updateMatrix(); wallInst.setMatrixAt(i, d.matrix); });
      wallInst.instanceMatrix.needsUpdate = true;
      scene.add(wallInst);

      const pGeo = new T.PlaneGeometry(MAP_WORLD * 1.6, MAP_WORLD * 1.6);
      const floor = new T.Mesh(pGeo, new T.MeshStandardMaterial({ map: floorTex, roughness: 0.96, side: T.DoubleSide }));
      floor.rotation.x = -Math.PI / 2; floor.position.set(MAP_WORLD * 0.5, 0, MAP_WORLD * 0.5); floor.frustumCulled = false;
      scene.add(floor);
      const ceil = new T.Mesh(pGeo, new T.MeshStandardMaterial({ map: ceilTex, roughness: 0.96, side: T.DoubleSide }));
      ceil.rotation.x = Math.PI / 2; ceil.position.set(MAP_WORLD * 0.5, WALL_H, MAP_WORLD * 0.5); ceil.frustumCulled = false;
      scene.add(ceil);

      const outletGeo = new T.BoxGeometry(0.84, 1.05, 0.24);
      const outletMat = new T.MeshStandardMaterial({ map: outletTex, emissive: 0x0ea5e9, emissiveIntensity: 0.75, polygonOffset: true, polygonOffsetFactor: -2 });
      const ledGeo = new T.BoxGeometry(0.28, 0.12, 0.08);
      const ledMat = new T.MeshBasicMaterial({ color: 0x38bdf8 });
      for (const o of outlets) {
        const grp = new T.Group();
        const m = new T.Mesh(outletGeo, outletMat);
        const led = new T.Mesh(ledGeo, ledMat);
        led.position.set(0, 0.62, 0.12);
        grp.add(m, led);
        grp.position.set(o.x, 1.9, o.z); grp.rotation.y = o.yaw;
        scene.add(grp); o.mesh = grp;
      }

      const genBodyGeo = new T.BoxGeometry(1.25, 1.35, 0.78);
      const genBodyMat = new T.MeshStandardMaterial({ map: genTex, roughness: 0.75, polygonOffset: true, polygonOffsetFactor: -2 });
      for (const g of generators) {
        const grp = new T.Group();
        const body = new T.Mesh(genBodyGeo, genBodyMat);
        body.position.y = 0.675;
        grp.add(body); grp.position.set(g.x, 0, g.z); grp.rotation.y = g.yaw;
        scene.add(grp); g.mesh = grp;
      }

      const posterGeo = new T.PlaneGeometry(1.5, 1.5);
      const posterMat = new T.MeshBasicMaterial({ map: posterTex, side: T.DoubleSide, polygonOffset: true, polygonOffsetFactor: -3 });
      for (const mp of mapPosters) {
        const m = new T.Mesh(posterGeo, posterMat);
        m.position.set(mp.x, 2.35, mp.z); m.rotation.y = mp.yaw;
        scene.add(m); mp.mesh = m;
      }

      const shopMesh = new T.Mesh(new T.BoxGeometry(2.1, 2.4, 0.9), new T.MeshStandardMaterial({ color: 0xf59e0b, emissive: 0x78350f }));
      shopMesh.position.set(shopWall.x, 1.2, shopWall.z); shopMesh.rotation.y = shopWall.yaw; scene.add(shopMesh);

      const exitMesh = new T.Mesh(new T.BoxGeometry(2.0, 3.2, 0.4), new T.MeshStandardMaterial({ color: 0x34d399, emissive: 0x065f46 }));
      exitMesh.position.set(exitWall.x, 1.6, exitWall.z); exitMesh.rotation.y = exitWall.yaw; scene.add(exitMesh);

      const cardGeo = new T.BoxGeometry(0.65, 0.42, 0.08);
      const cardMat = new T.MeshBasicMaterial({ color: 0x60a5fa });
      for (const cd of cards) {
        if (cd.collected) continue;
        const m = new T.Mesh(cardGeo, cardMat);
        m.position.set(cd.x, 1.5, cd.z); scene.add(m); cd.mesh = m;
      }

      arrow3D = new T.Group();
      const arrowMat = new T.MeshBasicMaterial({ color: 0xf97316, transparent: true, opacity: 0.92, depthTest: false });
      const shaft = new T.Mesh(new T.CylinderGeometry(0.06, 0.06, 0.46, 10), arrowMat);
      shaft.rotation.x = Math.PI / 2; shaft.position.z = -0.1;
      const head = new T.Mesh(new T.ConeGeometry(0.16, 0.34, 12), arrowMat);
      head.rotation.x = Math.PI / 2; head.position.z = 0.28;
      arrow3D.add(shaft, head);
      arrow3D.renderOrder = 999; arrow3D.visible = false;
      scene.add(arrow3D);

      const texN = makeSmilerTex(T, 'normal'), texT = makeSmilerTex(T, 'teeth'), texP = makeSmilerTex(T, 'purify');
      for (const e of entities) {
        e.matNormal = new T.SpriteMaterial({ map: texN, transparent: true });
        e.matTeeth = new T.SpriteMaterial({ map: texT, transparent: true });
        e.matPurify = new T.SpriteMaterial({ map: texP, transparent: true });
        const sp = new T.Sprite(e.matNormal);
        sp.scale.set(4.4, 4.4, 1); sp.position.set(e.x, EYE_H, e.z);
        sp.visible = e.alive;
        scene.add(sp); e.sprite = sp;
      }
      use3D = true;
      return true;
    } catch (_) {
      use3D = false;
      return false;
    }
    function loop(now) {
    const dt = (now - lastTime) / 1000; lastTime = now;
    try { if (running || previewing) update(dt); } catch (_) {}
    rafId = requestAnimationFrame(loop);
  }

  loadThreeMirror([
    'https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js',
    'https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js',
    'https://unpkg.com/three@0.128.0/build/three.min.js'
  ], (T) => {
    if (T && init3D(T)) {
      threeReady = true;
      bootNote.textContent = 'Three.js r128 WebGL sẵn sàng (kéo để xoay, M phóng radar).';
    } else {
      bootNote.textContent = 'Sẵn sàng vào phòng (WebGL dự phòng).';
    }
    lastTime = performance.now();
    rafId = requestAnimationFrame(loop);
  });

  window.addEventListener('resize', () => {
    if (renderer && camera) {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    }
  });
})();
</script>
</body>
</html>

