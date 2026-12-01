# Quran-ai-uz
Oʻzbekcha Quan ai yordamchisi
<!DOCTYPE html><html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Qur'on AI</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 font-family:Arial,sans-serif;
 background:#071c18;
 color:white;
 text-align:center;
}
header{
 padding:25px;
 background:#103c30;
}
h1{color:#e6c77b;font-size:30px}
main{padding:25px 18px}
.box{
 max-width:500px;
 margin:20px auto;
 padding:22px;
 background:#12382e;
 border-radius:18px;
}
input{
 width:100%;
 padding:15px;
 border-radius:10px;
 border:none;
 font-size:16px;
}
button{
 margin-top:15px;
 padding:14px 25px;
 border:0;
 border-radius:10px;
 background:#d9b765;
 color:#10251d;
 font-size:17px;
 font-weight:bold;
}
#answer{
 margin-top:20px;
 line-height:1.7;
 text-align:left;
}
footer{padding:25px;color:#bbb}
</style>
</head>
<body>
<header>
<h1>☪ QUR'ON AI</h1>
<p>Qur'on va islomiy bilimlar yordamchisi</p>
</header>
<main>
<div class="box">
<h2>Assalomu alaykum!</h2>
<p>Qur'on va islom haqida savolingizni yozing.</p>
<input id="question" placeholder="Savolingizni kiriting...">
<button onclick="ask()">Savol yuborish</button>
<div id="answer"></div>
</div>
</main>
<footer>QUR'ON AI © 2026</footer>
<script>
function ask(){
let q=document.getElementById("question").value.trim();
if(!q){
document.getElementById("answer").innerText="Iltimos, savolingizni yozing.";
return;
}
document.getElementById("answer").innerText=
"Rahmat! Savolingiz qabul qilindi: "+q+
". AI javob tizimi keyingi bosqichda ulanadi.";
}
</script>
</body>
</html>
