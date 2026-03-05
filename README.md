# Optimumer-site

<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Optimum ER — Coming Soon</title>
  <meta name="description" content="Optimum ER is a physician-led freestanding emergency department launching in the Houston area. Opening soon. Investor inquiries: investors@optimumer.com" />
  <meta name="theme-color" content="#0B1220" />

  <!-- Optional: add a social preview later -->
  <!-- <meta property="og:title" content="Optimum ER — Coming Soon" /> -->
  <!-- <meta property="og:description" content="Physician-led freestanding emergency care. Opening soon in Houston, Texas." /> -->
  <!-- <meta property="og:image" content="https://optimumer.com/og.png" /> -->

  <style>
    :root{
      --bg0:#070B14;
      --bg1:#0B1220;
      --card:#0F1A2E;
      --card2:#0C162A;
      --text:#EAF0FF;
      --muted:rgba(234,240,255,.72);
      --muted2:rgba(234,240,255,.58);
      --line:rgba(234,240,255,.10);
      --line2:rgba(234,240,255,.14);
      --accent:#9AD7FF;
      --accent2:#B7A6FF;
      --shadow: 0 30px 90px rgba(0,0,0,.55);
      --radius: 18px;
      --radius2: 24px;
      --max: 1120px;
      --pad: clamp(18px, 2.6vw, 28px);
      --h1: clamp(34px, 4.2vw, 58px);
      --h2: clamp(18px, 2vw, 22px);
      --p:  clamp(15px, 1.3vw, 18px);
      --small: 13px;
      --mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
      --sans: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, "Apple Color Emoji","Segoe UI Emoji";
    }

    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family: var(--sans);
      color: var(--text);
      background:
        radial-gradient(1200px 600px at 10% 0%, rgba(154,215,255,.16), transparent 55%),
        radial-gradient(900px 520px at 90% 18%, rgba(183,166,255,.14), transparent 55%),
        radial-gradient(900px 600px at 45% 110%, rgba(154,215,255,.10), transparent 55%),
        linear-gradient(180deg, var(--bg0), var(--bg1));
      overflow-x:hidden;
    }

    a{color:inherit; text-decoration:none}
    a:hover{opacity:.95}
    .wrap{max-width: var(--max); margin:0 auto; padding: 26px var(--pad) 60px;}

    /* Top bar */
    .top{
      display:flex; align-items:center; justify-content:space-between;
      gap:14px; padding: 14px 0 18px;
    }
    .brand{
      display:flex; align-items:center; gap:12px;
      letter-spacing:.06em;
    }
    .mark{
      width:40px; height:40px; border-radius:12px;
      background:
        linear-gradient(135deg, rgba(154,215,255,.95), rgba(183,166,255,.75));
      box-shadow: 0 18px 50px rgba(0,0,0,.45);
      position:relative;
    }
    .mark:after{
      content:"";
      position:absolute; inset:1px;
      border-radius:11px;
      background: linear-gradient(135deg, rgba(7,11,20,.55), rgba(11,18,32,.35));
      mix-blend-mode: overlay;
    }
    .brand .name{
      display:flex; flex-direction:column; line-height:1.05;
    }
    .brand .name strong{
      font-size: 14px; text-transform:uppercase;
    }
    .brand .name span{
      font-size: 12px; color: var(--muted2);
    }

    .nav{
      display:flex; gap:12px; align-items:center;
      color: var(--muted);
      font-size: 13px;
    }
    .chip{
      border:1px solid var(--line);
      background: rgba(255,255,255,.03);
      padding: 9px 12px;
      border-radius: 999px;
      backdrop-filter: blur(10px);
      display:inline-flex; align-items:center; gap:8px;
      transition: transform .15s ease, border-color .15s ease, background .15s ease;
    }
    .chip:hover{
      transform: translateY(-1px);
      border-color: var(--line2);
      background: rgba(255,255,255,.04);
    }

    /* Hero */
    .hero{
      margin-top: 18px;
      border-radius: var(--radius2);
      background:
        linear-gradient(180deg, rgba(255,255,255,.05), rgba(255,255,255,.02)),
        radial-gradient(900px 260px at 18% 0%, rgba(154,215,255,.12), transparent 55%),
        radial-gradient(700px 260px at 90% 18%, rgba(183,166,255,.10), transparent 60%);
      border: 1px solid var(--line);
      box-shadow: var(--shadow);
      overflow:hidden;
      position:relative;
    }
    .hero:before{
      content:"";
      position:absolute; inset:-2px;
      background:
        radial-gradient(900px 350px at 65% 10%, rgba(154,215,255,.10), transparent 55%),
        radial-gradient(900px 350px at 35% 0%, rgba(183,166,255,.10), transparent 55%);
      filter: blur(22px);
      opacity:.8;
      pointer-events:none;
    }
    .hero-inner{
      position:relative;
      padding: clamp(26px, 4vw, 54px);
      display:grid;
      grid-template-columns: 1.2fr .8fr;
      gap: 26px;
      align-items: start;
    }
    @media (max-width: 900px){
      .hero-inner{grid-template-columns:1fr; gap:18px;}
    }

    .kicker{
      display:inline-flex; align-items:center; gap:10px;
      font-family: var(--mono);
      font-size: 12px;
      color: var(--muted);
      letter-spacing:.06em;
      text-transform:uppercase;
      padding: 10px 12px;
      border:1px solid var(--line);
      border-radius: 999px;
      background: rgba(0,0,0,.12);
      backdrop-filter: blur(12px);
      width: fit-content;
    }
    .dot{
      width:8px; height:8px; border-radius:99px;
      background: rgba(154,215,255,.92);
      box-shadow: 0 0 0 6px rgba(154,215,255,.14);
    }

    h1{
      margin: 16px 0 10px;
      font-size: var(--h1);
      letter-spacing: -0.02em;
      line-height: 1.05;
    }
    .sub{
      font-size: var(--h2);
      color: var(--muted);
      line-height: 1.5;
      max-width: 62ch;
      margin: 0 0 18px;
    }

    .cta-row{display:flex; gap:12px; flex-wrap:wrap; margin-top: 16px;}
    .btn{
      display:inline-flex; align-items:center; justify-content:center;
      gap:10px;
      padding: 12px 16px;
      border-radius: 12px;
      border:1px solid var(--line2);
      background: rgba(255,255,255,.05);
      color: var(--text);
      font-weight: 600;
      font-size: 14px;
      letter-spacing: .01em;
      transition: transform .15s ease, background .15s ease, border-color .15s ease;
    }
    .btn:hover{transform: translateY(-1px); background: rgba(255,255,255,.065); border-color: rgba(234,240,255,.22);}
    .btn.primary{
      border-color: rgba(154,215,255,.35);
      background: linear-gradient(135deg, rgba(154,215,255,.20), rgba(183,166,255,.16));
    }
    .btn .icon{
      width:10px; height:10px; border-radius:99px;
      background: rgba(154,215,255,.95);
      box-shadow: 0 0 0 6px rgba(154,215,255,.12);
    }

    /* Right column panel */
    .panel{
      border-radius: 16px;
      border:1px solid var(--line);
      background: linear-gradient(180deg, rgba(15,26,46,.78), rgba(12,22,42,.62));
      padding: 16px;
      backdrop-filter: blur(14px);
    }
    .panel h3{
      margin:0 0 10px;
      font-size: 13px;
      letter-spacing:.06em;
      text-transform:uppercase;
      color: var(--muted);
      font-family: var(--mono);
    }
    .kv{
      display:grid;
      grid-template-columns: 1fr;
      gap: 10px;
      margin-top: 10px;
    }
    .row{
      display:flex; justify-content:space-between; align-items:flex-start;
      gap:14px;
      padding: 10px 12px;
      border-radius: 12px;
      border:1px solid rgba(234,240,255,.08);
      background: rgba(0,0,0,.10);
    }
    .row span{color: var(--muted2); font-size: 12px;}
    .row strong{font-size: 13px; font-weight: 650;}
    .fine{color: var(--muted2); font-size: 12px; line-height: 1.45; margin-top: 10px;}

    /* Sections */
    .grid{
      margin-top: 22px;
      display:grid;
      grid-template-columns: repeat(12, 1fr);
      gap: 14px;
    }
    .card{
      border-radius: var(--radius);
      border:1px solid var(--line);
      background: linear-gradient(180deg, rgba(255,255,255,.04), rgba(255,255,255,.02));
      padding: 18px;
      box-shadow: 0 18px 55px rgba(0,0,0,.35);
    }
    .card h4{
      margin: 0 0 8px;
      font-size: 13px;
      letter-spacing:.06em;
      text-transform:uppercase;
      color: var(--muted);
      font-family: var(--mono);
    }
    .card p{margin:0; font-size: var(--p); color: var(--muted); line-height: 1.6;}
    .col-6{grid-column: span 6;}
    .col-4{grid-column: span 4;}
    .col-8{grid-column: span 8;}
    .col-12{grid-column: span 12;}
    @media (max-width: 900px){
      .col-6,.col-4,.col-8{grid-column: span 12;}
    }

    .list{
      margin: 12px 0 0; padding: 0; list-style:none;
      display:grid; gap:10px;
    }
    .li{
      padding: 10px 12px;
      border: 1px solid rgba(234,240,255,.08);
      border-radius: 12px;
      background: rgba(0,0,0,.10);
      color: var(--muted);
      line-height: 1.55;
      font-size: 15px;
    }
    .li strong{color: var(--text); font-weight: 650;}

    /* Footer */
    footer{
      margin-top: 28px;
      padding-top: 18px;
      border-top: 1px solid var(--line);
      color: var(--muted2);
      display:flex; flex-wrap:wrap; justify-content:space-between; gap:12px;
      font-size: 12px;
      line-height: 1.5;
    }
    .foot-links{display:flex; gap:12px; flex-wrap:wrap;}
    .foot-links a{color: var(--muted); border-bottom: 1px solid rgba(234,240,255,.18);}
    .foot-links a:hover{border-bottom-color: rgba(234,240,255,.35);}
  </style>
