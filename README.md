<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Nitro Highway 3D</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-user-select: none;
      -webkit-touch-callout: none;
    }
    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #060913;
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      color: #ffffff;
      touch-action: none;
    }
    #gameCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      display: block;
      z-index: 1;
    }

    /* LIVE HUD */
    #hud {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      z-index: 10;
      padding: 12px 14px;
      display: none;
      justify-content: space-between;
      align-items: flex-start;
      pointer-events: none;
    }
    .hud-box {
      background: rgba(10, 16, 32, 0.74);
      backdrop-filter: blur(8px);
      border: 1px solid rgba(255, 255, 255, 0.14);
      border-radius: 12px;
      padding: 8px 12px;
      box-shadow: 0 4px 16px rgba(0,0,0,0.4);
    }
    .stat-row {
      display: flex;
      align-items: baseline;
      gap: 6px;
      margin-bottom: 3px;
    }
    .stat-label {
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0.8px;
      color: #8fa3c8;
      font-weight: 700;
    }
    .stat-val {
      font-size: 16px;
      font-weight: 800;
      color: #fff;
    }
    .danger-badge {
      display: inline-block;
      margin-top: 3px;
      padding: 2px 7px;
      border-radius: 6px;
      font-size: 10px;
      font-weight: 800;
      letter-spacing: 0.6px;
      background: linear-gradient(90deg, #ff2a5f, #ff7b00);
      color: #fff;
    }

    #floatingMsg {
      font-size: 16px;
      font-weight: 900;
      text-shadow: 0 2px 10px rgba(0,0,0,0.9);
      color: #ffde59;
      opacity: 0;
      transform: translateY(6px);
      transition: all 0.2s ease;
      text-align: center;
      margin-top: 6px;
    }
    #floatingMsg.show {
      opacity: 1;
      transform: translateY(0);
    }

    .nitro-wrap {
      width: 118px;
    }
    .nitro-bar-bg {
      width: 100%;
      height: 8px;
      background: rgba(255,255,255,0.15);
      border-radius: 6px;
      overflow: hidden;
      margin-top: 4px;
    }
    #nitroFill {
      width: 100%;
      height: 100%;
      background: linear-gradient(90deg, #00e5ff, #0077ff);
      transition: width 0.08s linear;
    }

    /* TOUCH CONTROLS */
    #touchControls {
      position: fixed;
      bottom: 18px;
      left: 16px;
      right: 16px;
      z-index: 12;
      display: none;
      justify-content: space-between;
      align-items: flex-end;
      pointer-events: none;
    }
    .ctrl-group {
      display: flex;
      gap: 12px;
      pointer-events: auto;
    }
    .ctrl-btn {
      width: 72px;
      height: 72px;
      border-radius: 20px;
      background: rgba(15, 25, 50, 0.58);
      backdrop-filter: blur(6px);
      border: 2px solid rgba(255, 255, 255, 0.25);
      color: #fff;
      font-size: 26px;
      font-weight: 900;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      box-shadow: 0 6px 20px rgba(0,0,0,0.45);
    }
    .ctrl-btn span {
      font-size: 9px;
      letter-spacing: 0.8px;
      margin-top: 2px;
      opacity: 0.85;
    }
    .ctrl-btn:active, .ctrl-btn.pressed {
      background: rgba(0, 210, 255, 0.45);
      border-color: #00e5ff;
      transform: scale(0.93);
    }
    .btn-nitro {
      border-color: rgba(0, 229, 255, 0.6);
      background: rgba(0, 120, 255, 0.35);
    }
    .btn-brake {
      width: 64px;
      height: 64px;
      border-color: rgba(255, 65, 95, 0.6);
      background: rgba(220, 30, 60, 0.35);
    }

    /* OVERLAY SCREENS */
    .overlay {
      position: fixed;
      inset: 0;
      z-index: 20;
      background: radial-gradient(circle at top, rgba(14, 24, 52, 0.78), rgba(5, 8, 18, 0.92));
      backdrop-filter: blur(5px);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 14px;
      overflow-y: auto;
    }
    .panel {
      width: 100%;
      max-width: 430px;
      background: rgba(14, 22, 44, 0.9);
      border: 1px solid rgba(255, 255, 255, 0.14);
      border-radius: 20px;
      padding: 16px;
      box-shadow: 0 12px 40px rgba(0, 0, 0, 0.65);
    }
    .header-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
    }
    .game-title {
      font-size: 21px;
      font-weight: 900;
      letter-spacing: 0.5px;
      background: linear-gradient(90deg, #00e5ff, #ff3d71);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .coin-pill {
      background: rgba(255, 196, 0, 0.16);
      border: 1px solid rgba(255, 196, 0, 0.45);
      color: #ffd54f;
      padding: 5px 11px;
      border-radius: 20px;
      font-weight: 800;
      font-size: 13px;
    }

    .section-label {
      font-size: 11px;
      font-weight: 800;
      color: #8fa3c8;
      text-transform: uppercase;
      letter-spacing: 0.7px;
      margin: 10px 0 5px;
    }
    .chip-row {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
    }
    .chip {
      flex: 1;
      min-width: 75px;
      padding: 9px 6px;
      border-radius: 10px;
      border: 1px solid rgba(255,255,255,0.14);
      background: rgba(255,255,255,0.05);
      color: #cdd9f0;
      font-size: 11px;
      font-weight: 800;
      text-align: center;
      cursor: pointer;
    }
    .chip.active {
      background: rgba(0, 200, 255, 0.22);
      border-color: #00e5ff;
      color: #fff;
    }
    .chip.extreme.active {
      background: rgba(255, 123, 0, 0.28);
      border-color: #ff7b00;
      color: #fff;
    }
    .chip.insane.active {
      background: rgba(255, 25, 75, 0.34);
      border-color: #ff194b;
      color: #fff;
    }

    /* CAR SHOWCASE CARD */
    .car-card {
      background: rgba(255,255,255,0.05);
      border: 1px solid rgba(255,255,255,0.12);
      border-radius: 14px;
      padding: 10px 12px;
      margin-top: 4px;
    }
    .car-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 4px;
    }
    .car-name {
      font-size: 15px;
      font-weight: 900;
    }
    .car-stats {
      font-size: 11px;
      color: #00e5ff;
      font-weight: 700;
    }
    .car-desc {
      font-size: 11px;
      color: #9eb0d1;
      margin-bottom: 8px;
    }
    .car-nav {
      display: flex;
      gap: 8px;
    }
    .small-btn {
      padding: 7px 12px;
      border-radius: 9px;
      border: 1px solid rgba(255,255,255,0.18);
      background: rgba(255,255,255,0.08);
      color: #fff;
      font-weight: 800;
      font-size: 12px;
      cursor: pointer;
    }
    .small-btn.primary {
      flex: 1;
      background: linear-gradient(90deg, #00c853, #00e676);
      color: #00240f;
      border: none;
    }
    .small-btn.buy {
      flex: 1;
      background: linear-gradient(90deg, #ffab00, #ffd740);
      color: #261600;
      border: none;
    }

    .start-btn {
      width: 100%;
      margin-top: 14px;
      padding: 14px;
      border-radius: 14px;
      border: none;
      background: linear-gradient(90deg, #ff2a5f, #ff7b00);
      color: #fff;
      font-size: 16px;
      font-weight: 900;
      letter-spacing: 0.8px;
      box-shadow: 0 6px 24px rgba(255, 42, 95, 0.45);
      cursor: pointer;
    }
    .start-btn:active { transform: scale(0.98); }

    .summary-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin: 12px 0;
    }
    .sum-box {
      background: rgba(255,255,255,0.05);
      border-radius: 11px;
      padding: 9px;
      text-align: center;
    }
    .sum-box .v {
      font-size: 18px;
      font-weight: 900;
      color: #fff;
      margin-top: 2px;
    }
  </style>
</head>
<body>
  <canvas id="gameCanvas"></canvas>

  <!-- LIVE HUD -->
  <div id="hud">
    <div class="hud-box">
      <div class="stat-row">
        <span class="stat-label">DIST</span>
        <span class="stat-val" id="hudDist">0m</span>
      </div>
      <div class="stat-row">
        <span class="stat-label">SCORE</span>
        <span class="stat-val" id="hudScore">0</span>
      </div>
      <div class="stat-row">
        <span class="stat-label">SPEED</span>
        <span class="stat-val" id="hudSpeed">140 KM/H</span>
      </div>
      <div class="danger-badge" id="hudDanger">LVL 1 • EXTREME</div>
    </div>

    <div id="floatingMsg">NEAR MISS! +50</div>

    <div class="hud-box nitro-wrap">
      <div class="stat-row" style="justify-content:space-between;margin:0;">
        <span class="stat-label">🪙 COINS</span>
        <span class="stat-val" style="font-size:13px;color:#ffd54f;" id="hudCoins">0</span>
      </div>
      <div class="stat-row" style="justify-content:space-between;margin:5px 0 0;">
        <span class="stat-label">🔥 NITRO</span>
        <span class="stat-label" id="hudNitroPct">100%</span>
      </div>
      <div class="nitro-bar-bg">
        <div id="nitroFill"></div>
      </div>
    </div>
  </div>

  <!-- MOBILE CONTROLS -->
  <div id="touchControls">
    <div class="ctrl-group" id="steerGroup">
      <button class="ctrl-btn" id="btnLeft">◀<span>LEFT</span></button>
      <button class="ctrl-btn" id="btnRight">▶<span>RIGHT</span></button>
    </div>
    <div class="ctrl-group">
      <button class="ctrl-btn btn-brake" id="btnBrake">🛑<span>BRAKE</span></button>
      <button class="ctrl-btn btn-nitro" id="btnNitro">🔥<span>NITRO</span></button>
    </div>
  </div>

  <!-- MAIN MENU OVERLAY -->
  <div class="overlay" id="menuOverlay">
    <div class="panel">
      <div class="header-bar">
        <div class="game-title">NITRO HIGHWAY 3D</div>
        <div class="coin-pill">🪙 <span id="menuCoins">0</span></div>
      </div>

      <div class="section-label">Difficulty Level</div>
      <div class="chip-row" id="diffChips">
        <div class="chip" data-val="hard">⚡ HARD</div>
        <div class="chip extreme active" data-val="extreme">💀 EXTREME</div>
        <div class="chip insane" data-val="insane">☠️ INSANE</div>
      </div>

      <div class="section-label">Traffic Mode</div>
      <div class="chip-row" id="modeChips">
        <div class="chip" data-val="oneway">⬆️ ONE-WAY</div>
        <div class="chip active" data-val="twoway">⇅ TWO-WAY</div>
      </div>

      <div class="section-label">Environment</div>
      <div class="chip-row" id="envChips">
        <div class="chip active" data-val="neon">🌃 NIGHT NEON</div>
        <div class="chip" data-val="sunset">🌅 SUNSET</div>
        <div class="chip" data-val="rainy">🌧️ RAINY</div>
      </div>

      <div class="section-label">Steering Control</div>
      <div class="chip-row" id="ctrlChips">
        <div class="chip active" data-val="touch">🎮 TOUCH BUTTONS</div>
        <div class="chip" data-val="tilt">📱 TILT STEERING</div>
      </div>

      <div class="section-label">Garage Cars</div>
      <div class="car-card">
        <div class="car-top">
          <div class="car-name" id="carNameDisplay">Street RS</div>
          <div class="car-stats" id="carStatsDisplay">SPD 100% • GRIP 100%</div>
        </div>
        <div class="car-desc" id="carDescDisplay">Agile street coupe with balanced control.</div>
        <div class="car-nav">
          <button class="small-btn" id="prevCar">◀ PREV</button>
          <button class="small-btn primary" id="carActionBtn">EQUIPPED</button>
          <button class="small-btn" id="nextCar">NEXT ▶</button>
        </div>
      </div>

      <button class="start-btn" id="btnStart">🔥 START EXTREME RACE</button>
    </div>
  </div>

  <!-- GAME OVER OVERLAY -->
  <div class="overlay" id="gameoverOverlay" style="display:none;">
    <div class="panel" style="text-align:center;">
      <div class="game-title" style="font-size:24px;">💥 CRASHED!</div>
      <div style="font-size:12px;color:#9eb0d1;margin-top:3px;" id="goReason">High-speed collision!</div>

      <div class="summary-grid">
        <div class="sum-box">
          <div class="stat-label">DISTANCE</div>
          <div class="v" id="goDist">0m</div>
        </div>
        <div class="sum-box">
          <div class="stat-label">FINAL SCORE</div>
          <div class="v" id="goScore">0</div>
        </div>
        <div class="sum-box">
          <div class="stat-label">COINS EARNED</div>
          <div class="v" style="color:#ffd54f;" id="goCoins">+0</div>
        </div>
        <div class="sum-box">
          <div class="stat-label">BEST DISTANCE</div>
          <div class="v" style="color:#00e5ff;" id="goBest">0m</div>
        </div>
      </div>

      <button class="start-btn" id="btnRetry" style="margin-top:4px;">🔄 RACE AGAIN</button>
      <button class="small-btn" id="btnGoMenu" style="width:100%;margin-top:9px;padding:11px;">🏠 MAIN MENU</button>
    </div>
  </div>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script>
    if (typeof THREE === 'undefined') {
      document.body.innerHTML = '<div style="padding:30px;text-align:center;color:#fff;"><h2>Internet Connection Required</h2><p style="margin-top:10px;color:#aaa;">Please connect to the internet once to load the 3D engine.</p></div>';
      throw new Error('Three.js failed to load');
    }

    // ==================== CARS & SAVE DATA ====================
    const CARS = [
      { id: 0, name: 'Street RS',  price: 0,    color: 0xff2a5f, accent: 0xffffff, speedMult: 1.00, gripMult: 1.00, desc: 'Agile street coupe with balanced control.' },
      { id: 1, name: 'Viper GT',   price: 500,  color: 0x0088ff, accent: 0x00e5ff, speedMult: 1.08, gripMult: 1.08, desc: 'Twin-turbo V10 beast with higher top speed.' },
      { id: 2, name: 'Police GT',  price: 1200, color: 0x111622, accent: 0xffffff, speedMult: 1.15, gripMult: 1.14, police: true, desc: 'Heavy Pursuit Interceptor with flashing lightbar.' },
      { id: 3, name: 'Apex Gold',  price: 2500, color: 0xffb700, accent: 0x1a1a1a, speedMult: 1.24, gripMult: 1.22, desc: 'Carbon-gold hypercar built for Insane speed.' }
    ];

    const legacyCoins = parseInt(localStorage.getItem('nitro_coins') || '0', 10) || 0;
    const prevV3 = JSON.parse(localStorage.getItem('nitro_highway_v3') || 'null');
    const prevClean = JSON.parse(localStorage.getItem('nitro_highway_clean') || 'null');
    const existing = prevClean || prevV3;

    let save = JSON.parse(localStorage.getItem('nitro_highway_v2_hard') || 'null') || {
      coins: existing ? Math.max(legacyCoins, existing.coins || 0) : legacyCoins,
      bestDist: existing ? (existing.bestDist || 0) : 0,
      selectedCar: existing ? (existing.selectedCar || 0) : 0,
      unlockedCars: existing ? (existing.unlockedCars || [true, false, false, false]) : [true, false, false, false],
      settings: {
        difficulty: 'extreme',
        mode: 'twoway',
        env: 'neon',
        control: 'touch'
      }
    };
    if (legacyCoins > save.coins) save.coins = legacyCoins;

    function persistSave() {
      localStorage.setItem('nitro_highway_v2_hard', JSON.stringify(save));
      localStorage.setItem('nitro_coins', String(save.coins));
    }
    persistSave();

    // ==================== THREE.JS SCENE ====================
    const canvas = document.getElementById('gameCanvas');
    const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, powerPreference: 'high-performance' });
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.setSize(window.innerWidth, window.innerHeight);

    const scene = new THREE.Scene();
    const camera = new THREE.PerspectiveCamera(62, window.innerWidth / window.innerHeight, 0.1, 260);
    camera.position.set(0, 4.4, 8.2);
    camera.lookAt(0, 1.1, -14);

    const ambientLight = new THREE.AmbientLight(0xffffff, 0.65);
    scene.add(ambientLight);
    const dirLight = new THREE.DirectionalLight(0xffffff, 0.9);
    dirLight.position.set(12, 24, 15);
    scene.add(dirLight);

    const LANES = [-4.5, -1.5, 1.5, 4.5];
    const roadMesh = new THREE.Mesh(
      new THREE.PlaneGeometry(14, 320),
      new THREE.MeshStandardMaterial({ color: 0x161b28, roughness: 0.85 })
    );
    roadMesh.rotation.x = -Math.PI / 2;
    roadMesh.position.z = -130;
    scene.add(roadMesh);

    const railGeo = new THREE.BoxGeometry(0.4, 0.7, 320);
    const railMat = new THREE.MeshStandardMaterial({ color: 0x00e5ff, emissive: 0x005577 });
    const leftRail = new THREE.Mesh(railGeo, railMat);
    leftRail.position.set(-7.1, 0.35, -130);
    const rightRail = new THREE.Mesh(railGeo, railMat);
    rightRail.position.set(7.1, 0.35, -130);
    scene.add(leftRail, rightRail);

    const dashGroup = new THREE.Group();
    const dashGeo = new THREE.PlaneGeometry(0.18, 3.6);
    const dashMat = new THREE.MeshBasicMaterial({ color: 0xffffff });
    const centerDashMat = new THREE.MeshBasicMaterial({ color: 0xffc400 });
    for (let z = 10; z > -260; z -= 10) {
      [-3, 0, 3].forEach((x) => {
        const m = new THREE.Mesh(dashGeo, x === 0 ? centerDashMat : dashMat);
        m.rotation.x = -Math.PI / 2;
        m.position.set(x, 0.02, z);
        dashGroup.add(m);
      });
    }
    scene.add(dashGroup);

    const poleGroup = new THREE.Group();
    const poleGeo = new THREE.BoxGeometry(0.25, 5.2, 0.25);
    const poleMat = new THREE.MeshStandardMaterial({ color: 0x33415c });
    const bulbGeo = new THREE.BoxGeometry(0.9, 0.22, 0.35);
    const bulbMat = new THREE.MeshBasicMaterial({ color: 0x00e5ff });
    for (let z = 0; z > -260; z -= 26) {
      [-7.8, 7.8].forEach((x) => {
        const p = new THREE.Mesh(poleGeo, poleMat);
        p.position.set(x, 2.6, z);
        const b = new THREE.Mesh(bulbGeo, bulbMat);
        b.position.set(x > 0 ? x - 0.35 : x + 0.35, 5.1, z);
        poleGroup.add(p, b);
      });
    }
    scene.add(poleGroup);

    // Rain particles
    const rainCount = 320;
    const rainGeo = new THREE.BufferGeometry();
    const rainPos = new Float32Array(rainCount * 3);
    for (let i = 0; i < rainCount; i++) {
      rainPos[i * 3] = (Math.random() - 0.5) * 24;
      rainPos[i * 3 + 1] = Math.random() * 14;
      rainPos[i * 3 + 2] = -Math.random() * 90 + 10;
    }
    rainGeo.setAttribute('position', new THREE.BufferAttribute(rainPos, 3));
    const rainSystem = new THREE.Points(rainGeo, new THREE.PointsMaterial({ color: 0x88ccff, size: 0.16, transparent: true, opacity: 0.7 }));
    rainSystem.visible = false;
    scene.add(rainSystem);

    function applyEnvironment(env) {
      rainSystem.visible = false;
      if (env === 'neon') {
        scene.background = new THREE.Color(0x060a18);
        scene.fog = new THREE.FogExp2(0x060a18, 0.0085);
        ambientLight.color.setHex(0x88aaff);
        ambientLight.intensity = 0.65;
        railMat.color.setHex(0x00e5ff);
        railMat.emissive.setHex(0x006688);
        bulbMat.color.setHex(0x00e5ff);
        roadMesh.material.color.setHex(0x131826);
      } else if (env === 'sunset') {
        scene.background = new THREE.Color(0x2b122c);
        scene.fog = new THREE.FogExp2(0x3a1834, 0.008);
        ambientLight.color.setHex(0xff9e6d);
        ambientLight.intensity = 0.85;
        railMat.color.setHex(0xff7b00);
        railMat.emissive.setHex(0x882200);
        bulbMat.color.setHex(0xffaa33);
        roadMesh.material.color.setHex(0x1f1926);
      } else if (env === 'rainy') {
        scene.background = new THREE.Color(0x0c141d);
        scene.fog = new THREE.FogExp2(0x0c141d, 0.011);
        ambientLight.color.setHex(0x7d99b8);
        ambientLight.intensity = 0.6;
        railMat.color.setHex(0x38bdf8);
        railMat.emissive.setHex(0x0369a1);
        bulbMat.color.setHex(0xe0f2fe);
        roadMesh.material.color.setHex(0x0f151e);
        rainSystem.visible = true;
      }
    }

    // ==================== CAR MESH BUILDER ====================
    function createCarMesh(colorHex, accentHex, isPolice = false, isTruck = false) {
      const group = new THREE.Group();
      const bodyLen = isTruck ? 4.9 : 3.5;
      const bodyH   = isTruck ? 1.45 : 0.65;
      const bodyW   = isTruck ? 1.75 : 1.55;

      const body = new THREE.Mesh(
        new THREE.BoxGeometry(bodyW, bodyH, bodyLen),
        new THREE.MeshStandardMaterial({ color: colorHex, metalness: 0.55, roughness: 0.3 })
      );
      body.position.y = bodyH / 2 + 0.25;
      group.add(body);

      if (!isTruck) {
        const cabin = new THREE.Mesh(
          new THREE.BoxGeometry(1.25, 0.5, 1.75),
          new THREE.MeshStandardMaterial({ color: 0x0b101d, metalness: 0.8, roughness: 0.15 })
        );
        cabin.position.set(0, 1.05, -0.15);
        group.add(cabin);

        const wing = new THREE.Mesh(
          new THREE.BoxGeometry(1.5, 0.1, 0.3),
          new THREE.MeshStandardMaterial({ color: accentHex })
        );
        wing.position.set(0, 1.05, 1.55);
        group.add(wing);
      } else {
        const cab = new THREE.Mesh(
          new THREE.BoxGeometry(1.65, 1.1, 1.2),
          new THREE.MeshStandardMaterial({ color: accentHex, metalness: 0.4, roughness: 0.4 })
        );
        cab.position.set(0, 0.8, -1.7);
        group.add(cab);
      }

      const wheelGeo = new THREE.CylinderGeometry(0.32, 0.32, 0.26, 12);
      const wheelMat = new THREE.MeshStandardMaterial({ color: 0x111111 });
      [[-0.78, 0.32, -1.1], [0.78, 0.32, -1.1], [-0.78, 0.32, 1.1], [0.78, 0.32, 1.1]].forEach(([wx, wy, wz]) => {
        const w = new THREE.Mesh(wheelGeo, wheelMat);
        w.rotation.z = Math.PI / 2;
        w.position.set(wx, wy, wz);
        group.add(w);
      });

      const hlGeo = new THREE.BoxGeometry(0.32, 0.16, 0.1);
      const hlMat = new THREE.MeshBasicMaterial({ color: 0xffffcc });
      const tlMat = new THREE.MeshBasicMaterial({ color: 0xff1e42 });
      [-0.52, 0.52].forEach((lx) => {
        const hl = new THREE.Mesh(hlGeo, hlMat);
        hl.position.set(lx, 0.55, -bodyLen / 2 - 0.02);
        const tl = new THREE.Mesh(hlGeo, tlMat);
        tl.position.set(lx, 0.58, bodyLen / 2 + 0.02);
        group.add(hl, tl);
      });

      // Turn signal blinkers for lane-switching traffic
      const blinkGeo = new THREE.BoxGeometry(0.22, 0.2, 0.35);
      const leftBlinkMat = new THREE.MeshBasicMaterial({ color: 0x332200 });
      const rightBlinkMat = new THREE.MeshBasicMaterial({ color: 0x332200 });
      const leftBlink = new THREE.Mesh(blinkGeo, leftBlinkMat);
      leftBlink.position.set(-bodyW / 2 - 0.03, 0.65, bodyLen / 2 - 0.2);
      const rightBlink = new THREE.Mesh(blinkGeo, rightBlinkMat);
      rightBlink.position.set(bodyW / 2 + 0.03, 0.65, bodyLen / 2 - 0.2);
      group.add(leftBlink, rightBlink);
      group.userData.leftBlinkMat = leftBlinkMat;
      group.userData.rightBlinkMat = rightBlinkMat;

      if (isPolice) {
        const barRed = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.16, 0.25), new THREE.MeshBasicMaterial({ color: 0xff1133 }));
        barRed.position.set(-0.25, 1.38, -0.15);
        const barBlue = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.16, 0.25), new THREE.MeshBasicMaterial({ color: 0x0088ff }));
        barBlue.position.set(0.25, 1.38, -0.15);
        group.add(barRed, barBlue);
        group.userData.policeLights = [barRed, barBlue];
      }

      return group;
    }

    let playerCar = null;
    let nitroFlame = null;

    function buildPlayerCar(carIdx = save.selectedCar) {
      if (playerCar) scene.remove(playerCar);
      const cfg = CARS[carIdx];
      playerCar = createCarMesh(cfg.color, cfg.accent, cfg.police, false);
      playerCar.position.set(LANES[1], 0, 0);

      nitroFlame = new THREE.Mesh(
        new THREE.ConeGeometry(0.32, 1.4, 10),
        new THREE.MeshBasicMaterial({ color: 0x00f0ff, transparent: true, opacity: 0.85 })
      );
      nitroFlame.rotation.x = Math.PI / 2;
      nitroFlame.position.set(0, 0.45, 2.35);
      nitroFlame.visible = false;
      playerCar.add(nitroFlame);

      scene.add(playerCar);
    }

    // ==================== ENTITIES ====================
    let trafficList = [];
    let coinList    = [];

    const coinGeo = new THREE.CylinderGeometry(0.55, 0.55, 0.16, 14);
    const coinMat = new THREE.MeshStandardMaterial({ color: 0xffd700, emissive: 0x885500, metalness: 0.7, roughness: 0.2 });

    function clearEntities() {
      trafficList.forEach(t => scene.remove(t.mesh));
      coinList.forEach(c => scene.remove(c));
      trafficList = [];
      coinList    = [];
    }

    // ==================== GAME STATE ====================
    let state = 'menu';
    let targetLane = 1;
    let playerX = LANES[1];
    let tiltGamma = 0;

    let distance = 0;
    let score = 0;
    let runCoins = 0;
    let nitro = 100;
    let isNitro = false;
    let isBraking = false;
    let spawnTimer = 0;
    let coinTimer = 0;
    let msgTimeout = null;

    function showFloatMsg(text) {
      const el = document.getElementById('floatingMsg');
      el.textContent = text;
      el.classList.add('show');
      clearTimeout(msgTimeout);
      msgTimeout = setTimeout(() => el.classList.remove('show'), 850);
    }

    // ==================== DIFFICULTY SPAWNER ====================
    function getDiffParams() {
      const d = save.settings.difficulty;
      if (d === 'insane') {
        return {
          baseSpeed: 64,
          rampRate: 0.011,
          minGap: 0.46,
          baseGap: 0.95,
          switchChance: 0.62,
          oncomingSpeed: 50,
          scoreMult: 3.2
        };
      }
      if (d === 'extreme') {
        return {
          baseSpeed: 54,
          rampRate: 0.0085,
          minGap: 0.56,
          baseGap: 1.15,
          switchChance: 0.45,
          oncomingSpeed: 42,
          scoreMult: 2.3
        };
      }
      // hard
      return {
        baseSpeed: 44,
        rampRate: 0.0065,
        minGap: 0.72,
        baseGap: 1.38,
        switchChance: 0.25,
        oncomingSpeed: 32,
        scoreMult: 1.5
      };
    }

    function spawnWave(dangerLevel) {
      const dp = getDiffParams();
      const isTwoWay = save.settings.mode === 'twoway';

      // Occupy 1 to 3 lanes (always leaving at least 1 clear path)
      const maxBlock = (save.settings.difficulty === 'insane' || dangerLevel >= 3) ? 3 : 2;
      const count = Math.min(maxBlock, 1 + Math.floor(Math.random() * (save.settings.difficulty === 'insane' ? 2.85 : 2.5)));
      const laneIndices = [0, 1, 2, 3].sort(() => Math.random() - 0.5).slice(0, count);

      laneIndices.forEach((laneIdx, idx) => {
        const oncoming = isTwoWay && laneIdx < 2;
        const isTruck = Math.random() < 0.26;
        const colors = [0x3b82f6, 0x10b981, 0xf59e0b, 0xec4899, 0x8b5cf6, 0xe2e8f0];
        const col = colors[Math.floor(Math.random() * colors.length)];
        const mesh = createCarMesh(col, 0x1e293b, false, isTruck);
        mesh.position.set(LANES[laneIdx], 0, -195 - idx * 6.5);
        if (oncoming) mesh.rotation.y = Math.PI;
        scene.add(mesh);

        const canSwitch = !oncoming && Math.random() < dp.switchChance;
        let switchDir = 0;
        if (canSwitch) {
          if (laneIdx === 0) switchDir = 1;
          else if (laneIdx === 3) switchDir = -1;
          else switchDir = Math.random() < 0.5 ? 1 : -1;
        }

        const trafficSpeed = oncoming
          ? dp.oncomingSpeed + dangerLevel * 3.5
          : (dp.baseSpeed * 0.46) + Math.random() * 10 + dangerLevel * 1.5;

        trafficList.push({
          mesh,
          lane: laneIdx,
          targetLane: laneIdx,
          oncoming,
          speed: trafficSpeed,
          halfLen: isTruck ? 2.45 : 1.75,
          nearMissed: false,
          canSwitch,
          switchDir,
          switchTriggered: false,
          blinkTimer: 0
        });
      });
    }

    function spawnCoinLine() {
      const laneIdx = Math.floor(Math.random() * 4);
      const count = 4 + Math.floor(Math.random() * 3);
      for (let i = 0; i < count; i++) {
        const mesh = new THREE.Mesh(coinGeo, coinMat);
        mesh.rotation.x = Math.PI / 2;
        mesh.position.set(LANES[laneIdx], 0.75, -190 - i * 4.5);
        scene.add(mesh);
        coinList.push(mesh);
      }
    }

    // ==================== GAME FLOW ====================
    function startGame() {
      previewCarIdx = save.selectedCar;
      clearEntities();
      buildPlayerCar(save.selectedCar);
      applyEnvironment(save.settings.env);

      targetLane = 1;
      playerX = LANES[1];
      distance = 0;
      score = 0;
      runCoins = 0;
      nitro = 100;
      isNitro = false;
      isBraking = false;
      spawnTimer = 0.35;
      coinTimer = 1.1;

      document.getElementById('menuOverlay').style.display = 'none';
      document.getElementById('gameoverOverlay').style.display = 'none';
      document.getElementById('hud').style.display = 'flex';
      document.getElementById('touchControls').style.display = 'flex';
      document.getElementById('steerGroup').style.visibility = save.settings.control === 'touch' ? 'visible' : 'hidden';

      state = 'playing';
    }

    function triggerGameOver(reason) {
      state = 'gameover';

      save.coins += runCoins;
      if (distance > save.bestDist) save.bestDist = Math.floor(distance);
      persistSave();

      document.getElementById('hud').style.display = 'none';
      document.getElementById('touchControls').style.display = 'none';
      document.getElementById('goReason').textContent = reason;
      document.getElementById('goDist').textContent = `${Math.floor(distance)}m`;
      document.getElementById('goScore').textContent = Math.floor(score).toLocaleString();
      document.getElementById('goCoins').textContent = `+${runCoins}`;
      document.getElementById('goBest').textContent = `${save.bestDist}m`;
      document.getElementById('gameoverOverlay').style.display = 'flex';
    }

    // ==================== MAIN LOOP ====================
    let lastTime = performance.now();

    function animate(now) {
      requestAnimationFrame(animate);
      const dt = Math.min(0.05, (now - lastTime) / 1000);
      lastTime = now;

      if (state === 'menu') {
        if (playerCar) {
          playerCar.position.set(0, 0, 1.5);
          playerCar.rotation.y += dt * 0.7;
          if (playerCar.userData.policeLights) {
            const flash = Math.floor(now / 180) % 2 === 0;
            playerCar.userData.policeLights[0].visible = flash;
            playerCar.userData.policeLights[1].visible = !flash;
          }
        }
        camera.position.set(0, 3.2, 6.2);
        camera.lookAt(0, 0.9, 0);
        renderer.render(scene, camera);
        return;
      }

      if (state !== 'playing') {
        renderer.render(scene, camera);
        return;
      }

      const carCfg = CARS[save.selectedCar];
      const dp = getDiffParams();
      const dangerLevel = 1 + Math.floor(distance / 250);

      let currentSpeed = (dp.baseSpeed * carCfg.speedMult) + Math.min(42, distance * dp.rampRate);

      if (isNitro && nitro > 2) {
        currentSpeed *= 1.36;
        nitro = Math.max(0, nitro - 28 * dt);
        nitroFlame.visible = true;
        nitroFlame.scale.y = 0.85 + Math.random() * 0.45;
      } else {
        isNitro = false;
        nitroFlame.visible = false;
        nitro = Math.min(100, nitro + 7 * dt);
      }

      if (isBraking && !isNitro) {
        currentSpeed *= 0.55;
      }

      const distDelta = currentSpeed * dt;
      distance += distDelta;
      score += distDelta * dp.scoreMult;

      // Steering
      let desiredX = LANES[targetLane];
      if (save.settings.control === 'tilt') {
        desiredX = Math.max(-4.7, Math.min(4.7, (tiltGamma / 26) * 4.7));
      }
      const prevX = playerX;
      playerX += (desiredX - playerX) * Math.min(1, 13.5 * carCfg.gripMult * dt);
      playerCar.position.set(playerX, 0, 0);
      playerCar.rotation.y = 0;
      playerCar.rotation.z = -(playerX - prevX) * 0.45;

      if (playerCar.userData.policeLights) {
        const flash = Math.floor(now / 140) % 2 === 0;
        playerCar.userData.policeLights[0].visible = flash;
        playerCar.userData.policeLights[1].visible = !flash;
      }

      // Scroll road
      dashGroup.children.forEach(d => {
        d.position.z += distDelta;
        if (d.position.z > 15) d.position.z -= 270;
      });
      poleGroup.children.forEach(p => {
        p.position.z += distDelta;
        if (p.position.z > 15) p.position.z -= 260;
      });
      if (rainSystem.visible) {
        const pos = rainSystem.geometry.attributes.position.array;
        for (let i = 0; i < rainCount; i++) {
          pos[i * 3 + 1] -= 24 * dt;
          pos[i * 3 + 2] += distDelta * 0.7;
          if (pos[i * 3 + 1] < 0) pos[i * 3 + 1] = 14;
          if (pos[i * 3 + 2] > 12) pos[i * 3 + 2] = -85;
        }
        rainSystem.geometry.attributes.position.needsUpdate = true;
      }

      // Spawn waves
      spawnTimer -= dt;
      if (spawnTimer <= 0) {
        spawnWave(dangerLevel);
        spawnTimer = Math.max(dp.minGap, dp.baseGap - dangerLevel * 0.075);
      }

      coinTimer -= dt;
      if (coinTimer <= 0) {
        spawnCoinLine();
        coinTimer = 1.7 + Math.random() * 1.1;
      }

      // Update Traffic
      for (let i = trafficList.length - 1; i >= 0; i--) {
        const t = trafficList[i];
        const relSpeed = t.oncoming ? (currentSpeed + t.speed) : (currentSpeed - t.speed);
        t.mesh.position.z += relSpeed * dt;

        // Blinker + Lane Shift AI
        if (t.canSwitch && !t.switchTriggered && t.mesh.position.z > -74 && t.mesh.position.z < -26) {
          const desiredLane = t.lane + t.switchDir;
          if (desiredLane >= 0 && desiredLane <= 3) {
            const blocked = trafficList.some(other =>
              other !== t && other.targetLane === desiredLane && Math.abs(other.mesh.position.z - t.mesh.position.z) < 14
            );
            if (!blocked) {
              t.switchTriggered = true;
              t.blinkTimer = 0.5;
            }
          }
        }

        if (t.switchTriggered) {
          if (t.blinkTimer > 0) {
            t.blinkTimer -= dt;
            const on = Math.floor(now / 85) % 2 === 0;
            const mat = t.switchDir < 0 ? t.mesh.userData.leftBlinkMat : t.mesh.userData.rightBlinkMat;
            mat.color.setHex(on ? 0xffaa00 : 0x332200);
          } else {
            t.targetLane = t.lane + t.switchDir;
            const targetX = LANES[t.targetLane];
            t.mesh.position.x += (targetX - t.mesh.position.x) * Math.min(1, 6.0 * dt);
          }
        }

        const dx = Math.abs(t.mesh.position.x - playerX);
        const dz = Math.abs(t.mesh.position.z);

        if (dx < 1.46 && dz < (t.halfLen + 1.55)) {
          triggerGameOver(t.oncoming ? 'Head-on collision in Two-Way traffic!' : 'Crashed into highway traffic!');
          return;
        }

        if (!t.nearMissed && t.mesh.position.z > 1.8 && t.mesh.position.z < 6.0 && dx < 2.65) {
          t.nearMissed = true;
          score += 50;
          nitro = Math.min(100, nitro + 15);
          showFloatMsg('🔥 NEAR MISS! +50');
        }

        if (t.mesh.position.z > 24) {
          scene.remove(t.mesh);
          trafficList.splice(i, 1);
        }
      }

      // Update Coins
      for (let i = coinList.length - 1; i >= 0; i--) {
        const c = coinList[i];
        c.position.z += distDelta;
        c.rotation.y += dt * 3.5;

        if (Math.abs(c.position.x - playerX) < 1.45 && Math.abs(c.position.z) < 2.1) {
          runCoins += 1;
          score += 25;
          scene.remove(c);
          coinList.splice(i, 1);
          continue;
        }
        if (c.position.z > 18) {
          scene.remove(c);
          coinList.splice(i, 1);
        }
      }

      // Camera & HUD
      camera.fov = isNitro ? 69 : 62;
      camera.updateProjectionMatrix();
      camera.position.set(playerX * 0.55, 4.35, 8.1);
      camera.lookAt(playerX * 0.35, 1.1, -15);

      document.getElementById('hudDist').textContent = `${Math.floor(distance)}m`;
      document.getElementById('hudScore').textContent = Math.floor(score).toLocaleString();
      document.getElementById('hudSpeed').textContent = `${Math.round(currentSpeed * 3.1)} KM/H`;
      document.getElementById('hudDanger').textContent = `LVL ${dangerLevel} • ${save.settings.difficulty.toUpperCase()}`;
      document.getElementById('hudCoins').textContent = (save.coins + runCoins).toLocaleString();
      document.getElementById('hudNitroPct').textContent = `${Math.round(nitro)}%`;
      document.getElementById('nitroFill').style.width = `${nitro}%`;

      renderer.render(scene, camera);
    }

    // ==================== MENU UI BINDINGS ====================
    let previewCarIdx = save.selectedCar;

    function updateCarUI() {
      document.getElementById('menuCoins').textContent = save.coins.toLocaleString();
      const car = CARS[previewCarIdx];
      const unlocked = save.unlockedCars[previewCarIdx];
      const equipped = save.selectedCar === previewCarIdx;

      document.getElementById('carNameDisplay').textContent = car.name;
      document.getElementById('carStatsDisplay').textContent = `SPD ${Math.round(car.speedMult * 100)}% • GRIP ${Math.round(car.gripMult * 100)}%`;
      document.getElementById('carDescDisplay').textContent = car.desc;

      const actBtn = document.getElementById('carActionBtn');
      if (equipped) {
        actBtn.textContent = '✅ EQUIPPED';
        actBtn.className = 'small-btn primary';
      } else if (unlocked) {
        actBtn.textContent = 'SELECT CAR';
        actBtn.className = 'small-btn primary';
      } else {
        actBtn.textContent = `UNLOCK (${car.price} 🪙)`;
        actBtn.className = 'small-btn buy';
      }
    }

    document.getElementById('prevCar').onclick = () => {
      previewCarIdx = (previewCarIdx - 1 + CARS.length) % CARS.length;
      buildPlayerCar(previewCarIdx);
      updateCarUI();
    };
    document.getElementById('nextCar').onclick = () => {
      previewCarIdx = (previewCarIdx + 1) % CARS.length;
      buildPlayerCar(previewCarIdx);
      updateCarUI();
    };
    document.getElementById('carActionBtn').onclick = () => {
      const car = CARS[previewCarIdx];
      if (save.unlockedCars[previewCarIdx]) {
        save.selectedCar = previewCarIdx;
        persistSave();
        updateCarUI();
      } else if (save.coins >= car.price) {
        save.coins -= car.price;
        save.unlockedCars[previewCarIdx] = true;
        save.selectedCar = previewCarIdx;
        persistSave();
        updateCarUI();
      }
    };

    function bindChipGroup(containerId, settingKey, onChange) {
      const chips = document.querySelectorAll(`#${containerId} .chip`);
      chips.forEach(ch => {
        ch.classList.toggle('active', ch.dataset.val === save.settings[settingKey]);
        ch.onclick = async () => {
          if (settingKey === 'control' && ch.dataset.val === 'tilt') {
            if (typeof DeviceOrientationEvent !== 'undefined' && typeof DeviceOrientationEvent.requestPermission === 'function') {
              try { await DeviceOrientationEvent.requestPermission(); } catch (e) {}
            }
          }
          chips.forEach(c => c.classList.remove('active'));
          ch.classList.add('active');
          save.settings[settingKey] = ch.dataset.val;
          persistSave();
          if (onChange) onChange(ch.dataset.val);
        };
      });
    }

    function updateStartLabel(diff) {
      const map = {
        hard: '⚡ START HARD RACE',
        extreme: '🔥 START EXTREME RACE',
        insane: '☠️ START INSANE RACE'
      };
      document.getElementById('btnStart').textContent = map[diff] || '🔥 START RACE';
    }
    updateStartLabel(save.settings.difficulty);

    bindChipGroup('diffChips', 'difficulty', updateStartLabel);
    bindChipGroup('modeChips', 'mode');
    bindChipGroup('envChips', 'env', (val) => applyEnvironment(val));
    bindChipGroup('ctrlChips', 'control');

    window.addEventListener('deviceorientation', (e) => {
      if (e.gamma !== null) tiltGamma = e.gamma;
    });

    function shiftLane(dir) {
      if (state !== 'playing') return;
      targetLane = Math.max(0, Math.min(3, targetLane + dir));
    }

    const btnLeft = document.getElementById('btnLeft');
    const btnRight = document.getElementById('btnRight');
    const btnNitro = document.getElementById('btnNitro');
    const btnBrake = document.getElementById('btnBrake');

    btnLeft.addEventListener('touchstart', (e) => { e.preventDefault(); btnLeft.classList.add('pressed'); shiftLane(-1); });
    btnLeft.addEventListener('touchend', () => btnLeft.classList.remove('pressed'));
    btnLeft.addEventListener('mousedown', () => shiftLane(-1));

    btnRight.addEventListener('touchstart', (e) => { e.preventDefault(); btnRight.classList.add('pressed'); shiftLane(1); });
    btnRight.addEventListener('touchend', () => btnRight.classList.remove('pressed'));
    btnRight.addEventListener('mousedown', () => shiftLane(1));

    btnNitro.addEventListener('touchstart', (e) => { e.preventDefault(); btnNitro.classList.add('pressed'); isNitro = true; });
    btnNitro.addEventListener('touchend', () => { btnNitro.classList.remove('pressed'); isNitro = false; });
    btnNitro.addEventListener('mousedown', () => { isNitro = true; });
    btnNitro.addEventListener('mouseup', () => { isNitro = false; });

    btnBrake.addEventListener('touchstart', (e) => { e.preventDefault(); btnBrake.classList.add('pressed'); isBraking = true; });
    btnBrake.addEventListener('touchend', () => { btnBrake.classList.remove('pressed'); isBraking = false; });
    btnBrake.addEventListener('mousedown', () => { isBraking = true; });
    btnBrake.addEventListener('mouseup', () => { isBraking = false; });

    window.addEventListener('keydown', (e) => {
      if (e.key === 'ArrowLeft' || e.key === 'a') shiftLane(-1);
      if (e.key === 'ArrowRight' || e.key === 'd') shiftLane(1);
      if (e.key === 'ArrowUp' || e.key === ' ') isNitro = true;
      if (e.key === 'ArrowDown' || e.key === 's') isBraking = true;
    });
    window.addEventListener('keyup', (e) => {
      if (e.key === 'ArrowUp' || e.key === ' ') isNitro = false;
      if (e.key === 'ArrowDown' || e.key === 's') isBraking = false;
    });

    document.getElementById('btnStart').onclick = startGame;
    document.getElementById('btnRetry').onclick = startGame;
    document.getElementById('btnGoMenu').onclick = () => {
      state = 'menu';
      previewCarIdx = save.selectedCar;
      clearEntities();
      buildPlayerCar(save.selectedCar);
      document.getElementById('gameoverOverlay').style.display = 'none';
      document.getElementById('menuOverlay').style.display = 'flex';
      updateCarUI();
    };

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    // Boot
    applyEnvironment(save.settings.env);
    buildPlayerCar(save.selectedCar);
    updateCarUI();
    requestAnimationFrame(animate);
  </script>
</body>
</html>
