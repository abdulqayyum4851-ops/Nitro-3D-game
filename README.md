<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Nitro Highway 3D: Version 2.0</title>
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

    /* Top Mobile HUD */
    #hud-top {
      position: fixed;
      top: 10px;
      left: 50%;
      transform: translateX(-50%);
      width: min(96vw, 520px);
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: linear-gradient(135deg, rgba(10, 16, 32, 0.88), rgba(20, 32, 58, 0.88));
      border: 1px solid rgba(0, 229, 255, 0.35);
      border-radius: 14px;
      padding: 7px 12px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.6);
      backdrop-filter: blur(8px);
      z-index: 10;
    }
    .stat-box { text-align: center; min-width: 48px; }
    .stat-val {
      font-size: 17px;
      font-weight: 900;
      color: #ffffff;
      line-height: 1.1;
    }
    .stat-lbl {
      font-size: 9px;
      text-transform: uppercase;
      color: #80d8ff;
      font-weight: 700;
      letter-spacing: 0.5px;
    }
    .divider {
      width: 1px;
      height: 22px;
      background: rgba(255, 255, 255, 0.16);
    }
    #combo-badge {
      background: linear-gradient(135deg, #ff9100, #ff1744);
      color: #fff;
      font-weight: 900;
      font-size: 12px;
      padding: 4px 8px;
      border-radius: 8px;
      box-shadow: 0 0 10px rgba(255, 61, 0, 0.5);
    }
    .hud-actions {
      display: flex;
      gap: 6px;
    }
    .mini-btn {
      background: rgba(255, 255, 255, 0.12);
      border: 1px solid rgba(255, 255, 255, 0.25);
      color: #fff;
      height: 32px;
      padding: 0 8px;
      border-radius: 9px;
      font-size: 11px;
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
    }
    .mini-btn.active {
      background: rgba(0, 229, 255, 0.28);
      border-color: #00e5ff;
      color: #00e5ff;
    }

    /* Nitro & Shield Bars */
    #bars-wrap {
      position: fixed;
      top: 60px;
      left: 50%;
      transform: translateX(-50%);
      width: min(74vw, 270px);
      display: flex;
      flex-direction: column;
      gap: 5px;
      z-index: 10;
    }
    .bar-bg {
      width: 100%;
      height: 8px;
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
    #shield-wrap { display: none; border-color: rgba(118, 255, 3, 0.55); }
    #shield-bar {
      height: 100%;
      width: 100%;
      border-radius: 8px;
      background: linear-gradient(90deg, #00e676, #b2ff59);
    }

    /* Callout Popup */
    #callout {
      position: fixed;
      top: 23%;
      left: 50%;
      transform: translate(-50%, -50%) scale(0.7);
      font-size: 24px;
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

    /* Mobile Thumb Controls */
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
      border: 2px solid rgba(128, 216, 255, 0.45);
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
      width: 70px;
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
    }
    #btn-nitro.pressed {
      background: linear-gradient(135deg, #00e5ff, #00b0ff);
      color: #04101c;
      box-shadow: 0 0 26px #00e5ff;
      transform: scale(0.93);
    }

    @media (max-width: 390px) {
      #steer-pad { width: 148px; height: 80px; }
      #btn-nitro { width: 82px; height: 80px; font-size: 14px; }
      #btn-brake { width: 62px; height: 80px; font-size: 12px; }
    }

    /* Garage & Menu Overlay */
    #overlay {
      position: fixed;
      inset: 0;
      background: radial-gradient(circle at center, rgba(10, 18, 38, 0.68), rgba(4, 7, 15, 0.94));
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-end;
      padding: 16px 14px max(22px, env(safe-area-inset-bottom));
      z-index: 30;
      text-align: center;
    }
    .ver-pill {
      background: rgba(0, 229, 255, 0.16);
      border: 1px solid #00e5ff;
      color: #00e5ff;
      font-size: 10px;
      font-weight: 900;
      padding: 3px 10px;
      border-radius: 20px;
      letter-spacing: 1px;
      margin-bottom: 4px;
    }
    #overlay h1 {
      font-size: clamp(24px, 6vw, 42px);
      font-weight: 900;
      font-style: italic;
      background: linear-gradient(90deg, #00e5ff, #40c4ff, #ffd600);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 3px;
    }
    #bank-line {
      color: #ffd600;
      font-size: 13px;
      font-weight: 800;
      margin-bottom: 10px;
    }

    .garage-row {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      width: min(95vw, 450px);
      margin-bottom: 10px;
    }
    .car-card {
      background: rgba(16, 28, 54, 0.88);
      border: 1.5px solid rgba(255, 255, 255, 0.18);
      border-radius: 14px;
      padding: 9px 5px;
      cursor: pointer;
      transition: 0.15s;
    }
    .car-card.selected {
      border-color: #00e5ff;
      background: rgba(0, 176, 255, 0.24);
      box-shadow: 0 0 16px rgba(0, 229, 255, 0.35);
    }
    .car-card.locked {
      border-color: rgba(255, 214, 0, 0.45);
    }
    .car-name {
      font-size: 12px;
      font-weight: 800;
      color: #fff;
      margin-bottom: 2px;
    }
    .car-perk {
      font-size: 10px;
      color: #80d8ff;
      font-weight: 600;
    }
    .car-cost {
      margin-top: 4px;
      font-size: 10px;
      font-weight: 900;
      color: #ffd600;
    }

    /* Weather & Mode Selectors */
    .selector-row {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      width: min(95vw, 450px);
      margin-bottom: 9px;
    }
    .mode-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      width: min(95vw, 450px);
      margin-bottom: 14px;
    }
    .pill-btn {
      padding: 9px 6px;
      border-radius: 11px;
      background: rgba(255, 255, 255, 0.08);
      border: 1.5px solid rgba(255, 255, 255, 0.2);
      color: #cfd8dc;
      font-size: 11px;
      font-weight: 800;
      cursor: pointer;
    }
    .pill-btn.selected {
      background: rgba(255, 171, 0, 0.24);
      border-color: #ffab00;
      color: #ffd54f;
    }

    #start-btn {
      width: min(95vw, 450px);
      background: linear-gradient(135deg, #00e5ff, #2979ff);
      color: #040c18;
      border: none;
      padding: 15px;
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
      <div class="stat-val" id="speed-val">140</div>
      <div class="stat-lbl">KM/H</div>
    </div>
    <div class="divider"></div>
    <div class="stat-box">
      <div class="stat-val" id="coins-val">0</div>
      <div class="stat-lbl">Coins</div>
    </div>
    <div class="hud-actions">
      <button class="mini-btn" id="tilt-btn" onclick="toggleTilt()">TILT: OFF</button>
      <button class="mini-btn" id="sound-btn" onclick="toggleSound()">🔊</button>
    </div>
  </div>

  <div id="bars-wrap">
    <div class="bar-bg"><div id="nitro-bar"></div></div>
    <div class="bar-bg" id="shield-wrap"><div id="shield-bar"></div></div>
  </div>

  <div id="callout">NEAR MISS! +250</div>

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

  <div id="overlay">
    <div class="ver-pill">VERSION 2.0 • LIVE EDITION</div>
    <h1 id="modal-title">NITRO HIGHWAY PRO</h1>
    <div id="bank-line">Saved Coins: 0 | Best Score: 0</div>

    <div class="garage-row">
      <div class="car-card selected" id="car-0" onclick="handleCarClick(0)">
        <div class="car-name">VIPER GT</div>
        <div class="car-perk">Balanced Grip</div>
        <div class="car-cost" id="cost-0">UNLOCKED</div>
      </div>
      <div class="car-card locked" id="car-1" onclick="handleCarClick(1)">
        <div class="car-name">POLICE GT</div>
        <div class="car-perk">+35% Nitro</div>
        <div class="car-cost" id="cost-1">15 COINS</div>
      </div>
      <div class="car-card locked" id="car-2" onclick="handleCarClick(2)">
        <div class="car-name">APEX GOLD</div>
        <div class="car-perk">Max Speed</div>
        <div class="car-cost" id="cost-2">35 COINS</div>
      </div>
    </div>

    <div class="selector-row">
      <button class="pill-btn selected" id="env-NIGHT" onclick="selectWeather('NIGHT')">🌙 NIGHT NEON</button>
      <button class="pill-btn" id="env-SUNSET" onclick="selectWeather('SUNSET')">🌅 SUNSET</button>
      <button class="pill-btn" id="env-RAIN" onclick="selectWeather('RAIN')">🌧️ RAINY</button>
    </div>

    <div class="mode-row">
      <button class="pill-btn selected" id="mode-ONEWAY" onclick="selectMode('ONEWAY')">ONE-WAY HIGHWAY</button>
      <button class="pill-btn" id="mode-TWOWAY" onclick="selectMode('TWOWAY')">TWO-WAY (2X SCORE)</button>
    </div>

    <button id="start-btn" onclick="startGame()">RACE NOW</button>
  </div>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script>
    // --- PERSISTENT SAVE DATA ---
    let savedData = {
      coins: 0,
      bestScore: 0,
      unlocked: [true, false, false]
    };
    try {
      const raw = localStorage.getItem('nitro_highway_v2');
      if (raw) savedData = { ...savedData, ...JSON.parse(raw) };
    } catch (e) {}

    function saveProgress() {
      try { localStorage.setItem('nitro_highway_v2', JSON.stringify(savedData)); } catch (e) {}
    }

    // --- WEB AUDIO SYNTHESIZER ---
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

    // --- GYROSCOPE TILT STEERING ---
    let tiltEnabled = false;
    let tiltSteer = 0;

    function handleOrientation(e) {
      if (!tiltEnabled || e.gamma === null) return;
      // Support both portrait (gamma) and landscape (beta)
      const isLandscape = window.innerWidth > window.innerHeight;
      const angle = isLandscape ? e.beta : e.gamma;
      const norm = THREE.MathUtils.clamp(angle / 22, -1, 1);
      tiltSteer = Math.abs(norm) < 0.08 ? 0 : norm;
    }

    function toggleTilt() {
      const btn = document.getElementById('tilt-btn');
      if (!tiltEnabled) {
        if (typeof DeviceOrientationEvent !== 'undefined' && typeof DeviceOrientationEvent.requestPermission === 'function') {
          DeviceOrientationEvent.requestPermission().then(res => {
            if (res === 'granted') {
              tiltEnabled = true;
              window.addEventListener('deviceorientation', handleOrientation);
              btn.textContent = 'TILT: ON';
              btn.classList.add('active');
            }
          }).catch(() => {});
        } else {
          tiltEnabled = true;
          window.addEventListener('deviceorientation', handleOrientation);
          btn.textContent = 'TILT: ON';
          btn.classList.add('active');
        }
      } else {
        tiltEnabled = false;
        tiltSteer = 0;
        btn.textContent = 'TILT: OFF';
        btn.classList.remove('active');
      }
    }

    // --- THREE.JS SCENE ---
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

    // --- ROAD & ENVIRONMENT ---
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
    const groundMesh = new THREE.Mesh(new THREE.PlaneGeometry(240, 280), groundMat);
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

    // Rain Particles System
    const rainCount = 450;
    const rainGeo = new THREE.BufferGeometry();
    const rainPos = new Float32Array(rainCount * 3);
    for (let i = 0; i < rainCount; i++) {
      rainPos[i * 3] = (Math.random() - 0.5) * 26;
      rainPos[i * 3 + 1] = Math.random() * 14;
      rainPos[i * 3 + 2] = -Math.random() * 70 + 8;
    }
    rainGeo.setAttribute('position', new THREE.BufferAttribute(rainPos, 3));
    const rainSystem = new THREE.Points(
      rainGeo,
      new THREE.PointsMaterial({ color: 0x80d8ff, size: 0.14, transparent: true, opacity: 0.7 })
    );
    rainSystem.visible = false;
    scene.add(rainSystem);

    let weather = 'NIGHT';
    function selectWeather(w) {
      weather = w;
      ['NIGHT', 'SUNSET', 'RAIN'].forEach(id => document.getElementById(`env-${id}`).classList.toggle('selected', id === w));
      rainSystem.visible = (w === 'RAIN');

      if (w === 'NIGHT') {
        scene.background.setHex(0x060b19);
        scene.fog.color.setHex(0x060b19);
        groundMat.color.setHex(0x070d1a);
        hemiLight.color.setHex(0x64b5f6);
        dirLight.color.setHex(0xbbdefb);
        roadMat.roughness = 0.65;
        roadMat.metalness = 0.15;
      } else if (w === 'SUNSET') {
        scene.background.setHex(0x2a1226);
        scene.fog.color.setHex(0x3a1828);
        groundMat.color.setHex(0x2b1710);
        hemiLight.color.setHex(0xff8a65);
        dirLight.color.setHex(0xffab40);
        roadMat.roughness = 0.7;
        roadMat.metalness = 0.1;
      } else if (w === 'RAIN') {
        scene.background.setHex(0x09131e);
        scene.fog.color.setHex(0x09131e);
        groundMat.color.setHex(0x050a10);
        hemiLight.color.setHex(0x4fc3f7);
        dirLight.color.setHex(0x90caf9);
        roadMat.roughness = 0.22; // Wet glossy reflection
        roadMat.metalness = 0.55;
      }
    }

    // --- PLAYER CAR & GARAGE ---
    const carConfigs = [
      { name: 'VIPER GT', cost: 0, color: 0xff1744, cruiseSpeed: 41, nitroSpeed: 84, steerSpeed: 13.0, nitroDrain: 29, isPolice: false },
      { name: 'POLICE GT', cost: 15, color: 0x111726, cruiseSpeed: 43, nitroSpeed: 88, steerSpeed: 13.5, nitroDrain: 20, isPolice: true },
      { name: 'APEX GOLD', cost: 35, color: 0xffb300, cruiseSpeed: 47, nitroSpeed: 96, steerSpeed: 14.5, nitroDrain: 27, isPolice: false }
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

    const sirenGroup = new THREE.Group();
    const sirenRed = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.14, 0.22), new THREE.MeshBasicMaterial({ color: 0xff1744 }));
    sirenRed.position.set(-0.28, 1.32, -0.2);
    const sirenBlue = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.14, 0.22), new THREE.MeshBasicMaterial({ color: 0x2979ff }));
    sirenBlue.position.set(0.28, 1.32, -0.2);
    sirenGroup.add(sirenRed, sirenBlue);
    sirenGroup.visible = false;
    playerCar.add(sirenGroup);

    const wing = new THREE.Mesh(new THREE.BoxGeometry(1.85, 0.08, 0.35), carBodyMat);
    wing.position.set(0, 1.05, 1.85);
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

    const flameMat = new THREE.MeshBasicMaterial({ color: 0x00e5ff, transparent: true, opacity: 0.9 });
    const flameL = new THREE.Mesh(new THREE.ConeGeometry(0.14, 1.15, 10), flameMat);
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
      document.getElementById('bank-line').textContent = `Saved Coins: ${savedData.coins} | Best Score: ${savedData.bestScore}`;
      carConfigs.forEach((cfg, i) => {
        const card = document.getElementById(`car-${i}`);
        const costEl = document.getElementById(`cost-${i}`);
        const isUnlocked = savedData.unlocked[i];
        card.classList.toggle('locked', !isUnlocked);
        card.classList.toggle('selected', selectedCarIdx === i);
        costEl.textContent = isUnlocked ? 'UNLOCKED' : `${cfg.cost} COINS`;
      });
    }

    function handleCarClick(idx) {
      initAudio();
      const cfg = carConfigs[idx];
      if (savedData.unlocked[idx]) {
        selectedCarIdx = idx;
        carBodyMat.color.setHex(cfg.color);
        sirenGroup.visible = cfg.isPolice;
        refreshGarageUI();
      } else if (savedData.coins >= cfg.cost) {
        savedData.coins -= cfg.cost;
        savedData.unlocked[idx] = true;
        selectedCarIdx = idx;
        carBodyMat.color.setHex(cfg.color);
        sirenGroup.visible = cfg.isPolice;
        saveProgress();
        playTone(600, 1200, 0.25, 'triangle', 0.18);
        refreshGarageUI();
      } else {
        playTone(180, 110, 0.2, 'sawtooth', 0.15);
        document.getElementById('bank-line').textContent = `Need ${cfg.cost - savedData.coins} more coins to unlock ${cfg.name}!`;
      }
    }

    function selectMode(mode) {
      gameMode = mode;
      document.getElementById('mode-ONEWAY').classList.toggle('selected', mode === 'ONEWAY');
      document.getElementById('mode-TWOWAY').classList.toggle('selected', mode === 'TWOWAY');
      roadTex.dispose();
      roadTex = createRoadTexture(mode === 'TWOWAY');
      roadMat.map = roadTex;
      roadMat.needsUpdate = true;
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

      if (Math.random() < 0.62) {
        const safeLanes = freeLanes.filter(i => i !== laneIdx);
        if (safeLanes.length > 0) {
          const itemLane = safeLanes[Math.floor(Math.random() * safeLanes.length)];
          const roll = Math.random();
          let kind = 'COIN';
          if (roll > 0.88) kind = 'SHIELD';
          else if (roll > 0.75) kind = 'NITRO';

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

    // --- GAME LOOP & TOUCH INPUTS ---
    let state = 'MENU';
    let playerX = 0;
    let steerInput = 0;
    let speed = 41;
    let nitro = 100;
    let shieldTimer = 0;
    let score = 0;
    let runCoins = 0;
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

    const steerPad = document.getElementById('steer-pad');
    const thumbDot = document.getElementById('steer-thumb-dot');
    const arrLeft = document.getElementById('arr-left');
    const arrRight = document.getElementById('arr-right');
    let steerTouchId = null;

    function updateSteerFromClientX(clientX) {
      const rect = steerPad.getBoundingClientRect();
      const relX = (clientX - rect.left) / rect.width;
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

    let mouseSteerDown = false;
    steerPad.addEventListener('mousedown', (e) => { mouseSteerDown = true; updateSteerFromClientX(e.clientX); });
    window.addEventListener('mousemove', (e) => { if (mouseSteerDown) updateSteerFromClientX(e.clientX); });
    window.addEventListener('mouseup', () => { if (mouseSteerDown) { mouseSteerDown = false; resetSteerPad(); } });

    function bindPedal(id, keyName) {
      const btn = document.getElementById(id);
      const onStart = (e) => { e.preventDefault(); initAudio(); keys[keyName] = true; btn.classList.add('pressed'); };
      const onEnd = (e) => { e.preventDefault(); keys[keyName] = false; btn.classList.remove('pressed'); };
      btn.addEventListener('touchstart', onStart, { passive: false });
      btn.addEventListener('touchend', onEnd, { passive: false });
      btn.addEventListener('touchcancel', onEnd);
      btn.addEventListener('mousedown', onStart);
      btn.addEventListener('mouseup', onEnd);
      btn.addEventListener('mouseleave', onEnd);
    }
    bindPedal('btn-nitro', 'nitro');
    bindPedal('btn-brake', 'down');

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
      runCoins = 0;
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
      if (finalScore > savedData.bestScore) savedData.bestScore = finalScore;
      saveProgress();
      refreshGarageUI();

      document.getElementById('modal-title').textContent = 'CRASHED!';
      document.getElementById('bank-line').textContent = `Run Score: ${finalScore} (+${runCoins} Coins) • Bank: ${savedData.coins} Coins`;
      document.getElementById('start-btn').textContent = 'RACE AGAIN';
      document.getElementById('overlay').style.display = 'flex';
    }

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    refreshGarageUI();
    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);
      const elapsed = clock.elapsedTime;
      const cfg = carConfigs[selectedCarIdx];

      if (cfg.isPolice) {
        const flash = Math.sin(elapsed * 18) > 0;
        sirenRed.material.color.setHex(flash ? 0xff1744 : 0x330000);
        sirenBlue.material.color.setHex(!flash ? 0x2979ff : 0x001133);
      }

      if (weather === 'RAIN') {
        const pos = rainSystem.geometry.attributes.position.array;
        for (let i = 0; i < rainCount; i++) {
          pos[i * 3 + 1] -= 28 * dt;
          pos[i * 3 + 2] += (state === 'PLAYING' ? speed * 0.6 : 8) * dt;
          if (pos[i * 3 + 1] < 0) pos[i * 3 + 1] = 14;
          if (pos[i * 3 + 2] > 10) pos[i * 3 + 2] = -65;
        }
        rainSystem.geometry.attributes.position.needsUpdate = true;
      }

      if (state === 'MENU') {
        playerCar.rotation.y = Math.sin(elapsed * 0.9) * 0.45;
        camera.position.set(0, 2.8, 6.2);
        camera.lookAt(0, 0.75, 0);
      }
      else if (state === 'PLAYING') {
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

        if (soundEnabled && engineOsc && engineGain) {
          engineOsc.frequency.setTargetAtTime(48 + speed * 1.15, audioCtx.currentTime, 0.05);
          engineGain.gain.setTargetAtTime(usingNitro ? 0.09 : 0.045, audioCtx.currentTime, 0.05);
        }

        let activeSteer = steerInput !== 0 ? steerInput : tiltSteer;
        if (keys.left) activeSteer = -1;
        if (keys.right) activeSteer = 1;

        playerX += activeSteer * cfg.steerSpeed * dt;
        playerX = THREE.MathUtils.clamp(playerX, -4.85, 4.85);
        playerCar.position.x = playerX;

        playerCar.rotation.z = THREE.MathUtils.lerp(playerCar.rotation.z, -activeSteer * 0.085, 11 * dt);
        playerCar.rotation.y = THREE.MathUtils.lerp(playerCar.rotation.y, -activeSteer * 0.065, 11 * dt);

        playerWheels.forEach(w => { w.rotation.x -= speed * dt * 1.45; });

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

        if (combo > 1) {
          comboTimer -= dt;
          if (comboTimer <= 0) combo = 1;
        }
        document.getElementById('combo-badge').textContent = `${combo}x`;

        roadTex.offset.y -= speed * dt * 0.064;
        streetLights.forEach(sl => {
          sl.position.z += speed * dt;
          if (sl.position.z > 20) sl.position.z -= 250;
        });

        const targetFov = usingNitro ? 75 : (56 + (speed - 35) * 0.25);
        camera.fov = THREE.MathUtils.lerp(camera.fov, targetFov, 6 * dt);
        camera.updateProjectionMatrix();

        const shakeX = usingNitro ? (Math.random() - 0.5) * 0.08 : 0;
        const shakeY = usingNitro ? (Math.random() - 0.5) * 0.06 : 0;
        camera.position.x = THREE.MathUtils.lerp(camera.position.x, playerX * 0.62, 8 * dt) + shakeX;
        camera.position.y = 3.35 + shakeY;
        camera.position.z = 7.7;
        camera.lookAt(playerX * 0.42, 1.0, -14);

        spawnTimer += dt * (speed / 38);
        if (spawnTimer > 0.72) {
          spawnTimer = 0;
          spawnTraffic();
        }

        for (let i = collectibles.length - 1; i >= 0; i--) {
          const item = collectibles[i];
          item.mesh.position.z += speed * dt;
          item.mesh.rotation.y += 3.5 * dt;

          if (Math.abs(item.mesh.position.z) < 2.2 && Math.abs(item.mesh.position.x - playerX) < 1.35) {
            if (item.kind === 'COIN') {
              runCoins++;
              savedData.coins++;
              score += 150 * combo;
              playTone(880, 1320, 0.12, 'sine', 0.14);
              showCallout(`+1 COIN (${150 * combo})`, '#ffd600');
            } else if (item.kind === 'SHIELD') {
              shieldTimer = 8;
              playTone(440, 880, 0.28, 'triangle', 0.18);
              showCallout('SHIELD ACTIVE!', '#00e676');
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

        for (let i = trafficCars.length - 1; i >= 0; i--) {
          const tc = trafficCars[i];
          const relSpeed = speed - tc.speed;
          tc.mesh.position.z += relSpeed * dt;

          const dz = Math.abs(tc.mesh.position.z - playerCar.position.z);
          const dx = Math.abs(tc.mesh.position.x - playerX);
          const hitX = (tc.w * 0.5 + 0.72);
          const hitZ = (tc.l * 0.5 + 1.82);

          if (dx < hitX && dz < hitZ) {
            if (shieldTimer > 0) {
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

        const wrongWayMult = (gameMode === 'TWOWAY' && playerX < -0.3) ? 2 : 1;
        score += speed * dt * 1.4 * combo * wrongWayMult;
        document.getElementById('score-val').textContent = Math.floor(score);
        document.getElementById('speed-val').textContent = Math.round(speed * 3.6);
        document.getElementById('coins-val').textContent = savedData.coins;
        document.getElementById('nitro-bar').style.width = `${nitro}%`;
      }

      renderer.render(scene, camera);
    }

    animate();
  </script>
</body>
</html>
