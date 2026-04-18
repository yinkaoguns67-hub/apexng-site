<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="APEX-NG Partner Tiers — Compare Tier 1, Tier 2, and Tier 3. Interactive profit calculator included.">
<title>Partner Tiers & Pricing | APEX-NG</title>
<link rel="stylesheet" href="styles.css">
<style>
.compare-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px,1fr)); gap: 18px; margin-bottom: 32px; }
.cmp { background: white; border: 1px solid var(--gray-200); border-radius: var(--radius-md); overflow: hidden; }
.cmp.featured { border: 2.5px solid var(--blue-mid); }
.cmp-head { padding: 20px; }
.cmp-head.t1 { background: var(--amber-light); }
.cmp-head.t2 { background: var(--blue-dark); }
.cmp-head.t3 { background: var(--teal-light); }
.cmp-body { padding: 20px; }
.cmp-price { font-size: 32px; font-weight: 700; color: var(--blue-mid); margin: 12px 0 4px; }
.cmp-row { display: flex; justify-content: space-between; padding: 7px 0; border-bottom: 1px solid var(--gray-100); font-size: 13px; gap: 8px; }
.cmp-row:last-of-type { border-bottom: none; }
.cmp-lbl { color: var(--gray-400); }
.cmp-val { font-weight: 600; color: var(--gray-800); text-align: right; }
.cmp-val.hi { color: var(--blue-mid); }
.cmp-val.teal { color: var(--teal-mid); }
.calc-wrap { background: white; border: 1px solid var(--gray-200); border-radius: var(--radius-md); padding: 28px; margin-bottom: 32px; }
.calc-title { font-size: 18px; font-weight: 700; margin-bottom: 4px; }
.calc-sub { font-size: 13px; color: var(--gray-400); margin-bottom: 24px; }
.tier-tabs { display: flex; gap: 8px; margin-bottom: 24px; flex-wrap: wrap; }
.ttab { padding: 8px 18px; border-radius: 20px; border: 1px solid var(--gray-200); font-size: 13px; cursor: pointer; background: white; color: var(--gray-600); transition: all 0.15s; }
.ttab.active { background: var(--blue-mid); color: white; border-color: var(--blue-mid); }
.slider-row { display: flex; align-items: center; gap: 14px; margin-bottom: 18px; flex-wrap: wrap; }
.slider-lbl { font-size: 13px; color: var(--gray-600); min-width: 180px; }
.slider-val { font-size: 14px; font-weight: 600; min-width: 80px; text-align: right; }
input[type="range"] { flex: 1; min-width: 160px; accent-color: var(--blue-mid); }
.results-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(130px,1fr)); gap: 12px; padding-top: 20px; border-top: 1px solid var(--gray-100); }
.res-card { background: var(--gray-100); border-radius: var(--radius-sm); padding: 14px; }
.res-lbl { font-size: 11px; color: var(--gray-400); margin-bottom: 5px; }
.res-val { font-size: 20px; font-weight: 700; }
.res-val.blue { color: var(--blue-mid); }
.res-val.green { color: var(--green-mid); }
.feat-table { width: 100%; border-collapse: collapse; font-size: 13px; }
.feat-table th { text-align: left; padding: 10px 14px; font-size: 11px; font-weight: 600; text-transform: uppercase; letter-spacing: 0.05em; color: var(--gray-400); background: var(--gray-100); border-bottom: 1px solid var(--gray-200); }
.feat-table td { padding: 10px 14px; border-bottom: 1px solid var(--gray-100); color: var(--gray-800); }
.feat-table tr:last-child td { border-bottom: none; }
.feat-table td.center { text-align: center; }
.tick { color: var(--green-mid); font-weight: 700; }
.cross { color: #ccc; }
</style>
</head>
<body>

<nav class="nav">
  <div class="nav-inner">
    <a href="index.html" class="nav-logo">APEX<span>-NG</span></a>
    <ul class="nav-links">
      <li><a href="pricing.html" class="active">Partner tiers</a></li>
      <li><a href="services.html">Services</a></li>
      <li><a href="signals.html">Signals</a></li>
      <li><a href="faq.html">FAQ</a></li>
      <li><a href="about.html">About</a></li>
    </ul>
    <a href="apply.html" class="nav-cta">Apply now</a>
    <button class="nav-mobile-btn" onclick="toggleMenu()"><span></span><span></span><span></span></button>
  </div>
</nav>
<div class="mobile-menu" id="mobileMenu">
  <a href="pricing.html">Partner tiers</a><a href="services.html">Services</a>
  <a href="signals.html">Signals</a><a href="faq.html">FAQ</a>
  <a href="about.html">About</a><a href="apply.html" style="color:var(--blue-mid);font-weight:600">Apply now →</a>
</div>

<section class="hero" style="padding:56px 24px">
  <div class="container">
    <div class="hero-badge">Three paths · One platform · No exam</div>
    <h1>Choose your<br><em>partner path</em></h1>
    <p>All tiers include full training, mentorship, and platform access for a one-time registration fee. No monthly fees. No exams.</p>
  </div>
</section>

<section class="section" style="background:white">
  <div class="container">
    <div class="section-label">Compare tiers</div>
    <div class="section-title">Three ways to partner with APEX-NG</div>
    <br>
    <div class="compare-grid">
      <div class="cmp">
        <div class="cmp-head t1"><span class="badge badge-amber">Tier 1 — Starter partner</span></div>
        <div class="cmp-body">
          <div style="font-size:16px;font-weight:700;color:var(--gray-800)">We fund you</div>
          <div class="cmp-price">$5,000</div>
          <div style="font-size:12px;color:var(--gray-400);margin-bottom:16px">Registration fee</div>
          <div class="cmp-row"><span class="cmp-lbl">Funded account</span><span class="cmp-val hi">$2,000 by APEX-NG</span></div>
          <div class="cmp-row"><span class="cmp-lbl">Your capital</span><span class="cmp-val">None</span></div>
          <div class="cmp-row"><span class="cmp-lbl">Profit split</span><span class="cmp-val hi">60% to you</span></div>
          <div class="cmp-row"><span class="cmp-lbl">Training</span><span class="cmp-val">Included · no exam</span></div>
          <div class="cmp-row"><span class="cmp-lbl">Capital growth</span><span class="cmp-val">Tier upgrade available</span></div>
          <a href="apply.html?tier=1" class="btn btn-outline-blue btn-full mt-3">Apply for Tier 1 →</a>
        </div>
      </div>
      <div class="cmp featured">
        <div class="cmp-head t2"><span class="badge badge-dark">Tier 2 — Most popular</span></div>
        <div class="cmp-body">
          <div style="font-size:16px;font-weight:700;color:var(--gray-800)">Full partner</div>
          <div class="cmp-price">$1,500</div>
          <div style="font-size:12px;color:var(--gray-400);margin-bottom:16px">Registration fee</div>
          <div class="cmp-row"><span class="cmp-lbl">Funded account</span><span class="cmp-val">Your own (min $1,000)</span></div>
          <div class="cmp-row"><span class="cmp-lbl">Your capital</span><span class="cmp-val">Min $1,000</span></div>
          <div class="cmp-row"><span class="cmp-lbl">Profit split</span><span class="cmp-val hi">70% to you</span></div>
          <div class="cmp-row"><span class="cmp-lbl">Training</span><span class="cmp-val">Included · no exam</span></div>
          <div class="cmp-row"><span class="cmp-lbl">Capital growth</span><span class="cmp-val">Add capital anytime</span></div>
          <a href="apply.html?tier=2" class="btn btn-primary btn-full mt-3">Apply for Tier 2 →</a>
        </div>
      </div>
      <div class="cmp">
        <div class="cmp-head t3"><span class="badge badge-teal">Tier 3 — Training track</span></div>
        <div class="cmp-body">
          <div style="font-size:16px;font-weight:700;color:var(--gray-800)">Learn & trade</div>
          <div class="cmp-price">$1,500</div>
          <div style="font-size:12px;color:var(--gray-400);margin-bottom:16px">Registration fee</div>
          <div class="cmp-row"><span class="cmp-lbl">Funded account</span><span class="cmp-val teal">Tool ($25k cap)</span></div>
          <div class="cmp-row"><span class="cmp-lbl">Your capital</span><span class="cmp-val teal">None required</span></div>
          <div class="cmp-row"><span class="cmp-lbl">Profit split</span><span class="cmp-val">Agreed at graduation</span></div>
          <div class="cmp-row"><span class="cmp-lbl">Training</span><span class="cmp-val">Included · no exam</span></div>
          <div class="cmp-row"><span class="cmp-lbl">Capital growth</span><span class="cmp-val">Graduate to Tier 1/2</span></div>
          <a href="apply.html?tier=3" class="btn btn-outline-teal btn-full mt-3">Apply for Tier 3 →</a>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="section" style="background:#fafafa">
  <div class="container">
    <div class="section-label">Profit share calculator</div>
    <div class="section-title">Estimate your earnings</div>
    <br>
    <div class="calc-wrap">
      <div class="calc-title">Monthly profit calculator</div>
      <div class="calc-sub">Drag the sliders to estimate your monthly and annual earnings. Tier 3 terms are agreed individually at graduation.</div>
      <div class="tier-tabs">
        <button class="ttab" id="tb1" onclick="setTier(1,this)">Tier 1 (60%)</button>
        <button class="ttab active" id="tb2" onclick="setTier(2,this)">Tier 2 (70%)</button>
        <button class="ttab" id="tb3" onclick="setTier(3,this)">Tier 3</button>
      </div>
      <div class="slider-row">
        <span class="slider-lbl">Account size</span>
        <input type="range" min="1000" max="100000" step="1000" value="10000" id="accSlider" oninput="calcPL()">
        <span class="slider-val" id="accVal">$10,000</span>
      </div>
      <div class="slider-row">
        <span class="slider-lbl">Monthly return (%)</span>
        <input type="range" min="1" max="20" step="1" value="8" id="retSlider" oninput="calcPL()">
        <span class="slider-val" id="retVal">8%</span>
      </div>
      <div class="results-grid">
        <div class="res-card"><div class="res-lbl">Gross monthly P&L</div><div class="res-val" id="r-gross">$800</div></div>
        <div class="res-card"><div class="res-lbl">Your share</div><div class="res-val blue" id="r-share">$560</div></div>
        <div class="res-card"><div class="res-lbl">Annual estimate</div><div class="res-val blue" id="r-annual">$6,720</div></div>
        <div class="res-card"><div class="res-lbl">Breakeven (months)</div><div class="res-val green" id="r-be">3 mo</div></div>
      </div>
      <p style="font-size:11px;color:var(--gray-400);margin-top:14px">Estimates only. Not a guarantee. Trading involves risk. Tier 3 split agreed individually.</p>
    </div>

    <div class="section-title mb-3">What's included in every tier</div>
    <div style="overflow-x:auto">
    <table class="feat-table">
      <thead><tr><th style="min-width:200px">Feature</th><th class="center">Tier 1</th><th class="center">Tier 2</th><th class="center">Tier 3</th></tr></thead>
      <tbody>
        <tr><td>Structured training programme</td><td class="center tick">✓</td><td class="center tick">✓</td><td class="center tick">✓</td></tr>
        <tr><td>No exam after training</td><td class="center tick">✓</td><td class="center tick">✓</td><td class="center tick">✓</td></tr>
        <tr><td>Platform & market data access</td><td class="center tick">✓</td><td class="center tick">✓</td><td class="center tick">✓</td></tr>
        <tr><td>Mentorship & support</td><td class="center tick">✓</td><td class="center tick">✓</td><td class="center tick">✓</td></tr>
        <tr><td>All 9 asset classes</td><td class="center tick">✓</td><td class="center tick">✓</td><td class="center tick">✓</td></tr>
        <tr><td>APEX-NG funded account</td><td class="center" style="color:var(--blue-mid);font-weight:600">$2,000</td><td class="center cross">—</td><td class="center" style="color:var(--teal-mid);font-weight:600">Tool ($25k)</td></tr>
        <tr><td>Monthly profit payout</td><td class="center tick">✓</td><td class="center tick">✓</td><td class="center" style="color:var(--gray-400)">At graduation</td></tr>
        <tr><td>Pathway to higher tiers</td><td class="center tick">✓</td><td class="center tick">✓</td><td class="center tick">✓ → Tier 1/2</td></tr>
        <tr><td>Partner agreement</td><td class="center tick">✓</td><td class="center tick">✓</td><td class="center tick">✓</td></tr>
      </tbody>
    </table>
    </div>
  </div>
</section>

<section class="cta-section">
  <div class="container text-center">
    <h2>Ready to choose your tier?</h2>
    <p>Apply in 5 minutes. Our team reviews within 48 hours. No commitment until you pay.</p>
    <div class="hero-btns" style="margin-top:0">
      <a href="apply.html" class="btn-white">Apply now →</a>
      <a href="faq.html" class="btn-ghost">Read FAQ first</a>
    </div>
  </div>
</section>

<footer class="footer">
  <div class="footer-inner">
    <div class="footer-top">
      <div><div class="footer-logo">APEX<span>-NG</span></div><div class="footer-tagline">Proprietary trading firm. Trade global markets from home.</div></div>
      <div class="footer-col"><h4>Partnership</h4><a href="pricing.html">Partner tiers</a><a href="apply.html">Apply now</a><a href="faq.html">FAQ</a></div>
      <div class="footer-col"><h4>Services</h4><a href="services.html">Prop firm ownership</a><a href="signals.html">Signal services</a></div>
      <div class="footer-col"><h4>Company</h4><a href="about.html">About</a><a href="contact.html">Contact</a><a href="terms.html">Terms</a></div>
    </div>
    <div class="footer-disclaimer">Risk disclosure: Trading involves significant risk. Past performance is not indicative of future results. Estimates shown are illustrative only. APEX-NG trades its own proprietary capital only.</div>
    <div class="footer-bottom"><span>© 2026 APEX-NG. All rights reserved.</span><span>team@apex-ng.com</span></div>
  </div>
</footer>

<script>
var activeTier=2;
var splits={1:0.6,2:0.7,3:0};
var fees={1:5000,2:1500,3:1500};
function setTier(t,btn){
  activeTier=t;
  document.querySelectorAll('.ttab').forEach(function(b){b.classList.remove('active')});
  btn.classList.add('active');
  calcPL();
}
function calcPL(){
  var acc=parseInt(document.getElementById('accSlider').value);
  var ret=parseInt(document.getElementById('retSlider').value);
  document.getElementById('accVal').textContent='$'+acc.toLocaleString();
  document.getElementById('retVal').textContent=ret+'%';
  var gross=Math.round(acc*(ret/100));
  var share=activeTier===3?0:Math.round(gross*splits[activeTier]);
  var annual=share*12;
  var be=share>0?Math.ceil(fees[activeTier]/share):0;
  document.getElementById('r-gross').textContent='$'+gross.toLocaleString();
  document.getElementById('r-share').textContent=activeTier===3?'TBD':'$'+share.toLocaleString();
  document.getElementById('r-annual').textContent=activeTier===3?'TBD':'$'+annual.toLocaleString();
  document.getElementById('r-be').textContent=activeTier===3?'TBD':(be===0?'N/A':be+' mo');
}
function toggleMenu(){document.getElementById('mobileMenu').classList.toggle('open');}
</script>
</body>
</html>
