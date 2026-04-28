# che110--project
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GreenPulse — Renewable Energy Portal</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box}
:root{
  --green:#1a6b3e;--green-light:#e8f5ef;--green-mid:#2d9b5e;--green-accent:#00c97a;
  --amber:#c87300;--amber-light:#fff4e0;
  --sky:#1565c0;--sky-light:#e3f0ff;
  --earth:#5d3a1a;--earth-light:#f5ede3;
  --dark:#0d1f15;--text:#1a2e1f;--muted:#5a7060;
  --bg:#f6faf7;--white:#ffffff;--border:#d0e4d8;
  --r:12px;--shadow:0 2px 16px rgba(0,0,0,0.07);
}
body{font-family:'DM Sans',sans-serif;background:var(--bg);color:var(--text);line-height:1.6;min-height:100vh}
h1,h2,h3,h4{font-family:'Syne',sans-serif}

/* NAV */
nav{background:var(--dark);padding:0 2rem;display:flex;align-items:center;justify-content:space-between;position:sticky;top:0;z-index:100;height:58px}
.nav-logo{font-family:'Syne',sans-serif;font-weight:800;font-size:1.2rem;color:var(--green-accent);letter-spacing:-0.5px;display:flex;align-items:center;gap:8px}
.nav-logo-icon{width:28px;height:28px;background:var(--green-accent);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:14px}
.nav-links{display:flex;gap:4px;flex-wrap:wrap}
.nav-btn{background:none;border:none;color:#b0c4b8;font-family:'DM Sans',sans-serif;font-size:0.82rem;padding:6px 14px;border-radius:6px;cursor:pointer;transition:all 0.2s;font-weight:500}
.nav-btn:hover,.nav-btn.active{background:rgba(0,201,122,0.15);color:var(--green-accent)}
.nav-cta{background:var(--green-accent);color:var(--dark);font-family:'Syne',sans-serif;font-weight:700;font-size:0.8rem;padding:7px 16px;border-radius:6px;border:none;cursor:pointer;transition:all 0.2s}
.nav-cta:hover{background:#00e58a}

/* PAGES */
.page{display:none;padding:0 0 60px 0}
.page.active{display:block}

/* HERO */
.hero{background:linear-gradient(135deg,#0d1f15 0%,#1a3d26 60%,#0f2e1e 100%);color:#fff;padding:72px 2rem 80px;text-align:center;position:relative;overflow:hidden}
.hero::before{content:'';position:absolute;top:-60px;right:-60px;width:320px;height:320px;background:radial-gradient(circle,rgba(0,201,122,0.18) 0%,transparent 70%);pointer-events:none}
.hero::after{content:'';position:absolute;bottom:-40px;left:-40px;width:220px;height:220px;background:radial-gradient(circle,rgba(0,201,122,0.10) 0%,transparent 70%);pointer-events:none}
.hero-badge{display:inline-block;background:rgba(0,201,122,0.18);border:1px solid rgba(0,201,122,0.4);color:var(--green-accent);font-size:0.75rem;font-weight:600;padding:4px 14px;border-radius:20px;margin-bottom:20px;letter-spacing:0.8px;text-transform:uppercase}
.hero h1{font-size:clamp(2rem,5vw,3.4rem);font-weight:800;line-height:1.1;margin-bottom:18px;letter-spacing:-1px}
.hero h1 span{color:var(--green-accent)}
.hero p{font-size:1.05rem;color:#a0b8a8;max-width:560px;margin:0 auto 32px;font-weight:300}
.hero-actions{display:flex;gap:12px;justify-content:center;flex-wrap:wrap}
.btn-primary{background:var(--green-accent);color:var(--dark);font-family:'Syne',sans-serif;font-weight:700;font-size:0.9rem;padding:12px 28px;border-radius:8px;border:none;cursor:pointer;transition:all 0.2s}
.btn-primary:hover{background:#00e58a;transform:translateY(-1px)}
.btn-outline{background:transparent;color:#fff;font-family:'Syne',sans-serif;font-weight:600;font-size:0.9rem;padding:12px 28px;border-radius:8px;border:1.5px solid rgba(255,255,255,0.3);cursor:pointer;transition:all 0.2s}
.btn-outline:hover{border-color:#fff;background:rgba(255,255,255,0.06)}
.hero-stats{display:flex;justify-content:center;gap:40px;margin-top:52px;padding-top:36px;border-top:1px solid rgba(255,255,255,0.1);flex-wrap:wrap}
.hero-stat-num{font-family:'Syne',sans-serif;font-weight:800;font-size:1.9rem;color:var(--green-accent);line-height:1}
.hero-stat-label{font-size:0.78rem;color:#7a9c86;margin-top:4px;text-transform:uppercase;letter-spacing:0.5px}

/* SECTION */
.section{padding:52px 2rem 0;max-width:1100px;margin:0 auto}
.section-title{font-size:1.7rem;font-weight:800;margin-bottom:6px;letter-spacing:-0.5px}
.section-sub{color:var(--muted);margin-bottom:36px;font-size:0.95rem}

/* ENERGY CARDS */
.energy-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:20px}
.energy-card{background:var(--white);border:1px solid var(--border);border-radius:var(--r);overflow:hidden;cursor:pointer;transition:all 0.25s;box-shadow:var(--shadow)}
.energy-card:hover{transform:translateY(-4px);box-shadow:0 8px 32px rgba(0,0,0,0.12)}
.energy-card-header{padding:24px 24px 16px;position:relative}
.energy-icon{font-size:2.2rem;margin-bottom:12px}
.energy-card h3{font-size:1.25rem;font-weight:700;margin-bottom:6px}
.energy-card p{font-size:0.88rem;color:var(--muted);line-height:1.6}
.energy-card-tag{position:absolute;top:16px;right:16px;font-size:0.7rem;font-weight:700;padding:3px 10px;border-radius:20px;text-transform:uppercase;letter-spacing:0.5px}
.energy-card-stats{padding:16px 24px;display:flex;gap:20px;border-top:1px solid var(--border)}
.energy-card-stat{text-align:center}
.energy-card-stat-val{font-family:'Syne',sans-serif;font-weight:700;font-size:1rem}
.energy-card-stat-label{font-size:0.7rem;color:var(--muted);text-transform:uppercase;letter-spacing:0.3px}
.energy-card-footer{padding:12px 24px;background:var(--bg);border-top:1px solid var(--border)}
.learn-btn{background:none;border:none;font-size:0.83rem;font-weight:600;cursor:pointer;display:flex;align-items:center;gap:6px;transition:gap 0.2s}
.learn-btn:hover{gap:10px}

/* DETAIL PAGE */
.detail-hero{padding:40px 2rem 36px;border-bottom:1px solid var(--border)}
.detail-hero-inner{max-width:1100px;margin:0 auto}
.back-btn{background:none;border:1px solid var(--border);border-radius:6px;padding:6px 14px;font-size:0.82rem;color:var(--muted);cursor:pointer;margin-bottom:20px;display:inline-flex;align-items:center;gap:6px;transition:all 0.2s;font-family:'DM Sans',sans-serif}
.back-btn:hover{border-color:var(--green-mid);color:var(--green)}
.detail-title{font-size:2rem;font-weight:800;letter-spacing:-0.5px;margin-bottom:8px}
.detail-desc{color:var(--muted);font-size:1rem;max-width:600px}
.detail-body{max-width:1100px;margin:0 auto;padding:36px 2rem}
.detail-cols{display:grid;grid-template-columns:1fr 1fr;gap:24px}
@media(max-width:700px){.detail-cols{grid-template-columns:1fr}}
.info-card{background:var(--white);border:1px solid var(--border);border-radius:var(--r);padding:24px}
.info-card h4{font-size:1rem;font-weight:700;margin-bottom:16px}
.info-row{display:flex;justify-content:space-between;align-items:center;padding:8px 0;border-bottom:1px solid var(--bg);font-size:0.88rem}
.info-row:last-child{border-bottom:none}
.info-val{font-weight:600;font-family:'Syne',sans-serif}
.pros-cons{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-top:20px}
.pros,.cons{padding:16px;border-radius:8px}
.pros{background:#e8f5ef;border:1px solid #b8dfc9}
.cons{background:#fff4e0;border:1px solid #f5d78e}
.pros h5{color:#1a6b3e;font-size:0.85rem;font-weight:700;margin-bottom:10px;text-transform:uppercase;letter-spacing:0.5px}
.cons h5{color:#c87300;font-size:0.85rem;font-weight:700;margin-bottom:10px;text-transform:uppercase;letter-spacing:0.5px}
.pc-item{font-size:0.83rem;color:var(--text);margin-bottom:6px;display:flex;gap:8px}

/* CALCULATOR */
.calc-card{background:var(--white);border:1px solid var(--border);border-radius:var(--r);padding:28px;margin-top:24px}
.calc-card h4{font-size:1.1rem;font-weight:700;margin-bottom:20px;display:flex;align-items:center;gap:10px}
.calc-row{margin-bottom:18px}
.calc-label{font-size:0.82rem;font-weight:500;color:var(--muted);margin-bottom:6px;display:flex;justify-content:space-between}
.calc-label span{font-weight:700;color:var(--text)}
input[type=range]{width:100%;height:4px;border-radius:2px;outline:none;border:none;cursor:pointer;accent-color:var(--green-mid)}
.calc-result{background:var(--green-light);border:1px solid #b8dfc9;border-radius:8px;padding:20px;margin-top:20px}
.calc-result-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(120px,1fr));gap:16px}
.calc-metric{text-align:center}
.calc-metric-val{font-family:'Syne',sans-serif;font-weight:800;font-size:1.5rem;color:var(--green)}
.calc-metric-label{font-size:0.72rem;text-transform:uppercase;letter-spacing:0.4px;color:var(--muted);margin-top:2px}

/* SUBSIDIES */
.subsidy-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:20px}
.subsidy-card{background:var(--white);border:1px solid var(--border);border-radius:var(--r);padding:24px;position:relative;overflow:hidden}
.subsidy-card::before{content:'';position:absolute;top:0;left:0;width:4px;height:100%;border-radius:4px 0 0 4px}
.subsidy-card.central::before{background:#1565c0}
.subsidy-card.state::before{background:#2d9b5e}
.subsidy-card.intl::before{background:#c87300}
.subsidy-badge{font-size:0.7rem;font-weight:700;padding:3px 10px;border-radius:20px;text-transform:uppercase;letter-spacing:0.5px;margin-bottom:14px;display:inline-block}
.badge-central{background:#e3f0ff;color:#1565c0}
.badge-state{background:#e8f5ef;color:#1a6b3e}
.badge-intl{background:#fff4e0;color:#c87300}
.subsidy-card h3{font-size:1rem;font-weight:700;margin-bottom:8px}
.subsidy-card p{font-size:0.85rem;color:var(--muted);line-height:1.6;margin-bottom:16px}
.subsidy-benefit{font-size:0.82rem;font-weight:600;color:var(--green);display:flex;align-items:center;gap:6px}
.apply-btn{margin-top:14px;background:none;border:1px solid var(--border);border-radius:6px;padding:7px 16px;font-size:0.8rem;font-weight:600;cursor:pointer;color:var(--text);transition:all 0.2s;font-family:'DM Sans',sans-serif}
.apply-btn:hover{border-color:var(--green-mid);color:var(--green);background:var(--green-light)}

/* STORIES */
.stories-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:20px}
.story-card{background:var(--white);border:1px solid var(--border);border-radius:var(--r);overflow:hidden;box-shadow:var(--shadow)}
.story-header{height:140px;display:flex;align-items:center;justify-content:center;font-size:3.5rem;position:relative}
.story-body{padding:20px}
.story-location{font-size:0.75rem;text-transform:uppercase;letter-spacing:0.7px;color:var(--muted);margin-bottom:8px;display:flex;align-items:center;gap:5px}
.story-card h3{font-size:1rem;font-weight:700;margin-bottom:8px;line-height:1.3}
.story-card p{font-size:0.85rem;color:var(--muted);line-height:1.6;margin-bottom:16px}
.story-impacts{display:flex;gap:10px;flex-wrap:wrap}
.impact-pill{font-size:0.72rem;font-weight:600;padding:4px 10px;border-radius:20px}

/* TABS */
.tab-bar{display:flex;gap:4px;border-bottom:1px solid var(--border);margin-bottom:28px}
.tab{background:none;border:none;padding:10px 18px;font-size:0.85rem;font-weight:600;color:var(--muted);cursor:pointer;border-bottom:2px solid transparent;margin-bottom:-1px;transition:all 0.2s;font-family:'DM Sans',sans-serif}
.tab.active{color:var(--green);border-bottom-color:var(--green)}
.tab:hover:not(.active){color:var(--text)}
.tab-content{display:none}
.tab-content.active{display:block}

/* GLOBAL BAR */
.global-bar{background:var(--dark);color:#fff;padding:36px 2rem}
.global-inner{max-width:1100px;margin:0 auto}
.global-bar h2{font-size:1.4rem;font-weight:700;color:var(--green-accent);margin-bottom:20px}
.global-stats{display:flex;gap:32px;flex-wrap:wrap}
.g-stat{border-left:2px solid rgba(0,201,122,0.3);padding-left:16px}
.g-stat-num{font-family:'Syne',sans-serif;font-weight:800;font-size:1.6rem;color:var(--green-accent)}
.g-stat-label{font-size:0.78rem;color:#7a9c86}

/* PROGRESS BAR */
.progress-wrap{margin-bottom:14px}
.progress-label{display:flex;justify-content:space-between;font-size:0.8rem;margin-bottom:5px;color:var(--muted)}
.progress-bar{height:8px;background:#e0ece4;border-radius:4px;overflow:hidden}
.progress-fill{height:100%;border-radius:4px}

/* FOOTER */
footer{background:var(--dark);color:#7a9c86;padding:32px 2rem;margin-top:60px;text-align:center}
footer .logo{font-family:'Syne',sans-serif;font-weight:800;color:var(--green-accent);font-size:1.1rem;margin-bottom:8px}
footer p{font-size:0.82rem}

@keyframes fadeIn{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:translateY(0)}}
.page.active .section,.page.active .hero,.page.active .detail-hero,.page.active .global-bar{animation:fadeIn 0.35s ease both}
</style>
</head>
<body>

<nav>
  <div class="nav-logo"><div class="nav-logo-icon">⚡</div>GreenPulse</div>
  <div class="nav-links">
    <button class="nav-btn active" onclick="showPage('home')">Home</button>
    <button class="nav-btn" onclick="showPage('solar')">☀ Solar</button>
    <button class="nav-btn" onclick="showPage('wind')">💨 Wind</button>
    <button class="nav-btn" onclick="showPage('biogas')">🌿 Biogas</button>
    <button class="nav-btn" onclick="showPage('subsidies')">🏦 Schemes</button>
    <button class="nav-btn" onclick="showPage('stories')">🌟 Stories</button>
  </div>
  <button class="nav-cta" onclick="showPage('subsidies')">Get Subsidy →</button>
</nav>

<!-- ═══════════════════════════════ HOME PAGE ═══════════════════════════════ -->
<div id="page-home" class="page active">
  <div class="hero">
    <div class="hero-badge">India's Clean Energy Hub</div>
    <h1>Power Your Future With<br><span>Renewable Energy</span></h1>
    <p>Discover solar, wind, and biogas solutions — with government subsidies, cost calculators, and real success stories from across India.</p>
    <div class="hero-actions">
      <button class="btn-primary" onclick="showPage('subsidies')">Explore Subsidies</button>
      <button class="btn-outline" onclick="showPage('stories')">View Success Stories</button>
    </div>
    <div class="hero-stats">
      <div class="hero-stat">
        <div class="hero-stat-num">500 GW</div>
        <div class="hero-stat-label">India's 2030 RE Target</div>
      </div>
      <div class="hero-stat">
        <div class="hero-stat-num">190 GW</div>
        <div class="hero-stat-label">Installed RE Capacity</div>
      </div>
      <div class="hero-stat">
        <div class="hero-stat-num">₹2.5L Cr</div>
        <div class="hero-stat-label">Annual Investment</div>
      </div>
      <div class="hero-stat">
        <div class="hero-stat-num">47%</div>
        <div class="hero-stat-label">Cost Reduction (Solar)</div>
      </div>
    </div>
  </div>

  <div class="global-bar">
    <div class="global-inner">
      <h2>Global Renewable Status 2024</h2>
      <div class="global-stats">
        <div class="g-stat"><div class="g-stat-num">3,870 GW</div><div class="g-stat-label">Global RE Capacity</div></div>
        <div class="g-stat"><div class="g-stat-num">30%</div><div class="g-stat-label">World Electricity from RE</div></div>
        <div class="g-stat"><div class="g-stat-num">13.7M</div><div class="g-stat-label">Jobs in RE Sector</div></div>
        <div class="g-stat"><div class="g-stat-num">85%</div><div class="g-stat-label">Cost Drop (Solar PV)</div></div>
      </div>
    </div>
  </div>

  <div class="section">
    <div class="section-title">Explore Energy Sources</div>
    <div class="section-sub">Click any source to learn more, run calculations, and find subsidies</div>
    <div class="energy-grid">

      <div class="energy-card" onclick="showPage('solar')">
        <div class="energy-card-header" style="background:#fffdf0">
          <span class="energy-card-tag" style="background:#fff4e0;color:#c87300">Most Popular</span>
          <div class="energy-icon">☀️</div>
          <h3>Solar Energy</h3>
          <p>Harness sunlight to generate clean electricity. Ideal for homes, farms, and businesses with rooftop or ground-mounted systems.</p>
        </div>
        <div class="energy-card-stats">
          <div class="energy-card-stat"><div class="energy-card-stat-val" style="color:#c87300">₹45-60/W</div><div class="energy-card-stat-label">Install Cost</div></div>
          <div class="energy-card-stat"><div class="energy-card-stat-val" style="color:#2d9b5e">25 Yrs</div><div class="energy-card-stat-label">Panel Life</div></div>
          <div class="energy-card-stat"><div class="energy-card-stat-val" style="color:#1565c0">40%</div><div class="energy-card-stat-label">Subsidy Up To</div></div>
        </div>
        <div class="energy-card-footer"><button class="learn-btn" style="color:#c87300">Learn More →</button></div>
      </div>

      <div class="energy-card" onclick="showPage('wind')">
        <div class="energy-card-header" style="background:#f0f6ff">
          <span class="energy-card-tag" style="background:#e3f0ff;color:#1565c0">High Output</span>
          <div class="energy-icon">💨</div>
          <h3>Wind Energy</h3>
          <p>Convert wind power into electricity using turbines. Best suited for coastal regions, plains, and high-altitude areas.</p>
        </div>
        <div class="energy-card-stats">
          <div class="energy-card-stat"><div class="energy-card-stat-val" style="color:#1565c0">₹6-7 Cr/MW</div><div class="energy-card-stat-label">Project Cost</div></div>
          <div class="energy-card-stat"><div class="energy-card-stat-val" style="color:#2d9b5e">20 Yrs</div><div class="energy-card-stat-label">Turbine Life</div></div>
          <div class="energy-card-stat"><div class="energy-card-stat-val" style="color:#1565c0">30-35%</div><div class="energy-card-stat-label">Capacity Factor</div></div>
        </div>
        <div class="energy-card-footer"><button class="learn-btn" style="color:#1565c0">Learn More →</button></div>
      </div>

      <div class="energy-card" onclick="showPage('biogas')">
        <div class="energy-card-header" style="background:#f2faf4">
          <span class="energy-card-tag" style="background:#e8f5ef;color:#1a6b3e">Farm Friendly</span>
          <div class="energy-icon">🌿</div>
          <h3>Biogas Energy</h3>
          <p>Generate fuel from organic waste — crop residue, animal dung, kitchen waste. Perfect for rural communities and farms.</p>
        </div>
        <div class="energy-card-stats">
          <div class="energy-card-stat"><div class="energy-card-stat-val" style="color:#1a6b3e">₹15-25K</div><div class="energy-card-stat-label">Plant Cost</div></div>
          <div class="energy-card-stat"><div class="energy-card-stat-val" style="color:#2d9b5e">15-20 Yrs</div><div class="energy-card-stat-label">Plant Life</div></div>
          <div class="energy-card-stat"><div class="energy-card-stat-val" style="color:#1565c0">50%</div><div class="energy-card-stat-label">Subsidy Up To</div></div>
        </div>
        <div class="energy-card-footer"><button class="learn-btn" style="color:#1a6b3e">Learn More →</button></div>
      </div>
    </div>
  </div>

  <div class="section" style="margin-top:48px">
    <div class="section-title">India's RE Progress by State</div>
    <div class="section-sub">Installed solar capacity (GW) — top performing states</div>
    <div style="background:var(--white);border:1px solid var(--border);border-radius:var(--r);padding:28px">
      <div id="prog-wrap"></div>
    </div>
  </div>

  <div class="section" style="margin-top:48px">
    <div class="section-title">Why Renewable Energy?</div>
    <div class="section-sub">Key benefits for India and the world</div>
    <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px">
      <div style="background:var(--white);border:1px solid var(--border);border-radius:var(--r);padding:20px">
        <div style="font-size:1.8rem;margin-bottom:12px">🌍</div>
        <h4 style="font-size:0.95rem;margin-bottom:8px">Climate Action</h4>
        <p style="font-size:0.83rem;color:var(--muted)">Reduce CO₂ emissions by up to 90% compared to fossil fuels. India targets net zero by 2070.</p>
      </div>
      <div style="background:var(--white);border:1px solid var(--border);border-radius:var(--r);padding:20px">
        <div style="font-size:1.8rem;margin-bottom:12px">💰</div>
        <h4 style="font-size:0.95rem;margin-bottom:8px">Cost Savings</h4>
        <p style="font-size:0.83rem;color:var(--muted)">Solar electricity now cheaper than coal at ₹2/unit. Save ₹30,000–₹1L per year on electricity.</p>
      </div>
      <div style="background:var(--white);border:1px solid var(--border);border-radius:var(--r);padding:20px">
        <div style="font-size:1.8rem;margin-bottom:12px">🔋</div>
        <h4 style="font-size:0.95rem;margin-bottom:8px">Energy Security</h4>
        <p style="font-size:0.83rem;color:var(--muted)">Reduce dependence on imported oil & gas. India spends ₹16 lakh crore annually on fossil fuel imports.</p>
      </div>
      <div style="background:var(--white);border:1px solid var(--border);border-radius:var(--r);padding:20px">
        <div style="font-size:1.8rem;margin-bottom:12px">👩‍🌾</div>
        <h4 style="font-size:0.95rem;margin-bottom:8px">Rural Empowerment</h4>
        <p style="font-size:0.83rem;color:var(--muted)">14.5 million RE jobs in India by 2030. Biogas plants support 5 crore rural households.</p>
      </div>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════ SOLAR PAGE ═══════════════════════════════ -->
<div id="page-solar" class="page">
  <div class="detail-hero">
    <div class="detail-hero-inner">
      <button class="back-btn" onclick="showPage('home')">← Back to Home</button>
      <div style="display:flex;align-items:center;gap:16px;margin-bottom:10px">
        <div style="width:52px;height:52px;background:#fff4e0;border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:1.8rem">☀️</div>
        <div>
          <div class="detail-title">Solar Energy</div>
          <div class="detail-desc">Photovoltaic systems converting sunlight into clean electricity for homes, farms, and industry</div>
        </div>
      </div>
    </div>
  </div>
  <div class="detail-body">
    <div class="tab-bar">
      <button class="tab active" onclick="switchTab(event,'solar','overview')">Overview</button>
      <button class="tab" onclick="switchTab(event,'solar','calculator')">Calculator</button>
      <button class="tab" onclick="switchTab(event,'solar','techspecs')">Tech Specs</button>
    </div>

    <div id="solar-overview" class="tab-content active">
      <div class="detail-cols">
        <div>
          <div class="info-card">
            <h4>Key Statistics</h4>
            <div class="info-row"><span>India Installed Capacity</span><span class="info-val" style="color:var(--green)">73 GW</span></div>
            <div class="info-row"><span>Global Rank</span><span class="info-val">4th</span></div>
            <div class="info-row"><span>Avg. Solar Irradiation</span><span class="info-val">5.5 kWh/m²/day</span></div>
            <div class="info-row"><span>Rooftop Solar Potential</span><span class="info-val">637 GW</span></div>
            <div class="info-row"><span>Cheapest Tariff Achieved</span><span class="info-val">₹1.99/kWh</span></div>
            <div class="info-row"><span>Panel Efficiency Range</span><span class="info-val">18–23%</span></div>
          </div>
          <div class="pros-cons">
            <div class="pros">
              <h5>✓ Advantages</h5>
              <div class="pc-item"><span>✔</span>Zero fuel cost after installation</div>
              <div class="pc-item"><span>✔</span>25+ year lifespan</div>
              <div class="pc-item"><span>✔</span>Minimal maintenance</div>
              <div class="pc-item"><span>✔</span>Works in cloudy weather too</div>
              <div class="pc-item"><span>✔</span>Net metering — sell extra power</div>
            </div>
            <div class="cons">
              <h5>⚠ Considerations</h5>
              <div class="pc-item"><span>•</span>High upfront cost</div>
              <div class="pc-item"><span>•</span>Needs roof space / land</div>
              <div class="pc-item"><span>•</span>No generation at night</div>
              <div class="pc-item"><span>•</span>Battery needed for 24hr supply</div>
            </div>
          </div>
        </div>
        <div>
          <div class="info-card" style="margin-bottom:20px">
            <h4>Solar Irradiation Map — India</h4>
            <svg viewBox="0 0 300 260" style="width:100%;border-radius:8px;background:#f0f6ff">
              <rect x="10" y="10" width="280" height="240" rx="8" fill="#e3f0ff"/>
              <text x="150" y="35" text-anchor="middle" font-size="11" fill="#1565c0" font-weight="600">Solar Irradiation (kWh/m²/day)</text>
              <ellipse cx="150" cy="140" rx="95" ry="105" fill="#fff4e0" stroke="#f5d78e" stroke-width="1"/>
              <rect x="90" y="55" width="120" height="55" rx="4" fill="#e8f5ef" opacity="0.8"/>
              <text x="150" y="82" text-anchor="middle" font-size="9" fill="#1a6b3e">North India</text>
              <text x="150" y="96" text-anchor="middle" font-size="11" fill="#1a6b3e" font-weight="700">5.0–5.5</text>
              <rect x="85" y="115" width="130" height="45" rx="4" fill="#c87300" opacity="0.25"/>
              <text x="150" y="137" text-anchor="middle" font-size="9" fill="#c87300">Central India (Best)</text>
              <text x="150" y="151" text-anchor="middle" font-size="11" fill="#c87300" font-weight="700">6.0–6.5</text>
              <ellipse cx="150" cy="195" rx="60" ry="35" fill="#c87300" opacity="0.18"/>
              <text x="150" y="192" text-anchor="middle" font-size="9" fill="#c87300">South India</text>
              <text x="150" y="206" text-anchor="middle" font-size="11" fill="#c87300" font-weight="700">5.5–6.0</text>
              <rect x="20" y="220" width="14" height="10" rx="2" fill="#e8f5ef" stroke="#b8dfc9" stroke-width="0.5"/>
              <text x="38" y="229" font-size="8" fill="#5a7060">4.5–5.5</text>
              <rect x="80" y="220" width="14" height="10" rx="2" fill="#f5d78e"/>
              <text x="98" y="229" font-size="8" fill="#5a7060">5.5–6.0</text>
              <rect x="140" y="220" width="14" height="10" rx="2" fill="#c87300" opacity="0.5"/>
              <text x="158" y="229" font-size="8" fill="#5a7060">6.0–6.5</text>
            </svg>
          </div>
          <div class="info-card">
            <h4>Types of Solar Systems</h4>
            <div class="info-row"><span>On-grid (Grid-tied)</span><span class="info-val" style="color:#2d9b5e">Most Common</span></div>
            <div class="info-row"><span>Off-grid (Battery)</span><span class="info-val">Rural Areas</span></div>
            <div class="info-row"><span>Hybrid</span><span class="info-val">Best Reliability</span></div>
            <div class="info-row"><span>Solar Pump</span><span class="info-val">Agriculture</span></div>
            <div class="info-row"><span>Solar Street Light</span><span class="info-val">Infrastructure</span></div>
          </div>
        </div>
      </div>
    </div>

    <div id="solar-calculator" class="tab-content">
      <div class="calc-card">
        <h4>🔆 Solar Rooftop Calculator</h4>
        <div class="calc-row">
          <div class="calc-label">Monthly Electricity Bill (₹)<span id="s-bill-val">₹2,000</span></div>
          <input type="range" min="500" max="20000" step="500" value="2000" id="s-bill" oninput="calcSolar()">
        </div>
        <div class="calc-row">
          <div class="calc-label">Available Roof Area (sq. ft.)<span id="s-area-val">500 sq.ft</span></div>
          <input type="range" min="100" max="5000" step="50" value="500" id="s-area" oninput="calcSolar()">
        </div>
        <div class="calc-row">
          <div class="calc-label">Subsidy Available<span id="s-sub-val">30%</span></div>
          <input type="range" min="0" max="40" step="5" value="30" id="s-sub" oninput="calcSolar()">
        </div>
        <div class="calc-row">
          <div class="calc-label">Grid Electricity Rate (₹/unit)<span id="s-rate-val">₹7/unit</span></div>
          <input type="range" min="3" max="15" step="0.5" value="7" id="s-rate" oninput="calcSolar()">
        </div>
        <div class="calc-result">
          <div class="calc-result-grid">
            <div class="calc-metric"><div class="calc-metric-val" id="sr-size">2.9 kW</div><div class="calc-metric-label">System Size</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="sr-cost">₹130K</div><div class="calc-metric-label">Total Cost</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="sr-subsidy">₹39K</div><div class="calc-metric-label">Subsidy Amount</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="sr-net">₹91K</div><div class="calc-metric-label">Net Cost</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="sr-savings">₹24K/yr</div><div class="calc-metric-label">Annual Savings</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="sr-payback">3.8 Yrs</div><div class="calc-metric-label">Payback Period</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="sr-25yr">₹5.1L</div><div class="calc-metric-label">25-Year Savings</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="sr-co2">1.4 T</div><div class="calc-metric-label">CO₂ Saved/Year</div></div>
          </div>
        </div>
        <p style="font-size:0.75rem;color:var(--muted);margin-top:12px">* Estimates based on average conditions. Consult a certified installer for an accurate quote.</p>
      </div>
    </div>

    <div id="solar-techspecs" class="tab-content">
      <div class="detail-cols">
        <div class="info-card">
          <h4>Panel Technologies</h4>
          <div class="info-row"><span>Monocrystalline</span><span class="info-val">22–24% efficiency</span></div>
          <div class="info-row"><span>Polycrystalline</span><span class="info-val">16–18% efficiency</span></div>
          <div class="info-row"><span>Thin-film (CIGS)</span><span class="info-val">12–15% efficiency</span></div>
          <div class="info-row"><span>Bifacial</span><span class="info-val">+10–20% output</span></div>
          <div class="info-row"><span>PERC Technology</span><span class="info-val">Latest standard</span></div>
        </div>
        <div class="info-card">
          <h4>Installation Requirements</h4>
          <div class="info-row"><span>Shadow-free roof area</span><span class="info-val">10 sq.ft/100W</span></div>
          <div class="info-row"><span>Roof load bearing capacity</span><span class="info-val">25 kg/m²</span></div>
          <div class="info-row"><span>Optimal panel tilt (India)</span><span class="info-val">10–30°</span></div>
          <div class="info-row"><span>Panel orientation</span><span class="info-val">South-facing</span></div>
          <div class="info-row"><span>Distance from grid meter</span><span class="info-val">&lt;5 meters ideal</span></div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════ WIND PAGE ═══════════════════════════════ -->
<div id="page-wind" class="page">
  <div class="detail-hero">
    <div class="detail-hero-inner">
      <button class="back-btn" onclick="showPage('home')">← Back to Home</button>
      <div style="display:flex;align-items:center;gap:16px;margin-bottom:10px">
        <div style="width:52px;height:52px;background:#e3f0ff;border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:1.8rem">💨</div>
        <div>
          <div class="detail-title">Wind Energy</div>
          <div class="detail-desc">Converting kinetic wind energy into clean electricity via turbines — from small home units to massive wind farms</div>
        </div>
      </div>
    </div>
  </div>
  <div class="detail-body">
    <div class="tab-bar">
      <button class="tab active" onclick="switchTab(event,'wind','overview')">Overview</button>
      <button class="tab" onclick="switchTab(event,'wind','calculator')">Calculator</button>
      <button class="tab" onclick="switchTab(event,'wind','regions')">Best Regions</button>
    </div>
    <div id="wind-overview" class="tab-content active">
      <div class="detail-cols">
        <div>
          <div class="info-card">
            <h4>Key Statistics</h4>
            <div class="info-row"><span>India Installed Capacity</span><span class="info-val" style="color:#1565c0">46 GW</span></div>
            <div class="info-row"><span>Global Rank</span><span class="info-val">4th</span></div>
            <div class="info-row"><span>Avg Wind Speed (good sites)</span><span class="info-val">6–8 m/s</span></div>
            <div class="info-row"><span>India Wind Potential</span><span class="info-val">302 GW onshore</span></div>
            <div class="info-row"><span>Largest Wind Farm</span><span class="info-val">Muppandal, TN (1.5 GW)</span></div>
            <div class="info-row"><span>Tariff (recent bids)</span><span class="info-val">₹2.4–3.2/kWh</span></div>
          </div>
          <div class="pros-cons">
            <div class="pros">
              <h5>✓ Advantages</h5>
              <div class="pc-item"><span>✔</span>Low operating cost</div>
              <div class="pc-item"><span>✔</span>Land can still be farmed</div>
              <div class="pc-item"><span>✔</span>Generates at night &amp; cloudy days</div>
              <div class="pc-item"><span>✔</span>Lowest cost electricity globally</div>
            </div>
            <div class="cons">
              <h5>⚠ Considerations</h5>
              <div class="pc-item"><span>•</span>Variable output (wind dependent)</div>
              <div class="pc-item"><span>•</span>High initial capital required</div>
              <div class="pc-item"><span>•</span>Noise &amp; visual impact</div>
              <div class="pc-item"><span>•</span>Best sites already taken</div>
            </div>
          </div>
        </div>
        <div>
          <div class="info-card">
            <h4>Wind Turbine Types</h4>
            <div class="info-row"><span>Small Wind (1–10 kW)</span><span class="info-val">Home/Farm Use</span></div>
            <div class="info-row"><span>Medium (10 kW–1 MW)</span><span class="info-val">Commercial</span></div>
            <div class="info-row"><span>Utility Scale (&gt;2 MW)</span><span class="info-val">Wind Farms</span></div>
            <div class="info-row"><span>Offshore Wind</span><span class="info-val">Emerging in India</span></div>
            <div class="info-row"><span>Vertical Axis (VAWT)</span><span class="info-val">Urban/Rooftop</span></div>
          </div>
          <div class="info-card" style="margin-top:20px">
            <h4>Wind Energy by State (GW)</h4>
            <div style="height:155px;display:flex;align-items:flex-end;gap:6px;padding-top:30px">
              <div style="flex:1;background:#e3f0ff;border-radius:4px 4px 0 0;height:100%;position:relative">
                <div style="position:absolute;top:-22px;left:50%;transform:translateX(-50%);font-size:0.65rem;font-weight:700;color:#1565c0;white-space:nowrap">15.7</div>
                <div style="position:absolute;bottom:-20px;left:50%;transform:translateX(-50%);font-size:0.65rem;color:var(--muted);white-space:nowrap">Tamil Nadu</div>
              </div>
              <div style="flex:1;background:#bdd4f5;border-radius:4px 4px 0 0;height:80%;position:relative">
                <div style="position:absolute;top:-22px;left:50%;transform:translateX(-50%);font-size:0.65rem;font-weight:700;color:#1565c0;white-space:nowrap">12.5</div>
                <div style="position:absolute;bottom:-20px;left:50%;transform:translateX(-50%);font-size:0.65rem;color:var(--muted);white-space:nowrap">Gujarat</div>
              </div>
              <div style="flex:1;background:#c4d9f5;border-radius:4px 4px 0 0;height:60%;position:relative">
                <div style="position:absolute;top:-22px;left:50%;transform:translateX(-50%);font-size:0.65rem;font-weight:700;color:#1565c0;white-space:nowrap">7.3</div>
                <div style="position:absolute;bottom:-20px;left:50%;transform:translateX(-50%);font-size:0.65rem;color:var(--muted);white-space:nowrap">Rajasthan</div>
              </div>
              <div style="flex:1;background:#cde0f5;border-radius:4px 4px 0 0;height:50%;position:relative">
                <div style="position:absolute;top:-22px;left:50%;transform:translateX(-50%);font-size:0.65rem;font-weight:700;color:#1565c0;white-space:nowrap">6.1</div>
                <div style="position:absolute;bottom:-20px;left:50%;transform:translateX(-50%);font-size:0.65rem;color:var(--muted);white-space:nowrap">Karnataka</div>
              </div>
              <div style="flex:1;background:#d8e9f8;border-radius:4px 4px 0 0;height:40%;position:relative">
                <div style="position:absolute;top:-22px;left:50%;transform:translateX(-50%);font-size:0.65rem;font-weight:700;color:#1565c0;white-space:nowrap">4.8</div>
                <div style="position:absolute;bottom:-20px;left:50%;transform:translateX(-50%);font-size:0.65rem;color:var(--muted);white-space:nowrap">AP</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div id="wind-calculator" class="tab-content">
      <div class="calc-card">
        <h4>🌬️ Wind Energy Calculator</h4>
        <div class="calc-row">
          <div class="calc-label">Average Wind Speed (m/s)<span id="w-speed-val">6 m/s</span></div>
          <input type="range" min="2" max="15" step="0.5" value="6" id="w-speed" oninput="calcWind()">
        </div>
        <div class="calc-row">
          <div class="calc-label">Number of Turbines<span id="w-count-val">1 turbine</span></div>
          <input type="range" min="1" max="20" step="1" value="1" id="w-count" oninput="calcWind()">
        </div>
        <div class="calc-row">
          <div class="calc-label">Turbine Capacity (kW)<span id="w-cap-val">2 kW</span></div>
          <input type="range" min="1" max="100" step="1" value="2" id="w-cap" oninput="calcWind()">
        </div>
        <div class="calc-result">
          <div class="calc-result-grid">
            <div class="calc-metric"><div class="calc-metric-val" id="wr-annual" style="color:#1565c0">5,256 kWh</div><div class="calc-metric-label">Annual Generation</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="wr-revenue" style="color:#1565c0">₹36,792</div><div class="calc-metric-label">Annual Revenue</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="wr-cost" style="color:#1565c0">₹4.0L</div><div class="calc-metric-label">Est. Capital Cost</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="wr-payback" style="color:#1565c0">10.9 Yrs</div><div class="calc-metric-label">Payback Period</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="wr-co2" style="color:#1565c0">3.7 T</div><div class="calc-metric-label">CO₂ Saved/Year</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="wr-cf" style="color:#1565c0">30%</div><div class="calc-metric-label">Capacity Factor</div></div>
          </div>
        </div>
        <p style="font-size:0.75rem;color:var(--muted);margin-top:12px">* Assumes ₹7/unit grid rate, 30% capacity factor. Wind speed critically affects output (power ∝ speed³).</p>
      </div>
    </div>

    <div id="wind-regions" class="tab-content">
      <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:16px">
        <div class="info-card"><h4>Tamil Nadu 🌊</h4><div class="info-row"><span>Wind Speed</span><span class="info-val">7–9 m/s</span></div><div class="info-row"><span>Potential</span><span class="info-val">34 GW</span></div><div class="info-row"><span>Best Locations</span><span class="info-val">Muppandal, Aralvaimozhi</span></div></div>
        <div class="info-card"><h4>Gujarat 🏔️</h4><div class="info-row"><span>Wind Speed</span><span class="info-val">6–8 m/s</span></div><div class="info-row"><span>Potential</span><span class="info-val">35 GW</span></div><div class="info-row"><span>Best Locations</span><span class="info-val">Kutch, Saurashtra coast</span></div></div>
        <div class="info-card"><h4>Rajasthan 🏜️</h4><div class="info-row"><span>Wind Speed</span><span class="info-val">5–7 m/s</span></div><div class="info-row"><span>Potential</span><span class="info-val">127 GW</span></div><div class="info-row"><span>Best Locations</span><span class="info-val">Jaisalmer, Barmer</span></div></div>
        <div class="info-card"><h4>Andhra Pradesh 🌾</h4><div class="info-row"><span>Wind Speed</span><span class="info-val">6–8 m/s</span></div><div class="info-row"><span>Potential</span><span class="info-val">44 GW</span></div><div class="info-row"><span>Best Locations</span><span class="info-val">Kurnool, Kadapa</span></div></div>
        <div class="info-card"><h4>Karnataka 🌲</h4><div class="info-row"><span>Wind Speed</span><span class="info-val">5–7 m/s</span></div><div class="info-row"><span>Potential</span><span class="info-val">55 GW</span></div><div class="info-row"><span>Best Locations</span><span class="info-val">Chitradurga, Gadag</span></div></div>
        <div class="info-card"><h4>Maharashtra 🏭</h4><div class="info-row"><span>Wind Speed</span><span class="info-val">5–7 m/s</span></div><div class="info-row"><span>Potential</span><span class="info-val">45 GW</span></div><div class="info-row"><span>Best Locations</span><span class="info-val">Dhule, Sangli, Satara</span></div></div>
      </div>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════ BIOGAS PAGE ═══════════════════════════════ -->
<div id="page-biogas" class="page">
  <div class="detail-hero">
    <div class="detail-hero-inner">
      <button class="back-btn" onclick="showPage('home')">← Back to Home</button>
      <div style="display:flex;align-items:center;gap:16px;margin-bottom:10px">
        <div style="width:52px;height:52px;background:#e8f5ef;border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:1.8rem">🌿</div>
        <div>
          <div class="detail-title">Biogas Energy</div>
          <div class="detail-desc">Converting organic waste into cooking fuel, electricity, and valuable biofertilizer for farmers</div>
        </div>
      </div>
    </div>
  </div>
  <div class="detail-body">
    <div class="tab-bar">
      <button class="tab active" onclick="switchTab(event,'biogas','overview')">Overview</button>
      <button class="tab" onclick="switchTab(event,'biogas','calculator')">Calculator</button>
      <button class="tab" onclick="switchTab(event,'biogas','process')">How It Works</button>
    </div>
    <div id="biogas-overview" class="tab-content active">
      <div class="detail-cols">
        <div>
          <div class="info-card">
            <h4>Key Statistics</h4>
            <div class="info-row"><span>Biogas Plants in India</span><span class="info-val" style="color:var(--green)">50 Lakh+</span></div>
            <div class="info-row"><span>Total Potential</span><span class="info-val">62 BCM/year</span></div>
            <div class="info-row"><span>Gas from 1 kg cow dung</span><span class="info-val">~40 litres gas</span></div>
            <div class="info-row"><span>Slurry fertilizer value</span><span class="info-val">₹2,000–5,000/ton</span></div>
            <div class="info-row"><span>Compressed Biogas (CBG)</span><span class="info-val">LPG replacement</span></div>
            <div class="info-row"><span>Methane content</span><span class="info-val">55–70%</span></div>
          </div>
          <div class="pros-cons">
            <div class="pros">
              <h5>✓ Advantages</h5>
              <div class="pc-item"><span>✔</span>Uses waste as resource</div>
              <div class="pc-item"><span>✔</span>24×7 continuous production</div>
              <div class="pc-item"><span>✔</span>Biofertilizer as bonus</div>
              <div class="pc-item"><span>✔</span>Low cost, local technology</div>
              <div class="pc-item"><span>✔</span>Reduces LPG dependence</div>
            </div>
            <div class="cons">
              <h5>⚠ Considerations</h5>
              <div class="pc-item"><span>•</span>Needs daily waste input</div>
              <div class="pc-item"><span>•</span>Odour management needed</div>
              <div class="pc-item"><span>•</span>Slower payback</div>
              <div class="pc-item"><span>•</span>Requires water supply</div>
            </div>
          </div>
        </div>
        <div>
          <div class="info-card" style="margin-bottom:20px">
            <h4>Feedstock Sources</h4>
            <div class="info-row"><span>Cattle dung</span><span class="info-val">Most common</span></div>
            <div class="info-row"><span>Kitchen/food waste</span><span class="info-val">Urban plants</span></div>
            <div class="info-row"><span>Crop residue</span><span class="info-val">Agricultural</span></div>
            <div class="info-row"><span>Poultry litter</span><span class="info-val">High methane</span></div>
            <div class="info-row"><span>Sewage sludge</span><span class="info-val">Municipal</span></div>
            <div class="info-row"><span>Press mud (sugar)</span><span class="info-val">Industrial</span></div>
          </div>
          <div class="info-card">
            <h4>Plant Sizes</h4>
            <div class="info-row"><span>Household (1–3 m³)</span><span class="info-val">Family cooking</span></div>
            <div class="info-row"><span>Community (4–10 m³)</span><span class="info-val">10–25 families</span></div>
            <div class="info-row"><span>Commercial (25–100 m³)</span><span class="info-val">Dairy/farm</span></div>
            <div class="info-row"><span>Industrial (100+ m³)</span><span class="info-val">Power generation</span></div>
          </div>
        </div>
      </div>
    </div>

    <div id="biogas-calculator" class="tab-content">
      <div class="calc-card">
        <h4>🐄 Biogas Plant Calculator</h4>
        <div class="calc-row">
          <div class="calc-label">Number of Cattle<span id="b-cattle-val">4 cattle</span></div>
          <input type="range" min="1" max="50" step="1" value="4" id="b-cattle" oninput="calcBiogas()">
        </div>
        <div class="calc-row">
          <div class="calc-label">Kitchen Waste per day (kg)<span id="b-waste-val">2 kg/day</span></div>
          <input type="range" min="0" max="20" step="1" value="2" id="b-waste" oninput="calcBiogas()">
        </div>
        <div class="calc-row">
          <div class="calc-label">LPG cylinder cost (₹)<span id="b-lpg-val">₹850</span></div>
          <input type="range" min="600" max="1500" step="50" value="850" id="b-lpg" oninput="calcBiogas()">
        </div>
        <div class="calc-result" style="background:#f2faf4;border-color:#b8dfc9">
          <div class="calc-result-grid">
            <div class="calc-metric"><div class="calc-metric-val" id="br-size">2 m³</div><div class="calc-metric-label">Plant Size Needed</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="br-gas">3.0 m³/day</div><div class="calc-metric-label">Daily Gas Output</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="br-cost">₹35K</div><div class="calc-metric-label">Plant Cost</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="br-subsidy">₹17.5K</div><div class="calc-metric-label">Govt Subsidy (50%)</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="br-lpg-saved">2.1 cyl/mo</div><div class="calc-metric-label">LPG Saved/Month</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="br-savings">₹21,420/yr</div><div class="calc-metric-label">Annual Savings</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="br-fertilizer">₹18,000/yr</div><div class="calc-metric-label">Fertilizer Bonus</div></div>
            <div class="calc-metric"><div class="calc-metric-val" id="br-payback">0.9 Yrs</div><div class="calc-metric-label">Payback Period</div></div>
          </div>
        </div>
        <p style="font-size:0.75rem;color:var(--muted);margin-top:12px">* Assumes 1.8m³ gas per cattle/day from dung + waste contribution. Fertilizer valued at ₹3/kg slurry.</p>
      </div>
    </div>

    <div id="biogas-process" class="tab-content">
      <div style="background:var(--white);border:1px solid var(--border);border-radius:var(--r);padding:24px">
        <h4 style="margin-bottom:20px">Biogas Production Process</h4>
        <div style="display:flex;flex-direction:column;gap:12px">
          <div style="display:flex;align-items:flex-start;gap:16px;padding:16px;background:var(--bg);border-radius:8px">
            <div style="width:36px;height:36px;background:#e8f5ef;border-radius:50%;display:flex;align-items:center;justify-content:center;font-weight:700;color:var(--green);flex-shrink:0">1</div>
            <div><strong style="font-size:0.9rem">Feedstock Input</strong><p style="font-size:0.83rem;color:var(--muted);margin-top:4px">Organic waste (cow dung, food scraps, crop waste) mixed with equal amount of water is fed into the digester daily.</p></div>
          </div>
          <div style="display:flex;align-items:flex-start;gap:16px;padding:16px;background:var(--bg);border-radius:8px">
            <div style="width:36px;height:36px;background:#e8f5ef;border-radius:50%;display:flex;align-items:center;justify-content:center;font-weight:700;color:var(--green);flex-shrink:0">2</div>
            <div><strong style="font-size:0.9rem">Anaerobic Digestion</strong><p style="font-size:0.83rem;color:var(--muted);margin-top:4px">Bacteria break down organic matter in the sealed digester without oxygen over 20–40 days, producing biogas (CH₄ + CO₂).</p></div>
          </div>
          <div style="display:flex;align-items:flex-start;gap:16px;padding:16px;background:var(--bg);border-radius:8px">
            <div style="width:36px;height:36px;background:#e8f5ef;border-radius:50%;display:flex;align-items:center;justify-content:center;font-weight:700;color:var(--green);flex-shrink:0">3</div>
            <div><strong style="font-size:0.9rem">Gas Collection &amp; Use</strong><p style="font-size:0.83rem;color:var(--muted);margin-top:4px">Biogas rises to the gas holder. Piped directly to kitchen stove for cooking, or to generator for electricity. 1 m³ ≈ 0.5L kerosene equivalent.</p></div>
          </div>
          <div style="display:flex;align-items:flex-start;gap:16px;padding:16px;background:var(--bg);border-radius:8px">
            <div style="width:36px;height:36px;background:#e8f5ef;border-radius:50%;display:flex;align-items:center;justify-content:center;font-weight:700;color:var(--green);flex-shrink:0">4</div>
            <div><strong style="font-size:0.9rem">Biofertilizer Output</strong><p style="font-size:0.83rem;color:var(--muted);margin-top:4px">Digested slurry (effluent) is a rich organic fertilizer containing nitrogen, phosphorus, and potassium. Can be used directly on fields or dried.</p></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════ SUBSIDIES PAGE ═══════════════════════════════ -->
<div id="page-subsidies" class="page">
  <div class="hero" style="padding:48px 2rem 52px">
    <div class="hero-badge">Government Schemes</div>
    <h1 style="font-size:2.2rem">Subsidies &amp; Financial <span>Support</span></h1>
    <p>Central and state government schemes to make renewable energy affordable for every Indian household and business.</p>
  </div>
  <div class="section" style="padding-top:44px">
    <div class="section-title">Central Government Schemes</div>
    <div class="section-sub">Direct benefit programs from Ministry of New and Renewable Energy (MNRE)</div>
    <div class="subsidy-grid">
      <div class="subsidy-card central">
        <span class="subsidy-badge badge-central">Central — MNRE</span>
        <h3>PM Surya Ghar Muft Bijli Yojana</h3>
        <p>1 crore households to get free rooftop solar. Up to 300 units/month free electricity. Subsidy of ₹30,000–78,000 per household.</p>
        <div class="subsidy-benefit">💰 ₹78,000 max subsidy for 3 kW systems</div>
        <button class="apply-btn">Apply via pmsurya.gov.in →</button>
      </div>
      <div class="subsidy-card central">
        <span class="subsidy-badge badge-central">Central — MNRE</span>
        <h3>PM KUSUM Yojana</h3>
        <p>Solar pumps for 35 lakh farmers. 60% subsidy (30% central + 30% state) on solar pumping systems. Farmers can also sell surplus power to grid.</p>
        <div class="subsidy-benefit">💰 60% subsidy on solar pumps (2–7.5 HP)</div>
        <button class="apply-btn">Apply via mnre.gov.in →</button>
      </div>
      <div class="subsidy-card central">
        <span class="subsidy-badge badge-central">Central — MNRE</span>
        <h3>National Biogas Programme (NBP)</h3>
        <p>Subsidy for family-type biogas plants. ₹7,000–35,000 central subsidy depending on plant size and category. Special assistance for SC/ST families.</p>
        <div class="subsidy-benefit">💰 Up to ₹35,000 per biogas plant</div>
        <button class="apply-btn">Apply via KVIC/MNRE →</button>
      </div>
      <div class="subsidy-card central">
        <span class="subsidy-badge badge-central">Central — MNRE</span>
        <h3>Production Linked Incentive (PLI)</h3>
        <p>₹24,000 crore incentive for domestic solar panel manufacturing. Encourages Made-in-India solar modules and reduces import dependence.</p>
        <div class="subsidy-benefit">💰 ₹24,000 Cr total incentive pool</div>
        <button class="apply-btn">For manufacturers →</button>
      </div>
    </div>
  </div>
  <div class="section" style="padding-top:44px">
    <div class="section-title">State &amp; Financial Support</div>
    <div class="subsidy-grid">
      <div class="subsidy-card state">
        <span class="subsidy-badge badge-state">State Schemes</span>
        <h3>Net Metering Policy</h3>
        <p>Sell excess solar power back to the grid at approved rates. Available across all states. Install bidirectional meter and get monthly credit on electricity bill.</p>
        <div class="subsidy-benefit">💰 Earn ₹2–6/unit on surplus power sold</div>
        <button class="apply-btn">Contact local DISCOM →</button>
      </div>
      <div class="subsidy-card state">
        <span class="subsidy-badge badge-state">Tax Benefit</span>
        <h3>Accelerated Depreciation (AD)</h3>
        <p>40% accelerated depreciation in Year 1 for businesses installing renewable energy. Significant tax benefit for MSMEs and industries going solar.</p>
        <div class="subsidy-benefit">💰 40% depreciation in first year</div>
        <button class="apply-btn">Consult CA for details →</button>
      </div>
      <div class="subsidy-card state">
        <span class="subsidy-badge badge-state">Financing</span>
        <h3>Solar Loan (Banks)</h3>
        <p>SBI, PNB, and other banks offer low-interest solar loans at 7–9% per annum. Many banks provide collateral-free loans up to ₹10 lakh for rooftop solar.</p>
        <div class="subsidy-benefit">💰 7–9% interest, collateral-free up to ₹10L</div>
        <button class="apply-btn">Apply at nearest bank →</button>
      </div>
      <div class="subsidy-card intl">
        <span class="subsidy-badge badge-intl">International</span>
        <h3>ISA &amp; Green Climate Fund</h3>
        <p>India chairs International Solar Alliance. Access to Green Climate Fund grants for large renewable projects. Special programs for developing nations.</p>
        <div class="subsidy-benefit">💰 Grants &amp; concessional loans available</div>
        <button class="apply-btn">isolaralliance.org →</button>
      </div>
    </div>
  </div>
  <div class="section" style="padding-top:44px;padding-bottom:20px">
    <div class="section-title">Quick Eligibility Check</div>
    <div style="background:var(--white);border:1px solid var(--border);border-radius:var(--r);padding:28px;max-width:600px">
      <p style="font-size:0.9rem;margin-bottom:18px;color:var(--muted)">Select your profile to see relevant schemes:</p>
      <div style="display:flex;flex-wrap:wrap;gap:10px;margin-bottom:20px">
        <button class="apply-btn" style="background:var(--green-light);border-color:var(--green-mid);color:var(--green)" onclick="showEligibility('farmer')">🌾 Farmer</button>
        <button class="apply-btn" onclick="showEligibility('homeowner')">🏠 Homeowner</button>
        <button class="apply-btn" onclick="showEligibility('business')">🏭 Business</button>
        <button class="apply-btn" onclick="showEligibility('rural')">🏡 Rural Household</button>
      </div>
      <div id="eligibility-result" style="background:var(--green-light);border:1px solid #b8dfc9;border-radius:8px;padding:16px;font-size:0.85rem;display:none;line-height:1.8">
        <div id="eligibility-text"></div>
      </div>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════ STORIES PAGE ═══════════════════════════════ -->
<div id="page-stories" class="page">
  <div class="hero" style="padding:48px 2rem 52px">
    <div class="hero-badge">Real Impact</div>
    <h1 style="font-size:2.2rem">Success Stories from <span>Across India</span></h1>
    <p>Real communities and families transformed by renewable energy — from remote villages to urban rooftops.</p>
  </div>
  <div class="section" style="padding-top:44px">
    <div class="stories-grid">
      <div class="story-card">
        <div class="story-header" style="background:linear-gradient(135deg,#fff4e0,#f5d78e)">☀️🏡</div>
        <div class="story-body">
          <div class="story-location">📍 Dhundhlod, Rajasthan</div>
          <h3>Village Goes 100% Solar — Zero Power Bills for 400 Families</h3>
          <p>Dhundhlod installed 250 kW community solar plant under PM KUSUM scheme. Every household now has uninterrupted electricity at ₹1.5/unit vs earlier ₹8/unit.</p>
          <div class="story-impacts">
            <span class="impact-pill" style="background:#fff4e0;color:#c87300">₹60L/yr saved</span>
            <span class="impact-pill" style="background:#e8f5ef;color:#1a6b3e">400 families</span>
            <span class="impact-pill" style="background:#e3f0ff;color:#1565c0">300 kW system</span>
          </div>
        </div>
      </div>
      <div class="story-card">
        <div class="story-header" style="background:linear-gradient(135deg,#e8f5ef,#b8dfc9)">🌿🐄</div>
        <div class="story-body">
          <div class="story-location">📍 Pune District, Maharashtra</div>
          <h3>Dairy Farmer Earns ₹2L Extra Per Year from Biogas Slurry</h3>
          <p>Ramesh Patil (50 cattle) built 20m³ biogas plant with MNRE subsidy. Eliminated LPG + produces organic fertilizer sold to neighboring farms at ₹3,000/ton.</p>
          <div class="story-impacts">
            <span class="impact-pill" style="background:#e8f5ef;color:#1a6b3e">₹2L extra income</span>
            <span class="impact-pill" style="background:#fff4e0;color:#c87300">LPG-free</span>
            <span class="impact-pill" style="background:#e3f0ff;color:#1565c0">50 MT fertilizer</span>
          </div>
        </div>
      </div>
      <div class="story-card">
        <div class="story-header" style="background:linear-gradient(135deg,#e3f0ff,#b5d4f4)">💨🌊</div>
        <div class="story-body">
          <div class="story-location">📍 Muppandal, Tamil Nadu</div>
          <h3>Wind Cooperative Powers 10,000 Homes, Creates 200 Local Jobs</h3>
          <p>Muppandal Wind Farm (Asia's oldest) has 3,500+ turbines. Local youth trained as turbine technicians. Community earns lease income of ₹15,000/turbine/year.</p>
          <div class="story-impacts">
            <span class="impact-pill" style="background:#e3f0ff;color:#1565c0">1,500 MW capacity</span>
            <span class="impact-pill" style="background:#e8f5ef;color:#1a6b3e">200 local jobs</span>
            <span class="impact-pill" style="background:#fff4e0;color:#c87300">₹5Cr lease/yr</span>
          </div>
        </div>
      </div>
      <div class="story-card">
        <div class="story-header" style="background:linear-gradient(135deg,#f2faf4,#9FE1CB)">🏫☀️</div>
        <div class="story-body">
          <div class="story-location">📍 Gandhinagar, Gujarat</div>
          <h3>School's Rooftop Solar Funds Mid-Day Meals for 5 Years</h3>
          <p>40 kW solar on government school roof generates ₹2.8L/year via net metering. Principal redirected bill savings to nutrition, library, and computer lab upgrades.</p>
          <div class="story-impacts">
            <span class="impact-pill" style="background:#e8f5ef;color:#1a6b3e">₹14L in 5 years</span>
            <span class="impact-pill" style="background:#fff4e0;color:#c87300">600 students</span>
            <span class="impact-pill" style="background:#e3f0ff;color:#1565c0">40 kW system</span>
          </div>
        </div>
      </div>
      <div class="story-card">
        <div class="story-header" style="background:linear-gradient(135deg,#faeeda,#EF9F27,#e8f5ef)">🌾⚡</div>
        <div class="story-body">
          <div class="story-location">📍 Amravati, Andhra Pradesh</div>
          <h3>Solar Irrigation Pumps Save Farmers ₹45,000/Season</h3>
          <p>1,200 farmers in Amravati district replaced diesel pumps with solar under PM KUSUM. Average saving: ₹45,000/season. Groundwater use also monitored via IoT sensors.</p>
          <div class="story-impacts">
            <span class="impact-pill" style="background:#fff4e0;color:#c87300">₹5.4 Cr total saved</span>
            <span class="impact-pill" style="background:#e8f5ef;color:#1a6b3e">1,200 farmers</span>
            <span class="impact-pill" style="background:#e3f0ff;color:#1565c0">Zero diesel</span>
          </div>
        </div>
      </div>
      <div class="story-card">
        <div class="story-header" style="background:linear-gradient(135deg,#e8f5ef,#e3f0ff)">🏙️🌿</div>
        <div class="story-body">
          <div class="story-location">📍 Bangalore, Karnataka</div>
          <h3>Apartment Complex Achieves Net-Zero Energy with Solar + Biogas</h3>
          <p>200-flat society installed 150 kW solar + kitchen waste biogas plant. Monthly maintenance goes from ₹8,000 to ₹800. Surplus solar sold back earning ₹1.2L/month.</p>
          <div class="story-impacts">
            <span class="impact-pill" style="background:#e8f5ef;color:#1a6b3e">Net-zero</span>
            <span class="impact-pill" style="background:#fff4e0;color:#c87300">₹14.4L/yr income</span>
            <span class="impact-pill" style="background:#e3f0ff;color:#1565c0">200 families</span>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div class="section" style="margin-top:44px;padding-bottom:20px">
    <div class="section-title">Impact at a Glance</div>
    <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:16px">
      <div style="background:var(--white);border:1px solid var(--border);border-radius:var(--r);padding:20px;text-align:center">
        <div style="font-family:'Syne',sans-serif;font-weight:800;font-size:1.8rem;color:var(--green)">5 Cr+</div>
        <div style="font-size:0.75rem;color:var(--muted);text-transform:uppercase;letter-spacing:0.4px;margin-top:4px">Biogas Households</div>
      </div>
      <div style="background:var(--white);border:1px solid var(--border);border-radius:var(--r);padding:20px;text-align:center">
        <div style="font-family:'Syne',sans-serif;font-weight:800;font-size:1.8rem;color:#1565c0">35L</div>
        <div style="font-size:0.75rem;color:var(--muted);text-transform:uppercase;letter-spacing:0.4px;margin-top:4px">Solar Pump Farmers</div>
      </div>
      <div style="background:var(--white);border:1px solid var(--border);border-radius:var(--r);padding:20px;text-align:center">
        <div style="font-family:'Syne',sans-serif;font-weight:800;font-size:1.8rem;color:#c87300">1 Cr</div>
        <div style="font-size:0.75rem;color:var(--muted);text-transform:uppercase;letter-spacing:0.4px;margin-top:4px">PM Surya Homes Target</div>
      </div>
      <div style="background:var(--white);border:1px solid var(--border);border-radius:var(--r);padding:20px;text-align:center">
        <div style="font-family:'Syne',sans-serif;font-weight:800;font-size:1.8rem;color:var(--green)">720 MT</div>
        <div style="font-size:0.75rem;color:var(--muted);text-transform:uppercase;letter-spacing:0.4px;margin-top:4px">CO₂ Saved (2023)</div>
      </div>
    </div>
  </div>
</div>

<footer>
  <div class="logo">⚡ GreenPulse</div>
  <p>India's Renewable Energy Awareness Portal | Data sources: MNRE, IRENA, CEA 2024</p>
  <p style="margin-top:6px;font-size:0.75rem">For educational purposes. Consult certified installers and visit mnre.gov.in for official schemes.</p>
</footer>

<script>
function showPage(id){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.nav-btn').forEach(b=>b.classList.remove('active'));
  document.getElementById('page-'+id).classList.add('active');
  document.querySelectorAll('.nav-btn').forEach(b=>{
    if(b.getAttribute('onclick')&&b.getAttribute(
