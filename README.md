<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="utf-8" />
<title>3D KI Simulation — Procedural Charakter Preview</title>
<meta name="viewport" content="width=device-width,initial-scale=1" />
<style>
  html,body{height:100%;margin:0;background:#111;color:#eee;font-family:Helvetica,Arial,sans-serif}
  #overlay{
    position: absolute; right: 12px; top: 12px;
    width: 380px; max-width: calc(100% - 24px);
    background: linear-gradient(180deg, rgba(30,30,30,0.9), rgba(10,10,10,0.75));
    border-radius:10px;padding:12px;box-shadow:0 8px 30px rgba(0,0,0,0.6);
  }
  #title{font-weight:700;margin-bottom:6px}
  #subtitle{font-size:13px;color:#bbb;margin-bottom:10px}
  #chatbox{display:flex;gap:8px}
  #command{flex:1;padding:10px 12px;border-radius:8px;border:1px solid rgba(255,255,255,0.06);background:rgba(0,0,0,0.4);color:#fff}
  #sendBtn{padding:10px 12px;border-radius:8px;border:none;background:#3a8;color:white;cursor:pointer;font-weight:700}
  #history{margin-top:10px;max-height:220px;overflow:auto;font-size:13px;border-top:1px dashed rgba(255,255,255,0.03);padding-top:8px}
  .entry{margin-bottom:8px}.entry .user{color:#cfe;font-weight:600}.entry .ai{color:#9cf;font-size:12px;margin-top:2px}
  .small{font-size:12px;color:#9aa;margin-top:6px}
  @media(max-width:520px){#overlay{left:12px;right:12px;width:auto}}
</style>
</head>
<body>
  <div id="overlay" role="region" aria-label="Chat Steuerung">
    <div id="title">3D KI Simulation — Charakter Vorschau</div>
    <div id="subtitle">Realistisch-stilisierter weiblicher Charakter (25), Badebekleidung — Vorschau (procedural)</div>

    <div id="chatbox">
      <input id="command" placeholder="Befehl eingeben… (z. B. 'setz dich aufs Sofa')" aria-label="Befehl" />
      <button id="sendBtn">Senden</button>
    </div>

    <div id="history" aria-live="polite"></div>
    <div class="small">Hinweis: Dies ist eine sofortige Vorschau. Für fotorealistische Models kannst du später ein GLB importieren.</div>
  </div>

  <!-- Three.js -->
  <script src="https://cdn.jsdelivr.net/npm/three@0.159.0/build/three.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.159.0/examples/js/controls/OrbitControls.js"></script>

<script>
/* -----------------------
   Scene & Renderer Setup
   ----------------------- */
let scene, camera, renderer, controls;
let proceduralChar = null;
const clock = new THREE.Clock();

// Movement/animation states
let moveState = null; // {from, to, duration, elapsed, onComplete}
let rotateState = null; // {fromY, toY, duration, elapsed}
let sitState = null; // {targetY, duration, elapsed, onComplete}

init();
animate();

function init(){
  scene = new THREE.Scene();
  scene.background = new THREE.Color(0x2b2b2b);

  camera = new THREE.PerspectiveCamera(60, window.innerWidth/window.innerHeight, 0.1, 1000);
  camera.position.set(0, 1.8, 6);

  renderer = new THREE.WebGLRenderer({ antialias:true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.setPixelRatio(Math.min(window.devicePixelRatio,2));
  document.body.appendChild(renderer.domElement);

  controls = new THREE.OrbitControls(camera, renderer.domElement);
  controls.target.set(0,1,0);
  controls.update();

  // Lights
  const dir = new THREE.DirectionalLight(0xffffff, 0.95);
  dir.position.set(5,10,6);
  scene.add(dir);
  scene.add(new THREE.AmbientLight(0x666666));

  // Ground
  const ground = new THREE.Mesh(
    new THREE.PlaneGeometry(40,40),
    new THREE.MeshPhongMaterial({ color:0x111111 })
  );
  ground.rotation.x = -Math.PI/2;
  scene.add(ground);

  // Simple stylized room elements
  createRoom();

  // create procedural character
  proceduralChar = createProceduralCharacter();
  proceduralChar.position.set(0, 0, 0);
  scene.add(proceduralChar);

  // markers (sofa, tisch, stuhl, fenster)
  createInteractionMarkers();

  // input
  const input = document.getElementById('command');
  document.getElementById('sendBtn').addEventListener('click', onSend);
  input.addEventListener('keydown', e => { if (e.key === 'Enter') onSend(); });

  window.addEventListener('resize', onResize);
}

/* -----------------------
   Room and Markers
   ----------------------- */
function createRoom(){
  // walls
  const wallMat = new THREE.MeshPhongMaterial({ color:0x8b8b8b });
  const back = new THREE.Mesh(new THREE.BoxGeometry(20,5,0.2), wallMat);
  back.position.set(0,2.5,-10); scene.add(back);
  const left = new THREE.Mesh(new THREE.BoxGeometry(0.2,5,20), wallMat);
  left.position.set(-10,2.5,0); scene.add(left);
  const right = new THREE.Mesh(new THREE.BoxGeometry(0.2,5,20), wallMat);
  right.position.set(10,2.5,0); scene.add(right);

  // table
  const table = new THREE.Mesh(new THREE.BoxGeometry(2,0.12,1), new THREE.MeshPhongMaterial({ color:0x5a3721 }));
  table.position.set(1.8,0.6,0.6); scene.add(table);

  // sofa (visually matches target)
  const sofa = new THREE.Mesh(new THREE.BoxGeometry(3,1,1), new THREE.MeshPhongMaterial({ color:0x226688 }));
  sofa.position.set(-3,0.5,1); sofa.name = "sofa"; scene.add(sofa);
}

function createInteractionMarkers(){
  const group = new THREE.Group(); group.name = "interactionTargets";
  const create = (name,x,z) => {
    const marker = new THREE.Mesh(new THREE.BoxGeometry(0.6,0.02,0.6), new THREE.MeshStandardMaterial({ color:0x444444 }));
    marker.position.set(x,0.01,z);
    marker.userData.targetName = name.toLowerCase();
    // label
    const canvas = document.createElement('canvas'); canvas.width=256; canvas.height=64;
    const ctx = canvas.getContext('2d'); ctx.fillStyle='rgba(0,0,0,0.6)'; ctx.fillRect(0,0,256,64);
    ctx.fillStyle='#fff'; ctx.font='22px sans-serif'; ctx.fillText(name,12,40);
    const tex = new THREE.CanvasTexture(canvas);
    const sprite = new THREE.Sprite(new THREE.SpriteMaterial({ map:tex }));
    sprite.scale.set(1.6,0.4,1); sprite.position.set(x,0.45,z);
    group.add(marker); group.add(sprite);
  };
  create("Sofa",-3,1); create("Tisch",1.8,0.6); create("Stuhl",1.8,-0.8); create("Fenster",-3.2,2.0);
  scene.add(group);
}

/* -----------------------
   Procedural Character
   ----------------------- */
function createProceduralCharacter(){
  const g = new THREE.Group();
  g.name = "proceduralCharacter";

  // Materials
  const skinMat = new THREE.MeshStandardMaterial({ color: 0xffd4be, roughness:0.7, metalness:0 });
  const hairMat = new THREE.MeshStandardMaterial({ color: 0x2b1b0b, roughness:0.6 });
  const suitMat = new THREE.MeshStandardMaterial({ color: 0xd93b6b, roughness:0.5, metalness:0.1 });

  // Torso (approx)
  const torso = new THREE.Mesh(new THREE.CapsuleGeometry(0.28, 0.7, 6, 12), skinMat);
  torso.scale.set(1,1,1);
  torso.position.set(0,1.05,0);
  g.add(torso);

  // Hips / waist (slightly narrower)
  // Head
  const head = new THREE.Mesh(new THREE.SphereGeometry(0.27, 32, 24), skinMat);
  head.position.set(0,1.8,0);
  g.add(head);

  // Hair (simple hood style)
  const hair = new THREE.Mesh(new THREE.SphereGeometry(0.29, 32, 24), hairMat);
  hair.position.set(0,1.82,0); hair.scale.set(1.02,0.95,1.05);
  g.add(hair);

  // Arms
  const upperArmL = new THREE.Mesh(new THREE.CylinderGeometry(0.08,0.09,0.5,12), skinMat);
  upperArmL.position.set(-0.45,1.25,0); upperArmL.rotation.z = Math.PI/8; g.add(upperArmL);
  const upperArmR = upperArmL.clone(); upperArmR.position.set(0.45,1.25,0); upperArmR.rotation.z = -Math.PI/8; g.add(upperArmR);

  // Legs
  const legL = new THREE.Mesh(new THREE.CylinderGeometry(0.11,0.12,0.9,12), skinMat);
  legL.position.set(-0.16,0.45,0); g.add(legL);
  const legR = legL.clone(); legR.position.set(0.16,0.45,0); g.add(legR);

  // Simple Swimwear — upper piece and lower piece
  const suitTop = new THREE.Mesh(new THREE.BoxGeometry(0.6,0.3,0.35), suitMat);
  suitTop.position.set(0,1.28,0.18); suitTop.rotation.x = -0.15; g.add(suitTop);

  const suitBottom = new THREE.Mesh(new THREE.BoxGeometry(0.45,0.2,0.35), suitMat);
  suitBottom.position.set(0,0.95,0.18); g.add(suitBottom);

  // slight neck
  const neck = new THREE.Mesh(new THREE.CylinderGeometry(0.10,0.10,0.18,12), skinMat);
  neck.position.set(0,1.6,0); g.add(neck);

  // simple facial suggestion (eyes)
  const eyeMat = new THREE.MeshStandardMaterial({ color:0x111111, metalness:0.1 });
  const eyeL = new THREE.Mesh(new THREE.SphereGeometry(0.03,12,8), eyeMat);
  eyeL.position.set(-0.08,1.83,0.24); g.add(eyeL);
  const eyeR = eyeL.clone(); eyeR.position.set(0.08,1.83,0.24); g.add(eyeR);

  // subtle default pose
  g.userData = { seated: false, height: 0 };

  return g;
}

/* -----------------------
   Chat / Interpretation
   ----------------------- */
const historyEl = document.getElementById('history');
function addHistory(user, ai){
  const e = document.createElement('div'); e.className='entry';
  e.innerHTML = `<div class="user">Du: ${escapeHtml(user)}</div><div class="ai">Aktion: ${escapeHtml(ai)}</div>`;
  historyEl.prepend(e);
}
function escapeHtml(s){ return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }

function onSend(){
  const input = document.getElementById('command'); const raw = input.value.trim(); if(!raw) return; input.value='';
  const intent = interpretCommand(raw);
  addHistory(raw, JSON.stringify(intent));
  executeIntent(intent);
}

function interpretCommand(text){
  const t = text.toLowerCase();
  if (/\b(setz|sitz|setz dich|setz dich auf|setz dich aufs?)\b/i.test(t)) {
    const m = t.match(/\b(sofa|stuhl|sessel|tisch|fenster)\b/);
    return { action:'sit', target: m ? m[1] : 'sofa' };
  }
  if (/\b(aufstehen|steh auf|aufstehen bitte|steh)\b/i.test(t)) return { action:'stand' };
  let m = t.match(/(dreh|drehe).*(links|rechts)/i);
  if (m) {
    const dir = /links/i.test(m[2]) ? 'left' : 'right';
    const degMatch = t.match(/(\d+)\s*°|(\d+)\s*grad/);
    const deg = degMatch ? parseInt(degMatch[1]||degMatch[2]) : 90;
    return { action:'rotate', dir, degrees:deg };
  }
  m = t.match(/\b(geh|lauf|move|geh zum|geh zu|geh nach)\b(.*)/i);
  if (m) {
    const named = m[2].match(/\b(sofa|tisch|stuhl|fenster)\b/);
    if (named) return { action:'goto', target: named[1] };
    if (/\b(vor|vorwärts|vorne)\b/i.test(m[2])) return { action:'move', dir:'forward', distance: parseDistance(m[2])||1 };
    return { action:'move', dir:'forward', distance:1 };
  }
  if (/\b(zeig|face|schau|blick)\b/i.test(t)) {
    const nm = t.match(/\b(sofa|tisch|stuhl|fenster)\b/);
    if (nm) return { action:'face', target: nm[1] };
  }
  return { action:'unknown', raw:text };
}

function parseDistance(s){
  const m = s.match(/(\d+(\,\d+)?|\d+\.\d+)\s*(m|meter)?/i);
  if (m) return parseFloat(m[1].replace(',','.'));
  return null;
}

/* -----------------------
   Execute Intents
   ----------------------- */
function executeIntent(intent){
  switch(intent.action){
    case 'sit': handleSit(intent); break;
    case 'stand': handleStand(); break;
    case 'rotate': handleRotate(intent.dir, intent.degrees); break;
    case 'move': handleMoveRelative(intent.dir || 'forward', intent.distance || 1); break;
    case 'goto': handleGoto(intent.target); break;
    case 'face': handleFace(intent.target); break;
    case 'unknown': addHistory('System','Befehl nicht erkannt. Beispiele: "setz dich aufs Sofa", "dreh dich 90° rechts"'); break;
  }
}

function handleSit(intent){
  const target = findTargetByName(intent.target || 'sofa');
  if (target) {
    // move in front of target then lower y to simulate sitting
    const desired = target.position.clone();
    desired.z += 0.55; // offset in front
    smoothMoveTo(desired, 0.9, () => {
      // start sit animation (lower Y)
      startSitTransition(true);
    });
  } else {
    startSitTransition(true);
  }
}

function handleStand(){
  startSitTransition(false);
}

function handleRotate(dir, deg){
  if (!proceduralChar) return;
  const sign = dir === 'left' ? 1 : -1;
  const fromY = proceduralChar.rotation.y;
  const toY = fromY + sign * THREE.MathUtils.degToRad(deg || 90);
  rotateState = { fromY, toY, duration: 0.8, elapsed: 0 };
}

function handleMoveRelative(dir, distance){
  if (!proceduralChar) return;
  const vec = new THREE.Vector3();
  switch(dir){
    case 'forward': vec.set(0,0,-1); break;
    case 'back': vec.set(0,0,1); break;
    case 'left': vec.set(-1,0,0); break;
    case 'right': vec.set(1,0,0); break;
    default: vec.set(0,0,-1);
  }
  vec.applyQuaternion(proceduralChar.quaternion);
  const from = proceduralChar.position.clone();
  const to = from.clone().addScaledVector(vec, distance);
  smoothMove(from, to, Math.min(2, 0.6 + distance*0.5));
}

function handleGoto(name){
  const found = findTargetByName(name || 'sofa');
  if (found) {
    const desired = found.position.clone();
    desired.z += 0.55;
    smoothMoveTo(desired, 1.0, () => {
      if (/sofa|stuhl|sessel/i.test(name)) startSitTransition(true);
    });
  } else {
    addHistory('System','Ziel nicht gefunden: ' + name);
  }
}

function handleFace(name){
  const found = findTargetByName(name);
  if (!found) { addHistory('System','Ziel nicht gefunden: ' + name); return; }
  const vec = found.position.clone().sub(proceduralChar.position);
  const yaw = Math.atan2(vec.x, -vec.z);
  rotateState = { fromY: proceduralChar.rotation.y, toY: yaw, duration: 0.8, elapsed: 0 };
}

/* -----------------------
   Movement helpers
   ----------------------- */
function smoothMove(from, to, duration=1.0, onComplete){
  moveState = { from: from.clone(), to: to.clone(), duration, elapsed: 0, onComplete };
}
function smoothMoveTo(toVec3, duration=1.0, onComplete){
  if (!proceduralChar) return;
  smoothMove(proceduralChar.position.clone(), toVec3.clone(), duration, onComplete);
}
function startSitTransition(sit){
  // sit: lower character by 0.5 units gently; stand: raise to y=0
  if (!proceduralChar) return;
  if (sit) {
    const targetY = 0.0; // slight lowering, because character origin at ground
    sitState = { targetY, duration: 0.6, elapsed: 0, onComplete: () => { proceduralChar.userData.seated=true; addHistory('System','Sitzposition erreicht'); } };
  } else {
    const targetY = 0;
    sitState = { targetY, duration: 0.6, elapsed: 0, onComplete: () => { proceduralChar.userData.seated=false; addHistory('System','Standposition erreicht'); } };
  }
}

/* -----------------------
   Find targets
   ----------------------- */
function findTargetByName(name){
  if (!name) return null;
  const lower = name.toLowerCase();
  const group = scene.getObjectByName("interactionTargets");
  if (group) {
    let found = null;
    group.traverse(n => {
      if (found) return;
      if (n.userData && n.userData.targetName === lower) found = n;
    });
    if (found) {
      return { position: found.position.clone(), quaternion: found.quaternion.clone(), node: found };
    }
  }
  // try by object name
  let found = null;
  scene.traverse(n => {
    if (found) return;
    if (n.name && n.name.toLowerCase().includes(lower)) found = n;
  });
  if (found) return { position: found.getWorldPosition(new THREE.Vector3()), quaternion: found.getWorldQuaternion(new THREE.Quaternion()), node: found };
  return null;
}

/* -----------------------
   Animation Loop
   ----------------------- */
function animate(){
  requestAnimationFrame(animate);
  const delta = clock.getDelta();

  // update movement
  if (moveState && proceduralChar) {
    moveState.elapsed += delta;
    const t = Math.min(moveState.elapsed / moveState.duration, 1);
    const tt = t*t*(3-2*t);
    proceduralChar.position.lerpVectors(moveState.from, moveState.to, tt);
    // face movement
    const dir = moveState.to.clone().sub(moveState.from);
    if (dir.lengthSq()>0.0001) {
      const yaw = Math.atan2(dir.x, -dir.z);
      proceduralChar.rotation.y = THREE.MathUtils.lerp(proceduralChar.rotation.y, yaw, 0.08);
    }
    if (t>=1){ const oc = moveState.onComplete; moveState=null; if(oc)oc(); }
  }

  // update rotation
  if (rotateState && proceduralChar) {
    rotateState.elapsed += delta;
    const t = Math.min(rotateState.elapsed / rotateState.duration, 1);
    const tt = t*t*(3-2*t);
    proceduralChar.rotation.y = THREE.MathUtils.lerp(rotateState.fromY, rotateState.toY, tt);
    if (t>=1) rotateState=null;
  }

  // sit transition (we approximate by slightly changing scale/position)
  if (sitState && proceduralChar) {
    sitState.elapsed += delta;
    const t = Math.min(sitState.elapsed / sitState.duration, 1);
    const tt = t*t*(3-2*t);
    // targetY is 0 (ground). We simulate sitting by tilting upper body (rotate x) and lowering slightly
    // For simplicity: lower overall group by 0.28 units when seated
    const seatOffset = proceduralChar.userData.seated ? 0 : -0.28;
    const currentOffset = THREE.MathUtils.lerp(proceduralChar.userData.height || 0, sitState.targetY + seatOffset, tt);
    proceduralChar.position.y = currentOffset;
    if (t>=1){ const oc = sitState.onComplete; proceduralChar.userData.height = proceduralChar.position.y; sitState=null; if(oc)oc(); }
  }

  renderer.render(scene, camera);
}

/* -----------------------
   Utilities
   ----------------------- */
function onResize(){ camera.aspect = window.innerWidth/window.innerHeight; camera.updateProjectionMatrix(); renderer.setSize(window.innerWidth,window.innerHeight); }

function addHistory(user, ai){ const e=document.createElement('div'); e.className='entry'; e.innerHTML=`<div class="user">${escapeHtml(user)}</div><div class="ai">${escapeHtml(ai)}</div>`; historyEl.prepend(e); }
function escapeHtml(s){ return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }

</script>
</body>
</html>
