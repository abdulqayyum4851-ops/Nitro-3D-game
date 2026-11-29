<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Nitro Highway 3D: Pro Mobile Edition</title>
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
      background: #050811;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      color: #fff;
    }
    canvas { display: block; width: 100vw; height: 100vh; }

    /* Top Compact Mobile HUD */
    #hud-top {
      position: fixed;
      top: 10px;
      left: 50%;
      transform: translateX(-50%);
      width: min(95vw, 500px);
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: linear-gradient(135deg, rgba(10, 16, 32, 0.88), rgba(20, 32, 58, 0.88));
      border: 1px solid rgba(0, 229, 255, 0.3);
      border-radius: 14px;
      padding: 8px 14px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.6);
      backdrop-filter: blur(8px);
      z-index: 10;
    }
    .stat-box { text-align: center; min-width: 54px; }
    .stat-val {
      font-size: 18px;
      font-weight: 900;
      color: #ffffff;
      line-height: 1.1;
    }
    .stat-lbl {
      font-size: 9px;
      text-transform: uppercase;
      color: #80d8ff;
      font-weight: 700;
      letter-spacing: 0.6px;
    }
    .divider {
      width: 1px;
      height: 24px;
      background: rgba(255, 255, 255, 0.16);
    }
    #combo-badge {
      background: linear-gradient(135deg, #ff9100, #ff1744);
      color: #fff;
      font-weight: 900;
      font-size: 13px;
      padding: 4px 9px;
      border-radius: 8px;
      box-shadow: 0 0 12px rgba(255, 61, 0, 0.5);
      transition: transform 0.15s;
    }
    #sound-btn {
      background: rgba(255, 255, 255, 0.1);
      border: 1px solid rgba(255, 255, 255, 0.25);
      color: #fff;
      width: 34px;
      height: 34px;
      border-radius: 10px;
      font-size: 16px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
    }

    /* Nitro & Shield Status Bars */
    #bars-wrap {
      position: fixed;
      top: 64px;
      left: 50%;
      transform: translateX(-50%);
      width: min(76vw, 280px);
      display: flex;
      flex-direction: column;
      gap: 5px;
      z-index: 10;
    }
    .bar-bg {
      width: 100%;
      height: 9px;
      background: rgba(8, 14, 26, 0.85);
      border: 1px solid rgba(0, 229, 255, 0.35);
      border-radius: 10px;
      padding: 1.5px;
    }
    #nitro-bar {
      height: 100%;
      width: 100%;
      border-radius: 8px;
      background: linear-gradient(90deg, #00b0ff, #00e5ff, #76ff03);
      box-shadow: 0 0 10px #00e5ff;
    }
    #shield-wrap { display: none; border-color: rgba(118, 255, 3, 0.5); }
    #shield-bar {
      height: 100%;
      width: 100%;
      border-radius: 8px;
      background: linear-gradient(90deg, #00e676, #b2ff59);
    }

    /* Floating Callout */
    #callout {
      position: fixed;
      top: 24%;
      left: 50%;
      transform: translate(-50%, -50%) scale(0.7);
      font-size: 26px;
      font-weight: 900;
      font-style: italic;
      color: #00e5ff;
      text-shadow: 0 4px 18px rgba(0, 0, 0, 0.9);
      opacity: 0;
      pointer-events: none;
      transition: all 0.2s cubic-bezier(0.18, 0.89, 0.32, 1.28);
      z-index: 20;
      text-align: center;
      white-space: nowrap;
    }
    #callout.show {
      opacity: 1;
      transform: translate(-50%, -50%) scale(1);
    }

    /* ERGONOMIC MOBILE THUMB CONTROLS */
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

    /* Left Thumb: Wide Slide-Capable Steering Pad */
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
    .steer-arrow {
      font-size: 26px;
      font-weight: 900;
      color: rgba(255, 255, 255, 0.85);
      pointer-events: none;
      transition: transform 0.1s, color 0.1s;
    }
    .steer-arrow.active {
      color: #00e5ff;
      transform: scale(1.25);
    }
    #steer-thumb-dot {
      position: absolute;
      width: 34px;
      height: 34px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(0, 229, 255, 0.65), transparent 70%);
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.12s;
    }

    /* Right Thumb: Large Nitro & Brake Pedals */
    .pedal-group {
      pointer-events: auto;
      display: flex;
      gap: 10px;
      align-items: flex-end;
    }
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
    .pedal-btn span {
      font-size: 10px;
      font-weight: 700;
      opacity: 0.8;
    }
    #btn-brake {
      width: 72px;
      background: linear-gradient(180deg, rgba(213, 0, 0, 0.35), rgba(120, 0, 0, 0.55));
      border: 2px solid rgba(255, 82, 82, 0.55);
      font-size: 13px;
    }
    #btn-brake.pressed {
      background: #ff1744;
      transform: scale(0.93);
    }
    #btn-nitro {
      width: 92px;
      background: linear-gradient(180deg, rgba(0, 176, 255, 0.42), rgba(0, 110, 200, 0.62));
      border: 2px solid #00e5ff;
      font-size: 15px;
      letter-spacing: 0.5px;
    }
    #btn-nitro.pressed {
      background: linear-gradient(135deg, #00e5ff, #00b0ff);
      color: #04101c;
      box-shadow: 0 0 26px #00e5ff;
      transform: scale(0.93);
    }

    @media (max-width: 390px) {
      #steer-pad { width: 150px; height: 80px; }
      #btn-nitro { width: 82px; height: 80px; font-size: 14px; }
      #btn-brake { width: 64px; height: 80px; font-size: 12px; }
    }

    /* Garage & Start Overlay */
    #overlay {
      position: fixed;
      inset: 0;
      background: radial-gradient(circle at center, rgba(10, 18, 38, 0.72), rgba(4, 7, 15, 0.94));
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-end;
      padding: 18px 16px max(24px, env(safe-area-inset-bottom));
      z-index: 30;
      text-align: center;
    }
    #overlay h1 {
      font-size: clamp(26px, 6vw, 44px);
      font-weight: 900;
      font-style: italic;
      background: linear-gradient(90deg, #00e5ff, #40c4ff, #ff1744);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 4px;
    }
    #modal-sub {
      color: #cfd8dc;
      font-size: 13px;
      margin-bottom: 14px;
    }

    /* Car Selector Cards */
    .garage-row {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      width: min(94vw, 440px);
      margin-bottom: 12px;
    }
    .car-card {
      background: rgba(16, 28, 54, 0.85);
      border: 1.5px solid rgba(255, 255, 255, 0.18);
      border-radius: 14px;
      padding: 10px 6px;
      cursor: pointer;
      transition: 0.15s;
    }
    .car-card.selected {
      border-color: #00e5ff;
      background: rgba(0, 176, 255, 0.22);
      box-shadow: 0 0 16px rgba(0, 229, 255, 0.35);
    }
    .car-name {
      font-size: 12px;
      font-weight: 800;
      color: #fff;
      margin-bottom: 3px;
    }
    .car-perk {
      font-size: 10px;
      color: #80d8ff;
      font-weight: 600;
    }

    /* Mode Selector Pills */
    .mode-row {
      display: flex;
      gap: 10px;
      width: min(94vw, 440px);
      margin-bottom: 16px;
    }
    .mode-btn {
      flex: 1;
      padding: 10px 8px;
      border-radius: 12px;
      background: rgba(255, 255, 255, 0.08);
      border: 1.5px solid rgba(255, 255, 255, 0.2);
      color: #cfd8dc;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
    }
    .mode-btn.selected {
      background: rgba(255, 171, 0, 0.22);
      border-color: #ffab00;
      color: #ffd54f;
    }

    #start-btn {
      width: min(94vw, 440px);
      background: linear-gradient(135deg, #00e5ff, #2979ff);
      color: #040c18;
      border: none;
      padding: 16px;
      font-size: 18px;
      font-weight: 900;
      border-radius: 16px;
      cursor: pointer;
      box-shadow: 0 10px 28px rgba(0, 229, 255, 0.45);
    }
    #start-btn:active { transform: scale(0.97); }
  </style>
