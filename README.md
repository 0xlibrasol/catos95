<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CatOS 95 — $CAT95 Official</title>
<style>
* { box-sizing: border-box; user-select: none; }
body { background-color: #008080; background-image: radial-gradient(#006666 1px, transparent 1px); background-size: 20px 20px; font-family: 'Courier New', Courier, monospace; margin: 0; padding: 15px 15px 50px 15px; display: flex; flex-direction: column; align-items: center; justify-content: center; min-height: 100vh; color: #000; position: relative; overflow-x: hidden; }
.desktop-icons { display: flex; gap: 20px; margin-bottom: 18px; z-index: 1; }
.icon-item { display: flex; flex-direction: column; align-items: center; width: 80px; cursor: pointer; text-align: center; color: #ffffff; text-shadow: 1px 1px 0px #000000; font-size: 11px; font-weight: bold; text-decoration: none; }
.icon-box { font-size: 28px; margin-bottom: 4px; filter: drop-shadow(2px 2px 0px rgba(0,0,0,0.5)); transition: transform 0.1s; }
.icon-item:active .icon-box { transform: scale(0.92); }
.os-window { background-color: #c0c0c0; border-top: 3px solid #ffffff; border-left: 3px solid #ffffff; border-right: 3px solid #404040; border-bottom: 3px solid #404040; box-shadow: 4px 4px 0px rgba(0, 0, 0, 0.6); width: 100%; max-width: 400px; position: relative; z-index: 2; }
.title-bar { background: linear-gradient(90deg, #000080, #1084d0); color: #ffffff; font-weight: bold; padding: 6px 8px; display: flex; justify-content: space-between; align-items: center; font-size: 13px; letter-spacing: 0.5px; }
.title-controls { display: flex; gap: 4px; }
.win-control-btn { background-color: #c0c0c0; color: #000; border-top: 2px solid #ffffff; border-left: 2px solid #ffffff; border-right: 2px solid #808080; border-bottom: 2px solid #808080; font-weight: bold; font-size: 11px; width: 20px; height: 20px; display: flex; justify-content: center; align-items: center; cursor: pointer; }
.win-control-btn:active { border-top: 2px solid #808080; border-left: 2px solid #808080; border-right: 2px solid #ffffff; border-bottom: 2px solid #ffffff; }
.window-body { padding: 16px; text-align: center; }
.crt-screen { background-color: #001a1a; border-top: 3px solid #404040; border-left: 3px solid #404040; border-right: 3px solid #ffffff; border-bottom: 3px solid #ffffff; padding: 12px; margin: 0 auto 14px auto; width: 185px; height: 185px; display: flex; justify-content: center; align-items: center; position: relative; overflow: hidden; }
.crt-screen::after { content: " "; display: block; position: absolute; top: 0; left: 0; bottom: 0; right: 0; background: linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.25) 50%); background-size: 100% 4px; pointer-events: none; }
.mascot-img { max-width: 145px; max-height: 145px; object-fit: contain; animation: floatCat 2s infinite ease-in-out; }
@keyframes floatCat { 0%, 100% { transform: translateY(0px) rotate(0deg); } 50% { transform: translateY(-8px) rotate(2deg); } }
h1 { font-size: 20px; margin: 0 0 12px 0; text-transform: uppercase; letter-spacing: 1px; }
.notepad-box { background-color: #ffffe1; border: 1px solid #000000; padding: 10px 12px; text-align: left; font-size: 12.5px; line-height: 1.4; margin-bottom: 14px; box-shadow: 2px 2px 0px #808080; }
.ca-wrapper { margin-bottom: 14px; text-align: left; }
.ca-label { font-size: 11px; font-weight: bold; margin-bottom: 4px; display: block; }
.ca-box { background-color: #ffffff; border-top: 2px solid #808080; border-left: 2px solid #808080; border-right: 2px solid #ffffff; border-bottom: 2px solid #ffffff; padding: 8px; font-size: 11px; word-break: break-all; font-weight: bold; user-select: text; color: #000080; }
.action-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 10px; }
.btn-95 { background-color: #c0c0c0; border-top: 2px solid #ffffff; border-left: 2px solid #ffffff; border-right: 2px solid #404040; border-bottom: 2px solid #404040; box-shadow: 1px 1px 0px #000000; padding: 10px 6px; font-family: 'Courier New', Courier, monospace; font-weight: bold; font-size: 12.5px; cursor: pointer; text-decoration: none; color: #000000; display: flex; justify-content: center; align-items: center; gap: 6px; }
.btn-95:active { border-top: 2px solid #404040; border-left: 2px solid #404040; border-right: 2px solid #ffffff; border-bottom: 2px solid #ffffff; transform: translate(1px, 1px); }
.btn-buy { background-color: #d4ffd4; }
.modal-overlay { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0, 0, 0, 0.4); z-index: 50; justify-content: center; align-items: center; padding: 15px; }
.modal-overlay.active { display: flex; }
.modal-window { background-color: #c0c0c0; border-top: 3px solid #ffffff; border-left: 3px solid #ffffff; border-right: 3px solid #404040; border-bottom: 3px solid #404040; box-shadow: 5px 5px 0px #000000; width: 100%; max-width: 340px; }
.chart-window { max-width: 650px; width: 95%; }
.chart-frame { width: 100%; height: 420px; border: none; background: #000; display: block; }
.modal-body { padding: 15px; font-size: 12.5px; line-height: 1.5; text-align: left; }
.bottom-taskbar { position: fixed; bottom: 0; left: 0; width: 100%; background-color: #c0c0c0; border-top: 2px solid #ffffff; padding: 4px 8px; display: flex; justify-content: space-between; align-items: center; font-size: 12px; z-index: 40; }
.start-btn { font-weight: bold; padding: 3px 10px; border-top: 2px solid #ffffff; border-left: 2px solid #ffffff; border-right: 2px solid #404040; border-bottom: 2px solid #404040; cursor: pointer; display: flex; align-items: center; gap: 5px; }
.start-btn:active, .start-btn.active { border-top: 2px solid #404040; border-left: 2px solid #404040; border-right: 2px solid #ffffff; border-bottom: 2px solid #ffffff; }
.start-menu { display: none; position: fixed; bottom: 34px; left: 4px; width: 220px; background-color: #c0c0c0; border-top: 2px solid #ffffff; border-left: 2px solid #ffffff; border-right: 2px solid #404040; border-bottom: 2px solid #404040; box-shadow: 3px 3px 0px rgba(0,0,0,0.5); z-index: 100; text-align: left; }
.start-menu.show { display: flex; }
.start-sidebar { background: linear-gradient(180deg, #000080, #1084d0); color: white; writing-mode: vertical-rl; transform: rotate(180deg); padding: 8px 4px; font-weight: bold; font-size: 14px; letter-spacing: 1px; }
.start-items { flex: 1; padding: 4px 0; }
.start-item { padding: 8px 12px; font-size: 12px; cursor: pointer; display: block; text-decoration: none; color: #000; }
.start-item:hover { background-color: #000080; color: #ffffff; }
.tray-clock { border-top: 2px solid #808080; border-left: 2px solid #808080; border-right: 2px solid #ffffff; border-bottom: 2px solid #ffffff; padding: 3px 8px; font-size: 11px; }
</style>
</head>
<body>
<div class="desktop-icons">
    <div class="icon-item" onclick="openModal('modal-buy')"><div class="icon-box">💾</div><span>How_To_Buy.txt</span></div>
    <div class="icon-item" onclick="openModal('modal-road')"><div class="icon-box">📁</div><span>Roadmap_95</span></div>
    <div class="icon-item" onclick="openModal('modal-chart')"><div class="icon-box">📈</div><span>Live_Chart.exe</span></div>
</div>
<div class="os-window">
    <div class="title-bar">
        <span>🐱 CatOS_95.exe</span>
        <div class="title-controls">
            <div class="win-control-btn" onclick="playBeep(); alert('CatOS 95 running at 100% Purr-formance!')">_</div>
            <div class="win-control-btn" onclick="playBeep(); alert('System Locked! Grab your $CAT95 before moon!')">X</div>
        </div>
    </div>
    <div class="window-body">
        <div class="crt-screen">
            <img src="maskot.png" alt="CatOS 95 Mascot" class="mascot-img" onerror="this.style.display='none'; this.parentElement.innerHTML='<span style=\'font-size:65px;\'>🐱</span>';">
        </div>
        <h1>Welcome to $CAT95</h1>
        <div class="notepad-box">
            <strong>💡 DID YOU KNOW...</strong><br><br>
            The first retro feline operating system on Solana. Booting up pure 90s nostalgia straight to the moon!
        </div>
        <div class="ca-wrapper">
            <span class="ca-label">CONTRACT ADDRESS (SOLANA):</span>
            <div class="ca-box" id="ca-text">FVNfXoZy4Rt46gign16zb52NDFwEtQmcRx5EkwF4pump</div>
        </div>
        <div class="action-grid">
            <button class="btn-95" id="copy-btn" onclick="copyCA()">📋 COPY CA</button>
            <a id="pump-btn" href="#" target="_blank" class="btn-95 btn-buy" onclick="playBeep()">🚀 BUY $CAT95</a>
        </div>
        <div class="action-grid">
            <a href="https://x.com" target="_blank" class="btn-95" onclick="playBeep()">🐦 Twitter / X</a>
            <a href="https://t.me" target="_blank" class="btn-95" onclick="playBeep()">✈️ Telegram</a>
        </div>
    </div>
</div>
<div class="modal-overlay" id="modal-buy" onclick="closeModal('modal-buy')">
    <div class="modal-window" onclick="event.stopPropagation()">
        <div class="title-bar"><span>💾 How_To_Buy.txt - Notepad</span><div class="win-control-btn" onclick="closeModal('modal-buy')">X</div></div>
        <div class="modal-body">
            <strong>1. Install Phantom</strong><br>Download Phantom or Solflare wallet on your browser or phone.<br><br>
            <strong>2. Get Some SOL</strong><br>Buy Solana (SOL) on an exchange and send it to your wallet.<br><br>
            <strong>3. Swap for $CAT95</strong><br>Click "BUY $CAT95" or paste the CA on Pump.fun / Jupiter and swap!
        </div>
    </div>
</div>
<div class="modal-overlay" id="modal-road" onclick="closeModal('modal-road')">
    <div class="modal-window" onclick="event.stopPropagation()">
        <div class="title-bar"><span>📁 C:\CatOS95\Roadmap</span><div class="win-control-btn" onclick="closeModal('modal-road')">X</div></div>
        <div class="modal-body">
            <strong>[PHASE 1] Booting Up</strong><br>• Launch on Pump.fun<br>• CatOS 95 Website v1.0<br>• Community Raid Initiation<br><br>
            <strong>[PHASE 2] Overclocking</strong><br>• Raydium DEX Graduation<br>• DexScreener &amp; Birdeye Trending<br>• 1,000+ Feline Holders<br><br>
            <strong>[PHASE 3] Moon OS</strong><br>• CatOS Mini-Games &amp; Memes<br>• Global CEX Listings
        </div>
    </div>
</div>
<div class="modal-overlay" id="modal-chart" onclick="closeModal('modal-chart')">
    <div class="modal-window chart-window" onclick="event.stopPropagation()">
        <div class="title-bar"><span>📈 Live_Chart.exe - $CAT95 (DexScreener)</span><div class="win-control-btn" onclick="closeModal('modal-chart')">X</div></div>
        <div class="modal-body" style="padding: 4px;">
            <iframe id="dex-frame" class="chart-frame" src=""></iframe>
        </div>
    </div>
</div>
<div class="start-menu" id="startMenu">
    <div class="start-sidebar">CatOS 95</div>
    <div class="start-items">
        <a id="pump-start" href="#" target="_blank" class="start-item" onclick="playBeep()">🚀 Buy on Pump.fun</a>
        <div class="start-item" onclick="openModal('modal-chart'); toggleStart();">📈 Open Live Chart</div>
        <div class="start-item" onclick="copyCA(); toggleStart();">📋 Copy Contract Address</div>
        <div class="start-item" onclick="openModal('modal-buy'); toggleStart();">💾 How to Buy</div>
        <div class="start-item" onclick="openModal('modal-road'); toggleStart();">📁 View Roadmap</div>
    </div>
</div>
<div class="bottom-taskbar">
    <div class="start-btn" id="startBtn" onclick="toggleStart()">🪟 Start</div>
    <div class="tray-clock" id="clock">12:00 PM</div>
</div>
<script>
const ca = "FVNfXoZy4Rt46gign16zb52NDFwEtQmcRx5EkwF4pump";
const pumpUrl = ["https://pump.fun", "coin", ca].join("/");
const dexUrl = ["https://dexscreener.com", "solana", ca].join("/") + "?embed=1&theme=dark&trades=0&info=0";

document.getElementById('pump-btn').href = pumpUrl;
document.getElementById('pump-start').href = pumpUrl;
document.getElementById('dex-frame').src = dexUrl;

function playBeep() { try { const ctx = new (window.AudioContext || window.webkitAudioContext)(); const osc = ctx.createOscillator(); const gain = ctx.createGain(); osc.type = 'square'; osc.frequency.setValueAtTime(600, ctx.currentTime); gain.gain.setValueAtTime(0.05, ctx.currentTime); osc.connect(gain); gain.connect(ctx.destination); osc.start(); osc.stop(ctx.currentTime + 0.05); } catch (e) {} }
function openModal(id) { playBeep(); document.getElementById(id).classList.add('active'); }
function closeModal(id) { playBeep(); document.getElementById(id).classList.remove('active'); }
function copyCA() { playBeep(); const btn = document.getElementById('copy-btn'); if (navigator.clipboard && window.isSecureContext) { navigator.clipboard.writeText(ca).then(() => showCopied(btn)).catch(() => fallbackCopy(btn)); } else { fallbackCopy(btn); } }
function fallbackCopy(btn) { const textArea = document.createElement("textarea"); textArea.value = ca; document.body.appendChild(textArea); textArea.select(); try { document.execCommand('copy'); showCopied(btn); } catch (err) { alert("Copy CA manually: " + ca); } document.body.removeChild(textArea); }
function showCopied(btn) { const original = btn.innerHTML; btn.innerHTML = "✅ COPIED!"; setTimeout(() => { btn.innerHTML = original; }, 2000); }
function toggleStart() { playBeep(); document.getElementById('startMenu').classList.toggle('show'); document.getElementById('startBtn').classList.toggle('active'); }
document.addEventListener('click', function(event) { const menu = document.getElementById('startMenu'); const btn = document.getElementById('startBtn'); if (!menu.contains(event.target) && !btn.contains(event.target)) { menu.classList.remove('show'); btn.classList.remove('active'); } });
function updateClock() { const now = new Date(); document.getElementById('clock').innerText = now.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'}); }
setInterval(updateClock, 1000); updateClock();
</script>
</body>
</html>