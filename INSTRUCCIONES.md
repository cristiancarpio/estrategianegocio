<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>POD Guide — Tu negocio en USD</title>
<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#00ff87">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="POD Guide">
<link rel="apple-touch-icon" href="icons/icon-192.png">
<link rel="icon" type="image/png" sizes="192x192" href="icons/icon-192.png">
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:ital,wght@0,300;0,400;0,500;0,700;1,300&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0a0a;
    --surface: #111111;
    --surface2: #1a1a1a;
    --border: #2a2a2a;
    --accent: #00ff87;
    --accent2: #ff6b35;
    --accent3: #ffd700;
    --text: #f0f0f0;
    --text-muted: #666;
    --text-dim: #999;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* SIDEBAR */
  .sidebar {
    position: fixed;
    left: 0; top: 0;
    width: 260px;
    height: 100vh;
    background: var(--surface);
    border-right: 1px solid var(--border);
    display: flex;
    flex-direction: column;
    z-index: 100;
    overflow-y: auto;
  }

  .logo {
    padding: 28px 24px 20px;
    border-bottom: 1px solid var(--border);
  }

  .logo-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 28px;
    letter-spacing: 2px;
    color: var(--accent);
    line-height: 1;
  }

  .logo-sub {
    font-size: 11px;
    color: var(--text-muted);
    letter-spacing: 3px;
    text-transform: uppercase;
    margin-top: 4px;
  }

  .progress-section {
    padding: 20px 24px;
    border-bottom: 1px solid var(--border);
  }

  .progress-label {
    font-size: 11px;
    color: var(--text-muted);
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 10px;
  }

  .progress-bar {
    height: 4px;
    background: var(--border);
    border-radius: 2px;
    overflow: hidden;
  }

  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, var(--accent), var(--accent2));
    border-radius: 2px;
    transition: width 0.5s ease;
  }

  .progress-pct {
    font-family: 'Space Mono', monospace;
    font-size: 13px;
    color: var(--accent);
    margin-top: 6px;
  }

  .nav {
    flex: 1;
    padding: 16px 0;
  }

  .nav-section {
    padding: 8px 24px 4px;
    font-size: 10px;
    color: var(--text-muted);
    letter-spacing: 3px;
    text-transform: uppercase;
  }

  .nav-item {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 10px 24px;
    cursor: pointer;
    transition: all 0.2s;
    border-left: 3px solid transparent;
    font-size: 14px;
    color: var(--text-dim);
    position: relative;
  }

  .nav-item:hover {
    background: var(--surface2);
    color: var(--text);
  }

  .nav-item.active {
    border-left-color: var(--accent);
    color: var(--accent);
    background: rgba(0,255,135,0.05);
  }

  .nav-item.completed {
    color: var(--text-dim);
  }

  .nav-item.completed .nav-check {
    color: var(--accent);
  }

  .nav-icon { font-size: 16px; width: 20px; text-align: center; }
  .nav-check { margin-left: auto; font-size: 12px; }

  /* MAIN */
  .main {
    margin-left: 260px;
    min-height: 100vh;
  }

  .topbar {
    padding: 20px 40px;
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: var(--surface);
    position: sticky;
    top: 0;
    z-index: 50;
  }

  .page-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 22px;
    letter-spacing: 2px;
    color: var(--text);
  }

  .earnings-badge {
    display: flex;
    align-items: center;
    gap: 8px;
    background: rgba(0,255,135,0.1);
    border: 1px solid rgba(0,255,135,0.3);
    padding: 8px 16px;
    border-radius: 4px;
  }

  .earnings-label { font-size: 11px; color: var(--text-muted); }
  .earnings-value {
    font-family: 'Space Mono', monospace;
    font-size: 16px;
    color: var(--accent);
    font-weight: 700;
  }

  .content {
    padding: 40px;
    max-width: 900px;
  }

  /* CARDS */
  .card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 28px;
    margin-bottom: 20px;
    transition: border-color 0.2s;
  }

  .card:hover { border-color: #3a3a3a; }

  .card-header {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    margin-bottom: 20px;
  }

  .card-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 22px;
    letter-spacing: 1px;
    color: var(--text);
  }

  .card-badge {
    font-size: 11px;
    padding: 4px 10px;
    border-radius: 3px;
    font-family: 'Space Mono', monospace;
    letter-spacing: 1px;
    text-transform: uppercase;
  }

  .badge-green { background: rgba(0,255,135,0.15); color: var(--accent); border: 1px solid rgba(0,255,135,0.3); }
  .badge-orange { background: rgba(255,107,53,0.15); color: var(--accent2); border: 1px solid rgba(255,107,53,0.3); }
  .badge-gold { background: rgba(255,215,0,0.15); color: var(--accent3); border: 1px solid rgba(255,215,0,0.3); }

  /* STEPS */
  .step-list { display: flex; flex-direction: column; gap: 12px; }

  .step {
    display: flex;
    align-items: flex-start;
    gap: 16px;
    padding: 16px;
    background: var(--surface2);
    border-radius: 6px;
    border: 1px solid var(--border);
    cursor: pointer;
    transition: all 0.2s;
  }

  .step:hover { border-color: #3a3a3a; transform: translateX(3px); }

  .step.done {
    border-color: rgba(0,255,135,0.3);
    background: rgba(0,255,135,0.04);
  }

  .step-num {
    width: 32px;
    height: 32px;
    border-radius: 50%;
    background: var(--border);
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Space Mono', monospace;
    font-size: 12px;
    flex-shrink: 0;
    transition: all 0.2s;
  }

  .step.done .step-num {
    background: var(--accent);
    color: #000;
  }

  .step-content { flex: 1; }

  .step-title {
    font-weight: 600;
    font-size: 15px;
    margin-bottom: 4px;
    color: var(--text);
  }

  .step.done .step-title { color: var(--text-dim); text-decoration: line-through; }

  .step-desc { font-size: 13px; color: var(--text-muted); line-height: 1.5; }

  .step-action {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-top: 10px;
  }

  .btn {
    padding: 7px 14px;
    border-radius: 4px;
    font-size: 12px;
    font-family: 'Space Mono', monospace;
    cursor: pointer;
    border: none;
    transition: all 0.2s;
    text-decoration: none;
    display: inline-flex;
    align-items: center;
    gap: 6px;
  }

  .btn-primary {
    background: var(--accent);
    color: #000;
    font-weight: 700;
  }

  .btn-primary:hover { background: #00cc6a; transform: translateY(-1px); }

  .btn-ghost {
    background: transparent;
    color: var(--text-dim);
    border: 1px solid var(--border);
  }

  .btn-ghost:hover { border-color: var(--text-dim); color: var(--text); }

  .btn-done {
    background: transparent;
    color: var(--accent);
    border: 1px solid rgba(0,255,135,0.4);
    font-size: 11px;
    padding: 5px 10px;
  }

  /* TOOLS GRID */
  .tools-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 12px;
    margin-top: 4px;
  }

  .tool-card {
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 16px;
    transition: all 0.2s;
  }

  .tool-card:hover { border-color: rgba(0,255,135,0.4); }

  .tool-icon { font-size: 24px; margin-bottom: 8px; }
  .tool-name { font-weight: 600; font-size: 14px; margin-bottom: 4px; }
  .tool-desc { font-size: 12px; color: var(--text-muted); }
  .tool-cost {
    margin-top: 8px;
    font-family: 'Space Mono', monospace;
    font-size: 11px;
    color: var(--accent);
  }

  /* CALCULATOR */
  .calc-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
    margin-bottom: 20px;
  }

  .calc-field label {
    display: block;
    font-size: 11px;
    color: var(--text-muted);
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 8px;
  }

  .calc-field input, .calc-field select {
    width: 100%;
    background: var(--surface2);
    border: 1px solid var(--border);
    color: var(--text);
    padding: 10px 14px;
    border-radius: 4px;
    font-family: 'Space Mono', monospace;
    font-size: 14px;
    outline: none;
    transition: border-color 0.2s;
  }

  .calc-field input:focus, .calc-field select:focus {
    border-color: var(--accent);
  }

  .calc-result {
    background: linear-gradient(135deg, rgba(0,255,135,0.08), rgba(0,255,135,0.03));
    border: 1px solid rgba(0,255,135,0.25);
    border-radius: 6px;
    padding: 20px;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 16px;
  }

  .calc-metric { text-align: center; }
  .calc-metric-label { font-size: 11px; color: var(--text-muted); margin-bottom: 6px; }
  .calc-metric-value {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 32px;
    color: var(--accent);
    letter-spacing: 1px;
  }

  .calc-metric-sub { font-size: 11px; color: var(--text-muted); }

  /* PHRASES */
  .phrase-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    margin-top: 4px;
  }

  .phrase-item {
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 14px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    transition: all 0.2s;
  }

  .phrase-item:hover { border-color: rgba(0,255,135,0.3); }

  .phrase-text { font-size: 13px; line-height: 1.4; flex: 1; }

  .phrase-copy {
    background: none;
    border: 1px solid var(--border);
    color: var(--text-muted);
    padding: 4px 8px;
    border-radius: 3px;
    cursor: pointer;
    font-size: 11px;
    transition: all 0.2s;
    white-space: nowrap;
  }

  .phrase-copy:hover { border-color: var(--accent); color: var(--accent); }
  .phrase-copy.copied { border-color: var(--accent); color: var(--accent); }

  /* TABS */
  .tabs {
    display: flex;
    gap: 4px;
    margin-bottom: 20px;
    border-bottom: 1px solid var(--border);
    padding-bottom: 0;
  }

  .tab {
    padding: 10px 20px;
    font-size: 13px;
    cursor: pointer;
    color: var(--text-muted);
    border-bottom: 2px solid transparent;
    transition: all 0.2s;
    margin-bottom: -1px;
  }

  .tab:hover { color: var(--text); }
  .tab.active { color: var(--accent); border-bottom-color: var(--accent); }

  /* METRICS */
  .metrics-row {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 16px;
    margin-bottom: 24px;
  }

  .metric-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 20px;
    text-align: center;
  }

  .metric-icon { font-size: 24px; margin-bottom: 8px; }
  .metric-value {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 36px;
    color: var(--accent);
    letter-spacing: 1px;
  }

  .metric-label { font-size: 12px; color: var(--text-muted); margin-top: 4px; }

  /* TIMELINE */
  .timeline { position: relative; padding-left: 24px; }
  .timeline::before {
    content: '';
    position: absolute;
    left: 8px; top: 0; bottom: 0;
    width: 1px;
    background: var(--border);
  }

  .timeline-item {
    position: relative;
    margin-bottom: 24px;
  }

  .timeline-dot {
    position: absolute;
    left: -20px;
    top: 4px;
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background: var(--border);
    border: 2px solid var(--bg);
    transition: background 0.3s;
  }

  .timeline-item.active .timeline-dot { background: var(--accent); }
  .timeline-item.done .timeline-dot { background: var(--accent); opacity: 0.5; }

  .timeline-week {
    font-family: 'Space Mono', monospace;
    font-size: 11px;
    color: var(--accent);
    margin-bottom: 6px;
  }

  .timeline-title { font-weight: 600; font-size: 15px; margin-bottom: 6px; }
  .timeline-tasks { font-size: 13px; color: var(--text-muted); line-height: 1.7; }

  /* SECTION PAGES */
  .page { display: none; }
  .page.active { display: block; }

  /* HERO BANNER */
  .hero {
    background: linear-gradient(135deg, #0d1f15 0%, #0a0a0a 50%, #1a100a 100%);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 40px;
    margin-bottom: 24px;
    position: relative;
    overflow: hidden;
  }

  .hero::before {
    content: '$';
    position: absolute;
    right: -20px;
    top: -40px;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 200px;
    color: rgba(0,255,135,0.04);
    pointer-events: none;
  }

  .hero-tag {
    font-family: 'Space Mono', monospace;
    font-size: 11px;
    color: var(--accent);
    letter-spacing: 3px;
    text-transform: uppercase;
    margin-bottom: 12px;
  }

  .hero-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 48px;
    letter-spacing: 2px;
    line-height: 1;
    margin-bottom: 12px;
  }

  .hero-title span { color: var(--accent); }

  .hero-desc { font-size: 15px; color: var(--text-muted); max-width: 500px; line-height: 1.6; }

  .hero-stats {
    display: flex;
    gap: 32px;
    margin-top: 24px;
  }

  .hero-stat-value {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 32px;
    color: var(--accent2);
  }

  .hero-stat-label { font-size: 12px; color: var(--text-muted); }

  /* AI GENERATOR */
  .ai-box {
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 20px;
    margin-top: 16px;
  }

  .ai-output {
    min-height: 120px;
    font-size: 14px;
    line-height: 1.8;
    color: var(--text-dim);
    font-style: italic;
  }

  .ai-loading {
    display: flex;
    align-items: center;
    gap: 8px;
    color: var(--accent);
    font-size: 13px;
  }

  .dot-pulse {
    display: flex;
    gap: 4px;
  }

  .dot-pulse span {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: var(--accent);
    animation: pulse 1.2s ease-in-out infinite;
  }

  .dot-pulse span:nth-child(2) { animation-delay: 0.2s; }
  .dot-pulse span:nth-child(3) { animation-delay: 0.4s; }

  @keyframes pulse {
    0%, 80%, 100% { opacity: 0.3; transform: scale(0.8); }
    40% { opacity: 1; transform: scale(1); }
  }

  /* Scrollbar */
  ::-webkit-scrollbar { width: 6px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--border); border-radius: 3px; }

  /* Responsive */
  @media (max-width: 768px) {
    .sidebar { transform: translateX(-100%); }
    .main { margin-left: 0; }
    .content { padding: 20px; }
    .calc-grid { grid-template-columns: 1fr; }
    .phrase-grid { grid-template-columns: 1fr; }
    .metrics-row { grid-template-columns: repeat(2, 1fr); }
    .calc-result { grid-template-columns: 1fr; }
  }

  .separator {
    height: 1px;
    background: var(--border);
    margin: 24px 0;
  }

  .tag-row { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 12px; }
  .tag {
    font-size: 11px;
    padding: 4px 10px;
    border-radius: 20px;
    border: 1px solid var(--border);
    color: var(--text-muted);
    font-family: 'Space Mono', monospace;
  }

  .link-ext {
    color: var(--accent);
    text-decoration: none;
    font-size: 12px;
    font-family: 'Space Mono', monospace;
  }

  .link-ext:hover { text-decoration: underline; }

  .info-box {
    background: rgba(255,215,0,0.06);
    border: 1px solid rgba(255,215,0,0.2);
    border-radius: 6px;
    padding: 16px;
    font-size: 13px;
    color: #ccc;
    line-height: 1.6;
    margin-top: 16px;
  }

  .info-box strong { color: var(--accent3); }
