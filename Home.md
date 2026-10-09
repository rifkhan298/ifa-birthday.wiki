Welcome to the ifa-birthday wiki!
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>A birthday surprise</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,800&family=Nunito:wght@400;600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --ink: #0F3D3E;
    --rose: #FF6B8B;
    --rose-deep: #C2255C;
    --coral: #FF9B71;
    --aqua: #2EC4B6;
    --butter: #FFD166;
  }
  * { box-sizing: border-box; margin: 0; }
  [hidden] { display: none !important; }

  body {
    min-height: 100vh;
    color: var(--ink);
    font-family: "Nunito", system-ui, sans-serif;
    background: linear-gradient(160deg, #DDF6EE 0%, #FFF3E8 50%, #FFE0EA 100%) fixed;
    overflow-x: hidden;
  }
  body::before, body::after {
    content: ""; position: fixed; border-radius: 50%; z-index: -1; filter: blur(50px); opacity: .55;
  }
  body::before { width: 320px; height: 320px; background: #9FEBDD; top: -90px; left: -90px; }
  body::after  { width: 360px; height: 360px; background: #FFB8CC; bottom: -120px; right: -100px; }

  .stage { min-height: 100vh; display: grid; place-items: center; padding: 2rem 1rem; }
  .page { width: min(100%, 30rem); text-align: center; }
  .enter { animation: rise .6s ease both; }
  @keyframes rise { from { opacity: 0; transform: translateY(14px); } to { opacity: 1; transform: none; } }

  .card {
    background: rgba(255,255,255,.75);
    -webkit-backdrop-filter: blur(10px); backdrop-filter: blur(10px);
    border: 1px solid #fff; border-radius: 28px;
    padding: 2rem 1.5rem;
    box-shadow: 0 20px 50px rgba(15,61,62,.12);
  }
  h1 {
    font-family: "Fraunces", serif; font-weight: 800;
    font-size: clamp(2rem, 8vw, 3.2rem); line-height: 1.1;
  }
  .lead { margin: .75rem 0 1.5rem; font-size: 1.05rem; }

  /* Lock form */
  form { text-align: left; }
  label { display: block; font-weight: 700; margin: 1rem 0 .35rem; }
  input {
    width: 100%; font: inherit; color: var(--ink);
    padding: .8rem 1rem; border-radius: 14px;
    border: 2px solid #BFE9DF; background: #fff;
  }
  input:focus-visible { outline: none; border-color: var(--aqua); box-shadow: 0 0 0 4px rgba(46,196,182,.25); }
  .error { min-height: 1.4em; margin-top: .75rem; color: var(--rose-deep); font-weight: 600; }
  .btn {
    display: block; width: 100%; margin-top: .75rem;
    font: inherit; font-weight: 700; color: #fff; background: var(--ink);
    border: 0; border-radius: 999px; padding: .9rem 1.2rem; cursor: pointer;
    transition: background .2s;
  }
  .btn:hover { background: var(--rose-deep); }
  .btn:focus-visible { outline: 3px solid var(--aqua); outline-offset: 3px; }
  .shake { animation: shake .4s; }
  @keyframes shake { 20%, 60% { transform: translateX(-8px); } 40%, 80% { transform: translateX(8px); } }

  /* Birthday page */
  .niece {
    font-family: "Fraunces", serif; font-weight: 600;
    font-size: 1.35rem; color: var(--rose-deep); margin-top: .6rem;
  }
  .hint { margin-top: 1.25rem; min-height: 1.6em; font-size: 1.05rem; }

  .cake { position: relative; width: 260px; margin: 3rem auto 2rem; }
  .tier { margin: 0 auto; border-radius: 14px 14px 6px 6px; position: relative; }
  .tier.top { width: 150px; height: 70px; background: var(--rose); }
  .tier.bottom { width: 240px; height: 90px; background: var(--aqua); margin-top: -2px; }
  .tier::before {
    content: ""; position: absolute; inset: 0 0 auto 0; height: 22px;
    background: #fff; border-radius: 14px 14px 22px 22px;
    -webkit-mask: radial-gradient(circle 9px at 12px 22px, #0000 98%, #000) 0 0 / 24px 100%;
            mask: radial-gradient(circle 9px at 12px 22px, #0000 98%, #000) 0 0 / 24px 100%;
  }
  .plate { width: 280px; height: 14px; background: var(--ink); border-radius: 8px; margin: 0 auto; }
  .candles { position: absolute; left: 50%; top: -52px; transform: translateX(-50%); display: flex; gap: 22px; }
  .candle { width: 12px; height: 46px; border-radius: 3px; position: relative; border: 0; padding: 0; cursor: pointer; }
  .candle:nth-child(1) { background: var(--butter); }
  .candle:nth-child(2) { background: var(--coral); }
  .candle:nth-child(3) { background: var(--butter); }
  .flame {
    position: absolute; left: 50%; top: -24px; width: 14px; height: 22px; margin-left: -7px;
    background: radial-gradient(circle at 50% 70%, #fff6c9, var(--butter) 45%, var(--coral));
    border-radius: 50% 50% 50% 50% / 65% 65% 35% 35%;
    transform-origin: 50% 100%;
    animation: flicker .6s ease-in-out infinite alternate;
  }
  .candle.out .flame { display: none; }
  .candle:focus-visible { outline: 3px solid var(--ink); outline-offset: 6px; }
  @keyframes flicker {
    from { transform: scale(1, 1) rotate(-3deg); }
    to { transform: scale(.9, 1.1) rotate(3deg); }
  }

  .wishes {
    display: grid; gap: .7rem; text-align: center;
    opacity: 0; transform: translateY(12px); pointer-events: none;
    transition: opacity .6s, transform .6s;
  }
  .wishes.show { opacity: 1; transform: none; pointer-events: auto; }
  .wishes p { font-size: 1.1rem; line-height: 1.6; }
  .wishes .head { font-family: "Fraunces", serif; font-weight: 600; font-size: 1.5rem; }
  .wishes .btn { margin-top: .5rem; }

  canvas { position: fixed; inset: 0; pointer-events: none; z-index: 10; }
  @media (prefers-reduced-motion: reduce) {
    .flame, .enter, .shake { animation: none; }
    .wishes { transition: none; }
  }
</style>
</head>
<body>
<main class="stage">

  <!-- Page 1: name and birthday check -->
  <section class="page" id="lock">
    <div class="card" id="lockCard">
      <h1>A little surprise is waiting</h1>
      <p class="lead">Enter your name and your birthday to open it.</p>
      <form id="lockForm" novalidate>
        <label for="nameInput">Your name</label>
        <input id="nameInput" type="text" autocomplete="off" placeholder="Name">
        <label for="dobInput">Your birthday</label>
        <input id="dobInput" type="text" inputmode="numeric" autocomplete="off" placeholder="YYYY.MM.DD">
        <p class="error" id="error" role="alert"></p>
        <button class="btn" type="submit">Open my surprise</button>
      </form>
    </div>
  </section>

  <!-- Page 2: birthday wishes -->
  <section class="page" id="party" hidden>
    <h1 id="title" tabindex="-1">Happy Birthday, Ifa!</h1>
    <p class="niece">To my lovely niece</p>
    <p class="hint" id="hint">Blow out the candles: tap each flame.</p>

    <div class="cake">
      <div class="candles">
        <button class="candle" aria-label="Blow out candle 1"><span class="flame"></span></button>
        <button class="candle" aria-label="Blow out candle 2"><span class="flame"></span></button>
        <button class="candle" aria-label="Blow out candle 3"><span class="flame"></span></button>
      </div>
      <div class="tier top"></div>
      <div class="tier bottom"></div>
      <div class="plate"></div>
    </div>

    <div class="card wishes" id="wishes" aria-live="polite">
      <p class="head">Make a wish, Ifa!</p>
      <p>🎂🎉 Happy Birthday, my sweetest Ifa! ❤️👑 On this special day, 10th October, I pray that Allah blesses you with endless happiness, good health, success, and a beautiful life filled with love and peace. 🤲🏻💖 May your innocent smile always shine bright, and may every new year of your life bring you countless reasons to smile. 🌸✨ You are a precious blessing, and I hope your day is as beautiful and special as you are! 🥹🫶🏻💕.</p>
      <p>🌷💝 Dear Ifa, may Allah guide you towards the right path, protect you from every hardship, and grant you all the beautiful things your heart wishes for. 🤲🏻✨ May you grow into a wonderful person with a kind heart, a strong mind, and a bright future ahead. 🌙💗 Never stop smiling, dreaming, and spreading happiness wherever you go. 🦋🎀 Once again, Happy Birthday, my little princess Ifa! 👑🎂 May Allah's blessings always be with you, today and forever. ❤️🥳.</p>
      <button class="btn" id="again" type="button">Light the candles again</button>
    </div>
  </section>

</main>
<canvas id="confetti"></canvas>

<script>
  const $ = (s) => document.querySelector(s);

  /* ---- Page 1: check name and birthday ---- */
  const NAME = "ifa";
  const BIRTHDAYS = ["20091010", "10102009"]; // 2009.10.10 written either way

  $("#lockForm").addEventListener("submit", (e) => {
    e.preventDefault();
    const nameOk = $("#nameInput").value.trim().toLowerCase() === NAME;
    const dobOk = BIRTHDAYS.includes($("#dobInput").value.replace(/\D/g, ""));

    if (nameOk && dobOk) { unlock(); return; }

    $("#error").textContent =
      !nameOk && !dobOk ? "The name and birthday don't match. Try again." :
      !nameOk ? "That name doesn't match. Try again." :
      "That birthday doesn't match. Use YYYY.MM.DD.";
    const card = $("#lockCard");
    card.classList.remove("shake"); void card.offsetWidth; card.classList.add("shake");
  });

  function unlock() {
    $("#lock").hidden = true;
    $("#party").hidden = false;
    $("#party").classList.add("enter");
    window.scrollTo(0, 0);
    $("#title").focus();
  }

  /* ---- Page 2: candles and wishes ---- */
  const candles = [...document.querySelectorAll(".candle")];
  const wishes = $("#wishes");
  const hint = $("#hint");
  const reduce = matchMedia("(prefers-reduced-motion: reduce)").matches;

  candles.forEach((c) => c.addEventListener("click", () => {
    c.classList.add("out");
    const left = candles.filter((x) => !x.classList.contains("out")).length;
    hint.textContent = left ? `${left} to go!` : "";
    if (!left) celebrate();
  }));

  $("#again").addEventListener("click", () => {
    candles.forEach((c) => c.classList.remove("out"));
    wishes.classList.remove("show");
    hint.textContent = "Blow out the candles: tap each flame.";
  });

  /* ---- Confetti ---- */
  const canvas = $("#confetti"), ctx = canvas.getContext("2d");
  let pieces = [], raf;
  const colors = ["#FF6B8B", "#FF9B71", "#2EC4B6", "#FFD166", "#0F3D3E"];

  function resize() { canvas.width = innerWidth; canvas.height = innerHeight; }
  addEventListener("resize", resize); resize();

  function celebrate() {
    wishes.classList.add("show");
    wishes.scrollIntoView({ behavior: reduce ? "auto" : "smooth", block: "nearest" });
    if (reduce) return;
    pieces = Array.from({ length: 170 }, () => ({
      x: innerWidth / 2, y: innerHeight * 0.5,
      vx: (Math.random() - 0.5) * 16, vy: -Math.random() * 15 - 4,
      w: 6 + Math.random() * 6, h: 4 + Math.random() * 6,
      r: Math.random() * 6, vr: (Math.random() - 0.5) * 0.4,
      c: colors[(Math.random() * colors.length) | 0]
    }));
    cancelAnimationFrame(raf);
    tick();
  }

  function tick() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    pieces.forEach((p) => {
      p.vy += 0.28; p.vx *= 0.99;
      p.x += p.vx; p.y += p.vy; p.r += p.vr;
      ctx.save();
      ctx.translate(p.x, p.y); ctx.rotate(p.r);
      ctx.fillStyle = p.c; ctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
      ctx.restore();
    });
    pieces = pieces.filter((p) => p.y < canvas.height + 20);
    if (pieces.length) raf = requestAnimationFrame(tick);
    else ctx.clearRect(0, 0, canvas.width, canvas.height);
  }
</script>
</body>
</html>