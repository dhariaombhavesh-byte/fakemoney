<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fakemoney</title>

<script src="https://unpkg.com/html5-qrcode"></script>
<script src="https://cdn.jsdelivr.net/npm/qrcodejs/qrcode.min.js"></script>

<style>
body{margin:0;font-family:Arial;background:#fff;color:#000}
header{padding:15px;text-align:center;font-size:22px;font-weight:bold;border-bottom:1px solid #ddd}
.notice{text-align:center;font-size:12px;color:gray}
.screen{display:none;padding:20px}
.active{display:block}
.balance{font-size:26px;margin:20px 0}
.card{border:1px solid #000;padding:15px;border-radius:10px;margin-bottom:15px}
button{width:100%;padding:12px;margin-top:10px;background:black;color:white;border:none;border-radius:6px}
input{width:100%;padding:10px;margin-top:10px;border:1px solid #000;border-radius:5px}
.bottom{position:fixed;bottom:0;width:100%;display:flex;border-top:1px solid #ddd;background:#fff}
.bottom button{flex:1;background:white;color:black}
#reader{width:100%;margin-top:10px}
</style>
</head>

<body>

<header>Fakemoney</header>
<div class="notice">This app doesn't contain a real money</div>

<!-- HOME -->
<div id="home" class="screen active">
  <div class="balance">Balance: <b id="bal"></b></div>
  <div class="card">Bank: <b>Manorangan Bank</b></div>
</div>

<!-- SCAN -->
<div id="scan" class="screen">
  <h3>Scan & Pay</h3>

  <button onclick="openCamera()">Open Camera</button>
  <div id="reader"></div>

  <div id="receiverBox" style="display:none">
    <div class="card">Paying to: <b id="receiverName"></b></div>
    <input id="amt" placeholder="Amount">
    <input id="pinIn" type="password" placeholder="Enter PIN">
    <button onclick="pay()">Pay</button>
  </div>
</div>

<!-- EARN -->
<div id="earn" class="screen">
  <h3>Earn Fake Money</h3>
  <button onclick="earn()">Earn 10M</button>
</div>

<!-- PROFILE -->
<div id="profile" class="screen">
  <h3>Profile</h3>

  <div class="card">
    Name: <b id="uname"></b>
    <input id="newName" placeholder="Edit name">
    <button onclick="saveName()">Save</button>
  </div>

  <div class="card">
    Your QR Code (Show to receive)
    <div id="myqr"></div>
  </div>

  <div class="card">
    <input id="newPin" type="password" placeholder="Set PIN (once)">
    <button onclick="setPin()">Set PIN</button>
  </div>
</div>

<!-- NAV -->
<div class="bottom">
  <button onclick="show('home')">Home</button>
  <button onclick="show('scan')">Scan</button>
  <button onclick="show('earn')">Earn</button>
  <button onclick="show('profile')">Profile</button>
</div>

<script>
let bal = Number(localStorage.getItem("bal")) || 200000000;
let name = localStorage.getItem("name") || "User";
let pin = localStorage.getItem("pin");
let receiver = "";
let qrCam = null;

updateUI();
makeQR();

function show(id){
  document.querySelectorAll(".screen").forEach(s=>s.classList.remove("active"));
  document.getElementById(id).classList.add("active");
}

function updateUI(){
  bal.innerText = balValue() + " M";
  uname.innerText = name;
}
function balValue(){ return bal }

function earn(){
  bal += 10000000;
  localStorage.setItem("bal", bal);
  updateUI();
  alert("10M Fakemoney added");
}

function saveName(){
  if(newName.value){
    name = newName.value;
    localStorage.setItem("name", name);
    uname.innerText = name;
    makeQR();
  }
}

function setPin(){
  if(pin){ alert("PIN already set"); return; }
  if(newPin.value.length >= 4){
    pin = newPin.value;
    localStorage.setItem("pin", pin);
    alert("PIN saved");
  }
}

function makeQR(){
  myqr.innerHTML = "";
  new QRCode("myqr", {
    text: "FAKEMONEY_USER:" + name,
    width: 160,
    height: 160
  });
}

function openCamera(){
  receiverBox.style.display = "none";
  receiver = "";

  qrCam = new Html5Qrcode("reader");
  qrCam.start(
    { facingMode: "environment" },
    { fps: 10, qrbox: 250 },
    msg => {
      if(msg.startsWith("FAKEMONEY_USER:")){
        receiver = msg.split(":")[1];
        receiverName.innerText = receiver;
        receiverBox.style.display = "block";
        qrCam.stop();
      } else {
        alert("Invalid QR (Only Fakemoney QR allowed)");
      }
    }
  );
}

function pay(){
  if(!pin){ alert("Set PIN first"); return; }
  if(pinIn.value !== pin){ alert("Wrong PIN"); return; }

  let a = Number(amt.value);
  if(a > 0 && a <= bal){
    bal -= a;
    localStorage.setItem("bal", bal);
    updateUI();
    alert("Paid " + a + " M to " + receiver);
  }
}
</script>

</body>
</html><!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fakemoney</title>

<script src="https://unpkg.com/html5-qrcode"></script>
<script src="https://cdn.jsdelivr.net/npm/qrcodejs/qrcode.min.js"></script>

<style>
body{margin:0;font-family:Arial;background:#fff;color:#000}
header{padding:15px;text-align:center;font-size:22px;font-weight:bold;border-bottom:1px solid #ddd}
.notice{text-align:center;font-size:12px;color:gray}
.screen{display:none;padding:20px}
.active{display:block}
.balance{font-size:26px;margin:20px 0}
.card{border:1px solid #000;padding:15px;border-radius:10px;margin-bottom:15px}
button{width:100%;padding:12px;margin-top:10px;background:black;color:white;border:none;border-radius:6px}
input{width:100%;padding:10px;margin-top:10px;border:1px solid #000;border-radius:5px}
.bottom{position:fixed;bottom:0;width:100%;display:flex;border-top:1px solid #ddd;background:#fff}
.bottom button{flex:1;background:white;color:black}
#reader{width:100%;margin-top:10px}
</style>
</head>

<body>

<header>Fakemoney</header>
<div class="notice">This app doesn't contain a real money</div>

<!-- HOME -->
<div id="home" class="screen active">
  <div class="balance">Balance: <b id="bal"></b></div>
  <div class="card">Bank: <b>Manorangan Bank</b></div>
</div>

<!-- SCAN -->
<div id="scan" class="screen">
  <h3>Scan & Pay</h3>

  <button onclick="openCamera()">Open Camera</button>
  <div id="reader"></div>

  <div id="receiverBox" style="display:none">
    <div class="card">Paying to: <b id="receiverName"></b></div>
    <input id="amt" placeholder="Amount">
    <input id="pinIn" type="password" placeholder="Enter PIN">
    <button onclick="pay()">Pay</button>
  </div>
</div>

<!-- EARN -->
<div id="earn" class="screen">
  <h3>Earn Fake Money</h3>
  <button onclick="earn()">Earn 10M</button>
</div>

<!-- PROFILE -->
<div id="profile" class="screen">
  <h3>Profile</h3>

  <div class="card">
    Name: <b id="uname"></b>
    <input id="newName" placeholder="Edit name">
    <button onclick="saveName()">Save</button>
  </div>

  <div class="card">
    Your QR Code (Show to receive)
    <div id="myqr"></div>
  </div>

  <div class="card">
    <input id="newPin" type="password" placeholder="Set PIN (once)">
    <button onclick="setPin()">Set PIN</button>
  </div>
</div>

<!-- NAV -->
<div class="bottom">
  <button onclick="show('home')">Home</button>
  <button onclick="show('scan')">Scan</button>
  <button onclick="show('earn')">Earn</button>
  <button onclick="show('profile')">Profile</button>
</div>

<script>
let bal = Number(localStorage.getItem("bal")) || 200000000;
let name = localStorage.getItem("name") || "User";
let pin = localStorage.getItem("pin");
let receiver = "";
let qrCam = null;

updateUI();
makeQR();

function show(id){
  document.querySelectorAll(".screen").forEach(s=>s.classList.remove("active"));
  document.getElementById(id).classList.add("active");
}

function updateUI(){
  bal.innerText = balValue() + " M";
  uname.innerText = name;
}
function balValue(){ return bal }

function earn(){
  bal += 10000000;
  localStorage.setItem("bal", bal);
  updateUI();
  alert("10M Fakemoney added");
}

function saveName(){
  if(newName.value){
    name = newName.value;
    localStorage.setItem("name", name);
    uname.innerText = name;
    makeQR();
  }
}

function setPin(){
  if(pin){ alert("PIN already set"); return; }
  if(newPin.value.length >= 4){
    pin = newPin.value;
    localStorage.setItem("pin", pin);
    alert("PIN saved");
  }
}

function makeQR(){
  myqr.innerHTML = "";
  new QRCode("myqr", {
    text: "FAKEMONEY_USER:" + name,
    width: 160,
    height: 160
  });
}

function openCamera(){
  receiverBox.style.display = "none";
  receiver = "";

  qrCam = new Html5Qrcode("reader");
  qrCam.start(
    { facingMode: "environment" },
    { fps: 10, qrbox: 250 },
    msg => {
      if(msg.startsWith("FAKEMONEY_USER:")){
        receiver = msg.split(":")[1];
        receiverName.innerText = receiver;
        receiverBox.style.display = "block";
        qrCam.stop();
      } else {
        alert("Invalid QR (Only Fakemoney QR allowed)");
      }
    }
  );
}

function pay(){
  if(!pin){ alert("Set PIN first"); return; }
  if(pinIn.value !== pin){ alert("Wrong PIN"); return; }

  let a = Number(amt.value);
  if(a > 0 && a <= bal){
    bal -= a;
    localStorage.setItem("bal", bal);
    updateUI();
    alert("Paid " + a + " M to " + receiver);
  }
}
</script>

</body>
</html>
