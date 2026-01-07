# SHA265
SHA265
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>SHA 265</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">

<style>
:root{
 --bg:#0b1026;--card:#12183d;--accent:#00e5ff;--text:#fff;
}
.light{
 --bg:#f4f6ff;--card:#fff;--accent:#3f51b5;--text:#000;
}
*{box-sizing:border-box}
body{
 margin:0;
 background:var(--bg);
 color:var(--text);
 font-family:Arial, sans-serif;
 display:flex;
 justify-content:center;
 align-items:center;
 height:100vh;
}
.app{
 width:100%;
 max-width:400px;
 background:var(--card);
 border-radius:18px;
 padding:16px;
 box-shadow:0 0 30px rgba(0,0,0,.5);
}
h1{text-align:center;color:var(--accent);margin:0}
.small{text-align:center;font-size:12px;opacity:.7;margin-bottom:8px}

.box{
 background:rgba(0,0,0,.25);
 border-radius:10px;
 padding:10px;
 margin:8px 0;
 font-size:13px;
}
.box span{float:right;color:var(--accent)}

.progress{
 height:14px;
 background:#000;
 border-radius:8px;
 overflow:hidden;
}
.bar{
 height:100%;
 width:0;
 background:linear-gradient(90deg,var(--accent),#1de9b6);
}

button,select{
 width:100%;
 padding:10px;
 margin-top:6px;
 border:none;
 border-radius:10px;
 font-weight:bold;
 font-size:14px;
}
.start{background:#1de9b6}
.pause{background:#ffd740}
.reset{background:#ff5252;color:#fff}
.toggle{background:#aaa}

.log{
 height:60px;
 overflow:auto;
 font-size:11px;
 background:#000;
 padding:6px;
 border-radius:8px;
}

footer{
 text-align:center;
 font-size:10px;
 opacity:.5;
 margin-top:6px;
}
</style>
</head>

<body>
<div class="app" id="app">

<h1>SHA 265</h1>
<div class="small">Simulación educativa de minado</div>

<div class="box">
Estado <span id="state">Detenido</span><br>
Hashes <span id="hashes">0</span><br>
Bloques <span id="blocks">0</span><br>
Nivel <span id="level">1</span><br>
XP <span id="xp">0</span><br>
Wallet <span id="wallet">0.000</span>
</div>

<div class="box">
<select id="difficulty">
<option value="2">Dificultad Baja</option>
<option value="4" selected>Media</option>
<option value="6">Alta</option>
<option value="8">Extrema</option>
</select>
<select id="speed">
<option value="200">Velocidad Lenta</option>
<option value="100" selected>Normal</option>
<option value="50">Rápida</option>
<option value="20">Máxima</option>
</select>
</div>

<div class="progress">
<div class="bar" id="bar"></div>
</div>

<button class="start" onclick="start()">Iniciar</button>
<button class="pause" onclick="pause()">Pausar</button>
<button class="reset" onclick="resetAll()">Reset</button>
<button class="toggle" onclick="toggleTheme()">Tema</button>

<div class="box">
<b>Actividad</b>
<div class="log" id="log"></div>
</div>

<footer>
SHA 265 · Educativo · No minería real
</footer>

</div>

<script>
let mining=false, interval;
let hashes=0, blocks=0, xp=0, level=1, wallet=0, progress=0;

load();

function hashSim(v){
 let h=0;
 for(let i=0;i<v.length;i++){h=(h<<5)-h+v.charCodeAt(i);h|=0}
 return Math.abs(h);
}

function start(){
 if(mining) return;
 mining=true;
 state("Minando");
 log("⛏️ Minado iniciado");
 interval=setInterval(()=>{
  hashSim(Math.random()+Date.now());
  hashes++; xp++; progress+=Math.random()*difficulty.value;

  if(progress>=100){
   progress=0;
   blocks++;
   wallet+=0.01*difficulty.value;
   xp+=10;
   log("✅ Bloque encontrado");
  }
  if(xp>=level*100){xp=0;level++;log("⬆️ Nivel "+level)}
  update(); save();
 }, speed.value);
}

function pause(){
 mining=false;
 clearInterval(interval);
 state("Pausado");
}

function resetAll(){
 pause();
 hashes=blocks=xp=wallet=progress=0;
 level=1;
 update(); save();
 log("♻️ Reset completo");
}

function update(){
 hashesEl.textContent=hashes;
 blocksEl.textContent=blocks;
 xpEl.textContent=xp;
 levelEl.textContent=level;
 walletEl.textContent=wallet.toFixed(3);
 bar.style.width=progress+"%";
}

function toggleTheme(){
 app.classList.toggle("light");
 save();
}

function log(t){
 logEl.innerHTML+=t+"<br>";
 logEl.scrollTop=9999;
}
function state(t){stateEl.textContent=t}

function save(){
 localStorage.setItem("sha265_world",JSON.stringify({
  hashes,blocks,xp,level,wallet,progress,theme:app.classList.contains("light")
 }));
}

function load(){
 let d=JSON.parse(localStorage.getItem("sha265_world"));
 if(!d) return;
 hashes=d.hashes; blocks=d.blocks; xp=d.xp;
 level=d.level; wallet=d.wallet; progress=d.progress;
 if(d.theme) app.classList.add("light");
 update();
}

/* refs */
const hashesEl=document.getElementById("hashes");
const blocksEl=document.getElementById("blocks");
const xpEl=document.getElementById("xp");
const levelEl=document.getElementById("level");
const walletEl=document.getElementById("wallet");
const bar=document.getElementById("bar");
const logEl=document.getElementById("log");
const stateEl=document.getElementById("state");
const app=document.getElementById("app");
const difficulty=document.getElementById("difficulty");
const speed=document.getElementById("speed");
</script>

</body>
</html>
