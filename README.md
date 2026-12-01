<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<title>NITRO RUSH 3D — Apex Highway Edition</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;user-select:none;-webkit-tap-highlight-color:transparent}
html,body,#game{width:100%;height:100%;overflow:hidden}
body{background:#07111d;color:#fff;font-family:Arial,Helvetica,sans-serif;touch-action:none}
canvas{display:block}
button{color:#fff;background:#071b30e8;border:1px solid #55dfff;border-radius:12px;font-weight:900;cursor:pointer;transition:transform .08s,background .12s,box-shadow .12s}
button:active{transform:scale(.95);background:#00c9e8;color:#00131b}
#game{position:fixed;inset:0}
#hud{position:absolute;top:10px;left:50%;transform:translateX(-50%);width:96%;max-width:820px;display:none;justify-content:space-between;align-items:center;gap:4px;background:linear-gradient(180deg,#081829eb,#05101ce6);border:1px solid #55dfff88;border-radius:16px;padding:8px 10px;z-index:5;backdrop-filter:blur(12px);box-shadow:0 8px 25px #0008}
.stat{text-align:center;min-width:38px}
.val{font-size:clamp(14px,3.6vw,20px);font-weight:1000}
.lbl{font-size:8px;color:#9deaff;letter-spacing:1px;margin-top:2px}
#speed{color:#00e5ff}
#position{color:#ffe477}
#gearHud{color:#43dc85}
.hudActions{display:flex;gap:4px;align-items:center}
.hudBtn{padding:7px 9px;font-size:12px;border-radius:10px}
#camHudBtn{border-color:#00e5ff;color:#8af3ff;background:#08243ce8;font-size:10px;letter-spacing:.4px}
#homeHudBtn{border-color:#ffb52e;color:#ffd97d;background:#2a1b06e8}
/* Live FTS, Rival Gap & Car Condition Gameplay Badges */
#telemetryRow{display:none;position:absolute;top:66px;left:12px;right:12px;z-index:6;justify-content:space-between;align-items:center;gap:6px;pointer-events:none}
.telePill{display:flex;align-items:center;gap:5px;background:linear-gradient(180deg,#07192be6,#040e19eb);border:1px solid #43dc8599;border-radius:12px;padding:5px 10px;box-shadow:0 4px 16px #0009;backdrop-filter:blur(8px)}
#ftsDot{width:8px;height:8px;border-radius:50%;background:#43dc85;box-shadow:0 0 8px #43dc85}
#ftsVal{font-size:12px;font-weight:1000;color:#43dc85;letter-spacing:.5px}
#ftsTierTag{font-size:9px;font-weight:900;color:#9deaff;letter-spacing:.6px;border-left:1px solid #55dfff44;padding-left:5px}
#gapBadge{border-color:#ffb52e88}
#gapHudVal{font-size:11px;font-weight:1000;color:#ffe477;letter-spacing:.4px}
#condBadge{border-color:#00e5ff88}
#condHudVal{font-size:12px;font-weight:1000;color:#75f3ff}
/* Dynamic Slipstream / Near-Miss Combo Pill */
#comboBanner{display:none;position:absolute;top:104px;left:50%;transform:translateX(-50%);z-index:7;background:linear-gradient(90deg,#2d1804ee,#472406ee);border:1px solid #ffb52e;border-radius:18px;padding:5px 14px;font-size:12px;font-weight:1000;color:#ffe477;box-shadow:0 0 18px #ffb52e55;letter-spacing:.6px;white-space:nowrap;pointer-events:none}
#raceBottom{position:absolute;bottom:15px;left:0;right:0;display:none;justify-content:space-between;padding:0 14px;align-items:end;z-index:5;pointer-events:none}
.group{display:flex;gap:8px;pointer-events:auto}
.control{width:66px;height:72px;font-size:23px;border-radius:18px;background:linear-gradient(145deg,#1d3b54dd,#061323ee);box-shadow:0 6px 20px #000a;touch-action:none}
.control small{display:block;font-size:9px;color:#9deaff;margin-top:2px}
#nitroBtn{height:82px;width:80px;border-color:#ffb52e;color:#ffd46c;background:linear-gradient(145deg,#472c08dd,#1a0e03ee)}
#brakeBtn{border-color:#ff526a;color:#ff8495}
#driftBtn{border-color:#a78bfa;color:#d8c7ff;background:linear-gradient(145deg,#302052dd,#110b20ee);width:62px}
#driftBtn.active{background:linear-gradient(145deg,#6d35c8,#261044);box-shadow:0 0 18px #a78bfa88;color:#fff}
#driftTrack{height:6px;width:126px;background:#142536;border:1px solid #7056a8;border-radius:10px;overflow:hidden;margin-top:5px;margin-left:auto}
#driftFill{height:100%;width:0;background:linear-gradient(90deg,#8b5cf6,#d8b4fe,#fff)}
#speedPanel{display:none;position:absolute;right:16px;bottom:112px;text-align:right;text-shadow:0 2px 10px #000;pointer-events:none;z-index:4}
#speedPanel strong{font-size:38px;color:#00e5ff;letter-spacing:-1px}
#speedPanel span{display:block;font-size:10px;letter-spacing:2px;color:#d2f2ff}
#nitroTrack{height:8px;width:126px;background:#142536;border:1px solid #35678a;border-radius:10px;overflow:hidden;margin-top:6px;margin-left:auto}
#nitroFill{height:100%;width:100%;background:linear-gradient(90deg,#00aaff,#ffb52e,#fff2a6)}
#countdown{display:none;position:absolute;top:38%;left:50%;transform:translate(-50%,-50%);font-size:96px;font-weight:1000;text-shadow:0 0 35px #00eaff,0 4px 15px #000;z-index:8}
#message{display:none;position:absolute;top:24%;left:50%;transform:translateX(-50%);font-size:15px;font-weight:1000;color:#ffe477;text-shadow:0 2px 15px #000;z-index:8;white-space:nowrap;letter-spacing:.7px;background:#061628e3;padding:7px 15px;border-radius:20px;border:1px solid #ffe47788}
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
/* APEX SHOWROOM: transparent hero window lets the live 3D car appear behind the menu */
#overlay{background:linear-gradient(180deg,rgba(2,8,20,.30),rgba(2,8,20,.78) 52%,rgba(2,8,20,.96));}
#menuPanel{width:min(96vw,590px);background:linear-gradient(145deg,rgba(5,18,34,.48),rgba(4,12,25,.70));border-color:#55dfffaa;backdrop-filter:blur(8px);}
.showroomHero{position:relative;min-height:218px;margin:-4px -4px 10px;border:1px solid #55dfff66;border-radius:17px;overflow:hidden;background:linear-gradient(120deg,rgba(0,229,255,.10),rgba(3,12,26,.10) 55%,rgba(255,181,46,.10));box-shadow:inset 0 0 35px #00dfff18;display:flex;flex-direction:column;justify-content:flex-end;align-items:flex-start;padding:12px;text-align:left;pointer-events:none}
.showroomHero:before{content:'LIVE 3D SUPERCAR SHOWROOM';position:absolute;top:10px;left:12px;font-size:8px;letter-spacing:2px;font-weight:1000;color:#9deaff;text-shadow:0 2px 8px #001}
#showroomCanvas{position:absolute;inset:0;width:100%;height:100%;display:block;z-index:1;pointer-events:none}
.showroomHero:before{z-index:3}
#carName,#carRealName,#carStats{position:relative;z-index:3}
#carName{font-size:clamp(22px,6vw,30px);letter-spacing:1px;text-shadow:0 3px 12px #000;margin:0;color:#fff}
#carRealName{font-size:10px;font-weight:900;letter-spacing:1.4px;color:#ffe477;margin-top:2px;text-shadow:0 2px 8px #000}
#carStats{font-size:10px;color:#c7f5ff;margin:4px 0 0;text-shadow:0 2px 8px #000}
.carStatBars{display:grid;grid-template-columns:repeat(3,1fr);gap:7px;margin:8px 0 4px}
.carStatBox{background:#061426cc;border:1px solid #55dfff44;border-radius:10px;padding:7px 6px;text-align:left}
.carStatBox b{display:block;font-size:12px;color:#fff}
.carStatBox span{display:block;font-size:8px;letter-spacing:1px;color:#9deaff;margin-bottom:4px}
.carStatBar{height:4px;border-radius:5px;background:#173047;overflow:hidden;margin-top:5px}.carStatBar i{display:block;height:100%;background:linear-gradient(90deg,#00c9e8,#ffe477);border-radius:5px}
#carColor{display:none}
#carUpgradeSummary{font-size:9px}
@media(max-width:440px){.showroomHero{min-height:190px}.carStatBox{padding:6px 4px}.carStatBox b{font-size:11px}}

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
.rewardBanner{display:inline-block;padding:7px 16px;margin:6px 0;border-radius:20px;font-size:13px;font-weight:1000;color:#ffe477;background:#2b1e06;border:1px solid #ffb52e;box-shadow:0 0 16px #ffb52e44}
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
#difficultyBadge{display:inline-block;padding:4px 10px;border-radius:20px;font-size:10px;font-weight:900;letter-spacing:1.2px;background:#ffb52e22;border:1px solid #ffb52e;color:#ffe477;margin-bottom:4px}
.lockedNext{opacity:.55;background:linear-gradient(100deg,#25384a,#364f66);color:#b9d4e8;border-color:#5b7d99}
@media(max-width:440px){
  #hud{padding:6px 5px;gap:2px}
  .stat{min-width:31px}
  .val{font-size:13px}
  .lbl{font-size:7px;letter-spacing:.3px}
  .hudBtn{padding:6px 7px;font-size:11px}
  #camHudBtn{font-size:9px;padding:6px 6px}
  #telemetryRow{top:56px;left:8px;right:8px}
  .telePill{padding:4px 7px}
  #ftsVal,#condHudVal{font-size:11px}
  #gapHudVal{font-size:10px}
  .group{gap:4px}
  .control{width:52px;height:62px;font-size:19px}
  #nitroBtn{width:56px;height:72px}
  #driftBtn{width:48px;height:64px;font-size:18px}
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
    <button class="hudBtn" id="camHudBtn">🎥 CHASE</button>
    <button class="hudBtn" id="homeHudBtn">🏠</button>
    <button class="hudBtn" id="soundBtn">🔊</button>
    <button class="hudBtn" id="pauseBtn">Ⅱ</button>
  </div>
</div>
<div id="telemetryRow">
  <div class="telePill">
    <span id="ftsDot"></span>
    <span id="ftsVal">60 FTS</span>
    <span id="ftsTierTag">AUTO</span>
  </div>
  <div class="telePill" id="gapBadge">
    <span id="gapHudVal">GAP: 0m</span>
  </div>
  <div class="telePill" id="condBadge">
    <span>🛡️</span>
    <span id="condHudVal">100%</span>
  </div>
</div>
<div id="comboBanner">🔥 NEAR MISS x2! +40 🪙</div>
<div id="speedPanel">
  <strong id="speedLarge">0</strong>
  <span>KM/H</span>
  <div id="nitroTrack"><div id="nitroFill"></div></div>
  <span>NITRO BOOST</span>
  <div id="driftTrack"><div id="driftFill"></div></div>
  <span>DRIFT CHARGE</span>
</div>
<div id="raceBottom">
  <div class="group">
    <button class="control" id="leftBtn">◀<small>LEFT</small></button>
    <button class="control" id="rightBtn">▶<small>RIGHT</small></button>
  </div>
  <div class="group">
    <button class="control" id="accelerateBtn">▲<small>GO</small></button>
    <button class="control" id="brakeBtn">▼<small>BRAKE</small></button>
    <button class="control" id="driftBtn">↗<small>DRIFT</small></button>
    <button class="control" id="nitroBtn">⚡<small>NITRO</small></button>
  </div>
</div>
<div id="countdown">3</div>
<div id="message"></div>
<div id="pauseOverlay">
  <div class="panel">
    <h2>RACE PAUSED</h2>
    <button class="mainBtn" id="resumeBtn">RESUME RACE ▶</button>
    <button class="secondary" id="restartBtn">RESTART LEVEL ↻</button>
    <button class="secondary" id="backHomeBtn">BACK TO HOME 🏠</button>
  </div>
</div>
<div id="garageOverlay">
  <div class="panel">
    <div class="garageHeader">
      <h2>🔧 REPAIR &amp; UPGRADE</h2>
      <span class="coinPill" id="garageCoinsVal">🪙 200</span>
    </div>
    <div class="garageCarBar">
      <button class="miniNavBtn" id="garagePrevCar">◀</button>
      <div>
        <div id="garageCarName" style="font-size:15px;font-weight:1000;color:#ffe477">VIPER GT</div>
        <div id="garageCarSpecs" style="font-size:10px;color:#9deaff">286 KM/H · HANDLING 2.15</div>
      </div>
      <button class="miniNavBtn" id="garageNextCar">▶</button>
    </div>
    <div class="garageCard">
      <div class="garageCardTop">
        <span class="garageCardTitle">🛠️ CAR BODY &amp; CHASSIS REPAIR</span>
        <span class="garageLvlBadge" id="repairPctBadge">100% HEALTH</span>
      </div>
      <div class="garageDesc" id="repairStatusDesc">Car is in 100% peak condition! High-speed collisions cause wear and reduce top speed.</div>
      <div class="healthTrack"><div class="healthFill" id="repairHealthBar"></div></div>
      <button class="repairActionBtn" id="repairCarBtn">✅ CAR AT 100% (NO REPAIR NEEDED)</button>
    </div>
    <div class="garageCard">
      <div class="garageCardTop">
        <span class="garageCardTitle">⚙️ ENGINE POWER UPGRADE</span>
        <span class="garageLvlBadge" id="engineLvlBadge">LV. 1 (UNLIMITED)</span>
      </div>
      <div class="garageDesc" id="engineUpgradeDesc">Boosts Top Speed (+10 KM/H) &amp; Acceleration (+7%) per level.</div>
      <button class="upgradeActionBtn" id="upgradeEngineBtn">UPGRADE ENGINE (🪙 400)</button>
    </div>
    <div class="garageCard">
      <div class="garageCardTop">
        <span class="garageCardTitle">🛞 RACING TYRES UPGRADE</span>
        <span class="garageLvlBadge" id="tyresLvlBadge">LV. 1 (UNLIMITED)</span>
      </div>
      <div class="garageDesc" id="tyresUpgradeDesc">Boosts Steering Grip (+10%), Cornering Control &amp; High-Speed Stability per level.</div>
      <button class="upgradeActionBtn" id="upgradeTyresBtn">UPGRADE TYRES (🪙 350)</button>
    </div>
    <div id="garageToast"></div>
    <button class="mainBtn" id="closeGarageBtn">DONE &amp; BACK TO HOME ✓</button>
  </div>
</div>
<div id="settingsOverlay">
  <div class="panel">
    <h2>⚙️ GAME SETTINGS</h2>
    <div class="settingRow">
      <div class="settingTitle">
        <span>MASTER SOUND &amp; ENGINE SFX</span>
        <span id="soundStateLabel">ON</span>
      </div>
      <button class="secondary" id="settingsSoundBtn" style="margin-top:0">🔊 SOUND: ON</button>
    </div>
    <div class="settingRow">
      <div class="settingTitle">
        <span>CHILL NIGHT-DRIVE SOUNDTRACK</span>
        <span id="musicStateLabel">ON</span>
      </div>
      <div class="fpsGrid">
        <button class="secondary" id="settingsMusicBtn" style="margin-top:0;padding:10px 4px;font-size:11px">🎵 MUSIC: ON</button>
        <button class="secondary" id="settingsTrackBtn" style="margin-top:0;padding:10px 4px;font-size:11px;border-color:#ffb52e;color:#ffe477">🎶 LOVE ME NOT</button>
      </div>
      <button class="secondary" id="loadCustomMp3Btn" style="margin-top:8px;padding:9px 6px;font-size:11px;border-color:#43dc85;color:#8affbe">📂 LOAD OWN MP3 SONG FROM PHONE</button>
      <input type="file" id="customAudioInput" accept="audio/*" style="display:none" />
    </div>
    <div class="settingRow">
      <div class="settingTitle">
        <span>FTS / FPS &amp; PROCESSOR POWER</span>
        <span id="fpsModeLabel">AUTO</span>
      </div>
      <div class="fpsGrid">
        <button class="fpsOpt selected" id="fpsAuto">AUTO (CPU POWER)</button>
        <button class="fpsOpt" id="fps30">30 FTS (BATTERY)</button>
        <button class="fpsOpt" id="fps60">60 FTS (SMOOTH)</button>
        <button class="fpsOpt" id="fps120">120 FTS (ULTRA)</button>
      </div>
      <div class="note" id="hardwareInfoText">Detecting mobile processor power...</div>
    </div>
    <button class="mainBtn" id="closeSettingsBtn">DONE &amp; CLOSE ✓</button>
  </div>
</div>
<div id="overlay">
  <div class="topHomeBar">
    <div class="topLeftPills">
      <span class="coinPill" id="homeCoinsBadge">🪙 200</span>
      <span class="devicePill" id="homeDeviceBadge">⚡ AUTO FTS</span>
    </div>
    <div class="topRightBtns">
      <button id="openGarageBtn">🔧 GARAGE</button>
      <button id="homeTrackBtn" style="padding:7px 8px;font-size:10px;border-color:#ffb52e;color:#ffe477;background:#241806ee">🎶 LOVE ME</button>
      <button id="homeMusicBtn" style="padding:7px 8px;font-size:11px;border-color:#00e5ff;color:#8af3ff;background:#08243cee">🎵</button>
      <button id="openSettingsBtn" style="padding:7px 8px;font-size:11px">⚙️</button>
    </div>
  </div>
  <div class="logo">NITRO RUSH</div>
  <div class="subtitle">APEX HIGHWAY EDITION · 10-CAR GRID</div>
  <div class="panel" id="menuPanel">
    <div class="showroomHero">
      <canvas id="showroomCanvas" aria-label="Rotating 3D car preview"></canvas>
      <div id="carName">VIPER GT</div>
      <div id="carRealName">DODGE VIPER-INSPIRED · STREET SUPERCAR</div>
      <div id="carStats">TOP SPEED 286 KM/H · AGILE HANDLING</div>
    </div>
    <h2>SELECT YOUR CAR · 01 / 08</h2>
    <div class="carStatBars">
      <div class="carStatBox"><span>TOP SPEED</span><b id="carSpeedValue">286 KM/H</b><div class="carStatBar"><i id="carSpeedBar" style="width:76%"></i></div></div>
      <div class="carStatBox"><span>ACCELERATION</span><b id="carAccelValue">168</b><div class="carStatBar"><i id="carAccelBar" style="width:70%"></i></div></div>
      <div class="carStatBox"><span>HANDLING</span><b id="carHandlingValue">2.15</b><div class="carStatBar"><i id="carHandlingBar" style="width:72%"></i></div></div>
    </div>
    <div id="carUpgradeSummary">⚙️ ENGINE LV.1 · 🛞 TYRES LV.1 · 🛡️ 100%</div>
    <div class="options">
      <button class="option" id="carPrev">◀ PREVIOUS</button>
      <button class="option" id="carNext">NEXT ▶</button>
    </div>
    <button class="garageQuickBtn" id="panelGarageBtn">🔧 OPEN REPAIR &amp; UPGRADE GARAGE (UNLIMITED UPGRADES)</button>
    <h2>RACE DIFFICULTY</h2>
    <div class="options" style="margin-top:5px">
      <button class="option" id="diffRookie">ROOKIE</button>
      <button class="option selected" id="diffPro">PRO</button>
      <button class="option" id="diffElite" style="grid-column:1 / -1">ELITE</button>
    </div>
    <h2>SELECT LEVEL (REPLAY ANY WON LEVEL)</h2>
    <div id="difficultyBadge">LEVEL 1 · HARD STAGE 1</div>
    <div id="levelGrid"></div>
    <div id="progressText">LEVEL 1 UNLOCKED · 50 LEVELS</div>
    <div class="options">
      <button class="option selected" id="laps3">3 LAPS</button>
      <button class="option" id="laps5">5 LAPS</button>
    </div>
    <button class="mainBtn" id="startBtn">START LEVEL 1 ▶</button>
    <div class="note">INDIVIDUAL 3D CAR SHAPES · 8 SELECTABLE SUPERCARS · 9 AI RIVALS<br>Choose ROOKIE / PRO / ELITE · Drift · Nitro · Personal best records<br>Keyboard: WASD / Arrows · X Drift · Space Nitro · C Camera</div>
  </div>
  <div class="panel" id="results">
    <h2 id="resultHeading">RACE COMPLETE</h2>
    <div class="resultBig" id="resultPosition">1ST</div>
    <div class="rewardBanner" id="resultCoinsEarned">🪙 +550 COINS EARNED!</div>
    <div style="font-size:14px;font-weight:900;color:#8affbe;margin:4px 0" id="resultText">YOU WIN!</div>
    <div class="note" id="resultTime"></div>
    <button class="mainBtn" id="nextBtn">1) NEXT LEVEL ▶</button>
    <button class="secondary" id="menuBtn">2) BACK TO HOME 🏠</button>
    <button class="tinyRetry" id="againBtn">↻ RETRY THIS LEVEL</button>
  </div>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
(()=>{'use strict';
// =========================================================================
// PERMANENT SAVE ENGINE (IndexedDB + localStorage + sessionStorage + Cookie)
// =========================================================================
const SAVE_KEY='nitroRushCompleteSave_v3';
const LEGACY_SAVE_KEY='nitroRushCompleteSave_v2';
const IDB_NAME='NitroRushApexPermanentDB';
const IDB_STORE='gameState';

function storageGet(key,fallback=null){
  try{const v=localStorage.getItem(key);if(v!==null)return v;}catch(e){}
  try{const v=sessionStorage.getItem(key);if(v!==null)return v;}catch(e){}
  return fallback;
}
function storageSet(key,value){
  let ok=false;
  try{localStorage.setItem(key,String(value));ok=true;}catch(e){}
  try{sessionStorage.setItem(key,String(value));}catch(e){}
  return ok;
}
function storageJSON(key,fallback){
  try{const raw=storageGet(key,null);if(raw===null)return fallback;const parsed=JSON.parse(raw);return parsed??fallback;}catch(e){return fallback;}
}
function cookieSave(raw){
  try{
    if(raw.length<3800){
      document.cookie=SAVE_KEY+'='+encodeURIComponent(raw)+'; path=/; max-age=315360000; SameSite=Lax';
    }
  }catch(e){}
  try{window.name='NR_SAVE:'+raw;}catch(e){}
}
function cookieLoad(){
  try{
    const m=document.cookie.match(new RegExp('(?:^|; )'+SAVE_KEY+'=([^;]*)'));
    if(m&&m[1])return JSON.parse(decodeURIComponent(m[1]));
  }catch(e){}
  try{
    if(typeof window.name==='string'&&window.name.startsWith('NR_SAVE:')){
      return JSON.parse(window.name.slice(8));
    }
  }catch(e){}
  return null;
}

function idbWrite(profile){
  try{
    if(!window.indexedDB)return;
    const req=indexedDB.open(IDB_NAME,1);
    req.onupgradeneeded=e=>{
      const db=e.target.result;
      if(!db.objectStoreNames.contains(IDB_STORE))db.createObjectStore(IDB_STORE);
    };
    req.onsuccess=e=>{
      try{
        const db=e.target.result;
        const tx=db.transaction(IDB_STORE,'readwrite');
        tx.objectStore(IDB_STORE).put(profile,'primary');
        tx.oncomplete=()=>db.close();
      }catch(err){}
    };
  }catch(e){}
}

function idbRead(){
  return new Promise(resolve=>{
    try{
      if(!window.indexedDB){resolve(null);return;}
      const req=indexedDB.open(IDB_NAME,1);
      req.onupgradeneeded=e=>{
        const db=e.target.result;
        if(!db.objectStoreNames.contains(IDB_STORE))db.createObjectStore(IDB_STORE);
      };
      req.onsuccess=e=>{
        try{
          const db=e.target.result;
          const tx=db.transaction(IDB_STORE,'readonly');
          const getReq=tx.objectStore(IDB_STORE).get('primary');
          getReq.onsuccess=()=>{db.close();resolve(getReq.result||null);};
          getReq.onerror=()=>{db.close();resolve(null);};
        }catch(err){resolve(null);}
      };
      req.onerror=()=>resolve(null);
    }catch(e){resolve(null);}
  });
}

const savedProfile=storageJSON(SAVE_KEY,null)||storageJSON(LEGACY_SAVE_KEY,null)||cookieLoad()||{};
const $=id=>document.getElementById(id),clamp=THREE.MathUtils.clamp,lerp=THREE.MathUtils.lerp,PI=Math.PI,TWO=PI*2;
let scene,camera,renderer,clock,player,ai=[],sunLight,hemiLight;
let showcaseCar=null,showroomBase=null,showroomRing=null,showroomTime=0;
let showroomRenderer=null,showroomScene=null,showroomCamera=null;
let raceDifficulty=['ROOKIE','PRO','ELITE'].includes(savedProfile.raceDifficulty)?savedProfile.raceDifficulty:'PRO';
let state='MENU',prevState='RACING',carIndex=Math.max(0,Math.min(7,Number(savedProfile.carIndex)||0)),totalLaps=Number(savedProfile.totalLaps)===5?5:3,level=1;

let completed=Array.isArray(savedProfile.completed)?savedProfile.completed:storageJSON('nitroCompleted',[]);
completed=Array.isArray(completed)?[...new Set(completed.map(Number).filter(n=>n>=1&&n<=50))]:[];
const highestWon=completed.length?Math.max(...completed):0;
let maxUnlocked=Math.max(1,Math.min(50,Math.max(Number(savedProfile.maxUnlocked)||0,Number(storageGet('nitroMaxLevel',1))||1,highestWon+1)));
let bestTimes=savedProfile.bestTimes&&typeof savedProfile.bestTimes==='object'?savedProfile.bestTimes:storageJSON('nitroBestTimes',{});

// =========================================================================
// COINS, PAID REPAIR & UNLIMITED ENGINE / TYRES UPGRADE PERSISTENCE
// =========================================================================
let coins=Number.isFinite(Number(savedProfile.coins))?Math.max(0,Number(savedProfile.coins)):(storageGet('nitroCoins',null)!==null?Number(storageGet('nitroCoins',200)):200);
let carUpgrades=savedProfile.carUpgrades&&typeof savedProfile.carUpgrades==='object'?savedProfile.carUpgrades:storageJSON('nitroCarUpgrades',{});

function saveEconomy(){
  storageSet('nitroCoins',String(Math.max(0,Math.round(coins))));
  storageSet('nitroCarUpgrades',JSON.stringify(carUpgrades));
  saveGameProgress();
}

function getCarState(idx){
  if(!carUpgrades[idx]){
    carUpgrades[idx]={engine:1,tyres:1,condition:100};
  }
  const s=carUpgrades[idx];
  s.engine=Math.max(1,Math.floor(Number(s.engine)||1));
  s.tyres=Math.max(1,Math.floor(Number(s.tyres)||1));
  const savedCondition=Number(s.condition);
  s.condition=clamp(Number.isFinite(savedCondition)?savedCondition:100,25,100);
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
  return { base, up, effectiveMax, effectiveAcc, effectiveHandling, condFactor };
}

function getRepairCost(cond){
  if(cond>=100)return 0;
  return Math.max(120,Math.round((100-cond)*8));
}

function getEngineUpgradeCost(engLvl){
  const lvl=Math.max(1,Math.floor(engLvl));
  return 400 + (lvl-1)*250 + ((lvl-1)*(lvl-2)*50);
}

function getTyresUpgradeCost(tyreLvl){
  const lvl=Math.max(1,Math.floor(tyreLvl));
  return 350 + (lvl-1)*250 + ((lvl-1)*(lvl-2)*50);
}

let speed=0,nitro=100,raceTime=0,progress=0,lap=1,playerZ=0,lateral=0,latVel=0;
let playerPitch=0,playerRoll=0,playerSpin=0,shakeTime=0,shakeIntensity=0,lastCrashSound=0;
let countdown=3,lastCountInt=4,messageTime=0,finished=false;
let selectedLevel=Math.max(1,Math.min(Math.max(1,maxUnlocked),Number(savedProfile.selectedLevel)||maxUnlocked));
let held={left:false,right:false,accelerate:false,brake:false,nitro:false,drift:false},keys={};
let driftCharge=0,driftActive=false;

function buildCurrentProfile(){
  const cleanCompleted=[...new Set((Array.isArray(completed)?completed:[]).map(Number).filter(n=>n>=1&&n<=50))];
  const topWon=cleanCompleted.length?Math.max(...cleanCompleted):0;
  const safeMaxUnlocked=Math.max(1,Math.min(50,Math.max(Number(maxUnlocked)||1,topWon+1)));
  maxUnlocked=safeMaxUnlocked;
  selectedLevel=Math.max(1,Math.min(safeMaxUnlocked,Number(selectedLevel)||safeMaxUnlocked));
  return {
    version:3, savedAt:Date.now(),
    maxUnlocked:safeMaxUnlocked,
    completed:cleanCompleted,
    bestTimes:bestTimes||{},
    coins:Math.max(0,Math.round(Number(coins)||0)),
    carUpgrades:carUpgrades||{},
    carIndex:Math.max(0,Math.min(7,Number(carIndex)||0)),
    raceDifficulty:['ROOKIE','PRO','ELITE'].includes(raceDifficulty)?raceDifficulty:'PRO',
    selectedLevel:selectedLevel,
    totalLaps:Number(totalLaps)===5?5:3,
    fpsMode:fpsMode||storageGet('nitroFpsMode','AUTO'),
    soundOn:typeof soundOn==='boolean'?soundOn:storageGet('nitroSoundOn','true')!=='false',
    musicOn:typeof musicOn==='boolean'?musicOn:storageGet('nitroMusicOn','true')!=='false',
    trackIndex:Number.isFinite(Number(trackIndex))?Number(trackIndex):0
  };
}

function saveGameProgress(){
  const profile=buildCurrentProfile();
  const raw=JSON.stringify(profile);
  const ok=storageSet(SAVE_KEY,raw);
  storageSet(LEGACY_SAVE_KEY,raw);
  cookieSave(raw);
  idbWrite(profile);
  storageSet('nitroMaxLevel',profile.maxUnlocked);
  storageSet('nitroCompleted',JSON.stringify(profile.completed));
  storageSet('nitroBestTimes',JSON.stringify(profile.bestTimes));
  storageSet('nitroCoins',profile.coins);
  storageSet('nitroCarUpgrades',JSON.stringify(profile.carUpgrades));
  storageSet('nitroFpsMode',profile.fpsMode);
  return ok;
}

function applyLoadedProfile(p){
  if(!p||typeof p!=='object')return false;
  const incomingComp=Array.isArray(p.completed)?[...new Set(p.completed.map(Number).filter(n=>n>=1&&n<=50))]:[];
  completed=[...new Set([...completed,...incomingComp])];
  const topWon=completed.length?Math.max(...completed):0;
  maxUnlocked=Math.max(1,Math.min(50,Math.max(maxUnlocked,Number(p.maxUnlocked)||1,topWon+1)));
  if(p.bestTimes&&typeof p.bestTimes==='object'){
    Object.keys(p.bestTimes).forEach(k=>{
      const v=Number(p.bestTimes[k]);
      if(v>0&&(!bestTimes[k]||v<bestTimes[k]))bestTimes[k]=v;
    });
  }
  if(Number.isFinite(Number(p.coins)))coins=Math.max(coins,Math.max(0,Number(p.coins)));
  if(p.carUpgrades&&typeof p.carUpgrades==='object'){
    Object.keys(p.carUpgrades).forEach(k=>{
      const cur=getCarState(k);
      const inc=p.carUpgrades[k];
      if(inc){
        cur.engine=Math.max(cur.engine,Math.max(1,Math.floor(Number(inc.engine)||1)));
        cur.tyres=Math.max(cur.tyres,Math.max(1,Math.floor(Number(inc.tyres)||1)));
        if(Number.isFinite(Number(inc.condition)))cur.condition=clamp(Number(inc.condition),25,100);
      }
    });
  }
  if(Number.isFinite(Number(p.carIndex)))carIndex=Math.max(0,Math.min(7,Number(p.carIndex)));
  if(['ROOKIE','PRO','ELITE'].includes(p.raceDifficulty))raceDifficulty=p.raceDifficulty;
  if(Number(p.totalLaps)===3||Number(p.totalLaps)===5)totalLaps=Number(p.totalLaps);
  if(Number.isFinite(Number(p.selectedLevel))){
    selectedLevel=Math.max(1,Math.min(maxUnlocked,Number(p.selectedLevel)));
  } else {
    selectedLevel=maxUnlocked;
  }
  return true;
}

// =========================================================================
// ADVANCED FEATURES STATE: Camera Modes, Near-Miss Combo, Slipstream & Theme
// =========================================================================
const CAM_MODES=['CHASE','HOOD','FAR'];
let camModeIdx=0;
let nearMissCombo=0,nearMissTimer=0,raceBonusCoins=0,comboBannerTimer=0;
let prevBoostActive=false,exhaustPopTimer=0;
let windLines=[];
let currentAtmosphere='DAY';

// WIDENED 8-LANE GRAND HIGHWAY & LONGER LAP TRACK (NO STREET BARRIERS!)
const ROAD_WIDTH=34;
const LAP_LENGTH=1500;
const CHUNK_LEN=48;
const NUM_CHUNKS=26;
const LANES_8=[-14.7,-10.5,-6.3,-2.1,2.1,6.3,10.5,14.7];
let chunks=[],gantries=[],skyDome=null,distantMountains=[];
let sparks=[];

// =========================================================================
// HARDWARE PROCESSOR DETECTION & ADAPTIVE FTS / FPS ENGINE
// =========================================================================
let fpsMode=savedProfile.fpsMode||storageGet('nitroFpsMode','AUTO')||'AUTO';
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
  {name:'VIPER GT',real:'DODGE VIPER-INSPIRED',class:'AMERICAN STREET SUPERCAR',color:0xe92748,max:286,acc:168,handling:2.15,trait:'AGILE HANDLING'},
  {name:'PHANTOM X',real:'MCLAREN 720S-INSPIRED',class:'BRITISH MID-ENGINE SUPERCAR',color:0x11b8f0,max:302,acc:164,handling:2.05,trait:'AERO BALANCE'},
  {name:'APEX RS',real:'FERRARI 488-INSPIRED',class:'ITALIAN V8 SUPERCAR',color:0xffb52e,max:318,acc:170,handling:2.0,trait:'HIGH VELOCITY'},
  {name:'NIGHTFALL',real:'LAMBORGHINI HURACÁN-INSPIRED',class:'ITALIAN AWD SUPERCAR',color:0x9b5cff,max:310,acc:184,handling:2.22,trait:'RAPID LAUNCH'},
  {name:'VOLT R',real:'PORSCHE TAYCAN-INSPIRED',class:'ELECTRIC PERFORMANCE CAR',color:0x43dc85,max:328,acc:176,handling:2.1,trait:'ELECTRIC TORQUE'},
  {name:'TITAN V12',real:'DODGE CHALLENGER-INSPIRED',class:'MUSCLE COUPÉ',color:0xff5e2b,max:336,acc:172,handling:2.0,trait:'HEAVY BRAWLER'},
  {name:'SHADOW GTR',real:'NISSAN GT-R-INSPIRED',class:'JAPANESE TWIN-TURBO COUPÉ',color:0x243447,max:342,acc:185,handling:2.18,trait:'TWIN TURBO'},
  {name:'HYPERION Z',real:'BUGATTI CHIRON-INSPIRED',class:'FRENCH HYPERCAR',color:0xf8fafc,max:352,acc:192,handling:2.25,trait:'ULTIMATE PROTOTYPE'}
];

// 9 Distinct AI Rival Colors (Total 10 Cars in every race!)
const aiColors=[0x16c8ff,0xffb52e,0x9c5cff,0x43dc85,0xf4f7fa,0xff477e,0x00f5d4,0xff7b00,0x70e000];

function mat(c,r=.7,m=0){return new THREE.MeshStandardMaterial({color:c,roughness:r,metalness:m})}
function mesh(parent,g,m,x=0,y=0,z=0){let o=new THREE.Mesh(g,m);o.position.set(x,y,z);parent.add(o);return o}

function getDifficultyInfo(lvl){
  if(lvl<=10)return {tier:'EXTREME · STAGE 1'};
  if(lvl<=22)return {tier:'INSANE · STAGE 2'};
  if(lvl<=36)return {tier:'NIGHTMARE · STAGE 3'};
  return {tier:'IMPOSSIBLE · GOD TIER'};
}

// =========================================================================
// DYNAMIC TIME-OF-DAY ATMOSPHERE ENGINE (SUNNY DAY / GOLDEN SUNSET / NEON NIGHT)
// =========================================================================
function getLevelAtmosphere(lvl){
  const cycle=lvl%3;
  if(cycle===1)return 'DAY';
  if(cycle===2)return 'SUNSET';
  return 'NIGHT';
}

function makeSkyTexture(mode){
  const c=document.createElement('canvas');c.width=32;c.height=256;
  const ctx=c.getContext('2d');
  const sg=ctx.createLinearGradient(0,0,0,256);
  if(mode==='DAY'){
    sg.addColorStop(0,'#1b4f82');
    sg.addColorStop(0.42,'#5899c9');
    sg.addColorStop(0.55,'#b8ddf2');
    sg.addColorStop(0.62,'#ffe3b8');
    sg.addColorStop(1,'#385936');
  } else if(mode==='SUNSET'){
    sg.addColorStop(0,'#1f1638');
    sg.addColorStop(0.32,'#6b275a');
    sg.addColorStop(0.50,'#d9534f');
    sg.addColorStop(0.60,'#ffae42');
    sg.addColorStop(1,'#291d2b');
  } else {
    sg.addColorStop(0,'#040814');
    sg.addColorStop(0.40,'#0a1930');
    sg.addColorStop(0.56,'#132e4f');
    sg.addColorStop(0.64,'#1c476e');
    sg.addColorStop(1,'#09131f');
  }
  ctx.fillStyle=sg;ctx.fillRect(0,0,32,256);
  return new THREE.CanvasTexture(c);
}

function applyLevelAtmosphere(lvl){
  currentAtmosphere=getLevelAtmosphere(lvl);
  if(!scene||!skyDome)return;
  if(skyDome.material.map)skyDome.material.map.dispose();
  skyDome.material.map=makeSkyTexture(currentAtmosphere);
  skyDome.material.needsUpdate=true;
  if(currentAtmosphere==='DAY'){
    scene.background=new THREE.Color(0x8ec4e6);
    scene.fog=new THREE.FogExp2(0x9bcbe8,.0019);
    hemiLight.color.setHex(0xe4f5ff);
    hemiLight.groundColor.setHex(0x355230);
    hemiLight.intensity=1.35;
    sunLight.color.setHex(0xffedd2);
    sunLight.intensity=2.35;
    renderer.toneMappingExposure=1.12;
  } else if(currentAtmosphere==='SUNSET'){
    scene.background=new THREE.Color(0xd96b43);
    scene.fog=new THREE.FogExp2(0xc95f3c,.0021);
    hemiLight.color.setHex(0xffb88c);
    hemiLight.groundColor.setHex(0x2d1e2f);
    hemiLight.intensity=1.15;
    sunLight.color.setHex(0xff944d);
    sunLight.intensity=2.5;
    renderer.toneMappingExposure=1.08;
  } else {
    scene.background=new THREE.Color(0x081326);
    scene.fog=new THREE.FogExp2(0x0a1930,.0023);
    hemiLight.color.setHex(0x5288c4);
    hemiLight.groundColor.setHex(0x0b1624);
    hemiLight.intensity=0.85;
    sunLight.color.setHex(0x88b8ff);
    sunLight.intensity=1.15;
    renderer.toneMappingExposure=1.22;
  }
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
  [41,103,165,226,286,347,409,471].forEach(lx=>{
    const grad=ctx.createLinearGradient(lx-18,0,lx+18,0);
    grad.addColorStop(0,'rgba(10,13,18,0)');
    grad.addColorStop(0.5,'rgba(10,13,18,0.26)');
    grad.addColorStop(1,'rgba(10,13,18,0)');
    ctx.fillStyle=grad;ctx.fillRect(lx-18,0,36,512);
  });
  ctx.fillStyle='#eef4f8';
  ctx.fillRect(8,0,6,512);
  ctx.fillRect(498,0,6,512);
  ctx.fillStyle='#f5b82e';
  ctx.fillRect(252,0,3,512);
  ctx.fillRect(257,0,3,512);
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

// Each car uses its own proportions and aero package: custom silhouette, cabin,
// bonnet, arches, splitter, vents and rear treatment (not just a paint swap).
const CAR_SHAPES=[
 {bodyW:2.08,bodyH:.46,bodyL:4.55,hoodL:1.62,hoodH:.25,cabinW:1.56,cabinL:1.62,cabinH:.55,cabinZ:.12,roofW:1.35,roofL:1.05,roofH:.12,front:'V',rear:'wide',spoiler:1,vents:2},
 {bodyW:2.02,bodyH:.40,bodyL:4.48,hoodL:1.38,hoodH:.19,cabinW:1.58,cabinL:1.48,cabinH:.48,cabinZ:.10,roofW:1.38,roofL:.92,roofH:.10,front:'low',rear:'taper',spoiler:0,vents:3},
 {bodyW:2.06,bodyH:.44,bodyL:4.62,hoodL:1.72,hoodH:.24,cabinW:1.55,cabinL:1.58,cabinH:.52,cabinZ:.12,roofW:1.34,roofL:1.02,roofH:.12,front:'wide',rear:'diffuser',spoiler:1,vents:2},
 {bodyW:2.10,bodyH:.42,bodyL:4.58,hoodL:1.48,hoodH:.20,cabinW:1.52,cabinL:1.50,cabinH:.49,cabinZ:.10,roofW:1.30,roofL:.94,roofH:.10,front:'sharp',rear:'wing',spoiler:2,vents:3},
 {bodyW:2.04,bodyH:.50,bodyL:4.72,hoodL:1.42,hoodH:.23,cabinW:1.66,cabinL:1.78,cabinH:.56,cabinZ:.05,roofW:1.48,roofL:1.36,roofH:.12,front:'smooth',rear:'clean',spoiler:0,vents:1},
 {bodyW:2.18,bodyH:.53,bodyL:4.72,hoodL:1.88,hoodH:.31,cabinW:1.72,cabinL:1.42,cabinH:.51,cabinZ:.22,roofW:1.50,roofL:.94,roofH:.13,front:'muscle',rear:'wide',spoiler:1,vents:2},
 {bodyW:2.12,bodyH:.49,bodyL:4.66,hoodL:1.68,hoodH:.27,cabinW:1.68,cabinL:1.58,cabinH:.53,cabinZ:.12,roofW:1.45,roofL:1.05,roofH:.12,front:'gtr',rear:'quad',spoiler:2,vents:3},
 {bodyW:2.22,bodyH:.48,bodyL:4.82,hoodL:1.55,hoodH:.24,cabinW:1.70,cabinL:1.62,cabinH:.54,cabinZ:.08,roofW:1.48,roofL:1.10,roofH:.13,front:'hyper',rear:'diffuser',spoiler:0,vents:4}
];
function makeCar(color,isPlayer=false,modelIndex=0){
  const g=new THREE.Group(),p=CAR_SHAPES[modelIndex%CAR_SHAPES.length];
  const paint=new THREE.MeshPhysicalMaterial({color,metalness:.72,roughness:.2,clearcoat:1,clearcoatRoughness:.09});
  const carbon=mat(0x101820,.34,.65),rubber=mat(0x080a0d,.9,.04),chrome=mat(0xcbd8e3,.2,.9);
  const glass=new THREE.MeshPhysicalMaterial({color:0x071a29,metalness:.32,roughness:.1,clearcoat:1,clearcoatRoughness:.04});
  const darkGlass=new THREE.MeshStandardMaterial({color:0x06111b,metalness:.45,roughness:.18});
  const headMat=new THREE.MeshStandardMaterial({color:0xeafaff,emissive:0x9cecff,emissiveIntensity:2.2});
  const tailMat=new THREE.MeshStandardMaterial({color:0xff1736,emissive:0xff1230,emissiveIntensity:1.7});
  function b(w,h,d,m,x,y,z,rx=0,ry=0,rz=0){let o=mesh(g,new THREE.BoxGeometry(w,h,d),m,x,y,z);o.rotation.set(rx,ry,rz);o.castShadow=true;return o}
  b(p.bodyW,p.bodyH,p.bodyL,paint,0,.62,0);
  b(p.bodyW*.94,.15,p.bodyL*.96,carbon,0,.39,0);
  b(p.bodyW*.91,p.hoodH,p.hoodL,paint,0,.78,-1.48);
  b(p.bodyW*.87,.18,1.12,paint,0,.77,1.58);
  b(p.cabinW,p.cabinH,p.cabinL,glass,0,1.13,p.cabinZ);
  b(p.roofW,p.roofH,p.roofL,paint,0,1.43,p.cabinZ+.03);
  b(p.cabinW*.91,.075,.12,paint,0,1.18,p.cabinZ-p.cabinL*.49);
  b(p.cabinW*.91,.075,.12,paint,0,1.18,p.cabinZ+p.cabinL*.49);
  b(p.cabinW*.94,.40,.09,glass,0,1.15,p.cabinZ-p.cabinL*.48,-.48);
  b(p.cabinW*.94,.38,.09,glass,0,1.14,p.cabinZ+p.cabinL*.48,.48);
  for(const side of [-1,1]){
    b(.075,.34,p.cabinL*.70,glass,side*(p.cabinW*.5+.012),1.17,p.cabinZ);
    b(.28,.12,.38,carbon,side*(p.bodyW*.51),1.02,-.48,0,0,side*.12);
    b(.20,.12,.25,paint,side*(p.bodyW*.56),1.04,-.48);
    b(.13,.19,2.25,carbon,side*(p.bodyW*.50),.48,.05);
    b(.16,.12,1.06,paint,side*(p.bodyW*.51),.76,-1.42);
    b(.16,.12,1.06,paint,side*(p.bodyW*.51),.76,1.42);
    for(let k=0;k<Math.min(3,p.vents);k++) b(.035,.18,.34,darkGlass,side*(p.bodyW*.515),.72,-.15+k*.23,0,0,side*.18);
  }
  const grilleW=p.front==='muscle'?1.42:p.front==='hyper'?1.22:1.08;
  b(grilleW,.22,.10,carbon,0,.57,-2.28);
  b(p.bodyW*1.08,.075,.48,carbon,0,.38,-2.30);
  if(p.front==='V'||p.front==='sharp'||p.front==='hyper'){
    b(.10,.22,.32,carbon,-.48,.55,-2.25,0,0,-.24);b(.10,.22,.32,carbon,.48,.55,-2.25,0,0,.24);
  }
  if(p.front==='muscle'){
    b(.52,.18,.72,carbon,0,.91,-1.45);
    for(let x of [-.25,-.08,.08,.25])b(.035,.025,.58,chrome,x,1.015,-1.45);
  }
  if(p.front==='gtr') for(let x of [-.48,.48])b(.25,.18,.24,carbon,x,.60,-2.22);
  for(let x of [-.52,.52]){
    b(.055,.025,p.vents>2?.72:.48,carbon,x,.91,-1.48);
    b(.035,.045,1.0,paint,x*1.42,.88,-1.35);
  }
  b(p.bodyW*.96,.15,.42,carbon,0,.40,2.22);
  b(p.bodyW*.88,.10,.12,tailMat,0,.77,2.29);
  for(let x of [-.68,.68]){
    b(.24,.09,.12,chrome,x,.48,2.30);
    b(.22,.16,.16,carbon,x,.45,2.34);
  }
  if(p.spoiler){
    const wingW=p.spoiler===2?2.35:1.92;
    b(.12,.38,.13,carbon,-.68,1.12,1.92);
    b(.12,.38,.13,carbon,.68,1.12,1.92);
    b(wingW,.10,.42,paint,0,1.34,1.98);
    b(wingW*1.02,.055,.14,carbon,0,1.29,2.12);
  }
  if(p.rear==='quad') for(let x of [-.78,-.52,.52,.78])b(.12,.12,.16,chrome,x,.48,2.38);
  const beams=[],tailLights=[];
  for(let x of [-.73,.73]){
    b(p.front==='low'?.62:.46,.10,.10,headMat,x,.73,-2.30);
    const tl=b(.52,.11,.10,tailMat,x,.77,2.30);tailLights.push(tl);
    if(isPlayer){const beam=mesh(g,new THREE.PlaneGeometry(1.6,13.5),new THREE.MeshBasicMaterial({color:0xdff8ff,transparent:true,opacity:.2,depthWrite:false}),x,.07,-9.1);beam.rotation.x=-PI/2;beam.visible=false;beams.push(beam);}
  }
  const underNeon=mesh(g,new THREE.PlaneGeometry(2.35,4.7),new THREE.MeshBasicMaterial({color:isPlayer?0x00e5ff:color,transparent:true,opacity:.28,depthWrite:false}),0,.04,0);
  underNeon.rotation.x=-PI/2;underNeon.visible=false;
  const flames=[],flameMat=new THREE.MeshBasicMaterial({color:isPlayer?0x00eeff:0xff9d2e,transparent:true,opacity:.92});
  for(let x of [-.42,.42]){const fl=mesh(g,new THREE.ConeGeometry(.14,.95,10),flameMat,x,.52,2.75);fl.rotation.x=PI/2;fl.visible=false;flames.push(fl);}
  const wheels=[];
  for(let x of [-1.06,1.06])for(let z of [-1.42,1.42]){
    const w=new THREE.Group();w.position.set(x,.41,z);
    const tire=mesh(w,new THREE.CylinderGeometry(.41,.41,.30,24),rubber);tire.rotation.z=PI/2;
    const rim=mesh(w,new THREE.CylinderGeometry(.27,.27,.315,16),chrome);rim.rotation.z=PI/2;
    const hub=mesh(w,new THREE.CylinderGeometry(.10,.10,.33,12),mat(color,.3,.7));hub.rotation.z=PI/2;
    for(let a=0;a<5;a++){const spoke=mesh(w,new THREE.BoxGeometry(.045,.23,.035),chrome,0,0,0);spoke.rotation.x=a*Math.PI/5;spoke.rotation.z=Math.PI/2;}
    g.add(w);wheels.push(w);
  }
  return {group:g,wheels,tailLights,flames,beams,underNeon};
}

// =========================================================================
// AERODYNAMIC SLIPSTREAM WIND STREAKS POOL
// =========================================================================
function initWindLines(){
  windLines=[];
  const lineGeo=new THREE.BoxGeometry(.04,.04,3.4);
  const lineMat=new THREE.MeshBasicMaterial({color:0x8af3ff,transparent:true,opacity:.68});
  for(let i=0;i<18;i++){
    const m=new THREE.Mesh(lineGeo,lineMat);
    m.visible=false;
    scene.add(m);
    windLines.push({
      mesh:m,
      ox:(Math.random()-.5)*3.4,
      oy:.4+Math.random()*1.5,
      oz:-10-Math.random()*18
    });
  }
}

function updateWindLines(dt,active){
  for(let i=0;i<windLines.length;i++){
    const w=windLines[i];
    if(!active){
      w.mesh.visible=false;
      continue;
    }
    w.mesh.visible=true;
    w.oz+=(28+speed*.14)*dt;
    if(w.oz>4)w.oz=-16-Math.random()*12;
    w.mesh.position.set(lateral+w.ox,w.oy,playerZ+w.oz);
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
  const skyTex=makeSkyTexture('DAY');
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
          mesh(stand,new THREE.BoxGeometry(1.1,.35,CHUNK_LEN*.82),mat(rowColors[(r+c)%5],.65),-s*(3.8-r*.85),1.1+r*1.05,0);
        }
        const roof=mesh(stand,new THREE.BoxGeometry(12.2,.45,CHUNK_LEN*.9),roofMat,-s*.8,7.3,0);
        roof.rotation.z=s*.08;
        mesh(stand,new THREE.BoxGeometry(.25,2.2,CHUNK_LEN*.72),(c+(s>0?1:0))%2===0?bannerMatA:bannerMatB,-s*5.15,2.2,0);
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
// CHILL MELODIC R&B / NIGHT-DRIVE SOUNDTRACK + ENGINE AUDIO SYSTEM
// =========================================================================
let audio=null,subOsc=null,midOsc=null,harmOsc=null,engineFilter=null,engineGain=null;
let windGain=null,tireGain=null,turboOsc=null,turboGain=null;
let masterGain=null,sfxBus=null,sfxLimiter=null,musicBus=null,musicFilter=null;
let musicSource=null,noiseBufferShared=null,audioWatchdogId=null;
let customAudioEl=null,customMediaNode=null,usingCustomSong=false,customSongName='';
let soundOn=typeof savedProfile.soundOn==='boolean'?savedProfile.soundOn:storageGet('nitroSoundOn','true')!=='false';
let musicOn=typeof savedProfile.musicOn==='boolean'?savedProfile.musicOn:storageGet('nitroMusicOn','true')!=='false';
let trackIndex=Number.isFinite(Number(savedProfile.trackIndex))?Number(savedProfile.trackIndex)%4:Number(storageGet('nitroTrackIndex',0)||0)%4;
let currentGear=1;

const TRACKS=[
  {
    name:'LOVE ME NOT',
    shortName:'LOVE ME',
    mp3File:'./music1.mp3',
    bpm:96,
    chords:[
      [50,57,61,64,66],
      [49,56,59,64,68],
      [47,54,57,61,66],
      [52,55,59,62,66]
    ],
    bassRoots:[38,37,35,40],
    melody:[
      [0,73,3],[3,74,3],[6,76,4],[10,73,6],
      [16,71,4],[20,73,4],[24,69,8],
      [32,73,3],[35,74,3],[38,76,4],[42,78,6],
      [48,76,4],[52,74,4],[56,73,8],
      [64,76,3],[67,78,3],[70,81,4],[74,78,6],
      [80,76,4],[84,74,4],[88,73,8],
      [96,71,3],[99,73,3],[102,74,4],[106,76,6],
      [112,74,6],[118,73,4],[122,69,6],
      [128,78,4],[132,81,4],[136,80,4],[140,76,4],
      [144,74,4],[148,76,4],[152,73,8],
      [160,74,4],[164,76,4],[168,78,4],[172,76,4],
      [176,74,6],[182,73,4],[186,71,6],
      [192,73,3],[195,74,3],[198,76,4],[202,78,6],
      [208,76,4],[212,73,4],[216,71,8],
      [224,73,4],[228,74,4],[232,76,4],[236,74,4],
      [240,73,10],[250,69,6]
    ]
  },
  {
    name:'TELEPATIA',
    shortName:'TELEPATIA',
    mp3File:'./music2.mp3',
    bpm:104,
    chords:[
      [46,53,57,60,62],
      [45,52,55,60,64],
      [50,57,60,64,67],
      [48,55,58,62,67]
    ],
    bassRoots:[34,33,38,36],
    melody:[
      [0,74,4],[4,77,4],[8,76,4],[12,72,4],
      [16,74,6],[22,72,4],[26,69,6],
      [32,72,4],[36,76,4],[40,74,4],[44,70,4],
      [48,72,8],[56,69,8],
      [64,74,4],[68,77,4],[72,79,4],[76,77,4],
      [80,76,6],[86,74,4],[90,72,6],
      [96,74,4],[100,76,4],[104,77,4],[108,76,4],
      [112,74,8],[120,72,8],
      [128,77,4],[132,81,4],[136,79,4],[140,76,4],
      [144,77,6],[150,76,4],[154,72,6],
      [160,74,4],[164,77,4],[168,76,4],[172,74,4],
      [176,72,8],[184,70,8],
      [192,72,4],[196,74,4],[200,76,4],[204,77,4],
      [208,76,6],[214,74,4],[218,72,6],
      [224,70,4],[228,72,4],[232,74,4],[236,72,4],
      [240,69,10],[250,72,6]
    ]
  },
  {
    name:'SNOOZE DRIVE',
    shortName:'SNOOZE',
    mp3File:'./music3.mp3',
    bpm:88,
    chords:[
      [42,49,52,56,59],
      [40,47,51,54,59],
      [38,45,49,52,57],
      [49,56,59,62,64]
    ],
    bassRoots:[30,28,38,37],
    melody:[
      [2,73,4],[6,76,4],[10,75,6],
      [16,73,4],[20,71,4],[24,68,8],
      [34,71,4],[38,73,4],[42,76,6],
      [48,75,4],[52,73,4],[56,71,8],
      [66,76,4],[70,78,4],[74,80,6],
      [80,78,4],[84,76,4],[88,73,8],
      [98,71,4],[102,73,4],[106,75,6],
      [112,73,8],[120,69,8],
      [128,76,4],[132,80,4],[136,78,4],[140,76,4],
      [144,75,6],[150,73,4],[154,71,6],
      [160,73,4],[164,75,4],[168,76,4],[172,75,4],
      [176,73,8],[184,71,8],
      [194,73,4],[198,76,4],[202,75,6],
      [208,73,4],[212,71,4],[216,69,8],
      [224,71,4],[228,73,4],[232,75,4],[236,71,4],
      [240,69,10],[250,68,6]
    ]
  },
  {
    name:'PINK + WHITE',
    shortName:'PINK+WHT',
    mp3File:'./music4.mp3',
    bpm:84,
    chords:[
      [45,52,56,59,64],
      [44,51,54,59,63],
      [42,49,52,56,61],
      [40,47,52,56,61]
    ],
    bassRoots:[33,32,30,28],
    melody:[
      [0,76,4],[4,75,4],[8,73,4],[12,71,4],
      [16,73,6],[22,71,4],[26,68,6],
      [32,71,4],[36,73,4],[40,75,4],[44,76,4],
      [48,75,8],[56,71,8],
      [64,76,4],[68,78,4],[72,80,4],[76,78,4],
      [80,76,6],[86,75,4],[90,73,6],
      [96,71,4],[100,73,4],[104,75,4],[108,73,4],
      [112,71,8],[120,68,8],
      [128,80,4],[132,78,4],[136,76,4],[140,75,4],
      [144,76,6],[150,75,4],[154,73,6],
      [160,71,4],[164,73,4],[168,75,4],[172,76,4],
      [176,75,8],[184,73,8],
      [192,76,4],[196,75,4],[200,73,4],[204,71,4],
      [208,73,6],[214,71,4],[218,68,6],
      [224,69,4],[228,71,4],[232,73,4],[236,71,4],
      [240,68,10],[250,71,6]
    ]
  }
];

const renderedTrackBuffers=[null,null,null,null];
const repoMp3Buffers=[null,null,null,null];
const repoMp3State=['idle','idle','idle','idle'];

function safeSetParam(param,val,now,tc){
  if(!param||!Number.isFinite(val)||!Number.isFinite(now))return;
  try{
    if(tc>0)param.setTargetAtTime(val,now,tc);
    else param.setValueAtTime(val,now);
  }catch(e){}
}

function syncSoundUI(){
  $('soundBtn').textContent=soundOn?'🔊':'🔇';
  $('settingsSoundBtn').textContent=soundOn?'🔊 SOUND: ON':'🔇 SOUND: OFF';
  $('soundStateLabel').textContent=soundOn?'ON':'OFF';
  $('soundStateLabel').style.color=soundOn?'#43dc85':'#ff526a';
  const activeMusic=soundOn&&musicOn;
  $('homeMusicBtn').textContent=activeMusic?'🎵':'🔇';
  $('homeMusicBtn').style.opacity=activeMusic?'1':'0.55';
  $('settingsMusicBtn').textContent=musicOn?'🎵 MUSIC: ON':'🔇 MUSIC: OFF';
  $('musicStateLabel').textContent=musicOn?'ON':'OFF';
  $('musicStateLabel').style.color=musicOn?'#43dc85':'#ff526a';
  if(usingCustomSong){
    if($('settingsTrackBtn'))$('settingsTrackBtn').textContent='📂 '+customSongName.slice(0,14);
    if($('homeTrackBtn'))$('homeTrackBtn').textContent='📂 MP3';
  } else {
    if($('settingsTrackBtn'))$('settingsTrackBtn').textContent='🎶 '+TRACKS[trackIndex].name;
    if($('homeTrackBtn'))$('homeTrackBtn').textContent='🎶 '+TRACKS[trackIndex].shortName;
  }
}

function midiHz(m){return 440*Math.pow(2,(m-69)/12);}

function renderRhodesChord(L,R,wetL,wetR,startSamp,durSamp,chordMidis,sr){
  const N=L.length;
  const freqs=chordMidis.map(midiHz);
  const numNotes=freqs.length;
  const phBody=new Float64Array(numNotes);
  const phTine=new Float64Array(numNotes);
  const phWarm=new Float64Array(numNotes);
  const pans=[0.22,0.36,0.50,0.64,0.78];
  for(let i=0;i<durSamp;i++){
    const gIdx=(startSamp+i)%N;
    const t=i/sr;
    const noteSec=durSamp/sr;
    const env=Math.min(1,t/0.022)*Math.exp(-t*0.65)*Math.min(1,(noteSec-t)/0.09);
    const tineEnv=Math.min(1,t/0.004)*Math.exp(-t*9.5);
    const tremL=0.82+0.18*Math.sin(TWO*3.2*t);
    const tremR=0.82-0.18*Math.sin(TWO*3.2*t);
    let sL=0,sR=0;
    for(let n=0;n<numNotes;n++){
      const f=freqs[n];
      const fDet=f*(1+(n%2===0?-0.0014:0.0014));
      phBody[n]+=TWO*fDet/sr;
      phWarm[n]+=TWO*(fDet*2)/sr;
      phTine[n]+=TWO*(fDet*7)/sr;
      const voice=(Math.sin(phBody[n])*0.72+Math.sin(phWarm[n])*0.18+Math.sin(phTine[n])*tineEnv*0.16);
      const p=pans[n%pans.length];
      sL+=voice*(1-p);
      sR+=voice*p;
    }
    const outL=sL*env*tremL*0.085;
    const outR=sR*env*tremR*0.085;
    L[gIdx]+=outL;
    R[gIdx]+=outR;
    wetL[gIdx]+=outR*0.36;
    wetR[gIdx]+=outL*0.36;
  }
}

function buildStudioTrackBuffer(ctx,tIdx){
  if(renderedTrackBuffers[tIdx])return renderedTrackBuffers[tIdx];
  const tr=TRACKS[tIdx];
  const sr=44100;
  const stepDur=(60/tr.bpm)/4;
  const totalSteps=256;
  const totalSec=totalSteps*stepDur;
  const N=Math.floor(totalSec*sr);
  const L=new Float32Array(N);
  const R=new Float32Array(N);
  const wetL=new Float32Array(N);
  const wetR=new Float32Array(N);

  let seed=4219+tIdx*313;
  const rand=()=>{seed=(seed*16807)%2147483647;return (seed/1073741823.5)-1;};

  for(let bar=0;bar<16;bar++){
    const chord=tr.chords[bar%4];
    const s1=Math.floor((bar*16)*stepDur*sr);
    const d1=Math.floor(10*stepDur*0.98*sr);
    renderRhodesChord(L,R,wetL,wetR,s1,d1,chord,sr);
    const s2=Math.floor((bar*16+10)*stepDur*sr);
    const d2=Math.floor(6*stepDur*0.96*sr);
    renderRhodesChord(L,R,wetL,wetR,s2,d2,chord,sr);
  }

  const bassNotes=[];
  for(let bar=0;bar<16;bar++){
    const root=tr.bassRoots[bar%4];
    bassNotes.push([bar*16+0, root, 6]);
    bassNotes.push([bar*16+6, root+12, 2]);
    bassNotes.push([bar*16+8, root+7, 4]);
    bassNotes.push([bar*16+12, root, 4]);
  }
  for(let b=0;b<bassNotes.length;b++){
    const [st,midi,durSteps]=bassNotes[b];
    const prevMidi=(b>0)?bassNotes[b-1][1]:midi;
    const fTarget=midiHz(midi);
    const fPrev=midiHz(prevMidi);
    const startSamp=Math.floor(st*stepDur*sr);
    const noteSec=durSteps*stepDur*0.96;
    const durSamp=Math.floor(noteSec*sr);
    let phSub=0,phTri=0;
    for(let i=0;i<durSamp;i++){
      const gIdx=(startSamp+i)%N;
      const t=i/sr;
      const fNow=fTarget+(fPrev-fTarget)*Math.exp(-t/0.028);
      const env=Math.min(1,t/0.012)*Math.exp(-t*1.65)*Math.min(1,(noteSec-t)/0.035);
      phSub+=TWO*fNow/sr;
      phTri=(phTri+fNow/sr)%1;
      const tri=4*Math.abs(phTri-0.5)-1;
      const sub=Math.sin(phSub)*0.78+tri*0.22;
      const bassOut=Math.tanh(sub*1.18)*env*0.30;
      L[gIdx]+=bassOut;
      R[gIdx]+=bassOut;
    }
  }

  for(let step=0;step<totalSteps;step++){
    const bar=Math.floor(step/16);
    const sInBar=step%16;
    const startSamp=Math.floor(step*stepDur*sr);
    const kickHit=(sInBar===0||sInBar===3||sInBar===8||sInBar===11||(bar%2===1&&sInBar===14));
    if(kickHit){
      const kLen=Math.floor(0.24*sr);
      let kPh=0;
      for(let i=0;i<kLen;i++){
        const gIdx=(startSamp+i)%N;
        const t=i/sr;
        const freq=44+82*Math.exp(-t*28);
        kPh+=TWO*freq/sr;
        const env=Math.min(1,t/0.004)*Math.exp(-t*14.5);
        const kick=Math.tanh(Math.sin(kPh)*1.25)*env*0.38;
        L[gIdx]+=kick;
        R[gIdx]+=kick;
      }
    }
    const snareHit=(sInBar===4||sInBar===12);
    const ghostRim=(sInBar===7||sInBar===15)&&(bar%2===1);
    if(snareHit||ghostRim){
      const snLen=Math.floor((ghostRim?0.08:0.20)*sr);
      let sPh1=0,sPh2=0,lpN=0;
      const gScale=ghostRim?0.32:1.0;
      for(let i=0;i<snLen;i++){
        const gIdx=(startSamp+i)%N;
        const t=i/sr;
        sPh1+=TWO*(380*Math.exp(-t*45)+165)/sr;
        sPh2+=TWO*(740*Math.exp(-t*60)+310)/sr;
        const rim=(Math.sin(sPh1)*0.65+Math.sin(sPh2)*0.35)*Math.exp(-t*34)*0.22;
        const wnL=rand(),wnR=rand();
        lpN+=0.38*(wnL-lpN);
        const brushEnv=Math.min(1,t/0.005)*Math.exp(-t*18);
        const sL=(rim+lpN*brushEnv*0.18)*gScale;
        const sR=(rim+(lpN*0.85+wnR*0.15)*brushEnv*0.18)*gScale;
        L[gIdx]+=sL;
        R[gIdx]+=sR;
        wetL[gIdx]+=sR*0.32;
        wetR[gIdx]+=sL*0.32;
      }
    }
    if(sInBar%2===0||sInBar===7||sInBar===15){
      const isAccent=(sInBar%4===2);
      const hLen=Math.floor((isAccent?0.095:0.038)*sr);
      let prevH=0;
      const hVol=isAccent?0.042:0.022;
      for(let i=0;i<hLen;i++){
        const gIdx=(startSamp+i)%N;
        const t=i/sr;
        const wn=rand();
        const hp=wn-prevH*0.86;prevH=wn;
        const env=Math.min(1,t/0.003)*Math.exp(-t*(isAccent?30:82));
        const hv=hp*env*hVol;
        L[gIdx]+=hv*0.92;
        R[gIdx]+=hv*1.08;
      }
    }
  }

  for(let m=0;m<tr.melody.length;m++){
    const [st,midi,durSteps]=tr.melody[m];
    const prevMidi=(m>0)?tr.melody[m-1][1]:midi;
    const fTarget=midiHz(midi);
    const fStart=midiHz(prevMidi);
    const startSamp=Math.floor(st*stepDur*sr);
    const noteSec=durSteps*stepDur*0.96;
    const durSamp=Math.floor(noteSec*sr);
    let ph1=0,ph2=0,phOct=0,lpL=0,lpR=0;
    for(let i=0;i<durSamp;i++){
      const gIdx=(startSamp+i)%N;
      const t=i/sr;
      const fGlide=fTarget+(fStart-fTarget)*Math.exp(-t/0.032);
      const vib=1+Math.sin(TWO*5.2*t)*Math.min(1,Math.max(0,(t-0.14)/0.16))*0.0065;
      const fNow=fGlide*vib;
      const env=Math.min(1,t/0.024)*Math.min(1,(noteSec-t)/0.065);
      ph1+=TWO*(fNow*0.9985)/sr;
      ph2+=TWO*(fNow*1.0015)/sr;
      phOct+=TWO*(fNow*2.0)/sr;
      const rawL=Math.sin(ph1)*0.78+Math.sin(phOct)*0.16*Math.exp(-t*3.5);
      const rawR=Math.sin(ph2)*0.78+Math.sin(phOct)*0.16*Math.exp(-t*3.5);
      lpL+=0.28*(rawL-lpL);
      lpR+=0.28*(rawR-lpR);
      const amp=env*0.165;
      L[gIdx]+=lpL*amp;
      R[gIdx]+=lpR*amp;
      wetL[gIdx]+=lpR*amp*0.58;
      wetR[gIdx]+=lpL*amp*0.58;
    }
  }

  const d1=Math.floor(stepDur*3*sr);
  const d2=Math.floor(stepDur*6*sr);
  for(let i=0;i<N;i++){
    const s1=(i-d1+N)%N;
    const s2=(i-d2+N)%N;
    L[i]+=wetR[s1]*0.34+wetL[s2]*0.18;
    R[i]+=wetL[s1]*0.34+wetR[s2]*0.18;
  }

  let maxPeak=0.001;
  for(let i=0;i<N;i++){
    L[i]=Math.tanh(L[i]*1.15);
    R[i]=Math.tanh(R[i]*1.15);
    const p=Math.max(Math.abs(L[i]),Math.abs(R[i]));
    if(p>maxPeak)maxPeak=p;
  }
  const normGain=0.86/maxPeak;
  const buf=ctx.createBuffer(2,N,sr);
  const outL=buf.getChannelData(0);
  const outR=buf.getChannelData(1);
  for(let i=0;i<N;i++){
    outL[i]=L[i]*normGain;
    outR[i]=R[i]*normGain;
  }
  renderedTrackBuffers[tIdx]=buf;
  return buf;
}

function playBufferOnMusicBus(buf){
  if(!audio||!musicBus||!buf)return;
  if(musicSource){
    try{musicSource.stop();}catch(e){}
    try{musicSource.disconnect();}catch(e){}
    musicSource=null;
  }
  musicSource=audio.createBufferSource();
  musicSource.buffer=buf;
  musicSource.loop=true;
  musicSource.connect(musicFilter);
  musicSource.start(0);
  updateMusicGain();
}

function tryLoadRepoMp3(tIdx){
  if(!audio||repoMp3State[tIdx]!=='idle')return;
  repoMp3State[tIdx]='loading';
  fetch(TRACKS[tIdx].mp3File).then(res=>{
    if(!res.ok)throw new Error('404');
    return res.arrayBuffer();
  }).then(ab=>audio.decodeAudioData(ab)).then(decoded=>{
    repoMp3Buffers[tIdx]=decoded;
    repoMp3State[tIdx]='ready';
    if(!usingCustomSong&&trackIndex===tIdx){
      playBufferOnMusicBus(decoded);
    }
  }).catch(()=>{
    repoMp3State[tIdx]='missing';
  });
}

function startMusicPlayback(){
  if(!audio||!musicBus)return;
  try{
    if(usingCustomSong&&customAudioEl){
      if(musicSource){
        try{musicSource.stop();}catch(e){}
        try{musicSource.disconnect();}catch(e){}
        musicSource=null;
      }
      if(musicOn&&soundOn)customAudioEl.play().catch(()=>{});
      updateMusicGain();
      return;
    }
    if(customAudioEl){
      try{customAudioEl.pause();}catch(e){}
    }
    if(repoMp3Buffers[trackIndex]){
      playBufferOnMusicBus(repoMp3Buffers[trackIndex]);
      return;
    }
    const buf=buildStudioTrackBuffer(audio,trackIndex);
    playBufferOnMusicBus(buf);
    tryLoadRepoMp3(trackIndex);
  }catch(e){}
}

function loadCustomAudioFile(file){
  if(!file)return;
  initAudio();
  try{
    const url=URL.createObjectURL(file);
    if(!customAudioEl){
      customAudioEl=new Audio();
      customAudioEl.loop=true;
      customAudioEl.crossOrigin='anonymous';
      customMediaNode=audio.createMediaElementSource(customAudioEl);
      customMediaNode.connect(musicFilter);
    }
    customAudioEl.src=url;
    customSongName=file.name.replace(/\.[^/.]+$/,'').toUpperCase();
    usingCustomSong=true;
    musicOn=true;
    soundOn=true;
    storageSet('nitroMusicOn','true');
    storageSet('nitroSoundOn','true');
    syncSoundUI();
    startMusicPlayback();
    msg('📂 PLAYING: '+customSongName.slice(0,18));
  }catch(e){
    msg('⚠️ COULD NOT LOAD AUDIO FILE');
  }
}

function initAudio(){
  try{
    if(audio){
      if(audio.state!=='running')audio.resume().catch(()=>{});
      if(!musicSource&&!usingCustomSong&&musicBus)startMusicPlayback();
      updateMusicGain();
      return;
    }
    const AC=window.AudioContext||window.webkitAudioContext;
    if(!AC)return;
    audio=new AC();
    audio.onstatechange=()=>{
      if(soundOn&&audio&&audio.state!=='running'){
        audio.resume().catch(()=>{});
      }
    };
    masterGain=audio.createGain();
    masterGain.gain.value=soundOn?0.94:0.0001;
    masterGain.connect(audio.destination);

    sfxLimiter=audio.createDynamicsCompressor();
    sfxLimiter.threshold.value=-12;
    sfxLimiter.knee.value=16;
    sfxLimiter.ratio.value=4;
    sfxLimiter.attack.value=0.005;
    sfxLimiter.release.value=0.15;

    sfxBus=audio.createGain();
    sfxBus.gain.value=0.68;
    sfxBus.connect(sfxLimiter);
    sfxLimiter.connect(masterGain);

    const bufLen=audio.sampleRate*2;
    noiseBufferShared=audio.createBuffer(1,bufLen,audio.sampleRate);
    const nd=noiseBufferShared.getChannelData(0);
    for(let i=0;i<bufLen;i++)nd[i]=(Math.random()*2-1)*0.40;

    subOsc=audio.createOscillator();subOsc.type='sine';
    midOsc=audio.createOscillator();midOsc.type='triangle';
    harmOsc=audio.createOscillator();harmOsc.type='sine';
    const subGain=audio.createGain();subGain.gain.value=.56;
    const midGain=audio.createGain();midGain.gain.value=.28;
    const harmGain=audio.createGain();harmGain.gain.value=.14;

    engineFilter=audio.createBiquadFilter();
    engineFilter.type='lowpass';
    engineFilter.frequency.value=210;
    engineFilter.Q.value=0.85;

    engineGain=audio.createGain();
    engineGain.gain.value=0.0001;

    subOsc.connect(subGain);subGain.connect(engineFilter);
    midOsc.connect(midGain);midGain.connect(engineFilter);
    harmOsc.connect(harmGain);harmGain.connect(engineFilter);
    engineFilter.connect(engineGain);
    engineGain.connect(sfxBus);
    subOsc.start();midOsc.start();harmOsc.start();

    const windSrc=audio.createBufferSource();
    windSrc.buffer=noiseBufferShared;windSrc.loop=true;
    const windFilter=audio.createBiquadFilter();
    windFilter.type='lowpass';windFilter.frequency.value=280;
    windGain=audio.createGain();windGain.gain.value=0.0001;
    windSrc.connect(windFilter);windFilter.connect(windGain);windGain.connect(sfxBus);
    windSrc.start();

    const tireSrc=audio.createBufferSource();
    tireSrc.buffer=noiseBufferShared;tireSrc.loop=true;
    const tireFilter=audio.createBiquadFilter();
    tireFilter.type='bandpass';tireFilter.frequency.value=920;tireFilter.Q.value=1.2;
    tireGain=audio.createGain();tireGain.gain.value=0.0001;
    tireSrc.connect(tireFilter);tireFilter.connect(tireGain);tireGain.connect(sfxBus);
    tireSrc.start();

    turboOsc=audio.createOscillator();turboOsc.type='sine';
    turboGain=audio.createGain();turboGain.gain.value=0.0001;
    turboOsc.connect(turboGain);turboGain.connect(sfxBus);
    turboOsc.start();

    musicFilter=audio.createBiquadFilter();
    musicFilter.type='lowpass';
    musicFilter.frequency.value=14000;
    musicFilter.Q.value=0.55;

    musicBus=audio.createGain();
    musicBus.gain.value=(soundOn&&musicOn)?0.62:0.0001;
    musicFilter.connect(musicBus);
    musicBus.connect(masterGain);

    startMusicPlayback();

    if(!audioWatchdogId){
      audioWatchdogId=setInterval(()=>{
        if(soundOn&&audio&&audio.state!=='running'){
          audio.resume().catch(()=>{});
        }
      },650);
    }
  }catch(e){}
}

function updateMusicGain(){
  if(!audio||!musicBus)return;
  const now=audio.currentTime;
  const active=(state==='RACING'||state==='COUNTDOWN');
  const target=(soundOn&&musicOn)?(state==='PAUSED'?0.32:(active?0.64:0.52)):0.0001;
  safeSetParam(musicBus.gain,target,now,0.12);
  if(usingCustomSong&&customAudioEl){
    if(soundOn&&musicOn&&customAudioEl.paused)customAudioEl.play().catch(()=>{});
    else if((!soundOn||!musicOn)&&!customAudioEl.paused)customAudioEl.pause();
  }
}

function playTone(freq,dur,type='sine',vol=.11,delay=0){
  if(!audio||!soundOn)return;
  if(audio.state!=='running')audio.resume().catch(()=>{});
  try{
    const t=audio.currentTime+delay;
    const o=audio.createOscillator();
    const g=audio.createGain();
    o.type=type;o.frequency.setValueAtTime(freq,t);
    g.gain.setValueAtTime(.0008,t);
    g.gain.linearRampToValueAtTime(vol,t+.015);
    g.gain.exponentialRampToValueAtTime(.0008,t+dur);
    o.connect(g);g.connect(sfxBus);
    o.start(t);o.stop(t+dur+.02);
  }catch(e){}
}

function playCrashSound(intensity=1){
  if(!audio||!soundOn||!noiseBufferShared)return;
  const nowPerf=performance.now();
  if(nowPerf-lastCrashSound<220)return;
  lastCrashSound=nowPerf;
  try{
    const t=audio.currentTime;
    const vol=clamp(intensity,.25,0.95);
    const o=audio.createOscillator();
    const og=audio.createGain();
    o.type='sine';
    o.frequency.setValueAtTime(105*vol+42,t);
    o.frequency.exponentialRampToValueAtTime(30,t+.17);
    og.gain.setValueAtTime(.001,t);
    og.gain.linearRampToValueAtTime(.22*vol,t+.008);
    og.gain.exponentialRampToValueAtTime(.0008,t+.18);
    o.connect(og);og.connect(sfxBus);
    o.start(t);o.stop(t+.19);

    const src=audio.createBufferSource();
    src.buffer=noiseBufferShared;
    const f=audio.createBiquadFilter();f.type='lowpass';f.frequency.setValueAtTime(680,t);
    const ng=audio.createGain();
    ng.gain.setValueAtTime(.001,t);
    ng.gain.linearRampToValueAtTime(.16*vol,t+.008);
    ng.gain.exponentialRampToValueAtTime(.0008,t+.15);
    src.connect(f);f.connect(ng);ng.connect(sfxBus);
    src.start(t,Math.random()*1.2,0.16);
  }catch(e){}
}

function playShiftWhoosh(){
  if(!audio||!soundOn||!noiseBufferShared)return;
  try{
    const t=audio.currentTime;
    const src=audio.createBufferSource();
    src.buffer=noiseBufferShared;
    const f=audio.createBiquadFilter();f.type='bandpass';f.frequency.setValueAtTime(720,t);f.Q.value=1.1;
    const g=audio.createGain();
    g.gain.setValueAtTime(.001,t);
    g.gain.linearRampToValueAtTime(.045,t+.012);
    g.gain.exponentialRampToValueAtTime(.0008,t+.13);
    src.connect(f);f.connect(g);g.connect(sfxBus);
    src.start(t,Math.random()*1.2,0.14);
  }catch(e){}
}

function playWinFanfare(){
  playTone(523.25,.16,'triangle',.13,0);
  playTone(659.25,.16,'triangle',.13,.13);
  playTone(783.99,.16,'triangle',.13,.26);
  playTone(1046.5,.45,'triangle',.15,.39);
}

// =========================================================================
// 4-SPEED GEARBOX (MAXIMUM GEAR = 4)
// =========================================================================
function computeGearAndRpm(spd){
  const safeSpd=Number.isFinite(spd)?Math.max(0,spd):0;
  const thresholds=[0,95,185,275,520];
  let g=1;
  for(let i=1;i<=4;i++){
    if(safeSpd>=thresholds[i-1])g=i;
  }
  const low=thresholds[g-1],high=thresholds[g];
  const ratio=clamp((safeSpd-low)/(high-low),0,1);
  const normRpm=g===1?(.18+ratio*.82):(.36+ratio*.64);
  return {gear:g,normRpm};
}

function audioUpdate(){
  if(!audio)return;
  if(soundOn&&audio.state!=='running'){
    audio.resume().catch(()=>{});
  }
  const now=audio.currentTime;
  updateMusicGain();
  if(!soundOn)return;
  const active=state==='RACING'||state==='COUNTDOWN';
  const boost=(held.nitro||keys.Space||keys.ShiftLeft)&&nitro>0&&state==='RACING';
  const throttle=held.accelerate||keys.ArrowUp||keys.KeyW||boost;
  if(musicFilter){
    const targetCutoff=active?(boost?18500:16500):9500;
    safeSetParam(musicFilter.frequency,targetCutoff,now,0.16);
  }
  const {gear,normRpm}=computeGearAndRpm(speed);
  if(state==='RACING'&&gear!==currentGear){
    if(gear>currentGear&&speed>40){
      playShiftWhoosh();
      exhaustPopTimer=.16;
    }
    currentGear=gear;
  }
  $('gearHud').textContent=currentGear;
  const revBoost=(state==='COUNTDOWN'&&throttle)?.28:0;
  const effectiveRpm=clamp(normRpm+revBoost+(boost?.12:0),0,1.15);
  const baseFreq=36+effectiveRpm*62;
  safeSetParam(subOsc.frequency,baseFreq,now,.05);
  safeSetParam(midOsc.frequency,baseFreq*1.5,now,.05);
  safeSetParam(harmOsc.frequency,baseFreq*2.0,now,.05);
  const cutoff=165+effectiveRpm*210+(throttle?50:0)+(boost?75:0);
  safeSetParam(engineFilter.frequency,cutoff,now,.06);
  const targetVol=active?(.044+effectiveRpm*.050+(throttle?.015:0)):.0001;
  safeSetParam(engineGain.gain,targetVol,now,.08);
  safeSetParam(windGain.gain,active?Math.min(.036,Math.max(0,speed)/5800):.0001,now,.15);
  const safeLatVel=Number.isFinite(latVel)?Math.abs(latVel):0;
  const slipping=safeLatVel>9.2;
  safeSetParam(tireGain.gain,state==='RACING'&&slipping?Math.min(.026,safeLatVel/380):.0001,now,.06);
  safeSetParam(turboOsc.frequency,boost?350+Math.max(0,speed)*.75:180,now,.06);
  safeSetParam(turboGain.gain,boost?.016:.0001,now,.07);
}

function toggleSound(){
  soundOn=!soundOn;
  storageSet('nitroSoundOn',String(soundOn));
  saveGameProgress();
  syncSoundUI();
  if(soundOn){
    initAudio();
    if(masterGain)safeSetParam(masterGain.gain,0.94,audio.currentTime,0.05);
    playTone(660,.1,'sine',.08);
  } else {
    if(masterGain)safeSetParam(masterGain.gain,0.0001,audio.currentTime,0.05);
  }
}

function toggleMusic(){
  musicOn=!musicOn;
  storageSet('nitroMusicOn',String(musicOn));
  saveGameProgress();
  if(musicOn&&!soundOn){
    soundOn=true;
    storageSet('nitroSoundOn','true');
  }
  syncSoundUI();
  initAudio();
  if(masterGain&&soundOn)safeSetParam(masterGain.gain,0.94,audio.currentTime,0.05);
  updateMusicGain();
  if(musicOn)playTone(784,.1,'sine',.08);
}

function switchMusicTrack(){
  usingCustomSong=false;
  trackIndex=(trackIndex+1)%TRACKS.length;
  storageSet('nitroTrackIndex',String(trackIndex));
  saveGameProgress();
  if(!musicOn){
    musicOn=true;
    storageSet('nitroMusicOn','true');
  }
  if(!soundOn){
    soundOn=true;
    storageSet('nitroSoundOn','true');
  }
  syncSoundUI();
  initAudio();
  if(masterGain)safeSetParam(masterGain.gain,0.94,audio.currentTime,0.05);
  startMusicPlayback();
  msg('🎶 TRACK '+(trackIndex+1)+'/4: '+TRACKS[trackIndex].name);
}

// =========================================================================
// SCENE SETUP, HIGH-DIFFICULTY 10-CAR RACE & COLLISION PHYSICS
// =========================================================================
function build(){
  detectHardwarePower();
  scene=new THREE.Scene();
  scene.background=new THREE.Color(0x8ec4e6);
  scene.fog=new THREE.FogExp2(0x9bcbe8,.0019);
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
  sunLight.shadow.camera.left=-90;sunLight.shadow.camera.right=90;
  sunLight.shadow.camera.top=90;sunLight.shadow.camera.bottom=-90;
  scene.add(sunLight);
  scene.add(sunLight.target);
  scene.add(new THREE.DirectionalLight(0x88c2ff,.45));

  applyFpsSettings();
  syncSoundUI();
  buildProEnvironment();
  initWindLines();
  initSparks();
  player=makeCar(cars[0].color,true,0);
  scene.add(player.group);
  player.group.visible=false;
  buildShowroom();
  recycleRoadChunks();
  bind();
  window.addEventListener('resize',resize);
  requestAnimationFrame(animate);
}

function buildShowroom(){
  const canvas=$('showroomCanvas');
  const w=Math.max(240,canvas.clientWidth||320),h=Math.max(170,canvas.clientHeight||218);
  try{
    showroomRenderer=new THREE.WebGLRenderer({canvas,alpha:true,antialias:true,powerPreference:'high-performance'});
    showroomRenderer.setPixelRatio(Math.min(window.devicePixelRatio||1,1.6));
    showroomRenderer.setSize(w,h,false);
    showroomRenderer.setClearColor(0x000000,0);
    showroomRenderer.outputEncoding=THREE.sRGBEncoding;
    showroomRenderer.toneMapping=THREE.ACESFilmicToneMapping;
    showroomRenderer.toneMappingExposure=1.18;
    showroomScene=new THREE.Scene();
    showroomCamera=new THREE.PerspectiveCamera(34,w/h,.1,100);
    showroomCamera.position.set(6.2,3.1,7.5);
    showroomCamera.lookAt(0,.68,0);

    showroomScene.add(new THREE.HemisphereLight(0xc9f4ff,0x17263a,2.0));
    const key=new THREE.DirectionalLight(0xffffff,3.0);key.position.set(-4,8,6);showroomScene.add(key);
    const rim=new THREE.DirectionalLight(0x00dfff,2.2);rim.position.set(5,4,-5);showroomScene.add(rim);
    const warm=new THREE.DirectionalLight(0xffb52e,1.3);warm.position.set(-5,2,-3);showroomScene.add(warm);

    const floor=new THREE.Mesh(new THREE.CircleGeometry(5.8,64),new THREE.MeshBasicMaterial({color:0x071827,transparent:true,opacity:.54}));
    floor.rotation.x=-Math.PI/2;floor.position.y=-.23;showroomScene.add(floor);
    showroomBase=new THREE.Mesh(new THREE.CylinderGeometry(4.25,4.45,.22,64),new THREE.MeshStandardMaterial({color:0x10283a,metalness:.82,roughness:.25}));
    showroomBase.position.set(0,-.20,0);showroomScene.add(showroomBase);
    showroomRing=new THREE.Mesh(new THREE.TorusGeometry(4.0,.045,8,96),new THREE.MeshBasicMaterial({color:0x00dfff,transparent:true,opacity:.95}));
    showroomRing.rotation.x=Math.PI/2;showroomRing.position.y=-.075;showroomScene.add(showroomRing);
    const ring2=new THREE.Mesh(new THREE.TorusGeometry(3.35,.022,8,96),new THREE.MeshBasicMaterial({color:0xffb52e,transparent:true,opacity:.8}));
    ring2.rotation.x=Math.PI/2;ring2.position.y=-.06;showroomScene.add(ring2);

    setShowcaseCar();
    resizeShowroom();
  }catch(err){
    console.warn('3D showroom renderer unavailable:',err);
    canvas.style.display='none';
    $('carName').style.marginTop='28px';
  }
}
function resizeShowroom(){
  if(!showroomRenderer||!showroomCamera)return;
  const canvas=$('showroomCanvas');
  const w=Math.max(240,canvas.clientWidth||320),h=Math.max(170,canvas.clientHeight||218);
  showroomRenderer.setSize(w,h,false);
  showroomCamera.aspect=w/h;
  showroomCamera.updateProjectionMatrix();
}
function setShowcaseCar(){
  if(!showroomScene)return;
  if(showcaseCar){
    showroomScene.remove(showcaseCar.group);
    showcaseCar.group.traverse(o=>{
      if(o.geometry)o.geometry.dispose();
      if(o.material){
        if(Array.isArray(o.material))o.material.forEach(m=>m.dispose());
        else o.material.dispose();
      }
    });
  }
  showcaseCar=makeCar(cars[carIndex].color,true,carIndex);
  showcaseCar.group.scale.setScalar(1.22);
  showcaseCar.group.position.set(0,-.02,0);
  showcaseCar.group.rotation.y=-.62;
  showcaseCar.beams.forEach(b=>b.visible=false);
  showcaseCar.underNeon.visible=true;
  showroomScene.add(showcaseCar.group);
}
function updateShowroom(dt){
  if(state!=='MENU')return;
  showroomTime+=dt;
  if(showcaseCar){
    showcaseCar.group.rotation.y=-.72+Math.sin(showroomTime*.38)*.52;
    showcaseCar.group.position.y=-.02+Math.sin(showroomTime*1.25)*.035;
  }
  if(showroomRing)showroomRing.rotation.z=showroomTime*.22;
  if(showroomRenderer&&showroomScene&&showroomCamera)showroomRenderer.render(showroomScene,showroomCamera);
}
function syncCoinsUI(){
  const val=Math.max(0,Math.round(coins));
  $('homeCoinsBadge').textContent='🪙 '+val;
  $('garageCoinsVal').textContent='🪙 '+val;
}

function setCar(i){
  carIndex=(i+cars.length)%cars.length;
  saveGameProgress();
  const st=getEffectiveCarStats(carIndex);
  $('carName').textContent=st.base.name;
  $('carRealName').textContent=st.base.real+' · '+st.base.class;
  $('carStats').textContent='TOP SPEED '+st.effectiveMax+' KM/H · '+st.base.trait;
  $('carSpeedValue').textContent=st.effectiveMax+' KM/H';
  $('carAccelValue').textContent=Math.round(st.effectiveAcc);
  $('carHandlingValue').textContent=st.effectiveHandling;
  $('carSpeedBar').style.width=clamp(st.effectiveMax/380*100,15,100)+'%';
  $('carAccelBar').style.width=clamp(st.effectiveAcc/230*100,15,100)+'%';
  $('carHandlingBar').style.width=clamp(st.effectiveHandling/2.8*100,15,100)+'%';
  $('menuPanel').querySelector('h2').textContent='SELECT YOUR CAR · '+String(carIndex+1).padStart(2,'0')+' / 08';
  if(showcaseCar)setShowcaseCar();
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
// REPAIR & UNLIMITED UPGRADE GARAGE UI + PAID TRANSACTIONS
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

  $('repairPctBadge').textContent=cond+'% HEALTH';
  const hColor=cond>70?'#43dc85':(cond>40?'#ffe477':'#ff526a');
  $('repairPctBadge').style.borderColor=hColor;
  $('repairPctBadge').style.color=hColor;
  $('repairHealthBar').style.width=cond+'%';
  $('repairHealthBar').style.background=cond>70?'linear-gradient(90deg,#43dc85,#00e5ff)':(cond>40?'#ffb52e':'#ff526a');
  const repCost=getRepairCost(cond);
  const repBtn=$('repairCarBtn');
  if(cond>=100){
    $('repairStatusDesc').textContent='Car is at 100% peak health! High-speed collisions cause wear and reduce top speed.';
    repBtn.textContent='✅ CAR AT 100% (NO REPAIR NEEDED)';
    repBtn.classList.add('disabledBtn');
  } else {
    const penaltyPct=Math.round((1-st.condFactor)*100);
    $('repairStatusDesc').textContent='Damaged ('+cond+'%): Losing ~'+penaltyPct+'% speed & power. Repair with Coins to restore 100%!';
    repBtn.textContent='🔧 REPAIR TO 100% (🪙 '+repCost+' COINS)';
    if(coins>=repCost)repBtn.classList.remove('disabledBtn');
    else repBtn.classList.add('disabledBtn');
  }

  $('engineLvlBadge').textContent='LV. '+up.engine+' · UNLIMITED';
  const engBonusTotal=(up.engine-1)*10;
  const engBtn=$('upgradeEngineBtn');
  const eCost=getEngineUpgradeCost(up.engine);
  $('engineUpgradeDesc').textContent='Current Bonus: +'+engBonusTotal+' KM/H · Next Lv.'+(up.engine+1)+': +10 KM/H Speed & +7% Accel.';
  engBtn.textContent='⚙️ UPGRADE ENGINE → LV.'+(up.engine+1)+' (🪙 '+eCost+' COINS)';
  if(coins>=eCost)engBtn.classList.remove('disabledBtn');
  else engBtn.classList.add('disabledBtn');

  $('tyresLvlBadge').textContent='LV. '+up.tyres+' · UNLIMITED';
  const tyreBonusTotal=(up.tyres-1)*10;
  const tyreBtn=$('upgradeTyresBtn');
  const tCost=getTyresUpgradeCost(up.tyres);
  $('tyresUpgradeDesc').textContent='Current Bonus: +'+tyreBonusTotal+'% Grip · Next Lv.'+(up.tyres+1)+': +10% Steering & Cornering Control.';
  tyreBtn.textContent='🛞 UPGRADE TYRES → LV.'+(up.tyres+1)+' (🪙 '+tCost+' COINS)';
  if(coins>=tCost)tyreBtn.classList.remove('disabledBtn');
  else tyreBtn.classList.add('disabledBtn');
}

function openGarage(){
  initAudio();
  $('garageOverlay').style.display='flex';
  renderGarage();
}

let repairTouchHandledAt=0;
function repairSelectedCar(event){
  const now=Date.now();
  if(event && event.type==='click' && now-repairTouchHandledAt<700)return;
  if(event && event.type==='pointerup' && event.pointerType==='touch')repairTouchHandledAt=now;
  if(event){event.preventDefault();event.stopPropagation();}
  const up=getCarState(carIndex);
  const currentHealth=Number(up.condition);
  const cond=Number.isFinite(currentHealth)?Math.round(currentHealth):100;
  if(cond>=100){
    renderGarage();
    showGarageToast('Car is already at 100% health!','#8affbe');
    return;
  }
  const cost=getRepairCost(cond);
  if(!Number.isFinite(cost)||cost<=0){
    showGarageToast('Repair cost could not be calculated. Please reopen the garage.','#ff8495');
    renderGarage();
    return;
  }
  if(coins<cost){
    playTone(180,.18,'sawtooth',.12);
    showGarageToast('❌ Not enough Coins! Need 🪙 '+cost+' Coins.','#ff8495');
    renderGarage();
    return;
  }
  coins=Math.max(0,coins-cost);
  up.condition=100;
  saveEconomy();
  updateCondHud();
  renderGarage();
  if(typeof setCar==='function'){
    $('carUpgradeSummary').textContent='⚙️ ENGINE LV.'+up.engine+' · 🛞 TYRES LV.'+up.tyres+' · 🛡️ 100% HEALTH';
  }
  playTone(620,.12,'triangle',.14,0);
  playTone(880,.18,'triangle',.14,.1);
  showGarageToast('✅ CAR REPAIRED TO 100% · -🪙 '+cost,'#43dc85');
}
$('repairCarBtn').addEventListener('click',repairSelectedCar);
$('repairCarBtn').addEventListener('pointerup',event=>{
  if(event.pointerType==='touch'){
    event.preventDefault();
    repairSelectedCar(event);
  }
});

$('upgradeEngineBtn').onclick=()=>{
  const up=getCarState(carIndex);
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
  const topWon=completed.length?Math.max(...completed):0;
  maxUnlocked=Math.max(1,Math.min(50,Math.max(maxUnlocked,topWon+1)));
  selectedLevel=Math.max(1,Math.min(maxUnlocked,Number(selectedLevel)||maxUnlocked));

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
      b.onclick=()=>{selectedLevel=i;saveGameProgress();updateLevelUI()};
    }
    grid.appendChild(b);
  }
  const atmLabel=getLevelAtmosphere(selectedLevel)==='DAY'?'☀️ DAY':(getLevelAtmosphere(selectedLevel)==='SUNSET'?'🌅 SUNSET':'🌙 NEON NIGHT');
  $('difficultyBadge').textContent='LEVEL '+selectedLevel+' · '+raceDifficulty+' · '+atmLabel;
  const replayTag=completed.includes(selectedLevel)?' (WON · REPLAYABLE)':'';
  const best=Number(bestTimes[selectedLevel]||0);
  $('progressText').textContent='SELECTED: LEVEL '+selectedLevel+replayTag+' · '+completed.length+'/50 WON'+(best?' · BEST '+timeFmt(best):' · NO RECORD YET');
}

function updateLevelUI(){
  renderLevels();
  const isReplay=completed.includes(selectedLevel);
  $('startBtn').textContent=(isReplay?'REPLAY LEVEL ':'START LEVEL ')+selectedLevel+' ▶';
}

$('laps3').onclick=()=>{totalLaps=3;$('laps3').classList.add('selected');$('laps5').classList.remove('selected');saveGameProgress()};
$('laps5').onclick=()=>{totalLaps=5;$('laps5').classList.add('selected');$('laps3').classList.remove('selected');saveGameProgress()};

// =========================================================================
// INCREASED PER-LEVEL DIFFICULTY CURVE (Levels 1 to 50)
// =========================================================================
function levelAI(i){
  const difficultyFactor=raceDifficulty==='ROOKIE'?.84:(raceDifficulty==='ELITE'?1.13:1);
  const base=(308+level*2.65)*difficultyFactor;
  const podiumAceBonus=i>=5?(i-4)*4.6:0;
  return base+i*4.1+podiumAceBonus+Math.random()*3.0;
}

function resetCars(){
  if(player)scene.remove(player.group);
  ai.forEach(a=>scene.remove(a.car.group));
  ai=[];
  applyLevelAtmosphere(level);
  const lightsOn=currentAtmosphere!=='DAY';
  player=makeCar(cars[carIndex].color,true,carIndex);
  player.group.visible=true;
  player.beams.forEach(b=>b.visible=lightsOn);
  player.underNeon.visible=lightsOn;
  scene.add(player.group);
  playerZ=0;progress=0;lateral=0;latVel=0;currentGear=1;
  playerPitch=0;playerRoll=0;playerSpin=0;shakeTime=0;
  nearMissCombo=0;nearMissTimer=0;raceBonusCoins=0;comboBannerTimer=0;
  driftCharge=0;driftActive=false;
  prevBoostActive=false;exhaustPopTimer=0;
  $('comboBanner').style.display='none';
  player.group.position.set(0,0,0);
  player.group.rotation.set(0,0,0);

  const gridSlots=[
    {x:-10.5,z:-8.0},  {x: 10.5,z:-8.0},
    {x: -6.3,z:-14.5}, {x: 6.3,z:-14.5},
    {x:  0.0,z:-21.0},
    {x:-12.6,z:-27.5}, {x: 12.6,z:-27.5},
    {x: -6.3,z:-34.0}, {x: 6.3,z:-34.0}
  ];
  for(let i=0;i<9;i++){
    let car=makeCar(aiColors[i%aiColors.length],false,(i+1)%cars.length);
    car.underNeon.visible=lightsOn;
    scene.add(car.group);
    let slot=gridSlots[i];
    car.group.position.set(slot.x,0,slot.z);
    ai.push({
      car, z:slot.z, x:slot.x, targetX:slot.x,
      latVel:0, roll:0, pitch:0, spin:0, stunTimer:0, nearMissCooldown:0,
      nitro:82+i*2, boosting:false, boostTimer:0,
      laneTimer:.7+Math.random()*1.1,
      progress:-slot.z/LAP_LENGTH, speed:0, topSpeed:levelAI(i), skill:i
    });
  }
  updateGantryLabels();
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
  if(showcaseCar)showcaseCar.group.visible=false;
  selectedLevel=Math.max(1,Math.min(maxUnlocked,selectedLevel));
  level=selectedLevel;
  saveGameProgress();
  resetCars();
  speed=0;nitro=100;lap=1;raceTime=0;finished=false;
  state='COUNTDOWN';countdown=3;lastCountInt=4;
  held={left:false,right:false,accelerate:false,brake:false,nitro:false,drift:false};
  driftCharge=0;$('driftFill').style.width='0%';$('driftBtn').classList.remove('active');
  $('overlay').style.display='none';
  $('settingsOverlay').style.display='none';
  $('garageOverlay').style.display='none';
  $('hud').style.display='flex';
  $('telemetryRow').style.display='flex';
  updateFtsDisplay(targetFps===120?60:targetFps);
  updateCondHud();
  $('gapHudVal').textContent='GAP: 0m';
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
function setDifficulty(d){
  raceDifficulty=d;
  saveGameProgress();
  ['diffRookie','diffPro','diffElite'].forEach(id=>$(id).classList.remove('selected'));
  $('diff'+(d==='ROOKIE'?'Rookie':d==='PRO'?'Pro':'Elite')).classList.add('selected');
  updateLevelUI();
}
$('diffRookie').onclick=()=>setDifficulty('ROOKIE');
$('diffPro').onclick=()=>setDifficulty('PRO');
$('diffElite').onclick=()=>setDifficulty('ELITE');

$('againBtn').onclick=startRace;

function goHome(){
  state='MENU';
  saveGameProgress();
  if(showcaseCar)showcaseCar.group.visible=true;
  updateWindLines(0,false);
  $('overlay').style.display='flex';
  $('menuPanel').style.display='block';
  $('results').style.display='none';
  $('hud').style.display='none';
  $('telemetryRow').style.display='none';
  $('comboBanner').style.display='none';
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

function updateGapTelemetry(){
  let nearestAhead=Infinity;
  let nearestBehind=Infinity;
  for(let i=0;i<ai.length;i++){
    const diffMeters=Math.round(playerZ-ai[i].z);
    if(diffMeters>0&&diffMeters<nearestAhead)nearestAhead=diffMeters;
    if(diffMeters<=0&&(-diffMeters)<nearestBehind)nearestBehind=-diffMeters;
  }
  const r=rank();
  if(r===1&&nearestBehind<Infinity){
    $('gapHudVal').textContent='LEAD: +'+nearestBehind+'m';
    $('gapHudVal').style.color='#43dc85';
  } else if(nearestAhead<Infinity){
    $('gapHudVal').textContent='1ST IN: '+nearestAhead+'m';
    $('gapHudVal').style.color='#ffe477';
  }
}

function finish(){
  if(finished)return;
  finished=true;
  updateWindLines(0,false);
  let r=rank(),win=r===1;
  const oldBest=Number(bestTimes[level]||0);
  const newRecord=!oldBest||raceTime<oldBest;
  if(newRecord){
    bestTimes[level]=raceTime;
    storageSet('nitroBestTimes',JSON.stringify(bestTimes));
  }
  state='FINISHED';
  let winCoins=0;
  if(win){
    playWinFanfare();
    winCoins=550+level*60+(totalLaps===5?300:0);
    coins+=winCoins;
    if(!completed.includes(level))completed.push(level);
    maxUnlocked=Math.max(maxUnlocked,Math.min(50,level+1));
    selectedLevel=maxUnlocked;
    storageSet('nitroCompleted',JSON.stringify(completed));
    storageSet('nitroMaxLevel',String(maxUnlocked));
  }
  saveEconomy();
  syncCoinsUI();
  let suffix=r===1?'ST':r===2?'ND':r===3?'RD':'TH';
  $('resultHeading').textContent=win?'VICTORY! LEVEL CLEARED':'RACE COMPLETE';
  $('resultPosition').textContent=r+suffix+' / 10';
  if(win){
    const bonusNote=raceBonusCoins>0?' (+'+raceBonusCoins+' NEAR-MISS BONUS)':'';
    $('resultCoinsEarned').textContent='🪙 +'+(winCoins+raceBonusCoins)+' COINS'+bonusNote+' · TOTAL: '+Math.round(coins);
    $('resultCoinsEarned').style.borderColor='#ffb52e';
    $('resultCoinsEarned').style.color='#ffe477';
  } else {
    $('resultCoinsEarned').textContent=raceBonusCoins>0
      ?('🪙 +'+raceBonusCoins+' NEAR-MISS COINS KEPT! WIN 1ST FOR +'+(550+level*60))
      :'🪙 0 COINS — FINISH 1ST TO WIN COINS!';
    $('resultCoinsEarned').style.borderColor='#55dfff55';
    $('resultCoinsEarned').style.color='#9deaff';
  }
  $('resultText').textContent=win?'YOU WIN! USE COINS TO REPAIR & UPGRADE':'TOUGH PACK! UPGRADE ENGINE OR USE SLIPSTREAM TO WIN';
  $('resultTime').textContent='LEVEL '+level+' · TIME '+timeFmt(raceTime)+' · BEST '+timeFmt(Number(bestTimes[level]||raceTime))+(newRecord?' · NEW RECORD!':'')+' · CAR HEALTH '+Math.round(getCarState(carIndex).condition)+'%';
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
  $('comboBanner').style.display='none';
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
    saveGameProgress();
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

function cycleCameraMode(){
  camModeIdx=(camModeIdx+1)%CAM_MODES.length;
  const mode=CAM_MODES[camModeIdx];
  $('camHudBtn').textContent='🎥 '+mode;
  playTone(680,.08,'sine',.09);
  msg('🎥 CAMERA VIEW: '+mode);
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
  bindBtn('driftBtn','drift');

  window.addEventListener('keydown',e=>{
    keys[e.code]=true;
    if(e.code==='KeyC'&&state==='RACING')cycleCameraMode();
    if(['ArrowUp','ArrowDown','ArrowLeft','ArrowRight','Space'].includes(e.code))e.preventDefault();
  });
  window.addEventListener('keyup',e=>keys[e.code]=false);

  history.pushState({nitroGame:true},'','#nitro-race');
  window.addEventListener('popstate',()=>{
    history.pushState({nitroGame:true},'','#nitro-race');
    if(state==='RACING')pause();
  });

  $('camHudBtn').onclick=cycleCameraMode;
  $('soundBtn').onclick=toggleSound;
  $('settingsSoundBtn').onclick=toggleSound;
  $('homeMusicBtn').onclick=toggleMusic;
  $('settingsMusicBtn').onclick=toggleMusic;
  if($('settingsTrackBtn'))$('settingsTrackBtn').onclick=switchMusicTrack;
  if($('homeTrackBtn'))$('homeTrackBtn').onclick=switchMusicTrack;
  if($('loadCustomMp3Btn')&&$('customAudioInput')){
    $('loadCustomMp3Btn').onclick=()=>$('customAudioInput').click();
    $('customAudioInput').onchange=e=>{if(e.target.files&&e.target.files[0])loadCustomAudioFile(e.target.files[0]);};
  }

  const ensureAudioRunning=()=>{
    if(!soundOn)return;
    if(!audio)initAudio();
    else if(audio.state!=='running')audio.resume().catch(()=>{});
  };
  window.addEventListener('pointerdown',ensureAudioRunning,{passive:true});
  window.addEventListener('touchstart',ensureAudioRunning,{passive:true});
  window.addEventListener('keydown',ensureAudioRunning);
  document.addEventListener('visibilitychange',()=>{
    if(!document.hidden)ensureAudioRunning();
  });
  window.addEventListener('focus',ensureAudioRunning);
  window.addEventListener('pageshow',ensureAudioRunning);

  $('openSettingsBtn').onclick=()=>{$('settingsOverlay').style.display='flex'};
  $('closeSettingsBtn').onclick=()=>{$('settingsOverlay').style.display='none'};
  $('openGarageBtn').onclick=openGarage;
  $('panelGarageBtn').onclick=openGarage;
  $('closeGarageBtn').onclick=()=>{$('garageOverlay').style.display='none';setCar(carIndex)};
  $('garagePrevCar').onclick=()=>setCar(carIndex-1);
  $('garageNextCar').onclick=()=>setCar(carIndex+1);

  $('fpsAuto').onclick=()=>{fpsMode='AUTO';storageSet('nitroFpsMode',fpsMode);saveGameProgress();applyFpsSettings()};
  $('fps30').onclick=()=>{fpsMode='30';storageSet('nitroFpsMode',fpsMode);saveGameProgress();applyFpsSettings()};
  $('fps60').onclick=()=>{fpsMode='60';storageSet('nitroFpsMode',fpsMode);saveGameProgress();applyFpsSettings()};
  $('fps120').onclick=()=>{fpsMode='120';storageSet('nitroFpsMode',fpsMode);saveGameProgress();applyFpsSettings()};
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
// NEAR-MISS OVERTAKE COMBO DETECTION & CAR-TO-CAR COLLISION PHYSICS
// =========================================================================
function resolveCarCollisions(dt){
  const halfW=1.06;
  const halfL=2.28;
  const maxLat=ROAD_WIDTH*.455;
  if(nearMissTimer>0){
    nearMissTimer-=dt;
    if(nearMissTimer<=0)nearMissCombo=0;
  }
  if(comboBannerTimer>0){
    comboBannerTimer-=dt;
    if(comboBannerTimer<=0)$('comboBanner').style.display='none';
  }
  for(let i=0;i<ai.length;i++){
    const a=ai[i];
    if(a.nearMissCooldown>0)a.nearMissCooldown-=dt;
    const dx=lateral-a.x;
    const dz=playerZ-a.z;
    const absDx=Math.abs(dx);
    const absDz=Math.abs(dz);
    const overlapX=(halfW*2)-absDx;
    const overlapZ=(halfL*2)-absDz;
    if(overlapX>0&&overlapZ>0){
      const midX=(lateral+a.x)*.5;
      const midZ=(playerZ+a.z)*.5;
      a.nearMissCooldown=1.5;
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
        a.stunTimer=.34;
        a.speed*=.92;
        latVel=pushDir*Math.max(6.5,playerSideForce*.45);
        playerRoll=-pushDir*.18;
        playerSpin=-pushDir*.12;
        speed=Math.max(30,speed*.95);
        applyCarDamage(3.0);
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
          a.speed=Math.min(a.topSpeed+95,a.speed+relSpd*.55);
          a.pitch=-.09;
          a.spin=(dx>=0?-1:1)*.18;
          a.latVel+=(dx>=0?-1:1)*clamp(relSpd*.18,4,15);
          a.stunTimer=.32;
          speed=Math.max(25,speed-relSpd*.46);
          playerPitch=.07;
          applyCarDamage(clamp(relSpd/14,2.5,6.5));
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
          a.speed=Math.max(30,a.speed-relSpd*.45);
          a.pitch=.08;
          a.stunTimer=.32;
          applyCarDamage(3.0);
          shakeTime=.2;
          shakeIntensity=.3;
          spawnSparks(midX,.65,midZ,14);
          playCrashSound(relSpd/90);
        }
        progress=(-playerZ)/LAP_LENGTH;
        a.progress=(-a.z)/LAP_LENGTH;
      }
    } else if(a.nearMissCooldown<=0&&speed>175&&speed>a.speed+12&&absDz<2.6&&absDx>=2.15&&absDx<3.55){
      a.nearMissCooldown=2.8;
      nearMissCombo++;
      nearMissTimer=4.2;
      const bonus=nearMissCombo*20;
      coins+=bonus;
      raceBonusCoins+=bonus;
      nitro=Math.min(100,nitro+12);
      syncCoinsUI();
      playTone(620+nearMissCombo*65,.12,'triangle',.12,0);
      playTone(880+nearMissCombo*65,.15,'triangle',.12,.06);
      $('comboBanner').textContent='🔥 NEAR MISS x'+nearMissCombo+'! +'+bonus+' 🪙 +12% NITRO';
      $('comboBanner').style.display='block';
      comboBannerTimer=1.8;
    }
  }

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
          a.speed*=.98;
          b.speed*=.98;
        } else {
          const aBehind=dz>=0;
          const sep=overlapZ*.52+.05;
          if(aBehind){
            a.z+=sep;b.z-=sep;
            b.speed+=Math.max(8,(a.speed-b.speed)*.4);
            a.speed*=.94;
            b.pitch=-.06;a.pitch=.06;
          } else {
            b.z+=sep;a.z-=sep;
            a.speed+=Math.max(8,(b.speed-a.speed)*.4);
            b.speed*=.94;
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
  driftActive=(held.drift||keys.KeyX)&&Math.abs(steer)>0&&speed>85;

  if(prevBoostActive&&!boost&&speed>140){
    exhaustPopTimer=.18;
    playShiftWhoosh();
  }
  prevBoostActive=boost;
  if(exhaustPopTimer>0)exhaustPopTimer-=dt;

  let drafting=false;
  for(let i=0;i<ai.length;i++){
    const dz=playerZ-ai[i].z;
    if(dz>5.5&&dz<25&&Math.abs(lateral-ai[i].x)<1.85){
      drafting=true;
      break;
    }
  }
  updateWindLines(dt,(drafting||boost)&&speed>150);

  let accelerating=go||boost;
  let maxSpd=st.effectiveMax+Math.min(35,level*.65)+(drafting?24:0);
  if(boost)nitro=Math.max(0,nitro-23*dt);
  else nitro=Math.min(100,nitro+(drafting?14.0:10)*dt);

  if(accelerating){
    speed=Math.min(boost?maxSpd+104:maxSpd,speed+(boost?st.effectiveAcc*1.92:st.effectiveAcc)*dt);
  }else{
    speed=Math.max(0,speed-26*dt);
  }
  if(brake)speed=Math.max(0,speed-245*dt);

  const tyreGripFactor=1+(up.tyres-1)*0.07;
  let steerTarget=steer*(16.2+speed*.032)*(st.effectiveHandling/1.85)*tyreGripFactor*(driftActive?1.22:1);
  latVel=lerp(latVel,steerTarget,Math.min(1,dt*(driftActive?7.2:12+(up.tyres-1)*1.4)));
  if(!steer)latVel=lerp(latVel,0,Math.min(1,dt*(driftActive?2.6:4.5+(up.tyres-1)*.5)));
  if(driftActive){
    speed=Math.max(0,speed-7.5*dt);
    driftCharge=Math.min(100,driftCharge+Math.min(18,speed*.055)*dt);
  }else{
    driftCharge=Math.max(0,driftCharge-10*dt);
  }
  $('driftFill').style.width=driftCharge+'%';
  $('driftBtn').classList.toggle('active',driftActive);
  if(driftCharge>=100){
    driftCharge=0;
    nitro=Math.min(100,nitro+18);
    playTone(720,.12,'triangle',.13);
    msg('DRIFT CHARGE FULL · +18% NITRO!');
  }
  const maxLat=ROAD_WIDTH*.455;
  lateral=clamp(lateral+latVel*dt,-maxLat,maxLat);
  if(Math.abs(lateral)>ROAD_WIDTH*.425){
    const curbPenalty=Math.max(35,90-(up.tyres-1)*10);
    speed=Math.max(0,speed-curbPenalty*dt);
    applyCarDamage(1.6*dt);
  }

  const targetPitch=brake?.045:(boost?-.038:0);
  playerPitch=lerp(playerPitch,targetPitch,Math.min(1,dt*8));
  playerRoll=lerp(playerRoll,driftActive?-steer*.16:0,Math.min(1,dt*7));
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
  const showFlames=boost||exhaustPopTimer>0;
  player.flames.forEach((fl,idx)=>{
    fl.visible=showFlames;
    if(showFlames)fl.scale.set(1,0.85+Math.sin(performance.now()*.045+idx)*.28,1);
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

// =========================================================================
// INCREASED PER-LEVEL RIVAL AI DIFFICULTY ENGINE (Launch, Nitro & Blocking)
// =========================================================================
function updateAI(dt){
  const maxLat=ROAD_WIDTH*.455;
  const accelRate=5.4+Math.min(2.6,level*.048);
  ai.forEach((a,idx)=>{
    if(a.stunTimer>0)a.stunTimer-=dt;
    let aiDrafting=false;
    const dzToPlayer=a.z-playerZ;
    if(dzToPlayer>5.5&&dzToPlayer<28&&Math.abs(a.x-lateral)<2.2){
      aiDrafting=true;
    } else {
      for(let j=0;j<ai.length;j++){
        if(idx===j)continue;
        const dzOther=a.z-ai[j].z;
        if(dzOther>5.5&&dzOther<25&&Math.abs(a.x-ai[j].x)<2.0){
          aiDrafting=true;
          break;
        }
      }
    }
    if(!a.boosting){
      a.nitro=Math.min(100,a.nitro+(15.5+level*.26+(aiDrafting?8:0))*dt);
      const behindPlayer=dzToPlayer>2;
      const closeBattle=Math.abs(dzToPlayer)<48;
      const triggerChance=(0.45+level*.018+(behindPlayer?.45:0)+(closeBattle?.32:0))*dt;
      if(a.nitro>30&&raceTime>0.55&&Math.random()<triggerChance){
        a.boosting=true;
        a.boostTimer=2.1+Math.min(2.1,level*.042);
      }
    } else {
      a.boostTimer-=dt;
      a.nitro=Math.max(0,a.nitro-18*dt);
      if(a.boostTimer<=0||a.nitro<=0)a.boosting=false;
    }

    const gapBehindPlayer=a.z-playerZ;
    let catchupBonus=0;
    if(gapBehindPlayer>6){
      const skillScale=0.85+(a.skill/8)*0.55;
      catchupBonus=Math.min(62+level*.95,gapBehindPlayer*.55*skillScale);
    }
    const draftBonus=aiDrafting?22:0;
    const boostBonus=a.boosting?(68+Math.min(46,level*.90)):0;
    const targetSpd=(a.topSpeed+catchupBonus+draftBonus+boostBonus)*(1.0+Math.sin(raceTime*1.9+idx)*.018);
    a.speed=lerp(a.speed,targetSpd,Math.min(1,dt*accelRate));
    let mps=a.speed*0.42;
    a.z-=mps*dt;
    a.progress=(-a.z)/LAP_LENGTH;

    a.laneTimer-=dt;
    if(a.laneTimer<=0&&a.stunTimer<=0){
      a.laneTimer=Math.max(0.45,0.95-level*.008)+Math.random()*0.95;
      const blockChance=Math.min(0.84,0.46+level*.008);
      if(a.skill>=2&&Math.abs(a.z-playerZ)<40&&Math.random()<blockChance){
        if(a.z<playerZ&&speed>a.speed+5){
          a.targetX=clamp(lateral+(Math.random()>.5?0.8:-0.8),-maxLat*.88,maxLat*.88);
        } else {
          const side=lateral>0?-3.8:3.8;
          a.targetX=clamp(lateral+side+(Math.random()-.5)*1.8,-maxLat*.88,maxLat*.88);
        }
      } else {
        const candidate=LANES_8[Math.floor(Math.random()*LANES_8.length)];
        if(Math.abs(candidate-lateral)>2.4||Math.abs(a.z-playerZ)>12){
          a.targetX=candidate;
        }
      }
    }

    const steerPull=(a.targetX-a.x)*(6.2+Math.min(2.4,level*.04));
    a.latVel=lerp(a.latVel,a.stunTimer>0?a.latVel*.90:steerPull,Math.min(1,dt*9.5));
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
  const mode=CAM_MODES[camModeIdx];
  const baseFov=mode==='HOOD'?74:(mode==='FAR'?68:66);
  const targetFov=boost?(baseFov+11):(baseFov+speed*.024);
  camera.fov=lerp(camera.fov,targetFov,Math.min(1,dt*6));
  camera.updateProjectionMatrix();

  let sx=0,sy=0;
  if(shakeTime>0){
    shakeTime-=dt;
    sx=(Math.random()-.5)*shakeIntensity;
    sy=(Math.random()-.5)*shakeIntensity;
  }

  let desiredX,desiredY,desiredZ,lookX,lookY,lookZ;
  if(mode==='HOOD'){
    desiredX=lateral+sx*.4;
    desiredY=1.72+sy*.4;
    desiredZ=playerZ-.55;
    lookX=lateral-latVel*.04;
    lookY=1.35;
    lookZ=playerZ-26;
  } else if(mode==='FAR'){
    desiredX=lateral*.65+sx;
    desiredY=7.2+sy;
    desiredZ=playerZ+16.5;
    lookX=lateral*.75;
    lookY=1.2;
    lookZ=playerZ-20;
  } else {
    desiredX=lateral*.74+sx;
    desiredY=4.75+sy;
    desiredZ=playerZ+11.5;
    lookX=lateral*.82;
    lookY=1.25;
    lookZ=playerZ-17;
  }

  camera.position.x=lerp(camera.position.x,desiredX,1-Math.pow(.0001,dt));
  camera.position.y=lerp(camera.position.y,desiredY,Math.min(1,dt*10));
  camera.position.z=desiredZ;
  camera.lookAt(lookX,lookY,lookZ);
}

let lastFrameTime=performance.now();
function animate(now){
  requestAnimationFrame(animate);
  const minInterval=targetFps>=120?0:(1000/targetFps)-1.5;
  const elapsedMs=now-lastFrameTime;
  if(elapsedMs<minInterval)return;
  lastFrameTime=now;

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
      resolveCarCollisions(dt);
      $('position').textContent=rank()+'/10';
      updateGapTelemetry();
    }
    if(messageTime>0){
      messageTime-=dt;
      if(messageTime<=0)$('message').style.display='none';
    }
  }
  updateSparks(dt);
  if(state==='MENU')updateShowroom(dt);
  else if(player)cameraUpdate(dt);
  audioUpdate();
  renderer.render(scene,camera);
}

function resize(){
  camera.aspect=innerWidth/innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth,innerHeight);
  resizeShowroom();
}

document.addEventListener('visibilitychange',()=>{if(document.hidden)saveGameProgress();});
window.addEventListener('pagehide',saveGameProgress);
window.addEventListener('beforeunload',saveGameProgress);
window.addEventListener('blur',saveGameProgress);

build();
setCar(carIndex);
setDifficulty(raceDifficulty);
$('laps'+totalLaps).classList.add('selected');
$('laps'+(totalLaps===3?5:3)).classList.remove('selected');
if(soundOn!==true||musicOn!==true){syncSoundUI();}
updateLevelUI();
saveGameProgress();

// Asynchronous IndexedDB hydration on startup (recovers progress in Android WebView APKs)
idbRead().then(dbProfile=>{
  if(dbProfile&&applyLoadedProfile(dbProfile)){
    setCar(carIndex);
    setDifficulty(raceDifficulty);
    $('laps'+totalLaps).classList.add('selected');
    $('laps'+(totalLaps===3?5:3)).classList.remove('selected');
    updateLevelUI();
    saveGameProgress();
  }
});
})();
</script>
</body>
</html>
