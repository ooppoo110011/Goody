<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Mall Dash 🛍️ (Mini Game)</title>
  <style>
    :root { color-scheme: dark; }
    body { margin:0; font-family: system-ui,-apple-system,Segoe UI,Roboto,Arial; background:#0b1020; color:#e8ecff; }
    .wrap { max-width: 960px; margin: 0 auto; padding: 14px; }
    .top { display:flex; gap:12px; flex-wrap:wrap; align-items:center; justify-content:space-between; margin-bottom:10px; }
    .card {
      background: rgba(255,255,255,0.06);
      border: 1px solid rgba(255,255,255,0.14);
      border-radius: 14px;
      padding: 10px 12px;
    }
    .small { font-size: 13px; opacity: 0.9; }
    kbd { padding:2px 6px; border-radius: 6px; border:1px solid rgba(255,255,255,0.18); background: rgba(255,255,255,0.10); }
    button {
      cursor:pointer; border:1px solid rgba(255,255,255,0.20);
      background: rgba(255,255,255,0.08); color:#e8ecff;
      padding: 9px 12px; border-radius: 12px;
    }
    button:hover { background: rgba(255,255,255,0.12); }
    canvas {
      width:100%; height:auto; display:block;
      border-radius: 16px; border:1px solid rgba(255,255,255,0.14);
      background: #141a34;
    }
    .row { display:flex; gap:10px; flex-wrap:wrap; }
    .pill { display:inline-block; padding: 4px 10px; border-radius: 999px; border:1px solid rgba(255,255,255,0.18); background: rgba(255,255,255,0.08); }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="top">
      <div class="card">
        <div><b>Mall Dash 🛍️</b></div>
        <div class="small">
          Move: <kbd>W</kbd><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd> / Arrows • Dash: <kbd>Shift</kbd> • Pause: <kbd>P</kbd>
        </div>
        <div class="small row" style="margin-top:6px;">
          <span class="pill">Collect 🛍️</span>
          <span class="pill">Avoid 🚨</span>
          <span class="pill">Survive ⏱️</span>
        </div>
      </div>

      <div class="card" id="hud">Score: 0 • Time: 45 • Lives: 3</div>

      <div class="card">
        <button id="restart">Restart</button>
        <button id="mode">Mode: Normal</button>
      </div>
    </div>

    <canvas id="c" width="920" height="520"></canvas>
    <div class="small" style="margin-top:10px; opacity:.85">
      Tip: Dashing helps you slip past danger, but it has cooldown.
    </div>
  </div>

<script>
(() => {
  const canvas = document.getElementById("c");
  const ctx = canvas.getContext("2d");
  const hud = document.getElementById("hud");
  const restartBtn = document.getElementById("restart");
  const modeBtn = document.getElementById("mode");

  const W = canvas.width, H = canvas.height;
  const keys = new Set();

  let last = performance.now();
  let paused = false;

  const Modes = {
    NORMAL: { name: "Normal", time: 45, hazards: 5, bagsTarget: 18 },
    HARD:   { name: "Hard",   time: 55, hazards: 8, bagsTarget: 24 },
  };
  let mode = Modes.NORMAL;

  // Mall "walls" (rectangles)
  const walls = [
    {x: 70,  y: 60,  w: 780, h: 14},
    {x: 70,  y: 446, w: 780, h: 14},
    {x: 70,  y: 74,  w: 14,  h: 386},
    {x: 836, y: 74,  w: 14,  h: 386},

    {x: 220, y: 150, w: 160, h: 82},
    {x: 560, y: 150, w: 170, h: 82},
    {x: 260, y: 310, w: 180, h: 86},
    {x: 580, y: 318, w: 140, h: 70},

    {x: 450, y: 96,  w: 14,  h: 340},
  ];

  function clamp(v, lo, hi){ return Math.max(lo, Math.min(hi, v)); }
  function rnd(min,max){ return Math.random()*(max-min)+min; }
  function rectsOverlap(a,b){
    return a.x < b.x + b.w && a.x + a.w > b.x && a.y < b.y + b.h && a.y + a.h > b.y;
  }
  function canMove(rect){
    if (rect.x < 0 || rect.y < 0 || rect.x + rect.w > W || rect.y + rect.h > H) return false;
    for (const w of walls) if (rectsOverlap(rect, w)) return false;
    return true;
  }

  function spawnRect(w,h){
    for (let i=0;i<300;i++){
      const r = { x: rnd(95, W-95-w), y: rnd(95, H-95-h), w, h };
      if (walls.every(WL => !rectsOverlap(r, WL))) return r;
    }
    return { x: 110, y: 110, w, h };
  }

  function spawnCircle(r){
    for (let i=0;i<300;i++){
      const c = { x: rnd(110+r, W-110-r), y: rnd(110+r, H-110-r), r };
      const rect = { x: c.x-r, y: c.y-r, w: r*2, h: r*2 };
      if (walls.every(WL => !rectsOverlap(rect, WL))) return c;
    }
    return { x: 760, y: 120, r };
  }

  let S;

  function reset(){
    S = {
      score: 0,
      lives: 3,
      timeLeft: mode.time,
      target: mode.bagsTarget,
      msg: `Collect ${mode.bagsTarget} bags to win!`,
      won: false,
      lost: false,
      invuln: 0,
      dash: { active: 0, cd: 0 },

      player: { x: 120, y: 120, w: 18, h: 18, speed: 190 },

      bags: Array.from({length: 6}, () => spawnRect(18,18)),

      hazards: Array.from({length: mode.hazards}, () => {
        const h = spawnCircle(11);
        const ang = rnd(0, Math.PI*2);
        return {
          ...h,
          vx: Math.cos(ang) * rnd(70, 120),
          vy: Math.sin(ang) * rnd(70, 120),
        };
      }),
    };
    paused = false;
    last = performance.now();
    updateHud();
  }

  function updateHud(){
    hud.textContent = `Score: ${S.score}/${S.target} • Time: ${Math.max(0, Math.ceil(S.timeLeft))} • Lives: ${S.lives}`;
  }

  function inputDir(){
    let dx=0, dy=0;
    if (keys.has("ArrowLeft") || keys.has("a") || keys.has("A")) dx -= 1;
    if (keys.has("ArrowRight")|| keys.has("d") || keys.has("D")) dx += 1;
    if (keys.has("ArrowUp")   || keys.has("w") || keys.has("W")) dy -= 1;
    if (keys.has("ArrowDown") || keys.has("s") || keys.has("S")) dy += 1;
    if (dx && dy) { dx *= Math.SQRT1_2; dy *= Math.SQRT1_2; }
    return {dx,dy};
  }

  function movePlayer(dt){
    const p = S.player;
    const {dx,dy} = inputDir();

    // dash
    if ((keys.has("Shift") || keys.has("ShiftLeft") || keys.has("ShiftRight")) && S.dash.cd <= 0) {
      S.dash.active = 0.16;
      S.dash.cd = 1.0;
    }

    let speed = p.speed;
    if (S.dash.active > 0) speed *= 2.3;

    const nx = p.x + dx * speed * dt;
    const ny = p.y + dy * speed * dt;

    if (dx !== 0) {
      const r = { x: nx, y: p.y, w: p.w, h: p.h };
      if (canMove(r)) p.x = nx;
    }
    if (dy !== 0) {
      const r = { x: p.x, y: ny, w: p.w, h: p.h };
      if (canMove(r)) p.y = ny;
    }
  }

  function moveHazards(dt){
    for (const h of S.hazards){
      let nx = h.x + h.vx * dt;
      let ny = h.y + h.vy * dt;

      // bounce off outer bounds
      if (nx - h.r < 0 || nx + h.r > W) { h.vx *= -1; nx = h.x + h.vx * dt; }
      if (ny - h.r < 0 || ny + h.r > H) { h.vy *= -1; ny = h.y + h.vy * dt; }

      // bounce off walls (simple: if would collide, reverse that axis)
      const rectTry = { x: nx-h.r, y: ny-h.r, w: h.r*2, h: h.r*2 };
      if (!canMove(rectTry)) {
        // try reverse x
        let tx = h.x - h.vx * dt;
        let ty = h.y + h.vy * dt;
        let r1 = { x: tx-h.r, y: ty-h.r, w: h.r*2, h: h.r*2 };
        if (canMove(r1)) { h.vx *= -1; h.x = tx; h.y = ty; continue; }

        // try reverse y
        tx = h.x + h.vx * dt;
        ty = h.y - h.vy * dt;
        let r2 = { x: tx-h.r, y: ty-h.r, w: h.r*2, h: h.r*2 };
        if (canMove(r2)) { h.vy *= -1; h.x = tx; h.y = ty; continue; }

        // reverse both
        h.vx *= -1; h.vy *= -1;
      } else {
        h.x = nx; h.y = ny;
      }
    }
  }

  function collectBags(){
    const p = S.player;
    for (let i=S.bags.length-1; i>=0; i--){
      if (rectsOverlap(p, S.bags[i])) {
        S.bags.splice(i,1);
        S.score += 1;
        S.msg = "Bag collected! 🛍️";
        S.bags.push(spawnRect(18,18));
        if (S.score >= S.target) {
          S.won = true;
          S.msg = "You WIN! Shopping master 🎉";
        }
      }
    }
  }

  function hazardHit(){
    if (S.invuln > 0) return;
    const p = S.player;
    const px = p.x + p.w/2, py = p.y + p.h/2;
    const pr = 11;

    for (const h of S.hazards){
      const dx = h.x - px, dy = h.y - py;
      if (dx*dx + dy*dy <= (h.r + pr)*(h.r + pr)) {
        S.lives -= 1;
        S.invuln = 1.1;
        S.msg = "Ouch! Security got you 🚨";
        // reset position
        S.player.x = 120; S.player.y = 120;
        if (S.lives <= 0) {
          S.lost = true;
          S.msg = "Game Over 😵";
        }
        break;
      }
    }
  }

  function update(dt){
    if (paused || S.won || S.lost) return;

    S.timeLeft -= dt;
    if (S.timeLeft <= 0) {
      S.timeLeft = 0;
      S.lost = true;
      S.msg = "Mall closed! Time’s up 🕒";
    }

    S.invuln = Math.max(0, S.invuln - dt);
    S.dash.cd = Math.max(0, S.dash.cd - dt);
    S.dash.active = Math.max(0, S.dash.active - dt);

    movePlayer(dt);
    moveHazards(dt);
    collectBags();
    hazardHit();
    updateHud();
  }

  function draw(){
    ctx.clearRect(0,0,W,H);

    // floor
    ctx.fillStyle = "#12183a";
    ctx.fillRect(0,0,W,H);

    // store blocks (decor)
    ctx.globalAlpha = 0.3;
    ctx.fillStyle = "#2a3270";
    for (let i=0;i<10;i++){
      ctx.fillRect(60 + i*86, 38, 52, 22);
      ctx.fillRect(60 + i*86, H-60, 52, 22);
    }
    ctx.globalAlpha = 1;

    // walls
    ctx.fillStyle = "#6b74c9";
    for (const w of walls) ctx.fillRect(w.x, w.y, w.w, w.h);

    // bags
    for (const b of S.bags){
      ctx.save();
      ctx.translate(b.x + b.w/2, b.y + b.h/2);
      ctx.fillStyle = "#ffd166";
      ctx.strokeStyle = "#1b1f3a";
      ctx.lineWidth = 2;
      ctx.fillRect(-9,-7,18,16);
      ctx.beginPath();
      ctx.arc(-4,-7,4,Math.PI,0);
      ctx.arc( 4,-7,4,Math.PI,0);
      ctx.stroke();
      ctx.restore();
    }

    // hazards (security cones)
    for (const h of S.hazards){
      ctx.save();
      ctx.translate(h.x, h.y);

      // cone body (triangle)
      ctx.fillStyle = "#ef476f";
      ctx.beginPath();
      ctx.moveTo(0, -h.r);
      ctx.lineTo(-h.r, h.r);
      ctx.lineTo(h.r, h.r);
      ctx.closePath();
      ctx.fill();

      // highlight stripe
      ctx.strokeStyle = "#ffd166";
      ctx.lineWidth = 3;
      ctx.beginPath();
      ctx.moveTo(-h.r*0.55, h.r*0.15);
      ctx.lineTo(h.r*0.55, h.r*0.15);
      ctx.stroke();

      ctx.restore();
    }

    // player
    const p = S.player;
    ctx.save();
    ctx.translate(p.x + p.w/2, p.y + p.h/2);
    const dashing = S.dash.active > 0;

    if (S.invuln > 0 && Math.floor(S.invuln * 12) % 2 === 0) ctx.globalAlpha = 0.35;
    ctx.fillStyle = dashing ? "#06d6a0" : "#118ab2";
    ctx.fillRect(-p.w/2, -p.h/2, p.w, p.h);

    ctx.globalAlpha = 1;
    ctx.strokeStyle = "#e8ecff";
    ctx.lineWidth = 2;
    ctx.strokeRect(-p.w/2, -p.h/2, p.w, p.h);
    ctx.restore();

    // header text
    ctx.fillStyle = "#e8ecff";
    ctx.font = "16px system-ui, -apple-system, Segoe UI, Roboto, Arial";
    ctx.fillText(`Dash CD: ${S.dash.cd.toFixed(1)}s`, 16, 24);

    ctx.font = "18px system-ui, -apple-system, Segoe UI, Roboto, Arial";
    ctx.fillText(S.msg, 16, 48);

    // overlays
    if (paused) overlay("Paused", "Press P to resume");
    if (S.won) overlay("YOU WIN 🎉", "Press Restart to play again");
    if (S.lost) overlay("GAME OVER", "Press Restart to try again");
  }

  function overlay(title, subtitle){
    ctx.save();
    ctx.globalAlpha = 0.78;
    ctx.fillStyle = "#000";
    ctx.fillRect(0,0,W,H);
    ctx.globalAlpha = 1;
    ctx.fillStyle = "#e8ecff";
    ctx.textAlign = "center";
    ctx.font = "46px system-ui, -apple-system, Segoe UI, Roboto, Arial";
    ctx.fillText(title, W/2, H/2 - 12);
    ctx.font = "18px system-ui, -apple-system, Segoe UI, Roboto, Arial";
    ctx.fillText(subtitle, W/2, H/2 + 26);
    ctx.restore();
  }

  function loop(now){
    const dt = Math.min(0.033, (now - last)/1000);
    last = now;
    update(dt);
    draw();
    requestAnimationFrame(loop);
  }

  // controls
  window.addEventListener("keydown", (e) => {
    if (["ArrowUp","ArrowDown","ArrowLeft","ArrowRight"," "].includes(e.key)) e.preventDefault();
    keys.add(e.key);
    if (e.key === "p" || e.key === "P") paused = !paused;
  });
  window.addEventListener("keyup", (e) => keys.delete(e.key));

  restartBtn.addEventListener("click", reset);
  modeBtn.addEventListener("click", () => {
    mode = (mode === Modes.NORMAL) ? Modes.HARD : Modes.NORMAL;
    modeBtn.textContent = `Mode: ${mode.name}`;
    reset();
  });

  reset();
  requestAnimationFrame(loop);
})();
</script>
</body>
</html>