</style>
</head>
<body>

<!-- SIDEBAR -->
<aside class="sidebar">
  <div class="logo">
    <div class="logo-title">POD GUIDE</div>
    <div class="logo-sub">Tu negocio en USD 🇦🇷</div>
  </div>

  <div class="progress-section">
    <div class="progress-label">Tu progreso</div>
    <div class="progress-bar">
      <div class="progress-fill" id="progressFill" style="width: 0%"></div>
    </div>
    <div class="progress-pct" id="progressPct">0% completado</div>
  </div>

  <nav class="nav">
    <div class="nav-section">Inicio</div>
    <div class="nav-item active" onclick="showPage('overview')">
      <span class="nav-icon">🏠</span> Resumen del negocio
    </div>

    <div class="nav-section">Setup</div>
    <div class="nav-item" onclick="showPage('setup')">
      <span class="nav-icon">⚙️</span> Cuentas a crear
      <span class="nav-check" id="check-setup"></span>
    </div>
    <div class="nav-item" onclick="showPage('nicho')">
      <span class="nav-icon">🎯</span> Elegir nicho
      <span class="nav-check" id="check-nicho"></span>
    </div>

    <div class="nav-section">Producción</div>
    <div class="nav-item" onclick="showPage('frases')">
      <span class="nav-icon">✍️</span> Generador de frases
    </div>
    <div class="nav-item" onclick="showPage('productos')">
      <span class="nav-icon">👕</span> Qué productos vender
    </div>

    <div class="nav-section">Ventas</div>
    <div class="nav-item" onclick="showPage('etsy')">
      <span class="nav-icon">🛒</span> Optimizar Etsy
    </div>
    <div class="nav-item" onclick="showPage('redes')">
      <span class="nav-icon">📱</span> Estrategia en redes
    </div>
    <div class="nav-item" onclick="showPage('ads')">
      <span class="nav-icon">📣</span> Publicidad paga
    </div>

    <div class="nav-section">🎃 Nicho Terror</div>
    <div class="nav-item" onclick="showPage('terror')">
      <span class="nav-icon">💀</span> Terror — Resumen
    </div>
    <div class="nav-item" onclick="showPage('terror-nichos')">
      <span class="nav-icon">🕷️</span> Sub-nichos de terror
    </div>
    <div class="nav-item" onclick="showPage('terror-redes')">
      <span class="nav-icon">📱</span> Tus 230K — Estrategia
    </div>

    <div class="nav-section">💪 Nicho Motivación</div>
    <div class="nav-item" onclick="showPage('motiv')">
      <span class="nav-icon">🌟</span> Motivación — Resumen
    </div>

    <div class="nav-section">Finanzas</div>
    <div class="nav-item" onclick="showPage('calc')">
      <span class="nav-icon">💰</span> Calculadora de ganancias
    </div>
    <div class="nav-item" onclick="showPage('plan')">
      <span class="nav-icon">📅</span> Plan 90 días
    </div>
  </nav>
</aside>

