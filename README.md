
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VIBESCOUNTRY LIVE GAME</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101629;color:white;
 font-family:Arial,sans-serif;text-align:center;
}
.game{
 width:100%;max-width:480px;min-height:100vh;
 margin:auto;padding:16px;
 background:linear-gradient(#142b48,#172b3c 55%,#263c35);
}
h1{font-size:25px;margin:8px 0;color:#ffe477}
.sub{font-size:12px;color:#c8d9e9}
.status{
 background:#172238;border:1px solid #52647b;
 border-radius:14px;padding:12px;margin:15px 0;
}
.mountain{
 height:390px;position:relative;overflow:hidden;
 border-radius:18px;
 background:linear-gradient(#6ba8cf,#d3e7d9 65%,#56734e);
 border:3px solid #dce8f5;
}
.peak{
 position:absolute;bottom:0;left:0;width:100%;height:100%;
 background:#647c70;
 clip-path:polygon(0 100%,0 75%,20% 49%,35% 66%,58% 18%,78% 55%,100% 34%,100% 100%);
}
.finish{
 position:absolute;top:14px;left:0;right:0;
 color:#172238;font-weight:bold;font-size:14px;
}
.racer{
 position:absolute;left:10px;font-size:35px;
 transition:bottom .4s,left .4s;
 filter:drop-shadow(2px 3px 2px #222);
}
.racer span{display:block;font-size:11px;color:white;
 background:#172238;padding:3px 7px;border-radius:8px}
.r1{bottom:20px}.r2{bottom:20px}.r3{bottom:20px}
.progress{
 height:12px;background:#34445b;border-radius:20px;
 overflow:hidden;margin:12px 0;
}
.progress div{height:100%;width:0%;background:#ffe477}
.players{display:flex;gap:8px}
.player{
 flex:1;background:#172238;border-radius:12px;
 padding:10px 4px;font-size:12px;
}
.player b{display:block;font-size:22px}
button{
 border:0;border-radius:12px;padding:13px 8px;
 font-weight:bold;font-size:14px;cursor:pointer;
}
.commands{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-top:14px}
.gas{background:#ffcf42;color:#222}
.maju{background:#45d18b;color:#10251b}
.jatuh{background:#ff7777;color:#351313}
.beku{background:#79cfff;color:#102b3a}
input{
 width:100%;padding:13px;border-radius:10px;
 border:0;margin-top:12px;font-size:15px;
}
.send{width:100%;margin-top:8px;background:#fff;color:#172238}
#message{min-height:24px;color:#ffe477;font-size:13px;margin:10px}
.footer{font-size:10px;color:#bdc9d7;margin-top:18px}
</style>
</head>
<body>
<div class="game">
<h1>🏔️ VIBESCOUNTRY</h1>
<div class="sub">LIVE GAME • RACE TO THE SUMMIT</div>

<div class="status">
 <b>🏁 MISI: MENDAKI PUNCAK GUNUNG</b>
 <div id="distance">Jarak: 0 / 1.500 meter</div>
 <div class="progress"><div id="bar"></div></div>
 <div id="leader">Pemimpin: belum ada</div>
</div>

<div class="mountain">
 <div class="finish">🏁 GARIS FINISH • 1.500 M</div>
 <div class="peak"></div>
 <div class="racer r1" id="r1">🦊<span>RUBAH</span></div>
 <div class="racer r2" id="r2">🐼<span>PANDA</span></div>
 <div class="racer r3" id="r3">🐯<span>HARIMAU</span></div>
</div>

<h3>🏆 PARA PESERTA</h3>
<div class="players">
 <div class="player"><b>🦊</b>RUBAH<div id="p1">0 m</div></div>
 <div class="player"><b>🐼</b>PANDA<div id="p2">0 m</div></div>
 <div class="player"><b>🐯</b>HARIMAU<div id="p3">0 m</div></div>
</div>

<h3>🎮 PERINTAH GAME</h3>
<div class="commands">
 <button class="gas" onclick="command('GAS')">⚡ GAS</button>
 <button class="maju" onclick="command('MAJU')">🚀 MAJU</button>
 <button class="jatuh" onclick="command('JATUH')">💥 JATUH</button>
 <button class="beku" onclick="command('BEKU')">❄️ BEKU</button>
</div>

<input id="chat" placeholder="Ketik perintah: GAS / MAJU / JATUH / BEKU">
<button class="send" onclick="sendCommand()">KIRIM PERINTAH</button>
<div id="message">Pilih karakter dan mulai perlombaan!</div>

<button class="send" onclick="resetGame()" style="background:#ffe477">
🔄 ULANGI PERMAINAN
</button>

<div class="footer">
VIBESCOUNTRYINTHEWORLD • GAME PROTOTYPE
</div>
</div>

<script>
const racers=[
 {name:"RUBAH",distance:0,element:"r1",score:"p1"},
 {name:"PANDA",distance:0,element:"r2",score:"p2"},
 {name:"HARIMAU",distance:0,element:"r3",score:"p3"}
];
let selected=0;
let finished=false;

function update(){
 racers.forEach((r,i)=>{
  document.getElementById(r.score).textContent=r.distance+" m";
  document.getElementById(r.element).style.bottom=
   (20+r.distance/1500*300)+"px";
 });
 let leader=racers.reduce((a,b)=>a.distance>b.distance?a:b);
 document.getElementById("leader").textContent=
  "Pemimpin: "+leader.name;
 document.getElementById("distance").textContent=
  "Jarak: "+Math.max(...racers.map(r=>r.distance))+" / 1.500 meter";
 document.getElementById("bar").style.width=
  (Math.max(...racers.map(r=>r.distance))/1500*100)+"%";
}

function command(cmd){
 if(finished)return;
 let r=racers[selected];
 if(cmd==="GAS")r.distance+=180;
 if(cmd==="MAJU")r.distance+=90;
 if(cmd==="JATUH")r.distance=Math.max(0,r.distance-100);
 if(cmd==="BEKU")r.distance=Math.max(0,r.distance-40);
 r.distance=Math.min(1500,r.distance);
 document.getElementById("message").textContent=
  r.name+" menerima perintah "+cmd+"!";
 update();
 if(r.distance>=1500){
  finished=true;
  document.getElementById("message").textContent=
   "🏆 "+r.name+" MENANG! SELAMAT!";
 }
}

function sendCommand(){
 let value=document.getElementById("chat").value.trim().toUpperCase();
 if(["GAS","MAJU","JATUH","BEKU"].includes(value)){
  command(value);
 }else{
  document.getElementById("message").textContent=
   "Perintah tidak dikenal. Gunakan GAS, MAJU, JATUH, atau BEKU.";
 }
 document.getElementById("chat").value="";
}

function resetGame(){
 racers.forEach(r=>r.distance=0);
 finished=false;
 document.getElementById("message").textContent=
  "Permainan dimulai kembali!";
 update();
}

document.getElementById("r1").onclick=()=>selected=0;
document.getElementById("r2").onclick=()=>selected=1;
document.getElementById("r3").onclick=()=>selected=2;
update();
</script>
</body>
</html>