</head>

<body>
  <div class="wrap">
    <div class="top">
      <div class="brand" aria-label="Optimum ER">
        <div class="mark" aria-hidden="true"></div>
        <div class="name">
          <strong>Optimum ER</strong>
          <span>Physician-led emergency care</span>
        </div>
      </div>

      <nav class="nav" aria-label="Top navigation">
        <a class="chip" href="#overview">Overview</a>
        <a class="chip" href="#status">Project Status</a>
        <a class="chip" href="#contact">Contact</a>
      </nav>
    </div>

    <section class="hero" id="overview">
      <div class="hero-inner">
        <div>
          <div class="kicker"><span class="dot" aria-hidden="true"></span> Coming soon • Houston, Texas</div>
          <h1>Modern emergency care, built to operate at a higher standard.</h1>
          <p class="sub">
            Optimum ER is a physician-led freestanding emergency department designed for rapid evaluation,
            high-acuity capability, and a patient-first experience — with a premium facility and operational discipline.
          </p>

          <div class="cta-row">
            <a class="btn primary" href="mailto:investors@optimumer.com?subject=Optimum%20ER%20%E2%80%94%20Investor%20Inquiry">
              <span class="icon" aria-hidden="true"></span>
              Investor inquiries
            </a>
            <a class="btn" href="mailto:info@optimumer.com?subject=Optimum%20ER%20%E2%80%94%20General%20Inquiry">General contact</a>
            <a class="btn" href="mailto:development@optimumer.com?subject=Optimum%20ER%20%E2%80%94%20Development%20Inquiry">Real estate / development</a>
          </div>
        </div>

        <aside class="panel" aria-label="Project facts">
          <h3>Project Snapshot</h3>
          <div class="kv">
            <div class="row">
              <span>Model</span>
              <strong>Freestanding Emergency Department</strong>
            </div>
            <div class="row">
              <span>Positioning</span>
              <strong>Premium access + high-acuity readiness</strong>
            </div>
            <div class="row">
              <span>Location</span>
              <strong>Houston Metro Area</strong>
            </div>
            <div class="row">
              <span>Status</span>
              <strong>Development in progress</strong>
            </div>
          </div>
          <p class="fine">
            This site is a preliminary landing page for project communication.
            Detailed materials are provided directly to qualified parties upon request.
          </p>
        </aside>
      </div>
    </section>

    <section class="grid" aria-label="Key positioning">
      <div class="card col-6">
        <h4>Designed like a high-performance service line</h4>
        <p>
          A disciplined clinical workflow, strong physician leadership, and operational readiness —
          built to deliver consistent care quality and an elevated patient experience.
        </p>
        <ul class="list">
          <li class="li"><strong>Speed:</strong> streamlined intake and rapid clinical decision-making</li>
          <li class="li"><strong>Capability:</strong> prepared for both routine and high-acuity presentations</li>
          <li class="li"><strong>Experience:</strong> premium facility standards and patient-centered communication</li>
        </ul>
      </div>

      <div class="card col-6">
        <h4>Facility and systems</h4>
        <p>
          Built to feel modern, calm, and clinically serious — supported by systems designed for reliability and scale.
        </p>
        <ul class="list">
          <li class="li"><strong>Clinical footprint:</strong> efficient layout designed around throughput</li>
          <li class="li"><strong>Diagnostics:</strong> imaging and lab capability aligned to emergency care demands</li>
          <li class="li"><strong>Security:</strong> professional-grade infrastructure and controlled access planning</li>
        </ul>
      </div>

      <div class="card col-4" id="status">
        <h4>Project status</h4>
        <p>
          We are currently executing development milestones and partner coordination.
          Updates will be communicated to stakeholders as they are finalized.
        </p>
      </div>

      <div class="card col-8">
        <h4>Near-term milestones</h4>
        <ul class="list">
          <li class="li"><strong>Entity + governance:</strong> operating structure, founder coordination, documentation</li>
          <li class="li"><strong>Site execution:</strong> real estate diligence, planning, and development sequencing</li>
          <li class="li"><strong>Operations:</strong> systems selection, clinical protocols, and vendor alignment</li>
        </ul>
      </div>

      <div class="card col-12" id="contact">
        <h4>Contact</h4>
        <p style="margin-bottom:12px;">
          For partnership, investor, or development inquiries, contact us using the addresses below.
        </p>
        <div class="cta-row" style="margin-top:0;">
          <a class="btn primary" href="mailto:investors@optimumer.com?subject=Optimum%20ER%20%E2%80%94%20Investor%20Inquiry">
            <span class="icon" aria-hidden="true"></span>
            investors@optimumer.com
          </a>
          <a class="btn" href="mailto:info@optimumer.com?subject=Optimum%20ER%20%E2%80%94%20General%20Inquiry">info@optimumer.com</a>
          <a class="btn" href="mailto:development@optimumer.com?subject=Optimum%20ER%20%E2%80%94%20Development%20Inquiry">development@optimumer.com</a>
        </div>
        <p class="fine" style="margin-top:12px;">
          Note: Please do not send patient health information through email.
        </p>
      </div>
    </section>

    <footer>
      <div>
        <strong style="color:var(--text); font-weight:650;">Optimum ER</strong><br/>
        <span>© <span id="y"></span> • All rights reserved</span>
      </div>
      <div class="foot-links">
        <a href="mailto:investors@optimumer.com?subject=Optimum%20ER%20%E2%80%94%20Investor%20Inquiry">Investor inquiries</a>
        <a href="mailto:info@optimumer.com?subject=Optimum%20ER%20%E2%80%94%20General%20Inquiry">Contact</a>
      </div>
    </footer>
  </div>

  <script>
    document.getElementById("y").textContent = new Date().getFullYear();
  </script>
</body>
</html>