<!-- MAIN -->
<main class="main">
  <div class="topbar">
    <div class="page-title" id="pageTitle">RESUMEN DEL NEGOCIO</div>
    <div class="earnings-badge">
      <div>
        <div class="earnings-label">POTENCIAL MENSUAL</div>
        <div class="earnings-value">$800 – $2.000 USD</div>
      </div>
    </div>
  </div>

  <div class="content">

    <!-- PAGE: OVERVIEW -->
    <div class="page active" id="page-overview">
      <div class="hero">
        <div class="hero-tag">🇦🇷 Modelo validado desde Argentina</div>
        <div class="hero-title">PRINT ON<br><span>DEMAND</span></div>
        <div class="hero-desc">Creás diseños con IA, los vendés en Etsy, Printful imprime y envía solo. Cobrás en dólares desde Argentina con 2-3 horas semanales.</div>
        <div class="hero-stats">
          <div>
            <div class="hero-stat-value">$0</div>
            <div class="hero-stat-label">Inversión inicial</div>
          </div>
          <div>
            <div class="hero-stat-value">180+</div>
            <div class="hero-stat-label">Países de envío</div>
          </div>
          <div>
            <div class="hero-stat-value">2-3hs</div>
            <div class="hero-stat-label">Por semana</div>
          </div>
        </div>
      </div>

      <div class="metrics-row">
        <div class="metric-card">
          <div class="metric-icon">🎨</div>
          <div class="metric-value">CANVA</div>
          <div class="metric-label">Para diseñar</div>
        </div>
        <div class="metric-card">
          <div class="metric-icon">📦</div>
          <div class="metric-value">PRINTFUL</div>
          <div class="metric-label">Imprime y envía</div>
        </div>
        <div class="metric-card">
          <div class="metric-icon">🛒</div>
          <div class="metric-value">ETSY</div>
          <div class="metric-label">Tu tienda global</div>
        </div>
        <div class="metric-card">
          <div class="metric-icon">💳</div>
          <div class="metric-value">PAYONEER</div>
          <div class="metric-label">Cobrás en USD</div>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <div class="card-title">EL FLUJO COMPLETO</div>
          <span class="card-badge badge-green">AUTO</span>
        </div>
        <div class="step-list">
          <div class="step done">
            <div class="step-num">1</div>
            <div class="step-content">
              <div class="step-title">Creás frases motivacionales con IA</div>
              <div class="step-desc">Usás Claude o ChatGPT para generar decenas de frases para nichos específicos: mamás, fitness, latinas, emprendedores.</div>
            </div>
          </div>
          <div class="step done">
            <div class="step-num">2</div>
            <div class="step-content">
              <div class="step-title">Diseñás en Canva (gratis)</div>
              <div class="step-desc">Usás templates de Canva para poner las frases en remeras, tazas, posters. 15-20 min por diseño.</div>
            </div>
          </div>
          <div class="step">
            <div class="step-num">3</div>
            <div class="step-content">
              <div class="step-title">Subís a Printful → se sincroniza con Etsy</div>
              <div class="step-desc">Subís el diseño una vez y Printful lo pone en todos los productos automáticamente.</div>
            </div>
          </div>
          <div class="step">
            <div class="step-num">4</div>
            <div class="step-content">
              <div class="step-title">Promocionás en TikTok, Instagram, Pinterest</div>
              <div class="step-desc">Publicás el mismo diseño como contenido. Cada post puede traer visitas a tu Etsy gratis.</div>
            </div>
          </div>
          <div class="step">
            <div class="step-num">5</div>
            <div class="step-content">
              <div class="step-title">Alguien compra → Printful lo envía solo</div>
              <div class="step-desc">Nunca tocás un producto. El dinero llega a tu Payoneer cada lunes automáticamente.</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- PAGE: SETUP -->
    <div class="page" id="page-setup">
      <div class="card">
        <div class="card-header">
          <div class="card-title">CUENTAS A CREAR</div>
          <span class="card-badge badge-green">GRATIS</span>
        </div>
        <div class="step-list" id="setupSteps">
          <div class="step" onclick="toggleStep(this, 'setup', 0)">
            <div class="step-num">1</div>
            <div class="step-content">
              <div class="step-title">Payoneer — Para cobrar en USD</div>
              <div class="step-desc">Te da una cuenta bancaria americana. Etsy deposita acá cada lunes. Podés sacar a tu banco argentino o usar la tarjeta Payoneer.</div>
              <div class="step-action">
                <a href="https://www.payoneer.com" target="_blank" class="btn btn-primary">Abrir cuenta →</a>
                <span style="font-size:12px;color:var(--text-muted)">10 minutos · Gratis</span>
              </div>
            </div>
          </div>
          <div class="step" onclick="toggleStep(this, 'setup', 1)">
            <div class="step-num">2</div>
            <div class="step-content">
              <div class="step-title">Printful — Para imprimir y enviar</div>
              <div class="step-desc">El proveedor que hace todo el trabajo físico. Tiene depósitos en EEUU, Europa y México. No pagás nada hasta que vendés.</div>
              <div class="step-action">
                <a href="https://www.printful.com" target="_blank" class="btn btn-primary">Crear cuenta →</a>
                <span style="font-size:12px;color:var(--text-muted)">5 minutos · Gratis</span>
              </div>
            </div>
          </div>
          <div class="step" onclick="toggleStep(this, 'setup', 2)">
            <div class="step-num">3</div>
            <div class="step-content">
              <div class="step-title">Etsy — Tu tienda global</div>
              <div class="step-desc">90 millones de compradores activos. Abrís desde Argentina sin problema. Necesitás conectar Payoneer para cobrar. Cuesta $0.20 USD por listing.</div>
              <div class="step-action">
                <a href="https://www.etsy.com/sell" target="_blank" class="btn btn-primary">Abrir tienda →</a>
                <span style="font-size:12px;color:var(--text-muted)">15 minutos · $0.20/producto</span>
              </div>
            </div>
          </div>
          <div class="step" onclick="toggleStep(this, 'setup', 3)">
            <div class="step-num">4</div>
            <div class="step-content">
              <div class="step-title">Canva — Para diseñar</div>
              <div class="step-desc">El plan gratuito alcanza perfectamente. Buscá "t-shirt design" en templates y encontrás cientos de bases para personalizar.</div>
              <div class="step-action">
                <a href="https://www.canva.com" target="_blank" class="btn btn-primary">Abrir Canva →</a>
                <span style="font-size:12px;color:var(--text-muted)">Gratis · Ya lo tenés?</span>
              </div>
            </div>
          </div>
          <div class="step" onclick="toggleStep(this, 'setup', 4)">
            <div class="step-num">5</div>
            <div class="step-content">
              <div class="step-title">Conectar Printful con Etsy</div>
              <div class="step-desc">Dentro de Printful vas a "Stores" y conectás tu tienda Etsy. A partir de ahí, cuando vendás en Etsy, Printful recibe el pedido automáticamente.</div>
              <div class="step-action">
                <span style="font-size:12px;color:var(--text-muted)">5 minutos · Dentro de Printful</span>
              </div>
            </div>
          </div>
        </div>
        <div class="info-box" style="margin-top:16px">
          <strong>⚠️ Tip Argentina:</strong> Etsy puede pedir verificación con foto de DNI + selfie. Es normal, lo hacen por seguridad. Miles de argentinos tienen tiendas activas sin problema.
        </div>
      </div>
    </div>

    <!-- PAGE: NICHO -->
    <div class="page" id="page-nicho">
      <div class="card">
        <div class="card-header">
          <div class="card-title">ELEGÍ TU NICHO</div>
          <span class="card-badge badge-orange">CLAVE</span>
        </div>
        <p style="font-size:14px;color:var(--text-muted);margin-bottom:20px">No hagas motivación genérica. La clave es <strong style="color:var(--text)">motivación + identidad de grupo</strong>. Cuanto más específico, menos competencia en Etsy.</p>

        <div class="tabs">
          <div class="tab active" onclick="switchTab(this, 'nichos-recomendados')">⭐ Recomendados</div>
          <div class="tab" onclick="switchTab(this, 'nichos-todos')">Todos los nichos</div>
          <div class="tab" onclick="switchTab(this, 'nichos-evitar')">❌ Evitar</div>
        </div>

        <div id="nichos-recomendados">
          <div class="tools-grid">
            <div class="tool-card" style="border-color:rgba(0,255,135,0.3)">
              <div class="tool-icon">👩‍💼</div>
              <div class="tool-name">Latinas en EEUU</div>
              <div class="tool-desc">60M de latinos en EEUU que extrañan su cultura y pagan bien</div>
              <div class="tool-cost">🔥 Alta demanda</div>
            </div>
            <div class="tool-card" style="border-color:rgba(0,255,135,0.3)">
              <div class="tool-icon">👩‍🍼</div>
              <div class="tool-name">Mamás emprendedoras</div>
              <div class="tool-desc">Mujeres 28-45 que compran mucho en Etsy y se identifican con frases</div>
              <div class="tool-cost">🔥 Alta demanda</div>
            </div>
            <div class="tool-card" style="border-color:rgba(0,255,135,0.3)">
              <div class="tool-icon">🏋️‍♀️</div>
              <div class="tool-name">Fitness & Gym</div>
              <div class="tool-desc">Nicho enorme, compran remeras y tazas constantemente</div>
              <div class="tool-cost">🔥 Alta demanda</div>
            </div>
            <div class="tool-card">
              <div class="tool-icon">👩‍⚕️</div>
              <div class="tool-name">Enfermeras</div>
              <div class="tool-desc">Comunidad muy unida, aman regalos con frases de su profesión</div>
              <div class="tool-cost">✅ Buena demanda</div>
            </div>
            <div class="tool-card">
              <div class="tool-icon">👩‍🏫</div>
              <div class="tool-name">Maestras</div>
              <div class="tool-desc">Buscan regalos para ellas y sus colegas. Alta tasa de recompra</div>
              <div class="tool-cost">✅ Buena demanda</div>
            </div>
            <div class="tool-card">
              <div class="tool-icon">💼</div>
              <div class="tool-name">Emprendedores</div>
              <div class="tool-desc">Frases de mentalidad y negocios. Buenas conversiones</div>
              <div class="tool-cost">✅ Buena demanda</div>
            </div>
          </div>
        </div>

        <div id="nichos-todos" style="display:none">
          <div class="tools-grid">
            <div class="tool-card"><div class="tool-icon">🐕</div><div class="tool-name">Amantes de perros</div><div class="tool-desc">Nicho enorme y apasionado</div></div>
            <div class="tool-card"><div class="tool-icon">🧘‍♀️</div><div class="tool-name">Meditación & mindfulness</div><div class="tool-desc">Creciendo mucho post-pandemia</div></div>
            <div class="tool-card"><div class="tool-icon">🌿</div><div class="tool-name">Vida saludable</div><div class="tool-desc">Veganos, orgánicos, bienestar</div></div>
            <div class="tool-card"><div class="tool-icon">👨‍💻</div><div class="tool-name">Programadores</div><div class="tool-desc">Humor geek + frases de código</div></div>
            <div class="tool-card"><div class="tool-icon">🎮</div><div class="tool-name">Gamers</div><div class="tool-desc">Alta competencia pero volumen enorme</div></div>
            <div class="tool-card"><div class="tool-icon">🍵</div><div class="tool-name">Mate lovers</div><div class="tool-desc">Argentinos/uruguayos en el exterior</div></div>
          </div>
        </div>

        <div id="nichos-evitar" style="display:none">
          <div class="info-box" style="background:rgba(255,50,50,0.06);border-color:rgba(255,50,50,0.2)">
            <strong style="color:#ff6b6b">❌ Motivación genérica</strong> — "Good vibes only", "Believe in yourself". Saturadísimo, precio bajo.<br><br>
            <strong style="color:#ff6b6b">❌ Logos de equipos de fútbol</strong> — Copyright. Te bajan la tienda.<br><br>
            <strong style="color:#ff6b6b">❌ Frases de famosos</strong> — Copyright también. Solo frases originales.<br><br>
            <strong style="color:#ff6b6b">❌ Política y religión</strong> — Controversial, alta tasa de devoluciones y reportes.
          </div>
        </div>
      </div>
    </div>

    <!-- PAGE: FRASES -->
    <div class="page" id="page-frases">
      <div class="card">
        <div class="card-header">
          <div class="card-title">GENERADOR DE FRASES</div>
          <span class="card-badge badge-green">IA INTEGRADA</span>
        </div>
        <p style="font-size:14px;color:var(--text-muted);margin-bottom:20px">Generá frases para tus diseños con inteligencia artificial. Elegí un nicho y el idioma.</p>

        <div class="calc-grid">
          <div class="calc-field">
            <label>Nicho</label>
            <select id="phraseNicho">
              <option value="latinas">Latinas en EEUU</option>
              <option value="mamas">Mamás emprendedoras</option>
              <option value="fitness">Fitness & Gym</option>
              <option value="enfermeras">Enfermeras</option>
              <option value="maestras">Maestras</option>
              <option value="emprendedores">Emprendedores</option>
            </select>
          </div>
          <div class="calc-field">
            <label>Idioma</label>
            <select id="phraseIdioma">
              <option value="ingles">Inglés (más ventas)</option>
              <option value="espanol">Español</option>
              <option value="ambos">Ambos</option>
            </select>
          </div>
        </div>

        <button class="btn btn-primary" onclick="generatePhrases()" style="font-size:14px;padding:12px 24px">
          ✨ Generar frases con IA
        </button>

        <div class="ai-box" id="phraseOutput">
          <div style="color:var(--text-muted);font-size:13px">Las frases aparecerán acá. Hacé click en "Generar" para empezar.</div>
        </div>
      </div>
    </div>

    <!-- PAGE: PRODUCTOS -->
    <div class="page" id="page-productos">
      <div class="card">
        <div class="card-header">
          <div class="card-title">QUÉ PRODUCTOS VENDER</div>
          <span class="card-badge badge-orange">MARGEN</span>
        </div>
        <div class="tools-grid">
          <div class="tool-card" style="border-color:rgba(0,255,135,0.3)">
            <div class="tool-icon">👕</div>
            <div class="tool-name">Remera clásica</div>
            <div class="tool-desc">El producto más vendido. Precio sugerido: $25-$30</div>
            <div class="tool-cost">Ganancia: ~$13 USD</div>
          </div>
          <div class="tool-card" style="border-color:rgba(0,255,135,0.3)">
            <div class="tool-icon">☕</div>
            <div class="tool-name">Taza 11oz</div>
            <div class="tool-desc">Ideal para regalos. Mucho volumen en fechas especiales</div>
            <div class="tool-cost">Ganancia: ~$9 USD</div>
          </div>
          <div class="tool-card" style="border-color:rgba(0,255,135,0.3)">
            <div class="tool-icon">🖼️</div>
            <div class="tool-name">Poster / Print</div>
            <div class="tool-desc">Alta ganancia, fácil de diseñar, muy buscado en Etsy</div>
            <div class="tool-cost">Ganancia: ~$13 USD</div>
          </div>
          <div class="tool-card">
            <div class="tool-icon">🧥</div>
            <div class="tool-name">Hoodie</div>
            <div class="tool-desc">Ticket alto, mayor ganancia por venta</div>
            <div class="tool-cost">Ganancia: ~$17 USD</div>
          </div>
          <div class="tool-card">
            <div class="tool-icon">🎒</div>
            <div class="tool-name">Tote bag</div>
            <div class="tool-desc">Tendencia fuerte, nicho eco-friendly y mamás</div>
            <div class="tool-cost">Ganancia: ~$10 USD</div>
          </div>
          <div class="tool-card">
            <div class="tool-icon">📒</div>
            <div class="tool-name">Cuaderno</div>
            <div class="tool-desc">Nicho maestras y emprendedoras. Regalo perfecto</div>
            <div class="tool-cost">Ganancia: ~$8 USD</div>
          </div>
        </div>
        <div class="info-box">
          <strong>💡 Estrategia:</strong> Empezá con remeras + tazas + posters. Son los más vendidos y los que mejor se ven en fotos para redes. Una vez que tengas ventas, expandís a hoodies y bags.
        </div>
      </div>
    </div>

    <!-- PAGE: ETSY -->
    <div class="page" id="page-etsy">
      <div class="card">
        <div class="card-header">
          <div class="card-title">OPTIMIZAR ETSY</div>
          <span class="card-badge badge-gold">SEO</span>
        </div>
        <p style="font-size:14px;color:var(--text-muted);margin-bottom:20px">El algoritmo de Etsy te trae tráfico orgánico gratis si hacés esto bien. Sin esto, nadie te encuentra.</p>

        <div class="step-list">
          <div class="step">
            <div class="step-num">📝</div>
            <div class="step-content">
              <div class="step-title">Título del producto (lo más importante)</div>
              <div class="step-desc">Incluí la frase exacta que busca tu cliente. Ejemplo: <em style="color:var(--accent)">"Latina T-Shirt, Funny Latina Gift, Latina and Unstoppable Shirt, Gift for Latina Women, Hispanic Heritage"</em></div>
            </div>
          </div>
          <div class="step">
            <div class="step-num">🏷️</div>
            <div class="step-content">
              <div class="step-title">Tags (13 etiquetas)</div>
              <div class="step-desc">Usá las 13 etiquetas disponibles. Mezcla frases largas y cortas: "latina gift", "funny latina shirt", "hispanic heritage shirt", "gift for latina", etc.</div>
            </div>
          </div>
          <div class="step">
            <div class="step-num">📸</div>
            <div class="step-content">
              <div class="step-title">Fotos del producto</div>
              <div class="step-desc">Printful genera mockups gratis con modelos reales. Usá al menos 5 fotos: frente, espalda, detalle, lifestyle. La primera foto es la más importante.</div>
            </div>
          </div>
          <div class="step">
            <div class="step-num">💲</div>
            <div class="step-content">
              <div class="step-title">Precio correcto</div>
              <div class="step-desc">No compitas por precio. Una remera a $18 parece de mala calidad. A $25-$28 convierte mejor. El comprador de Etsy valora lo artesanal y paga más.</div>
            </div>
          </div>
          <div class="step">
            <div class="step-num">⭐</div>
            <div class="step-content">
              <div class="step-title">Conseguí las primeras reseñas</div>
              <div class="step-desc">Sin reseñas, Etsy no te muestra. Primeras ventas: vendé a amigos/familiares con descuento y pediles reseña. O hacé un listing de $1 para acumular reviews rápido.</div>
            </div>
          </div>
        </div>

        <div class="separator"></div>

        <div class="card-title" style="font-size:18px;margin-bottom:12px">PALABRAS CLAVE QUE FUNCIONAN</div>
        <div class="tag-row">
          <span class="tag">latina t-shirt</span>
          <span class="tag">funny mom shirt</span>
          <span class="tag">motivational gift</span>
          <span class="tag">boss lady shirt</span>
          <span class="tag">gym motivation tee</span>
          <span class="tag">nurse gift idea</span>
          <span class="tag">teacher appreciation</span>
          <span class="tag">entrepreneur shirt</span>
          <span class="tag">girl boss mug</span>
          <span class="tag">manifest shirt</span>
          <span class="tag">hustle tshirt</span>
          <span class="tag">self love gift</span>
        </div>
      </div>
    </div>

    <!-- PAGE: REDES -->
    <div class="page" id="page-redes">
      <div class="card">
        <div class="card-header">
          <div class="card-title">ESTRATEGIA EN REDES</div>
          <span class="card-badge badge-green">ORGÁNICO</span>
        </div>

        <div class="tools-grid" style="margin-bottom:24px">
          <div class="tool-card" style="border-color:rgba(0,255,135,0.4)">
            <div class="tool-icon">🎵</div>
            <div class="tool-name">TikTok</div>
            <div class="tool-desc">El más poderoso. Alcance orgánico enorme sin seguidores previos. Un video viral = miles de visitas a Etsy.</div>
            <div class="tool-cost">⭐ Prioridad #1</div>
          </div>
          <div class="tool-card" style="border-color:rgba(0,255,135,0.4)">
            <div class="tool-icon">📌</div>
            <div class="tool-name">Pinterest</div>
            <div class="tool-desc">El más subestimado. Tráfico comprador directo a Etsy. Un pin puede traer visitas durante años.</div>
            <div class="tool-cost">⭐ Prioridad #2</div>
          </div>
          <div class="tool-card">
            <div class="tool-icon">📸</div>
            <div class="tool-name">Instagram</div>
            <div class="tool-desc">Reels + Stories. Link en bio a tu tienda. Construye comunidad a largo plazo.</div>
            <div class="tool-cost">✅ Prioridad #3</div>
          </div>
          <div class="tool-card">
            <div class="tool-icon">👥</div>
            <div class="tool-name">Facebook</div>
            <div class="tool-desc">Tus páginas de 26K pueden mandar tráfico inicial. Ideal para el arranque.</div>
            <div class="tool-cost">✅ Ya lo tenés</div>
          </div>
        </div>

        <div class="card-title" style="font-size:18px;margin-bottom:16px">ESTRUCTURA DE UN VIDEO QUE CONVIERTE</div>
        <div class="step-list">
          <div class="step">
            <div class="step-num">0s</div>
            <div class="step-content">
              <div class="step-title">Hook (primeros 2 segundos)</div>
              <div class="step-desc"><em style="color:var(--accent)">"Si sos latina y vivís afuera, esto es para vos 🔥"</em> — Tiene que detener el scroll inmediatamente.</div>
            </div>
          </div>
          <div class="step">
            <div class="step-num">3s</div>
            <div class="step-content">
              <div class="step-title">Mostrás el producto</div>
              <div class="step-desc">Mockup de la remera girando, con la frase bien visible. Música de fondo motivacional.</div>
            </div>
          </div>
          <div class="step">
            <div class="step-num">10s</div>
            <div class="step-content">
              <div class="step-title">CTA claro</div>
              <div class="step-desc"><em style="color:var(--accent)">"Link en bio para conseguir el tuyo 🛒"</em> — Simple, directo, sin rodeos.</div>
            </div>
          </div>
        </div>

        <div class="info-box">
          <strong>💡 El truco del contenido dual:</strong> Cada diseño que creás es a la vez un <strong>producto en Etsy</strong> y un <strong>post para redes</strong>. No estás haciendo doble trabajo, estás maximizando cada diseño.
        </div>
      </div>
    </div>

    <!-- PAGE: ADS -->
    <div class="page" id="page-ads">
      <div class="card">
        <div class="card-header">
          <div class="card-title">PUBLICIDAD PAGA</div>
          <span class="card-badge badge-orange">META ADS</span>
        </div>

        <div class="info-box" style="margin-bottom:20px">
          <strong>⚠️ Regla de oro:</strong> Nunca pongas pauta a un producto que no probaste orgánico primero. Primero validás gratis, después escalás con dinero.
        </div>

        <div class="step-list">
          <div class="step">
            <div class="step-num">1</div>
            <div class="step-content">
              <div class="step-title">Pagá los ads con Payoneer</div>
              <div class="step-desc">Usás la tarjeta Payoneer para pagar Meta Ads. Evitás el problema de tarjetas argentinas que Meta rechaza. Los dólares de Etsy financian tus ads.</div>
            </div>
          </div>
          <div class="step">
            <div class="step-num">2</div>
            <div class="step-content">
              <div class="step-title">Segmentación exacta</div>
              <div class="step-desc"><strong>País:</strong> EEUU (Miami, NY, LA) + España<br><strong>Idioma:</strong> Español<br><strong>Intereses:</strong> según tu nicho (fitness, maternidad, latinas)<br><strong>Edad:</strong> 25-45 mujeres principalmente</div>
            </div>
          </div>
          <div class="step">
            <div class="step-num">3</div>
            <div class="step-content">
              <div class="step-title">Presupuesto de testeo</div>
              <div class="step-desc">Arrancá con <strong style="color:var(--accent)">$3-5 USD/día</strong> por 7 días. Si el ROAS (retorno) es mayor a 2x, escalás. Si no, cambiás el diseño o la audiencia.</div>
            </div>
          </div>
        </div>

        <div class="separator"></div>
        <div class="calc-grid">
          <div class="metric-card">
            <div class="metric-icon">📊</div>
            <div class="metric-value" style="font-size:28px">$3/día</div>
            <div class="metric-label">Para testear</div>
          </div>
          <div class="metric-card">
            <div class="metric-icon">🎯</div>
            <div class="metric-value" style="font-size:28px">3-5%</div>
            <div class="metric-label">CTR objetivo</div>
          </div>
          <div class="metric-card">
            <div class="metric-icon">💰</div>
            <div class="metric-value" style="font-size:28px">3-8x</div>
            <div class="metric-label">ROAS objetivo</div>
          </div>
          <div class="metric-card">
            <div class="metric-icon">📅</div>
            <div class="metric-value" style="font-size:28px">7 días</div>
            <div class="metric-label">Tiempo de test</div>
          </div>
        </div>
      </div>
    </div>

    <!-- PAGE: CALCULADORA -->
    <div class="page" id="page-calc">
      <div class="card">
        <div class="card-header">
          <div class="card-title">CALCULADORA DE GANANCIAS</div>
          <span class="card-badge badge-gold">USD + ARS</span>
        </div>

        <div class="calc-grid">
          <div class="calc-field">
            <label>Productos en tu tienda</label>
            <input type="number" id="calcProductos" value="30" min="1" oninput="calcular()">
          </div>
          <div class="calc-field">
            <label>% de conversión Etsy</label>
            <input type="number" id="calcConversion" value="1.5" min="0.1" step="0.1" oninput="calcular()">
          </div>
          <div class="calc-field">
            <label>Visitas mensuales estimadas</label>
            <input type="number" id="calcVisitas" value="500" min="10" oninput="calcular()">
          </div>
          <div class="calc-field">
            <label>Ganancia promedio por venta (USD)</label>
            <input type="number" id="calcGanancia" value="12" min="1" oninput="calcular()">
          </div>
        </div>

        <div class="calc-result" id="calcResult">
          <div class="calc-metric">
            <div class="calc-metric-label">VENTAS/MES</div>
            <div class="calc-metric-value" id="resVentas">8</div>
            <div class="calc-metric-sub">unidades</div>
          </div>
          <div class="calc-metric">
            <div class="calc-metric-label">GANANCIA USD</div>
            <div class="calc-metric-value" id="resUSD">$96</div>
            <div class="calc-metric-sub">por mes</div>
          </div>
          <div class="calc-metric">
            <div class="calc-metric-label">EN PESOS 🇦🇷</div>
            <div class="calc-metric-value" id="resARS">$115K</div>
            <div class="calc-metric-sub">aprox blue</div>
          </div>
        </div>

        <div class="info-box" style="margin-top:16px">
          <strong>📈 Proyección a 90 días:</strong> Con consistencia (5 diseños nuevos por semana), tus visitas crecen orgánicamente por el algoritmo de Etsy. A los 3 meses podés tener 100+ productos y 2.000-3.000 visitas mensuales sin pagar ads.
        </div>
      </div>
    </div>

    <!-- PAGE: PLAN -->
    <div class="page" id="page-plan">
      <div class="card">
        <div class="card-header">
          <div class="card-title">PLAN 90 DÍAS</div>
          <span class="card-badge badge-green">PASO A PASO</span>
        </div>

        <div class="timeline">
          <div class="timeline-item active">
            <div class="timeline-dot"></div>
            <div class="timeline-week">SEMANA 1-2</div>
            <div class="timeline-title">Setup + Primeros diseños</div>
            <div class="timeline-tasks">
              ✅ Crear cuentas: Payoneer, Printful, Etsy, Canva<br>
              ✅ Conectar Printful con Etsy<br>
              ✅ Elegir 2-3 sub-nichos de motivación<br>
              ✅ Generar 20 frases con IA por nicho<br>
              ✅ Diseñar 15 productos en Canva<br>
              ✅ Subir productos a Etsy con títulos y tags optimizados
            </div>
          </div>
          <div class="timeline-item">
            <div class="timeline-dot"></div>
            <div class="timeline-week">SEMANA 3-4</div>
            <div class="timeline-title">Lanzamiento en redes</div>
            <div class="timeline-tasks">
              📱 Crear cuenta TikTok e Instagram para la marca<br>
              📌 Crear perfil en Pinterest<br>
              🎬 Publicar 1 video por día en TikTok<br>
              📸 3 posts por semana en Instagram<br>
              📌 5 pins por día en Pinterest<br>
              📢 Publicar en tus páginas de Facebook existentes
            </div>
          </div>
          <div class="timeline-item">
            <div class="timeline-dot"></div>
            <div class="timeline-week">MES 2</div>
            <div class="timeline-title">Optimizar y escalar orgánico</div>
            <div class="timeline-tasks">
              📊 Analizar qué diseños tuvieron más interacción<br>
              🎯 Crear 20 variaciones del diseño ganador<br>
              💰 Primeras ventas → pedirle reseña al comprador<br>
              📈 Subir a 40-60 productos totales en Etsy<br>
              🔄 Mantener ritmo: 5 nuevos productos por semana
            </div>
          </div>
          <div class="timeline-item">
            <div class="timeline-dot"></div>
            <div class="timeline-week">MES 3</div>
            <div class="timeline-title">Pauta paga + escala</div>
            <div class="timeline-tasks">
              💳 Invertir $3-5/día en Meta Ads con Payoneer<br>
              🎯 Apuntar a latinos en EEUU + España<br>
              📊 Testear 3 creativos distintos durante 7 días<br>
              🔥 Escalar el que mejor ROAS tenga<br>
              🏪 Tener 80-100 productos en Etsy<br>
              💰 Objetivo: $400-$800 USD mensuales
            </div>
          </div>
        </div>

        <div class="separator"></div>

        <div class="card-title" style="font-size:18px;margin-bottom:16px">PROYECCIÓN REALISTA</div>
        <div class="metrics-row">
          <div class="metric-card">
            <div class="metric-icon">📅</div>
            <div class="metric-value" style="font-size:24px">MES 1</div>
            <div class="metric-label">$50–$150 USD</div>
          </div>
          <div class="metric-card">
            <div class="metric-icon">📅</div>
            <div class="metric-value" style="font-size:24px">MES 2</div>
            <div class="metric-label">$200–$400 USD</div>
          </div>
          <div class="metric-card">
            <div class="metric-icon">📅</div>
            <div class="metric-value" style="font-size:24px">MES 3</div>
            <div class="metric-label">$500–$800 USD</div>
          </div>
          <div class="metric-card">
            <div class="metric-icon">🚀</div>
            <div class="metric-value" style="font-size:24px">MES 6</div>
            <div class="metric-label">$1.000–$2.000 USD</div>
          </div>
        </div>
      </div>
    </div>

    <!-- PAGE: TERROR -->
    <div class="page" id="page-terror">
      <div class="hero" style="background: linear-gradient(135deg, #1a0a0a 0%, #0a0a0a 50%, #0f0a1a 100%);">
        <div class="hero-tag" style="color:#ff4444">💀 Tu activo más poderoso</div>
        <div class="hero-title">NICHO<br><span style="color:#ff4444">TERROR</span></div>
        <div class="hero-desc">230K seguidores hispanohablantes de 30-45 años con poder adquisitivo. Una audiencia tribal que paga por identificarse con su pasión.</div>
        <div class="hero-stats">
          <div><div class="hero-stat-value" style="color:#ff4444">230K</div><div class="hero-stat-label">Facebook</div></div>
          <div><div class="hero-stat-value" style="color:#ff4444">20K</div><div class="hero-stat-label">TikTok total</div></div>
          <div><div class="hero-stat-value" style="color:#ff4444">8K</div><div class="hero-stat-label">YouTube</div></div>
        </div>
      </div>

      <div class="card" style="border-color:rgba(255,68,68,0.2)">
        <div class="card-header">
          <div class="card-title">POR QUÉ TERROR VENDE</div>
          <span class="card-badge" style="background:rgba(255,68,68,0.15);color:#ff6b6b;border:1px solid rgba(255,68,68,0.3)">TRIBU</span>
        </div>
        <div class="tools-grid">
          <div class="tool-card" style="border-color:rgba(255,68,68,0.3)">
            <div class="tool-icon">🧠</div>
            <div class="tool-name">Identidad tribal</div>
            <div class="tool-desc">Los fanáticos del terror se definen por su nicho. Compran merchandise para mostrarlo al mundo.</div>
          </div>
          <div class="tool-card" style="border-color:rgba(255,68,68,0.3)">
            <div class="tool-icon">💸</div>
            <div class="tool-name">30-45 años paga</div>
            <div class="tool-desc">No son adolescentes sin plata. Son adultos con trabajo que compran sin pensarlo dos veces.</div>
          </div>
          <div class="tool-card" style="border-color:rgba(255,68,68,0.3)">
            <div class="tool-icon">📅</div>
            <div class="tool-name">Halloween todo el año</div>
            <div class="tool-desc">A diferencia de otros nichos estacionales, el fanático del terror compra los 365 días.</div>
          </div>
          <div class="tool-card" style="border-color:rgba(255,68,68,0.3)">
            <div class="tool-icon">🌍</div>
            <div class="tool-name">Mercado global</div>
            <div class="tool-desc">Terror en español llega a EEUU, México, España, Argentina, Colombia. Un nicho enorme sin explotar en Etsy.</div>
          </div>
        </div>
      </div>

      <div class="card" style="border-color:rgba(255,68,68,0.2)">
        <div class="card-header">
          <div class="card-title">PRODUCTOS ESTRELLA EN TERROR</div>
          <span class="card-badge" style="background:rgba(255,68,68,0.15);color:#ff6b6b;border:1px solid rgba(255,68,68,0.3)">TOP</span>
        </div>
        <div class="tools-grid">
          <div class="tool-card"><div class="tool-icon">👕</div><div class="tool-name">Remeras</div><div class="tool-desc">Frases de horror + estética gótica/oscura</div><div class="tool-cost" style="color:#ff6b6b">$13 ganancia</div></div>
          <div class="tool-card"><div class="tool-icon">☕</div><div class="tool-name">Tazas</div><div class="tool-desc">"Necesito café para sobrevivir a los humanos" — se viral fácil</div><div class="tool-cost" style="color:#ff6b6b">$9 ganancia</div></div>
          <div class="tool-card"><div class="tool-icon">🖼️</div><div class="tool-name">Posters retro</div><div class="tool-desc">Estilo afiche de película de terror clásica. Muy buscado en Etsy</div><div class="tool-cost" style="color:#ff6b6b">$13 ganancia</div></div>
          <div class="tool-card"><div class="tool-icon">🛋️</div><div class="tool-name">Almohadas</div><div class="tool-desc">Caras de terror, muy viral en redes. Alto ticket</div><div class="tool-cost" style="color:#ff6b6b">$15 ganancia</div></div>
          <div class="tool-card"><div class="tool-icon">🎒</div><div class="tool-name">Tote bag</div><div class="tool-desc">Estética gótica, calaveras. Nicho mujeres 25-40</div><div class="tool-cost" style="color:#ff6b6b">$10 ganancia</div></div>
          <div class="tool-card"><div class="tool-icon">📱</div><div class="tool-name">Fundas celular</div><div class="tool-desc">Ticket bajo, volumen alto. Fácil de diseñar</div><div class="tool-cost" style="color:#ff6b6b">$7 ganancia</div></div>
        </div>
        <div class="info-box" style="margin-top:16px;background:rgba(255,68,68,0.06);border-color:rgba(255,68,68,0.2)">
          <strong style="color:#ff6b6b">⚠️ Importante:</strong> No uses imágenes de películas con copyright (Freddy, Jason, etc.). Sí podés usar frases genéricas de horror, estética gótica, calaveras, y referencias que no estén registradas.
        </div>
      </div>
    </div>

    <!-- PAGE: TERROR NICHOS -->
    <div class="page" id="page-terror-nichos">
      <div class="card" style="border-color:rgba(255,68,68,0.2)">
        <div class="card-header">
          <div class="card-title">SUB-NICHOS DE TERROR</div>
          <span class="card-badge" style="background:rgba(255,68,68,0.15);color:#ff6b6b;border:1px solid rgba(255,68,68,0.3)">ESPECIFICIDAD</span>
        </div>
        <p style="font-size:14px;color:var(--text-muted);margin-bottom:20px">Cuanto más específico el sub-nicho, menos competencia en Etsy y mayor identificación del comprador.</p>
        <div class="tools-grid">
          <div class="tool-card" style="border-color:rgba(255,68,68,0.4)">
            <div class="tool-icon">🎬</div>
            <div class="tool-name">Horror clásico</div>
            <div class="tool-desc">Frases y estética de los 80s/90s. Sin usar logos con copyright, solo referencias culturales.</div>
            <div class="tool-cost" style="color:#ff6b6b">🔥 Altísima demanda</div>
          </div>
          <div class="tool-card" style="border-color:rgba(255,68,68,0.4)">
            <div class="tool-icon">🔍</div>
            <div class="tool-name">True Crime</div>
            <div class="tool-desc">Enorme en mujeres 30-45. "Escucho true crime mientras cocino". Nicho de culto.</div>
            <div class="tool-cost" style="color:#ff6b6b">🔥 Altísima demanda</div>
          </div>
          <div class="tool-card" style="border-color:rgba(255,68,68,0.4)">
            <div class="tool-icon">🌹</div>
            <div class="tool-name">Terror gótico</div>
            <div class="tool-desc">Calaveras, rosas negras, luna llena, brujas. Muy visual, funciona perfecto en posters y remeras.</div>
            <div class="tool-cost" style="color:#ff6b6b">🔥 Alta demanda</div>
          </div>
          <div class="tool-card">
            <div class="tool-icon">😂</div>
            <div class="tool-name">Humor negro</div>
            <div class="tool-desc">"Soy un monstruo antes del café". Combina terror con humor cotidiano. Muy viral.</div>
            <div class="tool-cost" style="color:var(--accent)">✅ Buena demanda</div>
          </div>
          <div class="tool-card">
            <div class="tool-icon">👻</div>
            <div class="tool-name">Halloween permanente</div>
            <div class="tool-desc">Gente que vive en modo Halloween todo el año. Tu cliente ideal. Compra constantemente.</div>
            <div class="tool-cost" style="color:var(--accent)">✅ Buena demanda</div>
          </div>
          <div class="tool-card">
            <div class="tool-icon">🧛</div>
            <div class="tool-name">Terror latino</div>
            <div class="tool-desc">Leyendas latinoamericanas: La Llorona, el Coco, duendes. Nicho único con poca competencia.</div>
            <div class="tool-cost" style="color:var(--accent3)">⭐ Nicho libre</div>
          </div>
          <div class="tool-card">
            <div class="tool-icon">📚</div>
            <div class="tool-name">Bookish horror</div>
            <div class="tool-desc">Lectores de terror. "I read horror for fun". Comunidad muy activa que compra mucho.</div>
            <div class="tool-cost" style="color:var(--accent)">✅ Buena demanda</div>
          </div>
          <div class="tool-card">
            <div class="tool-icon">🎃</div>
            <div class="tool-name">Spooky season</div>
            <div class="tool-desc">Estética otoñal + terror. Muy popular en EEUU de agosto a noviembre. Pico de ventas enorme.</div>
            <div class="tool-cost" style="color:var(--accent)">✅ Estacional fuerte</div>
          </div>
        </div>

        <div class="separator"></div>
        <div class="card-title" style="font-size:18px;margin-bottom:12px">FRASES QUE FUNCIONAN EN TERROR</div>
        <div class="tag-row">
          <span class="tag">Horror all day every day</span>
          <span class="tag">I pause my true crime for this</span>
          <span class="tag">Spooky vibes only</span>
          <span class="tag">Serial killer fan club</span>
          <span class="tag">Living my best haunted life</span>
          <span class="tag">Soy del terror y del café</span>
          <span class="tag">La Llorona me crio</span>
          <span class="tag">Born to be spooky</span>
          <span class="tag">Sleep is for the living</span>
          <span class="tag">Horror movie enthusiast</span>
        </div>
      </div>
    </div>

    <!-- PAGE: TERROR REDES -->
    <div class="page" id="page-terror-redes">
      <div class="card" style="border-color:rgba(255,68,68,0.2)">
        <div class="card-header">
          <div class="card-title">TUS 230K — ESTRATEGIA</div>
          <span class="card-badge" style="background:rgba(255,68,68,0.15);color:#ff6b6b;border:1px solid rgba(255,68,68,0.3)">AUDIENCIA PROPIA</span>
        </div>
        <p style="font-size:14px;color:var(--text-muted);margin-bottom:20px">Tenés algo que la mayoría de vendedores de Etsy no tiene: una audiencia que ya confía en vos. Esto vale muchísimo.</p>

        <div class="step-list">
          <div class="step" style="border-color:rgba(255,68,68,0.2)">
            <div class="step-num" style="background:rgba(255,68,68,0.2);color:#ff6b6b">FB</div>
            <div class="step-content">
              <div class="step-title">Facebook 230K — Lanzamiento de tienda</div>
              <div class="step-desc">Publicá un post presentando tu tienda Etsy con foto del producto más impactante. Texto: <em style="color:#ff9999">"Después de tanto pedido, finalmente abrí la tienda 🖤 Link en comentarios"</em>. Con 230K aunque llegue al 3%, son 7.000 personas viendo tu producto el primer día.</div>
            </div>
          </div>
          <div class="step" style="border-color:rgba(255,68,68,0.2)">
            <div class="step-num" style="background:rgba(255,68,68,0.2);color:#ff6b6b">TT</div>
            <div class="step-content">
              <div class="step-title">TikTok 12K + 8K — Videos de producto</div>
              <div class="step-desc">Mostrás el proceso de diseño o el producto final con música de terror de fondo. El algoritmo de TikTok puede explotar un video con poco seguidores si el contenido engancha con el nicho. Publicá 1 video diario de 15-30 segundos.</div>
            </div>
          </div>
          <div class="step" style="border-color:rgba(255,68,68,0.2)">
            <div class="step-num" style="background:rgba(255,68,68,0.2);color:#ff6b6b">YT</div>
            <div class="step-content">
              <div class="step-title">YouTube 8K — Link en descripción</div>
              <div class="step-desc">Cada video que subas de acá en adelante lleva el link de tu Etsy en la descripción. Los videos acumulan vistas con el tiempo = tráfico pasivo continuo sin hacer nada extra.</div>
            </div>
          </div>
          <div class="step" style="border-color:rgba(255,68,68,0.2)">
            <div class="step-num" style="background:rgba(255,68,68,0.2);color:#ff6b6b">📌</div>
            <div class="step-content">
              <div class="step-title">Pinterest — El más subestimado</div>
              <div class="step-desc">El terror gótico y Halloween funcionan increíblemente bien en Pinterest. Los pines de horror tienen vida útil de meses o años. Un pin viral de remera gótica puede traerte ventas durante toda la temporada.</div>
            </div>
          </div>
        </div>

        <div class="separator"></div>
        <div class="card-title" style="font-size:18px;margin-bottom:16px">CALENDARIO DE CONTENIDO SEMANAL</div>
        <div class="step-list">
          <div class="step"><div class="step-num">LUN</div><div class="step-content"><div class="step-title">Nuevo producto en Etsy + post Facebook</div><div class="step-desc">Presentación del producto con foto mockup + frase de terror</div></div></div>
          <div class="step"><div class="step-num">MIÉ</div><div class="step-content"><div class="step-title">Video TikTok — "Behind the scenes"</div><div class="step-desc">Mostrar cómo diseñaste el producto con Canva + música de terror</div></div></div>
          <div class="step"><div class="step-num">VIE</div><div class="step-content"><div class="step-title">Post de contenido + CTA sutil</div><div class="step-desc">Contenido de terror normal (como siempre) + al final mencionar la tienda</div></div></div>
          <div class="step"><div class="step-num">SAB</div><div class="step-content"><div class="step-title">Pin en Pinterest + Reel Instagram</div><div class="step-desc">Mismo contenido del video TikTok reutilizado en otras plataformas</div></div></div>
        </div>

        <div class="info-box" style="background:rgba(255,68,68,0.06);border-color:rgba(255,68,68,0.2);margin-top:16px">
          <strong style="color:#ff6b6b">🔑 Clave:</strong> No convertirte en una cuenta de ventas. El 80% del contenido sigue siendo terror puro como siempre. Solo el 20% es promoción de productos. Así mantenés la confianza de tu audiencia y no ahuyentás seguidores.
        </div>
      </div>
    </div>

    <!-- PAGE: MOTIVACION -->
    <div class="page" id="page-motiv">
      <div class="hero" style="background: linear-gradient(135deg, #0a1020 0%, #0a0a0a 50%, #100a1a 100%);">
        <div class="hero-tag" style="color:#a78bfa">💪 Segundo negocio en paralelo</div>
        <div class="hero-title">NICHO<br><span style="color:#a78bfa">MOTIVACIÓN</span></div>
        <div class="hero-desc">Construís audiencia nueva desde cero en TikTok e Instagram. Mercado global en inglés. Mujeres 25-45 con alto poder adquisitivo que compran mucho en Etsy.</div>
        <div class="hero-stats">
          <div><div class="hero-stat-value" style="color:#a78bfa">MES 2</div><div class="hero-stat-label">Cuando lanzarlo</div></div>
          <div><div class="hero-stat-value" style="color:#a78bfa">EN USD</div><div class="hero-stat-label">Mercado inglés</div></div>
          <div><div class="hero-stat-value" style="color:#a78bfa">2da</div><div class="hero-stat-label">Tienda Etsy</div></div>
        </div>
      </div>

      <div class="card" style="border-color:rgba(167,139,250,0.2)">
        <div class="card-header">
          <div class="card-title">DOS TIENDAS, UNA ESTRATEGIA</div>
          <span class="card-badge" style="background:rgba(167,139,250,0.15);color:#a78bfa;border:1px solid rgba(167,139,250,0.3)">PARALELO</span>
        </div>
        <div class="tools-grid">
          <div class="tool-card" style="border-color:rgba(255,68,68,0.3)">
            <div class="tool-icon">💀</div>
            <div class="tool-name">Tienda Terror</div>
            <div class="tool-desc">Arrancás esta semana. Audiencia propia. Resultados rápidos. Español + inglés.</div>
            <div class="tool-cost" style="color:#ff6b6b">⚡ Arrancá YA</div>
          </div>
          <div class="tool-card" style="border-color:rgba(167,139,250,0.3)">
            <div class="tool-icon">🌟</div>
            <div class="tool-name">Tienda Motivación</div>
            <div class="tool-desc">Lanzás en el mes 2. Audiencia nueva desde cero. Mercado global en inglés.</div>
            <div class="tool-cost" style="color:#a78bfa">📅 Mes 2</div>
          </div>
        </div>

        <div class="separator"></div>
        <div class="card-title" style="font-size:18px;margin-bottom:16px">SUB-NICHOS QUE MÁS VENDEN</div>
        <div class="tools-grid">
          <div class="tool-card" style="border-color:rgba(167,139,250,0.3)"><div class="tool-icon">👩‍💼</div><div class="tool-name">Latinas en EEUU</div><div class="tool-desc">60M de latinos con poder adquisitivo que extrañan su cultura</div><div class="tool-cost" style="color:#a78bfa">🔥 Top</div></div>
          <div class="tool-card" style="border-color:rgba(167,139,250,0.3)"><div class="tool-icon">👩‍🍼</div><div class="tool-name">Mamás emprendedoras</div><div class="tool-desc">Compran mucho en Etsy, alta identificación con frases</div><div class="tool-cost" style="color:#a78bfa">🔥 Top</div></div>
          <div class="tool-card"><div class="tool-icon">🏋️</div><div class="tool-name">Fitness</div><div class="tool-desc">Nicho enorme, compran remeras y tazas constantemente</div><div class="tool-cost" style="color:var(--accent)">✅ Alto</div></div>
          <div class="tool-card"><div class="tool-icon">💼</div><div class="tool-name">Emprendedores</div><div class="tool-desc">Frases de mentalidad y negocios. Buenas conversiones</div><div class="tool-cost" style="color:var(--accent)">✅ Alto</div></div>
        </div>
      </div>

      <div class="card" style="border-color:rgba(167,139,250,0.2)">
        <div class="card-header">
          <div class="card-title">GENERADOR DE FRASES — MOTIVACIÓN</div>
          <span class="card-badge" style="background:rgba(167,139,250,0.15);color:#a78bfa;border:1px solid rgba(167,139,250,0.3)">IA</span>
        </div>
        <div class="calc-grid">
          <div class="calc-field">
            <label>Sub-nicho</label>
            <select id="motivNicho">
              <option value="latinas">Latinas en EEUU</option>
              <option value="mamas">Mamás emprendedoras</option>
              <option value="fitness">Fitness & Gym</option>
              <option value="emprendedores">Emprendedores</option>
              <option value="enfermeras">Enfermeras</option>
              <option value="maestras">Maestras</option>
            </select>
          </div>
          <div class="calc-field">
            <label>Idioma</label>
            <select id="motivIdioma">
              <option value="ingles">Inglés (más ventas)</option>
              <option value="espanol">Español</option>
              <option value="ambos">Ambos</option>
            </select>
          </div>
        </div>
        <button class="btn btn-primary" onclick="generateMotivPhrases()" style="font-size:14px;padding:12px 24px;background:#a78bfa;color:#000">
          ✨ Generar frases motivacionales
        </button>
        <div class="ai-box" id="motivPhraseOutput">
          <div style="color:var(--text-muted);font-size:13px">Las frases aparecerán acá.</div>
        </div>
      </div>
    </div>

  </div>
