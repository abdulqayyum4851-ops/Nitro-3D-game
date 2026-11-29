<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Nitro Highway 3D: Ultimate Edition</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-user-select: none;
      -webkit-touch-callout: none;
      touch-action: none;
    }
    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      overscroll-behavior: none;
      background: #040711;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      color: #fff;
    }
    canvas { display: block; width: 100vw; height: 100vh; }

    /* ================= IN-GAME HUD ================= */
    #game-hud { display: none; }

    #hud-top {
      position: fixed;
      top: max(10px, env(safe-area-inset-top));
      left: 50%;
      transform: translateX(-50%);
      width: min(96vw, 560px);
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: linear-gradient(135deg, rgba(10, 16, 32, 0.88), rgba(18, 28, 52, 0.88));
      border: 1px solid rgba(0, 229, 255, 0.3);
      border-radius: 14px;
      padding: 7px 12px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.6);
      backdrop-filter: blur(8px);
      z-index: 10;
    }
    .stat-box { text-align: center; min-width: 50px; }
    .stat-val { font-size: 17px; font-weight: 900; color: #fff; line-height: 1.1; }
    .stat-lbl { font-size: 9px; text-transform: uppercase; color: #80d8ff; font-weight: 700; letter-spacing: 0.5px; }
    .divider { width: 1px; height: 24px; background: rgba(255, 255, 255, 0.15); }

    #combo-badge {
      background: linear-gradient(135deg, #ff9100, #ff1744);
      color: #fff;
      font-weight: 900;
      font-size: 13px;
      padding: 4px 9px;
      border-radius: 8px;
      box-shadow: 0 0 12px rgba(255, 61, 0, 0.5);
    }
    #timer-box { display: none; }
    #timer-val { color: #76ff03; }
    #timer-val.low { color: #ff1744; animation: pulse 0.5s infinite alternate; }
    @keyframes pulse { from { transform: scale(1); } to { transform: scale(1.15); } }

    .hud-icon-group { display: flex; gap: 6px; }
    .hud-icon-btn {
      background: rgba(255, 255, 255, 0.1);
      border: 1px solid rgba(255, 255, 255, 0.25);
      color: #fff;
      width: 34px;
      height: 34px;
      border-radius: 10px;
      font-size: 15px;
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
    }
    .hud-icon-btn:active { background: #00b0ff; color: #000; }

    /* Status Bars & Live Mission */
    #sub-hud {
      position: fixed;
      top: calc(max(10px, env(safe-area-inset-top)) + 54px);
      left: 50%;
      transform: translateX(-50%);
      width: min(86vw, 340px);
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 5px;
      z-index: 10;
      pointer-events: none;
    }
    .bar-bg {
      width: 100%;
      height: 8px;
      background: rgba(8, 14, 26, 0.85);
      border: 1px solid rgba(0, 229, 255, 0.35);
      border-radius: 10px;
      padding: 1px;
    }
    #nitro-bar {
      height: 100%;
      width: 100%;
      border-radius: 8px;
      background: linear-gradient(90deg, #00b0ff, #00e5ff, #76ff03);
      box-shadow: 0 0 10px #00e5ff;
    }
    .power-bars { display: flex; gap: 6px; width: 100%; }
    #shield-wrap { display: none; flex: 1; border-color: rgba(0, 230, 118, 0.6); }
    #shield-bar { height: 100%; width: 100%; border-radius: 8px; background: #00e676; }
    #magnet-wrap { display: none; flex: 1; border-color: rgba(213, 0, 249, 0.6); }
    #magnet-bar { height: 100%; width: 100%; border-radius: 8px; background: #e040fb; }

    #mission-pill {
      background: rgba(8, 15, 30, 0.78);
      border: 1px solid rgba(255, 214, 0, 0.35);
      color: #ffe57f;
      font-size: 11px;
      font-weight: 700;
      padding: 3px 12px;
      border-radius: 20px;
    }

    /* Center Countdown & Callouts */
    #countdown {
      position: fixed;
      top: 36%;
      left: 50%;
      transform: translate(-50%, -50%);
      font-size: 68px;
      font-weight: 900;
      font-style: italic;
      color: #00e5ff;
      text-shadow: 0 0 30px rgba(0, 229, 255, 0.9);
      pointer-events: none;
      z-index: 25;
      display: none;
    }
    #callout {
      position: fixed;
      top: 25%;
      left: 50%;
      transform: translate(-50%, -50%) scale(0.7);
      font-size: 24px;
      font-weight: 900;
      font-style: italic;
      color: #00e5ff;
      text-shadow: 0 4px 18px rgba(0, 0, 0, 0.95);
      opacity: 0;
      pointer-events: none;
      transition: all 0.2s cubic-bezier(0.18, 0.89, 0.32, 1.28);
      z-index: 20;
      text-align: center;
      white-space: nowrap;
    }
    #callout.show { opacity: 1; transform: translate(-50%, -50%) scale(1); }

    /* ================= ERGONOMIC MOBILE CONTROLS ================= */
    #controls {
      position: fixed;
      bottom: max(14px, env(safe-area-inset-bottom));
      left: 0;
      right: 0;
      padding: 0 12px;
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      pointer-events: none;
      z-index: 15;
    }
    #steer-pad {
      pointer-events: auto;
      position: relative;
      width: 168px;
      height: 86px;
      border-radius: 22px;
      background: linear-gradient(180deg, rgba(18, 32, 60, 0.78), rgba(10, 18, 36, 0.88));
      border: 2px solid rgba(128, 216, 255, 0.42);
      box-shadow: 0 8px 25px rgba(0, 0, 0, 0.55);
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 18px;
      overflow: hidden;
    }
    #steer-pad::after {
      content: '';
      position: absolute;
      left: 50%;
      top: 18%;
      bottom: 18%;
      width: 1.5px;
      background: rgba(255, 255, 255, 0.14);
    }
    .steer-arrow { font-size: 26px; font-weight: 900; color: rgba(255, 255, 255, 0.85); pointer-events: none; }
    .steer-arrow.active { color: #00e5ff; transform: scale(1.25); }
    #steer-thumb-dot {
      position: absolute;
      width: 36px;
      height: 36px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(0, 229, 255, 0.7), transparent 70%);
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      pointer-events: none;
      opacity: 0;
    }

    #tilt-indicator {
      display: none;
      pointer-events: none;
      width: 168px;
      height: 44px;
      border-radius: 14px;
      background: rgba(10, 18, 36, 0.82);
      border: 1.5px solid rgba(0, 229, 255, 0.45);
      position: relative;
      align-items: center;
      justify-content: center;
      font-size: 11px;
      font-weight: 800;
      color: #80d8ff;
    }
    #tilt-dot {
      position: absolute;
      width: 14px;
      height: 28px;
      border-radius: 6px;
      background: #00e5ff;
      left: 50%;
      transform: translateX(-50%);
    }

    .pedal-group { pointer-events: auto; display: flex; gap: 10px; align-items: flex-end; }
    .pedal-btn {
      height: 86px;
      border-radius: 22px;
      font-weight: 900;
      color: #fff;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 3px;
      box-shadow: 0 8px 25px rgba(0, 0, 0, 0.55);
      transition: transform 0.07s;
    }
    .pedal-btn span { font-size: 10px; font-weight: 700; opacity: 0.85; }
    #btn-brake {
      width: 70px;
      background: linear-gradient(180deg, rgba(213, 0, 0, 0.35), rgba(120, 0, 0, 0.55));
      border: 2px solid rgba(255, 82, 82, 0.55);
      font-size: 13px;
    }
    #btn-brake.pressed { background: #ff1744; transform: scale(0.93); }
    #btn-nitro {
      width: 92px;
      background: linear-gradient(180deg, rgba(0, 176, 255, 0.42), rgba(0, 110, 200, 0.62));
      border: 2px solid #00e5ff;
      font-size: 15px;
    }
    #btn-nitro.pressed {
      background: linear-gradient(135deg, #00e5ff, #00b0ff);
      color: #04101c;
      box-shadow: 0 0 26px #00e5ff;
      transform: scale(0.93);
    }

    @media (max-width: 390px) {
      #steer-pad { width: 148px; height: 78px; }
      #btn-nitro { width: 82px; height: 78px; font-size: 14px; }
      #btn-brake { width: 62px; height: 78px; font-size: 12px; }
    }

    /* ================= 3D GARAGE & MAIN MENU ================= */
    #garage-ui {
      position: fixed;
      inset: 0;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: max(12px, env(safe-area-inset-top)) 14px max(16px, env(safe-area-inset-bottom));
      background: linear-gradient(180deg, rgba(4, 8, 18, 0.78) 0%, rgba(4, 8, 18, 0.12) 42%, rgba(4, 8, 18, 0.92) 72%);
      z-index: 30;
    }

    .garage-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      width: min(96vw, 540px);
      margin: 0 auto;
    }
    .game-logo {
      font-size: 20px;
      font-weight: 900;
      font-style: italic;
      background: linear-gradient(90deg, #00e5ff, #ff1744);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .wallet-row { display: flex; gap: 8px; align-items: center; }
    .wallet-pill {
      background: rgba(14, 24, 48, 0.9);
      border: 1px solid rgba(255, 214, 0, 0.45);
      padding: 5px 11px;
      border-radius: 20px;
      font-size: 13px;
      font-weight: 800;
      color: #ffd600;
    }
    .best-pill {
      background: rgba(14, 24, 48, 0.9);
      border: 1px solid rgba(0, 229, 255, 0.35);
      padding: 5px 11px;
      border-radius: 20px;
      font-size: 12px;
      font-weight: 800;
      color: #80d8ff;
    }

    /* Car Switcher Arrows Over 3D Showroom */
    .showroom-nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      width: min(96vw, 540px);
      margin: auto auto 6px;
    }
    .nav-circle {
      width: 44px;
      height: 44px;
      border-radius: 50%;
      background: rgba(16, 28, 54, 0.85);
      border: 1.5px solid rgba(0, 229, 255, 0.45);
      color: #fff;
      font-size: 18px;
      font-weight: 900;
      cursor: pointer;
    }
    .nav-circle:active { transform: scale(0.9); background: #00b0ff; color: #000; }
    .car-title-box { text-align: center; }
    #garage-car-name { font-size: 22px; font-weight: 900; letter-spacing: 0.5px; text-shadow: 0 2px 12px #000; }
    #garage-car-tag { font-size: 11px; color: #80d8ff; font-weight: 700; }

    /* Bottom Garage Panel */
    .garage-panel {
      width: min(96vw, 540px);
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 9px;
    }

    /* Paint Swatches */
    .color-row {
      display: flex;
      justify-content: center;
      gap: 10px;
    }
    .swatch {
      width: 26px;
      height: 26px;
      border-radius: 50%;
      border: 2px solid rgba(255, 255, 255, 0.35);
      cursor: pointer;
      transition: transform 0.12s;
    }
    .swatch.active { transform: scale(1.22); border-color: #fff; box-shadow: 0 0 12px #fff; }

    /* Upgrades Grid */
    .upgrades-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 7px;
    }
    .upg-card {
      background: rgba(14, 24, 46, 0.88);
      border: 1px solid rgba(255, 255, 255, 0.15);
      border-radius: 12px;
      padding: 7px;
      text-align: center;
    }
    .upg-name { font-size: 10px; color: #b0bec5; font-weight: 800; text-transform: uppercase; }
    .upg-lvl { font-size: 12px; font-weight: 900; color: #00e5ff; margin: 2px 0 5px; }
    .upg-btn {
      width: 100%;
      padding: 5px 4px;
      border-radius: 8px;
      border: none;
      background: linear-gradient(135deg, #ffab00, #ff6d00);
      color: #111;
      font-size: 11px;
      font-weight: 900;
      cursor: pointer;
    }
    .upg-btn:disabled { background: rgba(255, 255, 255, 0.12); color: #78909c; }

    /* Selectors: Environment, Mode, Control */
    .pill-row {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 6px;
    }
    .sel-pill {
      padding: 8px 4px;
      border-radius: 10px;
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.18);
      color: #cfd8dc;
      font-size: 11px;
      font-weight: 800;
      cursor: pointer;
    }
    .sel-pill.selected {
      background: rgba(0, 176, 255, 0.24);
      border-color: #00e5ff;
      color: #fff;
    }

    .action-row { display: flex; gap: 8px; }
    #ctrl-toggle-btn {
      flex: 0.42;
      background: rgba(255, 255, 255, 0.1);
      border: 1.5px solid rgba(255, 255, 255, 0.28);
      border-radius: 14px;
      color: #fff;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
    }
    #main-play-btn {
      flex: 1;
      background: linear-gradient(135deg, #00e5ff, #2979ff);
      color: #040c18;
      border: none;
      padding: 15px;
      font-size: 17px;
      font-weight: 900;
      border-radius: 14px;
      cursor: pointer;
      box-shadow: 0 8px 24px rgba(0, 229, 255, 0.4);
    }
    #main-play-btn.unlock-mode {
      background: linear-gradient(135deg, #ffd600, #ff9100);
      box-shadow: 0 8px 24px rgba(255, 171, 0, 0.4);
    }
    #main-play-btn:active { transform: scale(0.97); }

    /* ================= PAUSE & GAME OVER MODALS ================= */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(4, 8, 18, 0.88);
      backdrop-filter: blur(8px);
      display: none;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
      z-index: 40;
      text-align: center;
    }
    .modal-card {
      width: min(92vw, 400px);
      background: linear-gradient(180deg, rgba(16, 28, 54, 0.96), rgba(9, 16, 34, 0.98));
      border: 1.5px solid rgba(0, 229, 255, 0.35);
      border-radius: 22px;
      padding: 22px 18px;
      box-shadow: 0 16px 40px rgba(0, 0, 0, 0.75);
    }
    .modal-card h2 {
      font-size: 28px;
      font-weight: 900;
      font-style: italic;
      margin-bottom: 14px;
      background: linear-gradient(90deg, #00e5ff, #ff1744);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .summary-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 18px;
    }
    .sum-item {
      background: rgba(255, 255, 255, 0.06);
      border-radius: 12px;
      padding: 10px;
    }
    .sum-val { font-size: 20px; font-weight: 900; color: #fff; }
    .sum-lbl { font-size: 10px; color: #80d8ff; font-weight: 700; text-transform: uppercase; }
    .modal-btns { display: flex; flex-direction: column; gap: 10px; }
    .m-btn {
      width: 100%;
      padding: 14px;
      border-radius: 14px;
      border: none;
      font-size: 15px;
      font-weight: 900;
      cursor: pointer;
    }
    .m-primary { background: linear-gradient(135deg, #00e5ff, #2979ff); color: #040c18; }
    .m-secondary { background: rgba(255, 255, 255, 0.12); color: #fff; border: 1px solid rgba(255, 255, 255, 0.25); }
  </style>
</head>
<body>

  <!-- ================= IN-GAME HUD ================= -->
  <div id="game-hud">
    <div id="hud-top">
      <div class="stat-box">
        <div class="stat-val" id="score-val">0</div>
        <div class="stat-lbl">Score</div>
      </div>
      <div class="divider"></div>
      <div id="combo-badge">1x</div>
      <div class="divider"></div>
      <div class="stat-box" id="timer-box">
        <div class="stat-val" id="timer-val">60.0</div>
        <div class="stat-lbl">Time</div>
      </div>
      <div class="stat-box">
        <div class="stat-val" id="speed-val">140</div>
        <div class="stat-lbl">KM/H</div>
      </div>
      <div class="divider"></div>
      <div class="stat-box">
        <div class="stat-val" id="run-coins-val">0</div>
        <div class="stat-lbl">Coins</div>
      </div>
      <div class="hud-icon-group">
        <button class="hud-icon-btn" onclick="cycleCamera()" title="Camera">🎥</button>
        <button class="hud-icon-btn" onclick="pauseGame()" title="Pause">⏸</button>
      </div>
    </div>

    <div id="sub-hud">
      <div class="bar-bg"><div id="nitro-bar"></div></div>
      <div class="power-bars">
        <div class="bar-bg" id="shield-wrap"><div id="shield-bar"></div></div>
        <div class="bar-bg" id="magnet-wrap"><div id="magnet-bar"></div></div>
      </div>
      <div id="mission-pill">Mission: 0/5 Near Misses (+300 Coins)</div>
    </div>

    <div id="countdown">3</div>
    <div id="callout">NEAR MISS! +250</div>

    <div id="controls">
      <div id="steer-pad">
        <div class="steer-arrow" id="arr-left">◀</div>
        <div id="steer-thumb-dot"></div>
        <div class="steer-arrow" id="arr-right">▶</div>
      </div>
      <div id="tilt-indicator">
        <span>TILT STEERING</span>
        <div id="tilt-dot"></div>
      </div>

      <div class="pedal-group">
        <button class="pedal-btn" id="btn-brake">BRAKE<span>SLOW</span></button>
        <button class="pedal-btn" id="btn-nitro">NITRO<span>BOOST</span></button>
      </div>
    </div>
  </div>

  <!-- ================= 3D GARAGE & MAIN MENU ================= -->
  <div id="garage-ui">
    <div class="garage-header">
      <div class="game-logo">NITRO HIGHWAY PRO</div>
      <div class="wallet-row">
        <div class="best-pill">BEST: <span id="best-score-txt">0</span></div>
        <div class="wallet-pill">🪙 <span id="wallet-coins-txt">0</span></div>
        <button class="hud-icon-btn" id="sound-btn" onclick="toggleSound()">🔊</button>
      </div>
    </div>

    <div class="showroom-nav">
      <button class="nav-circle" onclick="prevCar()">◀</button>
      <div class="car-title-box">
        <div id="garage-car-name">VIPER GT</div>
        <div id="garage-car-tag">Balanced Street Racer</div>
      </div>
      <button class="nav-circle" onclick="nextCar()">▶</button>
    </div>

    <div class="garage-panel">
      <div class="color-row" id="color-swatches"></div>

      <div class="upgrades-grid">
        <div class="upg-card">
          <div class="upg-name">Top Speed</div>
          <div class="upg-lvl" id="upg-speed-lvl">LV 1 / 5</div>
          <button class="upg-btn" id="upg-speed-btn" onclick="buyUpgrade('speed')">🪙 200</button>
        </div>
        <div class="upg-card">
          <div class="upg-name">Nitro Tank</div>
          <div class="upg-lvl" id="upg-nitro-lvl">LV 1 / 5</div>
          <button class="upg-btn" id="upg-nitro-btn" onclick="buyUpgrade('nitro')">🪙 200</button>
        </div>
        <div class="upg-card">
          <div class="upg-name">Handling</div>
          <div class="upg-lvl" id="upg-steer-lvl">LV 1 / 5</div>
          <button class="upg-btn" id="upg-steer-btn" onclick="buyUpgrade('steer')">🪙 200</button>
        </div>
      </div>

      <!-- Weather / Environment -->
      <div class="pill-row">
        <button class="sel-pill selected" id="env-NIGHT" onclick="selectEnv('NIGHT')">🌃 NIGHT CITY</button>
        <button class="sel-pill" id="env-SUNSET" onclick="selectEnv('SUNSET')">🌅 SUNSET</button>
        <button class="sel-pill" id="env-RAIN" onclick="selectEnv('RAIN')">⛈️ RAIN STORM</button>
      </div>

      <!-- Game Modes -->
      <div class="pill-row">
        <button class="sel-pill selected" id="mode-ONEWAY" onclick="selectMode('ONEWAY')">ONE-WAY</button>
        <button class="sel-pill" id="mode-TWOWAY" onclick="selectMode('TWOWAY')">TWO-WAY (2X)</button>
        <button class="sel-pill" id="mode-TIME" onclick="selectMode('TIME')">TIME ATTACK</button>
      </div>

      <div class="action-row">
        <button id="ctrl-toggle-btn" onclick="toggleControlType()">🎮 TOUCH PAD</button>
        <button id="main-play-btn" onclick="handleMainAction()">START RACE</button>
      </div>
    </div>
  </div>

  <!-- ================= PAUSE MODAL ================= -->
  <div class="modal-backdrop" id="pause-modal">
    <div class="modal-card">
      <h2>GAME PAUSED</h2>
      <div class="modal-btns">
        <button class="m-btn m-primary" onclick="resumeGame()">RESUME RACE</button>
        <button class="m-btn m-secondary" onclick="startRace()">RESTART</button>
        <button class="m-btn m-secondary" onclick="returnToGarage()">GARAGE</button>
      </div>
    </div>
  </div>

  <!-- ================= GAME OVER SUMMARY MODAL ================= -->
  <div class="modal-backdrop" id="gameover-modal">
    <div class="modal-card">
      <h2 id="go-title">RACE FINISHED!</h2>
      <div class="summary-grid">
        <div class="sum-item">
          <div class="sum-val" id="go-score">0</div>
          <div class="sum-lbl">Final Score</div>
        </div>
        <div class="sum-item">
          <div class="sum-val" style="color:#ffd600" id="go-coins">+0</div>
          <div class="sum-lbl">Coins Earned</div>
        </div>
        <div class="sum-item">
          <div class="sum-val" id="go-dist">0m</div>
          <div class="sum-lbl">Distance</div>
        </div>
        <div class="sum-item">
          <div class="sum-val" id="go-nearmiss">0</div>
          <div class="sum-lbl">Near Misses</div>
        </div>
      </div>
      <div class="modal-btns">
        <button class="m-btn m-primary" onclick="startRace()">PLAY AGAIN</button>
        <button class="m-btn m-secondary" onclick="returnToGarage()">GARAGE & UPGRADES</button>
      </div>
    </div>
  </div>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script>
    // ================= PERSISTENT SAVE DATA (LOCALSTORAGE) =================
    const STORAGE_KEY = 'nitro_highway_pro_v2';
    let saveData = {
      coins: 300,
      bestScore: 0,
      unlockedCars: [0],
      selectedCar: 0,
      selectedColor: 0,
      upgrades: { speed: 1, nitro: 1, steer: 1 }
    };
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (raw) saveData = { ...saveData, ...JSON.parse(raw) };
    } catch (e) {}

    function persistSave() {
      try { localStorage.setItem(STORAGE_KEY, JSON.stringify(saveData)); } catch (e) {}
      document.getElementById('wallet-coins-txt').textContent = saveData.coins;
      document.getElementById('best-score-txt').textContent = saveData.bestScore;
    }

    // ================= WEB AUDIO SYNTHESIZER =================
    let audioCtx = null;
    let soundEnabled = true;
    let engineOsc = null;
    let engineGain = null;

    function initAudio() {
      if (!soundEnabled) return;
      if (!audioCtx) {
        const AC = window.AudioContext || window.webkitAudioContext;
        audioCtx = new AC();
        engineOsc = audioCtx.createOscillator();
        engineGain = audioCtx.createGain();
        engineOsc.type = 'sawtooth';
        engineOsc.frequency.value = 52;
        engineGain.gain.value = 0;

        const filter = audioCtx.createBiquadFilter();
        filter.type = 'lowpass';
        filter.frequency.value = 230;

        engineOsc.connect(filter);
        filter.connect(engineGain);
        engineGain.connect(audioCtx.destination);
        engineOsc.start();
      }
      if (audioCtx.state === 'suspended') audioCtx.resume();
    }

    function toggleSound() {
      soundEnabled = !soundEnabled;
      document.getElementById('sound-btn').textContent = soundEnabled ? '🔊' : '🔇';
      if (!soundEnabled && engineGain) engineGain.gain.value = 0;
    }

    function playTone(f1, f2, dur, type = 'sine', vol = 0.14) {
      if (!soundEnabled || !audioCtx) return;
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = type;
      osc.frequency.setValueAtTime(f1, audioCtx.currentTime);
      osc.frequency.exponentialRampToValueAtTime(f2, audioCtx.currentTime + dur);
      gain.gain.setValueAtTime(vol, audioCtx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start();
      osc.stop(audioCtx.currentTime + dur);
    }

    // Auto-pause when Android WebView goes to background
    document.addEventListener('visibilitychange', () => {
      if (document.hidden) {
        if (engineGain) engineGain.gain.value = 0;
        if (state === 'PLAYING') pauseGame();
      }
    });

    // ================= THREE.JS SCENE SETUP =================
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x060b19);
    scene.fog = new THREE.FogExp2(0x060b19, 0.0085);

    const camera = new THREE.PerspectiveCamera(58, window.innerWidth / window.innerHeight, 0.1, 260);
    const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    document.body.appendChild(renderer.domElement);

    const hemiLight = new THREE.HemisphereLight(0x64b5f6, 0x0d1326, 0.95);
    scene.add(hemiLight);

    const dirLight = new THREE.DirectionalLight(0xbbdefb, 1.2);
    dirLight.position.set(18, 34, 16);
    dirLight.castShadow = true;
    scene.add(dirLight);

    // ================= ROAD & ENVIRONMENT =================
    function createRoadTexture(isTwoWay) {
      const canvas = document.createElement('canvas');
      canvas.width = 512;
      canvas.height = 512;
      const ctx = canvas.getContext('2d');

      ctx.fillStyle = '#171b26';
      ctx.fillRect(0, 0, 512, 512);

      for (let i = 0; i < 3200; i++) {
        ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,255,255,0.03)' : 'rgba(0,0,0,0.08)';
        ctx.fillRect(Math.random() * 512, Math.random() * 512, 2, 2);
      }

      ctx.fillStyle = '#ffab00';
      ctx.fillRect(16, 0, 8, 512);
      ctx.fillRect(488, 0, 8, 512);

      if (isTwoWay) {
        ctx.fillStyle = '#ffab00';
        ctx.fillRect(249, 0, 5, 512);
        ctx.fillRect(258, 0, 5, 512);
      } else {
        ctx.fillStyle = '#eceff1';
        ctx.fillRect(252, 30, 8, 190);
        ctx.fillRect(252, 286, 8, 190);
      }

      ctx.fillStyle = '#eceff1';
      [136, 376].forEach(lx => {
        ctx.fillRect(lx - 4, 30, 8, 190);
        ctx.fillRect(lx - 4, 286, 8, 190);
      });

      const tex = new THREE.CanvasTexture(canvas);
      tex.wrapS = THREE.RepeatWrapping;
      tex.wrapT = THREE.RepeatWrapping;
      tex.repeat.set(1, 18);
      return tex;
    }

    let roadTex = createRoadTexture(false);
    const roadMat = new THREE.MeshStandardMaterial({ map: roadTex, roughness: 0.65, metalness: 0.15 });
    const roadMesh = new THREE.Mesh(new THREE.PlaneGeometry(12.4, 280), roadMat);
    roadMesh.rotation.x = -Math.PI / 2;
    roadMesh.position.z = -115;
    roadMesh.receiveShadow = true;
    scene.add(roadMesh);

    const groundMat = new THREE.MeshStandardMaterial({ color: 0x070d1a, roughness: 0.95 });
    const groundMesh = new THREE.Mesh(new THREE.PlaneGeometry(260, 280), groundMat);
    groundMesh.rotation.x = -Math.PI / 2;
    groundMesh.position.set(0, -0.05, -115);
    scene.add(groundMesh);

    const railMat = new THREE.MeshStandardMaterial({ color: 0x78909c, metalness: 0.7, roughness: 0.3 });
    [-6.4, 6.4].forEach(rx => {
      const rail = new THREE.Mesh(new THREE.BoxGeometry(0.25, 0.55, 280), railMat);
      rail.position.set(rx, 0.55, -115);
      scene.add(rail);
    });

    // Showroom Turntable Platform (Visible in Garage)
    const showroomPad = new THREE.Mesh(
      new THREE.CylinderGeometry(2.9, 3.1, 0.1, 36),
      new THREE.MeshBasicMaterial({ color: 0x00e5ff, transparent: true, opacity: 0.22 })
    );
    showroomPad.position.set(0, 0.04, 0);
    scene.add(showroomPad);

    // Roadside Streetlights & Scenery Buildings/Rocks
    const roadsideProps = [];
    const poleMat = new THREE.MeshStandardMaterial({ color: 0x455a64 });
    const bulbMat = new THREE.MeshBasicMaterial({ color: 0x80d8ff });
    const buildingMat = new THREE.MeshStandardMaterial({ color: 0x0d172e, roughness: 0.5 });
    const winMat = new THREE.MeshBasicMaterial({ color: 0x40c4ff });

    for (let z = 10; z > -240; z -= 25) {
      [-7.2, 7.2].forEach(sx => {
        const group = new THREE.Group();
        const pole = new THREE.Mesh(new THREE.CylinderGeometry(0.1, 0.14, 6.5, 8), poleMat);
        pole.position.y = 3.25;
        const arm = new THREE.Mesh(new THREE.BoxGeometry(1.8, 0.1, 0.1), poleMat);
        arm.position.set(sx < 0 ? 0.8 : -0.8, 6.4, 0);
        const bulb = new THREE.Mesh(new THREE.BoxGeometry(0.7, 0.12, 0.25), bulbMat);
        bulb.position.set(sx < 0 ? 1.4 : -1.4, 6.32, 0);
        group.add(pole, arm, bulb);

        // Background Tower / Mesa
        const h = 10 + Math.random() * 18;
        const tower = new THREE.Mesh(new THREE.BoxGeometry(6, h, 6), buildingMat);
        tower.position.set(sx < 0 ? -7.5 : 7.5, h / 2, 0);
        const strip = new THREE.Mesh(new THREE.BoxGeometry(0.25, h * 0.75, 0.25), winMat);
        strip.position.set(sx < 0 ? -4.4 : 4.4, h / 2, 2.8);
        group.add(tower, strip);

        group.position.set(sx, 0, z);
        scene.add(group);
        roadsideProps.push({ group, tower, strip });
      });
    }

    // 3D Rain Particles System
    const rainCount = 320;
    const rainGeo = new THREE.BufferGeometry();
    const rainPos = new Float32Array(rainCount * 3);
    for (let i = 0; i < rainCount; i++) {
      rainPos[i * 3] = (Math.random() - 0.5) * 26;
      rainPos[i * 3 + 1] = Math.random() * 14;
      rainPos[i * 3 + 2] = -Math.random() * 70 + 10;
    }
    rainGeo.setAttribute('position', new THREE.BufferAttribute(rainPos, 3));
    const rainMat = new THREE.PointsMaterial({ color: 0x90caf9, size: 0.16, transparent: true, opacity: 0.75 });
    const rainSystem = new THREE.Points(rainGeo, rainMat);
    rainSystem.visible = false;
    scene.add(rainSystem);

    // ================= CARS, COLORS & GARAGE =================
    const carCatalog = [
      { name: 'VIPER GT', tag: 'Balanced Street Racer', cost: 0, baseSpeed: 40, nitroMax: 82, steer: 12.5, drain: 28, isPolice: false },
      { name: 'POLICE INTERCEPTOR', tag: 'Siren + High Capacity Nitro', cost: 500, baseSpeed: 43, nitroMax: 87, steer: 13.0, drain: 19, isPolice: true },
      { name: 'CYBER PHANTOM', tag: 'Twin-Turbo Drift Edition', cost: 1200, baseSpeed: 46, nitroMax: 93, steer: 14.2, drain: 24, isPolice: false },
      { name: 'APEX HYPERION', tag: 'Ultimate Top Speed Beast', cost: 2500, baseSpeed: 50, nitroMax: 102, steer: 15.0, drain: 22, isPolice: false }
    ];

    const paintColors = [0xff1744, 0x00e5ff, 0xffd600, 0x00e676, 0xaa00ff, 0x111726];

    // Build Swatch Buttons
    const swatchContainer = document.getElementById('color-swatches');
    paintColors.forEach((hex, idx) => {
      const btn = document.createElement('div');
      btn.className = 'swatch' + (idx === saveData.selectedColor ? ' active' : '');
      btn.style.background = '#' + hex.toString(16).padStart(6, '0');
      btn.onclick = () => {
        saveData.selectedColor = idx;
        document.querySelectorAll('.swatch').forEach((s, i) => s.classList.toggle('active', i === idx));
        carBodyMat.color.setHex(hex);
        persistSave();
      };
      swatchContainer.appendChild(btn);
    });

    // Player Car Mesh
    const playerCar = new THREE.Group();
    const carBodyMat = new THREE.MeshStandardMaterial({ color: paintColors[saveData.selectedColor], metalness: 0.7, roughness: 0.2 });
    const glassMat = new THREE.MeshStandardMaterial({ color: 0x0a1220, metalness: 0.9, roughness: 0.1 });
    const wheelMat = new THREE.MeshStandardMaterial({ color: 0x111111, roughness: 0.7 });
    const rimMat = new THREE.MeshStandardMaterial({ color: 0xe0e0e0, metalness: 0.85 });

    const chassis = new THREE.Mesh(new THREE.BoxGeometry(1.82, 0.52, 4.1), carBodyMat);
    chassis.position.y = 0.52;
    chassis.castShadow = true;
    playerCar.add(chassis);

    const cabin = new THREE.Mesh(new THREE.BoxGeometry(1.48, 0.48, 2.05), glassMat);
    cabin.position.set(0, 0.98, -0.15);
    playerCar.add(cabin);

    const roof = new THREE.Mesh(new THREE.BoxGeometry(1.44, 0.08, 1.5), carBodyMat);
    roof.position.set(0, 1.23, -0.2);
    playerCar.add(roof);

    // Police Siren Bar
    const sirenGroup = new THREE.Group();
    const sirenRed = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.14, 0.22), new THREE.MeshBasicMaterial({ color: 0xff1744 }));
    sirenRed.position.set(-0.28, 1.32, -0.2);
    const sirenBlue = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.14, 0.22), new THREE.MeshBasicMaterial({ color: 0x2979ff }));
    sirenBlue.position.set(0.28, 1.32, -0.2);
    sirenGroup.add(sirenRed, sirenBlue);
    sirenGroup.visible = false;
    playerCar.add(sirenGroup);

    // GT Spoiler
    const wing = new THREE.Mesh(new THREE.BoxGeometry(1.88, 0.08, 0.36), carBodyMat);
    wing.position.set(0, 1.06, 1.85);
    [-0.65, 0.65].forEach(wx => {
      const strut = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.3, 0.2), glassMat);
      strut.position.set(wx, 0.9, 1.85);
      playerCar.add(strut);
    });
    playerCar.add(wing);

    const headLightMat = new THREE.MeshBasicMaterial({ color: 0xffffff });
    const tailLightMat = new THREE.MeshBasicMaterial({ color: 0xff0000 });
    [-0.62, 0.62].forEach(lx => {
      const hl = new THREE.Mesh(new THREE.BoxGeometry(0.38, 0.14, 0.08), headLightMat);
      hl.position.set(lx, 0.56, -2.06);
      playerCar.add(hl);
      const tl = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.14, 0.08), tailLightMat);
      tl.position.set(lx, 0.58, 2.06);
      playerCar.add(tl);
    });

    const headGlow = new THREE.PointLight(0x80d8ff, 1.8, 18);
    headGlow.position.set(0, 0.8, -3.5);
    playerCar.add(headGlow);

    const flameMat = new THREE.MeshBasicMaterial({ color: 0x00e5ff, transparent: true, opacity: 0.92 });
    const flameL = new THREE.Mesh(new THREE.ConeGeometry(0.14, 1.2, 10), flameMat);
    flameL.rotation.x = Math.PI / 2;
    flameL.position.set(-0.42, 0.36, 2.55);
    const flameR = flameL.clone();
    flameR.position.x = 0.42;
    flameL.visible = flameR.visible = false;
    playerCar.add(flameL, flameR);

    const shieldBubble = new THREE.Mesh(
      new THREE.SphereGeometry(2.45, 24, 16),
      new THREE.MeshBasicMaterial({ color: 0x00e676, transparent: true, opacity: 0.24, wireframe: true })
    );
    shieldBubble.position.y = 0.7;
    shieldBubble.visible = false;
    playerCar.add(shieldBubble);

    const playerWheels = [];
    [[-0.92, -1.25], [0.92, -1.25], [-0.92, 1.25], [0.92, 1.25]].forEach(([wx, wz]) => {
      const wGroup = new THREE.Group();
      const tire = new THREE.Mesh(new THREE.CylinderGeometry(0.36, 0.36, 0.28, 16), wheelMat);
      tire.rotation.z = Math.PI / 2;
      const rim = new THREE.Mesh(new THREE.CylinderGeometry(0.22, 0.22, 0.3, 10), rimMat);
      rim.rotation.z = Math.PI / 2;
      wGroup.add(tire, rim);
      wGroup.position.set(wx, 0.36, wz);
      playerCar.add(wGroup);
      playerWheels.push(wGroup);
    });
    scene.add(playerCar);

    function refreshGarageUI() {
      persistSave();
      const car = carCatalog[saveData.selectedCar];
      const unlocked = saveData.unlockedCars.includes(saveData.selectedCar);

      document.getElementById('garage-car-name').textContent = car.name;
      document.getElementById('garage-car-tag').textContent = car.tag;
      sirenGroup.visible = car.isPolice;

      const playBtn = document.getElementById('main-play-btn');
      if (unlocked) {
        playBtn.textContent = 'START RACE';
        playBtn.classList.remove('unlock-mode');
      } else {
        playBtn.textContent = `UNLOCK CAR (🪙 ${car.cost})`;
        playBtn.classList.add('unlock-mode');
      }

      ['speed', 'nitro', 'steer'].forEach(stat => {
        const lvl = saveData.upgrades[stat];
        document.getElementById(`upg-${stat}-lvl`).textContent = `LV ${lvl} / 5`;
        const btn = document.getElementById(`upg-${stat}-btn`);
        if (lvl >= 5) {
          btn.textContent = 'MAXED';
          btn.disabled = true;
        } else {
          const price = lvl * 200;
          btn.textContent = `🪙 ${price}`;
          btn.disabled = saveData.coins < price;
        }
      });
    }

    function prevCar() {
      saveData.selectedCar = (saveData.selectedCar - 1 + carCatalog.length) % carCatalog.length;
      refreshGarageUI();
    }
    function nextCar() {
      saveData.selectedCar = (saveData.selectedCar + 1) % carCatalog.length;
      refreshGarageUI();
    }

    function buyUpgrade(stat) {
      initAudio();
      const lvl = saveData.upgrades[stat];
      if (lvl >= 5) return;
      const price = lvl * 200;
      if (saveData.coins >= price) {
        saveData.coins -= price;
        saveData.upgrades[stat]++;
        playTone(600, 1100, 0.2, 'triangle', 0.16);
        refreshGarageUI();
      }
    }

    function handleMainAction() {
      initAudio();
      const idx = saveData.selectedCar;
      const car = carCatalog[idx];
      if (!saveData.unlockedCars.includes(idx)) {
        if (saveData.coins >= car.cost) {
          saveData.coins -= car.cost;
          saveData.unlockedCars.push(idx);
          playTone(440, 1200, 0.35, 'triangle', 0.2);
          refreshGarageUI();
        } else {
          playTone(180, 120, 0.2, 'sawtooth', 0.15);
        }
        return;
      }
      startRace();
    }

    // Environment & Mode Selection
    let currentEnv = 'NIGHT';
    let gameMode = 'ONEWAY';

    function selectEnv(env) {
      currentEnv = env;
      ['NIGHT', 'SUNSET', 'RAIN'].forEach(e => document.getElementById(`env-${e}`).classList.toggle('selected', e === env));
      rainSystem.visible = (env === 'RAIN');

      if (env === 'NIGHT') {
        scene.background.setHex(0x060b19);
        scene.fog.color.setHex(0x060b19);
        hemiLight.color.setHex(0x64b5f6);
        dirLight.color.setHex(0xbbdefb);
        groundMat.color.setHex(0x070d1a);
        buildingMat.color.setHex(0x0d172e);
        winMat.color.setHex(0x40c4ff);
        roadMat.roughness = 0.65;
      } else if (env === 'SUNSET') {
        scene.background.setHex(0x2d132c);
        scene.fog.color.setHex(0x3a1832);
        hemiLight.color.setHex(0xffab40);
        dirLight.color.setHex(0xff6e40);
        groundMat.color.setHex(0x3e2215);
        buildingMat.color.setHex(0x4e2a18);
        winMat.color.setHex(0xffab00);
        roadMat.roughness = 0.72;
      } else if (env === 'RAIN') {
        scene.background.setHex(0x080f18);
        scene.fog.color.setHex(0x080f18);
        hemiLight.color.setHex(0x546e7a);
        dirLight.color.setHex(0x90a4ae);
        groundMat.color.setHex(0x050910);
        buildingMat.color.setHex(0x0b131e);
        winMat.color.setHex(0x80d8ff);
        roadMat.roughness = 0.22; // Wet glossy road reflection
      }
    }

    function selectMode(mode) {
      gameMode = mode;
      ['ONEWAY', 'TWOWAY', 'TIME'].forEach(m => document.getElementById(`mode-${m}`).classList.toggle('selected', m === mode));
      roadTex.dispose();
      roadTex = createRoadTexture(mode === 'TWOWAY');
      roadMat.map = roadTex;
      roadMat.needsUpdate = true;
    }

    // ================= TRAFFIC, ITEMS, CHECKPOINTS & EXPLOSIONS =================
    const lanes = [-4.2, -1.4, 1.4, 4.2];
    const trafficCars = [];
    const collectibles = [];
    const checkpoints = [];
    const debrisParticles = [];
    const trafficColors = [0x2979ff, 0xffab00, 0x00e676, 0xe0e0e0, 0xaa00ff, 0x00b0ff];

    function spawnExplosion(x, y, z) {
      const geo = new THREE.BoxGeometry(0.28, 0.28, 0.28);
      for (let i = 0; i < 28; i++) {
        const mat = new THREE.MeshBasicMaterial({ color: i % 2 === 0 ? 0xff6d00 : 0xffea00 });
        const p = new THREE.Mesh(geo, mat);
        p.position.set(x, y + 0.5, z);
        scene.add(p);
        debrisParticles.push({
          mesh: p,
          vx: (Math.random() - 0.5) * 18,
          vy: 4 + Math.random() * 12,
          vz: (Math.random() - 0.5) * 18,
          life: 1.0
        });
      }
    }

    function spawnCheckpoint() {
      const arch = new THREE.Group();
      const postMat = new THREE.MeshBasicMaterial({ color: 0x00e676 });
      const leftP = new THREE.Mesh(new THREE.BoxGeometry(0.4, 5.5, 0.4), postMat);
      leftP.position.set(-5.8, 2.75, 0);
      const rightP = leftP.clone();
      rightP.position.x = 5.8;
      const topBar = new THREE.Mesh(new THREE.BoxGeometry(12.2, 0.55, 0.4), postMat);
      topBar.position.set(0, 5.3, 0);
      arch.add(leftP, rightP, topBar);
      arch.position.set(0, 0, -195);
      scene.add(arch);
      checkpoints.push({ mesh: arch, passed: false });
    }

    function spawnTraffic() {
      const farCars = trafficCars.filter(c => c.mesh.position.z < -130);
      if (farCars.length >= 2) return;

      const usedLanes = farCars.map(c => c.laneIdx);
      const freeLanes = [0, 1, 2, 3].filter(i => !usedLanes.includes(i));
      if (freeLanes.length === 0) return;

      const laneIdx = freeLanes[Math.floor(Math.random() * freeLanes.length)];
      const isOncoming = (gameMode === 'TWOWAY' && laneIdx < 2);

      const typeRoll = Math.random();
      const isTruck = typeRoll > 0.74;
      const isSUV = !isTruck && typeRoll > 0.42;

      const w = isTruck ? 2.1 : 1.78;
      const h = isTruck ? 2.2 : (isSUV ? 1.25 : 0.95);
      const l = isTruck ? 6.6 : (isSUV ? 4.3 : 3.9);
      const color = trafficColors[Math.floor(Math.random() * trafficColors.length)];

      const group = new THREE.Group();
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(w, h * 0.62, l),
        new THREE.MeshStandardMaterial({ color, metalness: 0.45, roughness: 0.35 })
      );
      body.position.y = h * 0.31 + 0.28;
      body.castShadow = true;
      group.add(body);

      if (!isTruck) {
        const top = new THREE.Mesh(new THREE.BoxGeometry(w * 0.84, h * 0.45, l * 0.52), glassMat);
        top.position.set(0, h * 0.75 + 0.2, 0.1);
        group.add(top);
      } else {
        const cab = new THREE.Mesh(
          new THREE.BoxGeometry(w * 0.96, h * 0.85, 1.8),
