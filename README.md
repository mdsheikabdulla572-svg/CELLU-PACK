# CELLU-PACK
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CELLUPACK | CELLULOSE</title>

<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#edf5f7;color:#183b45}

header{
background:linear-gradient(120deg,#123c35,#167b76);
color:white;padding:25px 7%;
}
.logo{font-size:32px;font-weight:900;letter-spacing:3px}
.logo span{color:#a9f3d5}
header p{margin-top:8px}

.hero{
padding:35px 7%;
display:grid;
grid-template-columns:1fr 1.3fr;
gap:25px;align-items:center;
}
h1{font-size:40px;margin-bottom:15px}
h1 span{color:#168c91}
.description{line-height:1.7;color:#58717b}

.material{
display:inline-block;background:#d5f3e8;
color:#08735b;padding:13px 18px;
border-radius:10px;margin:20px 0;
font-weight:bold;letter-spacing:2px;
}

.viewer{
background:white;border-radius:22px;
overflow:hidden;box-shadow:0 10px 35px #173e4920;
}
#scene{width:100%;height:420px}

.material-labels{
background:#fff;padding:20px;
border-top:1px solid #e2eeee;
}
.material-labels h3{
color:#176b60;margin-bottom:12px;
font-size:17px;
}
.material-labels p{
font-size:13px;font-weight:bold;
margin:11px 0;color:#40545a;
display:flex;align-items:center;
}
.dot{
width:15px;height:15px;border-radius:50%;
display:inline-block;margin-right:10px;
flex-shrink:0;
}
.green{background:#91d6ad}
.dark{background:#167b62}
.blue{background:#66c6e8}
.purple{background:#b89be8}
.gold{background:#ffc857}

.controls{
padding:22px;background:white;
border-radius:18px;margin:20px 7%;
box-shadow:0 5px 20px #173e4912;
}
.control{margin:15px 0}
label{display:block;font-weight:bold;margin-bottom:8px}
input,select{
width:100%;padding:11px;
border:1px solid #c5d8df;border-radius:8px;
}
button{
background:#147c70;color:white;border:0;
padding:12px 16px;border-radius:9px;
margin:5px 4px 0 0;cursor:pointer;
}
button:hover{background:#0b514a}

.features{
padding:20px 7% 40px;
display:grid;grid-template-columns:repeat(3,1fr);
gap:15px;
}
.feature{
background:white;padding:22px;
border-radius:15px;border-top:5px solid #21a78c;
}
.feature h3{margin-bottom:10px;color:#147c70}
.feature p{line-height:1.6;color:#647780}

footer{
background:#123c35;color:white;
text-align:center;padding:25px;line-height:1.8;
}

@media(max-width:750px){
.hero{grid-template-columns:1fr}
.features{grid-template-columns:1fr}
h1{font-size:32px}
}
</style>
</head>

<body>

<header>
<div class="logo">CELLU<span>PACK</span></div>
<p>Advanced Sustainable Packaging Concept</p>
</header>

<section class="hero">

<div>
<h1>Packaging Innovation<br>With <span>Cellulose</span></h1>

<p class="description">
CELLUPACK is a conceptual multipurpose packaging
system based on bacterial cellulose, designed
with protective cushioning and customized tray structures.
</p>

<div class="material">MATERIAL : CELLULOSE</div>

<p><b>Product:</b> Protective Packaging Tray</p>
<p><b>Material:</b> Bacterial Cellulose</p>
<p><b>Design:</b> Porous Cushioning</p>
</div>

<div class="viewer">

<div id="scene"></div>

<div class="material-labels">
<h3>CELLUPACK - MATERIAL IDENTIFICATION</h3>

<p><span class="dot green"></span> CELLULOSE BASE TRAY</p>
<p><span class="dot dark"></span> CELLULOSE OUTER WALL</p>
<p><span class="dot blue"></span> POROUS CUSHIONING</p>
<p><span class="dot purple"></span> INNER PROTECTIVE LAYER</p>
<p><span class="dot gold"></span> PROTECTED SAMPLE</p>

</div>
</div>

</section>

<div class="controls">

<h2>3D Design Customization</h2>

<div class="control">
<label>Tray Shape</label>
<select id="shape">
<option value="round">Rounded Tray</option>
<option value="circle">Circular Tray</option>
<option value="hex">Hexagonal Tray</option>
</select>
</div>

<div class="control">
<label>Cushioning Density</label>
<input type="range" id="pores" min="4" max="14" value="9">
</div>

<div class="control">
<label>Wall Height</label>
<input type="range" id="height" min="1" max="5" value="2">
</div>

<button onclick="toggleExplode()">Exploded View</button>
<button onclick="resetCamera()">Reset View</button>
<button onclick="downloadSummary()">Download Details</button>

</div>

<section class="features">

<div class="feature">
<h3>01. CELLULOSE</h3>
<p>Proposed biomaterial for developing sustainable packaging concepts.</p>
</div>

<div class="feature">
<h3>02. MULTIPURPOSE</h3>
<p>Custom-designed protective tray with cushioning-inspired structure.</p>
</div>

<div class="feature">
<h3>03. ECO DESIGN</h3>
<p>Concept focused on exploring alternatives to conventional packaging.</p>
</div>

</section>

<footer>
<h2>CELLUPACK</h2>
<p>Bacterial Cellulose-Based Multipurpose Packaging System</p>
<p>Biotechnology Student Project | 3D Concept Prototype</p>
</footer>

<script type="importmap">
{
"imports":{
"three":"https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
"three/addons/":"https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/"
}
}
</script>

<script type="module">

import * as THREE from 'three';
import {OrbitControls} from 'three/addons/controls/OrbitControls.js';

const container=document.getElementById('scene');

const scene=new THREE.Scene();
scene.background=new THREE.Color(0xeaf5f8);

const camera=new THREE.PerspectiveCamera(
45,container.clientWidth/420,0.1,100
);
camera.position.set(7,7,9);

const renderer=new THREE.WebGLRenderer({antialias:true});
renderer.setSize(container.clientWidth,420);
renderer.setPixelRatio(Math.min(devicePixelRatio,2));
renderer.shadowMap.enabled=true;
container.appendChild(renderer.domElement);

const controls=new OrbitControls(camera,renderer.domElement);
controls.enableDamping=true;

scene.add(new THREE.HemisphereLight(0xffffff,0x718c91,2));

const light=new THREE.DirectionalLight(0xffffff,2.5);
light.position.set(5,10,7);
light.castShadow=true;
scene.add(light);

const trayMaterial=new THREE.MeshStandardMaterial({
color:0x91d6ad,roughness:0.8
});

const wallMaterial=new THREE.MeshStandardMaterial({
color:0x167b62,roughness:0.7
});

const cushionMaterial=new THREE.MeshStandardMaterial({
color:0x66c6e8,roughness:0.6
});

const innerMaterial=new THREE.MeshStandardMaterial({
color:0xb89be8,roughness:0.7
});

const productMaterial=new THREE.MeshStandardMaterial({
color:0xffc857,roughness:0.35
});

const group=new THREE.Group();
scene.add(group);

const trayGroup=new THREE.Group();
const cushionGroup=new THREE.Group();
const itemGroup=new THREE.Group();

group.add(trayGroup,cushionGroup,itemGroup);

let exploded=false;

function clearGroup(g){
while(g.children.length){
const obj=g.children.pop();
if(obj.geometry)obj.geometry.dispose();
}
}

function addBox(g,w,h,d,x,y,z,material){
const mesh=new THREE.Mesh(
new THREE.BoxGeometry(w,h,d),material
);
mesh.position.set(x,y,z);
mesh.castShadow=true;
mesh.receiveShadow=true;
g.add(mesh);
return mesh;
}

function createTray(){

clearGroup(trayGroup);
clearGroup(cushionGroup);
clearGroup(itemGroup);

const shape=document.getElementById('shape').value;
const wall=Number(document.getElementById('height').value);
const density=Number(document.getElementById('pores').value);

addBox(trayGroup,5,0.3,4,0,0,0,trayMaterial);

const h=0.5+wall*0.18;

if(shape==='round'){

addBox(trayGroup,5,h,0.25,0,h/2,-1.85,wallMaterial);
addBox(trayGroup,5,h,0.25,0,h/2,1.85,wallMaterial);
addBox(trayGroup,0.25,h,3.7,-2.4,h/2,0,wallMaterial);
addBox(trayGroup,0.25,h,3.7,2.4,h/2,0,wallMaterial);

}else if(shape==='circle'){

for(let i=0;i<32;i++){
const a=i*Math.PI*2/32;
const m=addBox(
trayGroup,0.48,h,0.25,
2.1*Math.cos(a),h/2,1.65*Math.sin(a),
wallMaterial
);
m.rotation.y=-a;
}

}else{

for(let i=0;i<6;i++){
const a=i*Math.PI/3;
const m=addBox(
trayGroup,2.3,h,0.22,
1.4*Math.cos(a),h/2,1.2*Math.sin(a),
wallMaterial
);
m.rotation.y=-a;
}

}

// BLUE: Porous cushioning
for(let i=0;i<density;i++){
for(let j=0;j<5;j++){

const pore=new THREE.Mesh(
new THREE.TorusGeometry(0.12,0.045,8,18),
cushionMaterial
);

pore.position.set(
-1.8+i*3.6/Math.max(density-1,1),
0.22,
-1.3+j*0.65
);

pore.rotation.x=Math.PI/2;
cushionGroup.add(pore);
}
}

// PURPLE: Inner protective layer
const innerRing=new THREE.Mesh(
new THREE.TorusGeometry(1.05,0.10,12,60),
innerMaterial
);
innerRing.rotation.x=Math.PI/2;
innerRing.position.y=0.38;
cushionGroup.add(innerRing);

// GOLD: Protected sample
const sample=new THREE.Mesh(
new THREE.SphereGeometry(0.7,32,24),
productMaterial
);
sample.position.y=1.15;
sample.castShadow=true;
itemGroup.add(sample);

const ring=new THREE.Mesh(
new THREE.TorusGeometry(0.85,0.04,12,60),
wallMaterial
);
ring.rotation.x=Math.PI/2;
ring.position.y=1.15;
itemGroup.add(ring);

updateExplode();
}

function updateExplode(){
trayGroup.position.y=exploded?-0.6:0;
cushionGroup.position.y=exploded?0.1:0;
itemGroup.position.y=exploded?1.2:0;
}

window.toggleExplode=()=>{
exploded=!exploded;
updateExplode();
};

window.resetCamera=()=>{
camera.position.set(7,7,9);
controls.target.set(0,0,0);
controls.update();
};

window.downloadSummary=()=>{
const details=`CELLUPACK DESIGN

Material: Bacterial Cellulose
Product: Multipurpose Protective Tray
Shape: ${document.getElementById('shape').value}
Cushioning density setting: ${document.getElementById('pores').value}
Wall height setting: ${document.getElementById('height').value}

Status: Conceptual 3D educational prototype.
Material performance requires testing.`;

const blob=new Blob([details],{type:'text/plain'});
const url=URL.createObjectURL(blob);
const a=document.createElement('a');
a.href=url;
a.download='CELLUPACK-details.txt';
a.click();
URL.revokeObjectURL(url);
};

document.getElementById('shape').addEventListener('change',createTray);
document.getElementById('pores').addEventListener('input',createTray);
document.getElementById('height').addEventListener('input',createTray);

createTray();

function animate(){
requestAnimationFrame(animate);
controls.update();
renderer.render(scene,camera);
}
animate();

window.addEventListener('resize',()=>{
const w=container.clientWidth;
camera.aspect=w/420;
camera.updateProjectionMatrix();
renderer.setSize(w,420);
});

</script>
</body>
</html>
