<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Qur'on AI</title>

<style>
* {
  box-sizing: border-box;
}
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #071d19;
  color: white;
}
header {
  text-align: center;
  padding: 25px 15px;
  background: #103c30;
}
header h1 {
  color: #e6c879;
  font-size: 30px;
}
.container {
  padding: 20px;
  max-width: 600px;
  margin: auto;
}
.card {
  background: #12372e;
  border-radius: 15px;
  padding: 20px;
  margin-bottom: 18px;
}
h2 {
  color: #e6c879;
}
input {
  width: 100%;
  padding: 15px;
  border-radius: 10px;
  border: none;
  font-size: 16px;
}
button {
  width: 100%;
  padding: 15px;
  margin-top: 12px;
  border: none;
  border-radius: 10px;
  background: #d5b45c;
  color: #10251e;
  font-size: 17px;
  font-weight: bold;
}
#answer {
  line-height: 1.7;
  white-space: pre-wrap;
}
footer {
  text-align: center;
  padding: 20px;
  color: #d5b45c;
}
</style>
</head>

<body>

<header>
  <h1>☪ QUR'ON AI</h1>
  <p>Qur'on va Islomiy bilimlar yordamchisi</p>
</header>

<div class="container">

  <div class="card">
    <h2>Assalomu alaykum!</h2>
    <p>Qur'on AI yordamchisiga xush kelibsiz.</p>
    <p>O'zingizni qiziqtirgan savolni yozing.</p>
  </div>

  <div class="card">
    <h2>🤖 AI yordamchi</h2>

    <input
      id="question"
      type="text"
      placeholder="Masalan: Fotiha surasi ma'nosi"
    >

    <button onclick="askAI()">Savol berish</button>

    <div id="answer"></div>
  </div>

  <div class="card">
    <h2>📖 Qur'on</h2>
    <p>Qur'on suralari va oyatlarini o'rganish bo'limi.</p>
  </div>

  <div class="card">
    <h2>🤲 Duolar</h2>
    <p>Kundalik duolar va zikrlar bo'limi.</p>
  </div>

</div>

<footer>
  QUR'ON AI © 2026
</footer>

<script>
function askAI() {
  let q = document.getElementById("question").value.trim();
  let a = document.getElementById("answer");

  if (!q) {
    a.innerText = "Iltimos, savolingizni yozing.";
    return;
  }

  a.innerText =
    "Savolingiz qabul qilindi.\n\n" +
    "Savol: " + q +
    "\n\nAI javob tizimi keyingi bosqichda ulanadi.";
}
</script>

</body>
</html>