</head>
<body>

  <div id="hud-top">
    <div class="stat-box">
      <div class="stat-val" id="score-val">0</div>
      <div class="stat-lbl">Score</div>
    </div>
    <div class="divider"></div>
    <div id="combo-badge">1x</div>
    <div class="divider"></div>
    <div class="stat-box">
      <div class="stat-val" id="speed-val">135</div>
      <div class="stat-lbl">KM/H</div>
    </div>
    <div class="divider"></div>
    <div class="stat-box">
      <div class="stat-val" id="coins-val">0</div>
      <div class="stat-lbl">Coins</div>
    </div>
    <button id="sound-btn" onclick="toggleSound()">🔊</button>
  </div>

  <div id="bars-wrap">
    <div class="bar-bg"><div id="nitro-bar"></div></div>
    <div class="bar-bg" id="shield-wrap"><div id="shield-bar"></div></div>
  </div>

  <div id="callout">NEAR MISS! +250</div>

  <!-- Mobile Ergonomic Controls -->
  <div id="controls">
    <div id="steer-pad">
      <div class="steer-arrow" id="arr-left">◀</div>
      <div id="steer-thumb-dot"></div>
      <div class="steer-arrow" id="arr-right">▶</div>
    </div>

    <div class="pedal-group">
      <button class="pedal-btn" id="btn-brake">BRAKE<span>SLOW</span></button>
      <button class="pedal-btn" id="btn-nitro">NITRO<span>BOOST</span></button>
    </div>
  </div>

  <!-- Garage & Mode Overlay -->
  <div id="overlay">
    <h1 id="modal-title">NITRO HIGHWAY PRO</h1>
    <p id="modal-sub">Left pad par thumb slide/tap karein • Right se Nitro dabaye rakhein</p>

    <div class="garage-row">
      <div class="car-card selected" id="car-0" onclick="selectCar(0)">
        <div class="car-name">VIPER GT</div>
        <div class="car-perk">Balanced Grip</div>
      </div>
      <div class="car-card" id="car-1" onclick="selectCar(1)">
        <div class="car-name">POLICE GT</div>
        <div class="car-perk">+35% Nitro Tank</div>
      </div>
      <div class="car-card" id="car-2" onclick="selectCar(2)">
        <div class="car-name">APEX GOLD</div>
        <div class="car-perk">Max Top Speed</div>
      </div>
    </div>

    <div class="mode-row">
      <button class="mode-btn selected" id="mode-oneway" onclick="selectMode('ONEWAY')">ONE-WAY HIGHWAY</button>
      <button class="mode-btn" id="mode-twoway" onclick="selectMode('TWOWAY')">TWO-WAY (2X BONUS)</button>
    </div>

    <button id="start-btn" onclick="startGame()">START RACE</button>
  </div>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script>
    // --- SYNTHESIZED WEB AUDIO ENGINE (NO EXTERNAL FILES NEEDED) ---
    let audioCtx = null;
    let soundEnabled = true;
    let engineOsc = null;
    let engineGain = null;

    function initAudio() {
      if (!soundEnabled) return;
      if (!audioCtx) {
        const AudioContext = window.AudioContext || window.webkitAudioContext;
        audioCtx = new AudioContext();
        engineOsc = audioCtx.createOscillator();
        engineGain = audioCtx.createGain();
        engineOsc.type = 'sawtooth';
        engineOsc.frequency.value = 55;
        engineGain.gain.value = 0.0;

        const filter = audioCtx.createBiquadFilter();
        filter.type = 'lowpass';
        filter.frequency.value = 220;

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

    function playTone(freqStart, freqEnd, duration, type = 'sine', vol = 0.14) {
      if (!soundEnabled || !audioCtx) return;
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = type;
      osc.frequency.setValueAtTime(freqStart, audioCtx.currentTime);
      osc.frequency.exponentialRampToValueAtTime(freqEnd, audioCtx.currentTime + duration);
      gain.gain.setValueAtTime(vol, audioCtx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start();
      osc.stop(audioCtx.currentTime + duration);
    }

    // --- THREE.JS SCENE SETUP ---
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x060b19);
    scene.fog = new THREE.FogExp2(0x060b19, 0.0085);

    const camera = new THREE.PerspectiveCamera(58, window.innerWidth / window.innerHeight, 0.1, 260);
    camera.position.set(0, 3.4, 7.8);
    camera.lookAt(0, 1.0, -12);

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    document.body.appendChild(renderer.domElement);

    const hemiLight = new THREE.HemisphereLight(0x64b5f6, 0x0d1326, 0.9);
    scene.add(hemiLight);

    const dirLight = new THREE.DirectionalLight(0xbbdefb, 1.15);
    dirLight.position.set(18, 32, 16);
    dirLight.castShadow = true;
    scene.add(dirLight);

    // --- ROAD TEXTURE ---
    function createRoadTexture(isTwoWay) {
      const canvas = document.createElement('canvas');
      canvas.width = 512;
      canvas.height = 512;
      const ctx = canvas.getContext('2d');

      ctx.fillStyle = '#171b26';
      ctx.fillRect(0, 0, 512, 512);

      for (let i = 0; i < 3500; i++) {
        ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,255,255,0.03)' : 'rgba(0,0,0,0.08)';
        ctx.fillRect(Math.random() * 512, Math.random() * 512, 2, 2);
      }

      // Edge Lines
      ctx.fillStyle = '#ffab00';
      ctx.fillRect(16, 0, 8, 512);
      ctx.fillRect(488, 0, 8, 512);

      // Center Divider (Double Yellow in Two-Way Mode)
      if (isTwoWay) {
        ctx.fillStyle = '#ffab00';
        ctx.fillRect(249, 0, 5, 512);
        ctx.fillRect(258, 0, 5, 512);
      } else {
        ctx.fillStyle = '#eceff1';
        ctx.fillRect(252, 30, 8, 190);
        ctx.fillRect(252, 286, 8, 190);
      }

      // Outer Lane Dashes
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
    const roadMesh = new THREE.Mesh(
      new THREE.PlaneGeometry(12.4, 280),
      new THREE.MeshStandardMaterial({ map: roadTex, roughness: 0.65, metalness: 0.15 })
    );
    roadMesh.rotation.x = -Math.PI / 2;
    roadMesh.position.z = -115;
    roadMesh.receiveShadow = true;
    scene.add(roadMesh);

    const groundMesh = new THREE.Mesh(
      new THREE.PlaneGeometry(240, 280),
      new THREE.MeshStandardMaterial({ color: 0x070d1a, roughness: 0.95 })
    );
    groundMesh.rotation.x = -Math.PI / 2;
    groundMesh.position.set(0, -0.05, -115);
    scene.add(groundMesh);

    const railMat = new THREE.MeshStandardMaterial({ color: 0x78909c, metalness: 0.7, roughness: 0.3 });
    [-6.4, 6.4].forEach(rx => {
      const rail = new THREE.Mesh(new THREE.BoxGeometry(0.25, 0.55, 280), railMat);
      rail.position.set(rx, 0.55, -115);
      scene.add(rail);
    });

    const streetLights = [];
    const poleMat = new THREE.MeshStandardMaterial({ color: 0x455a64 });
    const bulbMat = new THREE.MeshBasicMaterial({ color: 0x80d8ff });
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
        group.position.set(sx, 0, z);
        scene.add(group);
        streetLights.push(group);
      });
    }

    // --- PLAYER CAR & GARAGE CONFIGS ---
    const carConfigs = [
      { name: 'VIPER GT', color: 0xff1744, cruiseSpeed: 40, nitroSpeed: 82, steerSpeed: 12.5, nitroDrain: 30, isPolice: false },
      { name: 'POLICE GT', color: 0x111726, cruiseSpeed: 42, nitroSpeed: 86, steerSpeed: 13.0, nitroDrain: 21, isPolice: true },
      { name: 'APEX GOLD', color: 0xffb300, cruiseSpeed: 46, nitroSpeed: 94, steerSpeed: 14.2, nitroDrain: 28, isPolice: false }
    ];
    let selectedCarIdx = 0;
    let gameMode = 'ONEWAY';

    const playerCar = new THREE.Group();
    const carBodyMat = new THREE.MeshStandardMaterial({ color: 0xff1744, metalness: 0.68, roughness: 0.2 });
    const glassMat = new THREE.MeshStandardMaterial({ color: 0x0a1220, metalness: 0.9, roughness: 0.1 });
    const wheelMat = new THREE.MeshStandardMaterial({ color: 0x111111, roughness: 0.7 });
    const rimMat = new THREE.MeshStandardMaterial({ color: 0xe0e0e0, metalness: 0.8 });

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

    // Police Siren Lightbar (visible only for Police GT)
    const sirenGroup = new THREE.Group();
    const sirenRed = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.14, 0.22), new THREE.MeshBasicMaterial({ color: 0xff1744 }));
    sirenRed.position.set(-0.28, 1.32, -0.2);
    const sirenBlue = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.14, 0.22), new THREE.MeshBasicMaterial({ color: 0x2979ff }));
    sirenBlue.position.set(0.28, 1.32, -0.2);
    sirenGroup.add(sirenRed, sirenBlue);
    sirenGroup.visible = false;
    playerCar.add(sirenGroup);

    // GT Spoiler
    const wing = new THREE.Mesh(new THREE.BoxGeometry(1.85, 0.08, 0.35), carBodyMat);
    wing.position.set(0, 1.05, 1.85);
    [-0.65, 0.65].forEach(wx => {
      const strut = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.3, 0.2), glassMat);
      strut.position.set(wx, 0.9, 1.85);
      playerCar.add(strut);
    });
    playerCar.add(wing);

    // Lights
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

    // Twin Nitro Flames
    const flameMat = new THREE.MeshBasicMaterial({ color: 0x00e5ff, transparent: true, opacity: 0.9 });
    const flameL = new THREE.Mesh(new THREE.ConeGeometry(0.14, 1.15, 10), flameMat);
    flameL.rotation.x = Math.PI / 2;
    flameL.position.set(-0.42, 0.36, 2.55);
    const flameR = flameL.clone();
    flameR.position.x = 0.42;
    flameL.visible = flameR.visible = false;
    playerCar.add(flameL, flameR);

    // Energy Shield Dome
    const shieldBubble = new THREE.Mesh(
      new THREE.SphereGeometry(2.45, 24, 16),
      new THREE.MeshBasicMaterial({ color: 0x00e676, transparent: true, opacity: 0.24, wireframe: true })
    );
    shieldBubble.position.y = 0.7;
    shieldBubble.visible = false;
    playerCar.add(shieldBubble);

    // Wheels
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

    function selectCar(idx) {
      selectedCarIdx = idx;
      [0, 1, 2].forEach(i => document.getElementById(`car-${i}`).classList.toggle('selected', i === idx));
      const cfg = carConfigs[idx];
      carBodyMat.color.setHex(cfg.color);
      sirenGroup.visible = cfg.isPolice;
    }

    function selectMode(mode) {
      gameMode = mode;
      document.getElementById('mode-oneway').classList.toggle('selected', mode === 'ONEWAY');
      document.getElementById('mode-twoway').classList.toggle('selected', mode === 'TWOWAY');
      roadTex.dispose();
      roadTex = createRoadTexture(mode === 'TWOWAY');
      roadMesh.material.map = roadTex;
      roadMesh.material.needsUpdate = true;
    }

    // --- TRAFFIC & COLLECTIBLES ---
    const lanes = [-4.2, -1.4, 1.4, 4.2];
    const trafficCars = [];
    const collectibles = [];
    const trafficColors = [0x2979ff, 0xffab00, 0x00e676, 0xe0e0e0, 0xaa00ff, 0x00b0ff];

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
          new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.4 })
        );
        cab.position.set(0, h * 0.45 + 0.28, -l * 0.36);
        group.add(cab);
      }

      // Lights (White Headlights if oncoming, Red Taillights if same-way)
      const lightMat = isOncoming ? headLightMat : tailLightMat;
      [-w * 0.32, w * 0.32].forEach(tx => {
        const light = new THREE.Mesh(new THREE.BoxGeometry(0.38, 0.16, 0.08), lightMat);
        light.position.set(tx, 0.65, l * 0.5 + 0.02);
        group.add(light);
      });

      if (isOncoming) group.rotation.y = Math.PI;
      group.position.set(lanes[laneIdx], 0, -185);
      scene.add(group);

      trafficCars.push({
        mesh: group,
        laneIdx,
        w,
        l,
        isOncoming,
        speed: isOncoming ? -(22 + Math.random() * 8) : (isTruck ? 18 : (22 + Math.random() * 10)),
        nearMissed: false
      });

      // Spawn Coin or Power-Up in a safe open lane
      if (Math.random() < 0.55) {
        const safeLanes = freeLanes.filter(i => i !== laneIdx);
        if (safeLanes.length > 0) {
          const itemLane = safeLanes[Math.floor(Math.random() * safeLanes.length)];
          const roll = Math.random();
          let kind = 'COIN';
          if (roll > 0.88) kind = 'SHIELD';
          else if (roll > 0.74) kind = 'NITRO';

          let mesh;
          if (kind === 'COIN') {
            mesh = new THREE.Mesh(
              new THREE.CylinderGeometry(0.45, 0.45, 0.14, 16),
              new THREE.MeshStandardMaterial({ color: 0xffd600, emissive: 0xff8f00, emissiveIntensity: 0.5, metalness: 0.8 })
            );
            mesh.rotation.z = Math.PI / 2;
          } else if (kind === 'SHIELD') {
            mesh = new THREE.Mesh(
              new THREE.OctahedronGeometry(0.55, 1),
              new THREE.MeshBasicMaterial({ color: 0x00e676, wireframe: true })
            );
          } else {
            mesh = new THREE.Mesh(
              new THREE.OctahedronGeometry(0.52, 0),
              new THREE.MeshBasicMaterial({ color: 0x00e5ff })
            );
          }
          mesh.position.set(lanes[itemLane], 0.85, -185);
          scene.add(mesh);
          collectibles.push({ mesh, kind });
        }
      }
    }

    // --- GAME STATE & MOBILE TOUCH CONTROLLER ---
    let state = 'MENU';
    let playerX = 0;
    let steerInput = 0; // Smooth -1 to +1
    let speed = 40;
    let nitro = 100;
    let shieldTimer = 0;
    let score = 0;
    let coins = 0;
    let combo = 1;
    let comboTimer = 0;
    let spawnTimer = 0;

    const keys = { left: false, right: false, down: false, nitro: false };

    function showCallout(text, color = '#00e5ff') {
      const el = document.getElementById('callout');
      el.textContent = text;
      el.style.color = color;
      el.classList.add('show');
      clearTimeout(el._t);
      el._t = setTimeout(() => el.classList.remove('show'), 1050);
    }

    // --- ERGONOMIC SLIDE-CAPABLE STEERING PAD ---
    const steerPad = document.getElementById('steer-pad');
    const thumbDot = document.getElementById('steer-thumb-dot');
    const arrLeft = document.getElementById('arr-left');
    const arrRight = document.getElementById('arr-right');
    let steerTouchId = null;

    function updateSteerFromClientX(clientX) {
      const rect = steerPad.getBoundingClientRect();
      const relX = (clientX - rect.left) / rect.width; // 0 to 1
      const norm = THREE.MathUtils.clamp((relX - 0.5) * 2.3, -1, 1);
      steerInput = Math.abs(norm) < 0.08 ? 0 : norm;

      thumbDot.style.opacity = '1';
      thumbDot.style.left = `${THREE.MathUtils.clamp(relX * 100, 12, 88)}%`;
      arrLeft.classList.toggle('active', steerInput < -0.12);
      arrRight.classList.toggle('active', steerInput > 0.12);
    }

    function resetSteerPad() {
      steerTouchId = null;
      steerInput = 0;
      thumbDot.style.opacity = '0';
      arrLeft.classList.remove('active');
      arrRight.classList.remove('active');
    }

    steerPad.addEventListener('touchstart', (e) => {
      e.preventDefault();
      initAudio();
      const t = e.changedTouches[0];
      steerTouchId = t.identifier;
      updateSteerFromClientX(t.clientX);
    }, { passive: false });

    steerPad.addEventListener('touchmove', (e) => {
      e.preventDefault();
      for (let i = 0; i < e.changedTouches.length; i++) {
        if (e.changedTouches[i].identifier === steerTouchId) {
          updateSteerFromClientX(e.changedTouches[i].clientX);
        }
      }
    }, { passive: false });

    steerPad.addEventListener('touchend', (e) => {
      for (let i = 0; i < e.changedTouches.length; i++) {
        if (e.changedTouches[i].identifier === steerTouchId) resetSteerPad();
      }
    });
    steerPad.addEventListener('touchcancel', resetSteerPad);

    // Mouse support for testing steering pad on PC
    let mouseSteerDown = false;
    steerPad.addEventListener('mousedown', (e) => { mouseSteerDown = true; updateSteerFromClientX(e.clientX); });
    window.addEventListener('mousemove', (e) => { if (mouseSteerDown) updateSteerFromClientX(e.clientX); });
    window.addEventListener('mouseup', () => { if (mouseSteerDown) { mouseSteerDown = false; resetSteerPad(); } });

    // Right Thumb Pedals (Multi-touch independent)
    function bindPedal(id, keyName) {
      const btn = document.getElementById(id);
      const onStart = (e) => {
        e.preventDefault();
        initAudio();
        keys[keyName] = true;
        btn.classList.add('pressed');
      };
      const onEnd = (e) => {
        e.preventDefault();
        keys[keyName] = false;
        btn.classList.remove('pressed');
      };
      btn.addEventListener('touchstart', onStart, { passive: false });
      btn.addEventListener('touchend', onEnd, { passive: false });
      btn.addEventListener('touchcancel', onEnd);
      btn.addEventListener('mousedown', onStart);
      btn.addEventListener('mouseup', onEnd);
      btn.addEventListener('mouseleave', onEnd);
    }
    bindPedal('btn-nitro', 'nitro');
    bindPedal('btn-brake', 'down');

    // Keyboard Fallback
    window.addEventListener('keydown', (e) => {
      if (e.code === 'ArrowLeft' || e.code === 'KeyA') keys.left = true;
      if (e.code === 'ArrowRight' || e.code === 'KeyD') keys.right = true;
      if (e.code === 'ArrowDown' || e.code === 'KeyS') keys.down = true;
      if (e.code === 'Space' || e.code === 'ShiftLeft') { e.preventDefault(); keys.nitro = true; }
    });
    window.addEventListener('keyup', (e) => {
      if (e.code === 'ArrowLeft' || e.code === 'KeyA') keys.left = false;
      if (e.code === 'ArrowRight' || e.code === 'KeyD') keys.right = false;
      if (e.code === 'ArrowDown' || e.code === 'KeyS') keys.down = false;
      if (e.code === 'Space' || e.code === 'ShiftLeft') keys.nitro = false;
    });

    function startGame() {
      initAudio();
      trafficCars.forEach(c => scene.remove(c.mesh));
      trafficCars.length = 0;
      collectibles.forEach(c => scene.remove(c.mesh));
      collectibles.length = 0;

      const cfg = carConfigs[selectedCarIdx];
      playerX = 0;
      speed = cfg.cruiseSpeed;
      nitro = 100;
      shieldTimer = 0;
      score = 0;
      coins = 0;
      combo = 1;
      comboTimer = 0;
      spawnTimer = 0;

      playerCar.position.set(0, 0, 0);
      playerCar.rotation.set(0, 0, 0);
      shieldBubble.visible = false;
      document.getElementById('shield-wrap').style.display = 'none';
      document.getElementById('overlay').style.display = 'none';
      state = 'PLAYING';
    }

    function gameOver() {
      state = 'GAMEOVER';
      flameL.visible = flameR.visible = false;
      if (engineGain) engineGain.gain.value = 0;
      playTone(160, 38, 0.55, 'sawtooth', 0.25);

      const finalScore = Math.floor(score);
      document.getElementById('modal-title').textContent = 'CRASHED!';
      document.getElementById('modal-sub').textContent = `Score: ${finalScore} • Coins: ${coins} • Car change karein ya dobara race lagayein!`;
      document.getElementById('start-btn').textContent = 'RACE AGAIN';
      document.getElementById('overlay').style.display = 'flex';
    }

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    // --- MAIN ANIMATION LOOP ---
    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);
      const elapsed = clock.elapsedTime;
      const cfg = carConfigs[selectedCarIdx];

      // Police Siren Flashing
      if (cfg.isPolice) {
        const flash = Math.sin(elapsed * 18) > 0;
        sirenRed.material.color.setHex(flash ? 0xff1744 : 0x330000);
        sirenBlue.material.color.setHex(!flash ? 0x2979ff : 0x001133);
      }

      if (state === 'MENU') {
        // 3D Garage Showcase Rotation
        playerCar.rotation.y = Math.sin(elapsed * 0.9) * 0.45;
        camera.position.set(0, 2.8, 6.2);
        camera.lookAt(0, 0.75, 0);
      }
      else if (state === 'PLAYING') {
        // Nitro & Speed
        const usingNitro = keys.nitro && nitro > 2;
        if (usingNitro) {
          nitro = Math.max(0, nitro - cfg.nitroDrain * dt);
          speed = THREE.MathUtils.lerp(speed, cfg.nitroSpeed, 4.5 * dt);
          flameL.visible = flameR.visible = true;
          const flicker = 0.85 + Math.random() * 0.45;
          flameL.scale.set(1, flicker, 1);
          flameR.scale.set(1, flicker, 1);
        } else {
          nitro = Math.min(100, nitro + 8 * dt);
          flameL.visible = flameR.visible = false;
          const targetSpeed = keys.down ? 22 : cfg.cruiseSpeed;
          speed = THREE.MathUtils.lerp(speed, targetSpeed, 3.2 * dt);
        }

        // Engine Audio Pitch
        if (soundEnabled && engineOsc && engineGain) {
          engineOsc.frequency.setTargetAtTime(48 + speed * 1.15, audioCtx.currentTime, 0.05);
          engineGain.gain.setTargetAtTime(usingNitro ? 0.09 : 0.045, audioCtx.currentTime, 0.05);
        }

        // Combined Touch + Keyboard Steering
        let activeSteer = steerInput;
        if (keys.left) activeSteer = -1;
        if (keys.right) activeSteer = 1;

        playerX += activeSteer * cfg.steerSpeed * dt;
        playerX = THREE.MathUtils.clamp(playerX, -4.85, 4.85);
        playerCar.position.x = playerX;

        playerCar.rotation.z = THREE.MathUtils.lerp(playerCar.rotation.z, -activeSteer * 0.085, 11 * dt);
        playerCar.rotation.y = THREE.MathUtils.lerp(playerCar.rotation.y, -activeSteer * 0.065, 11 * dt);

        playerWheels.forEach(w => { w.rotation.x -= speed * dt * 1.45; });

        // Shield Timer
        if (shieldTimer > 0) {
          shieldTimer -= dt;
          shieldBubble.visible = true;
          shieldBubble.rotation.y += 2.5 * dt;
          document.getElementById('shield-wrap').style.display = 'block';
          document.getElementById('shield-bar').style.width = `${(shieldTimer / 8) * 100}%`;
          if (shieldTimer <= 0) {
            shieldBubble.visible = false;
            document.getElementById('shield-wrap').style.display = 'none';
          }
        }

        // Combo Decay
        if (combo > 1) {
          comboTimer -= dt;
          if (comboTimer <= 0) combo = 1;
        }
        document.getElementById('combo-badge').textContent = `${combo}x`;

        // Scroll Road & Lights
        roadTex.offset.y -= speed * dt * 0.064;
        streetLights.forEach(sl => {
          sl.position.z += speed * dt;
          if (sl.position.z > 20) sl.position.z -= 250;
        });

        // Camera & FOV
        const targetFov = usingNitro ? 75 : (56 + (speed - 35) * 0.25);
        camera.fov = THREE.MathUtils.lerp(camera.fov, targetFov, 6 * dt);
        camera.updateProjectionMatrix();

        const shakeX = usingNitro ? (Math.random() - 0.5) * 0.08 : 0;
        const shakeY = usingNitro ? (Math.random() - 0.5) * 0.06 : 0;
        camera.position.x = THREE.MathUtils.lerp(camera.position.x, playerX * 0.62, 8 * dt) + shakeX;
        camera.position.y = 3.35 + shakeY;
        camera.position.z = 7.7;
        camera.lookAt(playerX * 0.42, 1.0, -14);

        // Spawn Traffic & Items
        spawnTimer += dt * (speed / 38);
        if (spawnTimer > 0.72) {
          spawnTimer = 0;
          spawnTraffic();
        }

        // Update Collectibles
        for (let i = collectibles.length - 1; i >= 0; i--) {
          const item = collectibles[i];
          item.mesh.position.z += speed * dt;
          item.mesh.rotation.y += 3.5 * dt;

          if (Math.abs(item.mesh.position.z) < 2.2 && Math.abs(item.mesh.position.x - playerX) < 1.35) {
            if (item.kind === 'COIN') {
              coins++;
              score += 150 * combo;
              playTone(880, 1320, 0.12, 'sine', 0.14);
              showCallout(`+1 COIN (${150 * combo})`, '#ffd600');
            } else if (item.kind === 'SHIELD') {
              shieldTimer = 8;
              playTone(440, 880, 0.28, 'triangle', 0.18);
              showCallout('ENERGY SHIELD ACTIVE!', '#00e676');
            } else if (item.kind === 'NITRO') {
              nitro = Math.min(100, nitro + 50);
              playTone(320, 960, 0.25, 'sawtooth', 0.14);
              showCallout('NITRO REFILLED!', '#00e5ff');
            }
            scene.remove(item.mesh);
            collectibles.splice(i, 1);
            continue;
          }

          if (item.mesh.position.z > 20) {
            scene.remove(item.mesh);
            collectibles.splice(i, 1);
          }
        }

        // Update Traffic
        for (let i = trafficCars.length - 1; i >= 0; i--) {
          const tc = trafficCars[i];
          const relSpeed = speed - tc.speed;
          tc.mesh.position.z += relSpeed * dt;

          const dz = Math.abs(tc.mesh.position.z - playerCar.position.z);
          const dx = Math.abs(tc.mesh.position.x - playerX);
          const hitX = (tc.w * 0.5 + 0.72); // Forgiving mobile hitbox
          const hitZ = (tc.l * 0.5 + 1.82);

          if (dx < hitX && dz < hitZ) {
            if (shieldTimer > 0) {
              // Smash obstacle using shield!
              shieldTimer = 0;
              shieldBubble.visible = false;
              document.getElementById('shield-wrap').style.display = 'none';
              playTone(220, 60, 0.3, 'square', 0.2);
              showCallout('SHIELD SMASH! +500', '#00e676');
              score += 500;
              scene.remove(tc.mesh);
              trafficCars.splice(i, 1);
              continue;
            } else {
              gameOver();
              break;
            }
          }

          // Near-Miss Check
          if (!tc.nearMissed && tc.mesh.position.z > 2.2 && dx < hitX + 1.25 && speed > 36) {
            tc.nearMissed = true;
            combo = Math.min(5, combo + 1);
            comboTimer = 4.0;
            const bonus = (tc.isOncoming ? 400 : 250) * combo;
            score += bonus;
            nitro = Math.min(100, nitro + 20);
            playTone(520, 780, 0.14, 'triangle', 0.14);
            showCallout(tc.isOncoming ? `ONCOMING DODGE! +${bonus}` : `NEAR MISS ${combo}x! +${bonus}`);
          }

          if (tc.mesh.position.z > 24) {
            scene.remove(tc.mesh);
            trafficCars.splice(i, 1);
          }
        }

        // Score & HUD Update
        const wrongWayMult = (gameMode === 'TWOWAY' && playerX < -0.3) ? 2 : 1;
        score += speed * dt * 1.4 * combo * wrongWayMult;
        document.getElementById('score-val').textContent = Math.floor(score);
        document.getElementById('speed-val').textContent = Math.round(speed * 3.6);
        document.getElementById('coins-val').textContent = coins;
        document.getElementById('nitro-bar').style.width = `${nitro}%`;
      }

      renderer.render(scene, camera);
    }

    animate();
  </script>
</body>
</html>
