
<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#090909">
<title>ZENTRA AI</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090909;color:white;font-family:Arial,sans-serif}
header{padding:22px;border-bottom:1px solid #252525;display:flex;align-items:center;gap:12px}
.logo{font-size:27px;font-weight:bold;letter-spacing:2px}
.logo span{color:#999}
main{max-width:750px;margin:auto;padding:25px 18px}
h1{font-size:34px;margin-top:55px}
p{color:#aaa;line-height:1.6}
.features{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;margin:30px 0}
.feature{background:#171717;border:1px solid #303030;padding:19px;border-radius:14px;color:white}
.feature b{display:block;margin-top:10px}
.chat{background:#171717;border:1px solid #333;border-radius:16px;padding:12px;display:flex;gap:8px;margin-top:30px}
input{background:transparent;color:white;border:0;outline:none;flex:1;min-width:0;font-size:15px}
button{background:white;color:black;border:0;border-radius:10px;padding:12px 16px;font-weight:bold}
#answer{margin-top:20px;line-height:1.6;white-space:pre-wrap}
footer{text-align:center;color:#666;padding:35px;font-size:12px}
</style>
</head>
<body>
<header>
<div class="logo">ZENTRA <span>AI</span></div>
</header>
<main>
<h1>Il futuro è qui.</h1>
<p>Benvenuto su ZENTRA AI. La tua intelligenza artificiale personale, sempre con te.</p>

<div class="features">
<div class="feature">💬<b>Chat AI</b><small>Parla con l'intelligenza artificiale</small></div>
<div class="feature">🎨<b>Crea immagini</b><small>Trasforma le tue idee in immagini</small></div>
<div class="feature">🎙️<b>Assistente vocale</b><small>Usa la tua voce</small></div>
<div class="feature">🌍<b>Traduzioni</b><small>Traduci in tante lingue</small></div>
<div class="feature">📝<b>Scrittura</b><small>Crea testi e documenti</small></div>
<div class="feature">💻<b>Programmazione</b><small>Scrivi e analizza codice</small></div>
<div class="feature">📷<b>Analisi foto</b><small>Scopri cosa c'è nelle immagini</small></div>
<div class="feature">🧠<b>Assistente personale</b><small>Organizza le tue idee</small></div>
</div>

<h2>Parla con ZENTRA AI</h2>
<div class="chat">
<input id="question" placeholder="Scrivi un messaggio...">
<button onclick="sendMessage()">Invia</button>
</div>
<div id="answer"></div>
</main>
<footer>© 2026 ZENTRA AI · All rights reserved</footer>

<script>
function sendMessage(){
const q=document.getElementById("question");
const a=document.getElementById("answer");
if(!q.value.trim())return;
a.textContent="Hai scritto: "+q.value+
"\n\nLa connessione al motore AI sarà attivata nel prossimo passaggio.";
q.value="";
}
</script>
</body>
</html>