</main>

<script>
const pages = {
  'overview': 'RESUMEN DEL NEGOCIO',
  'setup': 'CUENTAS A CREAR',
  'nicho': 'ELEGIR NICHO',
  'frases': 'GENERADOR DE FRASES',
  'productos': 'QUÉ PRODUCTOS VENDER',
  'etsy': 'OPTIMIZAR ETSY',
  'redes': 'ESTRATEGIA EN REDES',
  'ads': 'PUBLICIDAD PAGA',
  'calc': 'CALCULADORA',
  'plan': 'PLAN 90 DÍAS',
  'terror': 'NICHO TERROR — RESUMEN',
  'terror-nichos': 'SUB-NICHOS DE TERROR',
  'terror-redes': 'TUS 230K — ESTRATEGIA',
  'motiv': 'NICHO MOTIVACIÓN'
};

let completedSteps = {setup: [], nicho: []};
let currentPage = 'overview';

function showPage(id) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
  document.getElementById('page-' + id).classList.add('active');
  document.getElementById('pageTitle').textContent = pages[id];
  currentPage = id;
  document.querySelectorAll('.nav-item').forEach(n => {
    if (n.getAttribute('onclick') && n.getAttribute('onclick').includes("'" + id + "'")) {
      n.classList.add('active');
    }
  });
}

