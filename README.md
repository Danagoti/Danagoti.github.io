# Danagoti.github.io
DaanaGoti Ludo Game
<!DOCTYPE html>
<html lang="ur">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>DaanaGoti - Ludo Game</title>
<style>
body{font-family:sans-serif;text-align:center;background:#1a1a2e;color:white;margin:0;padding:20px}
h1{color:#ffd700;font-size:42px;margin:10px}
p{color:#ccc}
.board{display:grid;grid-template-columns:1fr 1fr;gap:10px;max-width:340px;margin:20px auto}
.box{height:150px;border-radius:16px;display:flex;align-items:center;justify-content:center;font-size:50px}
.red{background:#e63946}.green{background:#2a9d8f}.yellow{background:#e9c46a}.blue{background:#457b9d}
#dice{font-size:90px;margin:10px}
button{background:#ffd700;color:black;border:none;padding:16px 40px;font-size:22px;border-radius:30px;font-weight:bold}
</style>
</head>
<body>
<h1>🎲 DaanaGoti</h1>
<p>Pakistan ki apni Ludo Game</p>
<div class="board">
<div class="box red">🔴</div>
<div class="box green">🟢</div>
<div class="box yellow">🟡</div>
<div class="box blue">🔵</div>
</div>
<div id="dice">🎲</div>
<button onclick="roll()">Daana Phenko</button>
<p id="msg">Button dabao, daana phenko!</p>
<script>
function roll(){
  let n=Math.floor(Math.random()*6)+1;
  let faces=["⚀","⚁","⚂","⚃","⚄","⚅"];
  document.getElementById("dice").innerText=faces[n-1];
  document.getElementById("msg").innerText = n==6 ? "Chhakka! Goti bahir nikalo!" : "Aya: "+n;
}
</script>
</body>
</html>
