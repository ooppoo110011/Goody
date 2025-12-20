9998
9989
ppop
pppo
ppoo
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Mall Rush (HTML Game)</title>
  <style>
    body { margin: 0; font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial; background:#0b1020; color:#e8ecff; }
    .wrap { max-width: 980px; margin: 0 auto; padding: 16px; }
    .hud { display:flex; gap:12px; flex-wrap:wrap; align-items:center; justify-content:space-between; margin-bottom:10px; }
    .card { background: rgba(255,255,255,0.06); border:1px solid rgba(255,255,255,0.14); border-radius: 12px; padding: 10px 12px; }
    canvas { width: 100%; height: auto; background: #141a34; border-radius: 14px; border:1px solid rgba(255,255,255,0.14); display:block; }
    kbd { background: rgba(255,255,255,0.12); border:1px solid rgba(255,255,255,0.18); padding:2px 6px; border-radius: 6px; }
    button { cursor:pointer; border:1px solid rgba(255,255,255,0.2); background: rgba(255,255,255,0.08); color:#e8ecff;
             padding:8px 12px; border-radius: 10px; }
    button:hover { background: rgba(255,255,255,0.12); }
    .small { opacity:0.9; font-size: 13px; }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="hud">
      <div class="card">
        <div><b>Mall Rush</b> — Collect 🛍️, avoid 🚔</div>
        <div class="small">Move: <kbd>W</kbd><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd> or Arrow keys • Dash: <kbd>Shift</kbd> • Pause: <kbd>P</kbd></div>
      </div>
      <div class="card" id="stats">Score: 0 • Time: 60 • Lives: 3</div>
      <div>
        <button id="restart">Restart</button>
      </div>
    </div>

    <canvas id="game" width="900" height="520"></canvas>
    <div class="small" style="margin-top:10px; opacity:.85">
      Tip: dash to escape guards, but it has a cooldown.
    </div>
  </div>

<script>
(() => {
  const canvas = document.getElementById("game");
  const ctx = canvas.getContext("2d");
  const statsEl = document.getElementById("stats");
  const restartBtn = document.getElementById("restart");

  const W = canvas.width, H = canvas.height;

  const keys = new Set();
  let last = performance.now();
  let running = true;

  // Simple "mall" layout: walls (rectangles)
  const walls = [
    // outer border handled by collision
    {x: 80,  y: 70,  w: 740, h: 16},
    {x: 80,  y: 434, w: 740, h: 16},
    {x: 80,  y: 86,  w: 16,  h: 364},
    {x: 804, y: 86,  w: 16,  h: 364},

    // inner kiosks
    {x: 220, y: 160, w: 140, h: 70},
    {x: 540, y: 155, w: 150, h: 85},
    {x: 260, y: 300, w: 160, h: 85},
    {x: 560, y: 310, w: 120, h: 70},

    // long hallway divider
    {x: 430, y: 110, w: 16, h: 310},
  ];

  function rectsOverlap(a,b){
    return a.x < b.x + b.w && a.x + a.w > b.x && a.y < b.y + b.h && a.y + a.h > b.y;
  }

  function clamp(v, lo, hi){ return Math.max(lo, Math.min(hi, v)); }

  // circle vs rect distance for guard hit
  function circleRectHit(cx, cy, r, rect){
    const px = clamp(cx, rect.x, rect.x + rect.w);
    const py = clamp(cy, rect.y, rect.y + rect.h);
    const dx = cx - px, dy = cy - py;
    return (dx*dx + dy*dy) <= r*r;
  }

  function canMove(rect){
    // keep inside screen
    if (rect.x < 0 || rect.y < 0 || rect.x + rect.w > W || rect.y + rect.h > H) return false;
    // hit walls
    for (const w of walls){
      if (rectsOverlap(rect, w)) return false;
    }
    return true;
  }

  function rnd(min,max){ return Math.random()*(max-min)+min; }
  function rndInt(min,max){ return Math.floor(rnd(min, max+1)); }

  function spawnBag(){
    // try random spots not in walls
    for (let i=0;i<200;i++){
      const b = { x: rnd(110, W-130), y: rnd(110, H-130), w: 18, h: 18 };
      if (walls.every(w => !rectsOverlap(b,w))) return b;
    }
    return { x: 120, y: 120, w: 18, h: 18 };
  }

  function spawnGuard(){
    for (let i=0;i<200;i++){
      const g = { x: rnd(120, W-120), y: rnd(120, H-120), r: 12 };
      const rect = { x: g.x-g.r, y: g.y-g.r, w: g.r*2, h: g.r*2 };
      if (walls.every(w => !rectsOverlap(rect,w))) return g;
    }
    return { x: 760, y: 120, r: 12 };
  }

  let state;

  function reset(){
    state = {
      score: 0,
      lives: 3,
      timeLeft: 60,
      msg: "Collect 12 bags to win!",
      won: false,
      lost: false,
      dash: { cd: 0, active: 0 },
      player: { x: 120, y: 120, w: 18, h: 18, speed: 175 },
      bags: Array.from({length: 6}, spawnBag),
      guards: Array.from({length: 3}, () => {
        const g = spawnGuard();
        return { ...g, vx: 0, vy: 0, speed: rnd(90, 125) };
      }),
      invuln: 0,
    };
    running = true;
    last = performance.now();
    updateStats();
  }

  function updateStats(){
    statsEl.textContent = `Score: ${state.score} • Time: ${Math.max(0, Math.ceil(state.timeLeft))} • Lives: ${state.lives}`;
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
    const p = state.player;
    const {dx,dy} = inputDir();

    let speed = p.speed;
    // dash (Shift) with cooldown
    if ((keys.has("Shift") || keys.has("ShiftLeft") || keys.has("ShiftRight")) && state.dash.cd <= 0) {
      state.dash.active = 0.18; // seconds
      state.dash.cd = 1.1;      // seconds
    }
    if (state.dash.active > 0) speed *= 2.15;

    const nx = p.x + dx * speed * dt;
    const ny = p.y + dy * speed * dt;

    // try x then y (simple sliding)
    if (dx !== 0) {
      const r = { x: nx, y: p.y, w: p.w, h: p.h };
      if (canMove(r)) p.x = nx;
    }
    if (dy !== 0) {
      const r = { x: p.x, y: ny, w: p.w, h: p.h };
      if (canMove(r)) p.y = ny;
    }
  }

  function guardAI(dt){
    const p = state.player;
    for (const g of state.guards){
      // steer toward player
      const cx = g.x, cy = g.y;
      const px = p.x + p.w/2, py = p.y + p.h/2;
      let dx = px - cx, dy = py - cy;
      const len = Math.hypot(dx,dy) || 1;
      dx /= len; dy /= len;

      // attempt move; if blocked, jitter a little
      const step = g.speed * dt;
      let nx = cx + dx*step;
      let ny = cy + dy*step;

      const rect = { x: nx-g.r, y: ny-g.r, w: g.r*2, h: g.r*2 };
      if (canMove(rect)) {
        g.x = nx; g.y = ny;
      } else {
        // try orthogonal
        const ox = -dy, oy = dx;
        nx = cx + ox*step*0.9; ny = cy + oy*step*0.9;
        const r2 = { x: nx-g.r, y: ny-g.r, w: g.r*2, h: g.r*2 };
        if (canMove(r2)) { g.x = nx; g.y = ny; }
        else {
          // random nudge
          nx = cx + rnd(-1,1)*step; ny = cy + rnd(-1,1)*step;
          const r3 = { x: nx-g.r, y: ny-g.r, w: g.r*2, h: g.r*2 };
          if (canMove(r3)) { g.x = nx; g.y = ny; }
        }
      }
    }
  }

  function collectBags(){
    const p = state.player;
    for (let i = state.bags.length - 1; i >= 0; i--){
      if (rectsOverlap(p, state.bags[i])) {
        state.bags.splice(i,1);
        state.score += 1;
        state.msg = "Nice! +1 🛍️";
        // replace bag
        state.bags.push(spawnBag());
        if (state.score >= 12) {
          state.won = true;
          state.msg = "You WIN! You cleared the mall 🎉";
        }
      }
    }
  }

  function guardHits(dt){
    if (state.invuln > 0) return;
    const p = state.player;
    const cx = p.x + p.w/2, cy = p.y + p.h/2;
    const pr = 11;

    for (const g of state.guards){
      const dx = g.x - cx, dy = g.y - cy;
      if (dx*dx + dy*dy <= (g.r + pr)*(g.r + pr)) {
        state.lives -= 1;
        state.invuln = 1.2;
        state.msg = "Caught! -1 life 🚔";
        // knock back a bit
        p.x = 120; p.y = 120;
        if (state.lives <= 0) {
          state.lost = true;
          state.msg = "Game Over. Security won 😵";
        }
        break;
      }
    }
  }

  function tick(now){
    const dt = Math.min(0.033, (now - last) / 1000);
    last = now;

    if (running && !state.won && !state.lost){
      state.timeLeft -= dt;
      if (state.timeLeft <= 0){
        state.timeLeft = 0;
        state.lost = true;
        state.msg = "Time’s up! Mall closed 🕒";
      }

      state.dash.cd = Math.max(0, state.dash.cd - dt);
      state.dash.active = Math.max(0, state.dash.active - dt);
      state.invuln = Math.max(0, state.invuln - dt);

      movePlayer(dt);
      guardAI(dt);
      collectBags();
      guardHits(dt);
      updateStats();
    }

    draw();
    requestAnimationFrame(tick);
  }

  function draw(){
    ctx.clearRect(0,0,W,H);

    // floor pattern
    ctx.globalAlpha = 1;
    ctx.fillStyle = "#12183a";
    ctx.fillRect(0,0,W,H);

    // "stores" background blocks
    ctx.globalAlpha = 0.35;
    ctx.fillStyle = "#2a3270";
    for (let i=0;i<10;i++){
      ctx.fillRect(60 + i*86, 40, 50, 22);
      ctx.fillRect(60 + i*86, H-62, 50, 22);
    }

    // walls / kiosks
    ctx.globalAlpha = 1;
    ctx.fillStyle = "#6b74c9";
    for (const w of walls){
      ctx.fillRect(w.x, w.y, w.w, w.h);
    }

    // bags
    for (const b of state.bags){
      ctx.save();
      ctx.translate(b.x + b.w/2, b.y + b.h/2);
      ctx.fillStyle = "#ffd166";
      ctx.strokeStyle = "#1b1f3a";
      ctx.lineWidth = 2;
      ctx.fillRect(-9,-7,18,16);
      // handle
      ctx.beginPath();
      ctx.arc(-4,-7,4,Math.PI,0);
      ctx.arc( 4,-7,4,Math.PI,0);
      ctx.stroke();
      ctx.restore();
    }

    // guards
    for (const g of state.guards){
      ctx.beginPath();
      ctx.fillStyle = "#ef476f";
      ctx.arc(g.x, g.y, g.r, 0, Math.PI*2);
      ctx.fill();

      // little badge
      ctx.beginPath();
      ctx.fillStyle = "#ffd166";
      ctx.arc(g.x + 4, g.y - 4, 3, 0, Math.PI*2);
      ctx.fill();
    }

    // player
    const p = state.player;
    ctx.save();
    ctx.translate(p.x + p.w/2, p.y + p.h/2);
    const dash = state.dash.active > 0;
    ctx.fillStyle = dash ? "#06d6a0" : "#118ab2";
    ctx.fillRect(-p.w/2, -p.h/2, p.w, p.h);

    // outline / invuln blink
    if (state.invuln > 0 && Math.floor(state.invuln*10) % 2 === 0) ctx.globalAlpha = 0.35;
    ctx.strokeStyle = "#e8ecff";
    ctx.lineWidth = 2;
    ctx.strokeRect(-p.w/2, -p.h/2, p.w, p.h);
    ctx.restore();

    // header text
    ctx.fillStyle = "#e8ecff";
    ctx.font = "16px system-ui, -apple-system, Segoe UI, Roboto, Arial";
    ctx.fillText(`Bags: ${state.score}/12   Dash CD: ${state.dash.cd.toFixed(1)}s`, 18, 26);

    // message / end screen
    ctx.globalAlpha = 0.95;
    ctx.font = "18px system-ui, -apple-system, Segoe UI, Roboto, Arial";
    ctx.fillText(state.msg, 18, 50);

    if (!running){
      overlay("Paused", "Press P to resume");
    } else if (state.won){
      overlay("YOU WIN 🎉", "Press Restart to play again");
    } else if (state.lost){
      overlay("GAME OVER", "Press Restart to try again");
    }
  }

  function overlay(title, subtitle){
    ctx.save();
    ctx.globalAlpha = 0.75;
    ctx.fillStyle = "#000";
    ctx.fillRect(0,0,W,H);
    ctx.globalAlpha = 1;
    ctx.fillStyle = "#e8ecff";
    ctx.font = "44px system-ui, -apple-system, Segoe UI, Roboto, Arial";
    ctx.textAlign = "center";
    ctx.fillText(title, W/2, H/2 - 10);
    ctx.font = "18px system-ui, -apple-system, Segoe UI, Roboto, Arial";
    ctx.fillText(subtitle, W/2, H/2 + 28);
    ctx.restore();
  }

  // Controls
  window.addEventListener("keydown", (e) => {
    if (["ArrowUp","ArrowDown","ArrowLeft","ArrowRight"," "].includes(e.key)) e.preventDefault();
    keys.add(e.key);

    if (e.key === "p" || e.key === "P"){
      running = !running;
    }
  });
  window.addEventListener("keyup", (e) => keys.delete(e.key));

  restartBtn.addEventListener("click", reset);

  reset();
  requestAnimationFrame(tick);
})();
</script>
</body>
</html>