function toggleStep(el, section, idx) {
  el.classList.toggle('done');
  if (!completedSteps[section]) completedSteps[section] = [];
  const pos = completedSteps[section].indexOf(idx);
  if (pos === -1) completedSteps[section].push(idx);
  else completedSteps[section].splice(pos, 1);
  updateProgress();
}

function updateProgress() {
  const total = 5 + 3;
  let done = 0;
  Object.values(completedSteps).forEach(arr => done += arr.length);
  const pct = Math.round((done / total) * 100);
  document.getElementById('progressFill').style.width = pct + '%';
  document.getElementById('progressPct').textContent = pct + '% completado';
  if (completedSteps.setup && completedSteps.setup.length === 5) {
    document.getElementById('check-setup').textContent = '✓';
  }
}

function switchTab(el, tabId) {
  el.closest('.card').querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  el.classList.add('active');
  ['nichos-recomendados', 'nichos-todos', 'nichos-evitar'].forEach(id => {
    const el2 = document.getElementById(id);
    if (el2) el2.style.display = id === tabId ? 'block' : 'none';
  });
}

function calcular() {
  const productos = parseFloat(document.getElementById('calcProductos').value) || 0;
  const conversion = parseFloat(document.getElementById('calcConversion').value) || 0;
  const visitas = parseFloat(document.getElementById('calcVisitas').value) || 0;
  const ganancia = parseFloat(document.getElementById('calcGanancia').value) || 0;
  const ventas = Math.round(visitas * (conversion / 100));
  const usd = ventas * ganancia;
  const ars = usd * 1200;
  document.getElementById('resVentas').textContent = ventas;
  document.getElementById('resUSD').textContent = '$' + usd.toLocaleString();
  document.getElementById('resARS').textContent = '$' + Math.round(ars/1000) + 'K';
}

