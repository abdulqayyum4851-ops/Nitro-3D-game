<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>NITRO RUSH 3D — 10-Car Grand Highway Championship</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;user-select:none;-webkit-tap-highlight-color:transparent}
html,body,#game{width:100%;height:100%;overflow:hidden}
body{background:#07111d;color:#fff;font-family:Arial,Helvetica,sans-serif;touch-action:none}
canvas{display:block}
button{color:#fff;background:#071b30e8;border:1px solid #55dfff;border-radius:12px;font-weight:900;cursor:pointer;transition:transform .08s,background .12s,box-shadow .12s}
button:active{transform:scale(.95);background:#00c9e8;color:#00131b}
#game{position:fixed;inset:0}
#hud{position:absolute;top:10px;left:50%;transform:translateX(-50%);width:96%;max-width:780px;display:none;justify-content:space-between;align-items:center;gap:4px;background:linear-gradient(180deg,#081829eb,#05101ce6);border:1px solid #55dfff88;border-radius:16px;padding:8px 10px;z-index:5;backdrop-filter:blur(12px);box-shadow:0 8px 25px #0008}
.stat{text-align:center;min-width:40px}
.val{font-size:clamp(14px,3.8vw,21px);font-weight:1000}
.lbl{font-size:8px;color:#9deaff;letter-spacing:1px;margin-top:2px}
#speed{color:#00e5ff}
#position{color:#ffe477}
#gearHud{color:#43dc85}
.hudActions{display:flex;gap:5px;align-items:center}
.hudBtn{padding:8px 10px;font-size:13px;border-radius:10px}
#homeHudBtn{border-color:#ffb52e;color:#ffd97d;background:#2a1b06e8}

/* Live FTS & Car Condition Gameplay Badges */
#telemetryRow{display:none;position:absolute;top:66px;left:14px;right:14px;z-index:6;justify-content:space-between;align-items:center;pointer-events:none}
#ftsBadge,#condBadge{display:flex;align-items:center;gap:6px;background:linear-gradient(180deg,#07192be6,#040e19eb);border:1px solid #43dc8599;border-radius:12px;padding:6px 11px;box-shadow:0 4px 16px #0009;backdrop-filter:blur(8px)}
#ftsDot{width:8px;height:8px;border-radius:50%;background:#43dc85;box-shadow:0 0 8px #43dc85}
#ftsVal{font-size:13px;font-weight:1000;color:#43dc85;letter-spacing:.5px}
#ftsTierTag{font-size:9px;font-weight:900;color:#9deaff;letter-spacing:.8px;border-left:1px solid #55dfff44;padding-left:6px}
#condBadge{border-color:#00e5ff88}
#condHudVal{font-size:13px;font-weight:1000;color:#75f3ff}

#raceBottom{position:absolute;bottom:15px;left:0;right:0;display:none;justify-content:space-between;padding:0 14px;align-items:end;z-index:5;pointer-events:none}
.group{display:flex;gap:8px;pointer-events:auto}
.control{width:66px;height:72px;font-size:23px;border-radius:18px;background:linear-gradient(145deg,#1d3b54dd,#061323ee);box-shadow:0 6px 20px #000a;touch-action:none}
.control small{display:block;font-size:9px;color:#9deaff;margin-top:2px}
#nitroBtn{height:82px;width:80px;border-color:#ffb52e;color:#ffd46c;background:linear-gradient(145deg,#472c08dd,#1a0e03ee)}
#brakeBtn{border-color:#ff526a;color:#ff8495}
#speedPanel{display:none;position:absolute;right:16px;bottom:112px;text-align:right;text-shadow:0 2px 10px #000;pointer-events:none;z-index:4}
#speedPanel strong{font-size:38px;color:#00e5ff;letter-spacing:-1px}
#speedPanel span{display:block;font-size:10px;letter-spacing:2px;color:#d2f2ff}
#nitroTrack{height:8px;width:126px;background:#142536;border:1px solid #35678a;border-radius:10px;overflow:hidden;margin-top:6px;margin-left:auto}
#nitroFill{height:100%;width:100%;background:linear-gradient(90deg,#00aaff,#ffb52e,#fff2a6)}
#countdown{display:none;position:absolute;top:38%;left:50%;transform:translate(-50%,-50%);font-size:96px;font-weight:1000;text-shadow:0 0 35px #00eaff,0 4px 15px #000;z-index:8}
#message{display:none;position:absolute;top:23%;left:50%;transform:translateX(-50%);font-size:16px;font-weight:1000;color:#ffe477;text-shadow:0 2px 15px #000;z-index:8;white-space:nowrap;letter-spacing:.8px;background:#061628dd;padding:7px 15px;border-radius:20px;border:1px solid #ffe47788}
#overlay{position:absolute;inset:0;z-index:10;display:flex;justify-content:flex-start;align-items:center;flex-direction:column;text-align:center;padding:12px 15px 24px;background:radial-gradient(ellipse at center,#17344ddd,#030713f7 78%);overflow-y:auto;overscroll-behavior:contain}
.topHomeBar{width:min(94vw,470px);display:flex;justify-content:space-between;align-items:center;gap:6px;margin-bottom:4px}
.topLeftPills{display:flex;align-items:center;gap:6px;flex-wrap:wrap}
.coinPill{font-size:11px;font-weight:1000;letter-spacing:.6px;color:#ffe477;background:linear-gradient(135deg,#2e2007ee,#1a1103ee);border:1px solid #ffb52e;padding:6px 10px;border-radius:20px;box-shadow:0 0 12px #ffb52e33}
.devicePill{font-size:9px;font-weight:900;letter-spacing:.8px;color:#75f3ff;background:#082036cc;border:1px solid #55dfff55;padding:6px 8px;border-radius:20px}
.topRightBtns{display:flex;align-items:center;gap:6px}
#openGarageBtn{padding:7px 11px;font-size:11px;border-color:#43dc85;color:#8affbe;background:linear-gradient(135deg,#0c2f24ee,#071b16ee);box-shadow:0 0 12px #43dc8533}
#openSettingsBtn{padding:7px 10px;font-size:11px;border-color:#ffb52e;color:#ffd97d;background:#1f1608ee}
.logo{font-size:clamp(36px,9.5vw,62px);font-weight:1000;font-style:italic;letter-spacing:-2px;background:linear-gradient(100deg,#00e5ff,#fff,#ffb52e);-webkit-background-clip:text;background-clip:text;color:transparent;margin-top:2px}
.subtitle{font-size:10px;letter-spacing:3.5px;color:#9deaff;margin:3px 0 10px}
.panel{width:min(94vw,470px);padding:15px;background:#08182bef;border:1px solid #55dfff88;border-radius:21px;box-shadow:0 12px 40px #000b;flex:0 0 auto}
.panel h2{font-size:15px;margin:6px;letter-spacing:.8px}
.options{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin:9px 0}
.option{padding:11px 5px;font-size:11px}
.selected{background:#00c9e733;border-color:#00eaff;color:#75f3ff;box-shadow:0 0 14px #00dfff44}
#carColor{height:24px;width:76px;border-radius:9px;margin:auto;border:2px solid #fff}
#carName{font-size:19px;color:#ffe477;font-weight:1000;margin:5px 0 2px}
#carStats{font-size:11px;color:#9deaff;margin-bottom:4px}
#carUpgradeSummary{font-size:10px;color:#8affbe;font-weight:900;letter-spacing:.5px;margin-bottom:6px}
.garageQuickBtn{width:100%;padding:10px;margin:4px 0 8px;font-size:12px;border-color:#43dc85;color:#8affbe;background:linear-gradient(90deg,#0a2920,#113c2f);display:flex;justify-content:center;align-items:center;gap:8px}
.mainBtn{width:100%;padding:14px;margin-top:9px;background:linear-gradient(100deg,#007ea9,#00d0dd);color:#00131c;font-size:15px;border:2px solid #00edff}
.secondary{width:100%;padding:13px;margin-top:9px;font-size:14px;background:#0b2239;border-color:#55dfff}
.tinyRetry{background:transparent;border:1px solid #ffb52e66;color:#ffd97d;font-size:11px;padding:7px 14px;margin-top:10px;border-radius:20px}
.note{font-size:10px;color:#a9c0d0;line-height:1.55;margin-top:9px}
#results{display:none}
.resultBig{font-size:50px;color:#ffe477;font-weight:1000;margin:4px 0}
.rewardBanner{display:inline-block;padding:7px 16px;margin:6px 0;border-radius:20px;font-size:14px;font-weight:1000;color:#ffe477;background:#2b1e06;border:1px solid #ffb52e;box-shadow:0 0 16px #ffb52e44}

/* Pause, Settings & Garage Overlays */
#pauseOverlay,#settingsOverlay,#garageOverlay{display:none;position:absolute;inset:0;background:#020817eb;z-index:12;align-items:center;justify-content:center;padding:14px;overflow-y:auto}
#pauseOverlay .panel,#settingsOverlay .panel{max-width:360px;text-align:center}
#garageOverlay .panel{max-width:430px;text-align:center;max-height:92vh;overflow-y:auto}

.garageHeader{display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;padding-bottom:8px;border-bottom:1px solid #55dfff33}
.garageCarBar{display:flex;justify-content:space-between;align-items:center;background:#051120;border:1px solid #55dfff44;border-radius:14px;padding:8px 10px;margin-bottom:10px}
.miniNavBtn{padding:7px 12px;font-size:12px}
.garageCard{background:#051120;border:1px solid #55dfff44;border-radius:15px;padding:11px;margin:9px 0;text-align:left}
.garageCardTop{display:flex;justify-content:space-between;align-items:center;margin-bottom:5px}
.garageCardTitle{font-size:12px;font-weight:1000;color:#fff;letter-spacing:.6px}
.garageLvlBadge{font-size:10px;font-weight:1000;padding:3px 8px;border-radius:10px;background:#00e5ff22;border:1px solid #00e5ff;color:#8af3ff}
.garageDesc{font-size:10px;color:#9deaff;margin-bottom:8px;line-height:1.4}
.healthTrack{height:10px;width:100%;background:#132334;border-radius:10px;overflow:hidden;border:1px solid #35678a;margin-bottom:8px}
.healthFill{height:100%;width:100%;background:linear-gradient(90deg,#43dc85,#00e5ff);transition:width .25s,background .25s}
.upgradeActionBtn{width:100%;padding:11px;font-size:12px;border-color:#ffb52e;color:#ffe477;background:linear-gradient(135deg,#2e1f06,#1a1103)}
.upgradeActionBtn.disabledBtn{opacity:.48;border-color:#4b647a;color:#9bb3c7;background:#0c1b2b;cursor:not-allowed}
.repairActionBtn{width:100%;padding:11px;font-size:12px;border-color:#43dc85;color:#8affbe;background:linear-gradient(135deg,#0d3326,#071c15)}
.repairActionBtn.disabledBtn{opacity:.48;border-color:#4b647a;color:#9bb3c7;background:#0c1b2b;cursor:not-allowed}
#garageToast{font-size:11px;font-weight:900;color:#ffe477;min-height:16px;margin-top:4px}

.settingRow{background:#051120;border:1px solid #55dfff44;border-radius:14px;padding:12px;margin:10px 0;text-align:left}
.settingTitle{font-size:11px;color:#9deaff;letter-spacing:1px;font-weight:900;margin-bottom:8px;display:flex;justify-content:space-between;align-items:center}
.fpsGrid{display:grid;grid-template-columns:1fr 1fr;gap:7px}
.fpsOpt{padding:9px 4px;font-size:10px}
#levelGrid{display:grid;grid-template-columns:repeat(5,1fr);gap:6px;margin:10px 0;max-height:165px;overflow:auto;padding:3px}
.level{padding:9px 2px;font-size:11px;position:relative}
.level.locked{opacity:.32;filter:grayscale(1);cursor:not-allowed}
.level.done{border-color:#43dc85;color:#8affbe;background:#0b2b22cc}
.level.activeLvl{border:2px solid #ffe477;background:#ffb52e33;color:#fff;box-shadow:0 0 12px #ffb52e77}
#progressText{font-size:11px;color:#9deaff;margin:5px}
#difficultyBadge{display:inline-block;padding:4px 10px;border-radius:20px;font-size:10px;font-weight:900;letter-spacing:1.2px;background:#00e5ff22;border:1px solid #00e5ff;color:#8af3ff;margin-bottom:4px}
.lockedNext{opacity:.55;background:linear-gradient(100deg,#25384a,#364f66);color:#b9d4e8;border-color:#5b7d99}
@media(max-width:440px){
  #hud{padding:6px 6px;gap:2px}
  .stat{min-width:34px}
  .val{font-size:14px}
  .lbl{font-size:7px;letter-spacing:.4px}
  .hudBtn{padding:6px 8px;font-size:12px}
  #telemetryRow{top:58px;left:10px;right:10px}
  #ftsBadge,#condBadge{padding:5px 8px}
  #ftsVal,#condHudVal{font-size:12px}
  .group{gap:5px}
  .control{width:55px;height:64px;font-size:20px}
  #nitroBtn{width:60px;height:72px}
  #raceBottom{padding:0 6px}
  .panel{padding:12px}
}
</style>
</head>
<body>
<div id="game"></div>
<div id="hud">
 <div class="stat"><div class="val" id="lap">1/3</div><div class="lbl">LAP</div></div>
 <div class="stat"><div class="val" id="position">10/10</div><div class="lbl">POS</div></div>
 <div class="stat"><div class="val" id="gearHud">1</div><div class="lbl">GEAR</div></div>
 <div class="stat"><div class="val" id="timer">00:00</div><div class="lbl">TIME</div></div>
 <div class="stat"><div class="val" id="speed">0</div><div class="lbl">KM/H</div></div>
 <div class="hudActions">
  <button class="hudBtn" id="homeHudBtn" title="Back to Home">🏠</button>
  <button class="hudBtn" id="soundBtn" title="Sound Toggle">🔊</button>
  <button class="hudBtn" id="pauseBtn" title="Pause">Ⅱ</button>
 </div>
</div>

<!-- Live FTS & Car Condition Telemetry Row during gameplay -->
<div id="telemetryRow">
 <div id="ftsBadge">
  <span id="ftsDot"></span>
  <span id="ftsVal">60 FTS</span>
  <span id="ftsTierTag">AUTO</span>
 </div>
 <div id="condBadge">
  <span style="font-size:12px">🛡️</span>
  <span id="condHudVal">100%</span>
 </div>
</div>

<div id="speedPanel"><strong id="speedLarge">0</strong><span>KM/H</span><div id="nitroTrack"><div id="nitroFill"></div></div><span>NITRO BOOST</span></div>
<div id="raceBottom">
 <div class="group"><button class="control" id="leftBtn">◀<small>LEFT</small></button><button class="control" id="rightBtn">▶<small>RIGHT</small></button></div>
 <div class="group"><button class="control" id="accelerateBtn">▲<small>GO</small></button><button class="control" id="brakeBtn">▼<small>BRAKE</small></button><button class="control" id="nitroBtn">⚡<small>NITRO</small></button></div>
</div>
<div id="countdown">3</div><div id="message"></div>

<div id="pauseOverlay">
 <div class="panel">
  <h2>RACE PAUSED</h2>
  <button class="mainBtn" id="resumeBtn">RESUME RACE ▶</button>
  <button class="secondary" id="restartBtn">RESTART LEVEL ↻</button>
  <button class="secondary" id="menuBtn">BACK TO HOME 🏠</button>
 </div>
</div>

<!-- Repair & Upgrade Garage Modal -->
<div id="garageOverlay">
 <div class="panel">
  <div class="garageHeader">
   <h2 style="margin:0;font-size:15px">🔧 REPAIR & UPGRADE</h2>
   <div class="coinPill" id="garageCoinsVal">🪙 200</div>
  </div>

  <div class="garageCarBar">
   <button class="miniNavBtn" id="garagePrevCar">◀</button>
   <div>
    <div id="garageCarName" style="font-size:15px;font-weight:1000;color:#ffe477">VIPER GT</div>
    <div id="garageCarSpecs" style="font-size:10px;color:#9deaff">286 KM/H · HANDLING 2.15</div>
   </div>
   <button class="miniNavBtn" id="garageNextCar">▶</button>
  </div>

  <!-- Paid Car Repair Card -->
  <div class="garageCard">
   <div class="garageCardTop">
    <span class="garageCardTitle">🛠️ CAR BODY & CHASSIS REPAIR</span>
    <span class="garageLvlBadge" id="repairPctBadge" style="border-color:#43dc85;color:#8affbe">100% HEALTH</span>
   </div>
   <div class="healthTrack"><div class="healthFill" id="repairHealthBar"></div></div>
   <div class="garageDesc" id="repairStatusDesc">Car is in 100% peak condition! Collisions & road barriers cause wear and reduce speed.</div>
   <button class="repairActionBtn" id="repairCarBtn">✅ CAR AT 100% (NO REPAIR NEEDED)</button>
  </div>

  <!-- Engine Upgrade Card -->
  <div class="garageCard">
   <div class="garageCardTop">
    <span class="garageCardTitle">⚙️ ENGINE POWER UPGRADE</span>
    <span class="garageLvlBadge" id="engineLvlBadge">LV. 1 / 6</span>
   </div>
   <div class="garageDesc" id="engineUpgradeDesc">Boosts Top Speed (+10 KM/H) & Acceleration (+7%) per level.</div>
   <button class="upgradeActionBtn" id="upgradeEngineBtn">UPGRADE ENGINE (🪙 400)</button>
  </div>

  <!-- Tyres Upgrade Card -->
  <div class="garageCard">
   <div class="garageCardTop">
    <span class="garageCardTitle">🛞 RACING TYRES UPGRADE</span>
    <span class="garageLvlBadge" id="tyresLvlBadge">LV. 1 / 6</span>
   </div>
   <div class="garageDesc" id="tyresUpgradeDesc">Boosts Steering Grip (+10%), Oil-Slick Recovery & Cornering Control per level.</div>
   <button class="upgradeActionBtn" id="upgradeTyresBtn">UPGRADE TYRES (🪙 350)</button>
  </div>

  <div id="garageToast"></div>
  <button class="secondary" id="closeGarageBtn" style="margin-top:6px">DONE & BACK TO HOME ✓</button>
 </div>
</div>

<!-- Settings Modal -->
<div id="settingsOverlay">
 <div class="panel">
  <h2>⚙️ GAME SETTINGS</h2>
  <div class="settingRow">
   <div class="settingTitle"><span>AUDIO & ENGINE SOUND</span><span id="soundStateLabel">ON</span></div>
   <button class="mainBtn" id="settingsSoundBtn" style="margin-top:2px">🔊 SOUND: ON</button>
  </div>
  <div class="settingRow">
   <div class="settingTitle"><span>FTS / FPS & PROCESSOR POWER</span><span id="fpsModeLabel">AUTO</span></div>
   <div class="fpsGrid">
    <button class="fpsOpt selected" id="fpsAuto">AUTO (CPU POWER)</button>
    <button class="fpsOpt" id="fps30">30 FTS (BATTERY)</button>
    <button class="fpsOpt" id="fps60">60 FTS (SMOOTH)</button>
    <button class="fpsOpt" id="fps120">120 FTS (ULTRA)</button>
   </div>
   <p class="note" id="hardwareInfoText" style="margin-top:7px">Detecting mobile processor power...</p>
  </div>
  <button class="secondary" id="closeSettingsBtn">DONE & CLOSE ✓</button>
 </div>
</div>

<div id="overlay">
 <div class="topHomeBar">
  <div class="topLeftPills">
   <div class="coinPill" id="homeCoinsBadge">🪙 200</div>
   <div class="devicePill" id="homeDeviceBadge">⚡ AUTO FTS</div>
  </div>
  <div class="topRightBtns">
   <button id="openGarageBtn">🔧 REPAIR & UPGRADE</button>
   <button id="openSettingsBtn">⚙️</button>
  </div>
 </div>
 <div class="logo">NITRO RUSH</div><div class="subtitle">8-LANE GRAND HIGHWAY · 10 CARS</div>
 <div class="panel" id="menuPanel">
  <h2>CHOOSE YOUR SUPERCAR (8 CARS)</h2>
  <div id="carColor"></div>
  <div id="carName">VIPER GT</div>
  <div id="carStats">TOP SPEED 286 KM/H · AGILE HANDLING</div>
  <div id="carUpgradeSummary">⚙️ ENGINE LV.1 · 🛞 TYRES LV.1 · 🛡️ 100%</div>
  <div class="options"><button class="option" id="carPrev">◀ PREVIOUS</button><button class="option" id="carNext">NEXT ▶</button></div>
  <button class="garageQuickBtn" id="panelGarageBtn">🔧 OPEN REPAIR & UPGRADE GARAGE (ENGINE / TYRES)</button>
  <h2>SELECT LEVEL (REPLAY ANY WON LEVEL)</h2>
  <div id="difficultyBadge">LEVEL 1 · MODERATE CHALLENGE</div>
  <div id="progressText">LEVEL 1 UNLOCKED · 50 LEVELS</div>
  <div id="levelGrid"></div>
  <div class="options"><button class="option selected" id="laps3">3 LAPS</button><button class="option" id="laps5">5 LAPS</button></div>
  <button class="mainBtn" id="startBtn">START LEVEL 1 ▶</button>
  <p class="note">Dodge 🚧 Road Barriers, Hazard Barrels & 🛢️ Oil Slicks on the 8-Lane Highway! Win 1st for 🪙 Coins.</p>
 </div>
 <div class="panel" id="results">
  <h2 id="resultHeading">RACE COMPLETE</h2>
  <div class="resultBig" id="resultPosition">1ST</div>
  <div class="rewardBanner" id="resultCoinsEarned">🪙 +550 COINS EARNED!</div>
  <h2 id="resultText">YOU WIN!</h2>
  <p class="note" id="resultTime"></p>
  <button class="mainBtn" id="nextBtn">1) NEXT LEVEL ▶</button>
  <button class="secondary" id="backHomeBtn">2) BACK TO HOME 🏠</button>
  <button class="tinyRetry" id="againBtn">↻ RETRY THIS LEVEL</button>
 </div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
(()=>{'use strict';
const $=id=>document.getElementById(id),clamp=THREE.MathUtils.clamp,lerp=THREE.MathUtils.lerp,PI=Math.PI,TWO=PI*2;

let scene,camera,renderer,clock,player,ai=[],sunLight,hemiLight;
let state='MENU',prevState='RACING',carIndex=0,totalLaps=3,level=1;
let maxUnlocked=Math.max(1,Number(localStorage.getItem('nitroMaxLevel')||1));
let completed=JSON.parse(localStorage.getItem('nitroCompleted')||'[]');

// =========================================================================
// COINS, PAID REPAIR & ENGINE / TYRES UPGRADE PERSISTENCE
// =========================================================================
let coins=localStorage.getItem('nitroCoins')!==null?Number(localStorage.getItem('nitroCoins')):200;
let carUpgrades=JSON.parse(localStorage.getItem('nitroCarUpgrades')||'{}');

function saveEconomy(){
  localStorage.setItem('nitroCoins',String(Math.max(0,Math.round(coins))));
  localStorage.setItem('nitroCarUpgrades',JSON.stringify(carUpgrades));
}

function getCarState(idx){
  if(!carUpgrades[idx]){
    carUpgrades[idx]={engine:1,tyres:1,condition:100};
  }
  const s=carUpgrades[idx];
  s.engine=clamp(Number(s.engine)||1,1,6);
  s.tyres=clamp(Number(s.tyres)||1,1,6);
  s.condition=clamp(Number(s.condition)!==undefined?Number(s.condition):100,25,100);
  return s;
}

function getEffectiveCarStats(idx){
  const base=cars[idx];
  const up=getCarState(idx);
  const engBonusSpd=(up.engine-1)*10;
  const engBonusAcc=(up.engine-1)*12;
  const tyreBonusHand=(up.tyres-1)*0.16;
  const condFactor=0.82+0.18*(up.condition/100);
  const effectiveMax=Math.round((base.max+engBonusSpd)*condFactor);
  const effectiveAcc=(base.acc+engBonusAcc)*condFactor;
  const effectiveHandling=Number((base.handling+tyreBonusHand).toFixed(2));
  return {
    base,
    up,
    effectiveMax,
    effectiveAcc,
    effectiveHandling,
    condFactor
  };
}

function getRepairCost(cond){
  if(cond>=100)return 0;
  return Math.max(120,Math.round((100-cond)*8));
}

function getEngineUpgradeCost(engLvl){
  const costs=[0,400,700,1100,1600,2200];
  return costs[engLvl]||0;
}

function getTyresUpgradeCost(tyreLvl){
  const costs=[0,350,650,1000,1450,2000];
  return costs[tyreLvl]||0;
}

let speed=0,nitro=100,raceTime=0,progress=0,lap=1,playerZ=0,lateral=0,latVel=0;
let playerPitch=0,playerRoll=0,playerSpin=0,shakeTime=0,shakeIntensity=0,lastCrashSound=0;
let oilSlipTimer=0,oilSlipDir=1;
let countdown=3,lastCountInt=4,messageTime=0,finished=false,selectedLevel=1;
let held={left:false,right:false,accelerate:false,brake:false,nitro:false},keys={};

// WIDENED 8-LANE GRAND HIGHWAY & LONGER LAP TRACK
const ROAD_WIDTH=34;
const LAP_LENGTH=1500;
const CHUNK_LEN=48;
const NUM_CHUNKS=26;
const LANES_8=[-14.7,-10.5,-6.3,-2.1,2.1,6.3,10.5,14.7];
let chunks=[],gantries=[],skyDome=null,distantMountains=[];
let sparks=[];

// =========================================================================
// DYNAMIC ROAD OBSTACLES & TRACK HAZARDS POOL
// =========================================================================
let roadHazards=[];
let nextWaveZ=-150;
let lastWaveIndex=0;

// =========================================================================
// HARDWARE PROCESSOR DETECTION & ADAPTIVE FTS / FPS ENGINE
// =========================================================================
let fpsMode=localStorage.getItem('nitroFpsMode')||'AUTO';
let deviceTier='MID';
let targetFps=60;
let fpsFrames=0,fpsTimer=0,measuredFps=60,lowFpsStreak=0;
let hardwareSummary='';

function detectHardwarePower(){
  const cores=navigator.hardwareConcurrency||4;
  const mem=navigator.deviceMemory||4;
  let gpuName='Standard Mobile GPU';
  try{
    const c=document.createElement('canvas');
    const gl=c.getContext('webgl')||c.getContext('experimental-webgl');
    if(gl){
      const dbg=gl.getExtension('WEBGL_debug_renderer_info');
      if(dbg)gpuName=gl.getParameter(dbg.UNMASKED_RENDERER_WEBGL)||gpuName;
    }
  }catch(e){}

  const lowGpu=/mali-4|mali-t|adreno\s*[345]\d\d|powervr|swiftshader|llvmpipe/i.test(gpuName);
  const highGpu=/adreno\s*[678]\d\d|apple\s*gpu|mali-g7[6789]|mali-g61|immortalis|nvidia|radeon|iris\s*xe/i.test(gpuName);

  if(lowGpu||cores<=4||mem<=3){
    deviceTier='LOW';
  } else if((highGpu&&cores>=6&&mem>=6)||cores>=8){
    deviceTier='HIGH';
  } else {
    deviceTier='MID';
  }
  hardwareSummary=cores+' CORES · ~'+mem+'GB RAM · '+deviceTier+' TIER';
}

function updateFtsDisplay(val){
  $('ftsVal').textContent=val+' FTS';
  const color=val>=50?'#43dc85':(val>=30?'#ffe477':'#ff526a');
  $('ftsVal').style.color=color;
  $('ftsDot').style.background=color;
  $('ftsDot').style.boxShadow='0 0 8px '+color;
}

function updateCondHud(){
  const cond=Math.round(getCarState(carIndex).condition);
  $('condHudVal').textContent=cond+'%';
  const col=cond>70?'#43dc85':(cond>40?'#ffe477':'#ff526a');
  $('condHudVal').style.color=col;
  $('condBadge').style.borderColor=col+'99';
}

function applyFpsSettings(){
  if(fpsMode==='AUTO'){
    targetFps=deviceTier==='LOW'?36:(deviceTier==='MID'?60:120);
  } else if(fpsMode==='30'){
    targetFps=30;
  } else if(fpsMode==='60'){
    targetFps=60;
  } else {
    targetFps=120;
  }

  if(renderer){
    let pr=1.0;
    let shadows=false;
    if(targetFps<=36){
      pr=1.0;shadows=false;
    } else if(targetFps<=60){
      pr=Math.min(devicePixelRatio||1,deviceTier==='LOW'?1.0:1.35);
      shadows=deviceTier!=='LOW';
    } else {
      pr=Math.min(devicePixelRatio||1,deviceTier==='LOW'?1.1:1.7);
      shadows=deviceTier!=='LOW';
    }
    renderer.setPixelRatio(pr);
    renderer.shadowMap.enabled=shadows;
    if(sunLight)sunLight.castShadow=shadows;
  }

  const labelMap={AUTO:'AUTO ('+deviceTier+')',30:'30 FTS ECO',60:'60 FTS HIGH',120:'120 FTS ULTRA'};
  $('fpsModeLabel').textContent=labelMap[fpsMode]||fpsMode;
  $('homeDeviceBadge').textContent='⚡ '+labelMap[fpsMode];
  $('ftsTierTag').textContent=fpsMode==='AUTO'?deviceTier:fpsMode+' TARGET';
  $('hardwareInfoText').textContent='CPU: '+hardwareSummary+' · Target: '+(targetFps===120?'Up to 120 FTS':targetFps+' FTS');

  ['fpsAuto','fps30','fps60','fps120'].forEach(id=>$(id).classList.remove('selected'));
  if(fpsMode==='AUTO')$('fpsAuto').classList.add('selected');
  if(fpsMode==='30')$('fps30').classList.add('selected');
  if(fpsMode==='60')$('fps60').classList.add('selected');
  if(fpsMode==='120')$('fps120').classList.add('selected');
}

// 8 Selectable Supercars for Player
const cars=[
  {name:'VIPER GT',color:0xe92748,max:286,acc:168,handling:2.15,trait:'AGILE HANDLING'},
  {name:'PHANTOM X',color:0x11b8f0,max:302,acc:164,handling:2.05,trait:'AERO BALANCE'},
  {name:'APEX RS',color:0xffb52e,max:318,acc:170,handling:2.0,trait:'HIGH VELOCITY'},
  {name:'NIGHTFALL',color:0x9b5cff,max:310,acc:184,handling:2.22,trait:'RAPID LAUNCH'},
  {name:'VOLT R',color:0x43dc85,max:328,acc:176,handling:2.1,trait:'ELECTRIC TORQUE'},
  {name:'TITAN V12',color:0xff5e2b,max:336,acc:172,handling:2.0,trait:'HEAVY BRAWLER'},
  {name:'SHADOW GTR',color:0x243447,max:342,acc:185,handling:2.18,trait:'TWIN TURBO'},
  {name:'HYPERION Z',color:0xf8fafc,max:352,acc:192,handling:2.25,trait:'ULTIMATE PROTOTYPE'}
];

// 9 Distinct AI Rival Colors (Total 10 Cars in every race!)
const aiColors=[0x16c8ff,0xffb52e,0x9c5cff,0x43dc85,0xf4f7fa,0xff477e,0x00f5d4,0xff7b00,0x70e000];

function mat(c,r=.7,m=0){return new THREE.MeshStandardMaterial({color:c,roughness:r,metalness:m})}
function mesh(parent,g,m,x=0,y=0,z=0){let o=new THREE.Mesh(g,m);o.position.set(x,y,z);parent.add(o);return o}

function getDifficultyInfo(lvl){
  if(lvl<=12)return {tier:'MODERATE · STAGE 1'};
  if(lvl<=28)return {tier:'MODERATE · STAGE 2'};
  if(lvl<=40)return {tier:'MODERATE+ · STAGE 3'};
  return {tier:'MODERATE PRO · FINALE'};
}

// 8-LANE WIDE HIGHWAY ASPHALT TEXTURE
function makeAsphaltTexture(){
  const c=document.createElement('canvas');c.width=512;c.height=512;
  const ctx=c.getContext('2d');
  ctx.fillStyle='#232931';ctx.fillRect(0,0,512,512);
  for(let i=0;i<15000;i++){
    const v=27+Math.floor(Math.random()*28);
    ctx.fillStyle='rgb('+v+','+(v+3)+','+(v+8)+')';
    ctx.fillRect(Math.random()*512,Math.random()*512,2,2);
  }
  // Subtle tire wear tracks across all 8 lanes
  [41,103,165,226,286,347,409,471].forEach(lx=>{
    const grad=ctx.createLinearGradient(lx-18,0,lx+18,0);
    grad.addColorStop(0,'rgba(10,13,18,0)');
    grad.addColorStop(0.5,'rgba(10,13,18,0.26)');
    grad.addColorStop(1,'rgba(10,13,18,0)');
    ctx.fillStyle=grad;ctx.fillRect(lx-18,0,36,512);
  });
  // Solid white outer highway lines
  ctx.fillStyle='#eef4f8';
  ctx.fillRect(8,0,6,512);
  ctx.fillRect(498,0,6,512);
  // Double amber center divider separating 4 left lanes & 4 right lanes
  ctx.fillStyle='#f5b82e';
  ctx.fillRect(252,0,3,512);
  ctx.fillRect(257,0,3,512);
  // Dashed lane dividers for 8 lanes total (3 dividers on left, 3 on right)
  ctx.fillStyle='rgba(235,245,255,0.72)';
  for(let y=24;y<512;y+=128){
    ctx.fillRect(72,y,4,64);
    ctx.fillRect(134,y,4,64);
    ctx.fillRect(195,y,4,64);
    ctx.fillRect(317,y,4,64);
    ctx.fillRect(378,y,4,64);
    ctx.fillRect(440,y,4,64);
  }
  const tex=new THREE.CanvasTexture(c);
  tex.wrapS=THREE.RepeatWrapping;tex.wrapT=THREE.RepeatWrapping;
  tex.anisotropy=8;
  return tex;
}

function makeBannerTexture(text,bg1,bg2,accent){
  const c=document.createElement('canvas');c.width=512;c.height=128;
  const ctx=c.getContext('2d');
  const g=ctx.createLinearGradient(0,0,512,0);
  g.addColorStop(0,bg1);g.addColorStop(1,bg2);
  ctx.fillStyle=g;ctx.fillRect(0,0,512,128);
  ctx.fillStyle=accent;ctx.fillRect(0,0,512,10);ctx.fillRect(0,118,512,10);
  ctx.fillStyle='#ffffff';ctx.font='900 44px Arial, sans-serif';
  ctx.textAlign='center';ctx.textBaseline='middle';
  ctx.fillText(text,256,66);
  const tex=new THREE.CanvasTexture(c);
  tex.anisotropy=4;
  return tex;
}

function makeCheckeredTexture(){
  const c=document.createElement('canvas');c.width=256;c.height=64;
  const ctx=c.getContext('2d');
  const sz=16;
  for(let y=0;y<64;y+=sz){
    for(let x=0;x<256;x+=sz){
      ctx.fillStyle=((x/sz+y/sz)%2===0)?'#ffffff':'#11161d';
      ctx.fillRect(x,y,sz,sz);
    }
  }
  const tex=new THREE.CanvasTexture(c);
  tex.wrapS=THREE.RepeatWrapping;tex.repeat.set(6,1);
  return tex;
}

function makeCar(color,isPlayer=false){
  const g=new THREE.Group();
  const paint=new THREE.MeshPhysicalMaterial({color,metalness:.75,roughness:.18,clearcoat:1,clearcoatRoughness:.1});
  const carbon=mat(0x121820,.35,.6);
  const rubber=mat(0x090b0e,.92,.05);
  const chrome=mat(0xd4e2ec,.18,.92);
  const glass=new THREE.MeshPhysicalMaterial({color:0x0c2233,metalness:.3,roughness:.08,clearcoat:1});

  function b(w,h,d,m,x,y,z){let o=mesh(g,new THREE.BoxGeometry(w,h,d),m,x,y,z);o.castShadow=true;return o}

  b(2.08,.48,4.55,paint,0,.64,0);
  b(1.98,.20,4.65,carbon,0,.40,0);
  b(1.88,.24,1.55,paint,0,.84,-1.25);
  b(1.62,.54,1.72,glass,0,1.28,.12);
  b(1.46,.12,1.42,paint,0,1.60,.15);
  b(1.54,.46,.1,glass,0,1.30,-.74).rotation.x=-.28;
  b(1.54,.46,.1,glass,0,1.28,.96).rotation.x=.28;

  for(let s of [-1,1]){
    b(.14,.34,1.15,carbon,s*1.04,.66,.25);
    b(.08,.28,.55,mat(0x00d9ff,.3,.5),s*1.08,.66,.25);
  }

  const tailLights=[];
  for(let x of [-.72,.72]){
    b(.50,.11,.1,new THREE.MeshStandardMaterial({color:0xe8fcff,emissive:0xb8f4ff,emissiveIntensity:1.5}),x,.72,-2.28);
    const tl=b(.56,.12,.1,new THREE.MeshStandardMaterial({color:0xff2238,emissive:0xff1830,emissiveIntensity:1.2}),x,.74,2.28);
    tailLights.push(tl);
  }

  b(2.14,.09,.36,carbon,0,1.28,2.05);
  for(let x of [-.68,.68])b(.08,.36,.24,carbon,x,1.08,2.02);
  b(1.45,.22,.14,carbon,0,.46,2.28);

  const flames=[];
  const flameMat=new THREE.MeshBasicMaterial({color:isPlayer?0x00eeff:0xff9d2e,transparent:true,opacity:.9});
  for(let x of [-.42,.42]){
    const fl=mesh(g,new THREE.ConeGeometry(.14,.95,10),flameMat,x,.52,2.75);
    fl.rotation.x=PI/2;fl.visible=false;
    flames.push(fl);
  }

  let wheels=[];
  for(let x of [-1.06,1.06]){
    for(let z of [-1.42,1.42]){
      let w=new THREE.Group();w.position.set(x,.41,z);
      let tire=mesh(w,new THREE.CylinderGeometry(.41,.41,.30,20),rubber);tire.rotation.z=PI/2;
      let rim=mesh(w,new THREE.CylinderGeometry(.26,.26,.315,14),chrome);rim.rotation.z=PI/2;
      let hub=mesh(w,new THREE.CylinderGeometry(.09,.09,.33,10),mat(color,.3,.7));hub.rotation.z=PI/2;
      g.add(w);wheels.push(w);
    }
  }
  return {group:g,wheels,tailLights,flames};
}

// =========================================================================
// 3D HIGHWAY ROAD OBSTACLES & TRACK HAZARDS (Barriers, Barrels, Oil, Boost)
// =========================================================================
function buildRoadHazards(){
  roadHazards.forEach(h=>scene.remove(h.group));
  roadHazards=[];

  const concreteMat=mat(0x9aa4ae,.85,.1);
  const redStripeMat=mat(0xe6293d,.5,.1);
  const whiteStripeMat=mat(0xf5f8fa,.5,.1);
  const amberBeaconMat=new THREE.MeshStandardMaterial({color:0xffb703,emissive:0xff9500,emissiveIntensity:2.2});
  const barrelOrange=mat(0xff6b00,.45,.15);
  const barrelWhite=mat(0xf4f7fa,.4,.1);
  const oilMat=new THREE.MeshStandardMaterial({color:0x0b0a14,roughness:.12,metalness:.88});
  const boostMat=new THREE.MeshStandardMaterial({color:0x00e5ff,emissive:0x00d9ff,emissiveIntensity:1.7,transparent:true,opacity:.85});

  // Create 26 reusable hazard objects
  for(let i=0;i<26;i++){
    const mod=i%4;
    const g=new THREE.Group();
    let type='BARRIER',halfW=1.75,halfL=.75,beacon=null;

    if(mod===0){
      // Concrete Highway Roadblock Barrier with Red/White Warning Board & Flashing Beacon
      type='BARRIER';
      halfW=1.82;halfL=.72;
      mesh(g,new THREE.BoxGeometry(3.6,.62,1.15),concreteMat,0,.31,0);
      for(let s=-2;s<=2;s++){
        mesh(g,new THREE.BoxGeometry(.68,.44,.32),Math.abs(s)%2===0?redStripeMat:whiteStripeMat,s*.70,.84,0);
      }
      beacon=mesh(g,new THREE.CylinderGeometry(.16,.20,.26,10),amberBeaconMat,0,1.18,0);
    } else if(mod===1){
      // 3 Reflective Construction Hazard Drums Cluster
      type='BARRELS';
      halfW=1.55;halfL=.85;
      const offsets=[[-.95,0],[.95,0],[0,-.55]];
      offsets.forEach(([ox,oz])=>{
        mesh(g,new THREE.CylinderGeometry(.42,.44,1.05,12),barrelOrange,ox,.525,oz);
        mesh(g,new THREE.CylinderGeometry(.445,.445,.22,12),barrelWhite,ox,.68,oz);
        mesh(g,new THREE.CylinderGeometry(.445,.445,.18,12),barrelWhite,ox,.32,oz);
      });
    } else if(mod===2){
      // Glossy Dark Oil Slick Patch on Road
      type='OILSLICK';
      halfW=1.70;halfL=2.65;
      const puddle=mesh(g,new THREE.CylinderGeometry(1.75,1.75,.04,16),oilMat,0,.03,0);
      puddle.scale.set(1,1,1.55);
    } else {
      // Risk-Reward Nitro Chevron Boost Strip
      type='BOOSTPAD';
      halfW=1.35;halfL=2.3;
      const pad=mesh(g,new THREE.PlaneGeometry(2.5,4.4),boostMat,0,.045,0);
      pad.rotation.x=-PI/2;
    }

    g.visible=false;
    scene.add(g);
    roadHazards.push({
      group:g,
      type,
      x:0,
      z:999,
      halfW,
      halfL,
      beacon,
      active:false,
      hitCooldown:0,
      knocked:false,
      vx:0,
      vy:0,
      vz:0
    });
  }
}

function resetHazardsForRace(){
  roadHazards.forEach(h=>{
    h.active=false;
    h.group.visible=false;
    h.group.position.set(0,0,999);
    h.group.rotation.set(0,0,0);
    h.hitCooldown=0;
    h.knocked=false;
  });
  nextWaveZ=-165;
  lastWaveIndex=0;
}

function spawnHazardWave(){
  const totalTrackLen=totalLaps*LAP_LENGTH;
  if(-nextWaveZ>totalTrackLen-110)return;

  // Avoid placing barriers directly underneath overhead lap gantries
  const distToGantry=Math.abs((-nextWaveZ)%LAP_LENGTH);
  if(distToGantry<28||distToGantry>LAP_LENGTH-28){
    nextWaveZ-=45;
    return;
  }

  lastWaveIndex++;
  // Moderate hazard count per wave: 1-2 on early levels, 2-3 on higher levels (always leaving 5+ of 8 lanes open!)
  const maxPerWave=level<=10?2:(level<=30?3:3);
  const count=1+Math.floor(Math.random()*maxPerWave);

  // Shuffle 8 highway lanes
  const pool=[...LANES_8].sort(()=>Math.random()-.5);
  const chosenLanes=pool.slice(0,count);

  chosenLanes.forEach((lx,idx)=>{
    // Find an inactive hazard of desired type
    let desiredType='BARRIER';
    const roll=Math.random();
    if(idx===count-1&&count>=2&&roll<.26){
      desiredType='BOOSTPAD';
    } else if(roll<.44){
      desiredType='BARRIER';
    } else if(roll<.76){
      desiredType='BARRELS';
    } else {
      desiredType='OILSLICK';
    }

    const h=roadHazards.find(item=>!item.active&&item.type===desiredType)||roadHazards.find(item=>!item.active);
    if(h){
      h.active=true;
      h.knocked=false;
      h.hitCooldown=0;
      h.x=lx;
      h.z=nextWaveZ+(Math.random()-.5)*10;
      h.group.position.set(h.x,0,h.z);
      h.group.rotation.set(0,0,0);
      h.group.visible=true;
    }
  });

  // Spacing between road obstacle waves scales moderately with level
  const gap=Math.max(88,136-level*.75)+Math.random()*26;
  nextWaveZ-=gap;
}

function updateAndResolveHazards(dt){
  // Spawn waves up to 440m ahead of player
  while(nextWaveZ>playerZ-440){
    spawnHazardWave();
    if(-nextWaveZ>totalLaps*LAP_LENGTH-110)break;
  }

  const pHalfW=1.04,pHalfL=2.25;

  for(let i=0;i<roadHazards.length;i++){
    const h=roadHazards[i];
    if(!h.active)continue;

    if(h.hitCooldown>0)h.hitCooldown-=dt;

    // Pulse amber beacon on barriers
    if(h.beacon){
      h.beacon.material.emissiveIntensity=1.2+Math.sin(performance.now()*.014+i)*1.2;
    }

    // Animate knocked barrels flying off
    if(h.knocked){
      h.vy-=26*dt;
      h.group.position.x+=h.vx*dt;
      h.group.position.y+=h.vy*dt;
      h.group.position.z+=h.vz*dt;
      h.group.rotation.x+=6*dt;
      h.group.rotation.z+=5*dt;
      if(h.group.position.y<-2||h.group.position.z>playerZ+35){
        h.active=false;
        h.group.visible=false;
      }
      continue;
    }

    // Recycle hazards once far behind the player
    if(h.z>playerZ+32){
      h.active=false;
      h.group.visible=false;
      continue;
    }

    // 1. Check Player <-> Road Hazard Collision
    if(h.hitCooldown<=0){
      const dx=Math.abs(lateral-h.x);
      const dz=Math.abs(playerZ-h.z);
      if(dx<(pHalfW+h.halfW)&&dz<(pHalfL+h.halfL)){
        h.hitCooldown=.65;

        if(h.type==='BARRIER'){
          playerZ=h.z+pHalfL+h.halfL+.35;
          progress=(-playerZ)/LAP_LENGTH;
          speed=Math.max(40,speed*.64);
          playerPitch=.09;
          shakeTime=.26;
          shakeIntensity=.48;
          applyCarDamage(5.5);
          spawnSparks(h.x,.7,h.z,18);
          playCrashSound(1.0);
          msg('⚠️ ROAD BARRIER HIT! (-SPEED & HEALTH)');
        } else if(h.type==='BARRELS'){
          h.knocked=true;
          h.vx=(lateral>=h.x?-1:1)*(12+Math.random()*8);
          h.vy=7+Math.random()*4;
          h.vz=-Math.max(15,speed*.22);
          speed=Math.max(50,speed*.82);
          shakeTime=.18;
          shakeIntensity=.30;
          applyCarDamage(3.0);
          spawnSparks(h.x,.6,h.z,12);
          playCrashSound(.75);
          msg('🚧 BARRELS SMASHED!');
        } else if(h.type==='OILSLICK'){
          const tyreLvl=getCarState(carIndex).tyres;
          oilSlipTimer=Math.max(.52,1.18-(tyreLvl-1)*.12);
          oilSlipDir=(Math.random()>.5?1:-1);
          latVel+=oilSlipDir*(11.5-(tyreLvl-1)*.8);
          playerSpin=oilSlipDir*.16;
          playTone(220,.22,'sawtooth',.08);
          msg('🛢️ OIL SLICK! TYRES SLIPPING!');
        } else if(h.type==='BOOSTPAD'){
          nitro=Math.min(100,nitro+24);
          speed=Math.min(getEffectiveCarStats(carIndex).effectiveMax+110,speed+22);
          playTone(740,.14,'triangle',.12,0);
          playTone(980,.18,'triangle',.12,.08);
          msg('⚡ NITRO PAD BOOST (+24% NITRO)!');
        }
      }
    }

    // 2. Check AI <-> Solid Barrier / Barrels Impact
    if((h.type==='BARRIER'||h.type==='BARRELS')&&!h.knocked){
      for(let j=0;j<ai.length;j++){
        const a=ai[j];
        if(a.stunTimer>0)continue;
        if(Math.abs(a.x-h.x)<(1.0+h.halfW)&&Math.abs(a.z-h.z)<(2.2+h.halfL)){
          a.speed*=.74;
          a.stunTimer=.65;
          a.latVel+=(a.x>=h.x?1:-1)*8;
          if(h.type==='BARRELS'){
            h.knocked=true;
            h.vx=(a.x>=h.x?-1:1)*14;
            h.vy=7;
            h.vz=-18;
          } else {
            a.z=h.z+2.2+h.halfL+.25;
          }
          spawnSparks(h.x,.65,h.z,8);
          break;
        }
      }
    }
  }
}

function initSparks(){
  sparks=[];
  const sparkGeo=new THREE.BoxGeometry(.14,.14,.28);
  for(let i=0;i<54;i++){
    const m=new THREE.MeshBasicMaterial({color:i%2===0?0xffcf40:0xff6b2b});
    const p=new THREE.Mesh(sparkGeo,m);
    p.visible=false;
    scene.add(p);
    sparks.push({mesh:p,vx:0,vy:0,vz:0,life:0});
  }
}

function spawnSparks(x,y,z,count=14){
  let spawned=0;
  for(let i=0;i<sparks.length&&spawned<count;i++){
    const s=sparks[i];
    if(s.life<=0){
      s.mesh.position.set(x+(Math.random()-.5)*.6,y+Math.random()*.4,z+(Math.random()-.5)*.8);
      s.vx=(Math.random()-.5)*18;
      s.vy=3+Math.random()*8;
      s.vz=(Math.random()-.5)*18;
      s.life=.25+Math.random()*.2;
      s.mesh.visible=true;
      spawned++;
    }
  }
}

function updateSparks(dt){
  for(let i=0;i<sparks.length;i++){
    const s=sparks[i];
    if(s.life>0){
      s.life-=dt;
      s.vy-=24*dt;
      s.mesh.position.x+=s.vx*dt;
      s.mesh.position.y+=s.vy*dt;
      s.mesh.position.z+=s.vz*dt;
      s.mesh.scale.setScalar(Math.max(.1,s.life*2.8));
      if(s.life<=0)s.mesh.visible=false;
    }
  }
}

function buildProEnvironment(){
  chunks=[];gantries=[];distantMountains=[];

  const skyGeo=new THREE.SphereGeometry(480,24,16);
  const skyCanvas=document.createElement('canvas');skyCanvas.width=32;skyCanvas.height=256;
  const sctx=skyCanvas.getContext('2d');
  const sg=sctx.createLinearGradient(0,0,0,256);
  sg.addColorStop(0,'#1b4f82');
  sg.addColorStop(0.42,'#5899c9');
  sg.addColorStop(0.55,'#b8ddf2');
  sg.addColorStop(0.62,'#ffe3b8');
  sg.addColorStop(1,'#385936');
  sctx.fillStyle=sg;sctx.fillRect(0,0,32,256);
  const skyTex=new THREE.CanvasTexture(skyCanvas);
  skyDome=new THREE.Mesh(skyGeo,new THREE.MeshBasicMaterial({map:skyTex,side:THREE.BackSide,depthWrite:false}));
  scene.add(skyDome);

  const mtnMat1=mat(0x4b6880,.92,.05),mtnMat2=mat(0x638299,.9,.05),snowMat=mat(0xeef6fc,.7,.1);
  for(let i=0;i<24;i++){
    const ang=(i/24)*TWO;
    const dist=365+(i%4)*25;
    const h=45+(i*19%55);
    const r=42+(i*13%30);
    const mGroup=new THREE.Group();
    mesh(mGroup,new THREE.ConeGeometry(r,h,6),i%2?mtnMat1:mtnMat2,0,h/2-4,0);
    mesh(mGroup,new THREE.ConeGeometry(r*.36,h*.36,6),snowMat,0,h*.82-4,0);
    mGroup.position.set(Math.cos(ang)*dist,0,Math.sin(ang)*dist);
    mGroup.rotation.y=i*.7;
    scene.add(mGroup);
    distantMountains.push({obj:mGroup,baseX:Math.cos(ang)*dist,baseZ:Math.sin(ang)*dist});
  }

  const asphaltTex=makeAsphaltTexture();
  asphaltTex.repeat.set(1,3);
  const roadMat=new THREE.MeshStandardMaterial({map:asphaltTex,roughness:.85,metalness:.08});
  const grassMat=mat(0x3a6936,.96,0);
  const darkGrassMat=mat(0x2e572c,.96,0);
  const gravelMat=mat(0x9ca3a8,.95,0);
  const runoffMat=mat(0x165a8a,.75,.1);
  const wallMat=mat(0xc9d3dc,.65,.2);
  const railMat=mat(0x7c8c9c,.35,.75);
  const standBaseMat=mat(0x485b6e,.72,.2);
  const roofMat=mat(0x0c88a8,.3,.55);
  const glassMat=new THREE.MeshStandardMaterial({color:0x16384f,metalness:.65,roughness:.18});
  const trunkMat=mat(0x5b3d28,.9,0);
  const foliage1=mat(0x245233,.88,0);
  const foliage2=mat(0x336b41,.88,0);
  const poleMat=mat(0x637687,.35,.7);
  const lampGlow=new THREE.MeshStandardMaterial({color:0xf2fbff,emissive:0xcbeeff,emissiveIntensity:1.8});

  const bannerTexA=makeBannerTexture('NITRO RUSH GT','#006b8f','#00b4d8','#ffb52e');
  const bannerTexB=makeBannerTexture('APEX CHAMPIONSHIP','#14243b','#24456e','#00e5ff');
  const bannerMatA=new THREE.MeshBasicMaterial({map:bannerTexA});
  const bannerMatB=new THREE.MeshBasicMaterial({map:bannerTexB});

  for(let c=0;c<NUM_CHUNKS;c++){
    const g=new THREE.Group();

    const road=mesh(g,new THREE.PlaneGeometry(ROAD_WIDTH,CHUNK_LEN),roadMat,0,.02,0);
    road.rotation.x=-PI/2;road.receiveShadow=true;

    for(let s of [-1,1]){
      for(let k=0;k<8;k++){
        const kz=-CHUNK_LEN/2+(k+.5)*(CHUNK_LEN/8);
        mesh(g,new THREE.BoxGeometry(.95,.14,CHUNK_LEN/8),mat(k%2===0?0xd92638:0xf4f6f8,.5,.1),s*(ROAD_WIDTH/2+.48),.07,kz);
      }
      const apron=mesh(g,new THREE.PlaneGeometry(3.2,CHUNK_LEN),runoffMat,s*(ROAD_WIDTH/2+2.55),.015,0);
      apron.rotation.x=-PI/2;
      const gravel=mesh(g,new THREE.PlaneGeometry(3.5,CHUNK_LEN),gravelMat,s*(ROAD_WIDTH/2+5.9),.01,0);
      gravel.rotation.x=-PI/2;
      const grass=mesh(g,new THREE.PlaneGeometry(240,CHUNK_LEN),c%2===0?grassMat:darkGrassMat,s*(ROAD_WIDTH/2+127.6),0,0);
      grass.rotation.x=-PI/2;grass.receiveShadow=true;

      const bx=s*(ROAD_WIDTH/2+7.8);
      const wall=mesh(g,new THREE.BoxGeometry(.75,1.15,CHUNK_LEN),wallMat,bx,.58,0);
      wall.castShadow=true;
      mesh(g,new THREE.BoxGeometry(.25,.25,CHUNK_LEN),railMat,bx,1.45,0);
      for(let p=-18;p<=18;p+=12){
        mesh(g,new THREE.BoxGeometry(.18,1.9,.18),poleMat,bx,.95,p);
      }

      if(c%2===0){
        const lx=s*(ROAD_WIDTH/2+9.5);
        mesh(g,new THREE.CylinderGeometry(.16,.26,14,8),poleMat,lx,7,0);
        mesh(g,new THREE.BoxGeometry(2.6,.28,.6),poleMat,lx-s*.8,13.9,0);
        mesh(g,new THREE.BoxGeometry(2.1,.22,.7),lampGlow,lx-s*.8,13.65,0);
      }

      const mod=c%4;
      if(mod===0||mod===1){
        const gx=s*(ROAD_WIDTH/2+17.5);
        const stand=new THREE.Group();
        const base=mesh(stand,new THREE.BoxGeometry(10,6.5,CHUNK_LEN*.86),standBaseMat,0,3.25,0);
        base.castShadow=true;
        const rowColors=[0xd93848,0x1d6fa5,0xf2b632,0x2a9d68,0xe8eef5];
        for(let r=0;r<5;r++){
          mesh(stand,new THREE.BoxGeometry(1.1,.35,CHUNK_LEN*.82),mat(rowColors[(r+c)%5],.65),
            -s*(3.8-r*.85),1.1+r*1.05,0);
        }
        const roof=mesh(stand,new THREE.BoxGeometry(12.2,.45,CHUNK_LEN*.9),roofMat,-s*.8,7.3,0);
        roof.rotation.z=s*.08;
        mesh(stand,new THREE.BoxGeometry(.25,2.2,CHUNK_LEN*.72),
          (c+(s>0?1:0))%2===0?bannerMatA:bannerMatB,-s*5.15,2.2,0);
        stand.position.set(gx,0,0);
        g.add(stand);
      } else if(mod===2){
        const px=s*(ROAD_WIDTH/2+18.5);
        const bldg=new THREE.Group();
        mesh(bldg,new THREE.BoxGeometry(11,7.5,CHUNK_LEN*.76),mat(0x324659,.45,.3),0,3.75,0);
        mesh(bldg,new THREE.BoxGeometry(11.6,.55,CHUNK_LEN*.8),roofMat,0,7.7,0);
        mesh(bldg,new THREE.BoxGeometry(.2,3.4,CHUNK_LEN*.66),glassMat,-s*5.52,4.6,0);
        mesh(bldg,new THREE.BoxGeometry(.25,2.0,CHUNK_LEN*.68),bannerMatB,-s*5.56,1.6,0);
        bldg.position.set(px,0,0);
        g.add(bldg);
      } else {
        for(let t=0;t<5;t++){
          const tz=-18+t*9;
          const tx=s*(ROAD_WIDTH/2+13+(t%3)*7.5);
          const th=5.5+(t%3)*2.2;
          const tree=new THREE.Group();
          mesh(tree,new THREE.CylinderGeometry(.22,.36,th*.45,7),trunkMat,0,th*.22,0);
          mesh(tree,new THREE.ConeGeometry(2.1,th*.65,8),t%2?foliage1:foliage2,0,th*.62,0);
          mesh(tree,new THREE.ConeGeometry(1.5,th*.5,8),t%2?foliage2:foliage1,0,th*.88,0);
          tree.position.set(tx,0,tz);
          g.add(tree);
        }
        mesh(g,new THREE.BoxGeometry(.22,1.6,CHUNK_LEN*.78),bannerMatA,s*(ROAD_WIDTH/2+8.2),1.8,0);
      }
    }

    scene.add(g);
    chunks.push(g);
  }

  const checkTex=makeCheckeredTexture();
  const checkMat=new THREE.MeshBasicMaterial({map:checkTex});
  for(let l=0;l<=5;l++){
    const gz=-l*LAP_LENGTH;
    const gg=new THREE.Group();
    const stripe=mesh(gg,new THREE.PlaneGeometry(ROAD_WIDTH,2.4),checkMat,0,.04,0);
    stripe.rotation.x=-PI/2;
    for(let s of [-1,1]){
      const pil=mesh(gg,new THREE.BoxGeometry(.9,10.5,.9),mat(0x283a4b,.4,.7),s*(ROAD_WIDTH/2+1.2),5.25,0);
      pil.castShadow=true;
    }
    mesh(gg,new THREE.BoxGeometry(ROAD_WIDTH+3.6,1.6,1.2),mat(0x0c2238,.35,.6),0,9.8,0);
    const label=l===0?'START':(l===totalLaps?'FINISH':'LAP '+l);
    const gantryTex=makeBannerTexture(label,'#061a2e','#0a3d62','#ffe477');
    const signMesh=mesh(gg,new THREE.BoxGeometry(ROAD_WIDTH*.85,1.25,.15),new THREE.MeshBasicMaterial({map:gantryTex}),0,9.8,.65);
    for(let lx=-9;lx<=9;lx+=3){
      mesh(gg,new THREE.CylinderGeometry(.28,.28,.35,14),
        new THREE.MeshStandardMaterial({color:l===0?0x00ff88:0xffb52e,emissive:l===0?0x00ff88:0xffb52e,emissiveIntensity:1.6}),
        lx,8.7,.55).rotation.x=PI/2;
    }
    gg.position.set(0,0,gz);
    scene.add(gg);
    gantries.push({group:gg,signMesh,lapIndex:l});
  }
}

function updateGantryLabels(){
  gantries.forEach(item=>{
    const l=item.lapIndex;
    const label=l===0?'START LINE':(l===totalLaps?'FINISH LINE':(l<totalLaps?'LAP '+(l+1)+' GATE':'SECTOR'));
    const tex=makeBannerTexture(label,'#061a2e','#0a3d62',l===totalLaps?'#ffe477':'#00e5ff');
    item.signMesh.material.map.dispose();
    item.signMesh.material.map=tex;
    item.signMesh.material.needsUpdate=true;
    item.group.visible=l<=totalLaps;
  });
}

// =========================================================================
// PREMIUM PROCEDURAL SUPERCAR SOUND ENGINE + IMPACT CRASH FX
// =========================================================================
let audio=null,subOsc=null,midOsc=null,growlOsc=null,engineFilter=null,engineGain=null;
let windGain=null,tireGain=null,turboOsc=null,turboGain=null,masterGain=null;
let soundOn=localStorage.getItem('nitroSoundOn')!=='false';
let currentGear=1;

function syncSoundUI(){
  $('soundBtn').textContent=soundOn?'🔊':'🔇';
  $('settingsSoundBtn').textContent=soundOn?'🔊 SOUND: ON':'🔇 SOUND: OFF';
  $('soundStateLabel').textContent=soundOn?'ON':'OFF';
  $('soundStateLabel').style.color=soundOn?'#43dc85':'#ff526a';
}

function initAudio(){
  try{
    if(audio){if(audio.state==='suspended')audio.resume();return;}
    const AC=window.AudioContext||window.webkitAudioContext;
    if(!AC)return;
    audio=new AC();
    masterGain=audio.createGain();
    masterGain.gain.value=.75;
    masterGain.connect(audio.destination);

    subOsc=audio.createOscillator();subOsc.type='sine';
    midOsc=audio.createOscillator();midOsc.type='triangle';
    growlOsc=audio.createOscillator();growlOsc.type='sawtooth';

    const subGain=audio.createGain();subGain.gain.value=.55;
    const midGain=audio.createGain();midGain.gain.value=.32;
    const growlGain=audio.createGain();growlGain.gain.value=.16;

    engineFilter=audio.createBiquadFilter();
    engineFilter.type='lowpass';
    engineFilter.frequency.value=240;
    engineFilter.Q.value=1.2;

    engineGain=audio.createGain();
    engineGain.gain.value=0;

    subOsc.connect(subGain);subGain.connect(engineFilter);
    midOsc.connect(midGain);midGain.connect(engineFilter);
    growlOsc.connect(growlGain);growlGain.connect(engineFilter);

    engineFilter.connect(engineGain);
    engineGain.connect(masterGain);

    subOsc.start();midOsc.start();growlOsc.start();

    const bufLen=audio.sampleRate*2;
    const noiseBuf=audio.createBuffer(1,bufLen,audio.sampleRate);
    const nd=noiseBuf.getChannelData(0);
    for(let i=0;i<bufLen;i++)nd[i]=(Math.random()*2-1)*.35;

    const windSrc=audio.createBufferSource();
    windSrc.buffer=noiseBuf;windSrc.loop=true;
    const windFilter=audio.createBiquadFilter();
    windFilter.type='lowpass';windFilter.frequency.value=320;
    windGain=audio.createGain();windGain.gain.value=0;
    windSrc.connect(windFilter);windFilter.connect(windGain);windGain.connect(masterGain);
    windSrc.start();

    const tireSrc=audio.createBufferSource();
    tireSrc.buffer=noiseBuf;tireSrc.loop=true;
    const tireFilter=audio.createBiquadFilter();
    tireFilter.type='bandpass';tireFilter.frequency.value=950;tireFilter.Q.value=1.4;
    tireGain=audio.createGain();tireGain.gain.value=0;
    tireSrc.connect(tireFilter);tireFilter.connect(tireGain);tireGain.connect(masterGain);
    tireSrc.start();

    turboOsc=audio.createOscillator();turboOsc.type='sine';
    turboGain=audio.createGain();turboGain.gain.value=0;
    turboOsc.connect(turboGain);turboGain.connect(masterGain);
    turboOsc.start();
  }catch(e){}
}

function playTone(freq,dur,type='sine',vol=.12,delay=0){
  if(!audio||!soundOn)return;
  try{
    const t=audio.currentTime+delay;
    const o=audio.createOscillator();
    const g=audio.createGain();
    o.type=type;o.frequency.setValueAtTime(freq,t);
    g.gain.setValueAtTime(.001,t);
    g.gain.linearRampToValueAtTime(vol,t+.015);
    g.gain.exponentialRampToValueAtTime(.0008,t+dur);
    o.connect(g);g.connect(masterGain);
    o.start(t);o.stop(t+dur+.02);
  }catch(e){}
}

function playCrashSound(intensity=1){
  if(!audio||!soundOn)return;
  const nowPerf=performance.now();
  if(nowPerf-lastCrashSound<120)return;
  lastCrashSound=nowPerf;
  try{
    const t=audio.currentTime;
    const vol=clamp(intensity,.25,1.0);
    const o=audio.createOscillator();
    const og=audio.createGain();
    o.type='triangle';
    o.frequency.setValueAtTime(115*vol+45,t);
    o.frequency.exponentialRampToValueAtTime(32,t+.18);
    og.gain.setValueAtTime(.28*vol,t);
    og.gain.exponentialRampToValueAtTime(.001,t+.19);
    o.connect(og);og.connect(masterGain);
    o.start(t);o.stop(t+.2);

    const len=Math.floor(audio.sampleRate*.16);
    const b=audio.createBuffer(1,len,audio.sampleRate);
    const d=b.getChannelData(0);
    for(let i=0;i<len;i++)d[i]=(Math.random()*2-1)*Math.pow(1-i/len,1.4);
    const src=audio.createBufferSource();src.buffer=b;
    const f=audio.createBiquadFilter();f.type='bandpass';f.frequency.setValueAtTime(620,t);f.Q.value=.9;
    const ng=audio.createGain();ng.gain.setValueAtTime(.22*vol,t);ng.gain.exponentialRampToValueAtTime(.001,t+.16);
    src.connect(f);f.connect(ng);ng.connect(masterGain);
    src.start(t);
  }catch(e){}
}

function playShiftWhoosh(){
  if(!audio||!soundOn)return;
  try{
    const t=audio.currentTime;
    const len=Math.floor(audio.sampleRate*.14);
    const b=audio.createBuffer(1,len,audio.sampleRate);
    const d=b.getChannelData(0);
    for(let i=0;i<len;i++)d[i]=(Math.random()*2-1)*(1-i/len);
    const src=audio.createBufferSource();src.buffer=b;
    const f=audio.createBiquadFilter();f.type='bandpass';f.frequency.setValueAtTime(750,t);f.Q.value=1.2;
    const g=audio.createGain();g.gain.setValueAtTime(.06,t);g.gain.exponentialRampToValueAtTime(.001,t+.14);
    src.connect(f);f.connect(g);g.connect(masterGain);
    src.start(t);
  }catch(e){}
}

function playWinFanfare(){
  playTone(523.25,.16,'triangle',.14,0);
  playTone(659.25,.16,'triangle',.14,.13);
  playTone(783.99,.16,'triangle',.14,.26);
  playTone(1046.5,.45,'triangle',.16,.39);
}

function computeGearAndRpm(spd){
  const thresholds=[0,68,126,184,240,298,480];
  let g=1;
  for(let i=1;i<=6;i++){
    if(spd>=thresholds[i-1])g=i;
  }
  const low=thresholds[g-1],high=thresholds[g];
  const ratio=clamp((spd-low)/(high-low),0,1);
  const normRpm=g===1?(.18+ratio*.82):(.36+ratio*.64);
  return {gear:g,normRpm};
}

function audioUpdate(){
  if(!audio||!soundOn)return;
  const now=audio.currentTime;
  const active=state==='RACING'||state==='COUNTDOWN';
  const boost=(held.nitro||keys.Space||keys.ShiftLeft)&&nitro>0&&state==='RACING';
  const throttle=held.accelerate||keys.ArrowUp||keys.KeyW||boost;

  const {gear,normRpm}=computeGearAndRpm(speed);
  if(state==='RACING'&&gear!==currentGear){
    if(gear>currentGear&&speed>40)playShiftWhoosh();
    currentGear=gear;
  }
  $('gearHud').textContent=currentGear;

  const revBoost=(state==='COUNTDOWN'&&throttle)?.28:0;
  const effectiveRpm=clamp(normRpm+revBoost+(boost?.12:0),0,1.15);
  const baseFreq=35+effectiveRpm*66;

  subOsc.frequency.setTargetAtTime(baseFreq,now,.045);
  midOsc.frequency.setTargetAtTime(baseFreq*1.5,now,.045);
  growlOsc.frequency.setTargetAtTime(baseFreq*2.0,now,.045);

  const cutoff=175+effectiveRpm*250+(throttle?65:0)+(boost?95:0);
  engineFilter.frequency.setTargetAtTime(cutoff,now,.06);

  const targetVol=active?(.11+effectiveRpm*.13+(throttle?.04:0)):.0001;
  engineGain.gain.setTargetAtTime(targetVol,now,.08);

  windGain.gain.setTargetAtTime(active?Math.min(.09,speed/3800):0,now,.15);
  const slipping=oilSlipTimer>0||Math.abs(latVel)>8.5;
  tireGain.gain.setTargetAtTime(state==='RACING'&&slipping?Math.min(.05,Math.max(.025,Math.abs(latVel)/250)):0,now,.06);

  turboOsc.frequency.setTargetAtTime(boost?360+speed*.85:180,now,.06);
  turboGain.gain.setTargetAtTime(boost?.032:0,now,.07);
}

function toggleSound(){
  soundOn=!soundOn;
  localStorage.setItem('nitroSoundOn',String(soundOn));
  syncSoundUI();
  if(soundOn){initAudio();playTone(660,.1,'sine',.08);}
  else if(engineGain)engineGain.gain.setTargetAtTime(0,audio.currentTime,.05);
}

// =========================================================================
// SCENE SETUP, BALANCED MODERATE 10-CAR RACE & COLLISION PHYSICS
// =========================================================================
function build(){
  detectHardwarePower();
  scene=new THREE.Scene();
  scene.background=new THREE.Color(0x8ec4e6);
  scene.fog=new THREE.FogExp2(0x9bcbe8,.0020);

  camera=new THREE.PerspectiveCamera(66,innerWidth/innerHeight,.1,520);
  renderer=new THREE.WebGLRenderer({antialias:deviceTier!=='LOW',powerPreference:'high-performance'});
  renderer.setSize(innerWidth,innerHeight);
  renderer.shadowMap.type=THREE.PCFSoftShadowMap;
  renderer.outputEncoding=THREE.sRGBEncoding;
  renderer.toneMapping=THREE.ACESFilmicToneMapping;
  renderer.toneMappingExposure=1.12;
  $('game').appendChild(renderer.domElement);

  clock=new THREE.Clock();
  hemiLight=new THREE.HemisphereLight(0xe4f5ff,0x355230,1.35);
  scene.add(hemiLight);

  sunLight=new THREE.DirectionalLight(0xffedd2,2.35);
  sunLight.position.set(-55,95,45);
  sunLight.shadow.mapSize.set(1024,1024);
  sunLight.shadow.camera.left=-90;
  sunLight.shadow.camera.right=90;
  sunLight.shadow.camera.top=90;
  sunLight.shadow.camera.bottom=-90;
  scene.add(sunLight);
  scene.add(sunLight.target);
  scene.add(new THREE.DirectionalLight(0x88c2ff,.45));

  applyFpsSettings();
  syncSoundUI();
  buildProEnvironment();
  buildRoadHazards();
  initSparks();
  player=makeCar(cars[0].color,true);
  scene.add(player.group);
  recycleRoadChunks();

  bind();
  window.addEventListener('resize',resize);
  requestAnimationFrame(animate);
}

function syncCoinsUI(){
  const val=Math.max(0,Math.round(coins));
  $('homeCoinsBadge').textContent='🪙 '+val;
  $('garageCoinsVal').textContent='🪙 '+val;
}

function setCar(i){
  carIndex=(i+cars.length)%cars.length;
  const st=getEffectiveCarStats(carIndex);
  $('carName').textContent=st.base.name;
  $('carStats').textContent='TOP SPEED '+st.effectiveMax+' KM/H · HANDLING '+st.effectiveHandling+' · '+st.base.trait;
  $('carUpgradeSummary').textContent='⚙️ ENGINE LV.'+st.up.engine+' · 🛞 TYRES LV.'+st.up.tyres+' · 🛡️ '+Math.round(st.up.condition)+'% HEALTH';
  let c='#'+st.base.color.toString(16).padStart(6,'0');
  $('carColor').style.background=c;
  $('carColor').style.boxShadow='0 0 20px '+c;
  syncCoinsUI();
  if($('garageOverlay').style.display==='flex')renderGarage();
}
$('carPrev').onclick=()=>setCar(carIndex-1);
$('carNext').onclick=()=>setCar(carIndex+1);

// =========================================================================
// REPAIR & UPGRADE GARAGE UI + PAID TRANSACTIONS
// =========================================================================
function showGarageToast(text,color='#ffe477'){
  $('garageToast').style.color=color;
  $('garageToast').textContent=text;
  clearTimeout(window._gToastTimer);
  window._gToastTimer=setTimeout(()=>{$('garageToast').textContent='';},2400);
}

function renderGarage(){
  syncCoinsUI();
  const st=getEffectiveCarStats(carIndex);
  const up=st.up;
  const cond=Math.round(up.condition);

  $('garageCarName').textContent=st.base.name;
  $('garageCarSpecs').textContent='SPEED '+st.effectiveMax+' KM/H · GRIP '+st.effectiveHandling+' · ACCEL '+Math.round(st.effectiveAcc);

  // 1. Paid Repair Section
  $('repairPctBadge').textContent=cond+'% HEALTH';
  const hColor=cond>70?'#43dc85':(cond>40?'#ffe477':'#ff526a');
  $('repairPctBadge').style.borderColor=hColor;
  $('repairPctBadge').style.color=hColor;
  $('repairHealthBar').style.width=cond+'%';
  $('repairHealthBar').style.background=cond>70?'linear-gradient(90deg,#43dc85,#00e5ff)':(cond>40?'#ffb52e':'#ff526a');

  const repCost=getRepairCost(cond);
  const repBtn=$('repairCarBtn');
  if(cond>=100){
    $('repairStatusDesc').textContent='Car is at 100% peak health! Road barriers & collisions cause wear and reduce speed.';
    repBtn.textContent='✅ CAR AT 100% (NO REPAIR NEEDED)';
    repBtn.classList.add('disabledBtn');
  } else {
    const penaltyPct=Math.round((1-st.condFactor)*100);
    $('repairStatusDesc').textContent='Damaged ('+cond+'%): Losing ~'+penaltyPct+'% speed & power. Repair with Coins to restore 100%!';
    repBtn.textContent='🔧 REPAIR TO 100% (🪙 '+repCost+' COINS)';
    if(coins>=repCost)repBtn.classList.remove('disabledBtn');
    else repBtn.classList.add('disabledBtn');
  }

  // 2. Engine Upgrade Section
  $('engineLvlBadge').textContent='LV. '+up.engine+' / 6';
  const engBonusTotal=(up.engine-1)*10;
  const engBtn=$('upgradeEngineBtn');
  if(up.engine>=6){
    $('engineUpgradeDesc').textContent='MAXED OUT! Current Bonus: +'+engBonusTotal+' KM/H Top Speed & +'+((up.engine-1)*7)+'% Acceleration.';
    engBtn.textContent='★ ENGINE MAXED (LV. 6)';
    engBtn.classList.add('disabledBtn');
  } else {
    const eCost=getEngineUpgradeCost(up.engine);
    $('engineUpgradeDesc').textContent='Current Bonus: +'+engBonusTotal+' KM/H · Next Lv.'+(up.engine+1)+': +10 KM/H Speed & +7% Accel.';
    engBtn.textContent='⚙️ UPGRADE ENGINE → LV.'+(up.engine+1)+' (🪙 '+eCost+' COINS)';
    if(coins>=eCost)engBtn.classList.remove('disabledBtn');
    else engBtn.classList.add('disabledBtn');
  }

  // 3. Tyres Upgrade Section
  $('tyresLvlBadge').textContent='LV. '+up.tyres+' / 6';
  const tyreBonusTotal=(up.tyres-1)*10;
  const tyreBtn=$('upgradeTyresBtn');
  if(up.tyres>=6){
    $('tyresUpgradeDesc').textContent='MAXED OUT! Current Bonus: +'+tyreBonusTotal+'% Steering Grip & Oil-Slick Recovery.';
    tyreBtn.textContent='★ TYRES MAXED (LV. 6)';
    tyreBtn.classList.add('disabledBtn');
  } else {
    const tCost=getTyresUpgradeCost(up.tyres);
    $('tyresUpgradeDesc').textContent='Current Bonus: +'+tyreBonusTotal+'% Grip · Next Lv.'+(up.tyres+1)+': +10% Steering & Oil-Slick Recovery.';
    tyreBtn.textContent='🛞 UPGRADE TYRES → LV.'+(up.tyres+1)+' (🪙 '+tCost+' COINS)';
    if(coins>=tCost)tyreBtn.classList.remove('disabledBtn');
    else tyreBtn.classList.add('disabledBtn');
  }
}

function openGarage(){
  initAudio();
  $('garageOverlay').style.display='flex';
  renderGarage();
}

$('repairCarBtn').onclick=()=>{
  const up=getCarState(carIndex);
  const cond=Math.round(up.condition);
  if(cond>=100){
    showGarageToast('Car is already at 100% health!','#8affbe');
    return;
  }
  const cost=getRepairCost(cond);
  if(coins<cost){
    playTone(180,.18,'sawtooth',.12);
    showGarageToast('❌ Not enough Coins! Need 🪙 '+cost+' Coins (Win levels to earn Coins).','#ff8495');
    return;
  }
  coins-=cost;
  up.condition=100;
  saveEconomy();
  playTone(620,.12,'triangle',.14,0);
  playTone(880,.18,'triangle',.14,.1);
  setCar(carIndex);
  showGarageToast('✅ Car Repaired to 100% (-🪙 '+cost+' Coins)!','#43dc85');
};

$('upgradeEngineBtn').onclick=()=>{
  const up=getCarState(carIndex);
  if(up.engine>=6)return;
  const cost=getEngineUpgradeCost(up.engine);
  if(coins<cost){
    playTone(180,.18,'sawtooth',.12);
    showGarageToast('❌ Need 🪙 '+cost+' Coins for Engine Upgrade! Win races to earn Coins.','#ff8495');
    return;
  }
  coins-=cost;
  up.engine++;
  saveEconomy();
  playTone(520,.11,'triangle',.14,0);
  playTone(780,.16,'triangle',.14,.09);
  setCar(carIndex);
  showGarageToast('⚙️ Engine Upgraded to Lv.'+up.engine+' (+10 KM/H Top Speed)!','#ffe477');
};

$('upgradeTyresBtn').onclick=()=>{
  const up=getCarState(carIndex);
  if(up.tyres>=6)return;
  const cost=getTyresUpgradeCost(up.tyres);
  if(coins<cost){
    playTone(180,.18,'sawtooth',.12);
    showGarageToast('❌ Need 🪙 '+cost+' Coins for Tyres Upgrade! Win races to earn Coins.','#ff8495');
    return;
  }
  coins-=cost;
  up.tyres++;
  saveEconomy();
  playTone(560,.11,'triangle',.14,0);
  playTone(840,.16,'triangle',.14,.09);
  setCar(carIndex);
  showGarageToast('🛞 Racing Tyres Upgraded to Lv.'+up.tyres+' (+10% Grip & Control)!','#75f3ff');
};

function renderLevels(){
  let grid=$('levelGrid');grid.innerHTML='';
  for(let i=1;i<=50;i++){
    let isLocked=i>maxUnlocked;
    let isDone=completed.includes(i);
    let isSel=i===selectedLevel;
    let b=document.createElement('button');
    b.className='level'+(isLocked?' locked':'')+(isDone?' done':'')+(isSel?' activeLvl':'');
    b.textContent=isLocked?'🔒 '+i:(i+(isDone?' ✓':''));
    b.disabled=isLocked;
    if(!isLocked){
      b.onclick=()=>{selectedLevel=i;updateLevelUI()};
    }
    grid.appendChild(b);
  }
  const diff=getDifficultyInfo(selectedLevel);
  $('difficultyBadge').textContent='LEVEL '+selectedLevel+' · '+diff.tier;
  const replayTag=completed.includes(selectedLevel)?' (WON · REPLAYABLE)':'';
  $('progressText').textContent='SELECTED: LEVEL '+selectedLevel+replayTag+' · '+completed.length+'/50 WON';
}

function updateLevelUI(){
  renderLevels();
  const isReplay=completed.includes(selectedLevel);
  $('startBtn').textContent=(isReplay?'REPLAY LEVEL ':'START LEVEL ')+selectedLevel+' ▶';
}

$('laps3').onclick=()=>{totalLaps=3;$('laps3').classList.add('selected');$('laps5').classList.remove('selected')};
$('laps5').onclick=()=>{totalLaps=5;$('laps5').classList.add('selected');$('laps3').classList.remove('selected')};

// TRUE MODERATE DIFFICULTY CURVE (Levels 1 to 50)
function levelAI(i){
  // i = 0..8 (0-3 midfield pack, 4-6 challengers, 7-8 podium rivals)
  // Level 1: 248 - 266 km/h (Starter Viper GT is 286 km/h — competitive, not trivially easy!)
  // Level 25: 279 - 297 km/h
  // Level 50: 312 - 330 km/h (Winnable with upgraded supercars & clean obstacle dodging)
  const base=246+level*1.32;
  return base+i*2.1+Math.random()*2.5;
}

function resetCars(){
  if(player)scene.remove(player.group);
  ai.forEach(a=>scene.remove(a.car.group));
  ai=[];

  player=makeCar(cars[carIndex].color,true);
  scene.add(player.group);

  playerZ=0;progress=0;lateral=0;latVel=0;currentGear=1;
  playerPitch=0;playerRoll=0;playerSpin=0;shakeTime=0;oilSlipTimer=0;
  player.group.position.set(0,0,0);
  player.group.rotation.set(0,0,0);

  // 9 AI Rivals in staggered starting grid across the 34m 8-Lane Highway (10 cars total!)
  const gridSlots=[
    {x:-10.5,z:-8.0},
    {x: 10.5,z:-8.0},
    {x: -6.3,z:-14.5},
    {x:  6.3,z:-14.5},
    {x:  0.0,z:-21.0},
    {x:-12.6,z:-27.5},
    {x: 12.6,z:-27.5},
    {x: -6.3,z:-34.0},
    {x:  6.3,z:-34.0}
  ];

  for(let i=0;i<9;i++){
    let car=makeCar(aiColors[i%aiColors.length],false);
    scene.add(car.group);
    let slot=gridSlots[i];
    car.group.position.set(slot.x,0,slot.z);
    ai.push({
      car,
      z:slot.z,
      x:slot.x,
      targetX:slot.x,
      latVel:0,
      roll:0,
      pitch:0,
      spin:0,
      stunTimer:0,
      nitro:45+i*5,
      boosting:false,
      boostTimer:0,
      laneTimer:1.4+Math.random()*1.8,
      progress:-slot.z/LAP_LENGTH,
      speed:0,
      topSpeed:levelAI(i),
      skill:i
    });
  }

  updateGantryLabels();
  resetHazardsForRace();
  recycleRoadChunks();
}

function recycleRoadChunks(){
  const baseIdx=Math.floor((-playerZ)/CHUNK_LEN)-4;
  for(let i=0;i<NUM_CHUNKS;i++){
    const worldIdx=baseIdx+i;
    const chunk=chunks[((worldIdx%NUM_CHUNKS)+NUM_CHUNKS)%NUM_CHUNKS];
    chunk.position.z=-worldIdx*CHUNK_LEN;
  }
  if(skyDome)skyDome.position.set(0,0,playerZ);
  distantMountains.forEach(m=>{
    m.obj.position.set(m.baseX,0,playerZ+m.baseZ);
  });
  sunLight.position.set(-55,95,playerZ+45);
  sunLight.target.position.set(0,0,playerZ-30);
  sunLight.target.updateMatrixWorld();
}

function startRace(){
  initAudio();
  level=selectedLevel;
  resetCars();
  speed=0;nitro=100;lap=1;raceTime=0;finished=false;
  state='COUNTDOWN';countdown=3;lastCountInt=4;
  held={left:false,right:false,accelerate:false,brake:false,nitro:false};

  $('overlay').style.display='none';
  $('settingsOverlay').style.display='none';
  $('garageOverlay').style.display='none';
  $('hud').style.display='flex';
  $('telemetryRow').style.display='flex';
  updateFtsDisplay(targetFps===120?60:targetFps);
  updateCondHud();
  $('raceBottom').style.display='flex';
  $('speedPanel').style.display='block';
  $('countdown').style.display='block';
  $('message').style.display='none';
  $('lap').textContent='1/'+totalLaps;
  $('position').textContent='10/10';
  $('gearHud').textContent='1';
  $('timer').textContent='00:00';
  $('nitroFill').style.width='100%';
  $('pauseOverlay').style.display='none';
}

$('startBtn').onclick=startRace;
$('againBtn').onclick=startRace;

function goHome(){
  state='MENU';
  $('overlay').style.display='flex';
  $('menuPanel').style.display='block';
  $('results').style.display='none';
  $('hud').style.display='none';
  $('telemetryRow').style.display='none';
  $('raceBottom').style.display='none';
  $('speedPanel').style.display='none';
  $('pauseOverlay').style.display='none';
  $('settingsOverlay').style.display='none';
  $('garageOverlay').style.display='none';
  $('countdown').style.display='none';
  $('message').style.display='none';
  setCar(carIndex);
  updateLevelUI();
}
$('menuBtn').onclick=goHome;
$('homeHudBtn').onclick=goHome;
$('backHomeBtn').onclick=goHome;

function timeFmt(t){
  return String(Math.floor(t/60)).padStart(2,'0')+':'+String(Math.floor(t%60)).padStart(2,'0')+'.'+String(Math.floor(t%1*100)).padStart(2,'0');
}

function rank(){
  let all=[progress,...ai.map(a=>a.progress)];
  return 1+all.filter(x=>x>progress).length;
}

function finish(){
  if(finished)return;
  finished=true;
  let r=rank(),win=r===1;
  state='FINISHED';

  let earnedCoins=0;
  if(win){
    playWinFanfare();
    earnedCoins=450+level*45+(totalLaps===5?250:0);
    coins+=earnedCoins;
    if(!completed.includes(level))completed.push(level);
    maxUnlocked=Math.max(maxUnlocked,Math.min(50,level+1));
    localStorage.setItem('nitroCompleted',JSON.stringify(completed));
    localStorage.setItem('nitroMaxLevel',String(maxUnlocked));
  }
  saveEconomy();
  syncCoinsUI();

  let suffix=r===1?'ST':r===2?'ND':r===3?'RD':'TH';
  $('resultHeading').textContent=win?'VICTORY! LEVEL CLEARED':'RACE COMPLETE';
  $('resultPosition').textContent=r+suffix+' / 10';
  if(win){
    $('resultCoinsEarned').textContent='🪙 +'+earnedCoins+' COINS EARNED! (TOTAL: '+Math.round(coins)+')';
    $('resultCoinsEarned').style.borderColor='#ffb52e';
    $('resultCoinsEarned').style.color='#ffe477';
  } else {
    $('resultCoinsEarned').textContent='🪙 0 COINS — FINISH 1ST TO WIN COINS!';
    $('resultCoinsEarned').style.borderColor='#55dfff55';
    $('resultCoinsEarned').style.color='#9deaff';
  }
  $('resultText').textContent=win?'YOU WIN! USE COINS TO REPAIR & UPGRADE':'SO CLOSE! FINISH 1ST TO WIN COINS & UNLOCK NEXT';
  $('resultTime').textContent='LEVEL '+level+' · TIME '+timeFmt(raceTime)+' · CAR HEALTH '+Math.round(getCarState(carIndex).condition)+'%';

  const canAdvance=(win||level<maxUnlocked)&&level<50;
  $('nextBtn').style.display='block';
  if(canAdvance){
    $('nextBtn').classList.remove('lockedNext');
    $('nextBtn').textContent='1) NEXT LEVEL ('+(level+1)+') ▶';
  } else if(level>=50){
    $('nextBtn').classList.remove('lockedNext');
    $('nextBtn').textContent='1) FINAL LEVEL 50 MASTERED 🏆';
  } else {
    $('nextBtn').classList.add('lockedNext');
    $('nextBtn').textContent='1) NEXT LEVEL 🔒 (WIN TO UNLOCK)';
  }

  $('overlay').style.display='flex';
  $('menuPanel').style.display='none';
  $('results').style.display='block';
  $('hud').style.display='none';
  $('telemetryRow').style.display='none';
  $('raceBottom').style.display='none';
  $('speedPanel').style.display='none';
  updateLevelUI();
}

$('nextBtn').onclick=()=>{
  if(level>=50){
    goHome();
    return;
  }
  if(level+1<=maxUnlocked){
    selectedLevel=level+1;
    $('results').style.display='none';
    $('menuPanel').style.display='block';
    updateLevelUI();
    startRace();
  } else {
    $('nextBtn').style.transform='translateX(-6px)';
    setTimeout(()=>$('nextBtn').style.transform='translateX(6px)',70);
    setTimeout(()=>$('nextBtn').style.transform='none',140);
    $('resultText').textContent='WIN LEVEL '+level+' FIRST TO UNLOCK LEVEL '+(level+1)+'!';
  }
};

function msg(t){
  $('message').textContent=t;
  $('message').style.display='block';
  messageTime=1.35;
}

function bind(){
  let bindBtn=(id,k)=>{
    let b=$(id),on=e=>{e.preventDefault();held[k]=true;b.setPointerCapture?.(e.pointerId)},off=()=>held[k]=false;
    b.addEventListener('pointerdown',on);b.addEventListener('pointerup',off);
    b.addEventListener('pointercancel',off);b.addEventListener('lostpointercapture',off);
  };
  bindBtn('leftBtn','left');
  bindBtn('rightBtn','right');
  bindBtn('accelerateBtn','accelerate');
  bindBtn('brakeBtn','brake');
  bindBtn('nitroBtn','nitro');

  window.addEventListener('keydown',e=>{
    keys[e.code]=true;
    if(['ArrowUp','ArrowDown','ArrowLeft','ArrowRight','Space'].includes(e.code))e.preventDefault();
  });
  window.addEventListener('keyup',e=>keys[e.code]=false);

  history.pushState({nitroGame:true},'','#nitro-race');
  window.addEventListener('popstate',()=>{
    history.pushState({nitroGame:true},'','#nitro-race');
    if(state==='RACING')pause();
  });

  $('soundBtn').onclick=toggleSound;
  $('settingsSoundBtn').onclick=toggleSound;
  $('openSettingsBtn').onclick=()=>{$('settingsOverlay').style.display='flex'};
  $('closeSettingsBtn').onclick=()=>{$('settingsOverlay').style.display='none'};

  $('openGarageBtn').onclick=openGarage;
  $('panelGarageBtn').onclick=openGarage;
  $('closeGarageBtn').onclick=()=>{$('garageOverlay').style.display='none';setCar(carIndex)};
  $('garagePrevCar').onclick=()=>setCar(carIndex-1);
  $('garageNextCar').onclick=()=>setCar(carIndex+1);

  $('fpsAuto').onclick=()=>{fpsMode='AUTO';localStorage.setItem('nitroFpsMode',fpsMode);applyFpsSettings()};
  $('fps30').onclick=()=>{fpsMode='30';localStorage.setItem('nitroFpsMode',fpsMode);applyFpsSettings()};
  $('fps60').onclick=()=>{fpsMode='60';localStorage.setItem('nitroFpsMode',fpsMode);applyFpsSettings()};
  $('fps120').onclick=()=>{fpsMode='120';localStorage.setItem('nitroFpsMode',fpsMode);applyFpsSettings()};

  $('pauseBtn').onclick=pause;
  $('resumeBtn').onclick=()=>{state=prevState;$('pauseOverlay').style.display='none'};
  $('restartBtn').onclick=startRace;
}

function pause(){
  if(state!=='RACING'&&state!=='COUNTDOWN')return;
  prevState=state;
  state='PAUSED';
  $('pauseOverlay').style.display='flex';
}

function applyCarDamage(amount){
  const up=getCarState(carIndex);
  if(up.condition>25){
    up.condition=Math.max(25,up.condition-amount);
    updateCondHud();
  }
}

// =========================================================================
// CAR-TO-CAR COLLISION PHYSICS (10-Car Pack + Real Car Wear & Tear)
// =========================================================================
function resolveCarCollisions(){
  const halfW=1.06;
  const halfL=2.28;
  const maxLat=ROAD_WIDTH*.455;

  // 1. Player <-> 9 AI Cars
  for(let i=0;i<ai.length;i++){
    const a=ai[i];
    const dx=lateral-a.x;
    const dz=playerZ-a.z;
    const overlapX=(halfW*2)-Math.abs(dx);
    const overlapZ=(halfL*2)-Math.abs(dz);

    if(overlapX>0&&overlapZ>0){
      const midX=(lateral+a.x)*.5;
      const midZ=(playerZ+a.z)*.5;

      if(overlapX<overlapZ){
        const pushDir=dx>=0?1:-1;
        const sep=overlapX*.52+.05;
        lateral=clamp(lateral+pushDir*sep,-maxLat,maxLat);
        a.x=clamp(a.x-pushDir*sep,-maxLat,maxLat);
        a.targetX=a.x;

        const playerSideForce=Math.abs(latVel);
        const knockForce=14+playerSideForce*.85+(speed>260?4:0);
        a.latVel-=pushDir*knockForce;
        a.roll=pushDir*.26;
        a.spin=pushDir*.22;
        a.stunTimer=.52;
        a.speed*=.90;

        latVel=pushDir*Math.max(6.5,playerSideForce*.45);
        playerRoll=-pushDir*.18;
        playerSpin=-pushDir*.12;
        speed=Math.max(30,speed*.95);

        applyCarDamage(2.5);
        shakeTime=.18;
        shakeIntensity=clamp(knockForce/45,.15,.45);
        spawnSparks(midX,.65,midZ,12);
        playCrashSound(knockForce/28);
      } else {
        const playerBehind=dz>=0;
        const sep=overlapZ*.54+.08;

        if(playerBehind){
          playerZ+=sep;
          a.z-=sep;
          const relSpd=Math.max(15,speed-a.speed);
          a.speed=Math.min(a.topSpeed+90,a.speed+relSpd*.5);
          a.pitch=-.09;
          a.spin=(dx>=0?-1:1)*.18;
          a.latVel+=(dx>=0?-1:1)*clamp(relSpd*.18,4,15);
          a.stunTimer=.48;

          speed=Math.max(25,speed-relSpd*.44);
          playerPitch=.07;

          applyCarDamage(clamp(relSpd/16,2.0,5.5));
          shakeTime=.24;
          shakeIntensity=clamp(relSpd/120,.2,.55);
          spawnSparks(midX,.65,midZ,16);
          playCrashSound(relSpd/85);
        } else {
          playerZ-=sep;
          a.z+=sep;
          const relSpd=Math.max(15,a.speed-speed);
          speed+=relSpd*.42;
          playerPitch=-.08;
          latVel+=(dx>=0?1:-1)*4.5;

          a.speed=Math.max(30,a.speed-relSpd*.5);
          a.pitch=.08;
          a.stunTimer=.45;

          applyCarDamage(2.5);
          shakeTime=.2;
          shakeIntensity=.3;
          spawnSparks(midX,.65,midZ,14);
          playCrashSound(relSpd/90);
        }
        progress=(-playerZ)/LAP_LENGTH;
        a.progress=(-a.z)/LAP_LENGTH;
      }
    }
  }

  // 2. AI <-> AI Collisions across all 9 rivals
  for(let i=0;i<ai.length;i++){
    for(let j=i+1;j<ai.length;j++){
      const a=ai[i],b=ai[j];
      const dx=a.x-b.x;
      const dz=a.z-b.z;
      const overlapX=(halfW*2)-Math.abs(dx);
      const overlapZ=(halfL*2)-Math.abs(dz);

      if(overlapX>0&&overlapZ>0){
        if(overlapX<overlapZ){
          const dir=dx>=0?1:-1;
          const sep=overlapX*.52+.04;
          a.x=clamp(a.x+dir*sep,-maxLat,maxLat);
          b.x=clamp(b.x-dir*sep,-maxLat,maxLat);
          a.latVel+=dir*8;
          b.latVel-=dir*8;
          a.roll=-dir*.16;
          b.roll=dir*.16;
          a.speed*=.97;
          b.speed*=.97;
        } else {
          const aBehind=dz>=0;
          const sep=overlapZ*.52+.05;
          if(aBehind){
            a.z+=sep;b.z-=sep;
            b.speed+=Math.max(8,(a.speed-b.speed)*.4);
            a.speed*=.92;
            b.pitch=-.06;a.pitch=.06;
          } else {
            b.z+=sep;a.z-=sep;
            a.speed+=Math.max(8,(b.speed-a.speed)*.4);
            b.speed*=.92;
            a.pitch=-.06;b.pitch=.06;
          }
        }
        spawnSparks((a.x+b.x)*.5,.6,(a.z+b.z)*.5,6);
      }
    }
  }
}

function updatePlayer(dt){
  const st=getEffectiveCarStats(carIndex);
  const up=st.up;
  let left=held.left||keys.ArrowLeft||keys.KeyA;
  let right=held.right||keys.ArrowRight||keys.KeyD;
  let go=held.accelerate||keys.ArrowUp||keys.KeyW;
  let brake=held.brake||keys.ArrowDown||keys.KeyS;
  let steer=(right?1:0)-(left?1:0);
  let boost=(held.nitro||keys.Space||keys.ShiftLeft)&&nitro>0;

  if(oilSlipTimer>0)oilSlipTimer=Math.max(0,oilSlipTimer-dt);

  // Slipstream Draft Bonus when tucking behind an AI car
  let drafting=false;
  for(let i=0;i<ai.length;i++){
    const dz=playerZ-ai[i].z;
    if(dz>5.5&&dz<22&&Math.abs(lateral-ai[i].x)<1.65){
      drafting=true;
      break;
    }
  }

  let accelerating=go||boost;
  let maxSpd=st.effectiveMax+Math.min(35,level*.65)+(drafting?18:0);

  if(boost)nitro=Math.max(0,nitro-23*dt);
  else nitro=Math.min(100,nitro+(drafting?12.5:10)*dt);

  if(accelerating){
    speed=Math.min(boost?maxSpd+104:maxSpd,speed+(boost?st.effectiveAcc*1.92:st.effectiveAcc)*dt);
  }else{
    speed=Math.max(0,speed-26*dt);
  }
  if(brake)speed=Math.max(0,speed-245*dt);

  // Upgraded Tyres improve steering speed, responsiveness & oil-slick grip
  const tyreGripFactor=1+(up.tyres-1)*0.07;
  const slipPenalty=oilSlipTimer>0?0.48:1.0;
  let steerTarget=steer*(16.2+speed*.032)*(st.effectiveHandling/1.85)*tyreGripFactor*slipPenalty;
  if(oilSlipTimer>0){
    steerTarget+=Math.sin(performance.now()*.022)*oilSlipDir*8.5;
  }
  latVel=lerp(latVel,steerTarget,Math.min(1,dt*(12+(up.tyres-1)*1.4)*slipPenalty));
  if(!steer&&oilSlipTimer<=0)latVel=lerp(latVel,0,Math.min(1,dt*(4.5+(up.tyres-1)*.5)));

  const maxLat=ROAD_WIDTH*.455;
  lateral=clamp(lateral+latVel*dt,-maxLat,maxLat);
  if(Math.abs(lateral)>ROAD_WIDTH*.425){
    const curbPenalty=Math.max(35,90-(up.tyres-1)*10);
    speed=Math.max(0,speed-curbPenalty*dt);
    applyCarDamage(1.4*dt);
  }

  playerPitch=lerp(playerPitch,0,Math.min(1,dt*8));
  playerRoll=lerp(playerRoll,0,Math.min(1,dt*7));
  playerSpin=lerp(playerSpin,0,Math.min(1,dt*8));

  let metersPerSec=speed*0.42;
  playerZ-=metersPerSec*dt;
  progress=(-playerZ)/LAP_LENGTH;

  player.group.position.set(lateral,0,playerZ);
  player.group.rotation.x=playerPitch;
  player.group.rotation.y=-latVel*.016+playerSpin;
  player.group.rotation.z=lerp(player.group.rotation.z,-latVel*.011+playerRoll,Math.min(1,dt*8));
  player.wheels.forEach(w=>w.rotation.x-=metersPerSec*dt*2.4);

  player.tailLights.forEach(tl=>tl.material.emissiveIntensity=brake?4.2:1.2);
  player.flames.forEach((fl,idx)=>{
    fl.visible=boost;
    if(boost)fl.scale.set(1,0.85+Math.sin(performance.now()*.04+idx)*.25,1);
  });

  recycleRoadChunks();

  let newLap=Math.floor(progress)+1;
  if(newLap>lap){
    lap=newLap;
    if(lap<=totalLaps){
      $('lap').textContent=lap+'/'+totalLaps;
      playTone(784,.18,'triangle',.12);
      msg(lap===totalLaps?'FINAL LAP!':'LAP '+lap+'!');
    }
    if(lap>totalLaps){
      finish();
      return;
    }
  }

  $('speed').textContent=Math.round(speed);
  $('speedLarge').textContent=Math.round(speed);
  $('nitroFill').style.width=nitro+'%';
}

function updateAI(dt){
  const maxLat=ROAD_WIDTH*.455;
  // Balanced Moderate Launch Acceleration
  const accelRate=2.35+Math.min(.95,level*.018);

  ai.forEach((a,idx)=>{
    if(a.stunTimer>0)a.stunTimer-=dt;

    // Competitive Moderate AI Nitro Boosts
    if(!a.boosting){
      a.nitro=Math.min(100,a.nitro+(6.8+level*.11)*dt);
      const behindPlayer=(a.z-playerZ)>8;
      const triggerChance=(0.11+level*.007+(behindPlayer?.12:0))*dt;
      if(a.nitro>58&&raceTime>2.4&&Math.random()<triggerChance){
        a.boosting=true;
        a.boostTimer=1.15+Math.min(1.2,level*.022);
      }
    } else {
      a.boostTimer-=dt;
      a.nitro=Math.max(0,a.nitro-30*dt);
      if(a.boostTimer<=0||a.nitro<=0)a.boosting=false;
    }

    // Balanced Catch-Up so podium rivals stay in the fight without unfair rubber-banding
    const gapBehindPlayer=a.z-playerZ;
    let catchupBonus=0;
    if(gapBehindPlayer>24&&a.skill>=4){
      catchupBonus=Math.min(18+level*.32,gapBehindPlayer*.20);
    }

    const boostBonus=a.boosting?(32+Math.min(22,level*.42)):0;
    const targetSpd=(a.topSpeed+catchupBonus+boostBonus)*(0.98+Math.sin(raceTime*1.5+idx)*.025);
    a.speed=lerp(a.speed,targetSpd,Math.min(1,dt*accelRate));

    let mps=a.speed*0.42;
    a.z-=mps*dt;
    a.progress=(-a.z)/LAP_LENGTH;

    // Smart Obstacle Avoidance + Lane Switching across 8 Lanes
    a.laneTimer-=dt;
    let dangerAhead=false;
    for(let hIdx=0;hIdx<roadHazards.length;hIdx++){
      const h=roadHazards[hIdx];
      if(!h.active||h.knocked||(h.type!=='BARRIER'&&h.type!=='BARRELS'))continue;
      const dz=a.z-h.z;
      if(dz>4&&dz<44&&Math.abs(a.targetX-h.x)<3.2){
        dangerAhead=true;
        const safeLanes=LANES_8.filter(lx=>Math.abs(lx-h.x)>4.0);
        if(safeLanes.length){
          a.targetX=safeLanes[Math.floor(Math.random()*safeLanes.length)];
          a.laneTimer=1.2;
        }
        break;
      }
    }

    if(!dangerAhead&&a.laneTimer<=0&&a.stunTimer<=0){
      a.laneTimer=1.6+Math.random()*2.1;
      if(level>=14&&a.skill>=5&&Math.abs(a.z-playerZ)<24&&Math.random()<.30){
        a.targetX=clamp(lateral+(Math.random()>.5?3.6:-3.6),-maxLat*.88,maxLat*.88);
      } else {
        const candidate=LANES_8[Math.floor(Math.random()*LANES_8.length)];
        if(Math.abs(candidate-lateral)>3.2||Math.abs(a.z-playerZ)>18){
          a.targetX=candidate;
        }
      }
    }

    const steerPull=(a.targetX-a.x)*3.8;
    a.latVel=lerp(a.latVel,a.stunTimer>0?a.latVel*.92:steerPull,Math.min(1,dt*6.5));
    a.x=clamp(a.x+a.latVel*dt,-maxLat,maxLat);
    if(Math.abs(a.x)>=maxLat*.98)a.latVel*=-.5;

    a.roll=lerp(a.roll,0,Math.min(1,dt*6));
    a.pitch=lerp(a.pitch,0,Math.min(1,dt*7));
    a.spin=lerp(a.spin,0,Math.min(1,dt*6));

    a.car.group.position.set(a.x,0,a.z);
    a.car.group.rotation.x=a.pitch;
    a.car.group.rotation.y=-a.latVel*.022+a.spin;
    a.car.group.rotation.z=-a.latVel*.012+a.roll;
    a.car.wheels.forEach(w=>w.rotation.x-=mps*dt*2.4);

    a.car.flames.forEach((fl,fIdx)=>{
      fl.visible=a.boosting;
      if(a.boosting)fl.scale.set(1,0.8+Math.sin(performance.now()*.045+fIdx)*.25,1);
    });
  });
}

function cameraUpdate(dt){
  const boost=(held.nitro||keys.Space||keys.ShiftLeft)&&nitro>0&&state==='RACING';
  const targetFov=boost?77:(66+speed*.025);
  camera.fov=lerp(camera.fov,targetFov,Math.min(1,dt*6));
  camera.updateProjectionMatrix();

  let sx=0,sy=0;
  if(shakeTime>0){
    shakeTime-=dt;
    sx=(Math.random()-.5)*shakeIntensity;
    sy=(Math.random()-.5)*shakeIntensity;
  }

  const desiredX=lateral*.74+sx;
  const desiredY=4.75+sy;
  const desiredZ=playerZ+11.5;

  camera.position.x=lerp(camera.position.x,desiredX,1-Math.pow(.0001,dt));
  camera.position.y=desiredY;
  camera.position.z=desiredZ;
  camera.lookAt(lateral*.82,1.25,playerZ-17);
}

let lastFrameTime=performance.now();

function animate(now){
  requestAnimationFrame(animate);

  const minInterval=targetFps>=120?0:(1000/targetFps)-1.5;
  const elapsedMs=now-lastFrameTime;
  if(elapsedMs<minInterval)return;
  lastFrameTime=now;

  // Live FTS / FPS Measurement & Auto CPU/Thermal Protection
  fpsFrames++;
  fpsTimer+=elapsedMs;
  if(fpsTimer>=350){
    measuredFps=Math.round((fpsFrames*1000)/fpsTimer);
    updateFtsDisplay(measuredFps);
    fpsFrames=0;
    fpsTimer=0;

    if(fpsMode==='AUTO'&&(state==='RACING'||state==='COUNTDOWN')&&measuredFps<26){
      lowFpsStreak++;
      if(lowFpsStreak>=3&&renderer.getPixelRatio()>1){
        renderer.setPixelRatio(1);
        renderer.shadowMap.enabled=false;
        if(sunLight)sunLight.castShadow=false;
      }
    } else {
      lowFpsStreak=0;
    }
  }

  let dt=Math.min(clock.getDelta(),.04);

  if(state==='COUNTDOWN'){
    countdown-=dt;
    let ceilVal=Math.ceil(countdown);
    if(ceilVal!==lastCountInt&&ceilVal>=1){
      lastCountInt=ceilVal;
      playTone(440,.14,'sine',.12);
    }
    $('countdown').textContent=countdown>0?ceilVal:'GO!';
    if(countdown<=0){
      playTone(880,.28,'triangle',.16);
      $('countdown').style.display='none';
      state='RACING';
    }
  }

  if(state==='RACING'){
    raceTime+=dt;
    $('timer').textContent=timeFmt(raceTime);
    updatePlayer(dt);
    if(state==='RACING'){
      updateAI(dt);
      resolveCarCollisions();
      updateAndResolveHazards(dt);
      $('position').textContent=rank()+'/10';
    }
    if(messageTime>0){
      messageTime-=dt;
      if(messageTime<=0)$('message').style.display='none';
    }
  }

  updateSparks(dt);
  if(player)cameraUpdate(dt);
  audioUpdate();
  renderer.render(scene,camera);
}

function resize(){
  camera.aspect=innerWidth/innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth,innerHeight);
}

build();
setCar(0);
updateLevelUI();
})();
</script>
</body>
</html>
