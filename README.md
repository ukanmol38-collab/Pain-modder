<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ㅤᏢᴀɪɴ ✘ 𝐌𝙾𝙳𝙳𝙴𝚁</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;900&display=swap');

*{margin:0;padding:0;box-sizing:border-box}

body{
background:#0d1118;
color:#00ffea;
font-family:'Orbitron',sans-serif;
min-height:100vh;
display:flex;
justify-content:center;
align-items:center;
padding:20px;
}

.container{width:100%;max-width:420px}

.card{
background:rgba(10,20,40,0.6);
border:1px solid rgba(0,255,234,0.4);
border-radius:20px;
padding:25px;
margin-bottom:25px;
text-align:center;
box-shadow:0 0 15px rgba(0,255,234,.2);
backdrop-filter:blur(10px);
position:relative;
}

.status{
position:absolute;
top:15px;
right:15px;
font-size:10px;
color:#fff;
}

.status::before{
content:"";
width:10px;
height:10px;
background:#00ff41;
border-radius:50%;
display:inline-block;
margin-right:6px;
box-shadow:0 0 8px #00ff41;
}

.logo{
width:80px;
height:80px;
border-radius:50%;
border:2px solid #00ffea;
box-shadow:0 0 15px #00ffea;
object-fit:cover;
margin-bottom:15px;
}

.title{
font-size:20px;
font-weight:900;
color:#fff;
}

button{
width:90%;
padding:14px;
margin-top:15px;
font-size:16px;
font-weight:900;
border:none;
border-radius:40px;
cursor:pointer;
background:linear-gradient(90deg,#00f2ff,#ff00ff);
}

.key-box{
display:none;
margin-top:20px;
background:#000;
padding:15px;
border-radius:12px;
border:1px solid #00ffea;
}

.key-text{
font-size:14px;
word-break:break-all;
margin-bottom:10px;
}

.copy-btn{
background:#00ffea;
color:#000;
width:100%;
padding:10px;
border-radius:30px;
font-weight:900;
}

.log-box{
margin-top:20px;
background:#000;
padding:12px;
height:150px;
overflow:auto;
border-radius:12px;
border:1px solid rgba(0,255,234,.4);
font-size:12px;
text-align:left;
}
</style>
</head>

<body>

<div class="container">

<div class="card">
<div class="status">ONLINE</div>

<img src="https://i.ibb.co/XZgF8qZb/In-Shot-20260107-220214764.png" class="logo">

<div class="title">ㅤᏢᴀɪɴ ✘ 𝐌𝙾𝙳𝙳𝙴𝚁</div>
</div>

<div class="card">
<button onclick="generateKey()">GENERATE KEY</button>

<div class="key-box" id="keyBox">
<div class="key-text" id="keyText"></div>
<button class="copy-btn" onclick="copyKey()">COPY KEY</button>
</div>

<div class="log-box" id="logBox">
<div>[Panel Loaded]</div>
</div>
</div>

</div>

<script>
const HOURS = 12;
let currentKey = "";

function deviceId(){
let id = localStorage.getItem("px_device");
if(!id){
id = "DEV-" + crypto.randomUUID();
localStorage.setItem("px_device",id);
}
return id;
}

function generateKey(){
const chars="ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
let key="PX-";
for(let i=0;i<12;i++){
key+=chars[Math.floor(Math.random()*chars.length)];
}

const data={
key:key,
device:deviceId(),
expiry:Date.now()+(HOURS*60*60*1000)
};

localStorage.setItem("px_key",JSON.stringify(data));
currentKey=key;

document.getElementById("keyText").innerText=key;
document.getElementById("keyBox").style.display="block";
log("Key Generated | Valid 12 Hours");
}

function copyKey(){
navigator.clipboard.writeText(currentKey);
log("Key Copied");
}

function log(msg){
const t=new Date().toLocaleTimeString();
document.getElementById("logBox").innerHTML+=`<div>[${t}] ${msg}</div>`;
}

window.onload=()=>{
const d=localStorage.getItem("px_key");
if(!d) return;
const k=JSON.parse(d);
if(Date.now()>k.expiry){
localStorage.removeItem("px_key");
log("Previous key expired");
}else{
currentKey=k.key;
document.getElementById("keyText").innerText=k.key;
document.getElementById("keyBox").style.display="block";
log("Key Restored");
}
}
</script>

</body>
</html>