async function generatePhrases() {
  const nicho = document.getElementById('phraseNicho').value;
  const idioma = document.getElementById('phraseIdioma').value;
  const output = document.getElementById('phraseOutput');

  const nichoLabels = {
    latinas: 'Latinas viviendo en EEUU',
    mamas: 'Mamás emprendedoras',
    fitness: 'Personas que van al gimnasio y aman el fitness',
    enfermeras: 'Enfermeras y personal de salud',
    maestras: 'Maestras y profesoras',
    emprendedores: 'Emprendedores y dueños de negocios'
  };

  const idiomaInstruccion = idioma === 'ingles' ? 'en inglés' : idioma === 'espanol' ? 'en español' : 'en inglés y español (intercalados)';

  output.innerHTML = `<div class="ai-loading">Generando con IA <div class="dot-pulse"><span></span><span></span><span></span></div></div>`;

  try {
    const response = await fetch("https://api.anthropic.com/v1/messages", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        model: "claude-sonnet-4-20250514",
        max_tokens: 1000,
        messages: [{
          role: "user",
          content: `Generá exactamente 12 frases cortas y originales para estampar en remeras, tazas y posters para el nicho: ${nichoLabels[nicho]}. Las frases deben ser ${idiomaInstruccion}. Deben ser motivacionales, con identidad de grupo, originales (no clichés conocidos), y con máximo 8 palabras cada una. Respondé SOLO con las 12 frases numeradas, una por línea, sin explicaciones ni comentarios.`
        }]
      })
    });

    const data = await response.json();
    const text = data.content[0].text;
    const lines = text.split('\n').filter(l => l.trim());

    let html = '<div class="phrase-grid">';
    lines.forEach(line => {
      const frase = line.replace(/^\d+[\.\-\)]\s*/, '').trim();
      if (frase) {
        html += `<div class="phrase-item">
          <span class="phrase-text">${frase}</span>
          <button class="phrase-copy" onclick="copyPhrase(this, '${frase.replace(/'/g, "\\'")}')">Copiar</button>
        </div>`;
      }
    });
    html += '</div>';
    output.innerHTML = html;
  } catch (e) {
    output.innerHTML = `<div style="color:var(--accent2)">Error al generar. Intentá de nuevo.</div>`;
  }
}

