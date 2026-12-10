# gemvora-bd
GEMVORA BD - Online Diamond Top-up Store

<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GEMVORA BD</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#101827;color:white;font-family:Arial,sans-serif}
header{text-align:center;padding:25px;background:#172b46}
header h1{color:#00e5a0;margin:0}
header p{color:#ddd}
.container{max-width:520px;margin:auto;padding:18px}
.card{background:#1e2b40;padding:17px;border-radius:13px;margin:14px 0}
h2{color:#00e5a0}
.package{display:flex;justify-content:space-between;align-items:center;border:1px solid #40516a;padding:12px;border-radius:9px;margin:9px 0}
.price{color:#00e5a0;font-weight:bold}
input,select{width:100%;padding:13px;margin:8px 0;background:#fff;border:0;border-radius:7px;font-size:16px}
button{width:100%;padding:14px;background:#00c98b;color:#071b19;border:0;border-radius:8px;font-size:17px;font-weight:bold;margin-top:10px}
.pay{background:#263a55;padding:13px;border-radius:8px;margin:10px 0}
footer{text-align:center;padding:20px;color:#aaa}
</style>
</head>
<body>

<header>
<h1>GEMVORA BD</h1>
<p>Free Fire Diamond Top Up</p>
</header>

<div class="container">

<div class="card">
<h2>💎 Diamond Packages</h2>

<div class="package"><span>25 Diamonds</span><span class="price">৳25</span></div>
<div class="package"><span>50 Diamonds</span><span class="price">৳40</span></div>
<div class="package"><span>115 Diamonds</span><span class="price">৳80</span></div>
<div class="package"><span>240 Diamonds</span><span class="price">৳160</span></div>
<div class="package"><span>355 Diamonds</span><span class="price">৳240</span></div>
<div class="package"><span>610 Diamonds</span><span class="price">৳400</span></div>
</div>

<div class="card">
<h2>📦 Place Your Order</h2>

<form id="orderForm">

<label>Free Fire Player ID</label>
<input id="player" type="text" placeholder="Enter Player ID" required>

<label>Select Diamond Package</label>
<select id="package" required>
<option value="">Select Package</option>
<option>25 Diamonds - ৳25</option>
<option>50 Diamonds - ৳40</option>
<option>115 Diamonds - ৳80</option>
<option>240 Diamonds - ৳160</option>
<option>355 Diamonds - ৳240</option>
<option>610 Diamonds - ৳400</option>
</select>

<h2>💳 Send Money Payment</h2>

<div class="pay">
<b>bKash Personal</b>
<p>01305770348</p>
</div>

<div class="pay">
<b>Nagad Personal</b>
<p>01616986127</p>
</div>

<label>Payment Method</label>
<select id="method" required>
<option value="">Select Payment Method</option>
<option>bKash Send Money</option>
<option>Nagad Send Money</option>
</select>

<label>Transaction ID</label>
<input id="trx" type="text" placeholder="Enter Transaction ID" required>

<button type="submit">Submit Order</button>
</form>
</div>

</div>

<footer>© 2026 GEMVORA BD</footer>

<script>
document.getElementById("orderForm").addEventListener("submit",function(e){
e.preventDefault();

const player=document.getElementById("player").value.trim();
const pack=document.getElementById("package").value;
const method=document.getElementById("method").value;
const trx=document.getElementById("trx").value.trim();

const message=
"GEMVORA BD Order\n"+
"Player ID: "+player+"\n"+
"Package: "+pack+"\n"+
"Payment: "+method+"\n"+
"Transaction ID: "+trx+"\n"+
"Please verify payment.";

const url="https://wa.me/8801305770348?text="+encodeURIComponent(message);
window.open(url,"_blank");
});
</script>

</body>
</html>
