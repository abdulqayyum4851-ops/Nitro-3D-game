<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>NITRO RUSH 3D — Straight Championship</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;user-select:none;-webkit-tap-highlight-color:transparent}
html,body,#game{width:100%;height:100%;overflow:hidden}
body{background:#07111d;color:#fff;font-family:Arial,Helvetica,sans-serif;touch-action:none}
canvas{display:block}
button{color:#fff;background:#071b30e8;border:1px solid #55dfff;border-radius:12px;font-weight:900;cursor:pointer;transition:transform .08s,background .12s}
button:active{transform:scale(.95);background:#00c9e8;color:#00131b}
#game{position:fixed;inset:0}
#hud{position:absolute;top:10px;left:50%;transform:translateX(-50%);width:96%;max-width:740px;display:none;justify-content:space-around;align-items:center;background:linear-gradient(180deg,#081829e6,#05101ce0);border:1px solid #55dfff88;border-radius:16px;padding:9px 10px;z-index:5;backdrop-filter:blur(12px);box-shadow:0 8px 25px #0008}
.stat{text-align:center;min-width:44px}
.val{font-size:clamp(15px,4vw,22px);font-weight:1000}
.lbl{font-size:9px;color:#9deaff;letter-spacing:1.2px;margin-top:2px}
#speed{color:#00e5ff}
#position{color:#ffe477}
#gearHud{color:#43dc85}
#pauseBtn,#soundBtn{padding:9px 11px;font-size:14px}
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
#message{display:none;position:absolute;top:25%;left:50%;transform:translateX(-50%);font-size:22px;font-weight:1000;color:#ffe477;text-shadow:0 2px 15px #000;z-index:8;white-space:nowrap;letter-spacing:1px}
#overlay{position:absolute;inset:0;z-index:10;display:flex;justify-content:flex-start;align-items:center;flex-direction:column;text-align:center;padding:12px 15px 24px;background:radial-gradient(ellipse at center,#17344ddd,#030713f7 78%);overflow-y:auto;overscroll-behavior:contain}
.logo{font-size:clamp(38px,10vw,66px);font-weight:1000;font-style:italic;letter-spacing:-2px;background:linear-gradient(100deg,#00e5ff,#fff,#ffb52e);-webkit-background-clip:text;background-clip:text;color:transparent;margin-top:4px}
.subtitle{font-size:10px;letter-spacing:4.5px;color:#9deaff;margin:4px 0 14px}
.panel{width:min(94vw,470px);padding:16px;background:#08182bef;border:1px solid #55dfff88;border-radius:21px;box-shadow:0 12px 40px #000b;flex:0 0 auto}
.panel h2{font-size:16px;margin:7px;letter-spacing:.8px}
.options{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin:10px 0}
.option{padding:12px 5px;font-size:11px}
.selected{background:#00c9e733;border-color:#00eaff;color:#75f3ff;box-shadow:0 0 14px #00dfff44}
#carColor{height:28px;width:76px;border-radius:9px;margin:auto;border:2px solid #fff}
#carName{font-size:19px;color:#ffe477;font-weight:1000;margin:6px 0 2px}
#carStats{font-size:11px;color:#9deaff;margin-bottom:6px}
.mainBtn{width:100%;padding:14px;margin-top:10px;background:linear-gradient(100deg,#007ea9,#00d0dd);color:#00131c;font-size:15px;border:2px solid #00edff}
.secondary{padding:11px 16px;margin:5px}
.note{font-size:10px;color:#a9c0d0;line-height:1.6;margin-top:10px}
#results{display:none}
.resultBig{font-size:54px;color:#ffe477;font-weight:1000}
#pauseOverlay{display:none;position:absolute;inset:0;background:#020817df;z-index:9;align-items:center;justify-content:center}
#pauseOverlay .panel{max-width:320px}
#levelGrid{display:grid;grid-template-columns:repeat(5,1fr);gap:6px;margin:12px 0;max-height:185px;overflow:auto;padding:3px}
.level{padding:10px 2px;font-size:11px}
.level.locked{opacity:.35;filter:grayscale(1)}
.level.done{border-color:#ffe477;color:#ffe477}
#progressText{font-size:11px;color:#9deaff;margin:6px}
#difficultyBadge{display:inline-block;padding:4px 10px;border-radius:20px;font-size:10px;font-weight:900;letter-spacing:1.2px;background:#ffb52e22;border:1px solid #ffb52e;color:#ffd97d;margin-bottom:4px}
@media(max-width:430px){
  #hud{padding:7px 4px;gap:2px}
  .stat{min-width:35px}
  .lbl{font-size:8px}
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
 <div class="stat"><div class="val" id="position">6/6</div><div class="lbl">POS</div></div>
 <div class="stat"><div class="val" id="gearHud">1</div><div class="lbl">GEAR</div></div>
 <div class="stat"><div class="val" id="timer">00:00</div><div class="lbl">TIME</div></div>
 <div class="stat"><div class="val" id="speed">0</div><div class="lbl">KM/H</div></div>
 <button id="soundBtn">🔊</button><button id="pauseBtn">Ⅱ</button>
</div>
<div id="speedPanel"><strong id="speedLarge">0</strong><span>KM/H</span><div id="nitroTrack"><div id="nitroFill"></div></div><span>NITRO BOOST</span></div>
<div id="raceBottom">
 <div class="group"><button class="control" id="leftBtn">◀<small>LEFT</small></button><button class="control" id="rightBtn">▶<small>RIGHT</small></button></div>
 <div class="group"><button class="control" id="accelerateBtn">▲<small>GO</small></button><button class="control" id="brakeBtn">▼<small>BRAKE</small></button><button class="control" id="nitroBtn">⚡<small>NITRO</small></button></div>
</div>
<div id="countdown">3</div><div id="message"></div>
<div id="pauseOverlay"><div class="panel"><h2>RACE PAUSED</h2><button class="mainBtn" id="resumeBtn">RESUME</button><button class="secondary" id="restartBtn">RESTART LEVEL</button><button class="secondary" id="menuBtn">MAIN MENU</button></div></div>
<div id="overlay">
 <div class="logo">NITRO RUSH</div><div class="subtitle">3D STRAIGHT HIGHWAY CHAMPIONSHIP</div>
 <div class="panel" id="menuPanel">
  <h2>CHOOSE YOUR SUPERCAR</h2>
  <div id="carColor"></div>
  <div id="carName">VIPER GT</div>
  <div id="carStats">TOP SPEED 275 KM/H · AGILE HANDLING</div>
  <div class="options"><button class="option" id="carPrev">◀ PREVIOUS</button><button class="option" id="carNext">NEXT ▶</button></div>
  <h2>CHAMPIONSHIP LEVELS</h2>
  <div id="difficultyBadge">LEVEL 1 · CLUB CHALLENGER</div>
  <div id="progressText">LEVEL 1 UNLOCKED · 50 LEVELS</div>
  <div id="levelGrid"></div>
  <div class="options"><button class="option selected" id="laps3">3 LAPS</button><button class="option" id="laps5">5 LAPS</button></div>
  <button class="mainBtn" id="startBtn">START LEVEL 1 ▶</button>
  <p class="note">Rivals use Nitro & get faster every level! Bump rivals to knock them off line.<br>HOLD GO · HOLD NITRO WITH GO · LEFT / RIGHT TO STEER</p>
 </div>
 <div class="panel" id="results">
  <h2 id="resultHeading">RACE COMPLETE</h2>
  <div class="resultBig" id="resultPosition">1ST</div>
  <h2 id="resultText">YOU WIN!</h2>
  <p class="note" id="resultTime"></p>
  <button class="mainBtn" id="nextBtn">NEXT LEVEL ▶</button>
  <button class="secondary" id="againBtn">RACE AGAIN</button>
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

let speed=0,nitro=100,raceTime=0,progress=0,lap=1,playerZ=0,lateral=0,latVel=0;
let playerPitch=0,playerRoll=0,playerSpin=0,shakeTime=0,shakeIntensity=0,lastCrashSound=0;
let countdown=3,lastCountInt=4,messageTime=0,finished=false,selectedLevel=1;
let held={left:false,right:false,accelerate:false,brake:false,nitro:false},keys={};

// Straight-line track parameters
const ROAD_WIDTH=22;
const LAP_LENGTH=1200;
const CHUNK_LEN=48;
const NUM_CHUNKS=26;
let chunks=[],gantries=[],skyDome=null,distantMountains=[];

// Spark particle pool for car-to-car impacts
let sparks=[];

const cars=[
  {name:'VIPER GT',color:0xe92748,max:275,acc:158,handling:2.1,label:'TOP SPEED 275 KM/H · AGILE HANDLING'},
  {name:'PHANTOM X',color:0x11b8f0,max:295,acc:152,handling:2.0,label:'TOP SPEED 295 KM/H · AERO BALANCE'},
  {name:'APEX RS',color:0xffb52e,max:318,acc:158,handling:1.95,label:'TOP SPEED 318 KM/H · HIGH VELOCITY'},
  {name:'NIGHTFALL',color:0x9b5cff,max:305,acc:175,handling:2.2,label:'TOP SPEED 305 KM/H · RAPID LAUNCH'},
  {name:'VOLT R',color:0x43dc85,max:332,acc:168,handling:2.08,label:'TOP SPEED 332 KM/H · HYPER DRAG'}
];
const aiColors=[0x16c8ff,0xffb52e,0x9c5cff,0x43dc85,0xf4f7fa];

function mat(c,r=.7,m=0){return new THREE.MeshStandardMaterial({color:c,roughness:r,metalness:m})}
function mesh(parent,g,m,x=0,y=0,z=0){let o=new THREE.Mesh(g,m);o.position.set(x,y,z);parent.add(o);return o}

function getDifficultyInfo(lvl){
  if(lvl<=5)return {tier:'CLUB CHALLENGER',mult:1.0};
  if(lvl<=14)return {tier:'PRO STREET',mult:1.06};
  if(lvl<=25)return {tier:'SUPER GT',mult:1.12};
  if(lvl<=38)return {tier:'MASTER ELITE',mult:1.18};
  return {tier:'HYPER LEGEND',mult:1.24};
}

function makeAsphaltTexture(){
  const c=document.createElement('canvas');c.width=512;c.height=512;
  const ctx=c.getContext('2d');
  ctx.fillStyle='#242a32';ctx.fillRect(0,0,512,512);
  for(let i=0;i<14000;i++){
    const v=28+Math.floor(Math.random()*28);
    ctx.fillStyle='rgb('+v+','+(v+3)+','+(v+8)+')';
    ctx.fillRect(Math.random()*512,Math.random()*512,2,2);
  }
  [85,200,312,427].forEach(lx=>{
    const grad=ctx.createLinearGradient(lx-28,0,lx+28,0);
    grad.addColorStop(0,'rgba(10,13,18,0)');
    grad.addColorStop(0.5,'rgba(10,13,18,0.28)');
    grad.addColorStop(1,'rgba(10,13,18,0)');
    ctx.fillStyle=grad;ctx.fillRect(lx-28,0,56,512);
  });
  ctx.fillStyle='#eef4f8';
  ctx.fillRect(14,0,7,512);
  ctx.fillRect(491,0,7,512);
  ctx.fillStyle='#f5b82e';
  ctx.fillRect(251,0,3,512);
  ctx.fillRect(258,0,3,512);
  ctx.fillStyle='rgba(235,245,255,0.72)';
  for(let y=24;y<512;y+=128){
    ctx.fillRect(134,y,5,64);
    ctx.fillRect(373,y,5,64);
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
  tex.wrapS=THREE.RepeatWrapping;tex.repeat.set(4,1);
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

  // Twin Nitro Exhaust Flames for both Player and AI cars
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
      let tire=mesh(w,new THREE.CylinderGeometry(.41,.41,.30,24),rubber);tire.rotation.z=PI/2;
      let rim=mesh(w,new THREE.CylinderGeometry(.26,.26,.315,18),chrome);rim.rotation.z=PI/2;
      let hub=mesh(w,new THREE.CylinderGeometry(.09,.09,.33,12),mat(color,.3,.7));hub.rotation.z=PI/2;
      g.add(w);wheels.push(w);
    }
  }
  return {group:g,wheels,tailLights,flames};
}

function initSparks(){
  sparks=[];
  const sparkGeo=new THREE.BoxGeometry(.14,.14,.28);
  for(let i=0;i<45;i++){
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
  for(let i=0;i<28;i++){
    const ang=(i/28)*TWO;
    const dist=360+(i%4)*25;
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
    for(let lx=-6;lx<=6;lx+=3){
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
let soundOn=true,currentGear=1;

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
    // Low body thud
    const o=audio.createOscillator();
    const og=audio.createGain();
    o.type='triangle';
    o.frequency.setValueAtTime(115*vol+45,t);
    o.frequency.exponentialRampToValueAtTime(32,t+.18);
    og.gain.setValueAtTime(.28*vol,t);
    og.gain.exponentialRampToValueAtTime(.001,t+.19);
    o.connect(og);og.connect(masterGain);
    o.start(t);o.stop(t+.2);

    // Metallic scrape crunch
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
  const thresholds=[0,65,122,178,232,288,460];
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
  tireGain.gain.setTargetAtTime(state==='RACING'&&Math.abs(latVel)>8.5?Math.min(.045,Math.abs(latVel)/260):0,now,.06);

  turboOsc.frequency.setTargetAtTime(boost?360+speed*.85:180,now,.06);
  turboGain.gain.setTargetAtTime(boost?.032:0,now,.07);
}

function toggleSound(){
  soundOn=!soundOn;
  $('soundBtn').textContent=soundOn?'🔊':'🔇';
  if(soundOn){initAudio();playTone(660,.1,'sine',.08);}
  else if(engineGain)engineGain.gain.setTargetAtTime(0,audio.currentTime,.05);
}

// =========================================================================
// SCENE SETUP, STRAIGHT-LINE RACE LOGIC & COLLISION PHYSICS
// =========================================================================
function build(){
  scene=new THREE.Scene();
  scene.background=new THREE.Color(0x8ec4e6);
  scene.fog=new THREE.FogExp2(0x9bcbe8,.0021);

  camera=new THREE.PerspectiveCamera(66,innerWidth/innerHeight,.1,520);
  renderer=new THREE.WebGLRenderer({antialias:true,powerPreference:'high-performance'});
  renderer.setSize(innerWidth,innerHeight);
  renderer.setPixelRatio(Math.min(devicePixelRatio,1.6));
  renderer.shadowMap.enabled=true;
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
  sunLight.castShadow=true;
  sunLight.shadow.mapSize.set(1536,1536);
  sunLight.shadow.camera.left=-90;
  sunLight.shadow.camera.right=90;
  sunLight.shadow.camera.top=90;
  sunLight.shadow.camera.bottom=-90;
  scene.add(sunLight);
  scene.add(sunLight.target);
  scene.add(new THREE.DirectionalLight(0x88c2ff,.45));

  buildProEnvironment();
  initSparks();
  player=makeCar(cars[0].color,true);
  scene.add(player.group);
  recycleRoadChunks();

  bind();
  window.addEventListener('resize',resize);
  animate();
}

function setCar(i){
  carIndex=(i+cars.length)%cars.length;
  $('carName').textContent=cars[carIndex].name;
  $('carStats').textContent=cars[carIndex].label;
  let c='#'+cars[carIndex].color.toString(16).padStart(6,'0');
  $('carColor').style.background=c;
  $('carColor').style.boxShadow='0 0 20px '+c;
}
$('carPrev').onclick=()=>setCar(carIndex-1);
$('carNext').onclick=()=>setCar(carIndex+1);

function renderLevels(){
  let grid=$('levelGrid');grid.innerHTML='';
  for(let i=1;i<=50;i++){
    let b=document.createElement('button');
    b.className='level'+(i>maxUnlocked?' locked':'')+(completed.includes(i)?' done':'');
    b.textContent=i>maxUnlocked?'🔒 '+i:i+(completed.includes(i)?' ✓':'');
    b.disabled=i>maxUnlocked;
    b.onclick=()=>{selectedLevel=i;updateLevelUI()};
    grid.appendChild(b);
  }
  const diff=getDifficultyInfo(selectedLevel);
  $('difficultyBadge').textContent='LEVEL '+selectedLevel+' · '+diff.tier;
  $('progressText').textContent='LEVEL '+maxUnlocked+' UNLOCKED · '+completed.length+'/50 COMPLETED';
}

function updateLevelUI(){
  renderLevels();
  $('startBtn').textContent='START LEVEL '+selectedLevel+' ▶';
}

$('laps3').onclick=()=>{totalLaps=3;$('laps3').classList.add('selected');$('laps5').classList.remove('selected')};
$('laps5').onclick=()=>{totalLaps=5;$('laps5').classList.add('selected');$('laps3').classList.remove('selected')};

// Progressive competitive AI speed scaling from Level 1 to Level 50
function levelAI(i){
  // i=0..4 (rank 4 is fastest rival ace, rank 0 is midfield)
  const base=256+level*1.95; // Level 1: ~258-276 km/h, Level 25: ~305-325 km/h, Level 50: ~354-374 km/h
  return base+i*4.4+Math.random()*5;
}

function resetCars(){
  if(player)scene.remove(player.group);
  ai.forEach(a=>scene.remove(a.car.group));
  ai=[];

  player=makeCar(cars[carIndex].color,true);
  scene.add(player.group);

  playerZ=0;progress=0;lateral=0;latVel=0;currentGear=1;
  playerPitch=0;playerRoll=0;playerSpin=0;shakeTime=0;
  player.group.position.set(0,0,0);
  player.group.rotation.set(0,0,0);

  const gridLanes=[-7.2,-3.6,3.6,7.2,-5.4];
  for(let i=0;i<5;i++){
    let car=makeCar(aiColors[i],false);
    scene.add(car.group);
    let startZ=-(8+i*5.5);
    let laneX=gridLanes[i];
    car.group.position.set(laneX,0,startZ);
    ai.push({
      car,
      z:startZ,
      x:laneX,
      targetX:laneX,
      latVel:0,
      roll:0,
      pitch:0,
      spin:0,
      stunTimer:0,
      nitro:40+i*12,
      boosting:false,
      boostTimer:0,
      laneTimer:1.4+Math.random()*2.0,
      progress:-startZ/LAP_LENGTH,
      speed:0,
      topSpeed:levelAI(i),
      skill:i // 4 = top rival ace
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
  level=selectedLevel;
  resetCars();
  speed=0;nitro=100;lap=1;raceTime=0;finished=false;
  state='COUNTDOWN';countdown=3;lastCountInt=4;
  held={left:false,right:false,accelerate:false,brake:false,nitro:false};

  $('overlay').style.display='none';
  $('hud').style.display='flex';
  $('raceBottom').style.display='flex';
  $('speedPanel').style.display='block';
  $('countdown').style.display='block';
  $('message').style.display='none';
  $('lap').textContent='1/'+totalLaps;
  $('position').textContent='6/6';
  $('gearHud').textContent='1';
  $('timer').textContent='00:00';
  $('nitroFill').style.width='100%';
  $('pauseOverlay').style.display='none';
}

$('startBtn').onclick=startRace;
$('againBtn').onclick=startRace;

function menu(){
  state='MENU';
  $('overlay').style.display='flex';
  $('menuPanel').style.display='block';
  $('results').style.display='none';
  $('hud').style.display='none';
  $('raceBottom').style.display='none';
  $('speedPanel').style.display='none';
  $('pauseOverlay').style.display='none';
  $('countdown').style.display='none';
  updateLevelUI();
}
$('menuBtn').onclick=menu;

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
  if(win){
    playWinFanfare();
    if(!completed.includes(level))completed.push(level);
    maxUnlocked=Math.max(maxUnlocked,Math.min(50,level+1));
    localStorage.setItem('nitroCompleted',JSON.stringify(completed));
    localStorage.setItem('nitroMaxLevel',String(maxUnlocked));
  }
  let suffix=r===1?'ST':r===2?'ND':r===3?'RD':'TH';
  $('resultHeading').textContent=win?'LEVEL CLEARED':'RACE COMPLETE';
  $('resultPosition').textContent=r+suffix;
  $('resultText').textContent=win?'YOU WIN! NEXT LEVEL UNLOCKED':'RIVALS BEAT YOU! TRY AGAIN';
  $('resultTime').textContent='LEVEL '+level+' · TIME '+timeFmt(raceTime)+' · '+totalLaps+' LAPS';
  $('nextBtn').style.display=win&&level<50?'block':'none';
  $('nextBtn').textContent=level===49?'UNLOCK FINAL LEVEL ▶':'NEXT LEVEL ▶';
  $('overlay').style.display='flex';
  $('menuPanel').style.display='none';
  $('results').style.display='block';
  $('hud').style.display='none';
  $('raceBottom').style.display='none';
  $('speedPanel').style.display='none';
  updateLevelUI();
}

$('nextBtn').onclick=()=>{
  selectedLevel=Math.min(50,level+1);
  $('results').style.display='none';
  $('menuPanel').style.display='block';
  updateLevelUI();
  startRace();
};

function msg(t){
  $('message').textContent=t;
  $('message').style.display='block';
  messageTime=1.4;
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

// =========================================================================
// CAR-TO-CAR COLLISION PHYSICS (Player <-> AI and AI <-> AI)
// =========================================================================
function resolveCarCollisions(){
  const halfW=1.06; // Half car width (total hitbox width ~2.12m)
  const halfL=2.28; // Half car length (total hitbox length ~4.56m)
  const maxLat=ROAD_WIDTH*.43;

  // 1. Player <-> AI Collisions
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
        // SIDE-SWIPE / LATERAL COLLISION
        const pushDir=dx>=0?1:-1; // +1 means player is to the right of AI
        const sep=overlapX*.52+.05;
        lateral=clamp(lateral+pushDir*sep,-maxLat,maxLat);
        a.x=clamp(a.x-pushDir*sep,-maxLat,maxLat);
        a.targetX=a.x;

        // Transfer lateral knockback impulse
        const playerSideForce=Math.abs(latVel);
        const knockForce=14+playerSideForce*.85+(speed>260?4:0);
        a.latVel-=pushDir*knockForce;
        a.roll=pushDir*.26;
        a.spin=pushDir*.22;
        a.stunTimer=.55;
        a.speed*=.91; // AI loses speed & momentum when slammed

        // Recoil on player car
        latVel=pushDir*Math.max(6.5,playerSideForce*.45);
        playerRoll=-pushDir*.18;
        playerSpin=-pushDir*.12;
        speed=Math.max(30,speed*.95);

        shakeTime=.18;
        shakeIntensity=clamp(knockForce/45,.15,.45);
        spawnSparks(midX,.65,midZ,14);
        playCrashSound(knockForce/28);
      } else {
        // FRONT-TO-REAR / REAR-END COLLISION
        const playerBehind=dz>=0; // Player has larger Z (behind AI in -Z travel)
        const sep=overlapZ*.54+.08;

        if(playerBehind){
          // Player slams into the back of AI car -> AI shoots forward & wobbles!
          playerZ+=sep;
          a.z-=sep;
          const relSpd=Math.max(15,speed-a.speed);
          a.speed=Math.min(a.topSpeed+95,a.speed+relSpd*.52);
          a.pitch=-.09; // Nose dives / rear kicks up from impact
          a.spin=(dx>=0?-1:1)*.18;
          a.latVel+=(dx>=0?-1:1)*clamp(relSpd*.18,4,15);
          a.stunTimer=.5;

          // Player loses speed from rear-ending
          speed=Math.max(25,speed-relSpd*.44);
          playerPitch=.07;

          shakeTime=.24;
          shakeIntensity=clamp(relSpd/120,.2,.55);
          spawnSparks(midX,.65,midZ,18);
          playCrashSound(relSpd/85);
        } else {
          // AI rear-ends Player -> Player gets boosted forward, AI loses speed!
          playerZ-=sep;
          a.z+=sep;
          const relSpd=Math.max(15,a.speed-speed);
          speed+=relSpd*.42;
          playerPitch=-.08;
          latVel+=(dx>=0?1:-1)*4.5;

          a.speed=Math.max(30,a.speed-relSpd*.5);
          a.pitch=.08;
          a.stunTimer=.45;

          shakeTime=.2;
          shakeIntensity=.3;
          spawnSparks(midX,.65,midZ,15);
          playCrashSound(relSpd/90);
        }
        progress=(-playerZ)/LAP_LENGTH;
        a.progress=(-a.z)/LAP_LENGTH;
      }
    }
  }

  // 2. AI <-> AI Collisions (Rivals bump each other too!)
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
          a.speed*=.96;
          b.speed*=.96;
        } else {
          const aBehind=dz>=0;
          const sep=overlapZ*.52+.05;
          if(aBehind){
            a.z+=sep;b.z-=sep;
            b.speed+=Math.max(8,(a.speed-b.speed)*.4);
            a.speed*=.9;
            b.pitch=-.06;a.pitch=.06;
          } else {
            b.z+=sep;a.z-=sep;
            a.speed+=Math.max(8,(b.speed-a.speed)*.4);
            b.speed*=.9;
            a.pitch=-.06;b.pitch=.06;
          }
        }
        spawnSparks((a.x+b.x)*.5,.6,(a.z+b.z)*.5,8);
      }
    }
  }
}

function updatePlayer(dt){
  let cfg=cars[carIndex];
  let left=held.left||keys.ArrowLeft||keys.KeyA;
  let right=held.right||keys.ArrowRight||keys.KeyD;
  let go=held.accelerate||keys.ArrowUp||keys.KeyW;
  let brake=held.brake||keys.ArrowDown||keys.KeyS;
  let steer=(right?1:0)-(left?1:0);
  let boost=(held.nitro||keys.Space||keys.ShiftLeft)&&nitro>0;

  let accelerating=go||boost;
  let maxSpd=cfg.max+Math.min(38,level*.68);

  if(boost)nitro=Math.max(0,nitro-25*dt);
  else nitro=Math.min(100,nitro+9.2*dt);

  if(accelerating){
    speed=Math.min(boost?maxSpd+102:maxSpd,speed+(boost?cfg.acc*1.9:cfg.acc)*dt);
  }else{
    speed=Math.max(0,speed-26*dt);
  }
  if(brake)speed=Math.max(0,speed-245*dt);

  let steerTarget=steer*(14.8+speed*.03)*cfg.handling/1.85;
  latVel=lerp(latVel,steerTarget,Math.min(1,dt*12));
  if(!steer)latVel=lerp(latVel,0,Math.min(1,dt*4.5));

  const maxLat=ROAD_WIDTH*.43;
  lateral=clamp(lateral+latVel*dt,-maxLat,maxLat);
  if(Math.abs(lateral)>ROAD_WIDTH*.39)speed=Math.max(0,speed-85*dt);

  // Dampen impact suspension angles smoothly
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
  const lanes=[-7.6,-3.8,0,3.8,7.6];
  const maxLat=ROAD_WIDTH*.43;
  const accelRate=2.15+Math.min(1.1,level*.022); // Stronger launch acceleration as level increases

  ai.forEach((a,idx)=>{
    if(a.stunTimer>0)a.stunTimer-=dt;

    // AI Nitro Boost logic (more frequent & stronger at higher levels!)
    if(!a.boosting){
      a.nitro=Math.min(100,a.nitro+(6+level*.14)*dt);
      const behindPlayer=(a.z-playerZ)>8;
      const triggerChance=(0.12+level*.012+(behindPlayer?.25:0))*dt;
      if(a.nitro>55&&raceTime>2.2&&Math.random()<triggerChance){
        a.boosting=true;
        a.boostTimer=1.2+Math.min(1.6,level*.03);
      }
    } else {
      a.boostTimer-=dt;
      a.nitro=Math.max(0,a.nitro-32*dt);
      if(a.boostTimer<=0||a.nitro<=0)a.boosting=false;
    }

    // Competitive Catch-up / Slipstream Tension when player pulls far ahead
    const gapBehindPlayer=a.z-playerZ; // positive if AI is behind player
    let catchupBonus=0;
    if(gapBehindPlayer>25&&a.skill>=2){
      catchupBonus=Math.min(38+level*.65,gapBehindPlayer*.35);
    }

    const boostBonus=a.boosting?(42+Math.min(35,level*.7)):0;
    const targetSpd=(a.topSpeed+catchupBonus+boostBonus)*(0.97+Math.sin(raceTime*1.4+idx)*.03);
    a.speed=lerp(a.speed,targetSpd,Math.min(1,dt*accelRate));

    let mps=a.speed*0.42;
    a.z-=mps*dt;
    a.progress=(-a.z)/LAP_LENGTH;

    // Smart AI Lane Selection: Overtakes or defends cleanly when not stunned
    a.laneTimer-=dt;
    if(a.laneTimer<=0&&a.stunTimer<=0){
      a.laneTimer=1.6+Math.random()*2.2;
      // Top rivals at higher levels sometimes shift to block or draft!
      if(level>=8&&a.skill>=3&&Math.abs(a.z-playerZ)<26&&Math.random()<.42){
        a.targetX=clamp(lateral+(Math.random()>.5?2.4:-2.4),-maxLat*.85,maxLat*.85);
      } else {
        const candidate=lanes[Math.floor(Math.random()*lanes.length)];
        if(Math.abs(candidate-lateral)>2.4||Math.abs(a.z-playerZ)>16){
          a.targetX=candidate;
        }
      }
    }

    // Apply lateral steering + collision knockback velocity
    const steerPull=(a.targetX-a.x)*3.4;
    a.latVel=lerp(a.latVel,a.stunTimer>0?a.latVel*.92:steerPull,Math.min(1,dt*6));
    a.x=clamp(a.x+a.latVel*dt,-maxLat,maxLat);
    if(Math.abs(a.x)>=maxLat*.98)a.latVel*=-.5; // Bounce off outer kerb barrier

    // Dampen impact tilt & spin
    a.roll=lerp(a.roll,0,Math.min(1,dt*6));
    a.pitch=lerp(a.pitch,0,Math.min(1,dt*7));
    a.spin=lerp(a.spin,0,Math.min(1,dt*6));

    a.car.group.position.set(a.x,0,a.z);
    a.car.group.rotation.x=a.pitch;
    a.car.group.rotation.y=-a.latVel*.022+a.spin;
    a.car.group.rotation.z=-a.latVel*.012+a.roll;
    a.car.wheels.forEach(w=>w.rotation.x-=mps*dt*2.4);

    // Show AI Nitro exhaust flames when boosting!
    a.car.flames.forEach((fl,fIdx)=>{
      fl.visible=a.boosting;
      if(a.boosting)fl.scale.set(1,0.8+Math.sin(performance.now()*.045+fIdx)*.25,1);
    });
  });
}

function cameraUpdate(dt){
  const boost=(held.nitro||keys.Space||keys.ShiftLeft)&&nitro>0&&state==='RACING';
  const targetFov=boost?76:(65+speed*.025);
  camera.fov=lerp(camera.fov,targetFov,Math.min(1,dt*6));
  camera.updateProjectionMatrix();

  let sx=0,sy=0;
  if(shakeTime>0){
    shakeTime-=dt;
    sx=(Math.random()-.5)*shakeIntensity;
    sy=(Math.random()-.5)*shakeIntensity;
  }

  const desiredX=lateral*.72+sx;
  const desiredY=4.45+sy;
  const desiredZ=playerZ+10.8;

  camera.position.x=lerp(camera.position.x,desiredX,1-Math.pow(.0001,dt));
  camera.position.y=desiredY;
  camera.position.z=desiredZ;
  camera.lookAt(lateral*.82,1.25,playerZ-16);
}

function animate(){
  requestAnimationFrame(animate);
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
      $('position').textContent=rank()+'/6';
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