function copyPhrase(btn, text) {
  navigator.clipboard.writeText(text).then(() => {
    btn.textContent = '✓ Copiado';
    btn.classList.add('copied');
    setTimeout(() => { btn.textContent = 'Copiar'; btn.classList.remove('copied'); }, 2000);
  });
}

async function generateMotivPhrases() {
  const nicho = document.getElementById('motivNicho').value;
  const idioma = document.getElementById('motivIdioma').value;
  const output = document.getElementById('motivPhraseOutput');

  const nichoLabels = {
    latinas: 'Latinas viviendo en EEUU',
    mamas: 'Mamás emprendedoras',
    fitness: 'Personas apasionadas por el fitness y el gym',
    emprendedores: 'Emprendedores y dueños de negocios',
    enfermeras: 'Enfermeras y personal de salud',
    maestras: 'Maestras y profesoras'
  };

  const idiomaInstruccion = idioma === 'ingles' ? 'en inglés' : idioma === 'espanol' ? 'en español' : 'en inglés y español intercalados';

  output.innerHTML = `<div class="ai-loading">Generando con IA <div class="dot-pulse"><span></span><span></span><span></span></div></div>`;

  try {
    const response = await fetch("https://api.anthropic.com/v1/messages", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        model: "claude-sonnet-4-20250514",
        max_tokens: 1000,
        messages: [{
          role: "user",
          content: `Generá exactamente 12 frases cortas y originales para estampar en remeras, tazas y posters para el nicho de motivación enfocado en: ${nichoLabels[nicho]}. Las frases deben ser ${idiomaInstruccion}. Deben ser motivacionales con identidad de grupo, originales (nada de clichés conocidos), máximo 8 palabras cada una, que conecten emocionalmente con el grupo y tengan gancho para comprar. Respondé SOLO con las 12 frases numeradas, una por línea, sin explicaciones.`
        }]
      })
    });
    const data = await response.json();
    const text = data.content[0].text;
    const lines = text.split('\n').filter(l => l.trim());
    let html = '<div class="phrase-grid">';
    lines.forEach(line => {
      const frase = line.replace(/^\d+[\.\-\)]\s*/, '').trim();
      if (frase) {
        html += `<div class="phrase-item"><span class="phrase-text">${frase}</span><button class="phrase-copy" onclick="copyPhrase(this, '${frase.replace(/'/g, "\\'")}')">Copiar</button></div>`;
      }
    });
    html += '</div>';
    output.innerHTML = html;
  } catch(e) {
    output.innerHTML = `<div style="color:var(--accent2)">Error al generar. Intentá de nuevo.</div>`;
  }
}

