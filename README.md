<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>NITRO RUSH 3D — Realistic Circuit</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;user-select:none}
html,body,#game{width:100%;height:100%;overflow:hidden}
body{background:#07111d;color:#fff;font-family:Arial,sans-serif;touch-action:none}
canvas{display:block}
button{color:#fff;background:#071b30e8;border:1px solid #55dfff;border-radius:12px;font-weight:900;cursor:pointer}
button:active{transform:scale(.94);background:#00c9e8;color:#00131b}
#game{position:fixed;inset:0}
#hud{position:absolute;top:10px;left:50%;transform:translateX(-50%);width:96%;max-width:650px;display:none;justify-content:space-around;align-items:center;background:#07121ddd;border:1px solid #55dfff88;border-radius:15px;padding:9px;z-index:5;backdrop-filter:blur(12px)}
.stat{text-align:center;min-width:44px}.val{font-size:clamp(15px,4vw,23px);font-weight:1000}.lbl{font-size:9px;color:#9deaff;letter-spacing:1px;margin-top:3px}
#speed{color:#00e5ff}#position{color:#ffe477}#pauseBtn{padding:10px 13px}
#raceBottom{position:absolute;bottom:15px;left:0;right:0;display:none;justify-content:space-between;padding:0 13px;align-items:end;z-index:5;pointer-events:none}
.group{display:flex;gap:9px;pointer-events:auto}
.control{width:69px;height:70px;font-size:23px;border-radius:18px;background:linear-gradient(145deg,#24445fdd,#061323ee);box-shadow:0 5px 20px #0009;touch-action:none}
.control small{display:block;font-size:9px;color:#9deaff}
#nitroBtn{height:80px;width:78px;border-color:#ffb52e;color:#ffd46c}#brakeBtn{border-color:#ff526a;color:#ff8495}
#speedPanel{display:none;position:absolute;right:15px;bottom:110px;text-align:right;text-shadow:0 2px 8px #000;pointer-events:none}
#speedPanel strong{font-size:36px;color:#00e5ff}#speedPanel span{display:block;font-size:10px;letter-spacing:2px;color:#d2f2ff}
#nitroTrack{height:7px;width:120px;background:#182b3d;border-radius:10px;overflow:hidden;margin-top:6px}#nitroFill{height:100%;width:100%;background:linear-gradient(90deg,#00aaff,#b5ffff)}
#countdown{display:none;position:absolute;top:40%;left:50%;transform:translate(-50%,-50%);font-size:100px;font-weight:1000;text-shadow:0 0 30px #00eaff;z-index:8}
#message{display:none;position:absolute;top:27%;left:50%;transform:translateX(-50%);font-size:27px;font-weight:1000;color:#ffe477;text-shadow:0 2px 15px #000;z-index:8;white-space:nowrap}
#overlay{position:absolute;inset:0;z-index:10;display:flex;justify-content:center;align-items:center;flex-direction:column;text-align:center;padding:15px;background:radial-gradient(ellipse at center,#17344ddd,#030713f7 78%)}
.logo{font-size:clamp(38px,10vw,68px);font-weight:1000;font-style:italic;letter-spacing:-3px;background:linear-gradient(100deg,#00e5ff,#fff,#ffb52e);background-clip:text;color:transparent}
.subtitle{font-size:10px;letter-spacing:5px;color:#9deaff;margin:5px 0 18px}
.panel{width:min(93vw,420px);padding:17px;background:#08182bef;border:1px solid #55dfff88;border-radius:21px;box-shadow:0 12px 40px #000b}
.panel h2{font-size:17px;margin:8px}.options{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin:10px 0}
.option{padding:12px 5px;font-size:11px}.selected{background:#00c9e733;border-color:#00eaff;color:#75f3ff;box-shadow:0 0 14px #00dfff44}
#carColor{height:30px;width:75px;border-radius:9px;margin:auto;border:2px solid white}
#carName{font-size:19px;color:#ffe477;font-weight:1000;margin:8px}
.mainBtn{width:100%;padding:15px;margin-top:12px;background:linear-gradient(100deg,#007ea9,#00d0dd);color:#00131c;font-size:15px;border:2px solid #00edff}
.secondary{padding:12px;margin:5px}.note{font-size:10px;color:#a9c0d0;line-height:1.6;margin-top:12px}
#results{display:none}.resultBig{font-size:53px;color:#ffe477;font-weight:1000}
#pauseOverlay{display:none;position:absolute;inset:0;background:#020817df;z-index:9;align-items:center;justify-content:center}
#pauseOverlay .panel{max-width:320px}
@media(max-width:390px){#hud{padding:7px 3px;gap:2px}.stat{min-width:35px}.lbl{font-size:8px}.control{width:61px;height:65px}#nitroBtn{width:70px;height:75px}#raceBottom{padding:0 7px}}

/* COMPLETE MOBILE / APK MENU LAYOUT FIX */
#overlay {
  overflow-x: hidden !important;
  overflow-y: auto !important;
  -webkit-overflow-scrolling: touch;
  overscroll-behavior-y: contain;
  touch-action: pan-y;
  justify-content: flex-start !important;
  align-items: center !important;
  padding-top: max(12px, env(safe-area-inset-top));
  padding-bottom: max(24px, env(safe-area-inset-bottom));
}
#overlay > .logo {
  flex: 0 0 auto;
  margin-top: 4px;
}
#overlay > .subtitle {
  flex: 0 0 auto;
}
#menuPanel, #results {
  flex: 0 0 auto;
  margin-top: 0;
  margin-bottom: 12px;
}
#startBtn {
  display: block !important;
  visibility: visible !important;
  opacity: 1 !important;
  min-height: 48px;
  position: relative;
  z-index: 20;
  touch-action: manipulation;
}
#overlay button {
  flex-shrink: 0;
  touch-action: manipulation;
}
@media (max-height: 700px) and (orientation: landscape) {
  #overlay { padding-top: 8px; padding-bottom: 18px; }
  .logo { font-size: 34px; letter-spacing: -2px; }
  .subtitle { margin: 2px 0 8px; letter-spacing: 3px; }
  .panel { padding: 10px; width: min(93vw, 560px); }
  .panel h2 { font-size: 14px; margin: 5px; }
  .options { gap: 6px; margin: 6px 0; }
  .option { padding: 9px 5px; }
  #carColor { height: 24px; }
  #carName { margin: 5px; font-size: 17px; }
  .mainBtn { padding: 12px; margin-top: 7px; }
  .note { margin-top: 7px; font-size: 9px; }
}

</style>
</head>
<body>
<div id="game"></div>
<div id="hud">
 <div class="stat"><div class="val" id="lap">1/3</div><div class="lbl">LAP</div></div>
 <div class="stat"><div class="val" id="position">1/6</div><div class="lbl">POSITION</div></div>
 <div class="stat"><div class="val" id="timer">00:00</div><div class="lbl">TIME</div></div>
 <div class="stat"><div class="val" id="speed">0</div><div class="lbl">KM/H</div></div>
 <button id="pauseBtn">Ⅱ</button>
</div>
<div id="speedPanel"><strong id="speedLarge">0</strong><span>KM/H</span><div id="nitroTrack"><div id="nitroFill"></div></div><span>NITRO</span></div>
<div id="raceBottom">
 <div class="group"><button class="control" id="leftBtn">◀<small>LEFT</small></button><button class="control" id="rightBtn">▶<small>RIGHT</small></button></div>
 <div class="group"><button class="control" id="brakeBtn">▼<small>BRAKE</small></button><button class="control" id="nitroBtn">⚡<small>NITRO</small></button></div>
</div>
<div id="countdown">3</div><div id="message"></div>
<div id="pauseOverlay"><div class="panel"><h2>RACE PAUSED</h2><button class="mainBtn" id="resumeBtn">RESUME</button><button class="secondary" id="restartBtn">RESTART</button><button class="secondary" id="quitBtn">MAIN MENU</button></div></div>
<div id="overlay">
 <div class="logo">NITRO RUSH</div><div class="subtitle">REALISTIC 3D CIRCUIT</div>
 <div class="panel" id="menuPanel">
  <h2>CHOOSE YOUR SUPERCAR</h2><div id="carColor"></div><div id="carName">VIPER GT</div>
  <div class="options"><button class="option" id="carPrev">◀ PREVIOUS</button><button class="option" id="carNext">NEXT ▶</button></div>
  <h2>RACE SETTINGS</h2><div class="options"><button class="option selected" id="laps3">3 LAPS</button><button class="option" id="laps5">5 LAPS</button></div>
  <div class="options"><button class="option selected" id="easy">ROOKIE AI</button><button class="option" id="hard">PRO AI</button></div>
  <button class="mainBtn" id="startBtn">START RACE ▶</button>
  <p class="note">6 Drivers · PBR Materials · Real-time Shadows · Nitro Boost<br>WASD / Arrow Keys · Space = Nitro · Landscape recommended</p>
 </div>
 <div class="panel" id="results"><h2>RACE COMPLETE</h2><div class="resultBig" id="resultPosition">1ST</div><h2 id="resultText">YOU WIN!</h2><p class="note" id="resultTime"></p><button class="mainBtn" id="againBtn">RACE AGAIN</button><button class="secondary" id="menuBtn">MAIN MENU</button></div>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
(()=>{
"use strict";
const $=id=>document.getElementById(id), clamp=THREE.MathUtils.clamp, lerp=THREE.MathUtils.lerp;
const PI=Math.PI,TWO=PI*2,RX=42,RZ=29,ROAD=15;
let scene,camera,renderer,clock,player,ai=[],carIndex=0,totalLaps=3,aiLevel=0;
let state="MENU",speed=0,nitro=100,raceTime=0,progress=0,lap=1,angle=0,lateral=0,countdown=3,messageTime=0,finished=false;
let held={left:false,right:false,brake:false,nitro:false},keys={};
const cars=[
{name:"VIPER GT",color:0xe92748,max:260,acc:130,handling:1.8},
{name:"PHANTOM X",color:0x11b8f0,max:275,acc:115,handling:1.65},
{name:"APEX RS",color:0xffb52e,max:295,acc:120,handling:1.55},
{name:"NIGHTFALL",color:0x9b5cff,max:270,acc:145,handling:1.9}
], aiColors=[0x16c8ff,0xffb52e,0x9c5cff,0x43dc85,0xffffff];

function mat(color,roughness=.7,metalness=0){return new THREE.MeshStandardMaterial({color,roughness,metalness});}
function addMesh(parent,geo,material,x=0,y=0,z=0){const m=new THREE.Mesh(geo,material);m.position.set(x,y,z);parent.add(m);return m;}
function init(){
 scene=new THREE.Scene();scene.background=new THREE.Color(0x9bb8d0);scene.fog=new THREE.FogExp2(0x9bb8d0,.0025);
 camera=new THREE.PerspectiveCamera(62,innerWidth/innerHeight,.1,700);
 renderer=new THREE.WebGLRenderer({antialias:true,powerPreference:"high-performance"});
 renderer.setSize(innerWidth,innerHeight);renderer.setPixelRatio(Math.min(devicePixelRatio,1.75));
 renderer.shadowMap.enabled=true;renderer.shadowMap.type=THREE.PCFSoftShadowMap;
 renderer.outputEncoding=THREE.sRGBEncoding;renderer.toneMapping=THREE.ACESFilmicToneMapping;renderer.toneMappingExposure=1.15;
 if(renderer.physicallyCorrectLights!==undefined)renderer.physicallyCorrectLights=true;
 $("game").appendChild(renderer.domElement);clock=new THREE.Clock();
 scene.add(new THREE.HemisphereLight(0xdff3ff,0x34452d,1.35));
 const sun=new THREE.DirectionalLight(0xffedcf,2.8);sun.position.set(-65,100,45);sun.castShadow=true;
 sun.shadow.mapSize.set(2048,2048);sun.shadow.camera.left=-115;sun.shadow.camera.right=115;sun.shadow.camera.top=115;sun.shadow.camera.bottom=-115;sun.shadow.bias=-.00025;sun.shadow.normalBias=.025;scene.add(sun);
 const fill=new THREE.DirectionalLight(0x8abfff,.45);fill.position.set(60,35,-50);scene.add(fill);
 makeEnvironment();makeTrack();player=makeCar(cars[0].color);scene.add(player.group);
 window.addEventListener("resize",resize);bindControls();animate();
}
function makeEnvironment(){
 const ground=addMesh(scene,new THREE.PlaneGeometry(800,800),mat(0x416b3c,1),0,-.35,0);ground.rotation.x=-PI/2;ground.receiveShadow=true;
 // Subtle rolling terrain mounds
 for(let i=0;i<34;i++){const a=i/34*TWO,r=165+Math.random()*45,h=18+Math.random()*30;
  const hill=addMesh(scene,new THREE.ConeGeometry(20+Math.random()*20,h,9),mat(i%2?0x607e65:0x71876b),Math.cos(a)*r,h/2-5,Math.sin(a)*r);hill.rotation.y=Math.random()*PI;}
 // Forest around the circuit, with varied tree shapes
 for(let i=0;i<220;i++){const a=Math.random()*TWO,r=ROAD/2+18+Math.random()*115,x=(RX+r)*Math.cos(a),z=(RZ+r)*Math.sin(a),h=3+Math.random()*5;
  const tree=new THREE.Group();const trunk=addMesh(tree,new THREE.CylinderGeometry(.16,.3,h*.45,8),mat(0x62432d),0,h*.22,0);
  const crown=addMesh(tree,new THREE.ConeGeometry(1.3+Math.random()*1.1,h*.65,8),mat(i%3===0?0x28533a:0x356443),0,h*.68,0);
  crown.castShadow=trunk.castShadow=true;tree.position.set(x,0,z);tree.rotation.y=Math.random()*TWO;scene.add(tree);}
 // Trackside barriers and advertising boards
 for(let i=0;i<48;i++){const a=i/48*TWO;for(const side of [-1,1]){const r=ROAD/2+3.1;
  const barrier=addMesh(scene,new THREE.BoxGeometry(4.2,.85,.55),mat(i%4===0?0xd9e2e8:0x9aa8b4,.55,.25),(RX+r*side)*Math.cos(a),.42,(RZ+r*side)*Math.sin(a));barrier.rotation.y=-a;
  if(i%4===0){const board=addMesh(scene,new THREE.BoxGeometry(3.7,.65,.12),mat(0x087d9e,.4,.25),barrier.position.x,1.12,barrier.position.z);board.rotation.y=-a;}}}
 // Stadium stands and floodlight poles
 for(let i=0;i<8;i++){const a=i/8*TWO,r=RX+ROAD/2+23;const x=r*Math.cos(a),z=(RZ+ROAD/2+23)*Math.sin(a);
  const stand=addMesh(scene,new THREE.BoxGeometry(22,6,8),mat(0x657687,.75,.2),x,3,z);stand.lookAt(0,3,0);
  for(let row=0;row<5;row++){const seats=addMesh(scene,new THREE.BoxGeometry(20,.25,1.1),mat(row%2?0x244f7b:0xb63d43),x,1+row*1.05,z+Math.cos(a)*4);seats.rotation.y=stand.rotation.y;}}
 for(let i=0;i<24;i++){const a=i/24*TWO,r=ROAD/2+10,x=(RX+r)*Math.cos(a),z=(RZ+r)*Math.sin(a);
  const pole=addMesh(scene,new THREE.CylinderGeometry(.12,.22,12,8),mat(0x697987,.35,.7),x,6,z);pole.castShadow=true;
  const arm=addMesh(scene,new THREE.BoxGeometry(2.8,.18,.35),mat(0x697987,.35,.7),x,11.8,z);arm.rotation.y=-a;
  addMesh(scene,new THREE.BoxGeometry(1.8,.25,.8),new THREE.MeshStandardMaterial({color:0xeafaff,emissive:0xc5efff,emissiveIntensity:1.5}),x,11.55,z);}
}
function makeTrack(){
 const positions=[],indices=[],N=500;
 for(let i=0;i<=N;i++){const a=i/N*TWO,cx=RX*Math.cos(a),cz=RZ*Math.sin(a),nx=Math.cos(a),nz=Math.sin(a);
  positions.push(cx+nx*ROAD/2,.015,cz+nz*ROAD/2,cx-nx*ROAD/2,.015,cz-nz*ROAD/2);
  if(i<N){const n=i*2;indices.push(n,n+1,n+2,n+1,n+3,n+2);}}
 const geo=new THREE.BufferGeometry();geo.setAttribute("position",new THREE.Float32BufferAttribute(positions,3));geo.setIndex(indices);geo.computeVertexNormals();
 const road=addMesh(scene,geo,mat(0x252b32,.96));road.receiveShadow=true;
 // Outer and inner painted lines
 for(const side of [-1,1]){const pts=[];for(let i=0;i<=500;i++){const a=i/500*TWO,r=side*ROAD/2;pts.push(new THREE.Vector3((RX+r)*Math.cos(a),.075,(RZ+r)*Math.sin(a)));}
  scene.add(new THREE.Line(new THREE.BufferGeometry().setFromPoints(pts),new THREE.LineBasicMaterial({color:0xf2f4f5})));}
 // Dashed center markings
 for(let i=0;i<250;i+=3){const a=i/250*TWO;const dash=addMesh(scene,new THREE.BoxGeometry(.18,.035,1.2),new THREE.MeshBasicMaterial({color:0xe4e7e9}),RX*Math.cos(a),.05,RZ*Math.sin(a));dash.rotation.y=-a;}
 // Kerbs along both edges
 for(let i=0;i<500;i+=2){const a=i/500*TWO;for(const side of [-1,1]){const r=side*(ROAD/2+.32);
  const k=addMesh(scene,new THREE.BoxGeometry(.75,.16,.72),mat((Math.floor(i/2)%2)?0xf2f2f2:0xd92d3c,.8), (RX+r)*Math.cos(a),.09,(RZ+r)*Math.sin(a));k.rotation.y=-a;}}
 // Start/finish checker strip
 const finish=new THREE.Group();for(let i=0;i<24;i++)for(let j=0;j<2;j++){const tile=addMesh(finish,new THREE.BoxGeometry(ROAD/24,.08,.65),mat((i+j)%2?0x111111:0xffffff),-ROAD/2+ROAD/48+i*ROAD/24,.11,-RZ+(j-.5)*.65);}scene.add(finish);
 const building=addMesh(scene,new THREE.BoxGeometry(28,7,9),mat(0x35485a,.55,.35),-RX-23,3.5,-RZ-8);
 const roof=addMesh(scene,new THREE.BoxGeometry(29,.8,10),mat(0x078aa5,.3,.5),-RX-23,7.2,-RZ-8);
}
function makeCar(color){
 const group=new THREE.Group(),paint=mat(color,.2,.82),dark=mat(0x101820,.32,.5),rubber=mat(0x080a0d,.95),chrome=mat(0xb8c7d1,.22,.9);
 const glass=new THREE.MeshPhysicalMaterial({color:0x102b40,metalness:.45,roughness:.12,clearcoat:1,clearcoatRoughness:.05,transparent:true,opacity:.94});
 const glow=c=>new THREE.MeshStandardMaterial({color:c,emissive:c,emissiveIntensity:1.5,roughness:.25});
 function box(w,h,d,m,x,y,z){const o=addMesh(group,new THREE.BoxGeometry(w,h,d),m,x,y,z);o.castShadow=true;o.receiveShadow=true;return o;}
 box(2.05,.52,4.45,paint,0,.68,0);box(1.94,.22,3.7,dark,0,.43,0);
 box(1.9,.18,1.15,paint,0,.95,-1.5);box(2.15,.12,.55,dark,0,.4,-2.13);
 // Sculpted cabin, windshield and windows
 box(1.6,.58,1.65,glass,0,1.35,.05);box(1.48,.13,1.45,paint,0,1.72,.05);
 const wind=box(1.56,.55,.09,glass,0,1.39,-.78);wind.rotation.x=-.22;
 const rear=box(1.56,.5,.09,glass,0,1.36,.88);rear.rotation.x=.22;
 for(const x of [-.7,.7]){box(.48,.13,.1,glow(0xdafaff),x,.78,-2.24);box(.38,.1,.1,glow(0xff263e),x,.72,2.24);}
 for(const x of [-1.02,1.02]){box(.12,.2,2.6,dark,x,.4,0);box(.27,.13,.38,paint,x,1.1,-.55);}
 box(2.05,.12,.32,dark,0,1.25,1.92);for(const x of [-.72,.72])box(.09,.45,.12,paint,x,1.02,1.85);
 // Front grille and lower diffuser
 box(1.05,.18,.08,dark,0,.54,-2.24);box(1.5,.12,.32,dark,0,.34,2.2);
 const wheels=[];
 for(const x of [-1.05,1.05])for(const z of [-1.42,1.42]){
  const wheel=new THREE.Group();wheel.position.set(x,.4,z);
  const tire=addMesh(wheel,new THREE.CylinderGeometry(.4,.4,.28,32),rubber);tire.rotation.z=PI/2;
  const rim=addMesh(wheel,new THREE.CylinderGeometry(.26,.26,.3,24),chrome);rim.rotation.z=PI/2;
  const hub=addMesh(wheel,new THREE.CylinderGeometry(.12,.12,.31,16),dark);hub.rotation.z=PI/2;
  for(let s=0;s<8;s++){const spoke=addMesh(wheel,new THREE.BoxGeometry(.035,.035,.42),chrome,0,0,0);spoke.rotation.x=s*PI/4;}
  group.add(wheel);wheels.push(wheel);
 }
 return {group,wheels};
}
function trackPoint(a,offset=0){return{x:(RX+offset)*Math.cos(a),z:(RZ+offset)*Math.sin(a)};}
function heading(a){return Math.atan2(RX*Math.sin(a),-RZ*Math.cos(a));}
function setCar(i){carIndex=i;$("carName").textContent=cars[i].name;const c="#"+cars[i].color.toString(16).padStart(6,"0");$("carColor").style.background=c;$("carColor").style.boxShadow="0 0 20px "+c;}
$("carPrev").onclick=()=>setCar((carIndex+3)%4);$("carNext").onclick=()=>setCar((carIndex+1)%4);
$("laps3").onclick=()=>{totalLaps=3;select("laps3","laps5")};$("laps5").onclick=()=>{totalLaps=5;select("laps5","laps3")};
$("easy").onclick=()=>{aiLevel=0;select("easy","hard")};$("hard").onclick=()=>{aiLevel=1;select("hard","easy")};
function select(a,b){$(a).classList.add("selected");$(b).classList.remove("selected");}
function resetCars(){
 if(player)scene.remove(player.group);ai.forEach(a=>scene.remove(a.car.group));ai=[];player=makeCar(cars[carIndex].color);scene.add(player.group);
 angle=-PI/2;progress=0;lateral=0;const p=trackPoint(angle);player.group.position.set(p.x,0,p.z);player.group.rotation.y=heading(angle);
 for(let i=0;i<5;i++){const car=makeCar(aiColors[i]);scene.add(car.group);const a=angle-(i+1)*.09,off=i%2===0?-2.5:2.5,pos=trackPoint(a,off);car.group.position.set(pos.x,0,pos.z);car.group.rotation.y=heading(a);
  ai.push({car,angle:a,progress:-(i+1)*.09/TWO,offset:off,speed:(aiLevel?43:34)+Math.random()*5});}
}
function startRace(){resetCars();speed=0;nitro=100;lap=1;raceTime=0;finished=false;state="COUNTDOWN";countdown=3;held={left:false,right:false,brake:false,nitro:false};
 $("overlay").style.display="none";$("hud").style.display="flex";$("raceBottom").style.display="flex";$("speedPanel").style.display="block";$("countdown").style.display="block";$("message").style.display="none";
 $("lap").textContent="1/"+totalLaps;$("position").textContent="6/6";$("timer").textContent="00:00";$("nitroFill").style.width="100%";$("pauseOverlay").style.display="none";}
$("startBtn").onclick=startRace;$("againBtn").onclick=startRace;
function menu(){state="MENU";$("overlay").style.display="flex";$("menuPanel").style.display="block";$("results").style.display="none";$("hud").style.display="none";$("raceBottom").style.display="none";$("speedPanel").style.display="none";$("pauseOverlay").style.display="none";$("countdown").style.display="none";}
$("menuBtn").onclick=menu;$("quitBtn").onclick=menu;
function formatTime(t){return String(Math.floor(t/60)).padStart(2,"0")+":"+String(Math.floor(t%60)).padStart(2,"0")+"."+String(Math.floor(t%1*100)).padStart(2,"0");}
function rank(){const all=[progress,...ai.map(a=>a.progress)];return 1+all.filter(x=>x>progress).length;}
function finishRace(){if(finished)return;finished=true;state="FINISHED";const r=rank(),suffix=r===1?"ST":r===2?"ND":r===3?"RD":"TH";
 $("resultPosition").textContent=r+suffix;$("resultText").textContent=r===1?"YOU WIN!":r<=3?"PODIUM FINISH!":"RACE COMPLETE";$("resultTime").textContent="TIME: "+formatTime(raceTime)+" · "+totalLaps+" LAPS";
 $("overlay").style.display="flex";$("menuPanel").style.display="none";$("results").style.display="block";$("hud").style.display="none";$("raceBottom").style.display="none";$("speedPanel").style.display="none";}
function showMessage(t){$("message").textContent=t;$("message").style.display="block";messageTime=1.5;}
function bindControls(){
 const bind=(id,k)=>{const b=$(id),on=e=>{e.preventDefault();held[k]=true;b.setPointerCapture?.(e.pointerId);},off=()=>held[k]=false;
  b.addEventListener("pointerdown",on);b.addEventListener("pointerup",off);b.addEventListener("pointercancel",off);b.addEventListener("lostpointercapture",off);};
 bind("leftBtn","left");bind("rightBtn","right");bind("brakeBtn","brake");bind("nitroBtn","nitro");
 window.addEventListener("keydown",e=>{keys[e.code]=true;if(["ArrowUp","ArrowDown","ArrowLeft","ArrowRight","Space"].includes(e.code))e.preventDefault();});
 window.addEventListener("keyup",e=>keys[e.code]=false);
 $("pauseBtn").onclick=pause;$("resumeBtn").onclick=()=>{state="RACING";$("pauseOverlay").style.display="none";};$("restartBtn").onclick=startRace;
}
function pause(){if(state!=="RACING"&&state!=="COUNTDOWN")return;state="PAUSED";$("pauseOverlay").style.display="flex";}
function updatePlayer(dt){
 const cfg=cars[carIndex],left=held.left||keys.ArrowLeft||keys.KeyA,right=held.right||keys.ArrowRight||keys.KeyD,brake=held.brake||keys.ArrowDown||keys.KeyS;
 const boost=(held.nitro||keys.Space||keys.ShiftLeft)&&nitro>0,steering=(right?1:0)-(left?1:0),max=cfg.max+(boost?85:0);
 if(boost)nitro=Math.max(0,nitro-29*dt);else nitro=Math.min(100,nitro+7*dt);
 const target=brake?65:max;speed=lerp(speed,target,clamp((speed<target?cfg.acc:180)*dt/100,0,1));
 const steerPower=cfg.handling*(.35+speed/230);lateral=clamp(lateral+steering*steerPower*dt*1.5,-ROAD*.37,ROAD*.37);
 const distance=speed*dt*.0022,radius=(RX+RZ)/2+lateral;angle+=distance/radius;progress+=distance/(TWO*radius);
 player.group.position.set((RX+lateral)*Math.cos(angle),0,(RZ+lateral)*Math.sin(angle));
 player.group.rotation.y=heading(angle)-steering*.12;player.group.rotation.z=lerp(player.group.rotation.z,-steering*.1,dt*5);
 player.wheels.forEach(w=>w.rotation.x+=speed*dt*.045);if(Math.abs(lateral)>ROAD*.36)speed*=Math.pow(.75,dt*3);
 const newLap=Math.floor(progress)+1;if(newLap>lap){lap=newLap;if(lap<=totalLaps){$("lap").textContent=lap+"/"+totalLaps;showMessage("LAP "+lap+"!");}
  if(lap>totalLaps){finishRace();return;}}
 $("speed").textContent=Math.round(speed);$("speedLarge").textContent=Math.round(speed);$("nitroFill").style.width=nitro+"%";
}
function updateAI(dt){ai.forEach(a=>{const step=a.speed*dt*.0022/((RX+RZ)/2);a.angle+=step;a.progress+=step/TWO;const p=trackPoint(a.angle,a.offset);
 a.car.group.position.set(p.x,0,p.z);a.car.group.rotation.y=heading(a.angle);a.car.wheels.forEach(w=>w.rotation.x+=a.speed*dt*.045);});}
function updateCamera(dt){
 const forward=new THREE.Vector3(-Math.sin(angle),0,-Math.cos(angle)),target=player.group.position.clone().addScaledVector(forward,-13);target.y=6.8;
 camera.position.lerp(target,1-Math.pow(.001,dt));const look=player.group.position.clone().addScaledVector(forward,8);look.y+=.9;camera.lookAt(look);
}
function animate(){requestAnimationFrame(animate);const dt=Math.min(clock.getDelta(),.04);
 if(state==="COUNTDOWN"){countdown-=dt;$("countdown").textContent=countdown>0?Math.ceil(countdown):"GO!";if(countdown<=0){$("countdown").style.display="none";state="RACING";}}
 if(state==="RACING"){raceTime+=dt;$("timer").textContent=formatTime(raceTime);updatePlayer(dt);if(state==="RACING"){updateAI(dt);$("position").textContent=rank()+"/6";}
  if(messageTime>0){messageTime-=dt;if(messageTime<=0)$("message").style.display="none";}}
 if(player)updateCamera(dt);renderer.render(scene,camera);}
function resize(){camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight);}
init();setCar(0);
})();
</script>
</body>
</html>
