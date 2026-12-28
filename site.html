<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<title>AIR-VR 3D — Симулятор с управлением жестами</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands@0.4.1675469240/hands.js"></script>
<style>
  :root {
    --bg: #070b14;
    --panel: rgba(11, 18, 32, 0.78);
    --panel-strong: rgba(12, 20, 38, 0.92);
    --border: rgba(103, 232, 249, 0.28);
    --accent: #38bdf8;
    --accent-2: #a855f7;
    --ok: #34d399;
    --warn: #fbbf24;
    --danger: #f87171;
    --text: #f1f5f9;
    --muted: #94a3b8;
  }

  * {
    box-sizing: border-box;
    -webkit-tap-highlight-color: transparent;
    user-select: none;
    -webkit-user-select: none;
  }

  html, body {
    margin: 0;
    padding: 0;
    width: 100%;
    height: 100%;
    height: 100dvh;
    overflow: hidden;
    background: var(--bg);
    color: var(--text);
    font-family: -apple-system, BlinkMacSystemFont, "Inter", "Segoe UI", Roboto, sans-serif;
    touch-action: none;
  }

  #canvas-container {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
    z-index: 1;
  }

  /* Subtle VR visor vignette */
  #visor-overlay {
    position: fixed;
    inset: 0;
    z-index: 2;
    pointer-events: none;
    background: radial-gradient(circle at center, transparent 58%, rgba(4, 8, 18, 0.55) 100%);
    transition: opacity 0.3s ease;
  }
  #visor-overlay.hidden-visor {
    opacity: 0;
  }

  /* Center reticle */
  #reticle {
    position: fixed;
    left: 50%;
    top: 50%;
    transform: translate(-50%, -50%);
    width: 18px;
    height: 18px;
    border: 2px solid rgba(255, 255, 255, 0.65);
    border-radius: 50%;
    z-index: 4;
    pointer-events: none;
    transition: transform 0.15s ease, border-color 0.15s ease, background 0.15s ease;
    box-shadow: 0 0 10px rgba(56, 189, 248, 0.45);
  }
  #reticle::after {
    content: "";
    position: absolute;
    left: 50%;
    top: 50%;
    width: 4px;
    height: 4px;
    transform: translate(-50%, -50%);
    background: #fff;
    border-radius: 50%;
  }
  #reticle.targeting {
    transform: translate(-50%, -50%) scale(1.35);
    border-color: var(--accent);
    background: rgba(56, 189, 248, 0.18);
  }
  #reticle.holding {
    transform: translate(-50%, -50%) scale(0.85);
    border-color: var(--ok);
    background: rgba(52, 211, 153, 0.3);
  }

  /* Floating hand air-cursor */
  #air-cursor {
    position: fixed;
    left: 50%;
    top: 50%;
    width: 42px;
    height: 42px;
    margin-left: -21px;
    margin-top: -21px;
    z-index: 60;
    pointer-events: none;
    opacity: 0;
    transition: opacity 0.18s ease;
  }
  #air-cursor.visible {
    opacity: 1;
  }
  #air-cursor svg {
    width: 42px;
    height: 42px;
    transform: rotate(-90deg);
  }
  #air-cursor .ring-bg {
    fill: rgba(56, 189, 248, 0.12);
    stroke: rgba(255, 255, 255, 0.35);
    stroke-width: 2.5;
  }
  #air-cursor .ring-fill {
    fill: none;
    stroke: var(--ok);
    stroke-width: 3.5;
    stroke-linecap: round;
    stroke-dasharray: 100.53;
    stroke-dashoffset: 100.53;
    transition: stroke-dashoffset 0.05s linear;
  }
  #air-cursor .dot {
    position: absolute;
    left: 50%;
    top: 50%;
    width: 8px;
    height: 8px;
    margin: -4px 0 0 -4px;
    border-radius: 50%;
    background: var(--accent);
    box-shadow: 0 0 12px var(--accent);
  }
  #air-cursor.pinch .dot {
    background: var(--ok);
    box-shadow: 0 0 14px var(--ok);
    transform: scale(1.3);
  }

  /* Top bar */
  #top-bar {
    position: fixed;
    top: max(10px, env(safe-area-inset-top));
    left: 10px;
    right: 10px;
    z-index: 20;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    pointer-events: none;
  }
  .top-group {
    display: flex;
    align-items: center;
    gap: 6px;
    pointer-events: auto;
    flex-wrap: wrap;
  }

  .glass-btn {
    background: var(--panel);
    color: var(--text);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 8px 11px;
    font-size: 12px;
    font-weight: 600;
    cursor: pointer;
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    display: inline-flex;
    align-items: center;
    gap: 6px;
    transition: transform 0.12s ease, background 0.18s ease, border-color 0.18s ease, box-shadow 0.18s ease;
    white-space: nowrap;
  }
  .glass-btn:active, .glass-btn.air-hover {
    transform: scale(1.05);
    border-color: var(--ok);
    box-shadow: 0 0 14px rgba(52, 211, 153, 0.35);
  }
  .glass-btn.active {
    background: rgba(56, 189, 248, 0.28);
    border-color: var(--accent);
    color: #fff;
  }
  .glass-btn.cam-on {
    background: rgba(52, 211, 153, 0.22);
    border-color: var(--ok);
  }

  /* Location switcher pills */
  #loc-bar {
    position: fixed;
    top: max(54px, calc(env(safe-area-inset-top) + 46px));
    left: 50%;
    transform: translateX(-50%);
    z-index: 19;
    display: flex;
    gap: 6px;
    padding: 4px;
    border-radius: 14px;
    background: rgba(8, 13, 24, 0.65);
    border: 1px solid rgba(148, 163, 184, 0.2);
    backdrop-filter: blur(10px);
    max-width: calc(100vw - 20px);
    overflow-x: auto;
    scrollbar-width: none;
  }
  #loc-bar::-webkit-scrollbar { display: none; }
  .loc-pill {
    background: transparent;
    color: var(--muted);
    border: 1px solid transparent;
    border-radius: 10px;
    padding: 6px 10px;
    font-size: 12px;
    font-weight: 600;
    cursor: pointer;
    white-space: nowrap;
    transition: all 0.18s ease;
  }
  .loc-pill.active {
    background: rgba(56, 189, 248, 0.25);
    border-color: rgba(56, 189, 248, 0.55);
    color: #fff;
  }
  .loc-pill.air-hover {
    border-color: var(--ok);
    color: #fff;
    background: rgba(52, 211, 153, 0.25);
  }

  /* Gesture & Target HUD status */
  #hud-status {
    position: fixed;
    top: max(98px, calc(env(safe-area-inset-top) + 92px));
    left: 50%;
    transform: translateX(-50%);
    z-index: 18;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 5px;
    pointer-events: none;
  }
  .status-badge {
    background: rgba(9, 15, 28, 0.76);
    border: 1px solid rgba(56, 189, 248, 0.3);
    border-radius: 999px;
    padding: 5px 12px;
    font-size: 12px;
    font-weight: 600;
    color: #e2e8f0;
    backdrop-filter: blur(8px);
    display: none;
    align-items: center;
    gap: 6px;
    box-shadow: 0 4px 16px rgba(0, 0, 0, 0.35);
  }
  .status-badge.show {
    display: inline-flex;
  }
  #target-label {
    border-color: rgba(168, 85, 247, 0.5);
    color: #f3e8ff;
  }

  /* Camera PIP preview */
  #cam-pip {
    position: fixed;
    right: 10px;
    top: max(56px, calc(env(safe-area-inset-top) + 50px));
    width: 148px;
    height: 112px;
    border-radius: 14px;
    overflow: hidden;
    border: 2px solid rgba(251, 191, 36, 0.75);
    background: #020617;
    z-index: 21;
    display: none;
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.55);
    transition: width 0.2s ease, height 0.2s ease, border-color 0.18s ease, box-shadow 0.18s ease;
  }
  #cam-pip.visible {
    display: block;
  }
  #cam-pip.hand-found {
    border-color: var(--ok);
    box-shadow: 0 0 18px rgba(52, 211, 153, 0.45);
  }
  #cam-pip.expanded {
    width: 240px;
    height: 180px;
  }
  #cam-video {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    transform: scaleX(-1);
    background: #020617;
  }
  #cam-canvas {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    transform: scaleX(-1);
    pointer-events: none;
  }
  #cam-pip.rear #cam-video,
  #cam-pip.rear #cam-canvas {
    transform: none;
  }
  #btn-flip-cam, #btn-bg-cal {
    position: absolute;
    top: 5px;
    z-index: 3;
    width: 26px;
    height: 26px;
    border-radius: 8px;
    border: 1px solid rgba(255,255,255,0.3);
    background: rgba(2, 6, 23, 0.76);
    color: #fff;
    font-size: 13px;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  #btn-flip-cam { right: 5px; }
  #btn-bg-cal { left: 5px; }
  #cam-pip-tag {
    position: absolute;
    left: 6px;
    bottom: 5px;
    font-size: 9px;
    font-weight: 700;
    padding: 2px 6px;
    border-radius: 6px;
    background: rgba(2, 6, 23, 0.75);
    color: var(--ok);
    letter-spacing: 0.03em;
  }

  /* Left Virtual Joystick */
  #joystick-zone {
    position: fixed;
    left: max(14px, env(safe-area-inset-left));
    bottom: max(18px, env(safe-area-inset-bottom));
    width: 132px;
    height: 132px;
    z-index: 22;
    touch-action: none;
  }
  #joystick-base {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    background: rgba(15, 23, 42, 0.45);
    border: 2px solid rgba(56, 189, 248, 0.35);
    backdrop-filter: blur(6px);
    position: relative;
    box-shadow: inset 0 0 18px rgba(56, 189, 248, 0.14);
  }
  #joystick-knob {
    width: 52px;
    height: 52px;
    border-radius: 50%;
    background: radial-gradient(circle at 35% 35%, #7dd3fc, #0284c7);
    border: 2px solid rgba(255, 255, 255, 0.7);
    position: absolute;
    left: 50%;
    top: 50%;
    transform: translate(-50%, -50%);
    box-shadow: 0 4px 14px rgba(2, 132, 199, 0.6);
    pointer-events: none;
  }

  /* Right Touch Action Buttons */
  #action-pad {
    position: fixed;
    right: max(14px, env(safe-area-inset-right));
    bottom: max(18px, env(safe-area-inset-bottom));
    z-index: 22;
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    gap: 10px;
  }
  .action-row {
    display: flex;
    gap: 10px;
  }
  .round-action {
    width: 60px;
    height: 60px;
    border-radius: 50%;
    background: var(--panel);
    border: 1.5px solid var(--border);
    color: var(--text);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 2px;
    font-size: 10px;
    font-weight: 700;
    cursor: pointer;
    backdrop-filter: blur(10px);
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.35);
    transition: transform 0.1s ease, background 0.15s ease, border-color 0.15s ease;
  }
  .round-action span.ico {
    font-size: 18px;
    line-height: 1;
  }
  .round-action:active, .round-action.air-hover {
    transform: scale(0.94);
    border-color: var(--ok);
    background: rgba(52, 211, 153, 0.25);
  }
  .round-action.active-hold {
    border-color: var(--ok);
    background: rgba(52, 211, 153, 0.3);
  }
  .round-action.primary {
    width: 68px;
    height: 68px;
    border-color: rgba(56, 189, 248, 0.55);
  }

  /* Object Settings Menu (stays open even after placing object!) */
  #obj-menu {
    position: fixed;
    left: 50%;
    top: 52%;
    transform: translate(-50%, -50%) scale(0.95);
    width: min(350px, calc(100vw - 24px));
    max-height: 72dvh;
    overflow-y: auto;
    background: var(--panel-strong);
    border: 1.5px solid rgba(56, 189, 248, 0.45);
    border-radius: 20px;
    padding: 16px;
    z-index: 40;
    backdrop-filter: blur(16px);
    -webkit-backdrop-filter: blur(16px);
    box-shadow: 0 20px 50px rgba(0, 0, 0, 0.65), 0 0 28px rgba(56, 189, 248, 0.18);
    display: none;
    opacity: 0;
    transition: opacity 0.2s ease, transform 0.2s ease;
  }
  #obj-menu.open {
    display: block;
    opacity: 1;
    transform: translate(-50%, -50%) scale(1);
  }
  .menu-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 12px;
    padding-bottom: 10px;
    border-bottom: 1px solid rgba(148, 163, 184, 0.2);
  }
  .menu-title {
    font-size: 15px;
    font-weight: 700;
    color: #fff;
  }
  .menu-sub {
    font-size: 11px;
    color: var(--muted);
    margin-top: 2px;
  }
  .menu-close {
    width: 34px;
    height: 34px;
    border-radius: 10px;
    background: rgba(248, 113, 113, 0.16);
    border: 1px solid rgba(248, 113, 113, 0.4);
    color: #fecaca;
    font-size: 16px;
    font-weight: 700;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .menu-close.air-hover {
    background: rgba(248, 113, 113, 0.45);
    border-color: #fff;
    transform: scale(1.08);
  }

  .menu-section {
    margin-bottom: 12px;
  }
  .menu-label {
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    color: var(--muted);
    margin-bottom: 7px;
    display: flex;
    justify-content: space-between;
  }
  .swatch-row {
    display: grid;
    grid-template-columns: repeat(6, 1fr);
    gap: 8px;
  }
  .swatch {
    height: 36px;
    border-radius: 10px;
    border: 2px solid rgba(255, 255, 255, 0.22);
    cursor: pointer;
    transition: transform 0.12s ease, border-color 0.15s ease;
  }
  .swatch.selected, .swatch.air-hover {
    transform: scale(1.1);
    border-color: #fff;
    box-shadow: 0 0 12px rgba(255, 255, 255, 0.45);
  }

  .step-row {
    display: grid;
    grid-template-columns: 44px 1fr 44px;
    align-items: center;
    gap: 8px;
  }
  .step-btn {
    height: 38px;
    border-radius: 10px;
    background: rgba(30, 41, 59, 0.9);
    border: 1px solid rgba(148, 163, 184, 0.32);
    color: #fff;
    font-size: 18px;
    font-weight: 700;
    cursor: pointer;
  }
  .step-btn.air-hover, .step-btn:active {
    background: rgba(52, 211, 153, 0.35);
    border-color: var(--ok);
  }
  .bar-track {
    height: 10px;
    border-radius: 999px;
    background: rgba(148, 163, 184, 0.2);
    overflow: hidden;
  }
  .bar-fill {
    height: 100%;
    border-radius: 999px;
    background: linear-gradient(90deg, var(--accent), var(--accent-2));
    transition: width 0.15s ease;
  }

  .menu-grid-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
  }
  .menu-btn {
    padding: 10px 8px;
    border-radius: 12px;
    background: rgba(30, 41, 59, 0.85);
    border: 1px solid rgba(148, 163, 184, 0.28);
    color: #f8fafc;
    font-size: 12px;
    font-weight: 600;
    cursor: pointer;
    text-align: center;
    transition: all 0.15s ease;
  }
  .menu-btn.on {
    background: rgba(56, 189, 248, 0.26);
    border-color: var(--accent);
  }
  .menu-btn.air-hover, .menu-btn:active {
    background: rgba(52, 211, 153, 0.35);
    border-color: var(--ok);
    transform: scale(1.03);
  }
  .menu-tip {
    margin-top: 8px;
    font-size: 11px;
    color: #93c5fd;
    background: rgba(56, 189, 248, 0.1);
    border: 1px solid rgba(56, 189, 248, 0.22);
    border-radius: 10px;
    padding: 7px 10px;
    line-height: 1.35;
  }

  /* Start & Help Modals */
  .modal-backdrop {
    position: fixed;
    inset: 0;
    z-index: 50;
    background: rgba(4, 8, 18, 0.82);
    backdrop-filter: blur(12px);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 16px;
  }
  .modal-backdrop.hidden {
    display: none;
  }
  .modal-card {
    width: min(440px, 100%);
    max-height: 88dvh;
    overflow-y: auto;
    background: rgba(12, 20, 38, 0.96);
    border: 1.5px solid rgba(56, 189, 248, 0.4);
    border-radius: 22px;
    padding: 20px;
    box-shadow: 0 24px 64px rgba(0, 0, 0, 0.65);
  }
  .modal-card h1 {
    margin: 0 0 6px;
    font-size: 20px;
    background: linear-gradient(90deg, #7dd3fc, #c084fc);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }
  .modal-card p {
    margin: 0 0 14px;
    font-size: 13px;
    color: var(--muted);
    line-height: 1.45;
  }
  .gesture-list {
    display: grid;
    gap: 8px;
    margin-bottom: 16px;
  }
  .gesture-item {
    display: flex;
    align-items: flex-start;
    gap: 10px;
    background: rgba(30, 41, 59, 0.55);
    border: 1px solid rgba(148, 163, 184, 0.18);
    border-radius: 12px;
    padding: 9px 11px;
    font-size: 12px;
    line-height: 1.35;
  }
  .gesture-item .g-ico {
    font-size: 18px;
    flex-shrink: 0;
    margin-top: 1px;
  }
  .gesture-item strong {
    color: #fff;
    display: block;
    margin-bottom: 1px;
  }
  .cta-stack {
    display: grid;
    gap: 8px;
  }
  .cta-primary {
    padding: 13px 16px;
    border-radius: 14px;
    border: none;
    background: linear-gradient(135deg, #0284c7, #7c3aed);
    color: #fff;
    font-size: 14px;
    font-weight: 700;
    cursor: pointer;
    box-shadow: 0 8px 24px rgba(2, 132, 199, 0.4);
  }
  .cta-secondary {
    padding: 11px 16px;
    border-radius: 14px;
    border: 1px solid rgba(148, 163, 184, 0.32);
    background: rgba(30, 41, 59, 0.75);
    color: #e2e8f0;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
  }

  /* Toast notification */
  #toast {
    position: fixed;
    bottom: max(162px, calc(env(safe-area-inset-bottom) + 156px));
    left: 50%;
    transform: translateX(-50%) translateY(10px);
    z-index: 55;
    background: rgba(15, 23, 42, 0.92);
    border: 1px solid rgba(56, 189, 248, 0.45);
    color: #fff;
    padding: 8px 14px;
    border-radius: 12px;
    font-size: 12px;
    font-weight: 600;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.2s ease, transform 0.2s ease;
    max-width: calc(100vw - 32px);
    text-align: center;
  }
  #toast.show {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }

  @media (min-width: 768px) {
    #cam-pip {
      width: 176px;
      height: 132px;
    }
  }
</style>
</head>
<body>

<div id="canvas-container"></div>
<div id="visor-overlay"></div>
<div id="reticle"></div>

<!-- Air-touch cursor for camera UI interaction -->
<div id="air-cursor">
  <svg viewBox="0 0 40 40">
    <circle class="ring-bg" cx="20" cy="20" r="16"></circle>
    <circle id="air-ring-fill" class="ring-fill" cx="20" cy="20" r="16"></circle>
  </svg>
  <div class="dot"></div>
</div>

<!-- Top Controls -->
<div id="top-bar">
  <div class="top-group">
    <button id="btn-cam" class="glass-btn" type="button">📷 Камера: ВЫКЛ</button>
    <button id="btn-mode" class="glass-btn active" type="button" title="Переключить режим трекинга">🧠 Режим: Hand AI</button>
    <button id="btn-help" class="glass-btn" type="button">✋ Жесты</button>
  </div>
  <div class="top-group">
    <button id="btn-sound" class="glass-btn active" type="button">🔊</button>
    <button id="btn-visor" class="glass-btn active" type="button">🥽</button>
    <button id="btn-fs" class="glass-btn" type="button">⛶</button>
  </div>
</div>

<!-- Locations Switcher -->
<div id="loc-bar">
  <button class="loc-pill active" data-loc="lab" type="button">🧪 Кибер-лаба</button>
  <button class="loc-pill" data-loc="forest" type="button">🌲 Ночной лес</button>
  <button class="loc-pill" data-loc="space" type="button">🚀 Орбита</button>
  <button class="loc-pill" data-loc="island" type="button">🏝️ Закат</button>
</div>

<!-- Live Gesture & Target Status -->
<div id="hud-status">
  <div id="gesture-badge" class="status-badge">✋ Ожидание руки...</div>
  <div id="target-label" class="status-badge"></div>
</div>

<!-- Camera PIP -->
<div id="cam-pip">
  <video id="cam-video" autoplay playsinline muted></video>
  <canvas id="cam-canvas" width="256" height="192"></canvas>
  <button id="btn-bg-cal" type="button" title="Запомнить фон без руки">🎯</button>
  <button id="btn-flip-cam" type="button" title="Переключить камеру">🔄</button>
  <div id="cam-pip-tag">HAND AI</div>
</div>

<!-- Virtual Joystick -->
<div id="joystick-zone">
  <div id="joystick-base">
    <div id="joystick-knob"></div>
  </div>
</div>

<!-- Touch Action Fallback Buttons -->
<div id="action-pad">
  <div class="action-row">
    <button id="btn-act-menu" class="round-action" type="button"><span class="ico">⚙️</span><span>Меню</span></button>
    <button id="btn-act-use" class="round-action" type="button"><span class="ico">⚡</span><span>Юзать</span></button>
  </div>
  <button id="btn-act-grab" class="round-action primary" type="button"><span class="ico">🤏</span><span id="grab-btn-txt">Взять</span></button>
</div>

<!-- Object Settings Menu -->
<div id="obj-menu" role="dialog" aria-label="Настройки предмета">
  <div class="menu-header">
    <div>
      <div id="menu-obj-name" class="menu-title">Предмет</div>
      <div id="menu-obj-state" class="menu-sub">Можно положить предмет — меню останется</div>
    </div>
    <button id="menu-close-btn" class="menu-close" type="button" aria-label="Закрыть">✕</button>
  </div>

  <div class="menu-section">
    <div class="menu-label"><span>Цвет свечения</span><span id="menu-color-val">#38bdf8</span></div>
    <div id="menu-swatches" class="swatch-row">
      <button class="swatch" data-color="#38bdf8" style="background:#38bdf8" type="button"></button>
      <button class="swatch" data-color="#a855f7" style="background:#a855f7" type="button"></button>
      <button class="swatch" data-color="#34d399" style="background:#34d399" type="button"></button>
      <button class="swatch" data-color="#fbbf24" style="background:#fbbf24" type="button"></button>
      <button class="swatch" data-color="#f43f5e" style="background:#f43f5e" type="button"></button>
      <button class="swatch" data-color="#ffffff" style="background:#ffffff" type="button"></button>
    </div>
  </div>

  <div class="menu-section">
    <div class="menu-label"><span>Размер</span><span id="menu-scale-val">1.0×</span></div>
    <div class="step-row">
      <button id="btn-scale-down" class="step-btn" type="button">−</button>
      <div class="bar-track"><div id="bar-scale" class="bar-fill" style="width:50%"></div></div>
      <button id="btn-scale-up" class="step-btn" type="button">+</button>
    </div>
  </div>

  <div class="menu-section">
    <div class="menu-label"><span>Мощность эффекта</span><span id="menu-power-val">60%</span></div>
    <div class="step-row">
      <button id="btn-power-down" class="step-btn" type="button">−</button>
      <div class="bar-track"><div id="bar-power" class="bar-fill" style="width:60%"></div></div>
      <button id="btn-power-up" class="step-btn" type="button">+</button>
    </div>
  </div>

  <div class="menu-grid-2">
    <button id="btn-toggle-active" class="menu-btn" type="button">⚡ Активировать</button>
    <button id="btn-toggle-float" class="menu-btn" type="button">🎈 Левитация: ВЫКЛ</button>
    <button id="btn-toggle-spin" class="menu-btn" type="button">🌀 Вращение: ВКЛ</button>
    <button id="btn-reset-obj" class="menu-btn" type="button">↺ На место</button>
  </div>

  <div class="menu-tip">
    💡 Нажимайте пальцем по экрану <b>или</b> наведите палец в воздухе перед камерой на кнопку и чуть приблизьте его (либо удержите 0.7с).
  </div>
</div>

<!-- Start / Gesture Guide Modal -->
<div id="start-modal" class="modal-backdrop">
  <div class="modal-card">
    <h1>AIR-VR 3D Симулятор</h1>
    <p>3D-мир для браузера с ощущением VR: ходьба джойстиком, обзор свайпом как в Roblox и полное управление руками через камеру.</p>
    <div class="gesture-list">
      <div class="gesture-item"><span class="g-ico">👋</span><div><strong>Мах рукой (влево/вправо/вверх/вниз)</strong>Поворот камеры в сторону взмаха</div></div>
      <div class="gesture-item"><span class="g-ico">☝️</span><div><strong>Один указательный палец (вверх/вниз/влево/вправо)</strong>Ходьба вперёд, назад, влево или вправо</div></div>
      <div class="gesture-item"><span class="g-ico">🤏</span><div><strong>Большой + Указательный (щипок)</strong>Взять предмет и перемещать его; отпустить — положить</div></div>
      <div class="gesture-item"><span class="g-ico">👌</span><div><strong>Большой + Средний палец</strong>Использовать предмет (свет, музыка, импульс, луч)</div></div>
      <div class="gesture-item"><span class="g-ico">💍</span><div><strong>Большой + Безымянный (держа предмет)</strong>Открыть меню настроек предмета. Потом предмет можно положить, а кнопки нажимать сенсором или в воздухе перед камерой!</div></div>
    </div>
    <div class="menu-grid-2" style="margin-bottom:12px;">
      <button id="pick-mode-ai" class="menu-btn on" type="button">🧠 Hand AI (21 точка)</button>
      <button id="pick-mode-cv" class="menu-btn" type="button">⚡ Локальный трекер</button>
    </div>
    <div id="mode-desc" class="menu-tip" style="margin-top:0;margin-bottom:12px;">
      <b>Hand AI:</b> точные жесты пальцами (щипок, средний+большой, безымянный+большой). Лучше работает в обычном браузере по HTTPS/localhost.
    </div>
    <div class="cta-stack">
      <button id="start-with-cam" class="cta-primary" type="button">📷 Запустить с камерой (Полный экран)</button>
      <button id="start-touch-only" class="cta-secondary" type="button">📱 Запустить без камеры (Джойстик + Сенсор)</button>
    </div>
  </div>
</div>

<div id="toast"></div>

<script>
(function() {
  'use strict';

  // ==================== AUDIO SYNTH (Web Audio API) ====================
  let audioCtx = null;
  let soundEnabled = true;
  let boomboxInterval = null;

  function ensureAudio() {
    if (!soundEnabled) return null;
    if (!audioCtx) {
      const AC = window.AudioContext || window.webkitAudioContext;
      if (AC) audioCtx = new AC();
    }
    if (audioCtx && audioCtx.state === 'suspended') {
      audioCtx.resume().catch(() => {});
    }
    return audioCtx;
  }

  function playTone(freq, duration, type = 'sine', gainVal = 0.08, slideTo = null) {
    const ctx = ensureAudio();
    if (!ctx) return;
    const now = ctx.currentTime;
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();
    osc.type = type;
    osc.frequency.setValueAtTime(freq, now);
    if (slideTo) osc.frequency.exponentialRampToValueAtTime(slideTo, now + duration);
    gain.gain.setValueAtTime(gainVal, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
    osc.connect(gain);
    gain.connect(ctx.destination);
    osc.start(now);
    osc.stop(now + duration);
  }

  const sfx = {
    grab: () => playTone(320, 0.11, 'triangle', 0.1, 560),
    drop: () => playTone(260, 0.12, 'sine', 0.09, 130),
    use: () => { playTone(440, 0.09, 'sine', 0.09, 880); setTimeout(() => playTone(660, 0.14, 'triangle', 0.07, 990), 50); },
    menu: () => playTone(520, 0.12, 'sine', 0.08, 780),
    click: () => playTone(740, 0.06, 'sine', 0.06, 920),
    warp: () => playTone(180, 0.35, 'sawtooth', 0.05, 620),
    laser: () => playTone(980, 0.18, 'sawtooth', 0.07, 180)
  };

  // ==================== TOAST ====================
  const toastEl = document.getElementById('toast');
  let toastTimer = null;
  function showToast(msg, ms = 2200) {
    toastEl.textContent = msg;
    toastEl.classList.add('show');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => toastEl.classList.remove('show'), ms);
  }

  // ==================== THREE.JS SCENE SETUP ====================
  const container = document.getElementById('canvas-container');
  const scene = new THREE.Scene();
  const camera = new THREE.PerspectiveCamera(72, window.innerWidth / window.innerHeight, 0.1, 140);

  let renderer;
  try {
    renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
  } catch (e) {
    container.innerHTML = '<div style="padding:24px;color:#fff;text-align:center;">WebGL недоступен в этом браузере.</div>';
    return;
  }
  renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.shadowMap.enabled = true;
  renderer.shadowMap.type = THREE.PCFSoftShadowMap;
  container.appendChild(renderer.domElement);

  // Player state
  const player = {
    pos: new THREE.Vector3(0, 1.65, 5.2),
    yaw: 0,
    pitch: -0.06,
    targetYaw: 0,
    targetPitch: -0.06,
    walkBob: 0,
    speed: 4.4
  };
  const camEuler = new THREE.Euler(0, 0, 0, 'YXZ');

  // Groups
  const envGroup = new THREE.Group();
  const interactGroup = new THREE.Group();
  const fxGroup = new THREE.Group();
  scene.add(envGroup);
  scene.add(interactGroup);
  scene.add(fxGroup);

  // Lights
  const ambientLight = new THREE.AmbientLight(0x88aaff, 0.55);
  scene.add(ambientLight);

  const dirLight = new THREE.DirectionalLight(0xffffff, 0.85);
  dirLight.position.set(8, 14, 6);
  dirLight.castShadow = true;
  dirLight.shadow.mapSize.set(1024, 1024);
  dirLight.shadow.camera.near = 1;
  dirLight.shadow.camera.far = 45;
  const d = 14;
  dirLight.shadow.camera.left = -d;
  dirLight.shadow.camera.right = d;
  dirLight.shadow.camera.top = d;
  dirLight.shadow.camera.bottom = -d;
  scene.add(dirLight);

  // Procedural grid texture
  function makeGridTexture(bgHex, lineHex) {
    const c = document.createElement('canvas');
    c.width = 256; c.height = 256;
    const g = c.getContext('2d');
    g.fillStyle = bgHex;
    g.fillRect(0, 0, 256, 256);
    g.strokeStyle = lineHex;
    g.lineWidth = 3;
    g.strokeRect(0, 0, 256, 256);
    g.strokeStyle = lineHex;
    g.globalAlpha = 0.35;
    g.lineWidth = 1;
    for (let i = 64; i < 256; i += 64) {
      g.beginPath(); g.moveTo(i, 0); g.lineTo(i, 256); g.stroke();
      g.beginPath(); g.moveTo(0, i); g.lineTo(256, i); g.stroke();
    }
    const tex = new THREE.CanvasTexture(c);
    tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
    tex.repeat.set(18, 18);
    return tex;
  }

  // ==================== INTERACTIVE 3D OBJECTS ====================
  let interactiveItems = [];
  let heldItem = null;
  let hoveredItem = null;
  let menuItem = null;
  let currentLocation = 'lab';
  let envAnimators = [];
  let activeParticles = [];

  function clearGroup(grp) {
    while (grp.children.length > 0) {
      const ch = grp.children[0];
      grp.remove(ch);
    }
  }

  function createInteractiveObjects() {
    clearGroup(interactGroup);
    interactiveItems = [];
    heldItem = null;
    hoveredItem = null;
    closeObjectMenu();
    stopBoombox();

    const defs = [
      {
        id: 'lamp',
        name: 'Плазменный фонарь',
        type: 'lamp',
        color: '#38bdf8',
        pos: new THREE.Vector3(-2.1, 1.15, 0.5),
        scale: 1.0,
        power: 0.7,
        active: true,
        floating: false,
        spinning: false
      },
      {
        id: 'orb',
        name: 'Голо-сфера',
        type: 'orb',
        color: '#a855f7',
        pos: new THREE.Vector3(0, 1.35, 0.0),
        scale: 1.0,
        power: 0.65,
        active: true,
        floating: true,
        spinning: true
      },
      {
        id: 'boombox',
        name: 'Синт-куб (Музыка)',
        type: 'boombox',
        color: '#34d399',
        pos: new THREE.Vector3(2.1, 1.1, 0.5),
        scale: 1.0,
        power: 0.6,
        active: false,
        floating: false,
        spinning: false
      },
      {
        id: 'crystal',
        name: 'Антиграв-кристалл',
        type: 'crystal',
        color: '#fbbf24',
        pos: new THREE.Vector3(-1.3, 1.2, -2.0),
        scale: 1.0,
        power: 0.75,
        active: false,
        floating: true,
        spinning: true
      },
      {
        id: 'blaster',
        name: 'Энерго-инструмент',
        type: 'blaster',
        color: '#f43f5e',
        pos: new THREE.Vector3(1.5, 1.15, -2.0),
        scale: 1.0,
        power: 0.7,
        active: false,
        floating: false,
        spinning: false
      }
    ];

    defs.forEach(def => {
      const root = new THREE.Group();
      root.position.copy(def.pos);
      const homePos = def.pos.clone();
      const baseColor = new THREE.Color(def.color);

      const glowMat = new THREE.MeshStandardMaterial({
        color: baseColor,
        emissive: baseColor,
        emissiveIntensity: def.active ? 0.9 : 0.2,
        roughness: 0.25,
        metalness: 0.5
      });
      const darkMat = new THREE.MeshStandardMaterial({
        color: 0x1e293b,
        roughness: 0.45,
        metalness: 0.7
      });

      const subParts = {};

      if (def.type === 'lamp') {
        const base = new THREE.Mesh(new THREE.CylinderGeometry(0.18, 0.24, 0.14, 18), darkMat);
        base.position.y = -0.22;
        const core = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.14, 0.36, 18), glowMat);
        const cap = new THREE.Mesh(new THREE.CylinderGeometry(0.2, 0.18, 0.1, 18), darkMat);
        cap.position.y = 0.22;
        const light = new THREE.PointLight(baseColor, def.active ? 2.6 : 0, 11);
        light.position.y = 0.1;
        root.add(base, core, cap, light);
        subParts.light = light;
      } else if (def.type === 'orb') {
        const core = new THREE.Mesh(new THREE.IcosahedronGeometry(0.24, 2), glowMat);
        const ring1 = new THREE.Mesh(new THREE.TorusGeometry(0.36, 0.022, 10, 32), glowMat);
        const ring2 = new THREE.Mesh(new THREE.TorusGeometry(0.42, 0.016, 10, 32), darkMat);
        ring2.rotation.x = Math.PI / 2;
        const light = new THREE.PointLight(baseColor, 1.5, 8);
        root.add(core, ring1, ring2, light);
        subParts.ring1 = ring1;
        subParts.ring2 = ring2;
        subParts.light = light;
      } else if (def.type === 'boombox') {
        const body = new THREE.Mesh(new THREE.BoxGeometry(0.56, 0.34, 0.28), darkMat);
        const spkL = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.11, 0.04, 18), glowMat);
        spkL.rotation.x = Math.PI / 2; spkL.position.set(-0.15, 0, 0.14);
        const spkR = spkL.clone();
        spkR.position.x = 0.15;
        const bar = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.05, 0.04), glowMat);
        bar.position.set(0, 0.14, 0.14);
        const light = new THREE.PointLight(baseColor, 0.5, 6);
        root.add(body, spkL, spkR, bar, light);
        subParts.spkL = spkL;
        subParts.spkR = spkR;
        subParts.bar = bar;
        subParts.light = light;
      } else if (def.type === 'crystal') {
        const shard = new THREE.Mesh(new THREE.OctahedronGeometry(0.28, 0), glowMat);
        shard.scale.set(0.85, 1.45, 0.85);
        const halo = new THREE.Mesh(new THREE.TorusGeometry(0.34, 0.018, 8, 24), glowMat);
        halo.rotation.x = Math.PI / 2;
        const light = new THREE.PointLight(baseColor, 1.4, 8);
        root.add(shard, halo, light);
        subParts.halo = halo;
        subParts.light = light;
      } else if (def.type === 'blaster') {
        const grip = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.24, 0.12), darkMat);
        grip.position.set(0, -0.14, 0.08);
        grip.rotation.x = 0.25;
        const barrel = new THREE.Mesh(new THREE.CylinderGeometry(0.075, 0.09, 0.52, 14), darkMat);
        barrel.rotation.x = Math.PI / 2;
        const tip = new THREE.Mesh(new THREE.CylinderGeometry(0.085, 0.085, 0.14, 14), glowMat);
        tip.rotation.x = Math.PI / 2;
        tip.position.z = -0.26;
        const light = new THREE.PointLight(baseColor, 0.8, 6);
        light.position.z = -0.32;
        root.add(grip, barrel, tip, light);
        subParts.light = light;
      }

      // Selection wireframe aura
      const aura = new THREE.Mesh(
        new THREE.SphereGeometry(0.48, 16, 12),
        new THREE.MeshBasicMaterial({ color: 0x38bdf8, wireframe: true, transparent: true, opacity: 0.0 })
      );
      root.add(aura);

      const item = {
        ...def,
        mesh: root,
        homePos,
        glowMat,
        aura,
        subParts,
        vel: new THREE.Vector3(),
        floatPhase: Math.random() * Math.PI * 2
      };

      root.traverse(obj => {
        if (obj.isMesh) {
          obj.castShadow = true;
          obj.receiveShadow = true;
          obj.userData.itemRef = item;
        }
      });

      interactGroup.add(root);
      interactiveItems.push(item);
      applyItemVisuals(item);
    });
  }

  function applyItemVisuals(item) {
    const col = new THREE.Color(item.color);
    item.glowMat.color.copy(col);
    item.glowMat.emissive.copy(col);
    const mult = 0.35 + item.power * 1.4;
    item.glowMat.emissiveIntensity = item.active ? 1.15 * mult : 0.22;
    item.mesh.scale.setScalar(item.scale);
    if (item.subParts.light) {
      item.subParts.light.color.copy(col);
      item.subParts.light.intensity = item.active ? (2.2 * mult) : 0.25;
    }
  }

  // ==================== LOCATIONS BUILDER ====================
  function buildLocation(locId) {
    currentLocation = locId;
    clearGroup(envGroup);
    envAnimators = [];

    document.querySelectorAll('.loc-pill').forEach(btn => {
      btn.classList.toggle('active', btn.dataset.loc === locId);
    });

    // Reset player slightly back
    player.pos.set(0, 1.65, 5.2);
    player.yaw = 0; player.targetYaw = 0;
    player.pitch = -0.05; player.targetPitch = -0.05;

    if (locId === 'lab') {
      scene.background = new THREE.Color(0x070d1b);
      scene.fog = new THREE.FogExp2(0x070d1b, 0.032);
      ambientLight.color.setHex(0x88b4ff); ambientLight.intensity = 0.6;
      dirLight.color.setHex(0xdbeafe); dirLight.intensity = 0.9;

      const floor = new THREE.Mesh(
        new THREE.PlaneGeometry(46, 46),
        new THREE.MeshStandardMaterial({ map: makeGridTexture('#0b1326', '#1e3a5f'), roughness: 0.4, metalness: 0.5 })
      );
      floor.rotation.x = -Math.PI / 2;
      floor.receiveShadow = true;
      envGroup.add(floor);

      // Pedestals for objects
      const pedPositions = [[-2.1, 0.5], [0, 0], [2.1, 0.5], [-1.3, -2], [1.5, -2]];
      pedPositions.forEach(([x, z]) => {
        const ped = new THREE.Mesh(
          new THREE.CylinderGeometry(0.45, 0.52, 0.72, 20),
          new THREE.MeshStandardMaterial({ color: 0x16223a, roughness: 0.35, metalness: 0.7 })
        );
        ped.position.set(x, 0.36, z);
        ped.receiveShadow = true; ped.castShadow = true;
        const rim = new THREE.Mesh(
          new THREE.TorusGeometry(0.46, 0.02, 8, 24),
          new THREE.MeshBasicMaterial({ color: 0x38bdf8 })
        );
        rim.rotation.x = Math.PI / 2; rim.position.set(x, 0.72, z);
        envGroup.add(ped, rim);
      });

      // Neon arch pillars
      for (let i = -2; i <= 2; i++) {
        const arch = new THREE.Mesh(
          new THREE.TorusGeometry(6.5, 0.12, 10, 48, Math.PI),
          new THREE.MeshStandardMaterial({ color: 0x1e293b, emissive: 0x0284c7, emissiveIntensity: 0.55 })
        );
        arch.position.set(0, 0, i * 3.8 - 2);
        envGroup.add(arch);
      }

      // Floating holographic ring overhead
      const topRing = new THREE.Mesh(
        new THREE.TorusGeometry(3.2, 0.05, 10, 48),
        new THREE.MeshBasicMaterial({ color: 0xa855f7 })
      );
      topRing.rotation.x = Math.PI / 2;
      topRing.position.set(0, 4.6, -0.5);
      envGroup.add(topRing);
      envAnimators.push((t) => { topRing.rotation.z = t * 0.4; topRing.position.y = 4.6 + Math.sin(t) * 0.15; });

    } else if (locId === 'forest') {
      scene.background = new THREE.Color(0x06101c);
      scene.fog = new THREE.FogExp2(0x06101c, 0.042);
      ambientLight.color.setHex(0x64748b); ambientLight.intensity = 0.55;
      dirLight.color.setHex(0xbfdbfe); dirLight.intensity = 0.75;

      const ground = new THREE.Mesh(
        new THREE.CircleGeometry(36, 40),
        new THREE.MeshStandardMaterial({ color: 0x10251c, roughness: 0.95 })
      );
      ground.rotation.x = -Math.PI / 2;
      ground.receiveShadow = true;
      envGroup.add(ground);

      // Moon
      const moon = new THREE.Mesh(
        new THREE.SphereGeometry(2.6, 20, 20),
        new THREE.MeshBasicMaterial({ color: 0xe0f2fe })
      );
      moon.position.set(-14, 18, -28);
      envGroup.add(moon);

      // Stylized low-poly pine trees in a clearing
      const trunkMat = new THREE.MeshStandardMaterial({ color: 0x452818, roughness: 0.9 });
      const leafMat = new THREE.MeshStandardMaterial({ color: 0x14532d, roughness: 0.85 });
      for (let i = 0; i < 34; i++) {
        const ang = (i / 34) * Math.PI * 2 + (i % 3) * 0.12;
        const rad = 7.5 + (i % 5) * 2.8;
        const tree = new THREE.Group();
        const h = 0.85 + (i % 4) * 0.25;
        const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.22, 0.3, 1.5, 7), trunkMat);
        trunk.position.y = 0.75;
        const c1 = new THREE.Mesh(new THREE.ConeGeometry(1.5, 2.6, 7), leafMat);
        c1.position.y = 2.4;
        const c2 = new THREE.Mesh(new THREE.ConeGeometry(1.15, 2.2, 7), leafMat);
        c2.position.y = 3.8;
        tree.add(trunk, c1, c2);
        tree.scale.setScalar(h);
        tree.position.set(Math.cos(ang) * rad, 0, Math.sin(ang) * rad);
        envGroup.add(tree);
      }

      // Campfire in background
      const fireLight = new THREE.PointLight(0xf97316, 2.5, 14);
      fireLight.position.set(0, 0.9, -4.5);
      const flame = new THREE.Mesh(
        new THREE.ConeGeometry(0.35, 0.9, 8),
        new THREE.MeshBasicMaterial({ color: 0xfb923c })
      );
      flame.position.set(0, 0.45, -4.5);
      envGroup.add(fireLight, flame);
      for (let i = 0; i < 8; i++) {
        const a = (i / 8) * Math.PI * 2;
        const stone = new THREE.Mesh(new THREE.DodecahedronGeometry(0.22, 0), new THREE.MeshStandardMaterial({ color: 0x475569 }));
        stone.position.set(Math.cos(a) * 0.75, 0.14, -4.5 + Math.sin(a) * 0.75);
        envGroup.add(stone);
      }

      // Fireflies
      const flies = [];
      for (let i = 0; i < 24; i++) {
        const f = new THREE.Mesh(new THREE.SphereGeometry(0.05, 6, 6), new THREE.MeshBasicMaterial({ color: 0xfef08a }));
        f.position.set((Math.random() - 0.5) * 14, 0.8 + Math.random() * 2.5, (Math.random() - 0.5) * 14);
        f.userData.baseY = f.position.y;
        f.userData.spd = 1 + Math.random() * 1.5;
        envGroup.add(f);
        flies.push(f);
      }
      envAnimators.push((t) => {
        flame.scale.y = 0.85 + Math.sin(t * 14) * 0.18;
        fireLight.intensity = 2.2 + Math.sin(t * 11) * 0.45;
        flies.forEach((f, idx) => {
          f.position.y = f.userData.baseY + Math.sin(t * f.userData.spd + idx) * 0.35;
        });
      });

    } else if (locId === 'space') {
      scene.background = new THREE.Color(0x02040a);
      scene.fog = new THREE.FogExp2(0x02040a, 0.015);
      ambientLight.color.setHex(0x94a3b8); ambientLight.intensity = 0.55;
      dirLight.color.setHex(0xe0e7ff); dirLight.intensity = 1.0;

      // Deck platform
      const deck = new THREE.Mesh(
        new THREE.CylinderGeometry(9.5, 10.2, 0.4, 24),
        new THREE.MeshStandardMaterial({ map: makeGridTexture('#111827', '#38bdf8'), roughness: 0.35, metalness: 0.75 })
      );
      deck.position.y = -0.2;
      deck.receiveShadow = true;
      envGroup.add(deck);

      // Glowing safety rim
      const rim = new THREE.Mesh(
        new THREE.TorusGeometry(9.5, 0.08, 10, 48),
        new THREE.MeshBasicMaterial({ color: 0x38bdf8 })
      );
      rim.rotation.x = Math.PI / 2;
      rim.position.y = 0.05;
      envGroup.add(rim);

      // Giant ringed planet outside
      const planet = new THREE.Mesh(
        new THREE.SphereGeometry(8.5, 32, 32),
        new THREE.MeshStandardMaterial({ color: 0x4f46e5, emissive: 0x1e1b4b, roughness: 0.7 })
      );
      planet.position.set(14, 7, -28);
      const pRing = new THREE.Mesh(
        new THREE.RingGeometry(11, 15.5, 48),
        new THREE.MeshBasicMaterial({ color: 0x818cf8, side: THREE.DoubleSide, transparent: true, opacity: 0.45 })
      );
      pRing.rotation.x = Math.PI * 0.38;
      pRing.rotation.y = 0.25;
      planet.add(pRing);
      envGroup.add(planet);

      // Starfield
      const starGeo = new THREE.BufferGeometry();
      const starPos = [];
      for (let i = 0; i < 600; i++) {
        const r = 35 + Math.random() * 45;
        const theta = Math.random() * Math.PI * 2;
        const phi = Math.acos(2 * Math.random() - 1);
        starPos.push(r * Math.sin(phi) * Math.cos(theta), r * Math.cos(phi), r * Math.sin(phi) * Math.sin(theta));
      }
      starGeo.setAttribute('position', new THREE.Float32BufferAttribute(starPos, 3));
      const stars = new THREE.Points(starGeo, new THREE.PointsMaterial({ color: 0xffffff, size: 0.22 }));
      envGroup.add(stars);

      envAnimators.push((t) => {
        planet.rotation.y = t * 0.06;
        stars.rotation.y = t * 0.01;
      });

    } else if (locId === 'island') {
      scene.background = new THREE.Color(0x2a1437);
      scene.fog = new THREE.FogExp2(0x3b1742, 0.024);
      ambientLight.color.setHex(0xfdba74); ambientLight.intensity = 0.75;
      dirLight.color.setHex(0xfb923c); dirLight.intensity = 1.1;

      // Sand island
      const sand = new THREE.Mesh(
        new THREE.CylinderGeometry(8.5, 11.5, 0.7, 28),
        new THREE.MeshStandardMaterial({ color: 0xd9a066, roughness: 0.9 })
      );
      sand.position.y = -0.35;
      sand.receiveShadow = true;
      envGroup.add(sand);

      // Ocean
      const ocean = new THREE.Mesh(
        new THREE.PlaneGeometry(120, 120),
        new THREE.MeshStandardMaterial({ color: 0x0e4d64, emissive: 0x072638, roughness: 0.2, metalness: 0.65 })
      );
      ocean.rotation.x = -Math.PI / 2;
      ocean.position.y = -0.32;
      envGroup.add(ocean);

      // Sunset sun
      const sun = new THREE.Mesh(
        new THREE.SphereGeometry(5.5, 24, 24),
        new THREE.MeshBasicMaterial({ color: 0xfb7185 })
      );
      sun.position.set(0, 5.5, -40);
      envGroup.add(sun);

      // Palm trees
      const palmAngles = [0.6, 2.2, 3.8, 5.4];
      palmAngles.forEach(ang => {
        const palm = new THREE.Group();
        const trunk = new THREE.Mesh(
          new THREE.CylinderGeometry(0.16, 0.28, 4.2, 8),
          new THREE.MeshStandardMaterial({ color: 0x78350f, roughness: 0.9 })
        );
        trunk.position.y = 2.1;
        trunk.rotation.z = 0.12;
        palm.add(trunk);
        for (let k = 0; k < 6; k++) {
          const leaf = new THREE.Mesh(
            new THREE.BoxGeometry(0.45, 0.08, 2.1),
            new THREE.MeshStandardMaterial({ color: 0x15803d, roughness: 0.8 })
          );
          leaf.position.set(-0.25, 4.1, 0);
          leaf.rotation.y = (k / 6) * Math.PI * 2;
          leaf.rotation.x = 0.35;
          palm.add(leaf);
        }
        palm.position.set(Math.cos(ang) * 6.8, 0, Math.sin(ang) * 6.8);
        envGroup.add(palm);
      });

      envAnimators.push((t) => {
        ocean.position.y = -0.32 + Math.sin(t * 1.4) * 0.06;
      });
    }

    createInteractiveObjects();
  }

  // ==================== OBJECT ACTIONS (USE, GRAB, MENU) ====================
  function stopBoombox() {
    if (boomboxInterval) {
      clearInterval(boomboxInterval);
      boomboxInterval = null;
    }
  }

  function startBoombox(item) {
    stopBoombox();
    let step = 0;
    const notes = [261.63, 329.63, 392.0, 523.25, 392.0, 329.63, 293.66, 392.0];
    const ms = Math.max(160, Math.round(420 - item.power * 220));
    boomboxInterval = setInterval(() => {
      if (!item.active) { stopBoombox(); return; }
      const f = notes[step % notes.length];
      playTone(f, 0.16, 'triangle', 0.06);
      if (step % 2 === 0) playTone(95, 0.11, 'sine', 0.09, 45);
      step++;
    }, ms);
  }

  function spawnPulseRing(pos, colorHex, maxScale = 4.5) {
    const ring = new THREE.Mesh(
      new THREE.RingGeometry(0.15, 0.3, 32),
      new THREE.MeshBasicMaterial({ color: colorHex, side: THREE.DoubleSide, transparent: true, opacity: 0.9 })
    );
    ring.position.copy(pos);
    ring.rotation.x = -Math.PI / 2;
    fxGroup.add(ring);
    activeParticles.push({ mesh: ring, life: 0, maxLife: 0.55, type: 'ring', maxScale });
  }

  function spawnBeam(startPos, dir, colorHex, power) {
    const len = 6 + power * 6;
    const beam = new THREE.Mesh(
      new THREE.CylinderGeometry(0.035, 0.035, len, 10),
      new THREE.MeshBasicMaterial({ color: colorHex, transparent: true, opacity: 0.92 })
    );
    beam.position.copy(startPos).addScaledVector(dir, len * 0.5);
    beam.quaternion.setFromUnitVectors(new THREE.Vector3(0, 1, 0), dir.clone().normalize());
    fxGroup.add(beam);
    activeParticles.push({ mesh: beam, life: 0, maxLife: 0.25, type: 'beam' });
  }

  function useItem(item) {
    if (!item) {
      showToast('Наведитесь на предмет или возьмите его, чтобы использовать');
      return;
    }
    if (item.type === 'blaster') {
      item.active = true;
      applyItemVisuals(item);
      sfx.laser();
      const fwd = new THREE.Vector3(0, 0, -1).applyQuaternion(camera.quaternion);
      spawnBeam(item.mesh.position.clone(), fwd, item.color, item.power);
      showToast('⚡ Выстрел энерго-луча!');
      setTimeout(() => { item.active = false; applyItemVisuals(item); syncMenuUI(); }, 260);
    } else if (item.type === 'crystal') {
      item.active = !item.active;
      applyItemVisuals(item);
      sfx.use();
      spawnPulseRing(item.mesh.position.clone(), item.color, 5 + item.power * 3);
      // Bounce nearby items
      interactiveItems.forEach(other => {
        if (other !== item && other !== heldItem) {
          other.vel.y = 2.6 + item.power * 2.4;
        }
      });
      showToast('✨ Гравитационный импульс!');
    } else if (item.type === 'boombox') {
      item.active = !item.active;
      applyItemVisuals(item);
      if (item.active) {
        startBoombox(item);
        showToast('🎵 Синт-куб: музыка включена');
      } else {
        stopBoombox();
        showToast('🔇 Синт-куб: пауза');
      }
    } else {
      item.active = !item.active;
      applyItemVisuals(item);
      sfx.use();
      spawnPulseRing(item.mesh.position.clone(), item.color, 2.5);
      showToast(`${item.name}: ${item.active ? 'ВКЛ' : 'ВЫКЛ'}`);
    }
    syncMenuUI();
  }

  const grabBtnTxt = document.getElementById('grab-btn-txt');
  const btnActGrab = document.getElementById('btn-act-grab');

  function grabItem(item) {
    if (!item) return;
    heldItem = item;
    heldItem.vel.set(0, 0, 0);
    sfx.grab();
    grabBtnTxt.textContent = 'Отпустить';
    btnActGrab.classList.add('active-hold');
    showToast(`🤏 Взято: ${item.name}`, 1500);
  }

  function releaseItem() {
    if (!heldItem) return;
    const dropped = heldItem;
    heldItem = null;
    sfx.drop();
    grabBtnTxt.textContent = 'Взять';
    btnActGrab.classList.remove('active-hold');
    showToast(`📦 Положено: ${dropped.name}`, 1300);
  }

  // ==================== OBJECT SETTINGS MENU ====================
  const objMenuEl = document.getElementById('obj-menu');
  const menuObjName = document.getElementById('menu-obj-name');
  const menuColorVal = document.getElementById('menu-color-val');
  const menuScaleVal = document.getElementById('menu-scale-val');
  const menuPowerVal = document.getElementById('menu-power-val');
  const barScale = document.getElementById('bar-scale');
  const barPower = document.getElementById('bar-power');
  const btnToggleActive = document.getElementById('btn-toggle-active');
  const btnToggleFloat = document.getElementById('btn-toggle-float');
  const btnToggleSpin = document.getElementById('btn-toggle-spin');

  function openObjectMenu(item) {
    if (!item) {
      showToast('Сначала возьмите предмет, чтобы открыть его настройки');
      return;
    }
    menuItem = item;
    objMenuEl.classList.add('open');
    sfx.menu();
    syncMenuUI();
    showToast(`⚙️ Настройки: ${item.name}`, 1800);
  }

  function closeObjectMenu() {
    menuItem = null;
    objMenuEl.classList.remove('open');
  }

  function syncMenuUI() {
    if (!menuItem) return;
    menuObjName.textContent = `⚙️ ${menuItem.name}`;
    menuColorVal.textContent = menuItem.color.toUpperCase();
    menuScaleVal.textContent = `${menuItem.scale.toFixed(1)}×`;
    barScale.style.width = `${Math.round(((menuItem.scale - 0.5) / 1.5) * 100)}%`;
    menuPowerVal.textContent = `${Math.round(menuItem.power * 100)}%`;
    barPower.style.width = `${Math.round(menuItem.power * 100)}%`;

    btnToggleActive.textContent = menuItem.active ? '⚡ Статус: ВКЛ' : '⚡ Статус: ВЫКЛ';
    btnToggleActive.classList.toggle('on', menuItem.active);
    btnToggleFloat.textContent = menuItem.floating ? '🎈 Левитация: ВКЛ' : '🎈 Левитация: ВЫКЛ';
    btnToggleFloat.classList.toggle('on', menuItem.floating);
    btnToggleSpin.textContent = menuItem.spinning ? '🌀 Вращение: ВКЛ' : '🌀 Вращение: ВЫКЛ';
    btnToggleSpin.classList.toggle('on', menuItem.spinning);

    document.querySelectorAll('#menu-swatches .swatch').forEach(sw => {
      sw.classList.toggle('selected', sw.dataset.color.toLowerCase() === menuItem.color.toLowerCase());
    });
  }

  // Menu listeners
  document.getElementById('menu-close-btn').addEventListener('click', () => { sfx.click(); closeObjectMenu(); });
  document.querySelectorAll('#menu-swatches .swatch').forEach(sw => {
    sw.addEventListener('click', () => {
      if (!menuItem) return;
      menuItem.color = sw.dataset.color;
      applyItemVisuals(menuItem);
      syncMenuUI();
      sfx.click();
    });
  });
  document.getElementById('btn-scale-down').addEventListener('click', () => {
    if (!menuItem) return;
    menuItem.scale = Math.max(0.5, +(menuItem.scale - 0.2).toFixed(2));
    applyItemVisuals(menuItem); syncMenuUI(); sfx.click();
  });
  document.getElementById('btn-scale-up').addEventListener('click', () => {
    if (!menuItem) return;
    menuItem.scale = Math.min(2.0, +(menuItem.scale + 0.2).toFixed(2));
    applyItemVisuals(menuItem); syncMenuUI(); sfx.click();
  });
  document.getElementById('btn-power-down').addEventListener('click', () => {
    if (!menuItem) return;
    menuItem.power = Math.max(0.1, +(menuItem.power - 0.15).toFixed(2));
    applyItemVisuals(menuItem);
    if (menuItem.type === 'boombox' && menuItem.active) startBoombox(menuItem);
    syncMenuUI(); sfx.click();
  });
  document.getElementById('btn-power-up').addEventListener('click', () => {
    if (!menuItem) return;
    menuItem.power = Math.min(1.0, +(menuItem.power + 0.15).toFixed(2));
    applyItemVisuals(menuItem);
    if (menuItem.type === 'boombox' && menuItem.active) startBoombox(menuItem);
    syncMenuUI(); sfx.click();
  });
  btnToggleActive.addEventListener('click', () => { if (menuItem) useItem(menuItem); });
  btnToggleFloat.addEventListener('click', () => {
    if (!menuItem) return;
    menuItem.floating = !menuItem.floating;
    syncMenuUI(); sfx.click();
  });
  btnToggleSpin.addEventListener('click', () => {
    if (!menuItem) return;
    menuItem.spinning = !menuItem.spinning;
    syncMenuUI(); sfx.click();
  });
  document.getElementById('btn-reset-obj').addEventListener('click', () => {
    if (!menuItem) return;
    menuItem.mesh.position.copy(menuItem.homePos);
    menuItem.vel.set(0, 0, 0);
    menuItem.scale = 1.0;
    applyItemVisuals(menuItem);
    syncMenuUI(); sfx.click();
    showToast('Предмет возвращён на место');
  });

  // ==================== RAYCAST TARGETING ====================
  const raycaster = new THREE.Raycaster();
  const reticleEl = document.getElementById('reticle');
  const targetLabelEl = document.getElementById('target-label');

  function findTargetItem(ndcX = 0, ndcY = 0) {
    raycaster.setFromCamera(new THREE.Vector2(ndcX, ndcY), camera);
    const hits = raycaster.intersectObjects(interactGroup.children, true);
    for (const hit of hits) {
      if (hit.distance <= 8.5 && hit.object.userData.itemRef) {
        return hit.object.userData.itemRef;
      }
    }
    // Fallback: closest item within gentle cone in front of camera
    const camDir = new THREE.Vector3(0, 0, -1).applyQuaternion(camera.quaternion);
    let best = null, bestScore = 999;
    for (const item of interactiveItems) {
      const toObj = item.mesh.position.clone().sub(camera.position);
      const dist = toObj.length();
      if (dist > 6.5) continue;
      const angle = camDir.angleTo(toObj.normalize());
      if (angle < 0.24 && dist * (1 + angle * 3) < bestScore) {
        bestScore = dist * (1 + angle * 3);
        best = item;
      }
    }
    return best;
  }

  // ==================== TOUCH & KEYBOARD CONTROLS (Roblox-style) ====================
  const joyZone = document.getElementById('joystick-zone');
  const joyKnob = document.getElementById('joystick-knob');
  const joyInput = { x: 0, y: 0, touchId: null };
  const keys = {};

  function updateJoystick(clientX, clientY) {
    const rect = joyZone.getBoundingClientRect();
    const cx = rect.left + rect.width / 2;
    const cy = rect.top + rect.height / 2;
    const maxR = rect.width * 0.36;
    let dx = clientX - cx;
    let dy = clientY - cy;
    const dist = Math.hypot(dx, dy);
    if (dist > maxR) {
      dx = (dx / dist) * maxR;
      dy = (dy / dist) * maxR;
    }
    joyKnob.style.transform = `translate(calc(-50% + ${dx}px), calc(-50% + ${dy}px))`;
    joyInput.x = dx / maxR;
    joyInput.y = -dy / maxR; // up = +1 forward
  }

  function resetJoystick() {
    joyInput.x = 0; joyInput.y = 0; joyInput.touchId = null;
    joyKnob.style.transform = 'translate(-50%, -50%)';
  }

  joyZone.addEventListener('pointerdown', (e) => {
    ensureAudio();
    joyInput.touchId = e.pointerId;
    joyZone.setPointerCapture(e.pointerId);
    updateJoystick(e.clientX, e.clientY);
  });
  joyZone.addEventListener('pointermove', (e) => {
    if (e.pointerId === joyInput.touchId) updateJoystick(e.clientX, e.clientY);
  });
  joyZone.addEventListener('pointerup', (e) => {
    if (e.pointerId === joyInput.touchId) resetJoystick();
  });
  joyZone.addEventListener('pointercancel', resetJoystick);

  // Roblox-style camera drag on 3D canvas
  const lookDrag = { active: false, pointerId: null, lastX: 0, lastY: 0 };
  const canvasEl = renderer.domElement;
  canvasEl.addEventListener('pointerdown', (e) => {
    ensureAudio();
    lookDrag.active = true;
    lookDrag.pointerId = e.pointerId;
    lookDrag.lastX = e.clientX;
    lookDrag.lastY = e.clientY;
  });
  window.addEventListener('pointermove', (e) => {
    if (!lookDrag.active || e.pointerId !== lookDrag.pointerId) return;
    const dx = e.clientX - lookDrag.lastX;
    const dy = e.clientY - lookDrag.lastY;
    lookDrag.lastX = e.clientX;
    lookDrag.lastY = e.clientY;
    player.targetYaw -= dx * 0.0052;
    player.targetPitch = Math.max(-1.25, Math.min(1.25, player.targetPitch - dy * 0.0046));
  });
  window.addEventListener('pointerup', (e) => {
    if (e.pointerId === lookDrag.pointerId) lookDrag.active = false;
  });
  window.addEventListener('pointercancel', () => { lookDrag.active = false; });

  // Desktop keyboard fallback
  window.addEventListener('keydown', (e) => {
    keys[e.code] = true;
    if (e.code === 'KeyE') {
      if (heldItem) releaseItem(); else grabItem(hoveredItem || findTargetItem(0, 0));
    } else if (e.code === 'KeyF') {
      useItem(heldItem || hoveredItem || findTargetItem(0, 0));
    } else if (e.code === 'KeyQ') {
      if (objMenuEl.classList.contains('open')) closeObjectMenu();
      else openObjectMenu(heldItem || hoveredItem);
    }
  });
  window.addEventListener('keyup', (e) => { keys[e.code] = false; });

  // Touch Action Buttons
  btnActGrab.addEventListener('click', () => {
    ensureAudio();
    if (heldItem) releaseItem();
    else grabItem(hoveredItem || findTargetItem(0, 0));
  });
  document.getElementById('btn-act-use').addEventListener('click', () => {
    ensureAudio();
    useItem(heldItem || hoveredItem || findTargetItem(0, 0));
  });
  document.getElementById('btn-act-menu').addEventListener('click', () => {
    ensureAudio();
    if (objMenuEl.classList.contains('open')) closeObjectMenu();
    else openObjectMenu(heldItem || hoveredItem || findTargetItem(0, 0));
  });

  // Top bar & location buttons
  document.querySelectorAll('.loc-pill').forEach(btn => {
    btn.addEventListener('click', () => {
      ensureAudio();
      sfx.warp();
      buildLocation(btn.dataset.loc);
      showToast(`Локация: ${btn.textContent}`, 1600);
    });
  });

  const btnSound = document.getElementById('btn-sound');
  btnSound.addEventListener('click', () => {
    soundEnabled = !soundEnabled;
    btnSound.textContent = soundEnabled ? '🔊' : '🔇';
    btnSound.classList.toggle('active', soundEnabled);
    if (!soundEnabled) stopBoombox();
  });

  const visorEl = document.getElementById('visor-overlay');
  const btnVisor = document.getElementById('btn-visor');
  btnVisor.addEventListener('click', () => {
    const hidden = visorEl.classList.toggle('hidden-visor');
    btnVisor.classList.toggle('active', !hidden);
  });

  function toggleFullscreen() {
    if (!document.fullscreenElement) {
      const el = document.documentElement;
      if (el.requestFullscreen) el.requestFullscreen().catch(() => {});
      else if (el.webkitRequestFullscreen) el.webkitRequestFullscreen();
    } else {
      if (document.exitFullscreen) document.exitFullscreen().catch(() => {});
    }
  }
  document.getElementById('btn-fs').addEventListener('click', toggleFullscreen);

  const startModal = document.getElementById('start-modal');
  document.getElementById('btn-help').addEventListener('click', () => {
    startModal.classList.remove('hidden');
  });
  document.getElementById('start-touch-only').addEventListener('click', () => {
    ensureAudio();
    startModal.classList.add('hidden');
  });
  document.getElementById('start-with-cam').addEventListener('click', () => {
    ensureAudio();
    startModal.classList.add('hidden');
    toggleFullscreen();
    if (!handState.cameraActive) startCameraHands();
  });

  // ==================== CAMERA HAND TRACKING (MediaPipe Hands) ====================
  const btnCam = document.getElementById('btn-cam');
  const camPip = document.getElementById('cam-pip');
  const camVideo = document.getElementById('cam-video');
  const camCanvas = document.getElementById('cam-canvas');
  const camCtx = camCanvas.getContext('2d');
  const gestureBadge = document.getElementById('gesture-badge');
  const airCursor = document.getElementById('air-cursor');
  const airRingFill = document.getElementById('air-ring-fill');

  const handState = {
    cameraActive: false,
    facingMode: 'user',
    stream: null,
    handLandmarker: null,
    handsInstance: null,
    lastVideoTime: -1,
    busy: false,
    visible: false,
    // Smoothed screen cursor (0..1)
    cx: 0.5,
    cy: 0.5,
    depthScale: 0.18,
    prevDepthScale: 0.18,
    // Gesture flags
    pinchIndex: false,
    pinchMiddle: false,
    pinchRing: false,
    wasPinchIndex: false,
    wasPinchMiddle: false,
    wasPinchRing: false,
    // Pointing walk vector
    walkX: 0,
    walkY: 0,
    // Wave swipe detection
    palmHistory: [],
    lastWaveTime: 0,
    // Air-UI hover & dwell / poke
    hoverEl: null,
    hoverStart: 0,
    lastAirClick: 0
  };

  function dist2D(a, b) {
    return Math.hypot(a.x - b.x, a.y - b.y);
  }

  function isFingerExtended(lm, tipIdx, pipIdx, factor = 1.08) {
    const wrist = lm[0];
    return dist2D(wrist, lm[tipIdx]) > dist2D(wrist, lm[pipIdx]) * factor;
  }

  function mapX(x) {
    return handState.facingMode === 'user' ? (1 - x) : x;
  }

  function processHandLandmarks(lm) {
    const now = performance.now();
    handState.visible = true;

    // Palm reference size for scale-invariant thresholds
    const palmSize = Math.max(0.05, dist2D(lm[0], lm[9]));
    handState.prevDepthScale = handState.depthScale;
    handState.depthScale = handState.depthScale * 0.72 + palmSize * 0.28;
    const pokeVelocity = handState.depthScale - handState.prevDepthScale;

    // Index tip screen coords (0..1)
    const rawX = mapX(lm[8].x);
    const rawY = lm[8].y;
    handState.cx = handState.cx * 0.62 + rawX * 0.38;
    handState.cy = handState.cy * 0.62 + rawY * 0.38;

    // Normalized pinch distances (forgiving for both palm & back-of-hand angles)
    const dThumbIndex = dist2D(lm[4], lm[8]) / palmSize;
    const dThumbMiddle = dist2D(lm[4], lm[12]) / palmSize;
    const dThumbRing = dist2D(lm[4], lm[16]) / palmSize;

    // Hysteresis for smooth pinch
    handState.wasPinchIndex = handState.pinchIndex;
    handState.wasPinchMiddle = handState.pinchMiddle;
    handState.wasPinchRing = handState.pinchRing;

    handState.pinchIndex = handState.pinchIndex ? dThumbIndex < 0.50 : dThumbIndex < 0.39;
    handState.pinchMiddle = handState.pinchMiddle ? dThumbMiddle < 0.48 : dThumbMiddle < 0.37;
    handState.pinchRing = handState.pinchRing ? dThumbRing < 0.50 : dThumbRing < 0.39;

    const extIndex = isFingerExtended(lm, 8, 6, 1.05);
    const extMiddle = isFingerExtended(lm, 12, 10, 1.10);
    const extRing = isFingerExtended(lm, 16, 14, 1.10);
    const extPinky = isFingerExtended(lm, 20, 18, 1.10);

    // Update Air-Cursor position
    const screenX = Math.max(12, Math.min(window.innerWidth - 12, handState.cx * window.innerWidth));
    const screenY = Math.max(12, Math.min(window.innerHeight - 12, handState.cy * window.innerHeight));
    airCursor.style.left = screenX + 'px';
    airCursor.style.top = screenY + 'px';
    airCursor.classList.add('visible');
    airCursor.classList.toggle('pinch', handState.pinchIndex);

    // 1. RING + THUMB while holding object -> Open Object Settings Menu
    if (handState.pinchRing && !handState.wasPinchRing) {
      if (heldItem) {
        openObjectMenu(heldItem);
        setGestureBadge('💍 Меню настроек открыто!');
      } else if (hoveredItem) {
        openObjectMenu(hoveredItem);
        setGestureBadge('💍 Меню настроек открыто!');
      }
    }

    // 2. MIDDLE + THUMB -> Use object
    if (handState.pinchMiddle && !handState.wasPinchMiddle && !handState.pinchRing) {
      const target = heldItem || hoveredItem || findTargetItem(handState.cx * 2 - 1, -(handState.cy * 2 - 1));
      if (target) {
        useItem(target);
        setGestureBadge('👌 Использован предмет!');
      }
    }

    // 3. AIR-TOUCH UI INTERACTION (when menu is open or hovering top buttons)
    const isMenuOpen = objMenuEl.classList.contains('open');
    const hoveredBtn = getAirHoverTarget(screenX, screenY, isMenuOpen);

    if (hoveredBtn && !heldItem) {
      if (handState.hoverEl !== hoveredBtn) {
        clearAirHover();
        handState.hoverEl = hoveredBtn;
        handState.hoverStart = now;
        hoveredBtn.classList.add('air-hover');
      }
      const dwellMs = 720;
      const elapsed = now - handState.hoverStart;
      const progress = Math.min(1, elapsed / dwellMs);
      airRingFill.style.strokeDashoffset = (100.53 * (1 - progress)).toFixed(1);

      // Trigger click on air-poke (finger pushed toward camera) OR dwell completion OR quick pinch
      const airPoked = pokeVelocity > 0.016 && elapsed > 180;
      const pinchTap = handState.pinchIndex && !handState.wasPinchIndex;
      if ((progress >= 1 || airPoked || pinchTap) && (now - handState.lastAirClick > 550)) {
        handState.lastAirClick = now;
        handState.hoverStart = now + 200;
        hoveredBtn.click();
        setGestureBadge('👆 Нажатие по камере!');
      }
    } else {
      clearAirHover();
    }

    // 4. THUMB + INDEX PINCH -> Grab & Move Object (when not clicking UI)
    if (handState.pinchIndex && !hoveredBtn) {
      if (!handState.wasPinchIndex && !heldItem) {
        const ndcX = handState.cx * 2 - 1;
        const ndcY = -(handState.cy * 2 - 1);
        const found = findTargetItem(ndcX, ndcY) || findTargetItem(0, 0);
        if (found) grabItem(found);
      }
      if (heldItem) {
        setGestureBadge(`🤏 Держу: ${heldItem.name}`);
      } else {
        setGestureBadge('🤏 Щипок (наведите на предмет)');
      }
      handState.walkX = 0;
      handState.walkY = 0;
      return;
    } else if (!handState.pinchIndex && handState.wasPinchIndex && heldItem) {
      releaseItem();
    }

    // 5. SINGLE INDEX FINGER POINTING -> Walk Forward / Back / Left / Right
    const onlyIndex = extIndex && !extMiddle && !extRing && !extPinky && !handState.pinchIndex && !handState.pinchMiddle && !handState.pinchRing;
    if (onlyIndex && !hoveredBtn) {
      // Vector from index knuckle (5) to tip (8)
      const vx = mapX(lm[8].x) - mapX(lm[5].x);
      const vy = lm[8].y - lm[5].y; // negative = pointing up, positive = pointing down
      const mag = Math.hypot(vx, vy);
      if (mag > 0.03) {
        if (Math.abs(vx) > Math.abs(vy) * 1.1) {
          handState.walkX = vx > 0 ? 1 : -1;
          handState.walkY = 0;
          setGestureBadge(vx > 0 ? '👉 Иду вправо' : '👈 Иду влево');
        } else {
          handState.walkX = 0;
          handState.walkY = vy < 0 ? 1 : -1;
          setGestureBadge(vy < 0 ? '☝️ Иду вперёд' : '👇 Иду назад');
        }
      }
      handState.palmHistory = [];
      return;
    } else {
      handState.walkX = 0;
      handState.walkY = 0;
    }

    // 6. OPEN HAND WAVE -> Turn Camera (only with all 4 fingers open, never during pinch/point!)
    const openHand = extIndex && extMiddle && extRing && extPinky && !handState.pinchIndex && !handState.pinchMiddle && !handState.pinchRing;
    if (openHand && !heldItem && !hoveredBtn) {
      const px = mapX(lm[9].x);
      const py = lm[9].y;
      handState.palmHistory.push({ x: px, y: py, t: now });
      while (handState.palmHistory.length > 0 && now - handState.palmHistory[0].t > 240) {
        handState.palmHistory.shift();
      }
      if (handState.palmHistory.length >= 3 && now - handState.lastWaveTime > 450) {
        const first = handState.palmHistory[0];
        const dx = px - first.x;
        const dy = py - first.y;
        if (Math.abs(dx) > 0.21 && Math.abs(dx) > Math.abs(dy) * 1.4) {
          const turn = dx > 0 ? -0.42 : 0.42;
          player.targetYaw += turn;
          handState.lastWaveTime = now;
          handState.palmHistory = [];
          setGestureBadge(dx > 0 ? '👋 Поворот вправо' : '👋 Поворот влево');
        } else if (Math.abs(dy) > 0.19 && Math.abs(dy) > Math.abs(dx) * 1.4) {
          const tilt = dy < 0 ? 0.28 : -0.28;
          player.targetPitch = Math.max(-1.15, Math.min(1.15, player.targetPitch + tilt));
          handState.lastWaveTime = now;
          handState.palmHistory = [];
          setGestureBadge(dy < 0 ? '👋 Взгляд вверх' : '👋 Взгляд вниз');
        } else {
          setGestureBadge('✋ Ладонь (махните для поворота)');
        }
      } else {
        setGestureBadge('✋ Ладонь (махните для поворота)');
      }
    } else {
      handState.palmHistory = [];
      if (!hoveredBtn) setGestureBadge('✊ Рука в кадре (покажите жест)');
    }
  }

  function getAirHoverTarget(x, y, prioritizeMenu) {
    const el = document.elementFromPoint(x, y);
    if (!el) return null;
    const clickable = el.closest('#obj-menu button, .loc-pill, #top-bar button');
    if (!clickable) return null;
    if (prioritizeMenu && !clickable.closest('#obj-menu')) return null;
    return clickable;
  }

  function clearAirHover() {
    if (handState.hoverEl) {
      handState.hoverEl.classList.remove('air-hover');
      handState.hoverEl = null;
    }
    airRingFill.style.strokeDashoffset = '100.53';
  }

  function setGestureBadge(text) {
    gestureBadge.textContent = text;
    gestureBadge.classList.add('show');
  }

  const camPipTag = document.getElementById('cam-pip-tag');
  const btnFlipCam = document.getElementById('btn-flip-cam');
  const btnBgCal = document.getElementById('btn-bg-cal');
  const btnMode = document.getElementById('btn-mode');
  const pickModeAi = document.getElementById('pick-mode-ai');
  const pickModeCv = document.getElementById('pick-mode-cv');
  const modeDesc = document.getElementById('mode-desc');

  // Explicit user-selectable tracker mode: 'ai' (MediaPipe Hand AI) or 'localcv' (Built-in Local CV)
  let selectedMode = 'ai';
  let activeEngine = 'none'; // 'tasks' | 'legacy' | 'localcv' | 'none'
  let lastDetectTs = 0;
  let lastFrameTick = 0;

  function setTrackerMode(mode) {
    selectedMode = mode;
    const isAi = mode === 'ai';
    btnMode.textContent = isAi ? '🧠 Режим: Hand AI' : '⚡ Режим: Локальный';
    pickModeAi.classList.toggle('on', isAi);
    pickModeCv.classList.toggle('on', !isAi);
    modeDesc.innerHTML = isAi
      ? '<b>Hand AI:</b> точное отслеживание 21 точки пальцев (щипок, средний+большой, безымянный+большой). Требует интернет и HTTPS/localhost.'
      : '<b>Локальный трекер:</b> работает без интернета и моделей! ✊ Кулак/щипок — взять, ☝️ 1 палец — идти, ✌️ 2 — юзать, 🤟 3 — меню, ✋ ладонь+взмах — поворот. Нажмите 🎯 без руки для лучшей точности.';
    if (handState.cameraActive) {
      stopCameraHands();
      startCameraHands();
    }
  }

  pickModeAi.addEventListener('click', () => { sfx.click(); setTrackerMode('ai'); });
  pickModeCv.addEventListener('click', () => { sfx.click(); setTrackerMode('localcv'); });
  btnMode.addEventListener('click', () => {
    ensureAudio();
    sfx.click();
    setTrackerMode(selectedMode === 'ai' ? 'localcv' : 'ai');
  });

  // Offscreen canvas for frame processing
  const procCanvas = document.createElement('canvas');
  procCanvas.width = 120;
  procCanvas.height = 90;
  const procCtx = procCanvas.getContext('2d', { willReadFrequently: true });

  // Upgraded Local CV state (blob-separated, anti-face, jitter-free)
  const localCV = {
    bgFrame: null,
    prevFrame: null,
    bgCaptured: false,
    lockedX: null,
    lockedY: null,
    lostFrames: 0,
    gestureQueue: [],
    stableGesture: 'none',
    grabActive: false,
    lastUseTime: 0,
    lastMenuTime: 0,
    smoothX: 0.5,
    smoothY: 0.5
  };

  camPip.addEventListener('click', (e) => {
    if (e.target === btnFlipCam || e.target === btnBgCal) return;
    camPip.classList.toggle('expanded');
  });

  btnBgCal.addEventListener('click', (e) => {
    e.stopPropagation();
    captureLocalBackground();
    showToast('🎯 Фон и лицо запомнены! Теперь покажите руку.', 2200);
  });

  function captureLocalBackground() {
    if (camVideo.readyState < 2 || camVideo.videoWidth === 0) return;
    const w = procCanvas.width, h = procCanvas.height;
    procCtx.drawImage(camVideo, 0, 0, w, h);
    localCV.bgFrame = new Uint8ClampedArray(procCtx.getImageData(0, 0, w, h).data);
    localCV.bgCaptured = true;
    localCV.lockedX = null;
    localCV.lockedY = null;
    localCV.gestureQueue = [];
  }

  function drawHandSkeleton(lm) {
    camCtx.clearRect(0, 0, camCanvas.width, camCanvas.height);
    if (!lm) {
      camCtx.strokeStyle = 'rgba(251, 191, 36, 0.55)';
      camCtx.lineWidth = 2;
      camCtx.setLineDash([6, 6]);
      camCtx.strokeRect(camCanvas.width * 0.14, camCanvas.height * 0.16, camCanvas.width * 0.72, camCanvas.height * 0.72);
      camCtx.setLineDash([]);
      return;
    }

    const conns = [
      [0,1],[1,2],[2,3],[3,4],
      [0,5],[5,6],[6,7],[7,8],
      [5,9],[9,10],[10,11],[11,12],
      [9,13],[13,14],[14,15],[15,16],
      [13,17],[17,18],[18,19],[19,20],[0,17]
    ];
    camCtx.strokeStyle = '#38bdf8';
    camCtx.lineWidth = 2.5;
    conns.forEach(([a, b]) => {
      camCtx.beginPath();
      camCtx.moveTo(lm[a].x * camCanvas.width, lm[a].y * camCanvas.height);
      camCtx.lineTo(lm[b].x * camCanvas.width, lm[b].y * camCanvas.height);
      camCtx.stroke();
    });
    const tipIndices = [4, 8, 12, 16];
    lm.forEach((p, idx) => {
      camCtx.fillStyle = tipIndices.includes(idx) ? '#34d399' : '#f8fafc';
      camCtx.beginPath();
      camCtx.arc(p.x * camCanvas.width, p.y * camCanvas.height, tipIndices.includes(idx) ? 4.5 : 2.5, 0, Math.PI * 2);
      camCtx.fill();
    });
  }

  function handleHandFound(lm) {
    camPip.classList.add('hand-found');
    camPipTag.textContent = 'AI РУКА: ДА ✓';
    camPipTag.style.color = '#34d399';
    drawHandSkeleton(lm);
    processHandLandmarks(lm);
  }

  function handleNoHand(label = '🔍 Ищу руку... Поместите руку в рамку') {
    camPip.classList.remove('hand-found');
    camPipTag.textContent = activeEngine === 'localcv' ? 'CV: НЕТ РУКИ' : 'AI: НЕТ РУКИ';
    camPipTag.style.color = '#fbbf24';
    drawHandSkeleton(null);
    handState.visible = false;
    handState.walkX = 0;
    handState.walkY = 0;
    handState.palmHistory = [];
    airCursor.classList.remove('visible');
    clearAirHover();
    setGestureBadge(label);
  }

  // ==================== UPGRADED LOCAL CV TRACKER (ANTI-FACE + BLOB SEPARATION + JITTER-FREE) ====================
  function processLocalCVFrame() {
    const w = procCanvas.width;
    const h = procCanvas.height;
    const img = procCtx.getImageData(0, 0, w, h).data;
    const now = performance.now();

    if (!localCV.bgCaptured) {
      localCV.bgFrame = new Uint8ClampedArray(img);
      localCV.prevFrame = new Uint8ClampedArray(img);
      localCV.bgCaptured = true;
    }

    const mask = new Uint8Array(w * h);
    const motMask = new Uint8Array(w * h);

    // Step 1: Build foreground + skin mask (suppressing static background & static head!)
    for (let y = 1; y < h - 1; y++) {
      for (let x = 1; x < w - 1; x++) {
        const p = y * w + x;
        const idx = p * 4;
        const r = img[idx], g = img[idx + 1], b = img[idx + 2];

        const cb = 128 - 0.168736 * r - 0.331264 * g + 0.5 * b;
        const cr = 128 + 0.5 * r - 0.418688 * g - 0.081312 * b;
        const isSkin = (r > 60 && g > 30 && b > 18 && r > g && r > b && (r - Math.min(g, b)) > 12 &&
                        cb >= 75 && cb <= 132 && cr >= 132 && cr <= 182);

        let bgDiff = 0;
        if (localCV.bgFrame) {
          bgDiff = Math.abs(r - localCV.bgFrame[idx]) +
                   Math.abs(g - localCV.bgFrame[idx + 1]) +
                   Math.abs(b - localCV.bgFrame[idx + 2]);
        }
        let motDiff = 0;
        if (localCV.prevFrame) {
          motDiff = Math.abs(r - localCV.prevFrame[idx]) +
                    Math.abs(g - localCV.prevFrame[idx + 1]) +
                    Math.abs(b - localCV.prevFrame[idx + 2]);
        }
        if (motDiff > 42) motMask[p] = 1;

        // Require skin pixel to ALSO differ from initial background (filters out face & beige carpet!)
        // OR if rear camera / very strong skin tone with motion
        const isFg = bgDiff > 54;
        if (isSkin && (isFg || (handState.facingMode === 'environment' && cr >= 138 && r - g > 16))) {
          mask[p] = 1;
        }
      }
    }
    localCV.prevFrame = new Uint8ClampedArray(img);

    // Step 2: Simple 3x3 morphological cleanup (removes isolated noise pixels)
    const clean = new Uint8Array(w * h);
    for (let y = 1; y < h - 1; y++) {
      for (let x = 1; x < w - 1; x++) {
        const p = y * w + x;
        if (!mask[p]) continue;
        const n = mask[p - 1] + mask[p + 1] + mask[p - w] + mask[p + w];
        if (n >= 2) clean[p] = 1;
      }
    }

    // Step 3: Connected-component BFS to separate blobs (hand vs head/arm/noise)
    const visited = new Uint8Array(w * h);
    const blobs = [];
    const queue = new Int32Array(w * h);

    for (let y = 2; y < h - 2; y += 2) {
      for (let x = 2; x < w - 2; x += 2) {
        const start = y * w + x;
        if (!clean[start] || visited[start]) continue;

        let head = 0, tail = 0;
        queue[tail++] = start;
        visited[start] = 1;

        let area = 0, sumX = 0, sumY = 0, motCount = 0;
        let minX = w, maxX = 0, minY = h, maxY = 0;
        const pixels = [];

        while (head < tail) {
          const cur = queue[head++];
          const cx0 = cur % w;
          const cy0 = (cur - cx0) / w;
          area++;
          sumX += cx0;
          sumY += cy0;
          if (motMask[cur]) motCount++;
          if (cx0 < minX) minX = cx0;
          if (cx0 > maxX) maxX = cx0;
          if (cy0 < minY) minY = cy0;
          if (cy0 > maxY) maxY = cy0;
          pixels.push(cur);

          const nb = [cur - 1, cur + 1, cur - w, cur + w];
          for (let k = 0; k < 4; k++) {
            const np = nb[k];
            if (np >= 0 && np < w * h && clean[np] && !visited[np]) {
              visited[np] = 1;
              queue[tail++] = np;
            }
          }
        }

        const ratio = area / (w * h);
        if (ratio >= 0.018 && ratio <= 0.58) {
          const bx = sumX / area;
          const by = sumY / area;
          const bw = Math.max(1, maxX - minX);
          const bh = Math.max(1, maxY - minY);
          // Reject likely face on front camera: static oval centered in top 36% of frame
          const isLikelyFace = (
            handState.facingMode === 'user' &&
            by < h * 0.36 &&
            Math.abs(bx - w * 0.5) < w * 0.22 &&
            motCount / area < 0.08 &&
            (localCV.lockedY === null || localCV.lockedY > h * 0.42)
          );
          if (!isLikelyFace) {
            // Score blob: favor proximity to locked hand + motion + reasonable size
            let score = area * 0.01 + motCount * 0.08;
            if (localCV.lockedX !== null) {
              const distLock = Math.hypot(bx - localCV.lockedX, by - localCV.lockedY) / w;
              score += Math.max(0, 1.2 - distLock * 2.5) * 40;
            }
            blobs.push({ area, ratio, bx, by, minX, maxX, minY, maxY, bw, bh, pixels, score });
          }
        }
      }
    }

    if (blobs.length === 0) {
      localCV.lostFrames++;
      if (localCV.lostFrames > 6) {
        localCV.lockedX = null;
        localCV.lockedY = null;
        if (localCV.grabActive && heldItem) {
          localCV.grabActive = false;
          releaseItem();
        }
        handleNoHand('🔍 Ищу руку... Нажмите 🎯 без руки чтобы убрать фон/лицо');
      }
      return;
    }

    // Pick best hand blob
    blobs.sort((a, b) => b.score - a.score);
    const hand = blobs[0];
    localCV.lostFrames = 0;
    localCV.lockedX = hand.bx;
    localCV.lockedY = hand.by;

    // Step 4: Analyze ONLY this isolated hand blob's shape & upper/outer fingertips
    const cx = hand.bx;
    const cy = hand.by;
    const palmR = Math.sqrt(hand.area / Math.PI) * 0.85;
    const fillRatio = hand.area / Math.max(1, hand.bw * hand.bh);

    const bins = 36;
    const maxDistBin = new Float32Array(bins);
    const binX = new Float32Array(bins);
    const binY = new Float32Array(bins);
    let furthestD = 0, tipX = cx, tipY = cy;

    // Exclude bottom wrist edge (y > maxY - bh * 0.18) from creating false finger peaks
    const wristCutY = hand.maxY - hand.bh * 0.18;

    for (let i = 0; i < hand.pixels.length; i += 2) {
      const p = hand.pixels[i];
      const x = p % w;
      const y = (p - x) / w;
      if (clean[p - 1] && clean[p + 1] && clean[p - w] && clean[p + w]) continue;
      if (y > wristCutY && hand.maxY > h * 0.82) continue; // ignore wrist touching bottom edge
      const dx = x - cx;
      const dy = y - cy;
      const d = Math.hypot(dx, dy);
      let ang = Math.atan2(dy, dx);
      if (ang < 0) ang += Math.PI * 2;
      const bIdx = Math.min(bins - 1, Math.floor((ang / (Math.PI * 2)) * bins));
      if (d > maxDistBin[bIdx]) {
        maxDistBin[bIdx] = d;
        binX[bIdx] = x;
        binY[bIdx] = y;
      }
      if (d > furthestD) {
        furthestD = d;
        tipX = x;
        tipY = y;
      }
    }

    // Smooth radial profile slightly to kill boundary jaggedness
    const smoothBin = new Float32Array(bins);
    for (let i = 0; i < bins; i++) {
      smoothBin[i] = (maxDistBin[(i - 1 + bins) % bins] + maxDistBin[i] * 2 + maxDistBin[(i + 1) % bins]) * 0.25;
    }

    const peaks = [];
    for (let i = 0; i < bins; i++) {
      const prev = smoothBin[(i - 1 + bins) % bins];
      const curr = smoothBin[i];
      const next = smoothBin[(i + 1) % bins];
      // Peak must clearly protrude beyond palm radius AND have a valley next to it
      if (curr > palmR * 1.38 && curr >= prev && curr >= next) {
        if (peaks.length === 0 || (i - peaks[peaks.length - 1].bin) >= 4) {
          peaks.push({ bin: i, x: binX[i], y: binY[i], d: curr });
        }
      }
    }

    // Classify raw gesture cleanly (fixes false "Ладонь" when pinching/grabbing!)
    let rawGesture = 'open';
    const maxElong = furthestD / Math.max(1, palmR);
    if (peaks.length === 0 || (fillRatio > 0.56 && peaks.length <= 2 && maxElong < 1.65)) {
      rawGesture = 'grab'; // Compact fist or pinch!
    } else if (peaks.length === 1 && maxElong >= 1.50) {
      rawGesture = 'point'; // Clear single pointing finger!
    } else if (peaks.length === 2) {
      rawGesture = 'use';
    } else if (peaks.length === 3) {
      rawGesture = 'menu';
    } else if (peaks.length >= 4 && fillRatio < 0.54) {
      rawGesture = 'open'; // Wide spread open palm!
    } else {
      rawGesture = 'grab';
    }

    // 5-frame majority vote so gesture NEVER flickers!
    localCV.gestureQueue.push(rawGesture);
    if (localCV.gestureQueue.length > 5) localCV.gestureQueue.shift();
    const counts = {};
    let bestG = rawGesture, bestC = 0;
    for (const g of localCV.gestureQueue) {
      counts[g] = (counts[g] || 0) + 1;
      if (counts[g] > bestC) { bestC = counts[g]; bestG = g; }
    }
    if (bestC >= 3) localCV.stableGesture = bestG;
    const gNow = localCV.stableGesture;

    // Draw clean hand overlay on camCanvas
    camCtx.clearRect(0, 0, camCanvas.width, camCanvas.height);
    const sx = camCanvas.width / w;
    const sy = camCanvas.height / h;
    camCtx.strokeStyle = gNow === 'grab' ? '#34d399' : '#38bdf8';
    camCtx.lineWidth = 2;
    camCtx.strokeRect(hand.minX * sx, hand.minY * sy, hand.bw * sx, hand.bh * sy);
    camCtx.fillStyle = '#38bdf8';
    camCtx.beginPath();
    camCtx.arc(cx * sx, cy * sy, 5, 0, Math.PI * 2);
    camCtx.fill();
    peaks.forEach(pk => {
      camCtx.strokeStyle = '#38bdf8';
      camCtx.lineWidth = 2;
      camCtx.beginPath();
      camCtx.moveTo(cx * sx, cy * sy);
      camCtx.lineTo(pk.x * sx, pk.y * sy);
      camCtx.stroke();
      camCtx.fillStyle = '#34d399';
      camCtx.beginPath();
      camCtx.arc(pk.x * sx, pk.y * sy, 4, 0, Math.PI * 2);
      camCtx.fill();
    });

    handState.visible = true;
    camPip.classList.add('hand-found');
    const gShort = { grab: 'ЗАХВАТ', point: '1 ПАЛЕЦ', use: '2 ПАЛЬЦА', menu: '3 ПАЛЬЦА', open: 'ЛАДОНЬ' }[gNow] || 'РУКА';
    camPipTag.textContent = `CV: ${gShort} ✓`;
    camPipTag.style.color = '#34d399';

    // Jitter-free adaptive smoothing with deadzone on palm center!
    const rawNormX = mapX(cx / w);
    const rawNormY = cy / h;
    const delta = Math.hypot(rawNormX - localCV.smoothX, rawNormY - localCV.smoothY);
    if (delta > 0.022) { // Deadzone eliminates micro-jitter!
      const alpha = Math.min(0.42, 0.14 + delta * 1.4);
      localCV.smoothX += (rawNormX - localCV.smoothX) * alpha;
      localCV.smoothY += (rawNormY - localCV.smoothY) * alpha;
    }
    handState.cx = localCV.smoothX;
    handState.cy = localCV.smoothY;
    handState.prevDepthScale = handState.depthScale;
    const estScale = Math.sqrt(hand.ratio) * 0.48;
    handState.depthScale = handState.depthScale * 0.78 + estScale * 0.22;

    const screenX = Math.max(12, Math.min(window.innerWidth - 12, handState.cx * window.innerWidth));
    const screenY = Math.max(12, Math.min(window.innerHeight - 12, handState.cy * window.innerHeight));
    airCursor.style.left = screenX + 'px';
    airCursor.style.top = screenY + 'px';
    const isMenuOpen = objMenuEl.classList.contains('open');
    // Show air-cursor cleanly when menu is open or holding an item
    airCursor.classList.toggle('visible', isMenuOpen || !!heldItem);

    // Air-UI hover & dwell click
    const hoveredBtn = getAirHoverTarget(screenX, screenY, isMenuOpen);
    if (hoveredBtn && !heldItem) {
      airCursor.classList.add('visible');
      if (handState.hoverEl !== hoveredBtn) {
        clearAirHover();
        handState.hoverEl = hoveredBtn;
        handState.hoverStart = now;
        hoveredBtn.classList.add('air-hover');
      }
      const progress = Math.min(1, (now - handState.hoverStart) / 700);
      airRingFill.style.strokeDashoffset = (100.53 * (1 - progress)).toFixed(1);
      if (progress >= 1 && (now - handState.lastAirClick > 650)) {
        handState.lastAirClick = now;
        handState.hoverStart = now + 220;
        hoveredBtn.click();
        setGestureBadge('👆 Нажатие по камере!');
      }
    } else {
      clearAirHover();
    }

    // Execute Local CV gestures
    if (gNow === 'grab' && !hoveredBtn) {
      airCursor.classList.add('pinch');
      handState.walkX = 0; handState.walkY = 0;
      handState.palmHistory = [];
      if (!localCV.grabActive) {
        localCV.grabActive = true;
        if (!heldItem) {
          const found = findTargetItem(0, 0) || findTargetItem(handState.cx * 2 - 1, -(handState.cy * 2 - 1));
          if (found) grabItem(found);
        }
      }
      setGestureBadge(heldItem ? `🤏 Держу: ${heldItem.name}` : '✊ Захват (наведите прицел на предмет)');
      return;
    } else {
      airCursor.classList.remove('pinch');
      if (localCV.grabActive && gNow !== 'grab') {
        localCV.grabActive = false;
        if (heldItem) releaseItem();
      }
    }

    if (gNow === 'point' && !hoveredBtn) {
      const vx = mapX(tipX / w) - mapX(cx / w);
      const vy = (tipY / h) - (cy / h);
      if (Math.hypot(vx, vy) > 0.04) {
        if (Math.abs(vx) > Math.abs(vy) * 1.1) {
          handState.walkX = vx > 0 ? 1 : -1;
          handState.walkY = 0;
          setGestureBadge(vx > 0 ? '👉 Иду вправо' : '👈 Иду влево');
        } else {
          handState.walkX = 0;
          handState.walkY = vy < 0 ? 1 : -1;
          setGestureBadge(vy < 0 ? '☝️ Иду вперёд' : '👇 Иду назад');
        }
      }
      handState.palmHistory = [];
      return;
    } else {
      handState.walkX = 0;
      handState.walkY = 0;
    }

    if (gNow === 'use' && !hoveredBtn) {
      if (now - localCV.lastUseTime > 1100) {
        localCV.lastUseTime = now;
        const target = heldItem || hoveredItem || findTargetItem(0, 0);
        if (target) {
          useItem(target);
          setGestureBadge('✌️ Использовать предмет!');
        }
      } else {
        setGestureBadge('✌️ Жест: Использовать');
      }
      handState.palmHistory = [];
      return;
    }

    if (gNow === 'menu' && !hoveredBtn) {
      if (now - localCV.lastMenuTime > 1400) {
        localCV.lastMenuTime = now;
        const target = heldItem || hoveredItem || findTargetItem(0, 0);
        if (target) {
          openObjectMenu(target);
          setGestureBadge('🤟 Меню настроек открыто!');
        }
      } else {
        setGestureBadge('🤟 Жест: Меню настроек');
      }
      handState.palmHistory = [];
      return;
    }

    if (gNow === 'open' && !hoveredBtn) {
      const px = handState.cx;
      const py = handState.cy;
      handState.palmHistory.push({ x: px, y: py, t: now });
      while (handState.palmHistory.length > 0 && now - handState.palmHistory[0].t > 260) {
        handState.palmHistory.shift();
      }
      if (handState.palmHistory.length >= 3 && now - handState.lastWaveTime > 520) {
        const first = handState.palmHistory[0];
        const dx = px - first.x;
        const dy = py - first.y;
        if (Math.abs(dx) > 0.19 && Math.abs(dx) > Math.abs(dy) * 1.4) {
          player.targetYaw += dx > 0 ? -0.42 : 0.42;
          handState.lastWaveTime = now;
          handState.palmHistory = [];
          setGestureBadge(dx > 0 ? '👋 Поворот вправо' : '👋 Поворот влево');
          return;
        } else if (Math.abs(dy) > 0.17 && Math.abs(dy) > Math.abs(dx) * 1.4) {
          player.targetPitch = Math.max(-1.15, Math.min(1.15, player.targetPitch + (dy < 0 ? 0.28 : -0.28)));
          handState.lastWaveTime = now;
          handState.palmHistory = [];
          setGestureBadge(dy < 0 ? '👋 Взгляд вверх' : '👋 Взгляд вниз');
          return;
        }
      }
      setGestureBadge('✋ Ладонь (махните для поворота)');
    }
  }

  async function initHandTracker() {
    if (selectedMode === 'localcv') {
      activeEngine = 'localcv';
      localCV.bgCaptured = false;
      localCV.lockedX = null;
      localCV.lockedY = null;
      localCV.gestureQueue = [];
      camPipTag.textContent = 'LOCAL CV ✓';
      camPipTag.style.color = '#38bdf8';
      return { ok: true, label: 'Локальный трекер готов!' };
    }

    // Selected mode: Hand AI (try modern HandLandmarker first, then legacy MediaPipe Hands)
    let errText = '';
    try {
      if (!handState.handLandmarker) {
        const visionPkg = await import('https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14/vision_bundle.mjs');
        const vision = await visionPkg.FilesetResolver.forVisionTasks(
          'https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14/wasm'
        );
        const modelUrl = 'https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task';
        handState.handLandmarker = await visionPkg.HandLandmarker.createFromOptions(vision, {
          baseOptions: { modelAssetPath: modelUrl, delegate: 'CPU' },
          runningMode: 'VIDEO',
          numHands: 1,
          minHandDetectionConfidence: 0.30,
          minHandPresenceConfidence: 0.30,
          minTrackingConfidence: 0.30
        });
      }
      activeEngine = 'tasks';
      camPipTag.textContent = 'HAND AI ✓';
      camPipTag.style.color = '#34d399';
      return { ok: true, label: 'Hand AI (21 точка) готов!' };
    } catch (e1) {
      errText = (e1 && e1.message) ? e1.message : String(e1);
    }

    if (typeof window.Hands !== 'undefined') {
      try {
        if (!handState.handsInstance) {
          const hands = new window.Hands({
            locateFile: (file) => `https://cdn.jsdelivr.net/npm/@mediapipe/hands@0.4.1675469240/${file}`
          });
          hands.setOptions({
            maxNumHands: 1,
            modelComplexity: 0,
            minDetectionConfidence: 0.35,
            minTrackingConfidence: 0.35
          });
          hands.onResults((results) => {
            if (!handState.cameraActive || activeEngine !== 'legacy') return;
            if (results.multiHandLandmarks && results.multiHandLandmarks.length > 0) {
              handleHandFound(results.multiHandLandmarks[0]);
            } else {
              handleNoHand();
            }
          });
          if (typeof hands.initialize === 'function') await hands.initialize();
          handState.handsInstance = hands;
        }
        activeEngine = 'legacy';
        camPipTag.textContent = 'HAND AI ✓';
        camPipTag.style.color = '#34d399';
        return { ok: true, label: 'Hand AI готов!' };
      } catch (e2) {
        errText = (e2 && e2.message) ? e2.message : String(e2);
      }
    }

    return { ok: false, error: errText || 'Не удалось загрузить Hand AI' };
  }

  async function startCameraHands() {
    if (!window.isSecureContext && location.protocol === 'file:') {
      showToast('Chrome блокирует камеру при открытии файла напрямую (file://). Откройте через HTTPS или localhost!', 5500);
      return;
    }
    if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
      showToast('Камера недоступна (нужен HTTPS или localhost в Chrome). Доступен джойстик и сенсор.', 4500);
      return;
    }

    try {
      btnCam.textContent = '📷 Запуск...';
      let stream = null;
      try {
        stream = await navigator.mediaDevices.getUserMedia({
          video: { facingMode: { ideal: handState.facingMode }, width: { ideal: 640 }, height: { ideal: 480 } },
          audio: false
        });
      } catch (e1) {
        stream = await navigator.mediaDevices.getUserMedia({ video: true, audio: false });
      }

      handState.stream = stream;
      lastDetectTs = 0;
      camVideo.srcObject = stream;
      camVideo.muted = true;
      camVideo.setAttribute('playsinline', '');
      camVideo.setAttribute('autoplay', '');

      handState.cameraActive = true;
      camPip.classList.toggle('rear', handState.facingMode === 'environment');
      camPip.classList.remove('hand-found');
      camPip.classList.add('visible');
      camPipTag.textContent = selectedMode === 'ai' ? 'ЗАГРУЗКА AI...' : 'LOCAL CV...';
      camPipTag.style.color = '#38bdf8';
      btnCam.textContent = '📷 Камера: ВКЛ';
      btnCam.classList.add('cam-on');
      setGestureBadge(selectedMode === 'ai' ? '⏳ Загрузка Hand AI...' : '⏳ Калибровка локального трекера...');

      await new Promise((resolve) => {
        if (camVideo.readyState >= 1) return resolve();
        camVideo.onloadedmetadata = () => resolve();
        setTimeout(resolve, 1500);
      });
      await camVideo.play().catch(() => {});

      const res = await initHandTracker();
      if (!handState.cameraActive) return;

      if (res.ok) {
        drawHandSkeleton(null);
        showToast(res.label, 2400);
        pumpCameraFrame();
      } else {
        // Hand AI blocked in this environment -> inform clearly & offer 1-tap switch to Local CV
        activeEngine = 'localcv';
        localCV.bgCaptured = false;
        btnMode.textContent = '⚡ Режим: Локальный';
        camPipTag.textContent = 'AUTO → CV';
        camPipTag.style.color = '#fbbf24';
        showToast('Hand AI заблокирован здесь (' + res.error.slice(0, 28) + '). Автопереход на Локальный трекер!', 4200);
        pumpCameraFrame();
      }
    } catch (err) {
      handState.cameraActive = false;
      camPip.classList.remove('visible');
      btnCam.textContent = '📷 Камера: ВЫКЛ';
      btnCam.classList.remove('cam-on');
      const reason = err && err.name === 'NotAllowedError'
        ? 'Доступ к камере запрещён в настройках браузера.'
        : 'Не удалось запустить камеру (если открыт локальный файл, нужен HTTPS/localhost).';
      showToast(reason, 4200);
    }
  }

  function stopCameraHands() {
    handState.cameraActive = false;
    handState.visible = false;
    handState.walkX = 0;
    handState.walkY = 0;
    handState.palmHistory = [];
    localCV.bgCaptured = false;
    localCV.lockedX = null;
    localCV.lockedY = null;
    localCV.grabActive = false;
    localCV.gestureQueue = [];
    if (handState.stream) {
      handState.stream.getTracks().forEach(t => t.stop());
      handState.stream = null;
    }
    camVideo.srcObject = null;
    camCtx.clearRect(0, 0, camCanvas.width, camCanvas.height);
    camPip.classList.remove('visible', 'hand-found');
    airCursor.classList.remove('visible');
    gestureBadge.classList.remove('show');
    clearAirHover();
    btnCam.textContent = '📷 Камера: ВЫКЛ';
    btnCam.classList.remove('cam-on');
  }

  async function pumpCameraFrame() {
    if (!handState.cameraActive) return;
    const now = performance.now();
    if (now - lastFrameTick >= 50 && camVideo.readyState >= 2 && camVideo.videoWidth > 0) {
      lastFrameTick = now;

      const vw = camVideo.videoWidth;
      const vh = camVideo.videoHeight;
      const targetW = activeEngine === 'localcv' ? 120 : (vw >= vh ? 320 : 240);
      const targetH = Math.round(targetW * (vh / vw));
      if (procCanvas.width !== targetW || procCanvas.height !== targetH) {
        procCanvas.width = targetW;
        procCanvas.height = targetH;
        camCanvas.width = targetW;
        camCanvas.height = targetH;
        localCV.bgCaptured = false;
      }
      procCtx.drawImage(camVideo, 0, 0, targetW, targetH);

      if (activeEngine === 'tasks' && handState.handLandmarker) {
        const ts = Math.max(lastDetectTs + 1, Math.round(now));
        lastDetectTs = ts;
        try {
          const results = handState.handLandmarker.detectForVideo(procCanvas, ts);
          if (results && results.landmarks && results.landmarks.length > 0) {
            handleHandFound(results.landmarks[0]);
          } else {
            handleNoHand();
          }
        } catch (e) {
          // Ignore single frame glitch
        }
      } else if (activeEngine === 'legacy' && !handState.busy && handState.handsInstance) {
        handState.busy = true;
        try {
          await handState.handsInstance.send({ image: procCanvas });
        } catch (e) {
          activeEngine = 'localcv';
          localCV.bgCaptured = false;
        }
        handState.busy = false;
      } else if (activeEngine === 'localcv') {
        processLocalCVFrame();
      }
    }
    if (handState.cameraActive) {
      requestAnimationFrame(pumpCameraFrame);
    }
  }

  btnFlipCam.addEventListener('click', (e) => {
    e.stopPropagation();
    handState.facingMode = handState.facingMode === 'user' ? 'environment' : 'user';
    if (handState.cameraActive) {
      stopCameraHands();
      startCameraHands();
    }
  });

  btnCam.addEventListener('click', () => {
    ensureAudio();
    if (handState.cameraActive) stopCameraHands();
    else startCameraHands();
  });

  // ==================== MAIN ANIMATION LOOP ====================
  const clock = new THREE.Clock();

  function animate() {
    requestAnimationFrame(animate);
    const dt = Math.min(clock.getDelta(), 0.05);
    const elapsed = clock.elapsedTime;

    // Smooth camera rotation
    player.yaw += (player.targetYaw - player.yaw) * Math.min(1, dt * 12);
    player.pitch += (player.targetPitch - player.pitch) * Math.min(1, dt * 12);

    // Combined movement: joystick + keyboard + camera 1-finger pointing
    let moveX = joyInput.x + handState.walkX;
    let moveZ = joyInput.y + handState.walkY;
    if (keys['KeyW'] || keys['ArrowUp']) moveZ += 1;
    if (keys['KeyS'] || keys['ArrowDown']) moveZ -= 1;
    if (keys['KeyA'] || keys['ArrowLeft']) moveX -= 1;
    if (keys['KeyD'] || keys['ArrowRight']) moveX += 1;

    const moveLen = Math.hypot(moveX, moveZ);
    if (moveLen > 0.05) {
      const normX = moveX / Math.max(1, moveLen);
      const normZ = moveZ / Math.max(1, moveLen);
      const forward = new THREE.Vector3(-Math.sin(player.yaw), 0, -Math.cos(player.yaw));
      const right = new THREE.Vector3(Math.cos(player.yaw), 0, -Math.sin(player.yaw));
      player.pos.addScaledVector(forward, normZ * player.speed * dt);
      player.pos.addScaledVector(right, normX * player.speed * dt);

      // Keep inside arena bounds
      const maxR = currentLocation === 'space' ? 8.8 : 13.5;
      const flatLen = Math.hypot(player.pos.x, player.pos.z);
      if (flatLen > maxR) {
        player.pos.x = (player.pos.x / flatLen) * maxR;
        player.pos.z = (player.pos.z / flatLen) * maxR;
      }
      player.walkBob += dt * 9.5;
    }

    // Apply camera transform
    camera.position.set(
      player.pos.x,
      player.pos.y + (moveLen > 0.05 ? Math.sin(player.walkBob) * 0.045 : 0),
      player.pos.z
    );
    camEuler.set(player.pitch, player.yaw, 0, 'YXZ');
    camera.quaternion.setFromEuler(camEuler);

    // Update held item position (follows hand in 3D or camera center if grabbed by touch)
    if (heldItem) {
      const holdDist = handState.cameraActive && handState.visible
        ? Math.max(1.3, Math.min(3.2, 2.5 - (handState.depthScale - 0.16) * 4.5))
        : 2.0;
      const ndcX = (handState.cameraActive && handState.visible) ? (handState.cx * 2 - 1) * 0.85 : 0;
      const ndcY = (handState.cameraActive && handState.visible) ? -(handState.cy * 2 - 1) * 0.72 : -0.05;

      const dirVec = new THREE.Vector3(ndcX, ndcY, 0.5).unproject(camera).sub(camera.position).normalize();
      const targetPos = camera.position.clone().addScaledVector(dirVec, holdDist);
      targetPos.y = Math.max(0.45, targetPos.y);
      heldItem.mesh.position.lerp(targetPos, Math.min(1, dt * 14));
      heldItem.mesh.rotation.y += dt * 0.7;
    }

    // Hover targeting
    const newHover = heldItem ? heldItem : findTargetItem(0, 0);
    hoveredItem = newHover;

    reticleEl.classList.toggle('holding', !!heldItem);
    reticleEl.classList.toggle('targeting', !heldItem && !!hoveredItem);

    if (heldItem) {
      targetLabelEl.textContent = `🤏 ${heldItem.name} • Средний+Большой: Юзать • Безым.+Большой: Меню`;
      targetLabelEl.classList.add('show');
    } else if (hoveredItem) {
      targetLabelEl.textContent = `🎯 ${hoveredItem.name} — Щипок чтобы взять`;
      targetLabelEl.classList.add('show');
    } else {
      targetLabelEl.classList.remove('show');
    }

    // Animate interactive items
    for (const item of interactiveItems) {
      const isHighlighted = (item === hoveredItem || item === heldItem || item === menuItem);
      item.aura.material.opacity = isHighlighted ? 0.22 + Math.sin(elapsed * 5) * 0.08 : 0;
      item.aura.material.color.set(item === heldItem ? 0x34d399 : 0x38bdf8);

      if (item !== heldItem) {
        if (item.floating) {
          item.mesh.position.y += Math.sin(elapsed * 2.2 + item.floatPhase) * 0.0025;
        } else {
          // Gentle gravity to floor or lab pedestal top
          let restY = 0.42;
          if (currentLocation === 'lab') {
            const peds = [[-2.1, 0.5], [0, 0], [2.1, 0.5], [-1.3, -2], [1.5, -2]];
            for (const [px, pz] of peds) {
              if (Math.hypot(item.mesh.position.x - px, item.mesh.position.z - pz) < 0.58) {
                restY = 1.02;
                break;
              }
            }
          }
          if (item.mesh.position.y > restY + 0.005 || item.vel.y !== 0) {
            item.vel.y -= 9.5 * dt;
            item.mesh.position.y += item.vel.y * dt;
            if (item.mesh.position.y < restY) {
              item.mesh.position.y = restY;
              item.vel.y = 0;
            }
          }
        }
      }

      if (item.spinning) {
        item.mesh.rotation.y += dt * (0.6 + item.power * 2.2);
      }
      if (item.type === 'orb' && item.active) {
        item.subParts.ring1.rotation.x += dt * (1.2 + item.power * 2.5);
        item.subParts.ring2.rotation.y += dt * (1.0 + item.power * 2.0);
      }
      if (item.type === 'boombox' && item.active) {
        const pulse = 1 + Math.sin(elapsed * (8 + item.power * 10)) * 0.14;
        item.subParts.spkL.scale.set(pulse, 1, pulse);
        item.subParts.spkR.scale.set(pulse, 1, pulse);
      }
      if (item.type === 'crystal') {
        item.subParts.halo.rotation.z += dt * (item.active ? 3.5 : 0.9);
      }
    }

    // Environment animations
    for (const fn of envAnimators) fn(elapsed);

    // Particle FX updates
    for (let i = activeParticles.length - 1; i >= 0; i--) {
      const p = activeParticles[i];
      p.life += dt;
      const t = p.life / p.maxLife;
      if (t >= 1) {
        fxGroup.remove(p.mesh);
        activeParticles.splice(i, 1);
      } else if (p.type === 'ring') {
        const s = 1 + t * p.maxScale;
        p.mesh.scale.set(s, s, 1);
        p.mesh.material.opacity = 1 - t;
      } else if (p.type === 'beam') {
        p.mesh.material.opacity = 1 - t;
      }
    }

    renderer.render(scene, camera);
  }

  // Resize handling
  window.addEventListener('resize', () => {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
  });

  // Init
  let loopStarted = false;
  function startLoop() {
    if (loopStarted) return;
    loopStarted = true;
    animate();
  }
  buildLocation('lab');
  window.onload = startLoop;
  if (document.readyState === 'complete') startLoop();
})();
</script>
</body>
</html>
