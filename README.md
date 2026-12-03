# vtzimmfrom pathlib import Path
import zipfile

base = Path("/mnt/data/jogo_caca_estrelas")
base.mkdir(exist_ok=True)

html = """<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Caça às Estrelas</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main class="game">
    <header>
      <p class="eyebrow">JOGO AUTORAL</p>
      <h1>✨ Caça às Estrelas</h1>
      <p>Use as setas do teclado ou A e D para pegar as estrelas e desviar das pedras!</p>
    </header>

    <section class="hud" aria-live="polite">
      <span>Pontos: <strong id="score">0</strong></span>
      <span>Tempo: <strong id="time">30</strong>s</span>
      <button id="startButton">Começar</button>
    </section>

    <canvas id="gameCanvas" width="700" height="420" aria-label="Área do jogo"></canvas>
    <p id="message">Clique em “Começar” para jogar.</p>
    <p class="help">Dica: pegue ⭐ e fuja das pedras 🪨. Você tem 30 segundos!</p>
  </main>
  <script src="script.js"></script>
</body>
</html>
"""

css = """* { box-sizing: border-box; }
body {
  margin: 0; min-height: 100vh; display: grid; place-items: center;
  padding: 20px; color: #f7f4ff;
  font-family: system-ui, Arial, sans-serif;
  background: radial-gradient(circle at top, #35236a, #11152f 65%);
}
.game {
  width: min(760px, 100%); padding: 26px; border: 1px solid #7665b8;
  border-radius: 22px; background: #171a38; box-shadow: 0 18px 55px #08091d99;
}
header { text-align: center; }
.eyebrow { color: #f7d66b; letter-spacing: 3px; font-size: 12px; font-weight: 800; }
h1 { margin: 5px 0 8px; font-size: clamp(28px, 6vw, 42px); }
header p:last-child { color: #d4d0ed; line-height: 1.5; }
.hud { display: flex; justify-content: space-between; align-items: center; gap: 12px; margin: 20px 0 12px; flex-wrap: wrap; }
.hud span { background: #292d55; padding: 10px 14px; border-radius: 12px; }
button { border: 0; border-radius: 12px; padding: 11px 20px; color: #21183f; background: #f7d66b; font-weight: 800; cursor: pointer; }
button:hover { filter: brightness(1.08); }
canvas { display: block; width: 100%; height: auto; border: 2px solid #6559a4; border-radius: 15px; background: #101632; }
#message { min-height: 26px; text-align: center; color: #f7d66b; font-weight: 700; }
.help { text-align: center; color: #c4c0df; font-size: 14px; }
@media (max-width: 480px) { .game { padding: 16px; } .hud { justify-content: center; } }
"""

js = """const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");
const scoreEl = document.getElementById("score");
const timeEl = document.getElementById("time");
const message = document.getElementById("message");
const startButton = document.getElementById("startButton");

const player = { x: 330, y: 355, w: 42, h: 30, speed: 6 };
let stars = [], rocks = [], score = 0, timeLeft = 30;
let running = false, keys = {}, lastSpawn = 0, timerId = null;
let animationId = null;

document.addEventListener("keydown", e => {
  keys[e.key.toLowerCase()] = true;
  if (["ArrowLeft", "ArrowRight", " "].includes(e.key)) e.preventDefault();
});
document.addEventListener("keyup", e => keys[e.key.toLowerCase()] = false);

function drawBackground() {
  ctx.fillStyle = "#101632";
  ctx.fillRect(0, 0, canvas.width, canvas.height);
  ctx.fillStyle = "#ffffff";
  for (let i = 0; i < 45; i++) {
    const x = (i * 137) % canvas.width;
    const y = (i * 71) % 300;
    ctx.globalAlpha = 0.25 + (i % 4) * 0.15;
    ctx.fillRect(x, y, 2, 2);
  }
  ctx.globalAlpha = 1;
  ctx.fillStyle = "#262d58";
  ctx.fillRect(0, 390, canvas.width, 30);
}

function drawPlayer() {
  ctx.font = "38px serif";
  ctx.textAlign = "center";
  ctx.fillText("🚀", player.x + player.w / 2, player.y + 30);
}

function drawObjects() {
  ctx.textAlign = "center";
  ctx.font = "28px serif";
  stars.forEach(o => ctx.fillText("⭐", o.x, o.y));
  rocks.forEach(o => ctx.fillText("🪨", o.x, o.y));
}

function overlaps(obj) {
  return Math.abs((player.x + player.w / 2) - obj.x) < 27 &&
         Math.abs((player.y + player.h / 2) - obj.y) < 25;
}

function spawn() {
  const x = 25 + Math.random() * (canvas.width - 50);
  if (Math.random() < 0.68) stars.push({ x, y: -10, speed: 2.5 + Math.random() * 1.5 });
  else rocks.push({ x, y: -10, speed: 3 + Math.random() * 1.5 });
}

function update() {
  if (keys["arrowleft"] || keys["a"]) player.x -= player.speed;
  if (keys["arrowright"] || keys["d"]) player.x += player.speed;
  player.x = Math.max(0, Math.min(canvas.width - player.w, player.x));

  stars.forEach(o => o.y += o.speed);
  rocks.forEach(o => o.y += o.speed);

  stars = stars.filter(o => {
    if (overlaps(o)) { score++; scoreEl.textContent = score; return false; }
    return o.y < canvas.height + 30;
  });

  let hitRock = false;
  rocks = rocks.filter(o => {
    if (overlaps(o)) { hitRock = true; return false; }
    return o.y < canvas.height + 30;
  });

  if (hitRock) {
    score = Math.max(0, score - 2);
    scoreEl.textContent = score;
    message.textContent = "Ops! Você bateu em uma pedra. Tente pegar mais estrelas!";
  }
}

function loop(timestamp) {
  if (!running) return;
  if (timestamp - lastSpawn > 650) { spawn(); lastSpawn = timestamp; }
  update();
  drawBackground();
  drawObjects();
  drawPlayer();
  animationId = requestAnimationFrame(loop);
}

function endGame() {
  running = false;
  clearInterval(timerId);
  cancelAnimationFrame(animationId);
  drawBackground(); drawObjects(); drawPlayer();
  message.textContent = `Fim de jogo! Você fez ${score} ponto(s). Clique em “Jogar novamente”.`;
  startButton.textContent = "Jogar novamente";
}

function startGame() {
  cancelAnimationFrame(animationId);
  clearInterval(timerId);
  score = 0; timeLeft = 30; stars = []; rocks = [];
  player.x = 330; running = true; lastSpawn = 0;
  scoreEl.textContent = score; timeEl.textContent = timeLeft;
  message.textContent = "Boa sorte! Pegue as estrelas!";
  startButton.textContent = "Reiniciar";
  timerId = setInterval(() => {
    timeLeft--;
    timeEl.textContent = timeLeft;
    if (timeLeft <= 0) endGame();
  }, 1000);
  animationId = requestAnimationFrame(loop);
}

startButton.addEventListener("click", startGame);
drawBackground(); drawPlayer();
"""

(base / "index.html").write_text(html, encoding="utf-8")
(base / "style.css").write_text(css, encoding="utf-8")
(base / "script.js").write_text(js, encoding="utf-8")

zip_path = Path("/mnt/data/jogo_caca_estrelas.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in base.iterdir():
        z.write(p, arcname=p.name)

print("Arquivos criados:", ", ".join(p.name for p in base.iterdir()))
print("Pacote:", zip_path)
