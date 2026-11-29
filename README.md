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
        mesh(g,new THREE.BoxGeometry(.22,1.6,CHUNK_LEN*.78),bannerMat
