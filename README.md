<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>🚗 BoomBot 遥控器</title>
<style>
  * { margin:0; padding:0; box-sizing:border-box; -webkit-tap-highlight-color:transparent; }
  
  body {
    background: #0a0a14;
    font-family: 'Segoe UI', Arial, sans-serif;
    display: flex;
    flex-direction: column;
    align-items: center;
    height: 100vh;
    overflow: hidden;
    user-select: none;
    -webkit-user-select: none;
    touch-action: manipulation;
  }
  
  /* ===== 顶部状态栏 ===== */
  .header {
    width: 100%;
    padding: 12px 16px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: #111122;
    border-bottom: 2px solid #1a1a3a;
  }
  .status { color:#888; font-size:14px; display:flex; align-items:center; gap:8px; }
  .status-dot { width:10px; height:10px; border-radius:50%; background:#ff3333; display:inline-block; }
  .status-dot.on { background:#00ff88; box-shadow:0 0 10px #00ff88; }
  
  .btn-connect {
    background: #00ff88;
    color: #0a0a14;
    border: none;
    padding: 10px 24px;
    border-radius: 20px;
    font-size: 15px;
    font-weight: bold;
    cursor: pointer;
  }
  .btn-connect:active { background:#00cc6a; }
  .btn-connect.connected { background:#ff4444; color:white; }
  
  /* ===== 速度显示 ===== */
  .speed-display {
    color: #aaa;
    font-size: 13px;
    text-align: center;
    margin-top: 8px;
  }
  .speed-val { color:#00ff88; font-size:24px; font-weight:bold; }
  
  /* ===== 十字方向键 D-Pad ===== */
  .dpad-container {
    margin-top: 20px;
    display: grid;
    grid-template-columns: 90px 90px 90px;
    grid-template-rows: 90px 90px 90px;
    gap: 6px;
  }
  .dpad-btn {
    background: #1a1a3a;
    border: 2px solid #2a2a5a;
    border-radius: 16px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 32px;
    color: #ccc;
    cursor: pointer;
    transition: all 0.1s;
    position: relative;
  }
  .dpad-btn:active, .dpad-btn.pressed {
    background: #00ff88;
    color: #0a0a14;
    border-color: #00ff88;
    transform: scale(0.93);
    box-shadow: 0 0 25px rgba(0,255,136,0.5);
  }
  .dpad-empty { background:transparent; border:none; }
  .dpad-center {
    background: #151530;
    border-color: #2a2a5a;
    font-size: 18px;
    font-weight: bold;
  }
  .dpad-center:active, .dpad-center.pressed {
    background: #ff4444;
    border-color: #ff4444;
    color: white;
    box-shadow: 0 0 20px rgba(255,68,68,0.6);
  }
  
  /* 方向按钮图标 */
  .arrow-up::after    { content:'▲'; }
  .arrow-down::after  { content:'▼'; }
  .arrow-left::after  { content:'◀'; }
  .arrow-right::after { content:'▶'; }
  
  /* ===== 滑块 ===== */
  .sliders {
    width: 90%;
    max-width: 340px;
    margin-top: 20px;
  }
  .slider-group {
    margin: 10px 0;
  }
  .slider-label {
    color: #aaa;
    font-size: 13px;
    display: flex;
    justify-content: space-between;
  }
  .slider-label span:last-child { color:#00ff88; font-weight:bold; }
  
  input[type=range] {
    -webkit-appearance: none;
    width: 100%;
    height: 8px;
    border-radius: 4px;
    background: #1a1a3a;
    outline: none;
    margin-top: 6px;
  }
  input[type=range]::-webkit-slider-thumb {
    -webkit-appearance: none;
    width: 36px;
    height: 36px;
    border-radius: 50%;
    background: #00ff88;
    cursor: pointer;
    border: 3px solid #0a0a14;
    box-shadow: 0 0 15px rgba(0,255,136,0.4);
  }
  
  /* ===== 提示 ===== */
  .hint {
    color: #555;
    font-size: 11px;
    margin-top: 10px;
    text-align: center;
  }
  
  /* iOS 不支持提示 */
  .no-bt {
    display: none;
    color: #ff6666;
    text-align: center;
    margin-top: 40px;
    padding: 20px;
    font-size: 16px;
  }
</style>
</head>
<body>

<!-- ===== 顶部 ===== -->
<div class="header">
  <div class="status">
    <span class="status-dot" id="statusDot"></span>
    <span id="statusText">未连接</span>
  </div>
  <button class="btn-connect" id="btnConnect" onclick="doConnect()">🔗 连接 BoomBot</button>
</div>

<div class="speed-display">
  速度 <span class="speed-val" id="speedVal">150</span>
  &nbsp;|&nbsp; 转弯 <span class="speed-val" id="turnVal">5</span>
</div>

<!-- ===== 十字方向键 ===== -->
<div class="dpad-container">
  <div class="dpad-empty"></div>
  <button class="dpad-btn arrow-up" id="btnUp"></button>
  <div class="dpad-empty"></div>
  
  <button class="dpad-btn arrow-left" id="btnLeft"></button>
  <button class="dpad-btn dpad-center" id="btnStop">STOP</button>
  <button class="dpad-btn arrow-right" id="btnRight"></button>
  
  <div class="dpad-empty"></div>
  <button class="dpad-btn arrow-down" id="btnDown"></button>
  <div class="dpad-empty"></div>
</div>

<!-- ===== 滑块 ===== -->
<div class="sliders">
  <div class="slider-group">
    <div class="slider-label"><span>⚡ 速度</span><span id="lblSpeed">150</span></div>
    <input type="range" id="speedSlider" min="60" max="255" value="150" step="5">
  </div>
  <div class="slider-group">
    <div class="slider-label"><span>🔄 转弯灵敏度</span><span id="lblTurn">5</span></div>
    <input type="range" id="turnSlider" min="1" max="9" value="5" step="1">
  </div>
</div>

<div class="hint" id="hintArea">💡 按住方向键控制小车 · 松手自动停止</div>
<div class="no-bt" id="noBtArea">⚠️ 您的浏览器不支持 Web Bluetooth<br>请使用 Android 版 Chrome 浏览器打开</div>

<script>
// ==================== BLE 相关 ====================
const SERVICE_UUID = '6e400001-b5a3-f393-e0a9-e50e24dcca9e';
const RX_CHAR_UUID = '6e400002-b5a3-f393-e0a9-e50e24dcca9e';

let bleDevice = null;
let bleChar = null;
let connected = false;
let currentCmd = '';  // 当前正在执行的指令
let lastSent = '';    // 上一次发送的指令（避免重复发送）

// ==================== UI 元素 ====================
const statusDot   = document.getElementById('statusDot');
const statusText  = document.getElementById('statusText');
const btnConnect  = document.getElementById('btnConnect');
const speedSlider = document.getElementById('speedSlider');
const turnSlider  = document.getElementById('turnSlider');
const lblSpeed    = document.getElementById('lblSpeed');
const lblTurn     = document.getElementById('lblTurn');
const speedVal    = document.getElementById('speedVal');
const turnVal     = document.getElementById('turnVal');
const noBtArea    = document.getElementById('noBtArea');

// ==================== 检查 Web Bluetooth 支持 ====================
if (!navigator.bluetooth) {
  noBtArea.style.display = 'block';
  btnConnect.disabled = true;
  btnConnect.textContent = '❌ 不支持';
}

// ==================== 连接/断开 ====================
async function doConnect() {
  if (connected) {
    // 断开
    if (bleDevice && bleDevice.gatt.connected) {
      bleDevice.gatt.disconnect();
    }
    updateUI(false);
    return;
  }
  
  try {
    statusText.textContent = '正在扫描...';
    btnConnect.textContent = '⏳ 扫描中...';
    
    bleDevice = await navigator.bluetooth.requestDevice({
      filters: [{ name: 'BoomBot' }],
      optionalServices: [SERVICE_UUID]
    });
    
    statusText.textContent = '正在连接...';
    const server = await bleDevice.gatt.connect();
    const service = await server.getPrimaryService(SERVICE_UUID);
    bleChar = await service.getCharacteristic(RX_CHAR_UUID);
    
    bleDevice.addEventListener('gattserverdisconnected', () => {
      updateUI(false);
    });
    
    updateUI(true);
  } catch (err) {
    console.error('连接失败:', err);
    statusText.textContent = '连接失败';
    btnConnect.textContent = '🔗 重试连接';
  }
}

function updateUI(isConnected) {
  connected = isConnected;
  if (isConnected) {
    statusDot.className = 'status-dot on';
    statusText.textContent = '已连接 BoomBot';
    btnConnect.textContent = '❌ 断开';
    btnConnect.classList.add('connected');
  } else {
    statusDot.className = 'status-dot';
    statusText.textContent = '未连接';
    btnConnect.textContent = '🔗 连接 BoomBot';
    btnConnect.classList.remove('connected');
    bleChar = null;
  }
}

// ==================== 发送指令 ====================
async function sendCmd(cmd) {
  if (!connected || !bleChar) return;
  if (cmd === lastSent) return;  // 不重复发送相同指令
  
  try {
    const encoder = new TextEncoder();
    await bleChar.writeValue(encoder.encode(cmd));
    lastSent = cmd;
    currentCmd = cmd;
    console.log('发送:', cmd);
  } catch (err) {
    console.error('发送失败:', err);
    updateUI(false);
  }
}

// ==================== 获取当前速度和转弯程度 ====================
function getSpeed()  { return parseInt(speedSlider.value); }
function getTurn()   { return parseInt(turnSlider.value); }

// ==================== 按钮事件绑定 ====================
function setupButton(id, cmdFunc) {
  const btn = document.getElementById(id);
  
  btn.addEventListener('pointerdown', (e) => {
    e.preventDefault();
    btn.classList.add('pressed');
    const cmd = cmdFunc();
    if (cmd) sendCmd(cmd);
  });
  
  btn.addEventListener('pointerup', (e) => {
    e.preventDefault();
    btn.classList.remove('pressed');
    sendCmd('S');  // 松手停
  });
  
  btn.addEventListener('pointerleave', (e) => {
    btn.classList.remove('pressed');
    sendCmd('S');
  });
  
  // 防止双击缩放
  btn.addEventListener('touchstart', (e) => e.preventDefault());
}

setupButton('btnUp',    () => { return 'F'; });
setupButton('btnDown',  () => { return 'B'; });
setupButton('btnLeft',  () => { return 'L' + getTurn(); });
setupButton('btnRight', () => { return 'R' + getTurn(); });

// 停止按钮（只发送一次 S）
document.getElementById('btnStop').addEventListener('pointerdown', (e) => {
  e.preventDefault();
  sendCmd('S');
});

// ==================== 滑块事件 ====================
speedSlider.addEventListener('input', () => {
  lblSpeed.textContent = speedSlider.value;
  speedVal.textContent = speedSlider.value;
  // 如果正在前进/后退，用新速度重新发送
  if (currentCmd === 'F') sendCmd('F');
  if (currentCmd === 'B') sendCmd('B');
});

turnSlider.addEventListener('input', () => {
  lblTurn.textContent = turnSlider.value;
  turnVal.textContent = turnSlider.value;
  // 如果正在转弯，用新灵敏度重新发送
  if (currentCmd.startsWith('L')) sendCmd('L' + getTurn());
  if (currentCmd.startsWith('R')) sendCmd('R' + getTurn());
});

// ==================== 初始状态 ====================
lblSpeed.textContent = '150';
lblTurn.textContent = '5';
speedVal.textContent = '150';
turnVal.textContent = '5';
</script>
</body>
</html>
