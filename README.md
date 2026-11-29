
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>GT7 CITY</title>
<style>
*{box-sizing:border-box}
body{margin:0;overflow:hidden;background:#111;font-family:Arial;touch-action:none}
canvas{display:block}
#hud{position:fixed;top:9px;left:10px;color:white;font-weight:bold;text-shadow:1px 2px 3px black;z-index:5;pointer-events:none}
#money{color:#45ff75;font-size:22px}
#weapon{color:#55eaff}
#controls{position:fixed;bottom:12px;left:0;width:100%;display:flex;justify-content:space-between;padding:0 12px;z-index:5;pointer-events:none}
.group{display:flex;gap:7px;align-items:end;pointer-events:auto}
button{background:#202b;color:white;border:2px solid #aaa;border-radius:12px;padding:13px 12px;font-weight:bold;font-size:14px;touch-action:none;user-select:none}
button:active{background:#168caa}
#fire{background:#a21b1b}
#shop{display:none;position:fixed;z-index:20;top:50%;left:50%;transform:translate(-50%,-50%);background:#151b25;color:white;border:2px solid cyan;border-radius:15px;padding:12px;text-align:center;width:300px;max-height:85vh;overflow:auto}
.item{border:1px solid #777;border-radius:10px;padding:8px;margin:6px 0}
#shop button{padding:8px}
#topbuttons{position:fixed;right:10px;top:10px;z-index:8;display:flex;gap:6px}
#hint{position:fixed;right:10px;top:60px;color:white;text-shadow:1px 2px 3px black;font-size:12px;text-align:right;pointer-events:none}
#rotate{display:none;position:fixed;inset:0;background:#111;color:white;z-index:30;align-items:center;justify-content:center;text-align:center}
@media(orientation:portrait){#rotate{display:flex}}
@media(min-width:800px){
 button{font-size:16px;padding:12px 18px}
 #controls{padding:0 25px}
}
</style>
</head>
<body>
<div id="rotate">🔄 Xoay điện thoại nằm ngang để chơi GT7 CITY</div>

<div id="hud">
🏁 GT7 CITY<br>
<span id="money">💰 $0</span><br>
<span id="speed">0 KM/H</span><br>
<span id="weapon">⚡ LASER</span><br>
<span id="target">🎯 Chế độ xe</span>
</div>

<div id="topbuttons">
<button onclick="openShop()">🛒 SHOP [B]</button>
</div>
<div id="hint">PC: WASD / Mũi tên<br>SPACE: Bắn | C: Camera<br>B: Shop | T: Biến hình</div>

<div id="shop">
<h2>🛒 GT7 CITY SHOP</h2>
<div class="item">⚡ LASER<br>Miễn phí<br><button onclick="selectGun('laser')">CHỌN</button></div>
<div class="item">🔫 MINIGUN<br>$1.000<br><button onclick="buyGun('minigun')">MUA / CHỌN</button></div>
<div class="item">🔥 PHUN LỬA<br>$2.000<br><button onclick="buyGun('flame')">MUA / CHỌN</button></div>
<div class="item">🚀 BAZOOKA<br>$5.900<br><button onclick="buyGun('bazooka')">MUA / CHỌN</button></div>
<div class="item">🚘 MINIGUN TỰ ĐỘNG TRÊN XE<br>$2.000<br><button onclick="buyCarGun()">MUA</button></div>
<div class="item">🤖 TRANSFORMER KHỔNG LỒ<br>$5.000<br><button onclick="buyTransformer()">MUA / BIẾN HÌNH</button></div>
<p id="shopMsg">Chọn món đồ bạn muốn!</p>
<button onclick="closeShop()">ĐÓNG SHOP</button>
</div>

<div id="controls">
 <div class="group">
  <button id="left">◀ TRÁI</button>
  <button id="right">PHẢI ▶</button>
 </div>
 <div class="group">
  <button id="brake">PHANH</button>
  <button id="gas">GA</button>
  <button id="fire">BẮN</button>
  <button id="cam">CAM</button>
 </div>
</div>

<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.min.js"></script>
<script>
const scene=new THREE.Scene();
scene.background=new THREE.Color(0x87ceeb);
scene.fog=new THREE.Fog(0x87ceeb,100,450);

const camera=new THREE.PerspectiveCamera(70,innerWidth/innerHeight,.1,1000);
const renderer=new THREE.WebGLRenderer({antialias:true});
renderer.setSize(innerWidth,innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio,1.5));
document.body.appendChild(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xffffff,0x555566,2));
const sun=new THREE.DirectionalLight(0xffffff,2);
sun.position.set(50,100,50);
scene.add(sun);

function material(color,emissive=0){
 return new THREE.MeshStandardMaterial({color,emissive});
}
function makeBox(parent,x,y,z,w,h,d,color){
 const obj=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),material(color));
 obj.position.set(x,y,z);
 parent.add(obj);
 return obj;
}

// CITY
makeBox(scene,0,-.6,0,700,1,700,0x333b3b);
for(let i=-300;i<=300;i+=60){
 makeBox(scene,i,.02,0,12,.05,700,0x555555);
 makeBox(scene,0,.02,i,700,.05,12,0x555555);
}
for(let x=-270;x<=270;x+=60){
 for(let z=-270;z<=270;z+=60){
  if(Math.abs(x)<40&&Math.abs(z)<40)continue;
  const h=15+Math.random()*30;
  makeBox(scene,x,h/2,z,25,h,25,
   [0x778899,0x998877,0x667788][Math.floor(Math.random()*3)]);
 }
}

// CAR
const car=new THREE.Group();
scene.add(car);
makeBox(car,0,.8,0,2.8,.8,5,0xe60022);
makeBox(car,0,1.55,.2,2,1.05,2.5,0x142c42);
for(const x of [-.9,.9]){
 makeBox(car,x,.85,-2.53,.55,.2,.1,0xffffaa);
}
for(const x of [-1.48,1.48]){
 for(const z of [-1.6,1.6]){
  const wheel=new THREE.Mesh(
   new THREE.CylinderGeometry(.48,.48,.35,16),
   material(0x111111)
  );
  wheel.rotation.z=Math.PI/2;
  wheel.position.set(x,.48,z);
  car.add(wheel);
 }
}

// PLAYER DATA
let money=0;
let currentGun='laser';
const owned={laser:true,minigun:false,flame:false,bazooka:false};
let carMinigun=false;
let hasTransformer=false;
let robotMode=false;
let angle=0;
let speed=0;
let third=true;

function updateMoney(){
 document.getElementById('money').textContent='💰 $'+money;
}
function addMoney(amount){
 money+=amount;
 updateMoney();
}

// CAR WEAPONS
const weapons=new THREE.Group();
car.add(weapons);

function makeWeapons(){
 while(weapons.children.length){
  const obj=weapons.children.pop();
  weapons.remove(obj);
 }
 for(const x of [-1.2,1.2]){
  if(currentGun==='laser'){
   const gun=new THREE.Mesh(
    new THREE.CylinderGeometry(.16,.2,1.3,10),
    material(0x00ddff,0x007799)
   );
   gun.rotation.x=Math.PI/2;
   gun.position.set(x,1.1,-2.8);
   weapons.add(gun);
  }
  if(currentGun==='minigun'){
   makeBox(weapons,x,1.1,-2.6,.45,.4,1.2,0x555555);
   for(let j=0;j<4;j++){
    const barrel=new THREE.Mesh(
     new THREE.CylinderGeometry(.06,.06,1.4,8),
     material(0xaaaaaa)
    );
    barrel.rotation.x=Math.PI/2;
    barrel.position.set(x+(j%2)*.13-.06,1.1+Math.floor(j/2)*.13,-3.1);
    weapons.add(barrel);
   }
  }
  if(currentGun==='flame'){
   const gun=new THREE.Mesh(
    new THREE.CylinderGeometry(.25,.3,.9,10),
    material(0xff6600)
   );
   gun.rotation.x=Math.PI/2;
   gun.position.set(x,1.1,-2.8);
   weapons.add(gun);
  }
  if(currentGun==='bazooka'){
   const gun=new THREE.Mesh(
    new THREE.CylinderGeometry(.32,.32,1.7,12),
    material(0x228844)
   );
   gun.rotation.x=Math.PI/2;
   gun.position.set(x,1.1,-3);
   weapons.add(gun);
  }
 }
}
makeWeapons();

// AUTO MINIGUN ON CAR
const autoGun=new THREE.Group();
car.add(autoGun);
makeBox(autoGun,0,1.35,-2.8,1,.55,.7,0x333333);
for(const x of [-.2,0,.2]){
 const barrel=new THREE.Mesh(
  new THREE.CylinderGeometry(.06,.06,1.2,8),
  material(0xaaaaaa)
 );
 barrel.rotation.x=Math.PI/2;
 barrel.position.set(x,1.4,-3.35);
 autoGun.add(barrel);
}
autoGun.visible=false;

// SHOP
function openShop(){
 document.getElementById('shop').style.display='block';
}
function closeShop(){
 document.getElementById('shop').style.display='none';
}
function shopMessage(message){
 document.getElementById('shopMsg').textContent=message;
}
function selectGun(name){
 if(!owned[name]){
  shopMessage('Bạn chưa mua vũ khí này!');
  return;
 }
 currentGun=name;
 makeWeapons();
 const labels={
  laser:'⚡ LASER',
  minigun:'🔫 MINIGUN',
  flame:'🔥 PHUN LỬA',
  bazooka:'🚀 BAZOOKA'
 };
 document.getElementById('weapon').textContent=labels[name];
 shopMessage('Đã trang bị '+labels[name]);
}
function buyGun(name){
 const prices={minigun:1000,flame:2000,bazooka:5900};
 if(owned[name]){
  selectGun(name);
  return;
 }
 if(money<prices[name]){
  shopMessage('Chưa đủ tiền! Cần $'+prices[name]);
  return;
 }
 money-=prices[name];
 owned[name]=true;
 updateMoney();
 selectGun(name);
}
function buyCarGun(){
 if(carMinigun){
  shopMessage('Bạn đã sở hữu Minigun trước xe!');
  return;
 }
 if(money<2000){
  shopMessage('Cần $2000!');
  return;
 }
 money-=2000;
 carMinigun=true;
 autoGun.visible=true;
 updateMoney();
 shopMessage('Đã lắp Minigun tự động!');
}

// ROBOT
const robot=new THREE.Group();
scene.add(robot);
const robotParts={};

makeBox(robot,0,3.5,0,3,3,1.5,0x2255aa);
makeBox(robot,0,5.5,0,1.5,1.4,1.3,0xdddddd);
makeBox(robot,0,5.5,-.7,1,.2,.15,0x00ffff);

for(const x of [-1,1]){
 const arm=new THREE.Group();
 arm.position.set(x*2,4.2,0);
 makeBox(arm,0,-.7,0,1,1.8,1.1,0xe02222);
 makeBox(arm,0,-1.8,0,.8,.7,.8,0x555555);
 robot.add(arm);
 robotParts[x<0?'leftArm':'rightArm']=arm;

 const leg=new THREE.Group();
 leg.position.set(x*.8,2,0);
 makeBox(leg,0,-.8,0,.9,1.7,1,0x333333);
 makeBox(leg,0,-1.8,-.2,1.2,.5,1.6,0x222222);
 robot.add(leg);
 robotParts[x<0?'leftLeg':'rightLeg']=leg;
}
robot.visible=false;

// ROBOT SHOULDER CANNONS
const robotCannons=[];
for(const x of [-1.9,1.9]){
 const cannon=new THREE.Group();
 cannon.position.set(x,5,0);
 makeBox(cannon,0,0,0,.75,.7,.8,0x555555);
 const barrel=new THREE.Mesh(
  new THREE.CylinderGeometry(.16,.23,1.5,12),
  material(0x00ccff,0x006688)
 );
 barrel.rotation.x=Math.PI/2;
 barrel.position.z=-.9;
 cannon.add(barrel);
 robot.add(cannon);
 robotCannons.push(cannon);
}

// TRANSFORMER
function buyTransformer(){
 if(hasTransformer){
  transformRobot();
  return;
 }
 if(money<5000){
  shopMessage('Cần $5000!');
  return;
 }
 money-=5000;
 hasTransformer=true;
 updateMoney();
 transformRobot();
}
function transformRobot(){
 if(!hasTransformer)return;
 robotMode=!robotMode;
 car.visible=!robotMode;
 robot.visible=robotMode;
 if(robotMode){
  robot.position.copy(car.position);
  robot.rotation.y=angle;
  document.getElementById('weapon').textContent='🤖 ROBOT AUTO AIM';
  shopMessage('Robot đã biến hình!');
 }else{
  document.getElementById('weapon').textContent='🚗 CAR MODE';
  shopMessage('Đã trở lại thành xe!');
 }

// NPC
}
const npcs=[];
function spawnNPC(){
 const npc=new THREE.Group();
 makeBox(npc,0,1,0,.7,1,.4,0x3366ff);
 const head=new THREE.Mesh(
  new THREE.SphereGeometry(.3,12,12),
  material(0xffc99b)
 );
 head.position.y=1.8;
 npc.add(head);
 makeBox(npc,-.48,1,0,.2,.8,.2,0xffc99b);
 makeBox(npc,.48,1,0,.2,.8,.2,0xffc99b);
 const leftLeg=makeBox(npc,-.2,.4,0,.24,.8,.3,0x222244);
 const rightLeg=makeBox(npc,.2,.4,0,.24,.8,.3,0x222244);
 npc.userData={
  dir:Math.random()*Math.PI*2,
  phase:Math.random()*6,
  legs:[leftLeg,rightLeg]
 };
 npc.position.set((Math.random()-.5)*180,0,(Math.random()-.5)*180);
 scene.add(npc);
 npcs.push(npc);
}
for(let i=0;i<25;i++)spawnNPC();

// CONTROLS: PHONE + PC
const keys={
 left:false,right:false,gas:false,brake:false,fire:false
};
const pointerHolds={};

function holdButton(id,key){
 const el=document.getElementById(id);
 pointerHolds[key]=new Set();

 el.addEventListener('pointerdown',e=>{
  e.preventDefault();
  pointerHolds[key].add(e.pointerId);
  keys[key]=true;
  try{el.setPointerCapture(e.pointerId)}catch(err){}
 });
 function release(e){
  pointerHolds[key].delete(e.pointerId);
  keys[key]=pointerHolds[key].size>0;
 }
 el.addEventListener('pointerup',release);
 el.addEventListener('pointercancel',release);
 el.addEventListener('lostpointercapture',release);
}
holdButton('left','left');
holdButton('right','right');
holdButton('gas','gas');
holdButton('brake','brake');
holdButton('fire','fire');

const keyMap={
 KeyW:'gas',ArrowUp:'gas',
 KeyS:'brake',ArrowDown:'brake',
 KeyA:'left',ArrowLeft:'left',
 KeyD:'right',ArrowRight:'right',
 Space:'fire'
};

window.addEventListener('keydown',e=>{
 const action=keyMap[e.code];
 if(action){
  e.preventDefault();
  keys[action]=true;
 }
 if(e.repeat)return;
 if(e.code==='KeyC')third=!third;
 if(e.code==='KeyB'){
  const shop=document.getElementById('shop');
  shop.style.display=shop.style.display==='block'?'none':'block';
 }
 if(e.code==='KeyT')transformRobot();
});
window.addEventListener('keyup',e=>{
 const action=keyMap[e.code];
 if(action){
  e.preventDefault();
  keys[action]=false;
 }
});
window.addEventListener('blur',()=>{
 Object.keys(keys).forEach(k=>keys[k]=false);
 Object.keys(pointerHolds).forEach(k=>{
  pointerHolds[k].clear();
 });
});

// CAMERA BUTTON
document.getElementById('cam').addEventListener('click',()=>{
 third=!third;
});

// PROJECTILES AND EFFECTS
const shots=[];
const particles=[];
const explosions=[];
let lastShot=0,lastAuto=0,lastRobotShot=0;

function shoot(type,side=0){
 const colors={
  laser:0x00ffff,minigun:0xffdd66,
  flame:0xff5500,bazooka:0xffaa22,
  auto:0xffdd66
 };
 const projectile=new THREE.Mesh(
  new THREE.SphereGeometry(type==='bazooka'?.38:type==='flame'?.25:.18,8,8),
  new THREE.MeshBasicMaterial({color:colors[type]})
 );
 const offset=new THREE.Vector3(side*1.15,1.1,-3);
 offset.applyAxisAngle(new THREE.Vector3(0,1,0),angle);
 const player=robotMode?robot:car;
 projectile.position.copy(player.position).add(offset);
 scene.add(projectile);
 shots.push(projectile);
 projectile.userData={
  life:0,
  type,
  velocity:type==='bazooka'?1.1:type==='flame'?.8:2.3
 };
}

// SPARKLE EFFECT
function sparkle(position,color){
 for(let i=0;i<7;i++){
  const particle=new THREE.Mesh(
   new THREE.SphereGeometry(.13,6,6),
   new THREE.MeshBasicMaterial({color})
  );
  particle.position.copy(position);
  particle.userData={
   life:0,
   velocity:new THREE.Vector3(
    (Math.random()-.5)*.15,
    Math.random()*.12,
    (Math.random()-.5)*.15
   )
  };
  scene.add(particle);
  particles.push(particle);
 }
}

// BAZOOKA CARTOON EXPLOSION
function createExplosion(position){
 const group=new THREE.Group();
 group.position.copy(position);
 scene.add(group);

 const sphere=new THREE.Mesh(
  new THREE.SphereGeometry(1,20,16),
  new THREE.MeshBasicMaterial({
   color:0xff6600,transparent:true,opacity:.6,depthWrite:false
  })
 );
 group.add(sphere);

 const ring=new THREE.Mesh(
  new THREE.TorusGeometry(1,.07,8,32),
  new THREE.MeshBasicMaterial({
   color:0xffdd55,transparent:true,opacity:1
  })
 );
 ring.rotation.x=Math.PI/2;
 group.add(ring);

 explosions.push({group,sphere,ring,life:0});
 sparkle(position,0xffaa22);
 sparkle(position,0xff5500);
}

// NPC REWARD
function hitNPC(npc,type){
 const rewards={
  laser:50,minigun:50,flame:75,
  bazooka:100,auto:50,robot:75
 };
 addMoney(rewards[type]||50);
 const color=type==='flame'?0xff5500:
  type==='bazooka'?0xffaa22:0x00ffff;
 sparkle(npc.position,color);
 npc.position.set(
  (Math.random()-.5)*180,0,(Math.random()-.5)*180
 );
}

// BLAST AREA
function blastNPCs(center){
 const radius=8;
 const impacted=npcs.filter(npc=>
  npc.position.distanceTo(center)<radius
 );
 for(const npc of impacted){
  hitNPC(npc,'bazooka');
 }
}

// ROBOT AUTO AIM
function robotAutoAim(){
 if(!robotMode)return;
 let nearest=null;
 let bestDistance=100;

 for(const npc of npcs){
  const distance=npc.position.distanceTo(robot.position);
  if(distance<bestDistance){
   bestDistance=distance;
   nearest=npc;
  }
 }
 document.getElementById('target').textContent=
  nearest?'🎯 NPC gần nhất: '+bestDistance.toFixed(1)+'m':
  '🎯 Không có NPC gần';

 if(!nearest)return;

 const target=nearest.position.clone();
 target.y=1.2;

 for(const cannon of robotCannons){
  const localTarget=robot.worldToLocal(target.clone());
  cannon.lookAt(localTarget);
 }

 if(performance.now()-lastRobotShot>650){
  for(const cannon of robotCannons){
   const origin=new THREE.Vector3();
   cannon.getWorldPosition(origin);
   const direction=target.clone().sub(origin).normalize();

   const bolt=new THREE.Mesh(
    new THREE.SphereGeometry(.22,10,10),
    new THREE.MeshBasicMaterial({color:0x00ffff})
   );
   bolt.position.copy(origin);
   scene.add(bolt);
   shots.push(bolt);
   bolt.userData={
    life:0,type:'robot',velocity:1.5,direction
   };
  }
  lastRobotShot=performance.now();
 }
}

// GAME LOOP
function animate(){
 requestAnimationFrame(animate);

 // MOVEMENT
 if(keys.gas)speed=Math.min(speed+.018,.65);
 else if(keys.brake)speed=Math.max(speed-.035,-.2);
 else speed*=.985;

 if(keys.left)angle+=.035;
 if(keys.right)angle-=.035;

 const player=robotMode?robot:car;
 player.rotation.y=angle;
 player.position.x-=Math.sin(angle)*speed;
 player.position.z-=Math.cos(angle)*speed;

 // ROBOT WALK
 if(robotMode){
  const walk=Math.sin(performance.now()*.012)*.35;
  robotParts.leftLeg.rotation.x=walk;
  robotParts.rightLeg.rotation.x=-walk;
  robotParts.leftArm.rotation.x=-walk*.7;
  robotParts.rightArm.rotation.x=walk*.7;
  robotAutoAim();
 }else{
  document.getElementById('target').textContent='🎯 Chế độ xe';
 }

 // NPC WALK AND COLLISION
 for(const npc of npcs){
  npc.position.x+=Math.sin(npc.userData.dir)*.035;
  npc.position.z+=Math.cos(npc.userData.dir)*.035;
  npc.userData.phase+=.12;
  npc.userData.legs[0].rotation.x=Math.sin(npc.userData.phase)*.45;
  npc.userData.legs[1].rotation.x=-Math.sin(npc.userData.phase)*.45;

  if(Math.random()<.008){
   npc.userData.dir=Math.random()*Math.PI*2;
  }

  if(npc.position.distanceTo(player.position)<3){
   addMoney(100);
   npc.position.set(
    (Math.random()-.5)*180,0,(Math.random()-.5)*180
   );
  }
 }

 // MANUAL SHOOTING
 const delay={
  laser:350,minigun:100,flame:80,bazooka:900
 }[currentGun];

 if(keys.fire&&!robotMode&&performance.now()-lastShot>delay){
  shoot(currentGun,-1);
  shoot(currentGun,1);
  lastShot=performance.now();
 }

 // AUTO CAR MINIGUN
 if(carMinigun&&!robotMode&&performance.now()-lastAuto>180){
  shoot('auto',0);
  lastAuto=performance.now();
 }

 // PROJECTILE MOVEMENT AND HITS
 for(let i=shots.length-1;i>=0;i--){
  const p=shots[i];

  if(p.userData.type==='robot'){
   p.position.addScaledVector(
    p.userData.direction,p.userData.velocity
   );
  }else{
   p.position.x-=Math.sin(angle)*p.userData.velocity;
   p.position.z-=Math.cos(angle)*p.userData.velocity;
  }
  p.userData.life++;

  let hit=false;

  for(const npc of npcs){
   const target=npc.position.clone();
   target.y=1;
   const range=p.userData.type==='bazooka'?4:
    p.userData.type==='flame'?2.5:1.4;

   if(p.position.distanceTo(target)<range){
    if(p.userData.type==='bazooka'){
     const impact=p.position.clone();
     createExplosion(impact);
     blastNPCs(impact);
    }else{
     hitNPC(npc,p.userData.type);
    }
    hit=true;
    break;
   }
  }

  if(p.userData.type==='flame'&&p.userData.life%3===0){
   sparkle(p.position,0xff6600);
  }

  if(hit||p.userData.life>100){
   scene.remove(p);
   p.geometry.dispose();
   p.material.dispose();
   shots.splice(i,1);
  }
 }

 // EXPLOSION ANIMATION
 for(let i=explosions.length-1;i>=0;i--){
  const ex=explosions[i];
  ex.life++;
  const t=ex.life/24;
  const scale=1+t*7;
  ex.group.scale.setScalar(scale);
  ex.sphere.material.opacity=.6*(1-t);
  ex.ring.material.opacity=1-t;

  if(ex.life>=24){
   scene.remove(ex.group);
   ex.group.traverse(obj=>{
    if(obj.material)obj.material.dispose();
    if(obj.geometry)obj.geometry.dispose();
   });
   explosions.splice(i,1);
  }
 }

 // PARTICLES
 for(let i=particles.length-1;i>=0;i--){
  const p=particles[i];
  p.position.add(p.userData.velocity);
  p.userData.life++;
  if(p.userData.life>18){
   scene.remove(p);
   p.geometry.dispose();
   p.material.dispose();
   particles.splice(i,1);
  }
 }

 // CAMERA
 if(third){
  const offset=new THREE.Vector3(
   0,robotMode?10:7,robotMode?17:12
  );
  offset.applyAxisAngle(new THREE.Vector3(0,1,0),angle);
  camera.position.copy(player.position).add(offset);
  camera.lookAt(
   player.position.x,
   player.position.y+(robotMode?3:0),
   player.position.z
  );
 }else{
  camera.position.set(
   player.position.x,
   player.position.y+2,
   player.position.z
  );
  camera.lookAt(
   player.position.x-Math.sin(angle)*12,
   1,
   player.position.z-Math.cos(angle)*12
  );
 }

 document.getElementById('speed').textContent=
  Math.round(Math.abs(speed)*100)+' KM/H';

 renderer.render(scene,camera);
}
animate
