<!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>LED CODE — Professional Website Development</title>
  <meta name="description" content="LED CODE — Professional web development services. Clean, modern, responsive websites without images." />
  <style>
    :root{
      --bg:#0f1724; /* deep slate */
      --card:#0b1220;
      --muted:#98a2b3;
      --accent:#7ce7c8;
      --glass: rgba(255,255,255,0.03);
      --radius:14px;
      --max-width:1100px;
      --gap:20px;
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      color-scheme: dark;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      background:linear-gradient(180deg,var(--bg),#08101a 60%);
      color:#e6eef6;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.45;
      padding:40px 16px;
      display:flex;
      justify-content:center;
      align-items:flex-start;
      font-size:16px;
    }
    .wrap{
      width:100%;
      max-width:var(--max-width);
      margin:0 auto;
      display:grid;
      grid-template-columns: 1fr 340px;
      gap:var(--gap);
      align-items:start;
    }
    header{
      grid-column:1/-1;
      display:flex;
      justify-content:space-between;
      align-items:center;
      gap:12px;\      margin-bottom:8px;
    }
    .brand{
      display:flex;flex-direction:column;gap:4px;
    }
    .brand h1{
      margin:0;font-size:20px;letter-spacing:0.6px;
    }
    .brand p{margin:0;color:var(--muted);font-size:13px}
    nav{display:flex;gap:12px;align-items:center}
    a.btn{
      padding:9px 14px;border-radius:10px;background:linear-gradient(90deg, rgba(255,255,255,0.03), rgba(255,255,255,0.01));
      text-decoration:none;color:var(--accent);border:1px solid rgba(124,231,200,0.12);font-weight:600;font-size:13px
    }
    main{
      background:linear-gradient(180deg,var(--card), rgba(11,18,32,0.8));
      border-radius:var(--radius);
      padding:28px;
      box-shadow:0 8px 30px rgba(2,6,23,0.6);
    }
    .eyebrow{color:var(--muted);font-size:13px;margin-bottom:10px}
    h2{margin:0 0 8px 0;font-size:26px}
    p.lead{color:var(--muted);margin-top:0}
    .features{
      display:grid;grid-template-columns:repeat(2,1fr);gap:14px;margin-top:18px
    }
    .feature{
      background:var(--glass);padding:12px;border-radius:12px;border:1px solid rgba(255,255,255,0.03)
    }
    .feature h3{margin:0;font-size:15px}
    .cta-row{display:flex;gap:12px;margin-top:18px}
    .primary{
      background:linear-gradient(90deg,var(--accent),#5adfb1);color:#03211b;padding:12px 16px;border-radius:12px;text-decoration:none;font-weight:700
    }
    .ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);padding:10px 12px;border-radius:12px;color:var(--muted);text-decoration:none}/* Sidebar */
