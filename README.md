# HTML-CSS-PROJECTS
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Omega Hash | Threat Defense Platform</title>
  <style>
    :root{
      --bg: #07131f;
      --bg-soft: #0d1d2a;
      --panel: rgba(15, 26, 37, 0.85);
      --panel-2: rgba(20, 35, 48, 0.9);
      --primary: #28d0ff;
      --secondary: #7cf7d1;
      --accent: #8b5cf6;
      --danger: #ff5d73;
      --warning: #ffb14a;
      --text: #eaf7ff;
      --muted: #96a9b8;
      --border: rgba(255,255,255,0.08);
      --shadow: 0 18px 50px rgba(0,0,0,0.35);
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      font-family: Inter, "Segoe UI", sans-serif;
      background:
        radial-gradient(circle at top left, rgba(40,208,255,0.15), transparent 20%),
        radial-gradient(circle at bottom right, rgba(139,92,246,0.12), transparent 20%),
        var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    a { text-decoration: none; color: inherit; }
    img { max-width: 100%; display: block; }

    .container {
      width: min(1200px, calc(100% - 32px));
      margin: 0 auto;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 20;
      backdrop-filter: blur(14px);
      background: rgba(7, 19, 31, 0.7);
      border-bottom: 1px solid var(--border);
    }

    .nav {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 18px 0;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
      font-weight: 800;
      letter-spacing: 0.04em;
      font-size: 1.1rem;
    }

    .logo {
      width: 42px;
      height: 42px;
      border-radius: 12px;
      background: linear-gradient(135deg, var(--primary), var(--accent));
      display: grid;
      place-items: center;
      box-shadow: var(--shadow);
      font-size: 1.1rem;
      font-weight: 900;
    }

    .nav-links {
      display: flex;
      gap: 28px;
      color: var(--muted);
      font-size: 0.95rem;
    }

    .nav-links a:hover { color: var(--text); }

    .cta {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 12px 22px;
      border-radius: 999px;
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      color: #04151d;
      font-weight: 800;
      box-shadow: 0 12px 30px rgba(40,208,255,0.35);
      transition: transform 0.2s ease;
      border: none;
      cursor: pointer;
    }

    .cta:hover { transform: translateY(-1px); }

    .hero {
      padding: 72px 0 44px;
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.2fr 0.8fr;
      gap: 40px;
      align-items: center;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: rgba(40,208,255,0.08);
      border: 1px solid rgba(40,208,255,0.2);
      color: var(--primary);
      padding: 8px 14px;
      border-radius: 999px;
      font-size: 0.78rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      margin-bottom: 20px;
    }

    h1 {
      margin: 0 0 18px;
      font-size: clamp(2.4rem, 5vw, 4.5rem);
      line-height: 1.05;
      letter-spacing: -0.05em;
    }

    .highlight {
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .hero p {
      margin: 0 0 28px;
      color: var(--muted);
      font-size: 1.08rem;
      max-width: 620px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 16px;
      align-items: center;
      margin-bottom: 32px;
    }

    .secondary-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 12px 22px;
      border-radius: 999px;
      background: rgba(255,255,255,0.02);
      border: 1px solid var(--border);
      color: var(--text);
      font-weight: 700;
    }

    .stats {
      display: flex;
      flex-wrap: wrap;
      gap: 24px;
    }

    .stat-box {
      min-width: 140px;
      padding: 18px;
      background: rgba(255,255,255,0.02);
      border: 1px solid var(--border);
      border-radius: 18px;
    }

    .stat-box strong {
      display: block;
      font-size: 1.8rem;
      padding-bottom: 4px;
    }

    .stat-box span {
      color: var(--muted);
      font-size: 0.85rem;
    }

    .dashboard {
      background: linear-gradient(180deg, rgba(10,17,26,0.9), rgba(18,30,40,0.95));
      border: 1px solid var(--border);
      border-radius: 26px;
      box-shadow: var(--shadow);
      overflow: hidden;
    }

    .dashboard-topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 16px 18px;
      border-bottom: 1px solid var(--border);
      background: rgba(255,255,255,0.02);
    }

    .dots {
      display: flex;
      gap: 8px;
    }

    .dot {
      width: 11px;
      height: 11px;
      border-radius: 50%;
      background: rgba(255,255,255,0.2);
    }
    .dot:nth-child(1) { background: #ff5d73; }
    .dot:nth-child(2) { background: #ffb14a; }
    .dot:nth-child(3) { background: #45d483; }

    .dashboard-body {
      padding: 20px;
    }

    .panel {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 18px;
    }

    .panel + .panel { margin-top: 18px; }

    .mini-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 16px;
    }

    .mini-header h3 {
      margin: 0;
      font-size: 1rem;
    }

    .status-pill {
      display: inline-flex;
      align-items: center;
      padding: 6px 10px;
      border-radius: 999px;
      background: rgba(69,212,131,0.12);
      border: 1px solid rgba(69,212,131,0.4);
      color: #7af9c1;
      font-size: 0.72rem;
      font-weight: 700;
    }

    .chart {
      display: flex;
      align-items: flex-end;
      gap: 12px;
      height: 140px;
      padding-top: 8px;
    }

    .bar {
      flex: 1;
      border-radius: 12px 12px 0 0;
      background: linear-gradient(180deg, var(--primary), var(--accent));
      opacity: 0.9;
      min-height: 20px;
    }

    .bar:nth-child(1) { height: 40%; }
    .bar:nth-child(2) { height: 58%; }
    .bar:nth-child(3) { height: 66%; }
    .bar:nth-child(4) { height: 52%; }
    .bar:nth-child(5) { height: 82%; }
    .bar:nth-child(6) { height: 96%; }
    .bar:nth-child(7) { height: 88%; }
    .bar:nth-child(8) { height: 100%; }

    .alerts {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 14px;
      margin-top: 18px;
    }

    .alert-item {
      background: rgba(255,255,255,0.02);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 12px 14px;
    }

    .alert-item small, .meta {
      color: var(--muted);
    }

    .alert-item strong {
      display: block;
      margin-top: 6px;
      font-size: 1.1rem;
    }

    section {
      padding: 60px 0;
    }

    .section-head {
      display: flex;
      justify-content: space-between;
      align-items: end;
      gap: 20px;
      margin-bottom: 28px;
    }

    .section-head h2 {
      margin: 0;
      font-size: clamp(1.8rem, 3vw, 2.8rem);
      letter-spacing: -0.04em;
    }

    .section-head p {
      margin: 0;
      color: var(--muted);
      max-width: 560px;
    }

    .features {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 22px;
    }

    .feature-card {
      background: rgba(16, 26, 36, 0.9);
      border: 1px solid var(--border);
      border-radius: 22px;
      padding: 24px 20px 20px;
      box-shadow: var(--shadow);
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    .feature-card:hover {
      transform: translateY(-4px);
      border-color: rgba(40,208,255,0.35);
    }

    .icon {
      width: 56px;
      height: 56px;
      border-radius: 16px;
      display: grid;
      place-items: center;
      margin-bottom: 16px;
      font-size: 1.4rem;
      font-weight: 800;
      background: linear-gradient(135deg, rgba(40,208,255,0.18), rgba(139,92,246,0.18));
      border: 1px solid rgba(40,208,255,0.24);
    }

    .feature-card h3 {
      margin: 0 0 10px;
      font-size: 1.2rem;
    }

    .feature-card p {
      margin: 0;
      color: var(--muted);
      font-size: 0.95rem;
    }

    .solution {
      background: rgba(10, 18, 26, 0.7);
      border: 1px solid var(--border);
      border-radius: 28px;
      padding: 24px;
      overflow: hidden;
    }

    .solution-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 26px;
      align-items: center;
    }

    .check-list {
      list-style: none;
      padding: 0;
      margin: 18px 0 0;
      display: grid;
      gap: 16px;
    }

    .check-list li {
      display: flex;
      gap: 12px;
      align-items: start;
      color: var(--muted);
      font-size: 0.98rem;
    }

    .check {
      width: 22px;
      height: 22px;
      border-radius: 50%;
      display: grid;
      place-items: center;
      background: rgba(124,247,209,0.12);
      border: 1px solid rgba(124,247,209,0.4);
      color: var(--secondary);
      font-weight: 900;
      flex-shrink: 0;
      margin-top: 2px;
    }

    .qr-card {
      background: linear-gradient(180deg, rgba(9, 16, 22, 0.7), rgba(18, 27, 35, 0.95));
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 22px;
      box-shadow: var(--shadow);
      min-height: 100%;
    }

    .qr-title {
      margin: 0 0 8px;
      font-size: 1.25rem;
    }

    .qr-sub {
      margin: 0 0 18px;
      color: var(--muted);
    }

    .qr-box {
      background: white;
      width: min(260px, 100%);
      aspect-ratio: 1;
      border-radius: 18px;
      display: grid;
      place-items: center;
      padding: 16px;
      margin: 0 auto 18px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.2);
    }

    .qr-box img {
      width: 100%;
      height: 100%;
      object-fit: contain;
    }

    .url-input {
      width: 100%;
      background: rgba(255,255,255,0.02);
      border: 1px solid var(--border);
      color: var(--text);
      border-radius: 12px;
      padding: 12px 14px;
      margin-bottom: 12px;
      font-size: 0.95rem;
    }

    .qr-actions {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }

    .small-btn {
      flex: 1;
      min-width: 120px;
      border: 1px solid var(--border);
      background: rgba(255,255,255,0.02);
      color: var(--text);
      border-radius: 12px;
      padding: 12px 14px;
      font-weight: 700;
      cursor: pointer;
    }

    footer {
      padding: 24px 0 50px;
      color: var(--muted);
      border-top: 1px solid var(--border);
      margin-top: 20px;
    }

    .footer-wrap {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }

    @media (max-width: 980px) {
      .hero-grid, .solution-grid, .features {
        grid-template-columns: 1fr 1fr;
      }

      .hero-grid {
        grid-template-columns: 1fr;
      }

      .features {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
    }

    @media (max-width: 680px) {
      .nav-links {
        display: none;
      }

      .hero {
        padding-top: 52px;
      }

      .features, .solution-grid, .alerts {
        grid-template-columns: 1fr;
      }

      .stats {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="container nav">
      <div class="brand">
        <div class="logo">Ω</div>
        <span>OMEGA HASH</span>
      </div>

      <nav class="nav-links">
        <a href="#features">Features</a>
        <a href="#solutions">Solutions</a>
        <a href="#platform">Platform</a>
        <a href="#access">Access</a>
      </nav>

      <a class="cta" href="#access">Launch App</a>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container hero-grid">
        <div>
          <div class="eyebrow">Cyber Defense Intelligence</div>
          <h1>
            Detect threats faster.<br>
            Analyze with <span class="highlight">precision</span>.<br>
            Solve with <span class="highlight">confidence</span>.
          </h1>
          <p>
            Omega Hash is a threat intelligence and malware defense platform built to detect, investigate,
            and neutralize digital risks across critical infrastructure, endpoints, and cloud workloads.
          </p>

          <div class="hero-actions">
            <a class="cta" href="#access">Get Started</a>
            <a class="secondary-btn" href="#features">Explore Platform</a>
          </div>

          <div class="stats">
            <div class="stat-box">
              <strong>99.8%</strong>
              <span>Threat Signal Quality</span>
            </div>
            <div class="stat-box">
              <strong>24/7</strong>
              <span>Threat Monitoring</span>
            </div>
            <div class="stat-box">
              <strong>3.2x</strong>
              <span>Faster Response</span>
            </div>
          </div>
        </div>

        <div class="dashboard">
          <div class="dashboard-topbar">
            <div class="dots">
              <span class="dot"></span>
              <span class="dot"></span>
              <span class="dot"></span>
            </div>
            <div class="meta">Omega Hash // Secure Operations</div>
          </div>

          <div class="dashboard-body">
            <div class="panel">
              <div class="mini-header">
                <h3>Threat Overview</h3>
                <span class="status-pill">System Healthy</span>
              </div>
              <div class="chart">
                <span class="bar" title="low"></span>
                <span class="bar" title="low"></span>
                <span class="bar" title="medium"></span>
                <span class="bar" title="stable"></span>
                <span class="bar" title="watchlist"></span>
                <span class="bar" title="critical"></span>
                <span class="bar" title="alerted"></span>
                <span class="bar" title="elevated"></span>
              </div>
            </div>

            <div class="panel">
              <div class="mini-header">
                <h3>Live Threat Signals</h3>
              </div>
              <div class="alerts">
                <div class="alert-item">
                  <small>Malware</small>
                  <strong>14 Cases</strong>
                </div>
                <div class="alert-item">
                  <small>Suspicious IPs</small>
                  <strong>37 Blocks</strong>
                </div>
                <div class="alert-item">
                  <small>Phishing</small>
                  <strong>6 Traces</strong>
                </div>
                <div class="alert-item">
                  <small>Containment</small>
                  <strong>93%</strong>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="features">
      <div class="container">
        <div class="section-head">
          <h2>Core platform capabilities</h2>
          <p>
            Omega Hash combines detection, intelligence, forensic analysis, and response workflows into one unified operational security system.
          </p>
        </div>

        <div class="features">
          <article class="feature-card">
            <div class="icon">AI</div>
            <h3>Threat Detection</h3>
            <p>Detect malicious behavior, suspicious traffic patterns, and abnormal activity across endpoints and networks.</p>
          </article>

          <article class="feature-card">
            <div class="icon">AN</div>
            <h3>Threat Analysis</h3>
            <p>Analyze suspicious indicators, correlation events, attack paths, and behavioral anomalies with clarity.</p>
          </article>

          <article class="feature-card">
            <div class="icon">TS</div>
            <h3>Threat Solving</h3>
            <p>Prioritize incidents, triage actions, and guide rapid remediation using cable-free operational workflows.</p>
          </article>

          <article class="feature-card">
            <div class="icon">MX</div>
            <h3>Malware Analysis</h3>
            <p>Inspect malware samples, signatures, payload behavior, and execution chains for accurate threat classification.</p>
          </article>
        </div>
      </div>
    </section>

    <section id="solutions">
      <div class="container">
        <div class="solution">
          <div class="solution-grid">
            <div>
              <div class="eyebrow">Security workflow</div>
              <h2>Built for modern threat response teams</h2>
              <ul class="check-list">
                <li><span class="check">✓</span><span>Real-time detection of malicious activity, suspicious behavior, and emerging indicators.</span></li>
                <li><span class="check">✓</span><span>Advanced analysis of attack timelines, compromised systems, and risk exposure.</span></li>
                <li><span class="check">✓</span><span>Actionable threat-solving workflows to contain, mitigate, and recover from incidents.</span></li>
                <li><span class="check">✓</span><span>Malware analysis pipeline for classification, behavioral insight, and threat attribution.</span></li>
              </ul>
            </div>

            <div class="qr-card" id="access">
              <h3 class="qr-title">Access Omega Hash</h3>
              <p class="qr-sub">Scan the QR code to launch the app or open the protected portal.</p>

              <div class="qr-box">
                <img id="qrImage" alt="Omega Hash QR code" />
              </div>

              <input
                id="appUrl"
                class="url-input"
                type="text"
                value="https://omega-hash.app"
                aria-label="App URL"
              />

              <div class="qr-actions">
                <button class="small-btn" id="refreshQr">Refresh QR</button>
                <button class="small-btn" id="openApp">Open App</button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container footer-wrap">
      <div>© 2026 Omega Hash</div>
      <div>Threat Detection • Threat Analysis • Threat Solving • Malware Analysis</div>
    </div>
  </footer>

  <script>
    const appUrlInput = document.getElementById("appUrl");
    const qrImage = document.getElementById("qrImage");
    const refreshBtn = document.getElementById("refreshQr");
    const openBtn = document.getElementById("openApp");

    function generateQrCode(url) {
      const encoded = encodeURIComponent(url);
      const qrUrl = `https://api.qrserver.com/v1/create-qr-code/?size=300x300&data=${encoded}`;
      qrImage.src = qrUrl;
    }

    function updateQr() {
      const value = appUrlInput.value.trim() || "https://omega-hash.app";
      generateQrCode(value);
    }

    refreshBtn.addEventListener("click", updateQr);
    appUrlInput.addEventListener("change", updateQr);
    appUrlInput.addEventListener("input", updateQr);

    openBtn.addEventListener("click", () => {
      const url = appUrlInput.value.trim() || "https://omega-hash.app";
      window.open(url, "_blank");
    });

    updateQr();
  </script>
</body>
</html>
