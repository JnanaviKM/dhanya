<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Happy Anniversary ❤️</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&family=Great+Vibes&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg1: #fff0f6;
      --bg2: #ffeef8;
      --accent: #ff4d88;
      --card: rgba(255,255,255,0.85);
      --muted:#6b6b6b;
    }
    *{box-sizing:border-box}
    html,body{height:100%;margin:0;font-family:'Poppins',system-ui,Arial}
    body{
      background: radial-gradient(circle at 10% 10%,var(--bg1), var(--bg2));
      display:flex;align-items:center;justify-content:center;padding:24px;
    }
    .stage{
      width:100%;max-width:980px;background:var(--card);border-radius:24px;box-shadow:0 10px 40px rgba(0,0,0,0.12);overflow:hidden;position:relative;
      display:grid;grid-template-columns:1fr 430px;gap:0;
    }
    @media (max-width:880px){.stage{grid-template-columns:1fr;max-width:760px}}

    /* Left content */
    .left{padding:40px 36px;display:flex;flex-direction:column;justify-content:center;gap:18px}
    .logo{display:flex;gap:12px;align-items:center}
    .logo .heart{width:48px;height:48px;border-radius:10px;background:linear-gradient(135deg,#ff8ab3,#ff4d88);display:flex;align-items:center;justify-content:center;color:white;font-weight:700;box-shadow:0 6px 20px rgba(255,77,136,0.18)}
    h1{font-family:'Great Vibes',cursive;font-size:48px;margin:0;color:var(--accent);letter-spacing:0.5px}
    p.lead{margin:0;font-size:18px;color:var(--muted)}

    .typewrap{font-size:20px;background:linear-gradient(180deg,rgba(255,255,255,0.8),rgba(255,255,255,0.7));padding:18px;border-radius:12px;box-shadow:inset 0 1px 0 rgba(255,255,255,0.6)}
    .btns{display:flex;gap:12px;margin-top:6px}
    button{cursor:pointer;border:0;padding:12px 16px;border-radius:12px;font-weight:600}
    .btn-primary{background:linear-gradient(90deg,var(--accent),#ff7ab6);color:white}
    .btn-outline{background:transparent;border:1px solid rgba(0,0,0,0.06)}

    /* Right visual panel */
    .right{background:linear-gradient(180deg,#fff,#fff0f6);padding:26px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:18px}
    .photo{width:320px;height:320px;border-radius:20px;background:linear-gradient(135deg,#fff,#ffeaf2);display:flex;align-items:center;justify-content:center;position:relative;overflow:hidden;border:6px solid rgba(255,77,136,0.06)}
    .photo img{width:100%;height:100%;object-fit:cover}
    .caption{font-size:14px;color:var(--muted)}
    .small{font-size:13px;color:#a55b78}

    /* floating hearts */
    .floating-heart{position:absolute;pointer-events:none}

    /* footer note */
    .footer{font-size:13px;color:var(--muted);text-align:center;padding:12px}

    /* reveal overlay */
    .overlay{position:absolute;inset:0;background:rgba(255,255,255,0.96);display:flex;align-items:center;justify-content:center;flex-direction:column;gap:14px;padding:24px;transition:opacity .5s ease, transform .6s ease}
    .overlay.hidden{opacity:0;transform:translateY(-12px);pointer-events:none}

    /* confetti canvas */
    canvas#confetti{position:absolute;inset:0;width:100%;height:100%;pointer-events:none}

    /* little heart animation */
    .heart-icon{width:56px;height:56px;border-radius:12px;background:linear-gradient(135deg,#ff7bb0,#ff4d88);display:flex;align-items:center;justify-content:center;color:white;font-size:28px;box-shadow:0 6px 20px rgba(255,77,136,0.20);transform-origin:center;animation:beat 1.1s infinite}
    @keyframes beat{0%{transform:scale(1)}50%{transform:scale(1.12)}100%{transform:scale(1)}}

    /* small helper */
    .hide-for-mobile{display:block}@media (max-width:560px){.hide-for-mobile{display:none}}
  </style>
</head>
<body>
  <div class="stage" role="main" aria-label="Anniversary wish card">
    <canvas id="confetti"></canvas>

    <div class="left">
      <div class="logo">
        <div class="heart">💖</div>
        <div>
          <div style="font-size:13px;color:#9b556b">For my love</div>
          <div style="font-weight:700;color:#5a2b3a">Our little world</div>
        </div>
      </div>

      <h1>Happy Anniversary</h1>
      <p class="lead">To the one who makes my days brighter — this is for you. Click <strong>Surprise me</strong> to open a little love letter & celebration ✨</p>

      <div class="typewrap" id="typewrap"><!-- typed message will appear here -->
        <span id="typed"></span><span id="cursor">|</span>
      </div>

      <div class="btns">
        <button class="btn-primary" id="revealBtn">Surprise me ❤️</button>
        <button class="btn-outline" id="toggleHearts">Toggle hearts</button>
      </div>

      <div style="margin-top:6px;color:#8b5b6b;font-size:14px">Date: <strong id="annivDate">--</strong></div>
    </div>

    <div class="right">
      <div class="photo" id="photo" style="display:flex;align-items:center;justify-content:center;font-size:48px;color:#ff4d88;background:linear-gradient(135deg,#fff,#ffeaf2);border:6px solid rgba(255,77,136,0.06);border-radius:20px;">💖</div>
      <div class="caption">To many more laughs, hugs and late-night talks —</div>
      <div class="small">Made with ♥ — click the heart to send a kiss</div>

      <button id="kissBtn" style="margin-top:6px;background:transparent;border:0;font-size:28px">💋</button>

    </div>

    <!-- overlay: love letter that reveals -->
    <div class="overlay hidden" id="overlay">
      <div class="heart-icon">♥</div>
      <div style="max-width:720px;text-align:center">
        <h2 style="margin:0;font-size:36px;color:#9b2e57;font-family:'Great Vibes',cursive">To my everything</h2>
        <p style="color:#6b4956;font-size:17px;line-height:1.45;margin-top:10px">You are my favorite hello and my hardest goodbye. Every day with you feels like a small, perfect adventure. Thank you for being you—patient, silly, kind. I love you more than words can hold.Happy 8 months anniversary, kanda ❤
I still remember the first day I met you — on 17/03/25.
On 19/05/25 at 9:16 PM it was Wednesday, I proposed to you ♥
02/05/25 — our first date 💗
11/04/25 — our first kiss 💋
I love making memories with you.
Every day with you feels like heaven.
I love talking with you every second.
We have spent these 8 months with misunderstandings and love, but we are still together. I want to spend all my life with you like this. Love is beautiful because of you.
I like spending time with you always. You care for me a lot. You have given me all the freedom. You're the best person in my life. I will choose you in every situation only you.
I will always listen to you, I will always try to make you happy, I will support you in every situation, and I will take care of you always.
Love you so much, ganda ❤😘🫂🧿💋
</p>
      </div>
      <button class="btn-primary" id="closeOverlay">Close & celebrate 🎉</button>
    </div>

    <div class="floating-heart" id="floatingHeartContainer"></div>
  </div>

  <div class="footer">Tip: open this file in a browser. You can edit the message inside the JavaScript (search for <code>messages</code>).</div>

  <script>
    // ========== Configurable message & date ==========
    const messages = [
      "Happy anniversary, my love. Every day with you is my favorite.",
      "Thanks for the giggles, the patience, and for loving me the way you do.",
      "Here’s to forever — to late nights, inside jokes, dreams we chase together.",
      "I love you — today, tomorrow, and for all the days after."
    ];
    const anniversaryDate = new Date(); // change this to your actual anniversary if you want
    document.getElementById('annivDate').textContent = anniversaryDate.toDateString();

    // ========== Typewriter ==========
    const typedEl = document.getElementById('typed');
    const cursor = document.getElementById('cursor');
    let msgIndex = 0; let charIndex = 0; let typing=false;
    function startTyping(){
      if(typing) return; typing=true; charIndex=0; typedEl.textContent='';
      const current = messages[msgIndex];
      const step = () => {
        if(charIndex <= current.length){
          typedEl.textContent = current.slice(0,charIndex);
          charIndex++; setTimeout(step, 40 + Math.random()*40);
        } else {
          typing=false; msgIndex = (msgIndex+1)%messages.length; // next
        }
      };
      step();
    }
    setInterval(()=>{ cursor.style.opacity = cursor.style.opacity==0?1:0 },500);

    // ========== Overlay reveal & confetti ==========
    const overlay = document.getElementById('overlay');
    const revealBtn = document.getElementById('revealBtn');
    const closeOverlay = document.getElementById('closeOverlay');
    revealBtn.addEventListener('click', ()=>{
      overlay.classList.remove('hidden'); startTyping(); launchConfetti();
    });
    closeOverlay.addEventListener('click', ()=>{ overlay.classList.add('hidden'); });

    // ========== Simple confetti (canvas particles) ==========
    const confettiCanvas = document.getElementById('confetti');
    const ctx = confettiCanvas.getContext('2d');
    let W, H; function resize() { W=confettiCanvas.width=confettiCanvas.offsetWidth; H=confettiCanvas.height=confettiCanvas.offsetHeight; }
    window.addEventListener('resize', resize); resize();

    function random(min,max){return Math.random()*(max-min)+min}
    let particles = [];
    function launchConfetti(){
      particles = [];
      const count = 120;
      for(let i=0;i<count;i++){ particles.push({
        x: random(0,W), y: random(-H,0), r:random(6,12), d:random(1,3),
        vx: random(-1.5,1.5), vy: random(1,4), color: `hsl(${Math.floor(random(330,360))},90%,60%)`
      })}
      requestAnimationFrame(updateConfetti);
      setTimeout(()=>{ particles=[]; ctx.clearRect(0,0,W,H); },4000);
    }
    function updateConfetti(){
      ctx.clearRect(0,0,W,H);
      for(let p of particles){
        p.x += p.vx; p.y += p.vy; p.vy += 0.02; p.x += Math.sin(p.d);
        ctx.beginPath(); ctx.fillStyle=p.color; ctx.ellipse(p.x,p.y,p.r,p.r*0.7,0,0,Math.PI*2); ctx.fill();
      }
      if(particles.length) requestAnimationFrame(updateConfetti);
    }

    // ========== Floating hearts generator ==========
    const fhc = document.getElementById('floatingHeartContainer'); let heartsOn=true;
    function spawnHeart(x,y){ if(!heartsOn) return; const h = document.createElement('div'); h.className='floating-heart';
      h.style.left = (x||(50+Math.random()*80))+'%'; h.style.top = (y||70+Math.random()*20)+'%';
      h.innerHTML = '💖'; h.style.fontSize = (12+Math.random()*28)+'px'; h.style.opacity = '0.9';
      const dur = 3000+Math.random()*2500; h.style.transition = `transform ${dur}ms linear, opacity ${dur}ms linear`;
      fhc.appendChild(h);
      requestAnimationFrame(()=>{ h.style.transform = `translateY(-${180+Math.random()*180}px) scale(${1+Math.random()}) rotate(${Math.random()*80-40}deg)`; h.style.opacity=0; });
      setTimeout(()=>h.remove(), dur+50);
    }
    // spawn a few hearts slowly
    setInterval(()=>spawnHeart(),900);

    // toggle hearts button
    document.getElementById('toggleHearts').addEventListener('click', ()=>{ heartsOn=!heartsOn; if(!heartsOn){fhc.innerHTML='';} });

    // kiss button (plays a short pop & spawn hearts)
    document.getElementById('kissBtn').addEventListener('click', ()=>{ for(let i=0;i<8;i++) spawnHeart(40+Math.random()*60,60+Math.random()*20); /* optional: play sound */ });

    // start small typing when loaded
    window.addEventListener('load', ()=>{ startTyping(); });

    // ====== Accessibility: allow keyboard reveal ======
    revealBtn.addEventListener('keyup', (e)=>{ if(e.key==='Enter') revealBtn.click(); });

    // ====== How to personalize (quick helper) ======
    // - Replace the 'messages' array above to change the typed lines.
    // - Replace the <img> src in the .photo div with a photo URL or a local image filename.
    // - Change anniversaryDate to a specific date: new Date('2022-11-18')

  </script>
</body>
</html>
