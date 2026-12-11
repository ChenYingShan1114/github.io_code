---
title: "My Barista Log"
date: 2026-11-30
draft: false
description: "Find out the americano!"
not_show_date: true
---


<div class="latte-stage" id="latte-stage" style="height:80vh"></div>

<style>
  .latte-stage { position:relative; width:100%; overflow:hidden; min-height:320px;
    --latte-back:#3b2b20; --latte-back-ink:#f4ede3; background:#e9dfd0 url("/self/img/gallery/barista/bg_table.png") center / cover no-repeat;
}
  @media (prefers-color-scheme: dark) { .latte-stage { --latte-back:#f1e7d8; --latte-back-ink:#2a1f17; } }
  .latte-item { position:absolute; left:0; top:0; border-radius:50%; cursor:pointer; perspective:600px;
    will-change:transform; touch-action:manipulation; }
  .latte-inner { position:relative; width:100%; height:100%; transform-style:preserve-3d;
    transition:transform .6s cubic-bezier(.3,1.3,.5,1); }
  .latte-item.flipped .latte-inner { transform:rotateY(180deg); }
  .latte-item.frozen:not(.flipped) .latte-inner { transform:scale(1.08); }
  .latte-face { position:absolute; inset:0; border-radius:50%; display:flex; align-items:center; justify-content:center;
    backface-visibility:hidden; -webkit-backface-visibility:hidden; }
  .latte-front img, .latte-front canvas { width:100%; height:100%; object-fit:contain; pointer-events:none; user-select:none;
    filter:drop-shadow(0 6px 8px rgba(0,0,0,.28)); }
  .latte-back { transform:rotateY(180deg); flex-direction:column; text-align:center; padding:10%;
    background:var(--latte-back); color:var(--latte-back-ink); box-shadow:0 6px 14px rgba(0,0,0,.3); }
  .latte-back b { font-size:clamp(14px,2.2vw,20px); }
  .latte-back span { font-size:clamp(11px,1.6vw,14px); opacity:.8; margin-top:4px; }

  /* ===== 遊戲：開始視窗、恭喜提示、彩帶 ===== */
  .latte-ui { position:absolute; inset:0; z-index:20; display:flex; align-items:center; justify-content:center;
    background:rgba(0,0,0,.35); backdrop-filter:blur(3px); -webkit-backdrop-filter:blur(3px); padding:16px; }
  .latte-ui[hidden] { display:none; }
  .latte-card { max-width:360px; width:100%; text-align:center; padding:28px 24px; border-radius:16px;
    background:var(--latte-back-ink); color:var(--latte-back); box-shadow:0 12px 40px rgba(0,0,0,.35); }
  .latte-card h2 { margin:0 0 10px; font-size:clamp(20px,4vw,26px); }
  .latte-card p { margin:0 0 20px; font-size:14px; line-height:1.6; opacity:.85; }
  .latte-btn { font:inherit; font-size:16px; cursor:pointer; border:0; border-radius:999px; padding:10px 28px;
    background:var(--latte-back); color:var(--latte-back-ink); }
  .latte-btn:hover { opacity:.88; }
  .latte-btn:focus-visible { outline:3px solid #7a9a5b; outline-offset:3px; }
  .latte-banner { position:absolute; top:16px; left:50%; transform:translateX(-50%); z-index:15;
    display:flex; align-items:center; gap:14px; padding:10px 18px; border-radius:999px; white-space:nowrap;
    background:var(--latte-back-ink); color:var(--latte-back); box-shadow:0 6px 20px rgba(0,0,0,.3); font-size:15px; }
  .latte-banner[hidden] { display:none; }
  .latte-banner .latte-btn { font-size:14px; padding:6px 16px; }
  .latte-confetti { position:absolute; inset:0; width:100%; height:100%; z-index:12; pointer-events:none; }
  @media (max-width:480px) { .latte-banner { white-space:normal; flex-direction:column; border-radius:16px; text-align:center; gap:8px; } }
</style>

<script>
(function () {
  /* ===== 在這裡換成你的作品 =====
     file：檔名（放在 BASE 資料夾內）　pattern：圖案　drink：飲品
     遊戲目標是 drink 為 "americano" 的那一杯 */
  const BASE = "/self/img/gallery/barista/";
  const TARGET = "americano";
  const WORKS = [
    { file: "matcha_20261201.png",  pattern: "tulip",   drink: "matcha latte" },
    { file: "matcha_20261203.png",  pattern: "tulip",   drink: "matcha latte" },
    { file: "matcha_20261204.png",  pattern: "tulip",   drink: "matcha latte" },
    { file: "matcha_20261207.png",  pattern: "heart",   drink: "matcha latte" },
    { file: "latte_20261205.png", pattern: "tulip",   drink: "coffee latte" },
    { file: "latte_20261206.png", pattern: "tulip",   drink: "coffee latte" },
    { file: "latte_20261207.png", pattern: "tulip",   drink: "coffee latte" },
    { file: "americano_20261206.png", pattern: "tulip",   drink: "americano" }
  ];

  const stage = document.getElementById("latte-stage");
  if (!stage || !WORKS.length) return;

  const reduce = matchMedia("(prefers-reduced-motion: reduce)").matches;
  let W = stage.clientWidth, H = stage.clientHeight;
  const size = () => Math.max(90, Math.min(170, Math.min(W, H) / 3.2));
  const MIN = reduce ? 25 : 55, MAX = 260;

  /* 去除照片背景殘留的「幾乎透明」像素（手機上會看到方形邊界）。
     透明度低於 ALPHA_CUT（0~255）的像素會被完全清掉。
     方形邊界還看得到就調大（例如 100），杯緣被吃掉就調小。 */
  const ALPHA_CUT = 70, MAX_PX = 600;
  function cleanEdges(img) {
    const run = () => {
      try {
        const k = Math.min(1, MAX_PX / Math.max(img.naturalWidth, img.naturalHeight));
        const c = document.createElement("canvas");
        c.width = Math.round(img.naturalWidth * k); c.height = Math.round(img.naturalHeight * k);
        const g = c.getContext("2d");
        g.drawImage(img, 0, 0, c.width, c.height);
        const d = g.getImageData(0, 0, c.width, c.height), p = d.data;
        for (let i = 3; i < p.length; i += 4) if (p[i] < ALPHA_CUT) p[i] = 0;
        g.putImageData(d, 0, 0);
        c.setAttribute("role", "img"); c.setAttribute("aria-label", img.alt);
        img.replaceWith(c);
      } catch (e) { /* 失敗就保留原圖 */ }
    };
    if (img.complete && img.naturalWidth) run(); else img.addEventListener("load", run, { once: true });
  }

  /* ---------- 遊戲狀態與介面 ---------- */
  let playing = false, found = false;

  const ui = document.createElement("div");
  ui.className = "latte-ui";
  ui.setAttribute("role", "dialog");
  ui.setAttribute("aria-modal", "true");
  ui.setAttribute("aria-label", "How to play");
  ui.innerHTML =
    '<div class="latte-card">' +
      '<h2>Find the Americano latte art!</h2>' +
      '<p>The cups are roaming around the table. Hover over a cup to stop it, then click to flip it and check the drink.</p>' +
      '<button type="button" class="latte-btn">Start</button>' +
    '</div>';
  stage.appendChild(ui);

  const banner = document.createElement("div");
  banner.className = "latte-banner";
  banner.hidden = true;
  banner.setAttribute("role", "status");
  banner.innerHTML = '<span>🎉 Congratulations! You found the Americano!</span><button type="button" class="latte-btn">Play again</button>';
  stage.appendChild(banner);

  const startBtn = ui.querySelector("button");
  const againBtn = banner.querySelector("button");
  startBtn.addEventListener("click", () => { playing = true; ui.hidden = true; });
  startBtn.focus({ preventScroll: true });

  /* ---------- 彩帶特效 ---------- */
  const cv = document.createElement("canvas");
  cv.className = "latte-confetti";
  stage.appendChild(cv);
  const ctx = cv.getContext("2d");
  const COLORS = ["#7a9a5b", "#e8b04a", "#d9694f", "#f4ede3", "#5b8fb9", "#c38aa6"];
  let parts = [], cRaf = 0, lastC = 0;

  function fitCanvas() { cv.width = W; cv.height = H; }
  fitCanvas();

  function confetti(x, y) {
    if (reduce) return;
    for (let i = 0; i < 140; i++) {
      parts.push({ x: x, y: y, vx: (Math.random() - .5) * 700, vy: -Math.random() * 700 - 150,
        g: 900, s: 6 + Math.random() * 6, c: COLORS[i % COLORS.length],
        rot: Math.random() * 6.28, vr: (Math.random() - .5) * 12, t: 0, max: 2.2 + Math.random() * 1.4 });
    }
    for (let i = 0; i < 80; i++) {
      parts.push({ x: Math.random() * W, y: -10, vx: (Math.random() - .5) * 120, vy: 80 + Math.random() * 220,
        g: 200, s: 6 + Math.random() * 6, c: COLORS[i % COLORS.length],
        rot: Math.random() * 6.28, vr: (Math.random() - .5) * 8, t: 0, max: 2.8 + Math.random() * 1.4 });
    }
    if (!cRaf) { lastC = performance.now(); cRaf = requestAnimationFrame(cTick); }
  }

  function cTick(now) {
    const dt = Math.min(0.033, (now - lastC) / 1000); lastC = now;
    ctx.clearRect(0, 0, cv.width, cv.height);
    parts = parts.filter(p => p.t < p.max && p.y < H + 20);
    for (const p of parts) {
      p.t += dt; p.vy += p.g * dt; p.vx *= 0.995;
      p.x += p.vx * dt; p.y += p.vy * dt; p.rot += p.vr * dt;
      ctx.save();
      ctx.globalAlpha = Math.min(1, (p.max - p.t) / 0.6);
      ctx.translate(p.x, p.y); ctx.rotate(p.rot);
      ctx.fillStyle = p.c; ctx.fillRect(-p.s / 2, -p.s / 4, p.s, p.s / 2);
      ctx.restore();
    }
    if (parts.length) { cRaf = requestAnimationFrame(cTick); }
    else { ctx.clearRect(0, 0, cv.width, cv.height); cRaf = 0; }
  }

  function win(it) {
    found = true;
    banner.hidden = false;
    confetti(it.x, it.y);
  }

  /* ---------- 杯子 ---------- */
  const items = WORKS.map(w => {
    const d = size(), r = d / 2;
    const el = document.createElement("div");
    el.className = "latte-item";
    el.style.width = el.style.height = d + "px";
    el.innerHTML =
      '<div class="latte-inner">' +
        '<div class="latte-face latte-front"><img src="' + BASE + w.file + '" alt="' + w.drink + ' - ' + w.pattern + ' latte art"></div>' +
        '<div class="latte-face latte-back"><b>' + w.drink + '</b><span>' + w.pattern + '</span></div>' +
      '</div>';
    stage.appendChild(el);
    cleanEdges(el.querySelector("img"));
    const a = Math.random() * Math.PI * 2, s = (reduce ? 40 : 90) + Math.random() * 60;
    const it = { el: el, r: r, m: r * r, hover: false, flipped: false,
      isTarget: String(w.drink).toLowerCase() === TARGET,
      x: r + Math.random() * Math.max(1, W - d), y: r + Math.random() * Math.max(1, H - d),
      vx: Math.cos(a) * s, vy: Math.sin(a) * s };
    const upd = () => el.classList.toggle("frozen", it.hover || it.flipped);
    it.upd = upd;
    el.addEventListener("pointerenter", () => { it.hover = true; upd(); });
    el.addEventListener("pointerleave", () => { it.hover = false; upd(); });
    el.addEventListener("click", () => {
      if (!playing) return;
      it.flipped = !it.flipped; el.classList.toggle("flipped", it.flipped); upd();
      if (it.isTarget && it.flipped && !found) win(it);
    });
    return it;
  });

  againBtn.addEventListener("click", () => {
    found = false; banner.hidden = true;
    for (const it of items) { it.flipped = false; it.el.classList.remove("flipped"); it.upd(); }
  });

  /* ---------- 物理動畫 ---------- */
  const isStatic = it => it.hover || it.flipped;
  let last = performance.now(), visible = true;
  new IntersectionObserver(e => {
    visible = e[0].isIntersecting;
    if (visible) { last = performance.now(); requestAnimationFrame(tick); }
  }).observe(stage);

  function tick(now) {
    if (!visible) return;
    const dt = Math.min(0.033, (now - last) / 1000); last = now;

    for (const it of items) {
      if (isStatic(it)) { it.vx = it.vy = 0; continue; }
      it.x += it.vx * dt; it.y += it.vy * dt;
      if (it.x < it.r)     { it.x = it.r;     it.vx =  Math.abs(it.vx); }
      if (it.x > W - it.r) { it.x = W - it.r; it.vx = -Math.abs(it.vx); }
      if (it.y < it.r)     { it.y = it.r;     it.vy =  Math.abs(it.vy); }
      if (it.y > H - it.r) { it.y = H - it.r; it.vy = -Math.abs(it.vy); }
    }

    for (let i = 0; i < items.length; i++) for (let j = i + 1; j < items.length; j++) {
      const a = items[i], b = items[j], sa = isStatic(a), sb = isStatic(b);
      if (sa && sb) continue;
      const dx = b.x - a.x, dy = b.y - a.y, dist = Math.hypot(dx, dy) || 0.001, min = a.r + b.r;
      if (dist >= min) continue;
      const nx = dx / dist, ny = dy / dist, overlap = min - dist;
      const ia = sa ? 0 : 1 / a.m, ib = sb ? 0 : 1 / b.m, sum = ia + ib;
      a.x -= nx * overlap * ia / sum; a.y -= ny * overlap * ia / sum;
      b.x += nx * overlap * ib / sum; b.y += ny * overlap * ib / sum;
      const rv = (b.vx - a.vx) * nx + (b.vy - a.vy) * ny;
      if (rv > 0) continue;
      const imp = -1.95 * rv / sum;
      a.vx -= imp * ia * nx; a.vy -= imp * ia * ny;
      b.vx += imp * ib * nx; b.vy += imp * ib * ny;
    }

    for (const it of items) {
      if (!isStatic(it)) {
        const sp = Math.hypot(it.vx, it.vy);
        if (sp < MIN) { const a = sp ? Math.atan2(it.vy, it.vx) : Math.random() * 6.28; it.vx = Math.cos(a) * MIN; it.vy = Math.sin(a) * MIN; }
        else if (sp > MAX) { it.vx *= MAX / sp; it.vy *= MAX / sp; }
      }
      it.el.style.transform = "translate(" + (it.x - it.r) + "px," + (it.y - it.r) + "px)";
    }
    requestAnimationFrame(tick);
  }
  requestAnimationFrame(tick);

  new ResizeObserver(() => {
    W = stage.clientWidth; H = stage.clientHeight;
    fitCanvas();
    for (const it of items) {
      it.x = Math.min(Math.max(it.x, it.r), W - it.r);
      it.y = Math.min(Math.max(it.y, it.r), H - it.r);
    }
  }).observe(stage);
})();
</script>

<!-- ## 關於我

我目前專注練習咖啡廳最常用的三個基礎圖案：愛心、鬱金香、葉子。持續練習中，下一步是天鵝與多層鬱金香。

歡迎現場試做。 -->