aside{
  position:sticky;top:40px;align-self:start;background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:18px;border-radius:12px;border:1px solid rgba(255,255,255,0.02)
}
.contact-card{display:flex;flex-direction:column;gap:8px}
.contact-item{font-size:14px;color:var(--muted)}
.contact-item strong{display:block;color:#e6eef6;font-size:15px}
.small{font-size:13px;color:var(--muted)}
.map-link{display:inline-block;margin-top:8px;text-decoration:none;padding:8px 10px;border-radius:10px;border:1px solid rgba(255,255,255,0.03);font-size:13px}

/* Portfolio / details */
section.portfolio{margin-top:18px}
.grid-list{display:grid;gap:12px}
.project{background:transparent;border-radius:12px;padding:12px;border:1px solid rgba(255,255,255,0.03)}
.project h4{margin:0 0 4px 0}
footer{grid-column:1/-1;margin-top:18px;color:var(--muted);font-size:13px;padding:12px}

/* Responsive */
@media (max-width:980px){
  .wrap{grid-template-columns:1fr;}
  aside{position:relative;top:auto}
}

/* small utilities */
.muted{color:var(--muted)}
.meta{font-size:13px;color:var(--muted)}
.tag{display:inline-block;padding:6px 8px;border-radius:8px;background:rgba(255,255,255,0.02);font-size:13px}

/* form */
form{display:grid;gap:8px}
input,textarea{width:100%;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit;font-size:14px}
button{padding:10px 12px;border-radius:10px;border:0;background:var(--accent);color:#03211b;font-weight:700}

  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="brand">
        <h1>LED CODE</h1>
        <p>Professional Website Development — clean, fast, accessible</p>
      </div>
      <nav>
        <a class="btn" href="#services">Services</a>
        <a class="btn" href="#portfolio">Work</a>
        <a class="btn" href="#contact">Contact</a>
      </nav>
    </header><main>
  <div class="eyebrow">Full‑stack web development • Responsive • SEO • Performance</div>
  <h2>We build clean, fast, and accessible websites.</h2>
  <p class="lead">LED CODE provides professional website development for small businesses, creators, and agencies. We focus on performance, clear UX and code you can maintain — no images required.</p>

  <div class="features" id="services">
    <div class="feature">
      <h3>Custom Websites</h3>
      <p class="meta">Landing pages, multi-page sites, CMS-driven projects (WordPress, headless CMS).</p>
    </div>
    <div class="feature">
      <h3>Performance & SEO</h3>
      <p class="meta">Optimised delivery, semantic markup, fast load times and search-friendly structure.</p>
    </div>
    <div class="feature">
      <h3>Accessibility</h3>
      <p class="meta">WCAG-conscious development so everyone can use your site.</p>
    </div>
    <div class="feature">
      <h3>Ongoing Support</h3>
      <p class="meta">Maintenance, updates, hosting & monitoring options available.</p>
    </div>
  </div>

  <div class="cta-row">
    <a class="primary" href="#contact" role="button">Request a Quote</a>
    <a class="ghost" href="#portfolio">See past projects</a>
  </div>

  <section class="portfolio" id="portfolio">
    <h3 style="margin-top:18px">Selected Projects</h3>
    <p class="muted">Descriptions only — no images included to keep focus on UX and copy.</p>
    <div class="grid-list">
      <article class="project">
        <h4>Modern Business Site</h4>
        <p class="meta">Corporate brochure site with contact integration, CMS for team & news sections, fast Lighthouse scores.</p>
      </article>
      <article class="project">
        <h4>eCommerce Launch</h4>
        <p class="meta">Headless eCommerce with performant product listing and clean mobile checkout flow.</p>
      </article>
      <article class="project">
        <h4>Portfolio & Booking</h4>
        <p class="meta">Creator portfolio with booking form, calendar integration and analytics funnel setup.</p>
      </article>
    </div>
  </section>

</main>

<aside>
  <div class="contact-card" id="contact">
    <div>
      <div class="small">Contact</div>
      <div class="contact-item"><strong>Mafeto Godwin</strong></div>
    </div>
    <div class="contact-item">
      <span class="small">Address</span>
      <div>931 Lesedi Street<br>Lenyenye</div>
    </div>
    <div class="contact-item">
      <span class="small">Phone</span>
      <div><a href="tel:+27793704925" style="color:var(--accent);text-decoration:none">079 370 4925</a></div>
    </div>
    <div class="contact-item">
      <span class="small">Email</span>
      <div><a href="mailto:mafetogodwin98@gmail.com" style="color:var(--accent);text-decoration:none">mafetogodwin98@gmail.com</a></div>
    </div>
    <div>
      <a class="map-link" href="https://www.google.com/maps/search/Lenyenye+map" target="_blank" rel="noopener">Open Lenyenye on map</a>
    </div>

    <hr style="opacity:0.06;margin:12px 0;border:none;height:1px;background:rgba(255,255,255,0.02)" />

    <div>
      <div class="small">Quick quote</div>
      <form onsubmit="handleQuote(event)">
        <input id="name" placeholder="Your name" required />
        <input id="email" type="email" placeholder="Your email" required />
        <textarea id="message" placeholder="Project summary (1–2 lines)" rows="3" required></textarea>
        <button type="submit">Send via Email</button>
      </form>
    </div>

  </div>
</aside>

<footer>
  <div style="display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap">
    <div>
      <strong>LED CODE</strong>
      <div class="muted">931 Lesedi Street — Lenyenye</div>
    </div>
    <div class="muted">Phone: <a href="tel:+27793704925" style="color:inherit;text-decoration:none">079 370 4925</a> • Email: <a href="mailto:mafetogodwin98@gmail.com" style="color:inherit;text-decoration:none">mafetogodwin98@gmail.com</a></div>
  </div>
</footer>

  </div>  <script>
    function handleQuote(e){
      e.preventDefault();
      const name = document.getElementById('name').value.trim();
      const email = document.getElementById('email').value.trim();
      const message = document.getElementById('message').value.trim();
      const subject = encodeURIComponent('Website quote request — ' + name);
      const body = encodeURIComponent('Name: ' + name + '\nEmail: ' + email + '\n\nMessage:\n' + message);
      // open user's default mail client
      window.location.href = `mailto:mafetogodwin98@gmail.com?subject=${subject}&body=${body}`;
    }
  </script></body>
</html>