calcular();
</script>
<!-- PWA: Install banner -->
<div id="installBanner" style="display:none;position:fixed;bottom:20px;right:20px;z-index:9999;background:#111;border:1px solid #00ff87;border-radius:8px;padding:16px 20px;max-width:280px;box-shadow:0 8px 32px rgba(0,0,0,0.5)">
  <div style="font-family:'Bebas Neue',sans-serif;font-size:18px;color:#00ff87;letter-spacing:1px;margin-bottom:6px">📲 INSTALAR APP</div>
  <div style="font-size:13px;color:#999;margin-bottom:14px;line-height:1.5">Instalá POD Guide en tu celular para acceder offline como app nativa.</div>
  <div style="display:flex;gap:8px">
    <button onclick="installApp()" style="flex:1;background:#00ff87;color:#000;border:none;padding:8px 12px;border-radius:4px;font-family:'Space Mono',monospace;font-size:12px;font-weight:700;cursor:pointer">INSTALAR</button>
    <button onclick="document.getElementById('installBanner').style.display='none'" style="background:transparent;color:#666;border:1px solid #333;padding:8px 12px;border-radius:4px;font-size:12px;cursor:pointer">Ahora no</button>
  </div>
</div>

<script>
// Service Worker
if ('serviceWorker' in navigator) {
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('/sw.js')
      .then(reg => {
        console.log('[PWA] Service Worker registrado:', reg.scope);
        reg.addEventListener('updatefound', () => {
          const newWorker = reg.installing;
          newWorker.addEventListener('statechange', () => {
            if (newWorker.state === 'installed' && navigator.serviceWorker.controller) {
              showUpdateToast();
            }
          });
        });
      })
      .catch(err => console.log('[PWA] SW error:', err));
  });
}

// Install prompt
let deferredPrompt;
window.addEventListener('beforeinstallprompt', e => {
  e.preventDefault();
  deferredPrompt = e;
  setTimeout(() => {
    document.getElementById('installBanner').style.display = 'block';
  }, 3000);
});

function installApp() {
  document.getElementById('installBanner').style.display = 'none';
  if (deferredPrompt) {
    deferredPrompt.prompt();
    deferredPrompt.userChoice.then(result => {
      console.log('[PWA] Install result:', result.outcome);
      deferredPrompt = null;
    });
  }
}

window.addEventListener('appinstalled', () => {
  document.getElementById('installBanner').style.display = 'none';
  console.log('[PWA] App instalada exitosamente');
});

function showUpdateToast() {
  const toast = document.createElement('div');
  toast.innerHTML = `<div style="position:fixed;bottom:20px;left:50%;transform:translateX(-50%);background:#111;border:1px solid #ffd700;border-radius:6px;padding:12px 20px;z-index:9999;font-size:13px;color:#ffd700;font-family:'Space Mono',monospace">
    Nueva versión disponible — <span onclick="location.reload()" style="cursor:pointer;text-decoration:underline">Actualizar</span>
  </div>`;
  document.body.appendChild(toast);
}
</script>
</body>
</html>
