# F1-DASH-<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>F1 Dash</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body { margin:0; background:#0b0b0b; overflow:hidden; font-family:Arial }
canvas { display:block }
#ui {
  position:absolute; inset:0;
  display:flex; flex-direction:column;
  align-items:center; justify-content:center;
  color:white;
}
button {
  padding:12px 24px; margin:6px;
  font-size:18px; border:none;
  border-radius:8px;
}
</style>
</head>
<body>

<canvas id="game"></canvas>
<div id="ui"></div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");
const ui = document.getElementById("ui");

function resize(){
  canvas.width = innerWidth;
  canvas.height = innerHeight;
}
resize(); addEventListener("resize", resize);

// --- SOUND ---
const sndBonus = new Audio("https://actions.google.com/sounds/v1/cartoon/pop.ogg");
const sndCrash = new Audio("https://actions.google.com/sounds/v1/impacts/crash.ogg");

// --- CARS ---
const cars = [
  { name:"Red Rocket", color:"#ff2d2d" },
  { name:"Blue Storm", color:"#2dd4ff" },
  { name:"Golden Flash", color:"#ffd700" }
];
let selectedCar = 0;

// --- STATE ---
let speed, score, gameOver, canContinue;
let obstacles = [], bonuses = [];

const player = {
  x:0, y:0,
  shield:false,
  boost:0,
  magnet:0
};

// --- UI ---
function carSelect(){
  ui.innerHTML="<h1>Выбери болид</h1>";
  cars.forEach((c,i)=>{
    const b=document.createElement("button");
    b.textContent=c.name;
    b.style.background=c.color;
    b.onclick=()=>{ selectedCar=i; start(); };
    ui.appendChild(b);
  });
}

function gameOverUI(){
  ui.innerHTML=`
    <h1>CRASH!</h1>
    <p>Score: ${score}</p>
    ${canContinue?'<button id="c">📺 Продолжить</button>':''}
    <button onclick="location.reload()">🔁 Заново</button>
  `;
  if(canContinue)
    document.getElementById("c").onclick=continueGame;
}

// --- GAME ---
function start(){
  ui.innerHTML="";
  speed=4; score=0; gameOver=false; canContinue=true;
  obstacles=[]; bonuses=[];
  player.x=canvas.width/2;
  player.y=canvas.height*0.7;
  player.shield=false; player.boost=0; player.magnet=0;
}

function continueGame(){
  alert("Реклама показана ✔");
  gameOver=false;
  canContinue=false;
  obstacles=[]; bonuses=[];
}

// --- INPUT ---
canvas.addEventListener("touchmove",e=>player.x=e.touches[0].clientX);
canvas.addEventListener("mousemove",e=>player.x=e.clientX);

// --- SPAWN ---
setInterval(()=>{
  obstacles.push({ x:Math.random()*canvas.width, y:-100 });
},800);

setInterval(()=>{
  const r=Math.random();
  let type = r<0.33?"shield":r<0.66?"boost":"magnet";
  bonuses.push({ x:Math.random()*canvas.width, y:-100, type });
},2500);

// --- UTILS ---
function hit(a,b,r=35){
  return Math.abs(a.x-b.x)<r && Math.abs(a.y-b.y)<r;
}

// --- DRAW ---
function drawCar(){
  ctx.fillStyle=cars[selectedCar].color;
  ctx.beginPath();
  ctx.moveTo(player.x,player.y);
  ctx.lineTo(player.x-20,player.y+50);
  ctx.lineTo(player.x+20,player.y+50);
  ctx.closePath();
  ctx.fill();

  if(player.shield){
    ctx.strokeStyle="#00f6ff";
    ctx.lineWidth=3;
    ctx.beginPath();
    ctx.arc(player.x,player.y+30,35,0,Math.PI*2);
    ctx.stroke();
  }
}

function drawBonus(b){
  if(b.type==="shield") ctx.fillStyle="#00f6ff";
  if(b.type==="boost") ctx.fillStyle="#ff9100";
  if(b.type==="magnet") ctx.fillStyle="#c77dff";
  ctx.beginPath();
  ctx.arc(b.x,b.y,14,0,Math.PI*2);
  ctx.fill();
}

// --- LOOP ---
function loop(){
  ctx.clearRect(0,0,canvas.width,canvas.height);

  // road
  ctx.fillStyle="#1a1a1a";
  ctx.beginPath();
  ctx.moveTo(canvas.width/2-200,canvas.height);
  ctx.lineTo(canvas.width/2+200,canvas.height);
  ctx.lineTo(canvas.width/2+60,0);
  ctx.lineTo(canvas.width/2-60,0);
  ctx.closePath();
  ctx.fill();

  if(!gameOver){
    speed+=0.002;
    if(player.boost>0){ speed+=0.05; player.boost--; }
    score+=Math.floor(speed);
    if(player.magnet>0) player.magnet--;
  }

  obstacles.forEach(o=>{
    o.y+=speed;
    ctx.fillStyle="#555";
    ctx.fillRect(o.x-20,o.y,40,40);
    if(!gameOver && hit(player,o)){
      if(player.shield){
        player.shield=false;
      } else {
        sndCrash.play();
        gameOver=true;
        gameOverUI();
      }
    }
  });

  bonuses.forEach((b,i)=>{
    if(player.magnet>0)
      b.x += (player.x-b.x)*0.05;
    b.y+=speed;
    drawBonus(b);
    if(hit(player,b)){
      sndBonus.play();
      if(b.type==="shield") player.shield=true;
      if(b.type==="boost") player.boost=200;
      if(b.type==="magnet") player.magnet=300;
      score+=500;
      bonuses.splice(i,1);
    }
  });

  obstacles=obstacles.filter(o=>o.y<canvas.height+100);
  bonuses=bonuses.filter(b=>b.y<canvas.height+100);

  drawCar();

  ctx.fillStyle="white";
  ctx.font="22px Arial";
  ctx.fillText("Score: "+score,20,40);

  requestAnimationFrame(loop);
}

carSelect();
loop();
</script>
</body>
</html>
