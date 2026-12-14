<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#090f20">
  <title>Lucky Reels — Slot Game Demo</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main class="app">
    <header class="topbar">
      <div class="brand-mark">✦</div>
      <div>
        <p class="eyebrow">ARCADE MINI GAME</p>
        <h1>LUCKY <span>REELS</span></h1>
      </div>
      <div class="live-pill"><i></i> DEMO</div>
    </header>

    <section class="hero">
      <p class="eyebrow">THREE REELS. ONE MATCH.</p>
      <h2>Ready for a little<br><span>good luck?</span></h2>
      <p class="sub">Match all three symbols to earn virtual points.</p>
    </section>

    <section class="machine" aria-label="Slot game">
      <div class="machine-head">
        <span>YOUR ARCADE ROUND</span>
        <span class="machine-lights">● ● ●</span>
      </div>
      <div class="stats">
        <div class="stat"><small>VIRTUAL CREDITS</small><strong id="credits">500</strong></div>
        <div class="stat"><small>LAST SCORE</small><strong id="lastWin">—</strong></div>
      </div>

      <div class="reels-frame">
        <div class="reel" id="reel0"><span>🍒</span></div>
        <div class="reel" id="reel1"><span>⭐</span></div>
        <div class="reel" id="reel2"><span>🍋</span></div>
      </div>

      <div class="result" id="result" role="status" aria-live="polite">Press SPIN to start your demo round.</div>
      <div class="controls">
        <button id="spin" class="btn btn-primary">SPIN <small>−10 CREDITS</small></button>
        <button id="auto" class="btn btn-secondary">AUTO ×5</button>
      </div>
      <button id="reset" class="reset">↻ Reset virtual credits</button>
      <div class="paytable">
        <div><span>🍒 🍒 🍒</span><b>+30</b></div>
        <div><span>🍋 🍋 🍋</span><b>+30</b></div>
        <div><span>🍇 🍇 🍇</span><b>+40</b></div>
        <div><span>🍉 🍉 🍉</span><b>+50</b></div>
        <div><span>⭐ ⭐ ⭐</span><b>+100</b></div>
        <div><span>7️⃣ 7️⃣ 7️⃣</span><b>+250</b></div>
      </div>
    </section>

    <footer>
      <span>MADE FOR LEARNING & GAME DEVELOPMENT</span>
      <span>VIRTUAL CREDITS ONLY · NO CASH VALUE</span>
    </footer>
  </main>
  <script src="script.js"></script>
</body>
</html>
