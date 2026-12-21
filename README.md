<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Mela chota sa bacchaaa❤️</title>

<style>
* {
  box-sizing: border-box;
}

html, body {
  margin: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  background: #08060b;
  color: white;
  font-family: Arial, sans-serif;
}

#stage {
  width: 100vw;
  height: 100dvh;
  position: relative;
  overflow: hidden;
  background: #08060b;
}

canvas {
  width: 100%;
  height: 100%;
  display: block;
}

.top {
  position: absolute;
  top: 15px;
  left: 0;
  right: 0;
  text-align: center;
  color: #f5cfe4;
  letter-spacing: 3px;
  font-size: 11px;
}

.controls {
  position: absolute;
  bottom: 20px;
  width: 100%;
  display: flex;
  justify-content: center;
  gap: 10px;
}

button {
  border: 1px solid #e9b8d3;
  background: #21121f;
  color: #ffe7f2;
  border-radius: 30px;
  padding: 12px 16px;
  font-size: 13px;
}

#hint {
  position: absolute;
  bottom: 75px;
  width: 100%;
  text-align: center;
  color: pink;
  font-size: 12px;
}

#load {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
  background: #08060b;
  color: pink;
  text-align: center;
}

#load.hide {
  display: none;
}
</style>
</head>

<body>

<div id="stage">

<canvas id="c"></canvas>

<div class="top">
MADE WITH LOVE ❤️ FOR MY PYARI BIWI JII
</div>

<div id="hint">
Tap Play to start ❤️
</div>

<div class="controls">
<button id="play">▶ Play Live</button>
<button id="pause">Ⅱ Pause</button>
<button id="restart">↻ Restart</button>
</div>

<div id="load">
Loading Her Portrait... ❤️
</div>

</div>

<script>

