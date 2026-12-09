<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Frame Generation End-to-End Latency Calculator</title>
  <style>
    /* ==========================================================================
       DESIGN TOKENS & RESET
       ========================================================================== */
    :root {
      --bg-base: #0b0e14;
      --bg-card: #131822;
      --bg-elevated: #1a2130;
      --bg-input: #0e121a;
      --border: #222b3a;
      --border-hover: #334155;

      --text-primary: #f1f5f9;
      --text-secondary: #94a3b8;
      --text-muted: #64748b;

      --cyan: #22d3ee;
      --cyan-dim: rgba(34, 211, 238, 0.14);
      --amber: #f59e0b;
      --amber-dim: rgba(245, 158, 11, 0.14);
      --emerald: #10b981;
      --emerald-dim: rgba(16, 185, 129, 0.14);
      --rose: #f43f5e;
      --rose-dim: rgba(244, 63, 94, 0.14);
      --indigo: #818cf8;

      --radius-sm: 6px;
      --radius-md: 10px;
      --radius-lg: 14px;

      --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
      --font-mono: ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, "Liberation Mono", monospace;
    }

    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      background-color: var(--bg-base);
      color: var(--text-primary);
      font-family: var(--font-sans);
      font-size: 14px;
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
      min-height: 100vh;
    }

    .mono {
      font-family: var(--font-mono);
      font-variant-numeric: tabular-nums;
    }

    /* ==========================================================================
       LAYOUT SHELL
       ========================================================================== */
    .app-container {
      max-width: 1400px;
      margin: 0 auto;
      padding: 20px 24px 48px;
    }

    header.app-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      padding-bottom: 20px;
      margin-bottom: 24px;
      border-bottom: 1px solid var(--border);
    }

    .header-title-group h1 {
      font-size: 1.45rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      color: var(--text-primary);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
    }

    .badge-version {
      font-family: var(--font-mono);
      font-size: 0.7rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      padding: 2px 8px;
      border-radius: 999px;
      background: var(--cyan-dim);
      color: var(--cyan);
      border: 1px solid rgba(34, 211, 238, 0.3);
    }

    .header-subtitle {
      color: var(--text-secondary);
      font-size: 0.88rem;
      margin-top: 4px;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 8px 14px;
      border-radius: var(--radius-sm);
      font-size: 0.82rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.15s ease;
      border: 1px solid var(--border);
      background: var(--bg-card);
      color: var(--text-primary);
    }

    .btn:hover {
      border-color: var(--border-hover);
      background: var(--bg-elevated);
    }

    .btn-primary {
      background: rgba(34, 211, 238, 0.12);
      border-color: rgba(34, 211, 238, 0.4);
      color: var(--cyan);
    }

    .btn-primary:hover {
      background: rgba(34, 211, 238, 0.22);
      border-color: var(--cyan);
    }

    .workspace-grid {
      display: grid;
      grid-template-columns: 340px minmax(0, 1fr);
      gap: 24px;
      align-items: start;
    }

    @media (max-width: 1024px) {
      .workspace-grid {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 600px) {
      .app-container {
        padding: 14px 14px 36px;
      }
    }

    /* ==========================================================================
       CARDS & PANELS
       ========================================================================== */
    .card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius-lg);
      padding: 18px 20px;
    }

    .card-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
    }

    .card-title {
      font-size: 0.82rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.07em;
      color: var(--text-secondary);
    }

    /* ==========================================================================
       CONTROLS SIDEBAR (LEFT COLUMN)
       ========================================================================== */
    .controls-stack {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .control-group {
      margin-bottom: 14px;
    }

    .control-group:last-child {
      margin-bottom: 0;
    }

    .control-label-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 6px;
    }

    label.control-label {
      font-size: 0.82rem;
      font-weight: 500;
      color: var(--text-secondary);
    }

    .control-value-pill {
      font-family: var(--font-mono);
      font-size: 0.78rem;
      font-weight: 600;
      color: var(--cyan);
    }

    .fps-input-row {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 6px;
      border-radius: 999px;
      background: var(--bg-elevated);
      outline: none;
      cursor: pointer;
    }

    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 16px;
      height: 16px;
      border-radius: 50%;
      background: var(--cyan);
      border: 2px solid var(--bg-base);
      box-shadow: 0 0 0 2px rgba(34, 211, 238, 0.25);
      cursor: pointer;
      transition: transform 0.1s ease;
    }

    input[type="range"]::-webkit-slider-thumb:hover {
      transform: scale(1.12);
    }

    input[type="number"],
    select {
      background: var(--bg-input);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      color: var(--text-primary);
      font-size: 0.84rem;
      padding: 7px 10px;
      outline: none;
      transition: border-color 0.15s ease;
    }

    input[type="number"]:focus,
    select:focus {
      border-color: var(--cyan);
    }

    select {
      width: 100%;
      cursor: pointer;
    }

    .fps-number-input {
      width: 72px;
      text-align: center;
      font-family: var(--font-mono);
      font-weight: 600;
    }

    .preset-row {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 6px;
      margin-top: 8px;
    }

    .mult-row {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 6px;
    }

    .preset-btn {
      background: var(--bg-input);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      color: var(--text-secondary);
      font-family: var(--font-mono);
      font-size: 0.76rem;
      font-weight: 600;
      padding: 6px 4px;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .preset-btn:hover {
      border-color: var(--border-hover);
      color: var(--text-primary);
    }

    .preset-btn.active {
      background: var(--cyan-dim);
      border-color: rgba(34, 211, 238, 0.5);
      color: var(--cyan);
    }

    /* Segmented Toggle */
    .segmented-control {
      display: grid;
      grid-template-columns: 1fr 1fr;
      background: var(--bg-input);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 3px;
      gap: 3px;
    }

    .seg-btn {
      background: transparent;
      border: none;
      border-radius: 4px;
      color: var(--text-secondary);
      font-size: 0.78rem;
      font-weight: 600;
      padding: 6px 8px;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .seg-btn.active {
      background: var(--bg-elevated);
      color: var(--text-primary);
      box-shadow: 0 1px 2px rgba(0, 0, 0, 0.35);
    }

    .checkbox-row {
      display: flex;
      align-items: flex-start;
      gap: 8px;
      margin-top: 10px;
      font-size: 0.78rem;
      color: var(--text-secondary);
      cursor: pointer;
    }

    .checkbox-row input[type="checkbox"] {
      margin-top: 2px;
      accent-color: var(--cyan);
      cursor: pointer;
    }

    /* ==========================================================================
       MAIN DASHBOARD (RIGHT COLUMN)
       ========================================================================== */
    .dashboard-stack {
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    /* Hero Metric Cards */
    .hero-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 16px;
    }

    @media (max-width: 768px) {
      .hero-grid {
        grid-template-columns: 1fr;
      }
    }

    .hero-card {
      position: relative;
      overflow: hidden;
      padding: 18px 20px;
      border-radius: var(--radius-lg);
      background: var(--bg-card);
      border: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 12px;
    }

    .hero-card::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 3px;
      background: var(--accent, var(--cyan));
    }

    .hero-card.native { --accent: var(--cyan); }
    .hero-card.fg { --accent: var(--amber); }
    .hero-card.penalty-low { --accent: var(--emerald); }
    .hero-card.penalty-mid { --accent: var(--amber); }
    .hero-card.penalty-high { --accent: var(--rose); }

    .hero-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .hero-label {
      font-size: 0.78rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--text-secondary);
    }

    .hero-pill {
      font-family: var(--font-mono);
      font-size: 0.72rem;
      font-weight: 600;
      padding: 2px 8px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.05);
      color: var(--accent);
      border: 1px solid rgba(255, 255, 255, 0.08);
    }

    .hero-primary-metric {
      font-family: var(--font-mono);
      font-size: 1.85rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      color: var(--text-primary);
      line-height: 1.15;
    }

    .hero-primary-metric .unit {
      font-size: 1rem;
      font-weight: 500;
      color: var(--text-secondary);
      margin-left: 2px;
    }

    .hero-midpoint {
      font-size: 0.8rem;
      color: var(--text-secondary);
      margin-top: 2px;
    }

    .hero-substats {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      padding-top: 12px;
      border-top: 1px solid var(--border);
    }

    .substat-label {
      font-size: 0.72rem;
      color: var(--text-muted);
      text-transform: uppercase;
      letter-spacing: 0.04em;
    }

    .substat-val {
      font-family: var(--font-mono);
      font-size: 0.88rem;
      font-weight: 600;
      color: var(--text-primary);
    }

    /* ==========================================================================
       5-STAGE STACKED BAR BREAKDOWN
       ========================================================================== */
    .bar-row {
      margin-bottom: 18px;
    }

    .bar-row:last-of-type {
      margin-bottom: 14px;
    }

    .bar-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      margin-bottom: 6px;
      gap: 8px;
    }

    .bar-title {
      font-size: 0.86rem;
      font-weight: 600;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      display: inline-block;
      flex-shrink: 0;
    }

    .bar-total {
      font-family: var(--font-mono);
      font-size: 0.88rem;
      font-weight: 700;
      white-space: nowrap;
    }

    .stacked-track {
      width: 100%;
      height: 30px;
      background: var(--bg-input);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      display: flex;
      overflow: hidden;
      position: relative;
    }

    .bar-seg {
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: var(--font-mono);
      font-size: 0.7rem;
      font-weight: 700;
      color: #0b0e14;
      overflow: hidden;
      white-space: nowrap;
      transition: width 0.25s ease, opacity 0.15s ease;
      cursor: default;
    }

    .bar-seg:hover {
      filter: brightness(1.12);
    }

    .seg-periph { background: #94a3b8; color: #0b0e14; }
    .seg-cadence { background: #38bdf8; color: #0b0e14; }
    .seg-render { background: #818cf8; color: #0b0e14; }
    .seg-interp { background: #f59e0b; color: #0b0e14; }
    .seg-display { background: #10b981; color: #0b0e14; }

    .stage-legend-grid {
      display: grid;
      grid-template-columns: repeat(5, minmax(0, 1fr));
      gap: 10px;
      padding-top: 14px;
      border-top: 1px solid var(--border);
    }

    @media (max-width: 860px) {
      .stage-legend-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
    }

    .legend-item {
      background: var(--bg-input);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 8px 10px;
    }

    .legend-top {
      display: flex;
      align-items: center;
      gap: 6px;
      font-size: 0.72rem;
      font-weight: 600;
      color: var(--text-secondary);
      margin-bottom: 4px;
    }

    .legend-swatch {
      width: 9px;
      height: 9px;
      border-radius: 2px;
      flex-shrink: 0;
    }

    .legend-vals {
      font-family: var(--font-mono);
      font-size: 0.76rem;
      display: flex;
      justify-content: space-between;
      gap: 4px;
    }

    .legend-vals .v-nat { color: var(--cyan); }
    .legend-vals .v-fg { color: var(--amber); }

    /* ==========================================================================
       INTERACTIVE SVG SCALING CHART
       ========================================================================== */
    .chart-wrapper {
      width: 100%;
      position: relative;
    }

    .chart-svg {
      width: 100%;
      height: auto;
      display: block;
      overflow: visible;
    }

    .chart-legend-inline {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      font-size: 0.78rem;
      color: var(--text-secondary);
    }

    .chart-legend-inline span {
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    /* ==========================================================================
       DIAGNOSIS BOX
       ========================================================================== */
    .diagnosis-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .diag-item {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      padding: 10px 12px;
      border-radius: var(--radius-sm);
      background: var(--bg-input);
      border: 1px solid var(--border);
      font-size: 0.84rem;
      color: var(--text-secondary);
    }

    .diag-item strong {
      color: var(--text-primary);
    }

    .diag-item.warn {
      border-color: rgba(245, 158, 11, 0.35);
      background: rgba(245, 158, 11, 0.06);
    }

    .diag-item.danger {
      border-color: rgba(244, 63, 94, 0.35);
      background: rgba(244, 63, 94, 0.06);
    }

    .diag-item.good {
      border-color: rgba(16, 185, 129, 0.35);
      background: rgba(16, 185, 129, 0.06);
    }

    .diag-badge {
      font-family: var(--font-mono);
      font-size: 0.68rem;
      font-weight: 700;
      text-transform: uppercase;
      padding: 2px 6px;
      border-radius: 4px;
      flex-shrink: 0;
      margin-top: 2px;
      background: var(--bg-elevated);
      color: var(--cyan);
    }

    .diag-item.warn .diag-badge { background: var(--amber-dim); color: var(--amber); }
    .diag-item.danger .diag-badge { background: var(--rose-dim); color: var(--rose); }
    .diag-item.good .diag-badge { background: var(--emerald-dim); color: var(--emerald); }

    /* Toast notification */
    .toast {
      position: fixed;
      bottom: 24px;
      right: 24px;
      background: var(--bg-elevated);
      color: var(--text-primary);
      border: 1px solid var(--cyan);
      padding: 10px 16px;
      border-radius: var(--radius-md);
      font-size: 0.84rem;
      font-weight: 600;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
      opacity: 0;
      transform: translateY(10px);
      pointer-events: none;
      transition: all 0.2s ease;
      z-index: 1000;
    }

    .toast.show {
      opacity: 1;
      transform: translateY(0);
    }

    footer.app-footer {
      margin-top: 28px;
      padding-top: 16px;
      border-top: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 10px;
      font-size: 0.76rem;
      color: var(--text-muted);
    }
  </style>
</head>
<body>
  <div class="app-container">
    <!-- HEADER -->
    <header class="app-header">
      <div class="header-title-group">
        <h1>
          Frame Generation End-to-End Latency Calculator
          <span class="badge-version">PresentMon / LDAT Model</span>
        </h1>
        <p class="header-subtitle">
          Deterministic click-to-photon latency pipeline modeling for Native vs. 2x–6x Frame Generation (DLSS 4.5 MFG).
        </p>
      </div>
      <div class="header-actions">
        <button id="btnReset" class="btn" type="button" title="Reset to default preset">
          Reset Defaults
        </button>
        <button id="btnCopy" class="btn btn-primary" type="button">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect>
            <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path>
          </svg>
          Copy Summary
        </button>
      </div>
    </header>

    <!-- MAIN 2-COLUMN WORKSPACE -->
    <main class="workspace-grid">
      <!-- LEFT SIDEBAR: SYSTEM CONFIGURATION -->
      <aside class="controls-stack" aria-label="System Configuration">
        <!-- 1. RENDERING & FRAME GEN -->
        <section class="card">
          <div class="card-header">
            <h2 class="card-title">1. Rendering &amp; Frame Gen</h2>
          </div>

          <div class="control-group">
            <div class="control-label-row">
              <label class="control-label" for="baseFpsRange">Native Base FPS</label>
              <span class="control-value-pill" id="nativeIntervalLabel">16.67 ms/frame</span>
            </div>
            <div class="fps-input-row">
              <input type="range" id="baseFpsRange" min="20" max="240" step="1" value="60" />
              <input type="number" id="baseFpsInput" class="fps-number-input" min="20" max="240" step="1" value="60" />
            </div>
            <div class="preset-row" id="fpsPresets">
              <button type="button" class="preset-btn" data-fps="30">30 FPS</button>
              <button type="button" class="preset-btn active" data-fps="60">60 FPS</button>
              <button type="button" class="preset-btn" data-fps="90">90 FPS</button>
              <button type="button" class="preset-btn" data-fps="120">120 FPS</button>
            </div>
          </div>

          <div class="control-group">
            <div class="control-label-row">
              <label class="control-label">Frame Gen Multiplier (DLSS 4.5 MFG)</label>
              <span class="control-value-pill" id="holdFractionLabel">50.0% hold</span>
            </div>
            <div class="mult-row" id="fgMultButtons" role="group" aria-label="Frame Generation Multiplier">
              <button type="button" class="preset-btn active" data-mult="2">2x</button>
              <button type="button" class="preset-btn" data-mult="3">3x</button>
              <button type="button" class="preset-btn" data-mult="4">4x</button>
              <button type="button" class="preset-btn" data-mult="5">5x</button>
              <button type="button" class="preset-btn" data-mult="6">6x</button>
            </div>
          </div>

          <div class="control-group">
            <div class="control-label-row">
              <label class="control-label" for="reflexMode">NVIDIA Reflex</label>
            </div>
            <select id="reflexMode">
              <option value="off">Reflex OFF (Native Queue Uncapped)</option>
              <option value="on">Reflex ON</option>
              <option value="boost" selected>Reflex + Boost ON</option>
            </select>
          </div>

          <div class="control-group">
            <div class="control-label-row">
              <label class="control-label">System Bottleneck</label>
            </div>
            <div class="segmented-control" id="bottleneckGroup" role="group" aria-label="System Bottleneck">
              <button type="button" class="seg-btn active" data-bottleneck="gpu">GPU-Bound (95–99%)</button>
              <button type="button" class="seg-btn" data-bottleneck="cpu">CPU-Bound (&lt;85%)</button>
            </div>
          </div>
        </section>

        <!-- 2. DISPLAY PIPELINE -->
        <section class="card">
          <div class="card-header">
            <h2 class="card-title">2. Display Pipeline</h2>
          </div>

          <div class="control-group">
            <div class="control-label-row">
              <label class="control-label" for="refreshRate">Monitor Refresh Rate</label>
              <span class="control-value-pill" id="refreshIntervalLabel">4.17 ms cycle</span>
            </div>
            <select id="refreshRate">
              <option value="60">60 Hz</option>
              <option value="120">120 Hz</option>
              <option value="144">144 Hz</option>
              <option value="165">165 Hz</option>
              <option value="240" selected>240 Hz</option>
              <option value="360">360 Hz</option>
              <option value="480">480 Hz</option>
              <option value="540">540 Hz</option>
            </select>
          </div>

          <div class="control-group">
            <div class="control-label-row">
              <label class="control-label" for="panelType">Panel Technology</label>
            </div>
            <select id="panelType">
              <option value="oled" selected>OLED (~0.25 ms GtG)</option>
              <option value="tn">TN (~1.2 ms GtG)</option>
              <option value="ips">Fast IPS (~2.0 ms GtG)</option>
              <option value="va">VA (~4.5 ms GtG)</option>
            </select>
          </div>

          <div class="control-group">
            <div class="control-label-row">
              <label class="control-label" for="syncMode">Sync Mode</label>
            </div>
            <select id="syncMode">
              <option value="vrr" selected>VRR / FreeSync / G-Sync ON</option>
              <option value="off">V-Sync OFF (Screen Tearing)</option>
              <option value="vsync">V-Sync ON (Fixed Refresh)</option>
            </select>
          </div>

          <div class="control-group">
            <div class="control-label-row">
              <label class="control-label">Scanout Target</label>
            </div>
            <div class="segmented-control" id="scanoutGroup" role="group" aria-label="Scanout Target">
              <button type="button" class="seg-btn active" data-scanout="center">Center / Crosshair (50%)</button>
              <button type="button" class="seg-btn" data-scanout="bottom">Bottom Edge (100%)</button>
            </div>
          </div>
        </section>

        <!-- 3. PERIPHERALS -->
        <section class="card">
          <div class="card-header">
            <h2 class="card-title">3. Peripherals</h2>
          </div>

          <div class="control-group">
            <div class="control-label-row">
              <label class="control-label" for="mouseHz">Mouse Polling Rate</label>
              <span class="control-value-pill" id="mouseWaitLabel">0.125 ms avg</span>
            </div>
            <select id="mouseHz">
              <option value="125">125 Hz (8.00 ms)</option>
              <option value="500">500 Hz (2.00 ms)</option>
              <option value="1000">1000 Hz (1.00 ms)</option>
              <option value="2000">2000 Hz (0.50 ms)</option>
              <option value="4000" selected>4000 Hz (0.25 ms)</option>
              <option value="8000">8000 Hz (0.125 ms)</option>
            </select>
          </div>

          <div class="control-group">
            <div class="control-label-row">
              <label class="control-label" for="kbPreset">Keyboard Polling &amp; Switch</label>
              <span class="control-value-pill" id="kbWaitLabel">0.063 ms avg</span>
            </div>
            <select id="kbPreset">
              <option value="1000-mech">1000 Hz Mechanical</option>
              <option value="1000-he">1000 Hz Hall Effect</option>
              <option value="4000-he">4000 Hz Hall Effect</option>
              <option value="8000-he" selected>8000 Hz Hall Effect</option>
            </select>
            <label class="checkbox-row">
              <input type="checkbox" id="showPhysicalNote" checked />
              <span>Show Physical Actuation / Rapid Trigger "Finger-to-Photon" Advantage Note</span>
            </label>
          </div>
        </section>
      </aside>

      <!-- RIGHT MAIN DASHBOARD -->
      <div class="dashboard-stack">
        <!-- 1. THREE HERO METRIC CARDS -->
        <section class="hero-grid" aria-label="Key Latency Metrics">
          <!-- Native Card -->
          <article class="hero-card native">
            <div>
              <div class="hero-top">
                <span class="hero-label">Native Rendering</span>
                <span class="hero-pill" id="heroNativeFpsPill">60 FPS</span>
              </div>
              <div class="hero-primary-metric" id="heroNativeE2E">28.2–37.1<span class="unit">ms</span></div>
              <div class="hero-midpoint" id="heroNativeMid">Midpoint: 32.7 ms click-to-photon</div>
            </div>
            <div class="hero-substats">
              <div>
                <div class="substat-label">PC Latency (PCL)</div>
                <div class="substat-val" id="heroNativePcl">25.0–33.0 ms</div>
              </div>
              <div>
                <div class="substat-label">External Floor</div>
                <div class="substat-val" id="heroExternalFloor">3.2–4.1 ms</div>
              </div>
            </div>
          </article>

          <!-- Frame Gen Card -->
          <article class="hero-card fg">
            <div>
              <div class="hero-top">
                <span class="hero-label" id="heroFgTitle">2x Frame Gen</span>
                <span class="hero-pill" id="heroFgFpsPill">112 FPS</span>
              </div>
              <div class="hero-primary-metric" id="heroFgE2E">40.2–53.1<span class="unit">ms</span></div>
              <div class="hero-midpoint" id="heroFgMid">Midpoint: 46.7 ms click-to-photon</div>
            </div>
            <div class="hero-substats">
              <div>
                <div class="substat-label">PC Latency (PCL)</div>
                <div class="substat-val" id="heroFgPcl">37.0–49.0 ms</div>
              </div>
              <div>
                <div class="substat-label">Real Rendered FPS</div>
                <div class="substat-val" id="heroFgRealFps">55.9 FPS</div>
              </div>
            </div>
          </article>

          <!-- Net Penalty Card -->
          <article class="hero-card penalty-mid" id="heroPenaltyCard">
            <div>
              <div class="hero-top">
                <span class="hero-label">Net FG Penalty</span>
                <span class="hero-pill" id="heroPenaltyPct">+43%</span>
              </div>
              <div class="hero-primary-metric" id="heroPenaltyRange">+12.0–16.0<span class="unit">ms</span></div>
              <div class="hero-midpoint" id="heroPenaltyMid">Midpoint delta: +14.0 ms</div>
            </div>
            <div class="hero-substats">
              <div>
                <div class="substat-label">Mechanically Feels Like</div>
                <div class="substat-val" id="heroFeelFps">~40 FPS Native</div>
              </div>
              <div>
                <div class="substat-label">Visual Motion Gain</div>
                <div class="substat-val" id="heroVisualGain">+52 FPS (1.86x)</div>
              </div>
            </div>
          </article>
        </section>

        <!-- 2. 5-STAGE STACKED HORIZONTAL BAR COMPARISON -->
        <section class="card" aria-label="5-Stage Latency Pipeline Breakdown">
          <div class="card-header">
            <h2 class="card-title">5-Stage Click-to-Photon Pipeline Breakdown (Midpoint)</h2>
            <span class="mono" style="font-size: 0.76rem; color: var(--text-muted);" id="barScaleNote">Scale: 0 – 60 ms</span>
          </div>

          <!-- Native Bar -->
          <div class="bar-row">
            <div class="bar-header">
              <div class="bar-title">
                <span class="dot" style="background: var(--cyan);"></span>
                <span id="barNativeLabel">Native (60 FPS)</span>
              </div>
              <div class="bar-total" style="color: var(--cyan);" id="barNativeTotal">32.7 ms</div>
            </div>
            <div class="stacked-track" id="trackNative"></div>
          </div>

          <!-- Frame Gen Bar -->
          <div class="bar-row">
            <div class="bar-header">
              <div class="bar-title">
                <span class="dot" style="background: var(--amber);"></span>
                <span id="barFgLabel">2x Frame Gen (112 FPS displayed / 55.9 FPS real)</span>
              </div>
              <div class="bar-total" style="color: var(--amber);" id="barFgTotal">46.7 ms</div>
            </div>
            <div class="stacked-track" id="trackFg"></div>
          </div>

          <!-- 5-Stage Legend Grid -->
          <div class="stage-legend-grid" id="stageLegend"></div>
        </section>

        <!-- 3. INTERACTIVE LATENCY SCALING CURVE (SVG CHART) -->
        <section class="card" aria-label="Base FPS Scaling Curve">
          <div class="card-header">
            <h2 class="card-title">End-to-End Latency Scaling (30 / 60 / 90 / 120 Base FPS)</h2>
            <div class="chart-legend-inline">
              <span><i class="dot" style="background: var(--cyan);"></i> Native</span>
              <span><i class="dot" style="background: var(--amber);"></i> <span id="chartFgLegendText">2x Frame Gen</span></span>
              <span><i class="dot" style="background: var(--emerald);"></i> 60 FPS Ref / Crossover</span>
            </div>
          </div>
          <div class="chart-wrapper">
            <svg id="scalingChart" class="chart-svg" viewBox="0 0 760 280" role="img" aria-label="Latency scaling chart comparing Native and Frame Generation across base framerates"></svg>
          </div>
        </section>

        <!-- 4. DYNAMIC HARDWARE & PIPELINE DIAGNOSIS -->
        <section class="card" aria-label="Hardware and Pipeline Diagnosis">
          <div class="card-header">
            <h2 class="card-title">Live Hardware &amp; Pipeline Diagnosis</h2>
          </div>
          <div class="diagnosis-list" id="diagnosisList"></div>
        </section>
      </div>
    </main>

    <footer class="app-footer">
      <span>Calibrated to NVIDIA PresentMon / LDAT end-to-end click-to-photon models.</span>
      <span>Single-file static build — zero external dependencies.</span>
    </footer>
  </div>

  <div class="toast" id="toast" role="status" aria-live="polite">Summary copied to clipboard!</div>

  <script>
    (function () {
      'use strict';

      /* ========================================================================
         CONSTANTS & DEFAULT STATE
         ======================================================================== */
      // Automatic per-multiplier base render overhead (%)
      const DEFAULT_OVERHEAD = { 2: 6.8, 3: 9.5, 4: 12.0, 5: 14.5, 6: 17.0 };

      // AI optical-flow synthesis & flip metering overhead [low, high] in ms
      const AI_SYNTH_COST = {
        2: [1.2, 1.5],
        3: [1.5, 1.8],
        4: [1.8, 2.1],
        5: [2.0, 2.3],
        6: [2.2, 2.5]
      };

      const PANEL_GTG = {
        oled: { name: 'OLED', gtg: 0.25, procLow: 0.5, procHigh: 1.0 },
        tn:   { name: 'TN', gtg: 1.2, procLow: 0.8, procHigh: 1.4 },
        ips:  { name: 'Fast IPS', gtg: 2.0, procLow: 1.0, procHigh: 1.8 },
        va:   { name: 'VA', gtg: 4.5, procLow: 1.2, procHigh: 2.2 }
      };

      const DEFAULTS = {
        baseFps: 60,
        fgMode: 2,
        reflexMode: 'boost',
        bottleneck: 'gpu',
        refreshRate: 240,
        panelType: 'oled',
        syncMode: 'vrr',
        scanout: 'center',
        mouseHz: 4000,
        kbPreset: '8000-he',
        showPhysicalNote: true
      };

      let state = { ...DEFAULTS };
      let toastTimer = null;

      /* ========================================================================
         DOM REFERENCES
         ======================================================================== */
      const el = {
        baseFpsRange: document.getElementById('baseFpsRange'),
        baseFpsInput: document.getElementById('baseFpsInput'),
        nativeIntervalLabel: document.getElementById('nativeIntervalLabel'),
        fpsPresets: document.getElementById('fpsPresets'),
        fgMultButtons: document.getElementById('fgMultButtons'),
        holdFractionLabel: document.getElementById('holdFractionLabel'),
        reflexMode: document.getElementById('reflexMode'),
        bottleneckGroup: document.getElementById('bottleneckGroup'),
        refreshRate: document.getElementById('refreshRate'),
        refreshIntervalLabel: document.getElementById('refreshIntervalLabel'),
        panelType: document.getElementById('panelType'),
        syncMode: document.getElementById('syncMode'),
        scanoutGroup: document.getElementById('scanoutGroup'),
        mouseHz: document.getElementById('mouseHz'),
        mouseWaitLabel: document.getElementById('mouseWaitLabel'),
        kbPreset: document.getElementById('kbPreset'),
        kbWaitLabel: document.getElementById('kbWaitLabel'),
        showPhysicalNote: document.getElementById('showPhysicalNote'),
        btnReset: document.getElementById('btnReset'),
        btnCopy: document.getElementById('btnCopy'),

        heroNativeFpsPill: document.getElementById('heroNativeFpsPill'),
        heroNativeE2E: document.getElementById('heroNativeE2E'),
        heroNativeMid: document.getElementById('heroNativeMid'),
        heroNativePcl: document.getElementById('heroNativePcl'),
        heroExternalFloor: document.getElementById('heroExternalFloor'),

        heroFgTitle: document.getElementById('heroFgTitle'),
        heroFgFpsPill: document.getElementById('heroFgFpsPill'),
        heroFgE2E: document.getElementById('heroFgE2E'),
        heroFgMid: document.getElementById('heroFgMid'),
        heroFgPcl: document.getElementById('heroFgPcl'),
        heroFgRealFps: document.getElementById('heroFgRealFps'),

        heroPenaltyCard: document.getElementById('heroPenaltyCard'),
        heroPenaltyPct: document.getElementById('heroPenaltyPct'),
        heroPenaltyRange: document.getElementById('heroPenaltyRange'),
        heroPenaltyMid: document.getElementById('heroPenaltyMid'),
        heroFeelFps: document.getElementById('heroFeelFps'),
        heroVisualGain: document.getElementById('heroVisualGain'),

        barScaleNote: document.getElementById('barScaleNote'),
        barNativeLabel: document.getElementById('barNativeLabel'),
        barNativeTotal: document.getElementById('barNativeTotal'),
        trackNative: document.getElementById('trackNative'),
        barFgLabel: document.getElementById('barFgLabel'),
        barFgTotal: document.getElementById('barFgTotal'),
        trackFg: document.getElementById('trackFg'),
        stageLegend: document.getElementById('stageLegend'),

        chartFgLegendText: document.getElementById('chartFgLegendText'),
        scalingChart: document.getElementById('scalingChart'),
        diagnosisList: document.getElementById('diagnosisList'),
        toast: document.getElementById('toast')
      };

      /* ========================================================================
         FORMATTING & UTILITY HELPERS
         ======================================================================== */
      const fmt1 = (n) => Number(n).toFixed(1);
      const fmt2 = (n) => Number(n).toFixed(2);
      const clamp = (val, min, max) => Math.max(min, Math.min(max, val));

      function parseKbPreset(preset) {
        const [hzStr, tech] = preset.split('-');
        return { kbHz: Number(hzStr), switchTech: tech };
      }

      // NVIDIA Reflex automatic VRR ceiling formula: Hz - (Hz^2 / 3600)
      function getVrrCap(hz) {
        return Math.max(30, Math.floor(hz - (hz * hz) / 3600));
      }

      /* ========================================================================
         CORE LATENCY PIPELINE MODEL
         ======================================================================== */
      function computeMetrics(cfg) {
        const M = cfg.fgMode;
        const overheadPct = DEFAULT_OVERHEAD[M] || 6.8;
        const [aiLow, aiHigh] = AI_SYNTH_COST[M] || [1.2, 1.5];
        const panel = PANEL_GTG[cfg.panelType] || PANEL_GTG.oled;
        const { kbHz, switchTech } = parseKbPreset(cfg.kbPreset);

        // --- 1. Peripheral Electrical Latency (ms) ---
        // Average USB polling wait = 500 / Hz, plus sensor/firmware debounce floor
        const mousePollAvg = 500 / cfg.mouseHz;
        const kbPollAvg = 500 / kbHz;
        const periphLow = mousePollAvg + 0.2;
        const periphHigh = Math.max(mousePollAvg, kbPollAvg) + 0.65;
        const periphMid = (periphLow + periphHigh) / 2;

        // --- 2. Display Scanout + Pixel Response + Processing (ms) ---
        const refreshCycle = 1000 / cfg.refreshRate;
        const scanoutFrac = cfg.scanout === 'center' ? 0.5 : 1.0;
        const scanoutMs = refreshCycle * scanoutFrac;

        function calcDisplay(fps) {
          let syncLow = 0;
          let syncHigh = 0;
          let lfcActive = false;

          if (cfg.syncMode === 'vrr') {
            if (fps < 48 && cfg.refreshRate >= 120) {
              lfcActive = true;
              syncLow = 0.0;
              syncHigh = 0.8;
            }
          } else if (cfg.syncMode === 'off') {
            // Tearing allows mid-frame presentation (saves ~0.5 to 1.5 ms on average)
            syncLow = -Math.min(1.5, scanoutMs * 0.45);
            syncHigh = -Math.min(0.6, scanoutMs * 0.2);
          } else if (cfg.syncMode === 'vsync') {
            // Fixed-refresh V-Sync wait queue
            syncLow = refreshCycle * 0.5;
            syncHigh = refreshCycle * 1.15;
          }

          const low = Math.max(0.5, scanoutMs + panel.gtg + panel.procLow + syncLow);
          const high = Math.max(low + 0.2, scanoutMs + panel.gtg + panel.procHigh + syncHigh);
          return { low, high, mid: (low + high) / 2, lfcActive };
        }

        // --- 3. Native Pipeline ---
        let nativeFps = cfg.baseFps;
        let nativeCappedBySync = false;
        const vrrCap = getVrrCap(cfg.refreshRate);

        if (cfg.syncMode === 'vsync' && nativeFps > cfg.refreshRate) {
          nativeFps = cfg.refreshRate;
          nativeCappedBySync = true;
        } else if (cfg.syncMode === 'vrr' && cfg.reflexMode !== 'off' && nativeFps > vrrCap) {
          nativeFps = vrrCap;
          nativeCappedBySync = true;
        }

        const nativeFt = 1000 / nativeFps;
        const natCadence = 0.5 * nativeFt;

        let natRenderLow = 1.0 * nativeFt;
        let natRenderHigh = 1.48 * nativeFt;

        if (cfg.reflexMode === 'off') {
          if (cfg.bottleneck === 'gpu') {
            // 1–2 frame CPU-to-GPU render queue
            natRenderLow += 1.0 * nativeFt;
            natRenderHigh += 1.75 * nativeFt;
          } else {
            natRenderLow += 0.15 * nativeFt;
            natRenderHigh += 0.35 * nativeFt;
          }
        } else if (cfg.reflexMode === 'boost' && cfg.bottleneck === 'cpu') {
          // + Boost locks GPU clocks high during CPU-bound dips
          natRenderLow = Math.max(0.55 * nativeFt, natRenderLow - 1.5);
          natRenderHigh = Math.max(0.85 * nativeFt, natRenderHigh - 3.0);
        }

        const natPclLow = natCadence + natRenderLow;
        const natPclHigh = natCadence + natRenderHigh;
        const natPclMid = (natPclLow + natPclHigh) / 2;

        const natDisp = calcDisplay(nativeFps);
        const natE2ELow = periphLow + natPclLow + natDisp.low;
        const natE2EHigh = periphHigh + natPclHigh + natDisp.high;
        const natE2EMid = (natE2ELow + natE2EHigh) / 2;

        // --- 4. Frame Generation Pipeline (2x–6x) ---
        // DLSS Frame Generation forces Reflex ON internally
        const rawRealFps = cfg.baseFps * (1 - overheadPct / 100);
        const rawDispFps = rawRealFps * M;

        let fgDispFps = rawDispFps;
        let fgRealFps = rawRealFps;
        let fgCapped = false;
        let fgCapTarget = null;

        if (cfg.syncMode === 'vrr' && rawDispFps > vrrCap) {
          fgDispFps = vrrCap;
          fgRealFps = vrrCap / M;
          fgCapped = true;
          fgCapTarget = vrrCap;
        } else if (cfg.syncMode === 'vsync' && rawDispFps > cfg.refreshRate) {
          fgDispFps = cfg.refreshRate;
          fgRealFps = cfg.refreshRate / M;
          fgCapped = true;
          fgCapTarget = cfg.refreshRate;
        }

        const fgRealFt = 1000 / fgRealFps;
        const fgCadence = 0.5 * fgRealFt;

        let fgRenderLow = 1.0 * fgRealFt;
        let fgRenderHigh = 1.48 * fgRealFt;

        if (cfg.reflexMode === 'boost' && cfg.bottleneck === 'cpu') {
          fgRenderLow = Math.max(0.55 * fgRealFt, fgRenderLow - 1.8);
          fgRenderHigh = Math.max(0.85 * fgRealFt, fgRenderHigh - 3.5);
        }

        // Interpolation hold buffer: (M - 1) / M of real frame interval + pacing buffer + AI synthesis
        const holdFrac = (M - 1) / M;
        const interpLow = holdFrac * fgRealFt + aiLow;
        const interpHigh = (holdFrac + 0.16) * fgRealFt + aiHigh;
        const interpMid = (interpLow + interpHigh) / 2;

        const fgPclLow = fgCadence + fgRenderLow + interpLow;
        const fgPclHigh = fgCadence + fgRenderHigh + interpHigh;
        const fgPclMid = (fgPclLow + fgPclHigh) / 2;

        const fgDisp = calcDisplay(fgDispFps);
        const fgE2ELow = periphLow + fgPclLow + fgDisp.low;
        const fgE2EHigh = periphHigh + fgPclHigh + fgDisp.high;
        const fgE2EMid = (fgE2ELow + fgE2EHigh) / 2;

        // --- 5. Deltas & Equivalent Mechanical Feel ---
        const deltaLow = fgE2ELow - natE2ELow;
        const deltaHigh = fgE2EHigh - natE2EHigh;
        const deltaMid = fgE2EMid - natE2EMid;
        const deltaPct = natE2EMid > 0 ? (deltaMid / natE2EMid) * 100 : 0;

        // Mechanical feel equivalent native FPS (assuming Reflex ON native PCL ≈ 1.74 * frameTime)
        const feelFps = Math.max(10, Math.round(1740 / Math.max(1, fgPclMid)));

        return {
          M,
          overheadPct,
          holdFrac,
          vrrCap,
          switchTech,
          kbHz,
          panel,
          periph: { low: periphLow, high: periphHigh, mid: periphMid },
          externalFloor: {
            low: periphLow + natDisp.low,
            high: periphHigh + natDisp.high
          },
          native: {
            fps: nativeFps,
            ft: nativeFt,
            capped: nativeCappedBySync,
            cadence: natCadence,
            renderMid: (natRenderLow + natRenderHigh) / 2,
            pcl: { low: natPclLow, high: natPclHigh, mid: natPclMid },
            display: natDisp,
            e2e: { low: natE2ELow, high: natE2EHigh, mid: natE2EMid }
          },
          fg: {
            dispFps: fgDispFps,
            realFps: fgRealFps,
            rawDispFps,
            realFt: fgRealFt,
            capped: fgCapped,
            capTarget: fgCapTarget,
            cadence: fgCadence,
            renderMid: (fgRenderLow + fgRenderHigh) / 2,
            interp: { low: interpLow, high: interpHigh, mid: interpMid },
            pcl: { low: fgPclLow, high: fgPclHigh, mid: fgPclMid },
            display: fgDisp,
            e2e: { low: fgE2ELow, high: fgE2EHigh, mid: fgE2EMid }
          },
          delta: {
            low: deltaLow,
            high: deltaHigh,
            mid: deltaMid,
            pct: deltaPct
          },
          feelFps
        };
      }

      /* ========================================================================
         RENDERING FUNCTIONS
         ======================================================================== */
      function renderHeroCards(m) {
        // Native
        el.heroNativeFpsPill.textContent = `${Math.round(m.native.fps)} FPS`;
        el.heroNativeE2E.innerHTML = `${fmt1(m.native.e2e.low)}–${fmt1(m.native.e2e.high)}<span class="unit">ms</span>`;
        el.heroNativeMid.textContent = `Midpoint: ${fmt1(m.native.e2e.mid)} ms click-to-photon`;
        el.heroNativePcl.textContent = `${fmt1(m.native.pcl.low)}–${fmt1(m.native.pcl.high)} ms`;
        el.heroExternalFloor.textContent = `${fmt1(m.externalFloor.low)}–${fmt1(m.externalFloor.high)} ms`;

        // Frame Gen
        el.heroFgTitle.textContent = `${m.M}x Frame Gen`;
        el.heroFgFpsPill.textContent = `${Math.round(m.fg.dispFps)} FPS${m.fg.capped ? ' (Capped)' : ''}`;
        el.heroFgE2E.innerHTML = `${fmt1(m.fg.e2e.low)}–${fmt1(m.fg.e2e.high)}<span class="unit">ms</span>`;
        el.heroFgMid.textContent = `Midpoint: ${fmt1(m.fg.e2e.mid)} ms click-to-photon`;
        el.heroFgPcl.textContent = `${fmt1(m.fg.pcl.low)}–${fmt1(m.fg.pcl.high)} ms`;
        el.heroFgRealFps.textContent = `${fmt1(m.fg.realFps)} FPS`;

        // Penalty Card
        const sign = m.delta.mid >= 0 ? '+' : '';
        const lowSign = m.delta.low >= 0 ? '+' : '';
        el.heroPenaltyPct.textContent = `${sign}${Math.round(m.delta.pct)}%`;
        el.heroPenaltyRange.innerHTML = `${lowSign}${fmt1(m.delta.low)} to ${m.delta.high >= 0 ? '+' : ''}${fmt1(m.delta.high)}<span class="unit">ms</span>`;
        el.heroPenaltyMid.textContent = `Midpoint delta: ${sign}${fmt1(m.delta.mid)} ms`;
        el.heroFeelFps.textContent = `~${m.feelFps} FPS Native`;

        const fpsGain = Math.round(m.fg.dispFps - m.native.fps);
        const multActual = m.fg.dispFps / Math.max(1, m.native.fps);
        el.heroVisualGain.textContent = `${fpsGain >= 0 ? '+' : ''}${fpsGain} FPS (${fmt2(multActual)}x)`;

        // Severity accent color
        el.heroPenaltyCard.classList.remove('penalty-low', 'penalty-mid', 'penalty-high');
        if (m.delta.mid <= 10) {
          el.heroPenaltyCard.classList.add('penalty-low');
        } else if (m.delta.mid <= 18) {
          el.heroPenaltyCard.classList.add('penalty-mid');
        } else {
          el.heroPenaltyCard.classList.add('penalty-high');
        }
      }

      function renderStackedBars(m) {
        const maxVal = Math.max(m.native.e2e.mid, m.fg.e2e.mid) * 1.12;
        const scaleCeil = Math.ceil(maxVal / 10) * 10;
        el.barScaleNote.textContent = `Scale: 0 – ${scaleCeil} ms`;

        el.barNativeLabel.textContent = `Native (${Math.round(m.native.fps)} FPS)`;
        el.barNativeTotal.textContent = `${fmt1(m.native.e2e.mid)} ms`;

        el.barFgLabel.textContent = `${m.M}x Frame Gen (${Math.round(m.fg.dispFps)} FPS displayed / ${fmt1(m.fg.realFps)} FPS real)`;
        el.barFgTotal.textContent = `${fmt1(m.fg.e2e.mid)} ms`;

        const natSegs = [
          { cls: 'seg-periph', label: 'Peripherals', val: m.periph.mid },
          { cls: 'seg-cadence', label: 'Input Cadence', val: m.native.cadence },
          { cls: 'seg-render', label: 'Render & Queue', val: m.native.renderMid },
          { cls: 'seg-interp', label: 'Interp + AI', val: 0 },
          { cls: 'seg-display', label: 'Display Scanout', val: m.native.display.mid }
        ];

        const fgSegs = [
          { cls: 'seg-periph', label: 'Peripherals', val: m.periph.mid },
          { cls: 'seg-cadence', label: 'Input Cadence', val: m.fg.cadence },
          { cls: 'seg-render', label: 'Render & Queue', val: m.fg.renderMid },
          { cls: 'seg-interp', label: 'Interp + AI', val: m.fg.interp.mid },
          { cls: 'seg-display', label: 'Display Scanout', val: m.fg.display.mid }
        ];

        function buildTrack(container, segs) {
          container.innerHTML = segs.map((s) => {
            if (s.val <= 0) return '';
            const pct = (s.val / scaleCeil) * 100;
            const showText = pct >= 7.5;
            return `<div class="bar-seg ${s.cls}" style="width:${pct.toFixed(2)}%" title="${s.label}: ${fmt1(s.val)} ms">${showText ? fmt1(s.val) : ''}</div>`;
          }).join('');
        }

        buildTrack(el.trackNative, natSegs);
        buildTrack(el.trackFg, fgSegs);

        const swatches = ['#94a3b8', '#38bdf8', '#818cf8', '#f59e0b', '#10b981'];
        const names = ['1. Peripherals', '2. Input Cadence', '3. Render & Queue', '4. Interp Hold + AI', '5. Display Scanout'];

        el.stageLegend.innerHTML = names.map((name, i) => `
          <div class="legend-item">
            <div class="legend-top">
              <span class="legend-swatch" style="background:${swatches[i]};"></span>
              <span>${name}</span>
            </div>
            <div class="legend-vals">
              <span class="v-nat" title="Native">N: ${fmt1(natSegs[i].val)}ms</span>
              <span class="v-fg" title="${m.M}x FG">FG: ${fmt1(fgSegs[i].val)}ms</span>
            </div>
          </div>
        `).join('');
      }

      function renderScalingChart(currentMetrics) {
        el.chartFgLegendText.textContent = `${state.fgMode}x Frame Gen`;

        const tiers = [30, 60, 90, 120];
        const points = tiers.map((fps) => ({
          fps,
          data: computeMetrics({ ...state, baseFps: fps })
        }));

        const W = 760;
        const H = 280;
        const pad = { top: 24, right: 34, bottom: 42, left: 52 };
        const plotW = W - pad.left - pad.right;
        const plotH = H - pad.top - pad.bottom;

        let maxMs = 60;
        points.forEach((p) => {
          maxMs = Math.max(maxMs, p.data.native.e2e.mid, p.data.fg.e2e.mid);
        });
        const yMax = Math.ceil((maxMs * 1.15) / 20) * 20;

        const xOf = (idx) => pad.left + (idx / (tiers.length - 1)) * plotW;
        const yOf = (ms) => pad.top + plotH - (ms / yMax) * plotH;

        let svg = '';

        // Horizontal gridlines & Y-axis labels
        const steps = 5;
        for (let i = 0; i <= steps; i++) {
          const val = (yMax / steps) * i;
          const y = yOf(val);
          svg += `<line x1="${pad.left}" y1="${y}" x2="${W - pad.right}" y2="${y}" stroke="#222b3a" stroke-width="1" />`;
          svg += `<text x="${pad.left - 10}" y="${y + 4}" text-anchor="end" fill="#64748b" font-size="11" font-family="ui-monospace, monospace">${Math.round(val)}ms</text>`;
        }

        // 60 FPS Native reference horizontal dashed line (crossover reference)
        const ref60Nat = points[1].data.native.e2e.mid;
        const refY = yOf(ref60Nat);
        svg += `<line x1="${pad.left}" y1="${refY}" x2="${W - pad.right}" y2="${refY}" stroke="#10b981" stroke-width="1.2" stroke-dasharray="5 5" opacity="0.65" />`;
        svg += `<text x="${W - pad.right}" y="${refY - 6}" text-anchor="end" fill="#10b981" font-size="10" font-family="ui-monospace, monospace">60 FPS Native Ref (${fmt1(ref60Nat)} ms)</text>`;

        // Build polylines
        const natPath = points.map((p, i) => `${i === 0 ? 'M' : 'L'}${xOf(i).toFixed(1)},${yOf(p.data.native.e2e.mid).toFixed(1)}`).join(' ');
        const fgPath = points.map((p, i) => `${i === 0 ? 'M' : 'L'}${xOf(i).toFixed(1)},${yOf(p.data.fg.e2e.mid).toFixed(1)}`).join(' ');

        svg += `<path d="${natPath}" fill="none" stroke="#22d3ee" stroke-width="2.5" stroke-linejoin="round" />`;
        svg += `<path d="${fgPath}" fill="none" stroke="#f59e0b" stroke-width="2.5" stroke-linejoin="round" />`;

        // Points, labels, and X-axis ticks
        points.forEach((p, i) => {
          const x = xOf(i);
          const yNat = yOf(p.data.native.e2e.mid);
          const yFg = yOf(p.data.fg.e2e.mid);
          const isCurrent = p.fps === state.baseFps;

          // Vertical guide for current selected preset
          if (isCurrent) {
            svg += `<line x1="${x}" y1="${pad.top}" x2="${x}" y2="${pad.top + plotH}" stroke="#334155" stroke-width="1" stroke-dasharray="3 3" />`;
          }

          // Delta connector bar
          svg += `<line x1="${x}" y1="${yNat}" x2="${x}" y2="${yFg}" stroke="rgba(245,158,11,0.35)" stroke-width="2" />`;

          // Dots
          svg += `<circle cx="${x}" cy="${yNat}" r="${isCurrent ? 6 : 4.5}" fill="#0b0e14" stroke="#22d3ee" stroke-width="2.5" />`;
          svg += `<circle cx="${x}" cy="${yFg}" r="${isCurrent ? 6 : 4.5}" fill="#0b0e14" stroke="#f59e0b" stroke-width="2.5" />`;

          // Value labels
          svg += `<text x="${x}" y="${yFg - 10}" text-anchor="middle" fill="#f59e0b" font-size="11" font-weight="700" font-family="ui-monospace, monospace">${fmt1(p.data.fg.e2e.mid)}ms</text>`;
          svg += `<text x="${x}" y="${yNat + 17}" text-anchor="middle" fill="#22d3ee" font-size="11" font-weight="700" font-family="ui-monospace, monospace">${fmt1(p.data.native.e2e.mid)}ms</text>`;

          // X-axis label
          const xLabel = p.fps === 60 ? '60* FPS' : `${p.fps} FPS`;
          svg += `<text x="${x}" y="${H - 18}" text-anchor="middle" fill="${isCurrent ? '#f1f5f9' : '#94a3b8'}" font-size="11.5" font-weight="${isCurrent ? '700' : '500'}" font-family="ui-monospace, monospace">${xLabel}</text>`;
          svg += `<text x="${x}" y="${H - 4}" text-anchor="middle" fill="#64748b" font-size="10" font-family="ui-monospace, monospace">→ ${Math.round(p.data.fg.dispFps)} FG</text>`;
        });

        el.scalingChart.innerHTML = svg;
      }

      function renderDiagnosis(m) {
        const items = [];

        // 1. VRR / V-Sync Ceiling Warning (critical for 4x/5x/6x MFG)
        if (m.fg.capped) {
          items.push({
            type: 'danger',
            badge: 'VRR CAP HIT',
            html: `<strong>Refresh ceiling throttled your real base FPS:</strong> ${m.M}x FG from ${state.baseFps} FPS wanted <strong>${Math.round(m.fg.rawDispFps)} FPS</strong>, exceeding your ${state.refreshRate} Hz ${state.syncMode.toUpperCase()} cap (${m.fg.capTarget} FPS). To stay under the cap, real rendering was forced down to <strong>${fmt1(m.fg.realFps)} FPS</strong> (${fmt2(m.fg.realFt)} ms/frame), inflating both input cadence and the ${(m.holdFrac * 100).toFixed(1)}% hold buffer.`
          });
        }

        // 2. Base FPS & Feel Assessment
        if (state.baseFps < 45) {
          items.push({
            type: 'danger',
            badge: 'LOW BASE',
            html: `<strong>Heavy rubbery input feel expected:</strong> At ${state.baseFps} FPS base, ${m.M}x FG adds <strong>+${fmt1(m.delta.mid)} ms</strong> (feeling like ~${m.feelFps} FPS native). Lower graphics settings or use DLSS Super Resolution to reach at least 60+ FPS native before enabling Frame Generation.`
          });
        } else if (m.delta.mid <= 12) {
          items.push({
            type: 'good',
            badge: 'SWEET SPOT',
            html: `<strong>High-base efficiency:</strong> Starting from ${state.baseFps} FPS compresses the ${(m.holdFrac * 100).toFixed(1)}% interpolation hold buffer down to <strong>${fmt1(m.fg.interp.mid)} ms</strong> (incl. AI synthesis), keeping total ${m.M}x FG click-to-photon latency at <strong>${fmt1(m.fg.e2e.mid)} ms</strong>.`
          });
        } else {
          items.push({
            type: 'warn',
            badge: 'TRADEOFF',
            html: `<strong>Visual vs. mechanical split:</strong> Motion looks like <strong>${Math.round(m.fg.dispFps)} FPS</strong>, but the <strong>+${fmt1(m.delta.mid)} ms</strong> interpolation tax makes aim and camera movement respond closer to <strong>~${m.feelFps} FPS native</strong>. Great for single-player / scenic titles; avoid for competitive twitch shooters.`
          });
        }

        // 3. Reflex & Bottleneck Interaction
        if (state.reflexMode === 'off') {
          items.push({
            type: 'warn',
            badge: 'REFLEX OFF',
            html: `<strong>Unfair native baseline:</strong> With Reflex OFF while ${state.bottleneck.toUpperCase()}-bound, native rendering carries a render queue penalty. Because DLSS Frame Generation forces Reflex ON internally, enabling ${m.M}x FG looks artificially closer to native than it would against <strong>Native + Reflex ON</strong>.`
          });
        } else if (state.reflexMode === 'boost' && state.bottleneck === 'gpu') {
          items.push({
            type: 'info',
            badge: 'REFLEX + BOOST',
            html: `<strong>GPU-bound (~0 ms Boost delta):</strong> Your GPU clocks are already maxed at 95–99% load, so "+ Boost" adds no extra latency savings over standard Reflex ON—though it remains a safe floor-raiser for CPU-limited dips.`
          });
        } else if (state.reflexMode === 'boost' && state.bottleneck === 'cpu') {
          items.push({
            type: 'good',
            badge: 'REFLEX + BOOST',
            html: `<strong>CPU-bound boost active (-1.5 to -3.5 ms):</strong> Locking GPU boost clocks shaves a few milliseconds off draw and AI synthesis time, though it cannot shrink the structural ${(m.holdFrac * 100).toFixed(1)}% interpolation hold buffer.`
          });
        }

        // 4. Display & LFC Note
        if (m.native.display.lfcActive) {
          items.push({
            type: 'info',
            badge: 'VRR LFC',
            html: `<strong>Low Framerate Compensation active at native:</strong> ${state.baseFps} FPS sits below a typical 48 Hz VRR floor, so the display doubles/triples refreshes while still scanning out at ${state.refreshRate} Hz velocity (${fmt2(1000 / state.refreshRate * (state.scanout === 'center' ? 0.5 : 1))} ms).`
          });
        }

        // 5. Optional Physical Actuation / Rapid Trigger Note
        if (state.showPhysicalNote) {
          const heText = m.switchTech === 'he'
            ? `Your <strong>${m.kbHz} Hz Hall Effect keyboard</strong> (adjustable 0.1–0.4 mm actuation + Rapid Trigger) and high-polling mouse shave roughly <strong>2–10 ms</strong> off physical finger-to-actuation travel compared to standard 2.0 mm mechanical switches.`
            : `Standard mechanical switches (~2.0 mm actuation) add several milliseconds of physical finger travel before electrical polling even starts.`;
          items.push({
            type: 'info',
            badge: 'PERIPHERALS',
            html: `${heText} Note that this physical head start applies equally to Native and ${m.M}x FG—it lowers your absolute reaction floor, but cannot compress the <strong>${fmt1(m.fg.interp.mid)} ms</strong> GPU interpolation hold.`
          });
        }

        el.diagnosisList.innerHTML = items.map((item) => `
          <div class="diag-item ${item.type}">
            <span class="diag-badge">${item.badge}</span>
            <div>${item.html}</div>
          </div>
        `).join('');
      }

      /* ========================================================================
         MAIN UPDATE ORCHESTRATOR
         ======================================================================== */
      function updateAll() {
        const { kbHz } = parseKbPreset(state.kbPreset);
        const holdPct = (((state.fgMode - 1) / state.fgMode) * 100).toFixed(1);

        // Sync active buttons
        el.fpsPresets.querySelectorAll('.preset-btn').forEach((btn) => {
          btn.classList.toggle('active', Number(btn.dataset.fps) === state.baseFps);
        });
        el.fgMultButtons.querySelectorAll('.preset-btn').forEach((btn) => {
          btn.classList.toggle('active', Number(btn.dataset.mult) === state.fgMode);
        });
        el.bottleneckGroup.querySelectorAll('.seg-btn').forEach((btn) => {
          btn.classList.toggle('active', btn.dataset.bottleneck === state.bottleneck);
        });
        el.scanoutGroup.querySelectorAll('.seg-btn').forEach((btn) => {
          btn.classList.toggle('active', btn.dataset.scanout === state.scanout);
        });

        // Update helper pills
        el.nativeIntervalLabel.textContent = `${fmt2(1000 / state.baseFps)} ms/frame`;
        el.holdFractionLabel.textContent = `${holdPct}% hold`;
        el.refreshIntervalLabel.textContent = `${fmt2(1000 / state.refreshRate)} ms cycle`;
        el.mouseWaitLabel.textContent = `${(500 / state.mouseHz).toFixed(3)} ms avg`;
        el.kbWaitLabel.textContent = `${(500 / kbHz).toFixed(3)} ms avg`;

        const metrics = computeMetrics(state);
        renderHeroCards(metrics);
        renderStackedBars(metrics);
        renderScalingChart(metrics);
        renderDiagnosis(metrics);
      }

      /* ========================================================================
         CLIPBOARD SUMMARY & TOAST
         ======================================================================== */
      function showToast(msg) {
        el.toast.textContent = msg;
        el.toast.classList.add('show');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => el.toast.classList.remove('show'), 2400);
      }

      function copySummary() {
        const m = computeMetrics(state);
        const summary = [
          `Frame Generation Latency Estimate (${state.baseFps} FPS Base → ${m.M}x FG)`,
          `Hardware: ${state.refreshRate} Hz ${m.panel.name} (${state.syncMode.toUpperCase()}, ${state.scanout} scanout) | ${state.mouseHz} Hz Mouse | ${m.kbHz} Hz ${m.switchTech === 'he' ? 'Hall Effect' : 'Mechanical'} KB | Reflex: ${state.reflexMode.toUpperCase()} (${state.bottleneck.toUpperCase()}-bound)`,
          `• Native (${Math.round(m.native.fps)} FPS): ${fmt1(m.native.e2e.low)}–${fmt1(m.native.e2e.high)} ms E2E (Mid: ${fmt1(m.native.e2e.mid)} ms | PCL: ${fmt1(m.native.pcl.low)}–${fmt1(m.native.pcl.high)} ms)`,
          `• ${m.M}x FG (${Math.round(m.fg.dispFps)} FPS disp / ${fmt1(m.fg.realFps)} FPS real): ${fmt1(m.fg.e2e.low)}–${fmt1(m.fg.e2e.high)} ms E2E (Mid: ${fmt1(m.fg.e2e.mid)} ms | PCL: ${fmt1(m.fg.pcl.low)}–${fmt1(m.fg.pcl.high)} ms)`,
          `• Net Penalty: ${m.delta.mid >= 0 ? '+' : ''}${fmt1(m.delta.mid)} ms midpoint (feels like ~${m.feelFps} FPS native)`
        ].join('\n');

        const ta = document.createElement('textarea');
        ta.value = summary;
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.select();
        try {
          document.execCommand('copy');
          showToast('Latency summary copied to clipboard!');
        } catch (err) {
          showToast('Unable to copy automatically.');
        } finally {
          document.body.removeChild(ta);
        }
      }

      /* ========================================================================
         EVENT BINDINGS
         ======================================================================== */
      function bindEvents() {
        el.baseFpsRange.addEventListener('input', (e) => {
          state.baseFps = clamp(Number(e.target.value), 20, 240);
          el.baseFpsInput.value = state.baseFps;
          updateAll();
        });

        el.baseFpsInput.addEventListener('input', (e) => {
          const val = Number(e.target.value);
          if (!Number.isNaN(val) && val >= 20 && val <= 240) {
            state.baseFps = Math.round(val);
            el.baseFpsRange.value = state.baseFps;
            updateAll();
          }
        });

        el.baseFpsInput.addEventListener('blur', () => {
          state.baseFps = clamp(Math.round(Number(el.baseFpsInput.value) || 60), 20, 240);
          el.baseFpsInput.value = state.baseFps;
          el.baseFpsRange.value = state.baseFps;
          updateAll();
        });

        el.fpsPresets.addEventListener('click', (e) => {
          const btn = e.target.closest('.preset-btn');
          if (!btn) return;
          state.baseFps = Number(btn.dataset.fps);
          el.baseFpsRange.value = state.baseFps;
          el.baseFpsInput.value = state.baseFps;
          updateAll();
        });

        el.fgMultButtons.addEventListener('click', (e) => {
          const btn = e.target.closest('.preset-btn');
          if (!btn) return;
          state.fgMode = Number(btn.dataset.mult);
          updateAll();
        });

        el.reflexMode.addEventListener('change', (e) => {
          state.reflexMode = e.target.value;
          updateAll();
        });

        el.bottleneckGroup.addEventListener('click', (e) => {
          const btn = e.target.closest('.seg-btn');
          if (!btn) return;
          state.bottleneck = btn.dataset.bottleneck;
          updateAll();
        });

        el.refreshRate.addEventListener('change', (e) => {
          state.refreshRate = Number(e.target.value);
          updateAll();
        });

        el.panelType.addEventListener('change', (e) => {
          state.panelType = e.target.value;
          updateAll();
        });

        el.syncMode.addEventListener('change', (e) => {
          state.syncMode = e.target.value;
          updateAll();
        });

        el.scanoutGroup.addEventListener('click', (e) => {
          const btn = e.target.closest('.seg-btn');
          if (!btn) return;
          state.scanout = btn.dataset.scanout;
          updateAll();
        });

        el.mouseHz.addEventListener('change', (e) => {
          state.mouseHz = Number(e.target.value);
          updateAll();
        });

        el.kbPreset.addEventListener('change', (e) => {
          state.kbPreset = e.target.value;
          updateAll();
        });

        el.showPhysicalNote.addEventListener('change', (e) => {
          state.showPhysicalNote = e.target.checked;
          updateAll();
        });

        el.btnReset.addEventListener('click', () => {
          state = { ...DEFAULTS };
          el.baseFpsRange.value = state.baseFps;
          el.baseFpsInput.value = state.baseFps;
          el.reflexMode.value = state.reflexMode;
          el.refreshRate.value = String(state.refreshRate);
          el.panelType.value = state.panelType;
          el.syncMode.value = state.syncMode;
          el.mouseHz.value = String(state.mouseHz);
          el.kbPreset.value = state.kbPreset;
          el.showPhysicalNote.checked = state.showPhysicalNote;
          updateAll();
          showToast('Reset to defaults.');
        });

        el.btnCopy.addEventListener('click', copySummary);
      }

      // Initialize on load
      bindEvents();
      updateAll();
    })();
  </script>
</body>
</html>
