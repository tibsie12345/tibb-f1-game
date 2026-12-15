
<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>TIBB F1 Racing GP - Next Gen</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#080d16;color:white;font-family:Arial,sans-serif}
button,select{font:inherit}
button{background:#e52d43;color:white;border:0;padding:13px 18px;
border-radius:5px;font-weight:bold;cursor:pointer}
button:hover{background:#ff5265}
button:disabled{opacity:.35;cursor:not-allowed}
header{height:65px;background:#101a2a;border-bottom:1px solid #35445a;
display:flex;align-items:center;justify-content:space-between;padding:0 5%}
.logo{font-size:23px;font-weight:1000;font-style:italic}
.logo span{color:#ed3349}
#menu{max-width:1250px;margin:auto;padding:20px}
.hero{padding:30px;border-radius:12px;background:
linear-gradient(110deg,#121c2d,#213c53 60%,#6c2637);margin-bottom:18px}
.hero h1{font-size:clamp(34px,6vw,65px);margin:10px 0;font-style:italic}
.hero p{color:#c1cada}
.tag{color:#ff4055;letter-spacing:4px;font-weight:bold}
.layout{display:grid;grid-template-columns:1.2fr .8fr;gap:16px}
.panel{background:#121c2c;border:1px solid #2c3d53;border-radius:9px;
padding:18px;margin-bottom:16px}
h2{font-size:19px;margin:0 0 15px}
.muted{color:#aab8ca;font-size:13px;line-height:1.5}
label{display:block;color:#aab8ca;font-size:13px;margin:12px 0 6px}
select,input{width:100%;padding:12px;background:#091321;color:white;
border:1px solid #3b5068;border-radius:5px}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:9px}
.track{background:#1b2b40;padding:12px;border:1px solid #40516c;
border-radius:6px;cursor:pointer;min-height:75px}
.track.selected{border:2px solid #f43c53;background:#38232e}
.track b{display:block;margin-bottom:7px}
.track small{color:#aab8ca}
.paintgrid{display:grid;grid-template-columns:repeat(2,1fr);gap:8px}
.paint{display:flex;align-items:center;gap:9px;background:#1a293c;
padding:9px;border-radius:6px;border:1px solid #394b63;
font-size:13px;cursor:pointer}
.paint.selected{border:2px solid #fff}
.swatch{width:27px;height:27px;border-radius:5px;flex-shrink:0}
.lock{color:#ffb74b;font-size:11px;margin-left:auto}
#garage{height:190px;background:radial-gradient(#31445b,#0a1422);
border-radius:7px;overflow:hidden}
#garage canvas{width:100%;height:100%;display:block}
.bar{height:9px;background:#26364b;border-radius:9px;overflow:hidden}
#xpbar{height:100%;width:0;background:#f3bf37}
.full{width:100%;margin-top:12px}
#race{display:none;position:fixed;inset:0;background:#080d16;z-index:5}
#race canvas{width:100%;height:100%;display:block}
.hud{position:absolute;top:14px;left:14px;right:14px;display:flex;
justify-content:space-between;pointer-events:none;gap:7px}
.hudbox{background:#101a2cdd;border:1px solid #58677c;
padding:11px 15px;border-radius:6px;font-size:11px;letter-spacing:1px}
.hudbox strong{display:block;font-size:24px;margin-top:5px}
#message{position:absolute;top:40%;width:100%;text-align:center;
font-size:54px;font-weight:1000;text-shadow:0 4px 15px black;pointer-events:none}
#exit{position:absolute;bottom:15px;left:15px}
#help{position:absolute;bottom:15px;right:15px;background:#101a2cdd;
padding:12px;border-radius:6px;font-size:12px}
#result{display:none;position:absolute;inset:0;background:#07101deF;
align-items:center;justify-content:center;text-align:center}
.resultbox{background:#172438;padding:35px;border-radius:12px;
border:1px solid #50627a;max-width:400px;width:90%}
@media(max-width:750px){.layout{grid-template-columns:1fr}
.grid{grid-template-columns:repeat(2,1fr)}}
</style>
</head>
<body>
<header>
 <div class="logo">TIBB <span>F1 RACING GP</span></div>
 <div style="font-size:12px;color:#aab8ca">NEXT GEN</div>
</header>

<main id="menu">
 <section class="hero">
  <div class="tag">THE NEXT GENERATION</div>
  <h1>TIBB F1 RACING GP</h1>
  <p>YOUR CAR. YOUR CIRCUIT. YOUR CHAMPIONSHIP.</p>
  <button onclick="startRace()">START RACING →</button>
 </section>

 <div class="layout">
  <div>
   <section class="panel">
    <h2>WORLD TOUR · CIRCUITS</h2>
    <div class="grid" id="tracks"></div>
   </section>
   <section class="panel">
    <h2>RACE SETTINGS</h2>
    <label>Rondes</label>
    <select id="laps">
     <option value="1">1 ronde</option>
     <option value="3">3 rondes</option>
     <option value="5" selected>5 rondes</option>
     <option value="10">10 rondes</option>
    </select>
    <label>Weer</label>
    <select id="weather">
     <option value="sun">Zonnig</option>
     <option value="cloud">Bewolkt</option>
     <option value="rain">Regenachtig</option>
    </select>
    <button class="full" onclick="startRace()">START GRAND PRIX →</button>
   </section>
  </div>

  <div>
   <section class="panel">
    <h2>YOUR GARAGE</h2>
    <div id="garage"></div>
    <p class="muted">Kies een lak. Sommige speciale lakken moet je eerst vrijspelen.</p>
    <div class="paintgrid" id="paints"></div>
   </section>

   <section class="panel">
    <h2>DRIVER PROFILE</h2>
    <label>Naam</label>
    <input id="driver" maxlength="14" value="TIBB">
    <p>LEVEL <b id="level">1</b></p>
    <div class="bar"><div id="xpbar"></div></div>
    <p class="muted" id="xptext">0 XP · Volgend level: 100 XP</p>
    <p>Totale XP: <b id="totalxp">0</b></p>
   </section>

   <section class="panel">
    <h2>FRIEND LOBBY</h2>
    <p>Jouw friendcode: <b style="color:#ff4357">TIBB</b></p>
    <label>Code van je vriend</label>
    <input id="friend" placeholder="Vul lobbycode in">
    <button class="full" onclick="lobbyInfo()">JOIN LOBBY</button>
    <p class="muted" id="lobbyStatus">Maximaal 8 spelers. Echte online multiplayer vereist nog een server.</p>
   </section>
  </div>
 </div>
</main>

<div id="race">
 <canvas id="game"></canvas>
 <div class="hud">
  <div class="hudbox">POSITION<strong id="position">P1</strong></div>
  <div class="hudbox" id="trackhud">MONACO<strong id="lap">1/5</strong></div>
  <div class="hudbox">SPEED<strong><span id="speed">0</span> KM/H</strong></div>
 </div>
 <div id="message">READY?</div>
 <button id="exit" onclick="exitRace()">← MENU</button>
 <div id="help">W / ↑ = GAS<br>S / ↓ = REMMEN<br>A D / ← → = STUREN</div>
 <div id="result">
  <div class="resultbox">
   <h1 id="resultTitle">FINISH!</h1>
   <p id="resultText"></p>
   <button onclick="exitRace()">TERUG NAAR MENU</button>
  </div>
 </div>
</div>

<script type="module">
import * as THREE from 'https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js';

const circuits=[
{name:"Monaco",flag:"🇲🇨",desc:"Smalle straten · haarspeldbocht",p:[
[-35,0],[-20,0],[-10,2],[-5,8],[0,12],[8,12],[13,7],
[20,5],[27,10],[28,20],[20,25],[10,24],[4,18],
[0,10],[-5,5],[-15,5],[-25,10],[-30,20],
[-22,28],[-10,30],[0,27],[10,32],[20,30],[28,22]]},
{name:"Monza",flag:"🇮🇹",desc:"Lange rechte stukken · chicanes",p:[
[-38,-15],[-10,-15],[25,-15],[40,-12],[43,-5],
[35,0],[25,0],[35,5],[42,12],[35,20],[15,22],
[5,18],[0,10],[8,5],[18,8],[22,15],[10,25],
[-10,27],[-30,25],[-38,15],[-35,0],[-25,-5],[-20,-12]]},
{name:"Spa",flag:"🇧🇪",desc:"Eau Rouge · lange rechte stukken",p:[
[-38,-12],[-28,-15],[-20,-10],[-15,0],[-10,12],
[-3,20],[8,23],[20,20],[30,12],[35,0],
[28,-10],[18,-18],[8,-23],[-2,-20],[-12,-15],
[-20,-20],[-30,-25],[-40,-20],[-45,-8]]},
{name:"Silverstone",flag:"🇬🇧",desc:"Snelle bochten · S-bochten",p:[
[-35,-15],[-20,-20],[0,-20],[18,-15],[30,-5],
[35,8],[25,15],[15,10],[5,18],[-5,25],
[-18,23],[-25,15],[-15,8],[-5,10],[5,5],
[10,-5],[0,-12],[-12,-10],[-22,-5],[-35,0],[-40,-7]]},
{name:"Zandvoort",flag:"🇳🇱",desc:"Duinen · kombochten",p:[
[-30,-15],[-15,-22],[0,-20],[15,-12],[25,-2],
[30,12],[25,25],[12,30],[0,25],[-10,15],
[-20,10],[-30,15],[-38,8],[-35,-2],[-25,-8],
[-15,-5],[-5,0],[5,8],[15,10],[20,0],[10,-12],[-5,-18]]},
{name:"Suzuka",flag:"🇯🇵",desc:"S-bochten · Spoon · 130R",p:[
[-35,-15],[-25,-20],[-15,-18],[-8,-10],[0,-5],
[10,-8],[18,-15],[25,-12],[30,-3],[25,5],
[15,8],[5,5],[-5,10],[-12,20],[-5,28],
[8,30],[20,25],[30,18],[35,8],[30,0],
[20,-2],[12,5],[5,15],[-5,18],[-18,12],[-28,5],[-35,-5]]}
];

const paints=[
{name:"TIBB Gold",color:0xe9c72c,level:1},
{name:"Racing Red",color:0xe52d3b,level:3},
{name:"Electric Blue",color:0x1685ff,level:5},
{name:"Emerald Green",color:0x20c878,level:8},
{name:"Purple Storm",color:0xa34cff,level:12},
{name:"Carbon Black",color:0x252a33,level:20},
{name:"Chrome Silver",color:0xbfc8d1,level:30}
];

let xp=Number(localStorage.getItem("tibbXP")||0);
let selectedTrack=0,selectedPaint=0;
let level=1;
let garageRenderer,garageScene,garageCamera,garageCar;
let scene,camera,renderer,car,curve,clock,raf;
let running=false,progress=0,lateral=0,speed=0,lap=1;
let totalLaps=5,finished=false;
const keys={};

function getLevel(points){
 return Math.floor(points/100)+1;
}
function saveXP(){
 localStorage.setItem("tibbXP",xp);
}
function refreshProfile(){
 level=getLevel(xp);
 document.getElementById("level").textContent=level;
 document.getElementById("totalxp").textContent=xp;
 const current=(level-1)*100;
 document.getElementById("xpbar").style.width=(xp-current)+"%";
 document.getElementById("xptext").textContent=
 (xp-current)+" / 100 XP tot level "+(level+1);
 drawPaints();
}
function drawPaints(){
 const holder=document.getElementById("paints");
 holder.innerHTML="";
 paints.forEach((p,i)=>{
  const unlocked=level>=p.level;
  const el=document.createElement("div");
  el.className="paint"+(i===selectedPaint?" selected":"");
  el.style.opacity=unlocked?"1":".48";
  el.innerHTML=`<span class="swatch" style="background:#${p.color.toString(16).padStart(6,"0")}"></span>
  <span>${p.name}</span><span class="lock">${unlocked?"✓":"🔒 Lv "+p.level}</span>`;
  el.onclick=()=>{
   if(!unlocked)return;
   selectedPaint=i;
   drawPaints();
   updateGarageCar();
  };
  holder.appendChild(el);
 });
}
function makeCar(hex){
 const g=new THREE.Group();
 const body=new THREE.MeshStandardMaterial({color:hex,metalness:.5,roughness:.27});
 const dark=new THREE.MeshStandardMaterial({color:0x10141b,roughness:.5});
 const rubber=new THREE.MeshStandardMaterial({color:0x090a0d,roughness:.95});
 const metal=new THREE.MeshStandardMaterial({color:0x737d88,metalness:.8,roughness:.25});
 function box(w,h,d,x,y,z,mat){
  const m=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),mat);
  m.position.set(x,y,z);g.add(m);return m;
 }
 box(1.15,.28,2.7,0,.52,0,body);
 box(.4,.22,2.4,0,.47,-2.05,body);
 box(.55,.3,1.3,0,.48,1.1,body);
 box(.6,.32,1.5,-.78,.5,0,body);
 box(.6,.32,1.5,.78,.5,0,body);
 box(.35,.25,1.5,0,.53,-2.6,body);
 box(2.35,.13,.35,0,.4,-3.15,dark);
 box(2.15,.16,.4,0,.83,1.8,dark);
 box(.12,.48,.12,-.9,.95,1.8,body);
 box(.12,.48,.12,.9,.95,1.8,body);
 const cockpit=new THREE.Mesh(new THREE.SphereGeometry(.48,24,16),
 new THREE.MeshStandardMaterial({color:0x101b2c,metalness:.7,roughness:.15}));
 cockpit.scale.set(.75,.5,1.05);cockpit.position.set(0,.82,.05);g.add(cockpit);
 // Halo
 const halo=new THREE.Mesh(new THREE.TorusGeometry(.49,.045,8,32,Math.PI),
 metal);
 halo.rotation.z=Math.PI;halo.position.set(0,1.08,.05);g.add(halo);
 // Four wheels
 for(const x of [-.91,.91])for(const z of [-1.85,1.35]){
  const tire=new THREE.Mesh(new THREE.CylinderGeometry(.43,.43,.32,32),rubber);
  tire.rotation.z=Math.PI/2;tire.position.set(x,.4,z);g.add(tire);
  const hub=new THREE.Mesh(new THREE.CylinderGeometry(.18,.18,.34,24),metal);
  hub.rotation.z=Math.PI/2;hub.position.set(x,.4,z);g.add(hub);
 }
 // Front suspension details
 for(const x of [-.65,.65]){
  const rod=new THREE.Mesh(new THREE.CylinderGeometry(.035,.035,1.2,8),metal);
  rod.rotation.x=Math.PI/2;rod.position.set(x,.55,-2.3);g.add(rod);
 }
 return g;
}

function initGarage(){
 const canvas=document.createElement("canvas");
 document.getElementById("garage").appendChild(canvas);
 garageRenderer=new THREE.WebGLRenderer({canvas,antialias:true,alpha:true});
 garageRenderer.setPixelRatio(Math.min(devicePixelRatio,2));
 garageRenderer.setSize(500,190,false);
 garageScene=new THREE.Scene();
 garageCamera=new THREE.PerspectiveCamera(42,500/190,.1,100);
 garageCamera.position.set(5,3.2,7);
 garageCamera.lookAt(0,.5,0);
 garageScene.add(new THREE.HemisphereLight(0xffffff,0x263344,2));
 const light=new THREE.DirectionalLight(0xffffff,3);
 light.position.set(3,8,5);garageScene.add(light);
 garageCar=makeCar(paints[selectedPaint].color);
 garageCar.rotation.y=-.55;garageScene.add(garageCar);
 function render(){
  requestAnimationFrame(render);
  garageCar.rotation.y+=.003;
  garageRenderer.render(garageScene,garageCamera);
 }
 render();
}
function updateGarageCar(){
 if(!garageScene)return;
 garageScene.remove(garageCar);
 garageCar=makeCar(paints[selectedPaint].color);
 garageCar.rotation.y=-.55;
 garageScene.add(garageCar);
}
function buildTrack(){
 const points=circuits[selectedTrack].p.map(v=>new THREE.Vector3(v[0],0,v[1]));
 curve=new THREE.CatmullRomCurve3(points,true,"catmullrom",.25);
 const segments=900,width=10;
 const vertices=[],indices=[],uv=[];
 for(let i=0;i<=segments;i++){
  const t=i/segments,p=curve.getPointAt(t),tan=curve.getTangentAt(t);
  const side=new THREE.Vector3(-tan.z,0,tan.x).normalize();
  for(const s of [-1,1]){
   const v=p.clone().addScaledVector(side,s*width/2);
   vertices.push(v.x,.1,v.z);uv.push(0,t*50);
  }
  if(i<segments){
   const a=i*2,b=a+1,c=a+2,d=a+3;
   indices.push(a,b,c,b,d,c);
  }
 }
 const geo=new THREE.BufferGeometry();
 geo.setAttribute("position",new THREE.Float32BufferAttribute(vertices,3));
 geo.setAttribute("uv",new THREE.Float32BufferAttribute(uv,2));
 geo.setIndex(indices);geo.computeVertexNormals();
 const road=new THREE.Mesh(geo,new THREE.MeshStandardMaterial({
  color:0x30343a,roughness:.94,side:THREE.DoubleSide
 }));
 scene.add(road);
 const grass=new THREE.Mesh(new THREE.PlaneGeometry(600,600),
 new THREE.MeshStandardMaterial({color:0x34713c}));
 grass.rotation.x=-Math.PI/2;grass.position.y=-.25;scene.add(grass);
 // Red and white curbs
 for(let i=0;i<360;i++){
  const t=i/360,p=curve.getPointAt(t),tan=curve.getTangentAt(t);
  const side=new THREE.Vector3(-tan.z,0,tan.x).normalize();
  const rot=Math.atan2(tan.x,tan.z);
  for(const sign of [-1,1]){
   const v=p.clone().addScaledVector(side,5.25*sign);
   const curb=new THREE.Mesh(new THREE.BoxGeometry(.8,.16,.85),
   new THREE.MeshStandardMaterial({color:i%2?0xffffff:0xe52d3b}));
   curb.position.set(v.x,.18,v.z);curb.rotation.y=rot;scene.add(curb);
  }
  if(i%3===0){
   const v=p.clone().addScaledVector(side,5.9);
   const barrier=new THREE.Mesh(new THREE.BoxGeometry(.45,1.1,2.4),
   new THREE.MeshStandardMaterial({color:0xadb7c1,metalness:.3}));
   barrier.position.set(v.x,.65,v.z);barrier.rotation.y=rot;scene.add(barrier);
  }
  if(i%4===0){
   const dash=new THREE.Mesh(new THREE.BoxGeometry(.14,.035,1.2),
   new THREE.MeshBasicMaterial({color:0xffffff}));
   dash.position.set(p.x,.17,p.z);dash.rotation.y=rot;scene.add(dash);
  }
 }
 // Trees and scenery
 for(let i=0;i<100;i++){
  const t=i/100,p=curve.getPointAt(t),tan=curve.getTangentAt(t);
  const side=new THREE.Vector3(-tan.z,0,tan.x).normalize();
  for(const sign of [-1,1]){
   const v=p.clone().addScaledVector(side,13+Math.random()*12);
   const trunk=new THREE.Mesh(new THREE.CylinderGeometry(.15,.22,1.5,8),
   new THREE.MeshStandardMaterial({color:0x63442c}));
   trunk.position.set(v.x,.75,v.z);scene.add(trunk);
   const leaves=new THREE.Mesh(new THREE.ConeGeometry(1.5,3.4,8),
   new THREE.MeshStandardMaterial({color:0x174d2c}));
   leaves.position.set(v.x,2.8,v.z);scene.add(leaves);
  }
 }
 // Start line
 const start=curve.getPointAt(0);
 const line=new THREE.Mesh(new THREE.BoxGeometry(10,.06,.65),
 new THREE.MeshBasicMaterial({color:0xffffff}));
 line.position.set(start.x,.2,start.z);
 line.rotation.y=Math.atan2(curve.getTangentAt(0).x,curve.getTangentAt(0).z);
 scene.add(line);
}
function startRace(){
 document.getElementById("menu").style.display="none";
 document.getElementById("race").style.display="block";
 document.getElementById("result").style.display="none";
 document.getElementById("trackhud").childNodes[0].textContent=
 circuits[selectedTrack].name.toUpperCase();
 totalLaps=Number(document.getElementById("laps").value);
 lap=1;progress=0;lateral=0;speed=0;finished=false;
 scene=new THREE.Scene();
 const weather=document.getElementById("weather").value;
 scene.background=new THREE.Color(weather==="rain"?0x65798b:weather==="cloud"?0x8997a5:0x8db7d5);
 scene.fog=new THREE.Fog(scene.background,100,230);
 camera=new THREE.PerspectiveCamera(70,innerWidth/innerHeight,.1,700);
 renderer=new THREE.WebGLRenderer({canvas:document.getElementById("game"),antialias:true});
 renderer.setSize(innerWidth,innerHeight);
 renderer.setPixelRatio(Math.min(devicePixelRatio,2));
 renderer.shadowMap.enabled=true;
 renderer.toneMapping=THREE.ACESFilmicToneMapping;
 renderer.toneMappingExposure=1.1;
 scene.add(new THREE.HemisphereLight(0xffffff,0x43513c,2));
 const sun=new THREE.DirectionalLight(0xffffff,2.5);
 sun.position.set(30,60,20);sun.castShadow=true;scene.add(sun);
 buildTrack();
 car=makeCar(paints[selectedPaint].color);scene.add(car);
 // Bots
 scene.userData.bots=[];
 const botColors=[0x1685ff,0xe52d3b,0xffffff,0x20c878,0xaaaaaa];
 for(let i=0;i<5;i++){
  const bot=makeCar(botColors[i]);
  bot.userData.offset=(i+1)*.025;
  scene.add(bot);scene.userData.bots.push(bot);
 }
 clock=new THREE.Clock();running=true;
 document.getElementById("message").textContent="3";
 setTimeout(()=>{if(running)document.getElementById("message").textContent="2"},700);
 setTimeout(()=>{if(running)document.getElementById("message").textContent="1"},1400);
 setTimeout(()=>{if(running)document.getElementById("message").textContent="GO!"},2100);
 setTimeout(()=>{document.getElementById("message").textContent=""},2900);
 animate();
}
function finishRace(){
 if(finished)return;
 finished=true;running=false;
 const earned=100+totalLaps*20;
 xp+=earned;saveXP();refreshProfile();
 document.getElementById("resultTitle").textContent="RACE FINISHED!";
 document.getElementById("resultText").textContent=
 "Goed gereden! Je hebt "+earned+" XP verdiend. Je bent nu level "+level+".";
 document.getElementById("result").style.display="flex";
}
function animate(){
 if(!running)return;
 raf=requestAnimationFrame(animate);
 const dt=Math.min(clock.getDelta(),.04);
 const gas=keys["w"]||keys["arrowup"];
 const brake=keys["s"]||keys["arrowdown"]||keys[" "];
 const steer=(keys["a"]||keys["arrowleft"]?-1:0)+
 (keys["d"]||keys["arrowright"]?1:0);
 speed=THREE.MathUtils.clamp(speed+(gas?95:-30)*dt-(brake?190*dt:0),0,310);
 lateral=THREE.MathUtils.clamp(lateral+steer*dt*(2+speed/35),-4.1,4.1);
 progress+=dt*(speed/250)*.045;
 if(progress>=1){
  progress-=1;lap++;
  if(lap>totalLaps){lap=totalLaps;finishRace();}
 }
 const p=curve.getPointAt(progress),tan=curve.getTangentAt(progress);
 const side=new THREE.Vector3(-tan.z,0,tan.x).normalize();
 car.position.copy(p).addScaledVector(side,lateral);car.position.y=.2;
 car.rotation.y=Math.atan2(tan.x,tan.z)-steer*.07;
 const behind=p.clone().addScaledVector(tan,-11).add(new THREE.Vector3(0,5.5,0));
 behind.addScaledVector(side,lateral*.7);
 camera.position.lerp(behind,.13);
 camera.lookAt(p.x,p.y+1,p.z);
 scene.userData.bots.forEach(bot=>{
  const t=(progress+bot.userData.offset)%1;
  const bp=curve.getPointAt(t),bt=curve.getTangentAt(t);
  bot.position.set(bp.x,.2,bp.z);bot.rotation.y=Math.atan2(bt.x,bt.z);
 });
 document.getElementById("speed").textContent=Math.round(speed);
 document.getElementById("lap").textContent=lap+"/"+totalLaps;
 document.getElementById("position").textContent="P1";
 renderer.render(scene,camera);
}
function exitRace(){
 running=false;cancelAnimationFrame(raf);
 document.getElementById("race").style.display="none";
 document.getElementById("menu").style.display="block";
 if(renderer){renderer.dispose();renderer=null;}
}
function lobbyInfo(){
 document.getElementById("lobbyStatus").textContent=
 "De lobbyserver is nog niet aangesloten. Friendcode TIBB is ingesteld, maar samen spelen werkt pas na de serverinstallatie.";
}
document.getElementById("tracks").innerHTML=circuits.map((t,i)=>
 `<div class="track ${i===0?"selected":""}" data-i="${i}">
 <b>${t.flag} ${t.name}</b><small>${t.desc}</small></div>`).join("");
document.querySelectorAll(".track").forEach(el=>{
 el.onclick=()=>{
  selectedTrack=Number(el.dataset.i);
  document.querySelectorAll(".track").forEach(x=>x.classList.remove("selected"));
  el.classList.add("selected");
 };
});
document.getElementById("driver").value=localStorage.getItem("tibbDriver")||"TIBB";
document.getElementById("driver").addEventListener("change",e=>{
 localStorage.setItem("tibbDriver",e.target.value);
});
addEventListener("keydown",e=>{keys[e.key.toLowerCase()]=true;});
addEventListener("keyup",e=>{keys[e.key.toLowerCase()]=false;});
addEventListener("resize",()=>{
 if(renderer&&camera){
  camera.aspect=innerWidth/innerHeight;
  camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight);
 }
});
window.startRace=startRace;
window.exitRace=exitRace;
window.lobbyInfo=lobbyInfo;
refreshProfile();
initGarage();
</script>
</body>
</html>