(() => {

const canvas = document.getElementById("c");
const ctx = canvas.getContext("2d");

const load = document.getElementById("load");
const hint = document.getElementById("hint");

const img = new Image();
img.src = "wife.jpg";

const W = 540;
const H = 960;
const DURATION = 22;

let running = false;
let start = 0;
let elapsed = 0;
let raf = 0;

let asciiCanvas;
let asciiCtx;
let wallCanvas;
let wallCtx;

const phrases = [
"I LOVE YOU",
"मैं तुमसे प्यार करता हूँ",
"હું તને પ્રેમ કરું છું",
"నేను నిన్ను ప్రేమిస్తున్నాను",
"நான் உன்னை காதலிக்கிறேன்",
"আমি তোমাকে ভালোবাসি",
"Te amo",
"Je t'aime",
"愛してる",
"사랑해",
"أحبك",
"Я тебя люблю",
"Ich liebe dich",
"Ti amo",
"Seni seviyorum"
];

function resize() {

const dpr = Math.min(devicePixelRatio || 1, 2);

canvas.width = innerWidth * dpr;
canvas.height = innerHeight * dpr;

ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

}

addEventListener("resize", resize);
resize();

function makeBase() {

asciiCanvas = document.createElement("canvas");
asciiCanvas.width = W;
asciiCanvas.height = H;

asciiCtx = asciiCanvas.getContext("2d");

const small = document.createElement("canvas");

small.width = 68;
small.height = 121;

const s = small.getContext("2d");

s.drawImage(img, 0, 0, 68, 121);

const data = s.getImageData(0, 0, 68, 121).data;

const chars = "愛LOVEप्यारપ્રેમ♥♡ILOVEYOU";

asciiCtx.fillStyle = "#050509";
asciiCtx.fillRect(0, 0, W, H);

asciiCtx.textAlign = "center";
asciiCtx.textBaseline = "middle";
asciiCtx.font = "12px sans-serif";

for (let y = 0; y < 121; y++) {

for (let x = 0; x < 68; x++) {

const i = (y * 68 + x) * 4;

const lum = (data[i] + data[i+1] + data[i+2]) / 3;

const ci = Math.min(
chars.length - 1,
Math.floor((255 - lum) / 255 * (chars.length - 1))
);

const ch = chars[(ci + x*3 + y*5) % chars.length];

const v = Math.max(65, Math.min(245, Math.round(55 + lum*.72)));

asciiCtx.fillStyle = Math.random() < .008
? "#e18ab9"
: `rgb(${v},${v},${v})`;

asciiCtx.fillText(
ch,
x * W / 68 + W / 136,
y * H / 121 + H / 242
);

}

}

wallCanvas = document.createElement("canvas");
wallCanvas.width = W;
wallCanvas.height = H;

wallCtx = wallCanvas.getContext("2d");

}

function drawWall(t) {

wallCtx.fillStyle = "#030307";
wallCtx.fillRect(0, 0, W, H);

for (let i = 0; i < 25; i++) {

const phrase = phrases[
(i + Math.floor(t * 2)) % phrases.length
];

const x = ((i * 103 + t * 34) % (W + 230)) - 115;

const y = ((i * 77 + t * 25) % (H + 90)) - 45;

wallCtx.font = `${[17,22,27,32,38][i%5]}px sans-serif`;

wallCtx.fillStyle = [
"#f0c1e1",
"#ffe0a8",
"#e5b5dc",
"#ffffff"
][i%4];

wallCtx.fillText(phrase, x, y);

}

wallCtx.textAlign = "center";
wallCtx.font = "bold 54px sans-serif";
wallCtx.fillStyle = "#ffe1a2";
wallCtx.shadowColor = "#a34b86";
wallCtx.shadowBlur = 18;

wallCtx.fillText("I love you", W/2, H/2);

wallCtx.shadowBlur = 0;
wallCtx.textAlign = "left";

return wallCanvas;

}

function drawZoom(source, cx, cy, scale) {

const cw = W / scale;
const ch = H / scale;

let sx = Math.max(0, Math.min(W-cw, cx-cw/2));
let sy = Math.max(0, Math.min(H-ch, cy-ch/2));

ctx.drawImage(
source,
sx, sy, cw, ch,
0, 0, W, H
);

}

function glitch(t) {

ctx.save();

ctx.globalAlpha = .22;
ctx.fillStyle = "#000";

for (let y = 0; y < H; y += 5) {
ctx.fillRect(0, y, W, 1);
}

ctx.globalAlpha = .32;

for (let k = 0; k < 5; k++) {

const y = ((Math.sin(t*7+k*8)+1)*.5*H)|0;

const hh = 2 + (k%3)*2;

try {

const strip = ctx.getImageData(0, y, W, hh);

ctx.putImageData(strip, Math.sin(t*12+k)*9, y);

} catch(e) {}

}

ctx.restore();

}

function render(t) {

const w = innerWidth;
const h = innerHeight;

const scale = Math.min(w/W, h/H);

const dw = W * scale;
const dh = H * scale;

const ox = (w-dw)/2;
const oy = (h-dh)/2;

ctx.fillStyle = "#08060b";
ctx.fillRect(0,0,w,h);

ctx.save();

ctx.translate(ox,oy);
ctx.scale(scale,scale);

if (t < 4) {

ctx.drawImage(drawWall(t),0,0);

}

else if (t < 7) {

ctx.drawImage(asciiCanvas,0,0);

ctx.globalAlpha = .16;
ctx.drawImage(drawWall(t),0,0);
ctx.globalAlpha = 1;

glitch(t);

}

else if (t < 15.5) {

const p = (t-7)/8.5;

let cx = W/2;
let cy = H/2;
let z = 1.25;

if (p < .34) {

cx = 330;
cy = 315;
z = 1.35 + .35*p/.34;

}

else if (p < .67) {

cx = 315;
cy = 475;
z = 1.7 + .18*(p-.34)/.33;

}

else {

cx = 270;
cy = 445;
z = 1.88 - .55*(p-.67)/.33;

}

drawZoom(asciiCanvas,cx,cy,z);

glitch(t);

ctx.globalAlpha = .13;
ctx.fillStyle = "#ff69ad";

ctx.beginPath();
ctx.arc(330,390,30,0,Math.PI*2);
ctx.fill();

ctx.globalAlpha = 1;

}

else if (t < 18.5) {

const p = (t-15.5)/3;

drawZoom(asciiCanvas,W/2,H/2,1.45-.45*p);

glitch(t);

ctx.textAlign = "center";
ctx.fillStyle = "#ffd1e7";
ctx.font = "bold 42px sans-serif";

ctx.fillText("I love you",W/2,85);

ctx.fillStyle = "#ffe6b7";
ctx.font = "21px sans-serif";

ctx.fillText("in every language",W/2,120);

}

else {

ctx.drawImage(drawWall(t),0,0);

ctx.textAlign = "center";
ctx.font = "bold 48px sans-serif";
ctx.fillStyle = "#ffe0a6";

ctx.fillText("I LOVE YOU",W/2,H-110);

}

// Vignette effect

const g = ctx.createRadialGradient(
W/2,H/2,H*.2,
W/2,H/2,H*.8
);

g.addColorStop(0,"rgba(0,0,0,0)");
g.addColorStop(1,"rgba(0,0,0,.32)");

ctx.fillStyle = g;
ctx.fillRect(0,0,W,H);

ctx.restore();

}

function tick(now) {

if (!running) return;

elapsed = ((now-start)/1000) % DURATION;

render(elapsed);

raf = requestAnimationFrame(tick);

}

function play() {

if (running) return;

running = true;

start = performance.now() - elapsed*1000;

hint.textContent = "Live Romantic Animation ❤️";

raf = requestAnimationFrame(tick);

}

function pause() {

running = false;

cancelAnimationFrame(raf);

hint.textContent = "Paused ❤️";

}

document.getElementById("play").onclick = play;

document.getElementById("pause").onclick = pause;

document.getElementById("restart").onclick = () => {

elapsed = 0;

start = performance.now();

render(0);

if (running) {

cancelAnimationFrame(raf);

raf = requestAnimationFrame(tick);

}

};

img.onload = () => {

makeBase();

render(0);

load.classList.add("hide");

};

img.onerror = () => {

load.innerHTML = "Photo not found!<br>Keep wife.jpg beside index.html.";

};

})();

</script>

</body>
</html>
