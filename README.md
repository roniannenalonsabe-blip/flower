<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Glooming / Blooming Flower</title>
<style>
  :root{
    --bg1: #0f1724;
    --bg2: #2b2736;
    --accent: #d97dff; /* petal highlight */
    --petal-base: #6b2a7a; /* deep petal color */
    --center: #ffc857;
  }

  html,body{
    height:100%;
    margin:0;
    background: radial-gradient(1200px 600px at 10% 20%, rgba(80,40,120,0.12), transparent),
                linear-gradient(180deg,var(--bg1), var(--bg2) 60%);
    font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    color: #eee;
    display:flex;
    align-items:center;
    justify-content:center;
    -webkit-font-smoothing:antialiased;
    -moz-osx-font-smoothing:grayscale;
  }

  .scene {
    width:420px;
    height:420px;
    display:grid;
    place-items:center;
    position:relative;
    user-select:none;
  }

  /* subtle moody vignette */
  .scene::after{
    content:"";
    pointer-events:none;
    position:absolute;
    inset:0;
    background: radial-gradient(60% 60% at 50% 40%, rgba(0,0,0,0), rgba(0,0,0,0.45));
    mix-blend-mode:multiply;
    border-radius:18px;
  }

  /* flower container (for rotation, positioning) */
  .flower {
    width:280px;
    height:280px;
    position:relative;
    transform-origin:center;
    transition: transform 450ms cubic-bezier(.2,.9,.25,1);
  }

  /* center disk */
  .center {
    position:absolute;
    left:50%;
    top:50%;
    transform:translate(-50%,-50%);
    width:60px;
    height:60px;
    border-radius:50%;
    background: radial-gradient(circle at 35% 30%, #fff1a8 0%, var(--center) 35%, #e6a800 100%);
    box-shadow:
      0 6px 20px rgba(0,0,0,0.6),
      inset 0 -6px 18px rgba(0,0,0,0.12);
    z-index:20;
  }

  /* a petal base made with an ellipse using transform scale/rotate */
  .petal {
    --angle: 0deg;
    position:absolute;
    left:50%;
    top:50%;
    transform-origin: 50% 85%;
    width:120px;
    height:180px;
    margin-left:-60px; /* center horizontally based on width */
    margin-top:-160px; /* slightly upward so base is near center */
    border-radius:60% 60% 50% 50% / 60% 60% 40% 40%;
    background: linear-gradient(180deg,
      rgba(255,255,255,0.03) 0%,
      var(--accent) 10%,
      var(--petal-base) 70%);
    box-shadow:
      0 18px 40px rgba(20,10,30,0.6),
      inset 0 4px 18px rgba(255,255,255,0.04);
    transform: rotate(var(--angle)) scaleY(0.02) scaleX(0.7);
    opacity:0;
    transition: transform 900ms cubic-bezier(.2,.9,.25,1), opacity 480ms ease, filter 500ms ease;
    filter: drop-shadow(0 8px 20px rgba(0,0,0,0.6));
    z-index:10;
  }

  /* create 8 petals by setting angles (can be changed in HTML attributes) */
  /* bloom state toggles these */
  .flower.bloom .petal{
    opacity:1;
    transform: rotate(var(--angle)) scaleY(1) scaleX(1);
    transition-delay: calc(var(--i) * 60ms);
  }

  /* small staggered "unfurl" stretch animation for realism */
  .petal::after{
    content:"";
    position:absolute;
    left:50%;
    top:12%;
    width:60%;
    height:70%;
    transform:translateX(-50%);
    border-radius:50% 50% 40% 40% / 60% 60% 35% 35%;
    background: linear-gradient(180deg, rgba(255,255,255,0.06), transparent 35%);
    opacity:0.9;
  }

  /* a place for subtle petal veins */
  .petal .vein{
    position:absolute;
    left:50%;
    top:18%;
    width:6px;
    height:68%;
    transform:translateX(-50%) rotate(-6deg);
    border-radius:4px;
    background: linear-gradient(180deg, rgba(255,255,255,0.04), rgba(0,0,0,0.08));
    opacity:0.35;
  }

  /* gentle sway after bloom */
  @keyframes sway {
    0% { transform: rotate(calc(var(--angle))) translateY(0) scaleY(1) scaleX(1); }
    50% { transform: rotate(calc(var(--angle))) translateY(6px) scaleY(1.02) scaleX(0.98); }
    100% { transform: rotate(calc(var(--angle))) translateY(0) scaleY(1) scaleX(1); }
  }

  .flower.bloom .petal {
    animation: sway 4000ms ease-in-out infinite;
    animation-delay: calc(var(--i) * 120ms);
  }

  /* stem - a subtle curved stem using pseudo-element */
  .stem {
    position:absolute;
    left:50%;
    top:78%;
    width:10px;
    height:210px;
    transform:translateX(-50%);
    z-index:5;
  }
  .stem::before{
    content:"";
    position:absolute;
    left:50%;
    transform:translateX(-50%);
    width:14px;
    height:100%;
    border-radius:12px;
    background: linear-gradient(180deg,#12311a,#0b2714);
    box-shadow: 0 8px 20px rgba(0,0,0,0.6), inset 0 8px 18px rgba(255,255,255,0.02);
  }
  .stem::after{
    content:"";
    position:absolute;
    left:50%;
    transform:translateX(-50%) rotate(-8deg);
    bottom:-26px;
    width:160px;
    height:80px;
    border-radius:80px 80px 0 0 / 40px 40px 0 0;
    background: radial-gradient(120px 40px at 40% 20%, rgba(50,150,80,0.08), transparent 40%);
    filter: blur(12px) contrast(0.9);
    opacity:0.6;
  }

  /* control/ui */
  .controls{
    position:absolute;
    right:10px;
    bottom:10px;
    display:flex;
    gap:8px;
    z-index:40;
  }
  button{
    background:transparent;
    border:1px solid rgba(255,255,255,0.08);
    color:#fff;
    padding:8px 12px;
    border-radius:10px;
    cursor:pointer;
    backdrop-filter: blur(6px);
    transition: transform 160ms ease, background 160ms ease;
  }
  button:hover{ transform:translateY(-3px) scale(1.02); background: rgba(255,255,255,0.02); }

  /* small caption */
  .caption {
    position:absolute;
    left:50%;
    bottom:-36px;
    transform:translateX(-50%);
    font-size:14px;
    color:rgba(255,255,255,0.85);
    opacity:0.85;
  }
  .hint { font-size:12px; opacity:0.6; margin-top:6px; }

  /* responsive */
  @media (max-width:480px){
    .scene { width:320px; height:320px; }
    .flower { width:220px; height:220px; }
    .petal { width:90px; height:140px; margin-top:-120px; margin-left:-45px; }
    .center { width:48px; height:48px; }
  }
</style>
</head>
<body>
  <div class="scene" aria-label="Glooming flower scene">
    <div class="flower" id="flower" role="img" aria-label="Animated blooming flower">
      <!-- 8 petals with custom properties for angle and index -->
      <!-- Adjust --angle and --i to change position and delay -->
      <div class="petal" style="--angle: 0deg;   --i:0"></div>
      <div class="petal" style="--angle: 45deg;  --i:1"></div>
      <div class="petal" style="--angle: 90deg;  --i:2"></div>
      <div class="petal" style="--angle: 135deg; --i:3"></div>
      <div class="petal" style="--angle: 180deg; --i:4"></div>
      <div class="petal" style="--angle: -135deg;--i:5"></div>
      <div class="petal" style="--angle: -90deg; --i:6"></div>
      <div class="petal" style="--angle: -45deg; --i:7"></div>

      <!-- add veins for visual detail -->
      <div class="petal" style="--angle:22.5deg; --i:8; opacity:0.98; width:80px; height:150px; margin-left:-40px; margin-top:-150px; filter:blur(0.2px) saturate(0.8); transform-origin:50% 82%;">
        <div class="vein"></div>
      </div>

      <div class="center"></div>
      <div class="stem" aria-hidden="true"></div>
    </div>

    <div class="controls" aria-hidden="true">
      <button id="toggleBtn">Toggle bloom</button>
      <button id="resetBtn">Reset (close)</button>
    </div>

    <div class="caption" aria-hidden="true">
      Glooming Flower — click the bloom ✶
      <div class="hint">Tap or press space to toggle</div>
    </div>
  </div>

<script>
  (function(){
    const flower = document.getElementById('flower');
    const toggleBtn = document.getElementById('toggleBtn');
    const resetBtn = document.getElementById('resetBtn');

    // initial gentle on-load bloom (delayed)
    window.addEventListener('load', () => {
      setTimeout(()=> flower.classList.add('bloom'), 650);
    });

    // toggle on click
    flower.addEventListener('click', () => flower.classList.toggle('bloom'));
    toggleBtn.addEventListener('click', () => flower.classList.toggle('bloom'));

    // reset (close) - remove bloom
    resetBtn.addEventListener('click', () => flower.classList.remove('bloom'));

    // keyboard accessibility: space toggles, esc closes
    document.addEventListener('keydown', (e) => {
      if (e.code === 'Space') {
        e.preventDefault();
        flower.classList.toggle('bloom');
      } else if (e.code === 'Escape') {
        flower.classList.remove('bloom');
      }
    });

    // optional: make petals respond to pointer movement a bit for depth
    document.querySelector('.scene').addEventListener('pointermove', (ev) => {
      const rect = ev.currentTarget.getBoundingClientRect();
      const cx = rect.left + rect.width/2;
      const cy = rect.top + rect.height/34;
      const dx = (ev.clientX - cx) / rect.width;
      const dy = (ev.clientY - cy) / rect.height;
      // subtle tilt
      flower.style.transform = `perspective(800px) rotateX(${(-dy*6).toFixed(2)}deg) rotateY(${(dx*6).toFixed(2)}deg)`;
    });

    document.querySelector('.scene').addEventListener('pointerleave', () => {
      flower.style.transform = '';
    });
  })();
</script>
</body>
</html>
