<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#07141d">
<meta name="description" content="Keerthy Care - Smart Health Monitoring demonstration app">
<title>Keerthy Care | Smart Health Monitoring</title>
<style>
:root{--bg:#07141d;--panel:#102631;--text:#effcff;--muted:#9bb4bd;--cyan:#40dfd0;--blue:#4b9dff;--green:#55e5a2;--orange:#ffc16a;--border:rgba(255,255,255,.09)}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Inter,system-ui,Arial,sans-serif;background:radial-gradient(circle at top right,#123744 0,#07141d 45%);color:var(--text);min-height:100vh}
button,input{font:inherit}button{cursor:pointer}
.app{max-width:1200px;margin:auto;padding:20px}
header{display:flex;align-items:center;justify-content:space-between;gap:15px;padding:10px 0 25px}
.brand{display:flex;align-items:center;gap:12px}
.logo{width:46px;height:46px;border-radius:15px;background:linear-gradient(135deg,#40dfd0,#398cff);display:grid;place-items:center;color:#06212a;font-size:25px;font-weight:900}
.brand h1{font-size:21px}.brand p{font-size:11px;color:var(--muted);margin-top:3px}
.status{display:flex;align-items:center;gap:8px;border:1px solid var(--border);padding:9px 13px;border-radius:30px;color:var(--muted);font-size:12px}
.dot{width:8px;height:8px;background:var(--orange);border-radius:50%}
.hero{background:linear-gradient(120deg,#123a42,#16485a 60%,#18334b);padding:25px;border-radius:24px;border:1px solid var(--border);margin-bottom:20px;position:relative;overflow:hidden}
.hero:after{content:"✚";position:absolute;right:35px;top:10px;font-size:120px;color:rgba(255,255,255,.045)}
.hero h2{font-size:clamp(23px,5vw,34px);margin-bottom:8px}.hero p{color:#c1dce1;font-size:13px;max-width:600px;line-height:1.6}
.hero-bottom{display:flex;flex-wrap:wrap;gap:10px;margin-top:20px}
.btn{border:0;border-radius:12px;padding:11px 17px;background:var(--cyan);color:#06232b;font-weight:800}
.btn.secondary{background:#244956;color:white;border:1px solid var(--border)}
.section-head{display:flex;align-items:center;justify-content:space-between;gap:10px;margin:25px 0 13px}
.section-head h2{font-size:17px}.muted{color:var(--muted);font-size:12px}
.grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:13px}
.card{background:linear-gradient(145deg,var(--panel),#0d202a);border:1px solid var(--border);border-radius:18px;padding:17px;min-width:0}
.metric-top{display:flex;justify-content:space-between;align-items:center}
.metric-icon{width:35px;height:35px;display:grid;place-items:center;background:#1c3b46;border-radius:11px;font-size:18px}
.metric-label{font-size:12px;color:var(--muted)}
.metric-value{font-size:30px;font-weight:800;margin:14px 0 4px}
.metric-unit{font-size:12px;color:var(--muted)}.metric-note{font-size:11px;color:var(--orange);margin-top:10px}
.content-grid{display:grid;grid-template-columns:1.5fr 1fr;gap:14px}
.chart-card{min-height:260px}canvas{width:100%;height:170px;display:block;margin-top:15px}
.chart-labels{display:flex;justify-content:space-between;color:var(--muted);font-size:10px;gap:8px}
.patient{display:flex;align-items:center;gap:13px;margin:15px 0}
.avatar{width:48px;height:48px;border-radius:16px;background:linear-gradient(135deg,#40dfd0,#4b9dff);color:#06212a;display:grid;place-items:center;font-weight:900;font-size:19px}
.patient h3{font-size:15px}.patient p{font-size:11px;color:var(--muted);margin-top:4px}
.info-row{display:flex;justify-content:space-between;gap:10px;border-top:1px solid var(--border);padding:12px 0;font-size:12px}
.info-row span:first-child{color:var(--muted)}
.history{width:100%;border-collapse:collapse;margin-top:10px;font-size:12px}
.history th,.history td{text-align:left;padding:12px 7px;border-bottom:1px solid var(--border)}
.history th{color:var(--muted);font-weight:500}
.tag{padding:5px 8px;border-radius:20px;background:#263c37;color:var(--green);font-size:10px}
.notice{margin-top:18px;padding:13px 15px;border-radius:13px;background:#302a1c;border:1px solid #66502a;color:#ffdb9d;font-size:11px;line-height:1.6}
.tabs{display:flex;gap:8px;overflow-x:auto;padding:4px 0 15px}
.tab{white-space:nowrap;border:1px solid var(--border);background:var(--panel);color:var(--muted);padding:10px 15px;border-radius:12px;font-size:12px}
.tab.active{background:#1b5960;color:white;border-color:#40dfd0}
.page{display:none}.page.active{display:block}
.form-field{margin:13px 0}.form-field label{display:block;color:var(--muted);font-size:12px;margin-bottom:7px}
.form-field input{width:100%;padding:12px;border-radius:10px;border:1px solid var(--border);background:#071a23;color:white}
footer{text-align:center;color:var(--muted);font-size:11px;padding:30px 0 15px}
@media(max-width:750px){.grid{grid-template-columns:repeat(2,minmax(0,1fr))}.content-grid{grid-template-columns:1fr}.app{padding:14px}.hero{padding:20px}}
@media(max-width:380px){.grid{grid-template-columns:1fr}.brand h1{font-size:18px}}
</style>
</head>
<body>
<div class="app">
<header>
  <div class="brand"><div class="logo">K+</div><div><h1>Keerthy Care</h1><p>SMART HEALTH MONITORING</p></div></div>
  <div class="status"><span class="dot" id="statusDot"></span><span id="connection">Demo mode</span></div>
</header>
<nav class="tabs" aria-label="Main navigation">
  <button class="tab active" data-page="dashboard">⌂ Dashboard</button>
  <button class="tab" data-page="monitor">♡ Monitor</button>
  <button class="tab" data-page="history">◷ History</button>
  <button class="tab" data-page="profile">♙ Profile</button>
</nav>
<main>
<section class="page active" id="dashboard">
  <div class="hero"><h2>Your health, in focus.</h2><p>Welcome to Keerthy Care — a smart health monitoring interface designed to display health sensor information in one place.</p>
    <div class="hero-bottom"><button class="btn" onclick="showPage('monitor')">Open monitoring →</button><button class="btn secondary" onclick="showPage('profile')">Patient profile</button></div>
  </div>
  <div class="section-head"><h2>Health overview</h2><span class="muted" id="lastUpdated">Demo readings</span></div>
  <div class="grid">
    <div class="card"><div class="metric-top"><span class="metric-label">Heart rate</span><span class="metric-icon">♥</span></div><div class="metric-value" id="heart">--</div><div class="metric-unit">BPM</div><div class="metric-note">Illustrative demo value</div></div>
    <div class="card"><div class="metric-top"><span class="metric-label">Temperature</span><span class="metric-icon">🌡</span></div><div class="metric-value" id="temp">--</div><div class="metric-unit">°C</div><div class="metric-note">Illustrative demo value</div></div>
    <div class="card"><div class="metric-top"><span class="metric-label">Humidity</span><span class="metric-icon">◉</span></div><div class="metric-value" id="humidity">--</div><div class="metric-unit">%</div><div class="metric-note">Illustrative demo value</div></div>
    <div class="card"><div class="metric-top"><span class="metric-label">Device</span><span class="metric-icon">⌁</span></div><div class="metric-value" style="font-size:22px" id="deviceState">Demo</div><div class="metric-unit">Connection status</div><div class="metric-note">No hardware connected</div></div>
  </div>
  <div class="section-head"><h2>Heart activity visualisation</h2><span class="muted">Illustrative waveform</span></div>
  <div class="card chart-card"><div class="metric-top"><strong>ECG-style display</strong><span class="tag">DEMO</span></div><canvas id="ecg" aria-label="Illustrative animated waveform"></canvas><div class="chart-labels"><span>Past</span><span>Not a medical ECG</span><span>Now</span></div></div>
  <div class="notice">DEMO ONLY: All measurements and the waveform on this website are simulated examples. They are not obtained from a patient or a medical sensor and must not be used for diagnosis or treatment.</div>
</section>
<section class="page" id="monitor">
  <div class="section-head"><h2>Monitoring centre</h2><span class="tag">SIMULATION</span></div>
  <div class="card"><h3>Demo sensor simulation</h3><p class="muted" style="margin-top:8px;line-height:1.6">Start or pause changing example values. This does not connect to ESP32 or read actual sensors.</p>
    <div class="hero-bottom"><button class="btn" id="startBtn" onclick="startDemo()">Start demo</button><button class="btn secondary" onclick="stopDemo()">Pause demo</button></div>
  </div>
  <div class="section-head"><h2>Sensor readings</h2></div>
  <div class="grid">
    <div class="card"><div class="metric-label">Heart rate</div><div class="metric-value" id="heart2">--</div><div class="metric-unit">BPM · simulated</div></div>
    <div class="card"><div class="metric-label">Temperature</div><div class="metric-value" id="temp2">--</div><div class="metric-unit">°C · simulated</div></div>
    <div class="card"><div class="metric-label">Humidity</div><div class="metric-value" id="humidity2">--</div><div class="metric-unit">% · simulated</div></div>
    <div class="card"><div class="metric-label">Monitoring</div><div class="metric-value" style="font-size:22px" id="monitorState">Paused</div><div class="metric-unit">Demo state</div></div>
  </div>
  <div class="notice">For actual readings, an ESP32, compatible sensors, a secure data service and appropriate validation are required. Do not interpret these demo values as real health information.</div>
</section>
<section class="page" id="history">
  <div class="section-head"><h2>Demo history</h2><span class="muted">This browser session</span></div>
  <div class="card"><p class="muted">Example readings generated during this demo. They are not a patient's health records.</p>
    <div style="overflow-x:auto"><table class="history"><thead><tr><th>Time</th><th>Heart</th><th>Temp</th><th>Humidity</th><th>Type</th></tr></thead><tbody id="historyRows"><tr><td colspan="5">No demo readings yet. Start the demo.</td></tr></tbody></table></div>
    <button class="btn secondary" style="margin-top:15px" onclick="clearHistory()">Clear demo history</button>
  </div>
</section>
<section class="page" id="profile">
  <div class="section-head"><h2>Patient profile</h2><span class="muted">Local preview only</span></div>
  <div class="card">
    <div class="patient"><div class="avatar" id="avatar">P</div><div><h3 id="profileName">Demo Patient</h3><p>Sample profile · Not a real patient record</p></div></div>
    <div class="form-field"><label for="nameInput">Display name</label><input id="nameInput" maxlength="40" placeholder="Enter a display name"></div>
    <div class="form-field"><label for="idInput">Patient ID (optional display label)</label><input id="idInput" maxlength="30" placeholder="Example: KC-001"></div>
    <button class="btn" onclick="saveProfile()">Save on this device</button>
    <div class="notice">Profile information is stored only in this browser on this device. It is not securely uploaded, shared with a doctor, or synced to other users. Avoid entering sensitive personal or medical information.</div>
    <div class="info-row"><span>Project</span><strong>Keerthy Care</strong></div><div class="info-row"><span>Platform</span><strong>Web application</strong></div><div class="info-row"><span>Mode</span><strong>Demonstration</strong></div>
  </div>
</section>
</main>
<footer><strong>Keerthy Care</strong> · Smart Health Monitoring Project<br><br>Demonstration software only · Not for medical use</footer>
</div>
<script>
let running=false,timer=null,historyData=[];
let values={heart:76,temp:36.7,humidity:48};
const $=id=>document.getElementById(id);
function showPage(page){
 document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
 document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));
 $(page).classList.add('active');
 const tab=document.querySelector('[data-page="'+page+'"]');if(tab)tab.classList.add('active');
}
document.querySelectorAll('.tab').forEach(btn=>btn.addEventListener('click',()=>showPage(btn.dataset.page)));
function updateDisplay(){
 ['heart','heart2'].forEach(id=>$(id).textContent=values.heart);
 ['temp','temp2'].forEach(id=>$(id).textContent=values.temp.toFixed(1));
 ['humidity','humidity2'].forEach(id=>$(id).textContent=values.humidity);
 $('lastUpdated').textContent='Updated '+new Date().toLocaleTimeString();
}
function addHistory(){
 historyData.unshift({time:new Date().toLocaleTimeString(),heart:values.heart,temp:values.temp.toFixed(1),humidity:values.humidity});
 historyData=historyData.slice(0,30);renderHistory();
}
function renderHistory(){
 const body=$('historyRows');
 if(!historyData.length){body.innerHTML='<tr><td colspan="5">No demo readings yet. Start the demo.</td></tr>';return;}
 body.replaceChildren();
 historyData.forEach(x=>{
  const tr=document.createElement('tr');
  [x.time,x.heart,x.temp+'°',x.humidity+'%','DEMO'].forEach((v,i)=>{
   const td=document.createElement('td');
   if(i===4){const span=document.createElement('span');span.className='tag';span.textContent=v;td.append(span);}else td.textContent=v;
   tr.append(td);
  });body.append(tr);
 });
}
function nextReading(){
 values.heart=Math.round(70+Math.random()*24);
 values.temp=Number((36.3+Math.random()*.9).toFixed(1));
 values.humidity=Math.round(42+Math.random()*20);
 updateDisplay();addHistory();
}
function startDemo(){
 if(running)return;running=true;
 $('monitorState').textContent='Running';
 $('connection').textContent='Demo running';
 $('statusDot').style.background='var(--green)';
 $('deviceState').textContent='Demo';
 $('startBtn').textContent='Demo running';
 nextReading();timer=setInterval(nextReading,4000);
}
function stopDemo(){
 running=false;if(timer){clearInterval(timer);timer=null;}
 $('monitorState').textContent='Paused';$('connection').textContent='Demo paused';
 $('statusDot').style.background='var(--orange)';$('startBtn').textContent='Start demo';
}
function clearHistory(){historyData=[];renderHistory();}
function saveProfile(){
 const name=$('nameInput').value.trim()||'Demo Patient';
 const id=$('idInput').value.trim();
 $('profileName').textContent=name;
 $('avatar').textContent=name.charAt(0).toUpperCase();
 try{localStorage.setItem('kc_demo_profile',JSON.stringify({name,id}));alert('Profile saved on this device.');}
 catch(e){alert('Browser storage is unavailable. The profile is displayed for this session only.');}
}
function loadProfile(){
 try{const p=JSON.parse(localStorage.getItem('kc_demo_profile')||'null');if(p){$('nameInput').value=p.name||'';$('idInput').value=p.id||'';$('profileName').textContent=p.name||'Demo Patient';$('avatar').textContent=(p.name||'P').charAt(0).toUpperCase();}}catch(e){}
}
function drawECG(){
 const canvas=$('ecg'),ctx=canvas.getContext('2d');let offset=0;
 function frame(){
  const w=canvas.clientWidth,h=canvas.clientHeight,dpr=window.devicePixelRatio||1;
  if(canvas.width!==Math.round(w*dpr)||canvas.height!==Math.round(h*dpr)){canvas.width=Math.round(w*dpr);canvas.height=Math.round(h*dpr);}
  ctx.setTransform(dpr,0,0,dpr,0,0);ctx.clearRect(0,0,w,h);
  ctx.strokeStyle='rgba(64,223,208,.10)';ctx.lineWidth=1;
  for(let x=0;x<w;x+=22){ctx.beginPath();ctx.moveTo(x,0);ctx.lineTo(x,h);ctx.stroke();}
  for(let y=0;y<h;y+=22){ctx.beginPath();ctx.moveTo(0,y);ctx.lineTo(w,y);ctx.stroke();}
  ctx.beginPath();ctx.strokeStyle='#40dfd0';ctx.lineWidth=2;ctx.shadowColor='#40dfd0';ctx.shadowBlur=7;
  for(let x=0;x<w;x++){
   const t=(x+offset)%150;let v=0;
   if(t>20&&t<38)v=-Math.sin((t-20)/18*Math.PI)*9;
   if(t>=43&&t<49)v=(t<46?-1:1)*(t<46?(t-43)*5:(49-t)*5);
   if(t>=49&&t<58)v=-(1-Math.abs(t-53.5)/4.5)*55;
   if(t>=58&&t<67)v=(1-Math.abs(t-62.5)/4.5)*13;
   const y=h/2+v;
   if(x===0)ctx.moveTo(x,y);else ctx.lineTo(x,y);
  }
  ctx.stroke();ctx.shadowBlur=0;offset=(offset+1)%150;requestAnimationFrame(frame);
 }
 frame();
}
updateDisplay();loadProfile();drawECG();
</script>
</body>
</html>
