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
       LAYOUT SHELL (CENTERED SINGLE-COLUMN ACROSS ALL VIEWPORTS)
       ========================================================================== */
    .app-container {
      max-width: 780px;
      margin: 0 auto;
      padding: 20px 20px 48px;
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
      flex-wrap: wrap;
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
      grid-template-columns: 1fr;
      gap: 20px;
      align-items: start;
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
       CONTROLS STACK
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

    .preset-btn:disabled {
      opacity: 0.32;
      cursor: not-allowed;
      border-color: var(--border);
      color: var(--text-muted);
      background: var(--bg-input);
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

    .segmented-control.cols-3 {
      grid-template-columns: repeat(3, 1fr);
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

    .seg-btn:disabled {
      opacity: 0.38;
      cursor: not-allowed;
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
       MAIN DASHBOARD
       ========================================================================== */
    .dashboard-stack {
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    /* Hero Metric Cards */
    .hero-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 14px;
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
      white-space: nowrap;
    }

    .hero-primary-metric {
      font-family: var(--font-mono);
      font-size: 1.75rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      color: var(--text-primary);
      margin-top: 6px;
      line-height: 1.15;
    }

    .hero-primary-metric .unit {
      font-size: 0.95rem;
      font-weight: 600;
      color: var(--text-secondary);
      margin-left: 4px;
    }

    .hero-midpoint {
      font-size: 0.8rem;
      color: var(--text-secondary);
      margin-top: 4px;
    }

    .hero-substats {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      padding-top: 12px;
      border-top: 1px solid var(--border);
    }

    .substat-label {
      font-size: 0.7rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-muted);
      margin-bottom: 2px;
    }

    .substat-val {
      font-family: var(--font-mono);
      font-size: 0.88rem;
      font-weight: 600;
      color: var(--text-primary);
      white-space: nowrap;
    }

    /* ==========================================================================
       5-STAGE STACKED PIPELINE BARS
       ========================================================================== */
    .bar-row {
      margin-bottom: 16px;
    }

    .bar-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 6px;
    }

    .bar-title {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-size: 0.84rem;
      font-weight: 600;
      color: var(--text-primary);
    }

    .dot {
      display: inline-block;
      width: 8px;
      height: 8px;
      border-radius: 50%;
      flex-shrink: 0;
    }

    .bar-total {
      font-family: var(--font-mono);
      font-size: 0.9rem;
      font-weight: 700;
      white-space: nowrap;
    }

    .stacked-track {
      width: 100%;
      height: 30px;
      display: flex;
      border-radius: var(--radius-sm);
      overflow: hidden;
      background: var(--bg-input);
      border: 1px solid var(--border);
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
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 10px;
      padding-top: 14px;
      border-top: 1px solid var(--border);
    }

    @media (max-width: 520px) {
      .stage-legend-grid {
        grid-template-columns: 1fr;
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
        <button id="btnShare" class="btn" type="button" title="Copy shareable link with your current settings">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"></path>
            <path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"></path>
          </svg>
          Copy Share Link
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

    <!-- MAIN SINGLE-COLUMN WORKSPACE -->
    <main class="workspace-grid">
      <!-- SYSTEM CONFIGURATION -->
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
              <input type="range" id="baseFpsRange" min="20" max="540" step="1" value="60" />
              <input type="number" id="baseFpsInput" class="fps-number-input" min="20" max="540" value="60" aria-label="Native Base FPS Value" />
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
              <label class="control-label" for="fgTech">Frame Gen Technology</label>
              <span class="control-value-pill" id="fgTechPill">In-Engine + Reflex</span>
            </div>
            <select id="fgTech">
              <option value="dlss" selected>DLSS Frame Gen (In-Engine)</option>
              <option value="fsr3">FSR 3 Frame Gen (In-Engine)</option>
              <option value="driver">Driver / Lossless Scaling (Post-Process)</option>
            </select>
          </div>

          <div class="control-group">
            <div class="control-label-row">
              <label class="control-label">GPU Generation (Pacing Engine)</label>
            </div>
            <div class="segmented-control" id="gpuGenGroup" role="group" aria-label="GPU Generation">
              <button type="button" class="seg-btn active" data-gpugen="rtx50">RTX 50-Series (HW Flip)</button>
              <button type="button" class="seg-btn" data-gpugen="rtx40">RTX 40-Series (CPU Pacing)</button>
            </div>
          </div>

          <div class="control-group">
            <div class="control-label-row">
              <label class="control-label">Frame Gen Multiplier</label>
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
              <label class="control-label" for="reflexMode">Low-Latency Sync (Reflex / Anti-Lag 2)</label>
            </div>
            <select id="reflexMode">
              <option value="off">OFF (Native Queue Uncapped)</option>
              <option value="on">ON (Reflex / Anti-Lag 2)</option>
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
              <label class="control-label">Output Resolution</label>
              <span class="control-value-pill" id="resCostLabel">1.15 ms AI pass</span>
            </div>
            <div class="segmented-control cols-3" id="resolutionGroup" role="group" aria-label="Output Resolution">
              <button type="button" class="seg-btn" data-res="1080p">1080p</button>
              <button type="button" class="seg-btn active" data-res="1440p">1440p</button>
              <button type="button" class="seg-btn" data-res="4k">4K</button>
            </div>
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
              <label class="control-label">Primary Input Method</label>
            </div>
            <div class="segmented-control" id="inputMethodGroup" role="group" aria-label="Primary Input Method">
              <button type="button" class="seg-btn active" data-input="mouse">Mouse &amp; Keyboard</button>
              <button type="button" class="seg-btn" data-input="controller">Controller / Gamepad</button>
            </div>
          </div>

          <div class="control-group">
            <div class="control-label-row">
              <label class="control-label" for="mouseHz">Mouse / Controller Polling Rate</label>
              <span class="control-value-pill" id="mouseWaitLabel">0.125 ms avg</span>
            </div>
            <select id="mouseHz">
              <option value="125">125 Hz (8.00 ms)</option>
              <option value="250">250 Hz (4.00 ms)</option>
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

      <!-- MAIN DASHBOARD -->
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
                <span class="hero-label" id="heroFgTitle">2x DLSS FG</span>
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
              <div class="hero-primary-metric" id="heroPenaltyRange">+12.0 to +16.0<span class="unit">ms</span></div>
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
                <span id="barFgLabel">2x DLSS FG (112 FPS displayed / 55.9 FPS real)</span>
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
            <h2 class="card-title" id="chartTitle">End-to-End Latency Scaling (30 / 60 / 120 / 180 / 240 Base FPS)</h2>
            <div class="chart-legend-inline">
              <span><i class="dot" style="background: var(--cyan);"></i> Native</span>
              <span><i class="dot" style="background: var(--amber);"></i> <span id="chartFgLegendText">2x DLSS FG</span></span>
              <span><i class="dot" style="background: var(--emerald);"></i> 60 FPS Ref / Crossover</span>
            </div>
          </div>
          <div class="chart-wrapper">
            <svg id="scalingChart" class="chart-svg" viewBox="0 0 760 280" role="img" aria-label="Latency scaling chart comparing Native and Frame Generation across base framerates"></svg>
          </div>
        </section>

        <!-- 4. LIVE HARDWARE & PIPELINE DIAGNOSIS -->
        <section class="card" aria-label="Live Hardware Diagnosis">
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

  <div id="toast" class="toast" role="status" aria-live="polite">Copied to clipboard!</div>

  <script>
    (function () {
      'use strict';

      /* ========================================================================
         CONSTANTS & DEFAULT HARDWARE PRESET
         ======================================================================== */
      // Fixed GPU execution time (ms) for optical-flow & neural synthesis pass at 1440p.
      // Scales naturally across base FPS (smaller % hit at 30 FPS, larger % hit at 120+ FPS).
      const FG_GPU_COST_MS = { 2: 1.15, 3: 1.55, 4: 1.95, 5: 2.35, 6: 2.75 };

      // Output resolution scaling factor for optical-flow / neural synthesis pixel load
      const RES_SCALE = {
        '1080p': 0.65,
        '1440p': 1.0,
        '4k': 1.55
      };

      // Frame Generation technology metadata
      const FG_TECH_META = {
        dlss:   { label: 'DLSS FG',   pill: 'In-Engine + Reflex', forcesReflex: true },
        fsr3:   { label: 'FSR 3 FG',  pill: 'In-Engine (2x max)', forcesReflex: false },
        driver: { label: 'Driver FG', pill: 'Post-Process',       forcesReflex: false }
      };

      // AI optical-flow synthesis & flip metering serial overhead [low, high] in ms at 1440p
      // Scoped strictly to serial presentation/metering cost so it does not double-count FG_GPU_COST_MS
      const AI_SYNTH_COST = {
        2: [0.7, 1.1],
        3: [0.85, 1.3],
        4: [1.0, 1.5],
        5: [1.15, 1.7],
        6: [1.3, 1.9]
      };

      // Panel GtG pixel response & scaler processing floor (ms)
      const PANEL_GTG = {
        oled: { gtg: 0.25, procLow: 0.5, procHigh: 1.0, label: 'OLED' },
        tn:   { gtg: 1.2,  procLow: 0.8, procHigh: 1.5, label: 'TN' },
        ips:  { gtg: 2.0,  procLow: 0.9, procHigh: 1.8, label: 'Fast IPS' },
        va:   { gtg: 4.5,  procLow: 1.2, procHigh: 2.2, label: 'VA' }
      };

      const DEFAULTS = {
        baseFps: 60,
        fgTech: 'dlss',
        gpuGen: 'rtx50',
        fgMode: 2,
        reflexMode: 'boost',
        bottleneck: 'gpu',
        resolution: '1440p',
        refreshRate: 240,
        panelType: 'oled',
        syncMode: 'vrr',
        scanout: 'center',
        inputMethod: 'mouse',
        mouseHz: 4000,
        kbPreset: '8000-he',
        showPhysicalNote: true
      };

      let state = { ...DEFAULTS };

      /* ========================================================================
         DOM REFERENCES
         ======================================================================== */
      const el = {
        baseFpsRange: document.getElementById('baseFpsRange'),
        baseFpsInput: document.getElementById('baseFpsInput'),
        nativeIntervalLabel: document.getElementById('nativeIntervalLabel'),
        fpsPresets: document.getElementById('fpsPresets'),
        fgTech: document.getElementById('fgTech'),
        fgTechPill: document.getElementById('fgTechPill'),
        gpuGenGroup: document.getElementById('gpuGenGroup'),
        fgMultButtons: document.getElementById('fgMultButtons'),
        holdFractionLabel: document.getElementById('holdFractionLabel'),
        reflexMode: document.getElementById('reflexMode'),
        bottleneckGroup: document.getElementById('bottleneckGroup'),
        resolutionGroup: document.getElementById('resolutionGroup'),
        resCostLabel: document.getElementById('resCostLabel'),
        refreshRate: document.getElementById('refreshRate'),
        refreshIntervalLabel: document.getElementById('refreshIntervalLabel'),
        panelType: document.getElementById('panelType'),
        syncMode: document.getElementById('syncMode'),
        scanoutGroup: document.getElementById('scanoutGroup'),
        inputMethodGroup: document.getElementById('inputMethodGroup'),
        mouseHz: document.getElementById('mouseHz'),
        mouseWaitLabel: document.getElementById('mouseWaitLabel'),
        kbPreset: document.getElementById('kbPreset'),
        kbWaitLabel: document.getElementById('kbWaitLabel'),
        showPhysicalNote: document.getElementById('showPhysicalNote'),
        btnReset: document.getElementById('btnReset'),
        btnShare: document.getElementById('btnShare'),
        btnCopy: document.getElementById('btnCopy'),
        toast: document.getElementById('toast'),

        // Hero outputs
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

        // Pipeline Bars
        barScaleNote: document.getElementById('barScaleNote'),
        barNativeLabel: document.getElementById('barNativeLabel'),
        barNativeTotal: document.getElementById('barNativeTotal'),
        trackNative: document.getElementById('trackNative'),
        barFgLabel: document.getElementById('barFgLabel'),
        barFgTotal: document.getElementById('barFgTotal'),
        trackFg: document.getElementById('trackFg'),
        stageLegend: document.getElementById('stageLegend'),

        // Chart & Diagnosis
        chartTitle: document.getElementById('chartTitle'),
        chartFgLegendText: document.getElementById('chartFgLegendText'),
        scalingChart: document.getElementById('scalingChart'),
        diagnosisList: document.getElementById('diagnosisList')
      };

      /* ========================================================================
         HELPERS
         ======================================================================== */
      function parseKbPreset(preset) {
        const [hzStr, tech] = (preset || '8000-he').split('-');
        return {
          kbHz: Number(hzStr) || 8000,
          switchTech: tech === 'he' ? 'Hall Effect' : 'Mechanical'
        };
      }

      // NVIDIA Reflex automatic VRR framerate ceiling: Hz - (Hz^2 / 3600)
      function getVrrCap(hz) {
        return Math.round(hz - (hz * hz) / 3600);
      }

      function fmt1(n) {
        return n.toFixed(1);
      }

      function fmtSigned1(n) {
        return (n >= 0 ? '+' : '') + n.toFixed(1);
      }

      function getMaxMultiplier(cfg) {
        if (cfg.fgTech === 'fsr3') return 2;
        if (cfg.fgTech === 'dlss' && cfg.gpuGen === 'rtx40') return 2;
        return 6;
      }

      function enforceConstraints() {
        const maxMult = getMaxMultiplier(state);
        if (state.fgMode > maxMult) {
          state.fgMode = maxMult;
        }
      }

      let toastTimer = null;
      function showToast(msg) {
        el.toast.textContent = msg;
        el.toast.classList.add('show');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => el.toast.classList.remove('show'), 2200);
      }

      function buildShareUrl() {
        const params = new URLSearchParams();
        params.set('fps', String(state.baseFps));
        params.set('tech', state.fgTech);
        params.set('gpu', state.gpuGen);
        params.set('fg', String(state.fgMode));
        params.set('reflex', state.reflexMode);
        params.set('bn', state.bottleneck);
        params.set('res', state.resolution);
        params.set('hz', String(state.refreshRate));
        params.set('panel', state.panelType);
        params.set('sync', state.syncMode);
        params.set('scan', state.scanout);
        params.set('input', state.inputMethod);
        params.set('mouse', String(state.mouseHz));
        params.set('kb', state.kbPreset);
        const base = window.location.href.split(/[?#]/)[0];
        return `${base}?${params.toString()}`;
      }

      function syncUrlFromState() {
        try {
          const url = buildShareUrl();
          if (window.history && window.history.replaceState && window.location.protocol !== 'about:') {
            window.history.replaceState(null, '', url);
          }
        } catch (err) {
          // Ignore replaceState restrictions in sandboxed preview iframes
        }
      }

      function loadStateFromUrl() {
        try {
          const params = new URLSearchParams(window.location.search);
          if (!params.toString()) return;

          const fps = Number(params.get('fps'));
          if (!Number.isNaN(fps) && fps >= 20 && fps <= 540) state.baseFps = Math.round(fps);

          const tech = params.get('tech');
          if (tech && FG_TECH_META[tech]) state.fgTech = tech;

          const gpu = params.get('gpu');
          if (gpu === 'rtx50' || gpu === 'rtx40') state.gpuGen = gpu;

          const fg = Number(params.get('fg'));
          if ([2, 3, 4, 5, 6].includes(fg)) state.fgMode = fg;

          const reflex = params.get('reflex');
          if (['off', 'on', 'boost'].includes(reflex)) state.reflexMode = reflex;

          const bn = params.get('bn');
          if (bn === 'gpu' || bn === 'cpu') state.bottleneck = bn;

          const res = params.get('res');
          if (res && RES_SCALE[res]) state.resolution = res;

          const hz = Number(params.get('hz'));
          if ([60, 120, 144, 165, 240, 360, 480, 540].includes(hz)) state.refreshRate = hz;

          const panel = params.get('panel');
          if (panel && PANEL_GTG[panel]) state.panelType = panel;

          const sync = params.get('sync');
          if (['vrr', 'off', 'vsync'].includes(sync)) state.syncMode = sync;

          const scan = params.get('scan');
          if (scan === 'center' || scan === 'bottom') state.scanout = scan;

          const input = params.get('input');
          if (input === 'mouse' || input === 'controller') state.inputMethod = input;

          const mouse = Number(params.get('mouse'));
          if ([125, 250, 500, 1000, 2000, 4000, 8000].includes(mouse)) state.mouseHz = mouse;

          const kb = params.get('kb');
          if (['1000-mech', '1000-he', '4000-he', '8000-he'].includes(kb)) state.kbPreset = kb;

          enforceConstraints();
        } catch (err) {
          // Fallback silently to defaults on malformed URL
        }
      }

      /* ========================================================================
         CORE LATENCY PIPELINE MODEL
         ======================================================================== */
      function computeMetrics(cfg) {
        const M = cfg.fgMode;
        const resScale = RES_SCALE[cfg.resolution] || 1.0;
        const techMeta = FG_TECH_META[cfg.fgTech] || FG_TECH_META.dlss;
        const isController = cfg.inputMethod === 'controller';
        const [baseAiLow, baseAiHigh] = AI_SYNTH_COST[M] || [0.7, 1.1];
        const aiLow = baseAiLow * (0.85 + 0.15 * resScale);
        const aiHigh = baseAiHigh * (0.85 + 0.15 * resScale);
        const panel = PANEL_GTG[cfg.panelType] || PANEL_GTG.oled;
        const { kbHz, switchTech } = parseKbPreset(cfg.kbPreset);

        // --- 1. Peripheral Electrical Latency (ms) ---
        // Average USB polling wait = 500 / Hz, plus sensor/firmware debounce floor.
        // Controller mode isolates gamepad polling and excludes keyboard polling.
        const mousePollAvg = 500 / cfg.mouseHz;
        const kbPollAvg = 500 / kbHz;
        const periphLow = mousePollAvg + 0.2;
        const periphHigh = isController
          ? (mousePollAvg + 0.65)
          : (Math.max(mousePollAvg, kbPollAvg) + 0.65);
        const periphMid = (periphLow + periphHigh) / 2;

        // --- 2. Display Scanout + Pixel Response + Processing (ms) ---
        const refreshCycle = 1000 / cfg.refreshRate;
        const scanoutFrac = cfg.scanout === 'center' ? 0.5 : 1.0;

        function calcDisplay(fps, isReflexActive, isVsyncCapped) {
          let effectiveScanoutMs = refreshCycle * scanoutFrac;
          let syncLow = 0;
          let syncHigh = 0;
          let lfcActive = false;
          let vrrDisengaged = false;

          if (cfg.syncMode === 'vrr') {
            if (fps > cfg.refreshRate) {
              // Exceeding monitor max refresh disengages VRR (falls back to tearing scanout)
              vrrDisengaged = true;
              effectiveScanoutMs = refreshCycle * 0.5;
            } else if (fps < 48 && cfg.refreshRate >= 120) {
              lfcActive = true;
              syncLow = 0.0;
              syncHigh = 0.8;
            }
          } else if (cfg.syncMode === 'off') {
            // Tearing presents at a random vertical phase, so average wait to reach
            // ANY fixed screen line (center or bottom) is strictly 0.5 * refreshCycle
            effectiveScanoutMs = refreshCycle * 0.5;
          } else if (cfg.syncMode === 'vsync') {
            if (isVsyncCapped && !isReflexActive) {
              // Fixed-refresh V-Sync cap with Reflex OFF saturates the swapchain (2–3 cycles)
              syncLow = refreshCycle * 1.8;
              syncHigh = refreshCycle * 2.8;
            } else {
              // Uncapped or Reflex-throttled V-Sync: V-Blank alignment wait (~0.55 cycles avg)
              syncLow = refreshCycle * 0.35;
              syncHigh = refreshCycle * 0.75;
            }
          }

          const low = Math.max(0.5, effectiveScanoutMs + panel.gtg + panel.procLow + syncLow);
          const high = Math.max(low + 0.2, effectiveScanoutMs + panel.gtg + panel.procHigh + syncHigh);
          return { low, high, mid: (low + high) / 2, lfcActive, vrrDisengaged };
        }

        // --- 3. Native Pipeline ---
        let nativeFps = cfg.baseFps;
        let nativeCappedBySync = false;
        const vrrCap = getVrrCap(cfg.refreshRate);

        if (cfg.syncMode === 'vsync' && nativeFps >= cfg.refreshRate) {
          nativeFps = cfg.refreshRate;
          nativeCappedBySync = true;
        } else if (cfg.syncMode === 'vrr' && cfg.reflexMode !== 'off' && nativeFps > vrrCap) {
          nativeFps = vrrCap;
          nativeCappedBySync = true;
        }

        const uncappedNatFt = 1000 / cfg.baseFps;
        const nativeFt = 1000 / nativeFps;
        const natCadence = 0.5 * nativeFt;

        // GPU draw time obeys uncapped render speed even when a cap sleeps the CPU between frames
        const natRenderFt = Math.min(nativeFt, uncappedNatFt);
        let natRenderLow = 1.0 * natRenderFt;
        let natRenderHigh = 1.48 * natRenderFt;

        // Baseline Native+Reflex ON reference (used to prevent false "Sweet Spot" verdicts when Reflex is OFF)
        const natReflexRefPclMid = natCadence + 1.24 * natRenderFt;

        if (cfg.reflexMode === 'off') {
          if (cfg.bottleneck === 'gpu') {
            // 1–2 frame CPU-to-GPU render queue
            natRenderLow += 1.0 * natRenderFt;
            natRenderHigh += 1.75 * natRenderFt;
          } else {
            natRenderLow += 0.15 * natRenderFt;
            natRenderHigh += 0.35 * natRenderFt;
          }
        } else if (cfg.reflexMode === 'boost' && cfg.bottleneck === 'cpu') {
          // + Boost locks GPU clocks high during CPU-bound dips (scales smoothly at high FPS)
          const boostLow = Math.min(1.8, 0.14 * natRenderFt);
          const boostHigh = Math.min(3.2, 0.24 * natRenderFt);
          natRenderLow = Math.max(0.55 * natRenderFt, natRenderLow - boostLow);
          natRenderHigh = Math.max(0.85 * natRenderFt, natRenderHigh - boostHigh);
        }

        const natPclLow = natCadence + natRenderLow;
        const natPclHigh = natCadence + natRenderHigh;
        const natPclMid = (natPclLow + natPclHigh) / 2;

        const natDisp = calcDisplay(
          nativeFps,
          cfg.reflexMode !== 'off',
          nativeCappedBySync && cfg.syncMode === 'vsync'
        );
        const natE2ELow = periphLow + natPclLow + natDisp.low;
        const natE2EHigh = periphHigh + natPclHigh + natDisp.high;
        const natE2EMid = (natE2ELow + natE2EHigh) / 2;

        // --- 4. Frame Generation Pipeline (2x–6x) ---
        // DLSS FG forces Reflex ON internally; FSR 3 and Driver/LSFG follow the user's Reflex setting.
        const fgReflexActive = techMeta.forcesReflex || cfg.reflexMode !== 'off';
        const baseFt = 1000 / cfg.baseFps;
        const techGpuMult = cfg.fgTech === 'driver' ? 1.15 : 1.0;
        const rawGpuCostMs = (FG_GPU_COST_MS[M] || 1.15) * resScale * techGpuMult;
        const effectiveFgCostMs = cfg.bottleneck === 'cpu' ? rawGpuCostMs * 0.3 : rawGpuCostMs;
        const rawRealFt = baseFt + effectiveFgCostMs;
        const rawRealFps = 1000 / rawRealFt;
        const overheadPct = (1 - rawRealFps / cfg.baseFps) * 100;
        const rawDispFps = rawRealFps * M;

        let fgDispFps = rawDispFps;
        let fgRealFps = rawRealFps;
        let fgCapped = false;
        let fgCapTarget = null;

        if (cfg.fgTech === 'driver') {
          // Post-process FG runs outside the game engine: in-game Reflex only caps the REAL game FPS,
          // so under VRR the multiplied output can overshoot the monitor unless manually capped.
          // Under fixed-refresh V-Sync ON, display output still cannot exceed refreshRate.
          if (cfg.syncMode === 'vrr' && fgReflexActive && rawRealFps > vrrCap) {
            fgRealFps = vrrCap;
            fgDispFps = vrrCap * M;
            fgCapped = true;
            fgCapTarget = vrrCap;
          } else if (cfg.syncMode === 'vsync' && rawDispFps >= cfg.refreshRate) {
            fgDispFps = cfg.refreshRate;
            fgRealFps = Math.min(rawRealFps, cfg.refreshRate / M);
            fgCapped = true;
            fgCapTarget = cfg.refreshRate;
          }
        } else {
          // In-engine FG (DLSS FG / FSR 3) paces displayed output against the VRR / V-Sync ceiling
          if (cfg.syncMode === 'vrr' && fgReflexActive && rawDispFps > vrrCap) {
            fgDispFps = vrrCap;
            fgRealFps = vrrCap / M;
            fgCapped = true;
            fgCapTarget = vrrCap;
          } else if (cfg.syncMode === 'vsync' && rawDispFps >= cfg.refreshRate) {
            fgDispFps = cfg.refreshRate;
            fgRealFps = cfg.refreshRate / M;
            fgCapped = true;
            fgCapTarget = cfg.refreshRate;
          }
        }

        const fgRealFt = 1000 / fgRealFps;
        const fgCadence = 0.5 * fgRealFt;

        // GPU draw time stays tied to uncapped render time (rawRealFt) even when capped by VRR/V-Sync
        const fgRenderFt = Math.min(fgRealFt, rawRealFt);
        let fgRenderLow = 1.0 * fgRenderFt;
        let fgRenderHigh = 1.48 * fgRenderFt;

        if (!fgReflexActive) {
          // FSR 3 / Driver FG without Reflex or Anti-Lag retains the CPU-to-GPU render queue
          if (cfg.bottleneck === 'gpu') {
            fgRenderLow += 0.9 * fgRenderFt;
            fgRenderHigh += 1.65 * fgRenderFt;
          } else {
            fgRenderLow += 0.15 * fgRenderFt;
            fgRenderHigh += 0.35 * fgRenderFt;
          }
        } else if (cfg.reflexMode === 'boost' && cfg.bottleneck === 'cpu') {
          const fgBoostLow = Math.min(2.0, 0.15 * fgRenderFt);
          const fgBoostHigh = Math.min(3.5, 0.25 * fgRenderFt);
          fgRenderLow = Math.max(0.55 * fgRenderFt, fgRenderLow - fgBoostLow);
          fgRenderHigh = Math.max(0.85 * fgRenderFt, fgRenderHigh - fgBoostHigh);
        }

        // Interpolation hold buffer: (M - 1) / M of paced real frame interval + pacing variance + AI synthesis
        // RTX 50-Series Hardware Flip Metering tightens upper pacing variance vs. RTX 40-Series CPU pacing
        const holdFrac = (M - 1) / M;
        const pacingJitterFrac = (cfg.fgTech === 'dlss' && cfg.gpuGen === 'rtx50') ? 0.12 : 0.22;
        const driverCaptureLow = cfg.fgTech === 'driver' ? (0.5 * fgRealFt + 2.0) : 0;
        const driverCaptureHigh = cfg.fgTech === 'driver' ? (1.0 * fgRealFt + 4.0) : 0;

        const interpLow = holdFrac * fgRealFt + aiLow + driverCaptureLow;
        const interpHigh = (holdFrac + pacingJitterFrac) * fgRealFt + aiHigh + driverCaptureHigh;
        const interpMid = (interpLow + interpHigh) / 2;

        const fgPclLow = fgCadence + fgRenderLow + interpLow;
        const fgPclHigh = fgCadence + fgRenderHigh + interpHigh;
        const fgPclMid = (fgPclLow + fgPclHigh) / 2;

        const fgDisp = calcDisplay(
          fgDispFps,
          fgReflexActive,
          fgCapped && cfg.syncMode === 'vsync'
        );
        const fgE2ELow = periphLow + fgPclLow + fgDisp.low;
        const fgE2EHigh = periphHigh + fgPclHigh + fgDisp.high;
        const fgE2EMid = (fgE2ELow + fgE2EHigh) / 2;

        // --- 5. Deltas & Equivalent Mechanical Feel ---
        const deltaLow = fgE2ELow - natE2ELow;
        const deltaHigh = fgE2EHigh - natE2EHigh;
        const deltaMid = fgE2EMid - natE2EMid;
        const deltaPct = natE2EMid > 0 ? (deltaMid / natE2EMid) * 100 : 0;

        // Fair latency tax vs. Native+Reflex ON (avoids false "Sweet Spot" when Reflex is OFF)
        const unfairReflexBaseline = (cfg.reflexMode === 'off' && techMeta.forcesReflex);
        const fairDeltaMid = unfairReflexBaseline
          ? (fgE2EMid - (periphMid + natReflexRefPclMid + natDisp.mid))
          : deltaMid;

        // Native Reflex ON PCL midpoint = (0.5 + 1.24) * (1000 / FPS) = 1740 / FPS
        const feelNativeFps = Math.max(10, Math.round(1740 / fgPclMid));
        const visualGainFps = Math.round(fgDispFps - nativeFps);
        const visualGainRatio = fgDispFps / nativeFps;

        return {
          M,
          techMeta,
          fgReflexActive,
          unfairReflexBaseline,
          holdFrac,
          overheadPct,
          rawGpuCostMs,
          effectiveFgCostMs,
          vrrCap,
          refreshCycle,
          kbHz,
          switchTech,
          panelLabel: panel.label,
          periph: { low: periphLow, high: periphHigh, mid: periphMid, mousePollAvg, kbPollAvg },
          native: {
            fps: nativeFps,
            ft: nativeFt,
            capped: nativeCappedBySync,
            cadence: natCadence,
            renderMid: (natRenderLow + natRenderHigh) / 2,
            pclLow: natPclLow,
            pclHigh: natPclHigh,
            pclMid: natPclMid,
            disp: natDisp,
            e2eLow: natE2ELow,
            e2eHigh: natE2EHigh,
            e2eMid: natE2EMid
          },
          fg: {
            dispFps: fgDispFps,
            realFps: fgRealFps,
            realFt: fgRealFt,
            capped: fgCapped,
            capTarget: fgCapTarget,
            cadence: fgCadence,
            renderMid: (fgRenderLow + fgRenderHigh) / 2,
            interpLow,
            interpHigh,
            interpMid,
            pclLow: fgPclLow,
            pclHigh: fgPclHigh,
            pclMid: fgPclMid,
            disp: fgDisp,
            e2eLow: fgE2ELow,
            e2eHigh: fgE2EHigh,
            e2eMid: fgE2EMid
          },
          delta: {
            low: deltaLow,
            high: deltaHigh,
            mid: deltaMid,
            fairMid: fairDeltaMid,
            pct: deltaPct,
            feelNativeFps,
            visualGainFps,
            visualGainRatio
          }
        };
      }

      /* ========================================================================
         RENDERING: CONTROLS, HERO CARDS, 5-STAGE BARS, SVG CHART, DIAGNOSIS
         ======================================================================== */
      function renderAll() {
        enforceConstraints();
        syncUrlFromState();
        const m = computeMetrics(state);
        const maxMult = getMaxMultiplier(state);
        const isController = state.inputMethod === 'controller';
        const isDlss = state.fgTech === 'dlss';

        // Update inline pill labels
        el.nativeIntervalLabel.textContent = `${(1000 / state.baseFps).toFixed(2)} ms/frame`;
        el.fgTechPill.textContent = m.techMeta.pill;
        el.holdFractionLabel.textContent = `${(m.holdFrac * 100).toFixed(1)}% hold`;
        el.resCostLabel.textContent = `${m.rawGpuCostMs.toFixed(2)} ms AI pass`;
        el.refreshIntervalLabel.textContent = `${m.refreshCycle.toFixed(2)} ms cycle`;
        el.mouseWaitLabel.textContent = `${m.periph.mousePollAvg.toFixed(3)} ms avg`;
        el.kbWaitLabel.textContent = isController ? 'N/A (Gamepad)' : `${m.periph.kbPollAvg.toFixed(3)} ms avg`;
        el.kbPreset.disabled = isController;
        el.kbPreset.style.opacity = isController ? '0.45' : '1';

        // Disable GPU Generation pacing toggle when non-DLSS tech is selected
        el.gpuGenGroup.style.opacity = isDlss ? '1' : '0.45';
        el.gpuGenGroup.querySelectorAll('.seg-btn').forEach(btn => {
          btn.disabled = !isDlss;
          btn.title = isDlss ? '' : 'Hardware Flip Metering toggle applies only to DLSS Frame Gen';
        });

        // Sync preset active states & multiplier hardware gating
        el.fpsPresets.querySelectorAll('.preset-btn').forEach(btn => {
          btn.classList.toggle('active', Number(btn.dataset.fps) === state.baseFps);
        });
        el.fgMultButtons.querySelectorAll('.preset-btn').forEach(btn => {
          const mult = Number(btn.dataset.mult);
          const disallowed = mult > maxMult;
          btn.disabled = disallowed;
          btn.title = disallowed
            ? (state.fgTech === 'fsr3' ? 'FSR 3 supports up to 2x Frame Gen' : '3x–6x Multi Frame Gen requires RTX 50-Series')
            : '';
          btn.classList.toggle('active', mult === state.fgMode);
        });

        // 1. Hero Cards
        el.heroNativeFpsPill.textContent = `${Math.round(m.native.fps)} FPS`;
        el.heroNativeE2E.innerHTML = `${fmt1(m.native.e2eLow)}–${fmt1(m.native.e2eHigh)}<span class="unit">ms</span>`;
        el.heroNativeMid.textContent = `Midpoint: ${fmt1(m.native.e2eMid)} ms click-to-photon`;
        el.heroNativePcl.textContent = `${fmt1(m.native.pclLow)}–${fmt1(m.native.pclHigh)} ms`;
        el.heroExternalFloor.textContent = `${fmt1(m.periph.low + m.native.disp.low)}–${fmt1(m.periph.high + m.native.disp.high)} ms`;

        el.heroFgTitle.textContent = `${m.M}x ${m.techMeta.label}`;
        el.heroFgFpsPill.textContent = `${Math.round(m.fg.dispFps)} FPS`;
        el.heroFgE2E.innerHTML = `${fmt1(m.fg.e2eLow)}–${fmt1(m.fg.e2eHigh)}<span class="unit">ms</span>`;
        el.heroFgMid.textContent = `Midpoint: ${fmt1(m.fg.e2eMid)} ms click-to-photon`;
        el.heroFgPcl.textContent = `${fmt1(m.fg.pclLow)}–${fmt1(m.fg.pclHigh)} ms`;
        el.heroFgRealFps.textContent = `${m.fg.realFps.toFixed(1)} FPS`;

        const dLow = Math.min(m.delta.low, m.delta.high);
        const dHigh = Math.max(m.delta.low, m.delta.high);
        el.heroPenaltyPct.textContent = `${m.delta.pct >= 0 ? '+' : ''}${Math.round(m.delta.pct)}%`;
        el.heroPenaltyRange.innerHTML = `${fmtSigned1(dLow)} to ${fmtSigned1(dHigh)}<span class="unit">ms</span>`;
        el.heroPenaltyMid.textContent = `Midpoint delta: ${fmtSigned1(m.delta.mid)} ms`;
        el.heroFeelFps.textContent = `~${m.delta.feelNativeFps} FPS Native`;
        el.heroVisualGain.textContent = `${m.delta.visualGainFps >= 0 ? '+' : ''}${m.delta.visualGainFps} FPS (${m.delta.visualGainRatio.toFixed(2)}x)`;

        el.heroPenaltyCard.classList.remove('penalty-low', 'penalty-mid', 'penalty-high');
        const severityTax = m.delta.fairMid;
        if (severityTax <= 10) {
          el.heroPenaltyCard.classList.add('penalty-low');
        } else if (severityTax <= 20) {
          el.heroPenaltyCard.classList.add('penalty-mid');
        } else {
          el.heroPenaltyCard.classList.add('penalty-high');
        }

        // 2. 5-Stage Stacked Pipeline Bars
        renderPipelineBars(m);

        // 3. Scaling Chart
        el.chartFgLegendText.textContent = `${m.M}x ${m.techMeta.label}`;
        renderScalingChart(m);

        // 4. Diagnosis
        renderDiagnosis(m);
      }

      function renderPipelineBars(m) {
        const maxVal = Math.max(m.native.e2eMid, m.fg.e2eMid);
        const scaleMax = Math.ceil(maxVal / 15) * 15 || 60;
        el.barScaleNote.textContent = `Scale: 0 – ${scaleMax} ms`;

        el.barNativeLabel.textContent = `Native (${Math.round(m.native.fps)} FPS)`;
        el.barNativeTotal.textContent = `${fmt1(m.native.e2eMid)} ms`;
        el.barFgLabel.textContent = `${m.M}x ${m.techMeta.label} (${Math.round(m.fg.dispFps)} FPS displayed / ${m.fg.realFps.toFixed(1)} FPS real)`;
        el.barFgTotal.textContent = `${fmt1(m.fg.e2eMid)} ms`;

        const stages = [
          { key: 'periph',  cls: 'seg-periph',  color: '#94a3b8', name: '1. Peripherals',    nat: m.periph.mid,       fg: m.periph.mid },
          { key: 'cadence', cls: 'seg-cadence', color: '#38bdf8', name: '2. Input Cadence',  nat: m.native.cadence,   fg: m.fg.cadence },
          { key: 'render',  cls: 'seg-render',  color: '#818cf8', name: '3. Render & Queue', nat: m.native.renderMid, fg: m.fg.renderMid },
          { key: 'interp',  cls: 'seg-interp',  color: '#f59e0b', name: '4. Interp Hold + AI', nat: 0,                fg: m.fg.interpMid },
          { key: 'display', cls: 'seg-display', color: '#10b981', name: '5. Display Scanout', nat: m.native.disp.mid, fg: m.fg.disp.mid }
        ];

        function buildTrackHtml(isFg) {
          return stages.map(s => {
            const val = isFg ? s.fg : s.nat;
            if (val <= 0.01) return '';
            const pct = (val / scaleMax) * 100;
            const showLabel = pct >= 7.5;
            return `<div class="bar-seg ${s.cls}" style="width:${pct.toFixed(2)}%" title="${s.name}: ${fmt1(val)} ms">${showLabel ? fmt1(val) : ''}</div>`;
          }).join('');
        }

        el.trackNative.innerHTML = buildTrackHtml(false);
        el.trackFg.innerHTML = buildTrackHtml(true);

        el.stageLegend.innerHTML = stages.map(s => `
          <div class="legend-item">
            <div class="legend-top">
              <span class="legend-swatch" style="background:${s.color};"></span>
              <span>${s.name}</span>
            </div>
            <div class="legend-vals">
              <span class="v-nat">N: ${fmt1(s.nat)}ms</span>
              <span class="v-fg">FG: ${fmt1(s.fg)}ms</span>
            </div>
          </div>
        `).join('');
      }

      function getChartTiers(refreshRate) {
        const map = {
          60:  [20, 30, 45, 60],
          120: [30, 60, 90, 120],
          144: [30, 60, 90, 120, 144],
          165: [30, 60, 90, 120, 165],
          240: [30, 60, 120, 180, 240],
          360: [30, 60, 120, 240, 360],
          480: [30, 60, 120, 240, 480],
          540: [30, 60, 120, 240, 360, 540]
        };
        return map[refreshRate] || [30, 60, 120, 180, 240];
      }

      function renderScalingChart() {
        const tiers = getChartTiers(state.refreshRate);
        el.chartTitle.textContent = `End-to-End Latency Scaling (${tiers.join(' / ')} Base FPS — ${state.refreshRate} Hz)`;

        const points = tiers.map(fps => {
          const res = computeMetrics({ ...state, baseFps: fps });
          return {
            fps,
            nat: res.native.e2eMid,
            fg: res.fg.e2eMid,
            fgDisp: Math.round(res.fg.dispFps)
          };
        });

        const W = 760, H = 280;
        const pad = { top: 26, right: 38, bottom: 48, left: 52 };
        const plotW = W - pad.left - pad.right;
        const plotH = H - pad.top - pad.bottom;

        const maxData = Math.max(...points.map(p => Math.max(p.nat, p.fg)));
        const yMax = Math.ceil(maxData / 20) * 20 || 120;
        const yTicks = 5;

        const xForIdx = i => pad.left + (plotW / (points.length - 1)) * i;
        const yForVal = v => pad.top + plotH - (v / yMax) * plotH;

        let svg = '';

        // Horizontal gridlines & Y-axis labels
        for (let i = 0; i <= yTicks; i++) {
          const val = (yMax / yTicks) * i;
          const y = yForVal(val);
          svg += `<line x1="${pad.left}" y1="${y.toFixed(1)}" x2="${W - pad.right}" y2="${y.toFixed(1)}" stroke="#1e2738" stroke-width="1" />`;
          svg += `<text x="${pad.left - 10}" y="${(y + 4).toFixed(1)}" text-anchor="end" fill="#64748b" font-family="ui-monospace, monospace" font-size="11">${Math.round(val)}ms</text>`;
        }

        // 60 FPS Native reference / crossover line
        const ref60 = points.find(p => p.fps === 60);
        if (ref60) {
          const refY = yForVal(ref60.nat);
          const refAtRightEdge = points[points.length - 1].fps === 60;
          const refLabelX = refAtRightEdge ? (pad.left + 6) : (W - pad.right - 4);
          const refAnchor = refAtRightEdge ? 'start' : 'end';
          svg += `<line x1="${pad.left}" y1="${refY.toFixed(1)}" x2="${W - pad.right}" y2="${refY.toFixed(1)}" stroke="#10b981" stroke-width="1.2" stroke-dasharray="5 5" opacity="0.7" />`;
          svg += `<text x="${refLabelX}" y="${(refY - 6).toFixed(1)}" text-anchor="${refAnchor}" fill="#10b981" font-family="ui-monospace, monospace" font-size="10.5" font-weight="600">60 FPS Native Ref (${fmt1(ref60.nat)} ms)</text>`;
        }

        // Shaded area between FG and Native curves
        const areaTop = points.map((p, i) => `${xForIdx(i).toFixed(1)},${yForVal(p.fg).toFixed(1)}`).join(' L ');
        const areaBot = [...points].reverse().map((p, revIdx) => {
          const i = points.length - 1 - revIdx;
          return `${xForIdx(i).toFixed(1)},${yForVal(p.nat).toFixed(1)}`;
        }).join(' L ');
        svg += `<path d="M ${areaTop} L ${areaBot} Z" fill="rgba(245, 158, 11, 0.08)" />`;

        // Lines
        const natPath = points.map((p, i) => `${i === 0 ? 'M' : 'L'} ${xForIdx(i).toFixed(1)} ${yForVal(p.nat).toFixed(1)}`).join(' ');
        const fgPath  = points.map((p, i) => `${i === 0 ? 'M' : 'L'} ${xForIdx(i).toFixed(1)} ${yForVal(p.fg).toFixed(1)}`).join(' ');

        svg += `<path d="${natPath}" fill="none" stroke="#22d3ee" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" />`;
        svg += `<path d="${fgPath}" fill="none" stroke="#f59e0b" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" />`;

        // Data points & labels
        points.forEach((p, i) => {
          const x = xForIdx(i);
          const yNat = yForVal(p.nat);
          const yFg = yForVal(p.fg);
          const isCurrent = p.fps === state.baseFps;

          // Vertical guide
          svg += `<line x1="${x.toFixed(1)}" y1="${pad.top}" x2="${x.toFixed(1)}" y2="${pad.top + plotH}" stroke="${isCurrent ? 'rgba(34,211,238,0.22)' : '#1a2130'}" stroke-width="${isCurrent ? '1.5' : '1'}" />`;

          // Dynamically position labels so Native and FG never collide even when Reflex OFF inverts the curves
          const fgIsHigherLatency = p.fg >= p.nat;
          const fgLabelY = fgIsHigherLatency ? (yFg - 10) : (yFg + 18);
          const natLabelY = fgIsHigherLatency ? (yNat + 18) : (yNat - 10);

          // FG point & label
          svg += `<circle cx="${x.toFixed(1)}" cy="${yFg.toFixed(1)}" r="${isCurrent ? 6 : 4.5}" fill="#f59e0b" stroke="#0b0e14" stroke-width="2" />`;
          svg += `<text x="${x.toFixed(1)}" y="${fgLabelY.toFixed(1)}" text-anchor="middle" fill="#f59e0b" font-family="ui-monospace, monospace" font-size="11" font-weight="700">${fmt1(p.fg)}ms</text>`;

          // Native point & label
          svg += `<circle cx="${x.toFixed(1)}" cy="${yNat.toFixed(1)}" r="${isCurrent ? 6 : 4.5}" fill="#22d3ee" stroke="#0b0e14" stroke-width="2" />`;
          svg += `<text x="${x.toFixed(1)}" y="${natLabelY.toFixed(1)}" text-anchor="middle" fill="#22d3ee" font-family="ui-monospace, monospace" font-size="11" font-weight="700">${fmt1(p.nat)}ms</text>`;

          // X-axis tier label
          svg += `<text x="${x.toFixed(1)}" y="${H - 22}" text-anchor="middle" fill="${isCurrent ? '#f1f5f9' : '#94a3b8'}" font-family="ui-monospace, monospace" font-size="11.5" font-weight="${isCurrent ? '700' : '600'}">${p.fps}${p.fps === 60 ? '*' : ''} FPS</text>`;
          svg += `<text x="${x.toFixed(1)}" y="${H - 7}" text-anchor="middle" fill="#64748b" font-family="ui-monospace, monospace" font-size="10">→ ${p.fgDisp} FG</text>`;
        });

        el.scalingChart.innerHTML = svg;
      }

      function renderDiagnosis(m) {
        const items = [];
        const isController = state.inputMethod === 'controller';

        // 1. VRR / V-Sync Ceiling Warning & VRR Disengagement
        if (m.fg.capped && (state.fgTech !== 'driver' || state.syncMode === 'vsync')) {
          const capLabel = state.syncMode === 'vrr' ? `Reflex VRR cap (${m.fg.capTarget} FPS)` : `V-Sync ceiling (${m.fg.capTarget} Hz)`;
          items.push({
            type: 'danger',
            badge: 'CAP HIT',
            html: `<strong>${m.M}x ${m.techMeta.label} hit your ${capLabel}:</strong> To stay under ${m.fg.capTarget} FPS displayed, your GPU is forced to throttle real base rendering down to <strong>${m.fg.realFps.toFixed(1)} FPS</strong> (${m.fg.capTarget} ÷ ${m.M}), inflating both input cadence and the ${(m.holdFrac * 100).toFixed(1)}% interpolation hold. Drop the multiplier or use a higher refresh rate.`
          });
        }

        if (m.fg.disp.vrrDisengaged || m.native.disp.vrrDisengaged) {
          const who = (m.fg.disp.vrrDisengaged && m.native.disp.vrrDisengaged)
            ? 'Both Native and FG'
            : (m.fg.disp.vrrDisengaged ? `${m.M}x ${m.techMeta.label} (${Math.round(m.fg.dispFps)} FPS)` : `Native (${Math.round(m.native.fps)} FPS)`);
          const tip = state.fgTech === 'driver'
            ? `In-game Reflex cannot see Driver / Lossless Scaling's ${m.M}x output—manually cap your game to <strong>${Math.floor(m.vrrCap / m.M)} FPS</strong> so multiplied frames stay inside VRR.`
            : `Enable NVIDIA Reflex or cap FPS below <strong>${m.vrrCap} FPS</strong> to keep FreeSync / G-Sync engaged.`;
          items.push({
            type: 'warn',
            badge: 'VRR OVERRUN',
            html: `<strong>VRR disengaged above ${state.refreshRate} Hz:</strong> ${who} exceeds your monitor's maximum refresh rate, falling back to screen tearing (or V-Sync queuing if forced in driver). ${tip}`
          });
        }

        // 2. Mechanical Feel vs. Visual Smoothness Tradeoff (Mouse vs. Controller aware, fair Reflex baseline)
        const taxForVerdict = m.delta.fairMid;
        if (m.fg.realFps < 45) {
          items.push({
            type: 'danger',
            badge: 'HIGH LAG',
            html: isController
              ? `<strong>Heavy input lag zone (Controller):</strong> Even though analog sticks mask mild latency better than a mouse, <strong>${m.fg.realFps.toFixed(1)} real FPS</strong> feeding ${m.M}x ${m.techMeta.label} pushes total delay to <strong>${fmt1(m.fg.e2eMid)} ms</strong> (~${m.delta.feelNativeFps} FPS feel). Lower settings or use upscaling to raise base FPS first.`
              : `<strong>Heavy rubber-banding zone (Mouse):</strong> With only <strong>${m.fg.realFps.toFixed(1)} real FPS</strong> feeding ${m.M}x ${m.techMeta.label}, the ${(m.holdFrac * 100).toFixed(1)}% interpolation hold adds <strong>${fmt1(m.fg.interpMid)} ms</strong> on its own. Motion looks like ${Math.round(m.fg.dispFps)} FPS, but mouse aim responds closer to <strong>~${m.delta.feelNativeFps} FPS native</strong>.`
          });
        } else if (taxForVerdict <= (isController ? 18 : 11)) {
          items.push({
            type: 'good',
            badge: isController ? 'CONTROLLER OK' : 'SWEET SPOT',
            html: isController
              ? `<strong>Comfortable on Controller:</strong> At <strong>${fmt1(m.fg.e2eMid)} ms</strong> end-to-end (${fmtSigned1(taxForVerdict)} ms vs. Native+Reflex), analog stick deadzones and turn acceleration largely mask the ${m.M}x interpolation tax while giving you <strong>+${m.delta.visualGainFps} displayed FPS</strong>.`
              : `<strong>Low-tax frame generation:</strong> Starting at ${state.baseFps} FPS keeps the ${m.M}x interpolation hold compact (<strong>${fmt1(m.fg.interpMid)} ms</strong>). You gain <strong>+${m.delta.visualGainFps} displayed FPS</strong> while maintaining roughly <strong>~${m.delta.feelNativeFps} FPS native</strong> mouse responsiveness.`
          });
        } else {
          items.push({
            type: 'warn',
            badge: 'TRADEOFF',
            html: isController
              ? `<strong>Noticeable on Controller:</strong> Motion looks like <strong>${Math.round(m.fg.dispFps)} FPS</strong>, and while a gamepad tolerates the <strong>${fmtSigned1(taxForVerdict)} ms</strong> true interpolation tax better than a mouse, total latency (~${fmt1(m.fg.e2eMid)} ms) will still feel slightly heavier in timing-sensitive combat or parries.`
              : `<strong>Visual vs. mechanical split (Mouse):</strong> Motion looks like <strong>${Math.round(m.fg.dispFps)} FPS</strong>, but the <strong>${fmtSigned1(taxForVerdict)} ms</strong> true interpolation tax makes 1:1 mouse aim respond closer to <strong>~${m.delta.feelNativeFps} FPS native</strong>. Great for single-player / scenic titles; avoid for competitive twitch shooters.`
          });
        }

        // 3. Pacing Jitter & FG Implementation Diagnosis
        if (state.fgTech === 'driver') {
          items.push({
            type: 'warn',
            badge: 'POST-PROCESS',
            html: `<strong>Driver / Lossless Scaling overhead:</strong> Post-process FG runs outside the game engine without motion vectors or Reflex hooks, adding an extra <strong>0.5–1.0 real frame + 2–4 ms</strong> capture/compositor buffer on top of standard interpolation—plus potential UI/crosshair warping during fast pans.`
          });
        } else if (state.fgTech === 'fsr3') {
          items.push({
            type: state.reflexMode === 'off' ? 'warn' : 'info',
            badge: 'FSR 3 PACING',
            html: state.reflexMode === 'off'
              ? `<strong>FSR 3 without Anti-Lag 2 / Reflex:</strong> Unlike DLSS FG, FSR 3 does not automatically clear the CPU-to-GPU render queue. Enable in-game Reflex or AMD Anti-Lag 2 to prevent queue bloat.`
              : `<strong>FSR 3 (2x max):</strong> Runs in-engine with motion vectors and relies on software/CPU frame pacing, which shows higher frametime variance than hardware flip metering in CPU-heavy scenes.`
          });
        } else if (state.gpuGen === 'rtx50') {
          items.push({
            type: 'good',
            badge: 'HW FLIP METERING',
            html: `<strong>RTX 50-Series pacing advantage:</strong> Dedicated Hardware Flip Metering moves frame-display timing off the CPU, cutting output pacing jitter by 5–10× vs. 40-series and reducing OLED VRR flicker. (Base-engine traversal stutters still affect real frames.)`
          });
        } else {
          items.push({
            type: 'info',
            badge: 'CPU PACING',
            html: `<strong>RTX 40-Series pacing (2x max):</strong> Ada uses CPU-based software pacing for DLSS FG, which can introduce uneven frame intervals and OLED VRR flicker under heavy CPU load. Cap framerate with an NVIDIA Reflex-compatible limiter to keep frametimes flat.`
          });
        }

        // 4. Reflex & Bottleneck Interaction
        if (state.reflexMode === 'off') {
          const vsyncQueueNote = (state.syncMode === 'vsync' && m.native.capped)
            ? ` Furthermore, hitting the ${state.refreshRate} Hz V-Sync cap without Reflex saturates the swapchain (+2–3 refresh cycles).`
            : '';
          const fgForceNote = m.techMeta.forcesReflex
            ? ` Because DLSS Frame Generation forces Reflex ON internally, raw delta looks artificially favorable (${fmtSigned1(m.delta.mid)} ms) compared to the true <strong>${fmtSigned1(m.delta.fairMid)} ms</strong> tax against <strong>Native + Reflex ON</strong>.`
            : ` Because ${m.techMeta.label} does not auto-enable Reflex, both Native and FG suffer from render queue latency here.`;
          items.push({
            type: 'warn',
            badge: 'REFLEX OFF',
            html: `<strong>Render queue active:</strong> With Reflex OFF while ${state.bottleneck.toUpperCase()}-bound, native rendering carries a render queue penalty.${vsyncQueueNote}${fgForceNote}`
          });
        } else if (state.reflexMode === 'boost' && state.bottleneck === 'gpu') {
          items.push({
            type: 'info',
            badge: 'REFLEX + BOOST',
            html: `<strong>GPU-bound (~0 ms Boost delta):</strong> Your GPU clocks are already maxed at 95–99% load, so "+ Boost" adds no extra latency savings over standard Reflex ON—though it remains a safe floor-raiser for CPU-limited dips. Fixed ${m.M}x AI pass at <strong>${state.resolution.toUpperCase()}</strong> (~${m.effectiveFgCostMs.toFixed(2)} ms) reduces base FPS by <strong>${m.overheadPct.toFixed(1)}%</strong>.`
          });
        } else if (state.reflexMode === 'boost' && state.bottleneck === 'cpu') {
          items.push({
            type: 'good',
            badge: 'REFLEX + BOOST',
            html: `<strong>CPU-bound boost active:</strong> Locking GPU clocks high shaves ~1.5–3.5 ms off GPU execution time, and spare GPU headroom absorbs most of the ${m.M}x ${state.resolution.toUpperCase()} AI pass (only a <strong>${m.overheadPct.toFixed(1)}%</strong> real FPS dip). However, clock speed still cannot compress the <strong>${fmt1(m.fg.interpMid)} ms</strong> interpolation hold.`
          });
        }

        // 5. Display / Sync / LFC Note
        if (m.native.disp.lfcActive && !m.fg.disp.lfcActive) {
          items.push({
            type: 'info',
            badge: 'VRR / LFC',
            html: `<strong>LFC active at native (${Math.round(m.native.fps)} FPS):</strong> Native falls below the 48 Hz VRR floor, triggering Low Framerate Compensation. Your ${state.refreshRate} Hz ${m.panelLabel} still scans out at full ${m.refreshCycle.toFixed(2)} ms velocity, while ${m.M}x FG (${Math.round(m.fg.dispFps)} FPS) lands back inside the native VRR window.`
          });
        } else if (state.syncMode === 'off' && state.scanout === 'center') {
          items.push({
            type: 'info',
            badge: 'V-SYNC OFF',
            html: `<strong>Tearing at crosshair (${fmt1(m.refreshCycle * 0.5)} ms avg):</strong> At the 50% vertical midpoint, V-Sync OFF has the exact same average scanout delay as VRR (${fmt1(m.refreshCycle * 0.5)} ms), while introducing screen tearing that disrupts the pacing of generated frames.`
          });
        }

        // 6. Optional Physical Actuation / Rapid Trigger Note (Controller vs. Mouse/KB aware)
        if (state.showPhysicalNote) {
          if (isController) {
            items.push({
              type: 'info',
              badge: 'GAMEPAD',
              html: `Your <strong>${state.mouseHz} Hz controller</strong> adds <strong>${m.periph.mousePollAvg.toFixed(2)} ms</strong> average polling wait (keyboard polling is excluded in Gamepad mode). Analog stick deadzones and trigger travel mask minor latency well, though they cannot eliminate the <strong>${fmt1(m.fg.interpMid)} ms</strong> GPU interpolation hold.`
            });
          } else {
            const isHe = m.switchTech === 'Hall Effect';
            items.push({
              type: 'info',
              badge: 'PERIPHERALS',
              html: isHe
                ? `Your <strong>${m.kbHz} Hz Hall Effect keyboard</strong> (adjustable 0.1–0.4 mm actuation + Rapid Trigger) and <strong>${state.mouseHz} Hz mouse</strong> shave roughly <strong>2–10 ms</strong> off physical finger-to-actuation travel compared to standard 2.0 mm mechanical switches. This physical head start applies equally to Native and ${m.M}x FG—it lowers your absolute reaction floor, but cannot compress the <strong>${fmt1(m.fg.interpMid)} ms</strong> GPU interpolation hold.`
                : `Your <strong>${m.kbHz} Hz Mechanical keyboard</strong> and <strong>${state.mouseHz} Hz mouse</strong> keep electrical polling overhead under <strong>${fmt1(m.periph.high)} ms</strong>, though standard mechanical switches add ~2–6 ms of physical pre-travel compared to Hall Effect Rapid Trigger boards.`
            });
          }
        }

        el.diagnosisList.innerHTML = items.map(item => `
          <div class="diag-item ${item.type}">
            <span class="diag-badge">${item.badge}</span>
            <div>${item.html}</div>
          </div>
        `).join('');
      }

      /* ========================================================================
         CLIPBOARD (SHARE LINK & SUMMARY)
         ======================================================================== */
      function copyTextToClipboard(text, successMsg, failMsg) {
        try {
          const ta = document.createElement('textarea');
          ta.value = text;
          ta.setAttribute('readonly', '');
          ta.style.position = 'fixed';
          ta.style.left = '-9999px';
          document.body.appendChild(ta);
          ta.select();
          document.execCommand('copy');
          document.body.removeChild(ta);
          showToast(successMsg);
        } catch (err) {
          showToast(failMsg);
        }
      }

      function copyShareLink() {
        copyTextToClipboard(
          buildShareUrl(),
          'Shareable link copied to clipboard!',
          'Could not copy share link.'
        );
      }

      function copySummary() {
        const m = computeMetrics(state);
        const reflexLabel = { off: 'Low-Latency Sync OFF', on: 'Reflex / Anti-Lag 2 ON', boost: 'Reflex + Boost ON' }[state.reflexMode];
        const syncLabel = { vrr: 'VRR/FreeSync/G-Sync ON', off: 'V-Sync OFF', vsync: 'V-Sync ON' }[state.syncMode];
        const gpuLabel = state.fgTech === 'dlss'
          ? (state.gpuGen === 'rtx50' ? 'RTX 50-Series' : 'RTX 40-Series')
          : 'Software Pacing';
        const inputLine = state.inputMethod === 'controller'
          ? `Input: Controller (${state.mouseHz} Hz Polling)`
          : `Input: Mouse & Keyboard (${state.mouseHz} Hz Mouse | ${m.kbHz} Hz ${m.switchTech} Keyboard)`;
        const summary = [
          `Frame Generation End-to-End Latency Summary`,
          `-------------------------------------------`,
          `Config: ${state.baseFps} FPS Base | ${m.M}x ${m.techMeta.label} (${gpuLabel}) | ${reflexLabel} | ${state.bottleneck.toUpperCase()}-Bound`,
          `Display: ${state.resolution.toUpperCase()} @ ${state.refreshRate} Hz ${m.panelLabel} (${syncLabel}, ${state.scanout === 'center' ? 'Center Crosshair' : 'Bottom Edge'})`,
          inputLine,
          ``,
          `Native (${Math.round(m.native.fps)} FPS): ${fmt1(m.native.e2eLow)}–${fmt1(m.native.e2eHigh)} ms E2E (Mid: ${fmt1(m.native.e2eMid)} ms | PCL: ${fmt1(m.native.pclLow)}–${fmt1(m.native.pclHigh)} ms)`,
          `${m.M}x ${m.techMeta.label} (${Math.round(m.fg.dispFps)} FPS disp / ${m.fg.realFps.toFixed(1)} FPS real): ${fmt1(m.fg.e2eLow)}–${fmt1(m.fg.e2eHigh)} ms E2E (Mid: ${fmt1(m.fg.e2eMid)} ms | PCL: ${fmt1(m.fg.pclLow)}–${fmt1(m.fg.pclHigh)} ms)`,
          `Net Penalty: ${fmtSigned1(m.delta.mid)} ms (${m.delta.pct >= 0 ? '+' : ''}${Math.round(m.delta.pct)}%) — Mechanically feels like ~${m.delta.feelNativeFps} FPS Native`
        ].join('\n');

        copyTextToClipboard(summary, 'Summary copied to clipboard!', 'Could not copy summary.');
      }

      /* ========================================================================
         EVENT BINDINGS & INIT
         ======================================================================== */
      function syncControlsFromState() {
        el.baseFpsRange.value = state.baseFps;
        el.baseFpsInput.value = state.baseFps;
        el.fgTech.value = state.fgTech;
        el.reflexMode.value = state.reflexMode;
        el.refreshRate.value = state.refreshRate;
        el.panelType.value = state.panelType;
        el.syncMode.value = state.syncMode;
        el.mouseHz.value = state.mouseHz;
        el.kbPreset.value = state.kbPreset;
        el.showPhysicalNote.checked = state.showPhysicalNote;

        el.gpuGenGroup.querySelectorAll('.seg-btn').forEach(btn => {
          btn.classList.toggle('active', btn.dataset.gpugen === state.gpuGen);
        });
        el.bottleneckGroup.querySelectorAll('.seg-btn').forEach(btn => {
          btn.classList.toggle('active', btn.dataset.bottleneck === state.bottleneck);
        });
        el.resolutionGroup.querySelectorAll('.seg-btn').forEach(btn => {
          btn.classList.toggle('active', btn.dataset.res === state.resolution);
        });
        el.scanoutGroup.querySelectorAll('.seg-btn').forEach(btn => {
          btn.classList.toggle('active', btn.dataset.scanout === state.scanout);
        });
        el.inputMethodGroup.querySelectorAll('.seg-btn').forEach(btn => {
          btn.classList.toggle('active', btn.dataset.input === state.inputMethod);
        });
      }

      function bindEvents() {
        el.baseFpsRange.addEventListener('input', e => {
          state.baseFps = Math.min(540, Math.max(20, Number(e.target.value) || 60));
          el.baseFpsInput.value = state.baseFps;
          renderAll();
        });

        el.baseFpsInput.addEventListener('input', e => {
          const val = Number(e.target.value);
          if (!Number.isNaN(val) && val >= 20 && val <= 540) {
            state.baseFps = Math.round(val);
            el.baseFpsRange.value = state.baseFps;
            renderAll();
          }
        });

        el.baseFpsInput.addEventListener('blur', () => {
          state.baseFps = Math.min(540, Math.max(20, Math.round(Number(el.baseFpsInput.value) || 60)));
          el.baseFpsInput.value = state.baseFps;
          el.baseFpsRange.value = state.baseFps;
          renderAll();
        });

        el.fpsPresets.addEventListener('click', e => {
          const btn = e.target.closest('.preset-btn');
          if (!btn) return;
          state.baseFps = Number(btn.dataset.fps);
          el.baseFpsRange.value = state.baseFps;
          el.baseFpsInput.value = state.baseFps;
          renderAll();
        });

        el.fgMultButtons.addEventListener('click', e => {
          const btn = e.target.closest('.preset-btn');
          if (!btn || btn.disabled) return;
          state.fgMode = Number(btn.dataset.mult);
          renderAll();
        });

        el.fgTech.addEventListener('change', e => {
          state.fgTech = e.target.value;
          enforceConstraints();
          renderAll();
        });

        el.gpuGenGroup.addEventListener('click', e => {
          const btn = e.target.closest('.seg-btn');
          if (!btn || btn.disabled) return;
          state.gpuGen = btn.dataset.gpugen;
          enforceConstraints();
          syncControlsFromState();
          renderAll();
        });

        el.reflexMode.addEventListener('change', e => {
          state.reflexMode = e.target.value;
          renderAll();
        });

        el.bottleneckGroup.addEventListener('click', e => {
          const btn = e.target.closest('.seg-btn');
          if (!btn) return;
          state.bottleneck = btn.dataset.bottleneck;
          syncControlsFromState();
          renderAll();
        });

        el.resolutionGroup.addEventListener('click', e => {
          const btn = e.target.closest('.seg-btn');
          if (!btn) return;
          state.resolution = btn.dataset.res;
          syncControlsFromState();
          renderAll();
        });

        el.refreshRate.addEventListener('change', e => {
          state.refreshRate = Number(e.target.value);
          renderAll();
        });

        el.panelType.addEventListener('change', e => {
          state.panelType = e.target.value;
          renderAll();
        });

        el.syncMode.addEventListener('change', e => {
          state.syncMode = e.target.value;
          renderAll();
        });

        el.scanoutGroup.addEventListener('click', e => {
          const btn = e.target.closest('.seg-btn');
          if (!btn) return;
          state.scanout = btn.dataset.scanout;
          syncControlsFromState();
          renderAll();
        });

        el.inputMethodGroup.addEventListener('click', e => {
          const btn = e.target.closest('.seg-btn');
          if (!btn) return;
          state.inputMethod = btn.dataset.input;
          syncControlsFromState();
          renderAll();
        });

        el.mouseHz.addEventListener('change', e => {
          state.mouseHz = Number(e.target.value);
          renderAll();
        });

        el.kbPreset.addEventListener('change', e => {
          state.kbPreset = e.target.value;
          renderAll();
        });

        el.showPhysicalNote.addEventListener('change', e => {
          state.showPhysicalNote = e.target.checked;
          renderAll();
        });

        el.btnReset.addEventListener('click', () => {
          state = { ...DEFAULTS };
          syncControlsFromState();
          renderAll();
          showToast('Reset to defaults');
        });

        el.btnShare.addEventListener('click', copyShareLink);
        el.btnCopy.addEventListener('click', copySummary);
      }

      loadStateFromUrl();
      bindEvents();
      syncControlsFromState();
      renderAll();
    })();
  </script>
</body>
</html><html lang="en">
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
       LAYOUT SHELL (CENTERED SINGLE-COLUMN ACROSS ALL VIEWPORTS)
       ========================================================================== */
    .app-container {
      max-width: 780px;
      margin: 0 auto;
      padding: 20px 20px 48px;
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
      flex-wrap: wrap;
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
      grid-template-columns: 1fr;
      gap: 20px;
      align-items: start;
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
       CONTROLS STACK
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

    .preset-btn:disabled {
      opacity: 0.32;
      cursor: not-allowed;
      border-color: var(--border);
      color: var(--text-muted);
      background: var(--bg-input);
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

    .segmented-control.cols-3 {
      grid-template-columns: repeat(3, 1fr);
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

    .seg-btn:disabled {
      opacity: 0.38;
      cursor: not-allowed;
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
       MAIN DASHBOARD
       ========================================================================== */
    .dashboard-stack {
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    /* Hero Metric Cards */
    .hero-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 14px;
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
      white-space: nowrap;
    }

    .hero-primary-metric {
      font-family: var(--font-mono);
      font-size: 1.75rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      color: var(--text-primary);
      margin-top: 6px;
      line-height: 1.15;
    }

    .hero-primary-metric .unit {
      font-size: 0.95rem;
      font-weight: 600;
      color: var(--text-secondary);
      margin-left: 4px;
    }

    .hero-midpoint {
      font-size: 0.8rem;
      color: var(--text-secondary);
      margin-top: 4px;
    }

    .hero-substats {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      padding-top: 12px;
      border-top: 1px solid var(--border);
    }

    .substat-label {
      font-size: 0.7rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-muted);
      margin-bottom: 2px;
    }

    .substat-val {
      font-family: var(--font-mono);
      font-size: 0.88rem;
      font-weight: 600;
      color: var(--text-primary);
      white-space: nowrap;
    }

    /* ==========================================================================
       5-STAGE STACKED PIPELINE BARS
       ========================================================================== */
    .bar-row {
      margin-bottom: 16px;
    }

    .bar-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 6px;
    }

    .bar-title {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-size: 0.84rem;
      font-weight: 600;
      color: var(--text-primary);
    }

    .dot {
      display: inline-block;
      width: 8px;
      height: 8px;
      border-radius: 50%;
      flex-shrink: 0;
    }

    .bar-total {
      font-family: var(--font-mono);
      font-size: 0.9rem;
      font-weight: 700;
      white-space: nowrap;
    }

    .stacked-track {
      width: 100%;
      height: 30px;
      display: flex;
      border-radius: var(--radius-sm);
      overflow: hidden;
      background: var(--bg-input);
      border: 1px solid var(--border);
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
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 10px;
      padding-top: 14px;
      border-top: 1px solid var(--border);
    }

    @media (max-width: 520px) {
      .stage-legend-grid {
        grid-template-columns: 1fr;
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
        <button id="btnShare" class="btn" type="button" title="Copy shareable link with your current settings">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"></path>
            <path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"></path>
          </svg>
          Copy Share Link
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

    <!-- MAIN SINGLE-COLUMN WORKSPACE -->
    <main class="workspace-grid">
      <!-- SYSTEM CONFIGURATION -->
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
              <input type="number" id="baseFpsInput" class="fps-number-input" min="20" max="240" value="60" aria-label="Native Base FPS Value" />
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
              <label class="control-label" for="fgTech">Frame Gen Technology</label>
              <span class="control-value-pill" id="fgTechPill">In-Engine + Reflex</span>
            </div>
            <select id="fgTech">
              <option value="dlss" selected>DLSS Frame Gen (In-Engine)</option>
              <option value="fsr3">FSR 3 Frame Gen (In-Engine)</option>
              <option value="driver">Driver / Lossless Scaling (Post-Process)</option>
            </select>
          </div>

          <div class="control-group">
            <div class="control-label-row">
              <label class="control-label">GPU Generation (Pacing Engine)</label>
            </div>
            <div class="segmented-control" id="gpuGenGroup" role="group" aria-label="GPU Generation">
              <button type="button" class="seg-btn active" data-gpugen="rtx50">RTX 50-Series (HW Flip)</button>
              <button type="button" class="seg-btn" data-gpugen="rtx40">RTX 40-Series (CPU Pacing)</button>
            </div>
          </div>

          <div class="control-group">
            <div class="control-label-row">
              <label class="control-label">Frame Gen Multiplier</label>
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
              <label class="control-label" for="reflexMode">Low-Latency Sync (Reflex / Anti-Lag 2)</label>
            </div>
            <select id="reflexMode">
              <option value="off">OFF (Native Queue Uncapped)</option>
              <option value="on">ON (Reflex / Anti-Lag 2)</option>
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
              <label class="control-label">Output Resolution</label>
              <span class="control-value-pill" id="resCostLabel">1.15 ms AI pass</span>
            </div>
            <div class="segmented-control cols-3" id="resolutionGroup" role="group" aria-label="Output Resolution">
              <button type="button" class="seg-btn" data-res="1080p">1080p</button>
              <button type="button" class="seg-btn active" data-res="1440p">1440p</button>
              <button type="button" class="seg-btn" data-res="4k">4K</button>
            </div>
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
              <label class="control-label">Primary Input Method</label>
            </div>
            <div class="segmented-control" id="inputMethodGroup" role="group" aria-label="Primary Input Method">
              <button type="button" class="seg-btn active" data-input="mouse">Mouse &amp; Keyboard</button>
              <button type="button" class="seg-btn" data-input="controller">Controller / Gamepad</button>
            </div>
          </div>

          <div class="control-group">
            <div class="control-label-row">
              <label class="control-label" for="mouseHz">Mouse / Controller Polling Rate</label>
              <span class="control-value-pill" id="mouseWaitLabel">0.125 ms avg</span>
            </div>
            <select id="mouseHz">
              <option value="125">125 Hz (8.00 ms)</option>
              <option value="250">250 Hz (4.00 ms)</option>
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

      <!-- MAIN DASHBOARD -->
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
                <span class="hero-label" id="heroFgTitle">2x DLSS FG</span>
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
              <div class="hero-primary-metric" id="heroPenaltyRange">+12.0 to +16.0<span class="unit">ms</span></div>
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
                <span id="barFgLabel">2x DLSS FG (112 FPS displayed / 55.9 FPS real)</span>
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
              <span><i class="dot" style="background: var(--amber);"></i> <span id="chartFgLegendText">2x DLSS FG</span></span>
              <span><i class="dot" style="background: var(--emerald);"></i> 60 FPS Ref / Crossover</span>
            </div>
          </div>
          <div class="chart-wrapper">
            <svg id="scalingChart" class="chart-svg" viewBox="0 0 760 280" role="img" aria-label="Latency scaling chart comparing Native and Frame Generation across base framerates"></svg>
          </div>
        </section>

        <!-- 4. LIVE HARDWARE & PIPELINE DIAGNOSIS -->
        <section class="card" aria-label="Live Hardware Diagnosis">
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

  <div id="toast" class="toast" role="status" aria-live="polite">Copied to clipboard!</div>

  <script>
    (function () {
      'use strict';

      /* ========================================================================
         CONSTANTS & DEFAULT HARDWARE PRESET
         ======================================================================== */
      // Fixed GPU execution time (ms) for optical-flow & neural synthesis pass at 1440p.
      // Scales naturally across base FPS (smaller % hit at 30 FPS, larger % hit at 120+ FPS).
      const FG_GPU_COST_MS = { 2: 1.15, 3: 1.55, 4: 1.95, 5: 2.35, 6: 2.75 };

      // Output resolution scaling factor for optical-flow / neural synthesis pixel load
      const RES_SCALE = {
        '1080p': 0.65,
        '1440p': 1.0,
        '4k': 1.55
      };

      // Frame Generation technology metadata
      const FG_TECH_META = {
        dlss:   { label: 'DLSS FG',   pill: 'In-Engine + Reflex', forcesReflex: true },
        fsr3:   { label: 'FSR 3 FG',  pill: 'In-Engine (2x max)', forcesReflex: false },
        driver: { label: 'Driver FG', pill: 'Post-Process',       forcesReflex: false }
      };

      // AI optical-flow synthesis & flip metering serial overhead [low, high] in ms at 1440p
      // Scoped strictly to serial presentation/metering cost so it does not double-count FG_GPU_COST_MS
      const AI_SYNTH_COST = {
        2: [0.7, 1.1],
        3: [0.85, 1.3],
        4: [1.0, 1.5],
        5: [1.15, 1.7],
        6: [1.3, 1.9]
      };

      // Panel GtG pixel response & scaler processing floor (ms)
      const PANEL_GTG = {
        oled: { gtg: 0.25, procLow: 0.5, procHigh: 1.0, label: 'OLED' },
        tn:   { gtg: 1.2,  procLow: 0.8, procHigh: 1.5, label: 'TN' },
        ips:  { gtg: 2.0,  procLow: 0.9, procHigh: 1.8, label: 'Fast IPS' },
        va:   { gtg: 4.5,  procLow: 1.2, procHigh: 2.2, label: 'VA' }
      };

      const DEFAULTS = {
        baseFps: 60,
        fgTech: 'dlss',
        gpuGen: 'rtx50',
        fgMode: 2,
        reflexMode: 'boost',
        bottleneck: 'gpu',
        resolution: '1440p',
        refreshRate: 240,
        panelType: 'oled',
        syncMode: 'vrr',
        scanout: 'center',
        inputMethod: 'mouse',
        mouseHz: 4000,
        kbPreset: '8000-he',
        showPhysicalNote: true
      };

      let state = { ...DEFAULTS };

      /* ========================================================================
         DOM REFERENCES
         ======================================================================== */
      const el = {
        baseFpsRange: document.getElementById('baseFpsRange'),
        baseFpsInput: document.getElementById('baseFpsInput'),
        nativeIntervalLabel: document.getElementById('nativeIntervalLabel'),
        fpsPresets: document.getElementById('fpsPresets'),
        fgTech: document.getElementById('fgTech'),
        fgTechPill: document.getElementById('fgTechPill'),
        gpuGenGroup: document.getElementById('gpuGenGroup'),
        fgMultButtons: document.getElementById('fgMultButtons'),
        holdFractionLabel: document.getElementById('holdFractionLabel'),
        reflexMode: document.getElementById('reflexMode'),
        bottleneckGroup: document.getElementById('bottleneckGroup'),
        resolutionGroup: document.getElementById('resolutionGroup'),
        resCostLabel: document.getElementById('resCostLabel'),
        refreshRate: document.getElementById('refreshRate'),
        refreshIntervalLabel: document.getElementById('refreshIntervalLabel'),
        panelType: document.getElementById('panelType'),
        syncMode: document.getElementById('syncMode'),
        scanoutGroup: document.getElementById('scanoutGroup'),
        inputMethodGroup: document.getElementById('inputMethodGroup'),
        mouseHz: document.getElementById('mouseHz'),
        mouseWaitLabel: document.getElementById('mouseWaitLabel'),
        kbPreset: document.getElementById('kbPreset'),
        kbWaitLabel: document.getElementById('kbWaitLabel'),
        showPhysicalNote: document.getElementById('showPhysicalNote'),
        btnReset: document.getElementById('btnReset'),
        btnShare: document.getElementById('btnShare'),
        btnCopy: document.getElementById('btnCopy'),
        toast: document.getElementById('toast'),

        // Hero outputs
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

        // Pipeline Bars
        barScaleNote: document.getElementById('barScaleNote'),
        barNativeLabel: document.getElementById('barNativeLabel'),
        barNativeTotal: document.getElementById('barNativeTotal'),
        trackNative: document.getElementById('trackNative'),
        barFgLabel: document.getElementById('barFgLabel'),
        barFgTotal: document.getElementById('barFgTotal'),
        trackFg: document.getElementById('trackFg'),
        stageLegend: document.getElementById('stageLegend'),

        // Chart & Diagnosis
        chartFgLegendText: document.getElementById('chartFgLegendText'),
        scalingChart: document.getElementById('scalingChart'),
        diagnosisList: document.getElementById('diagnosisList')
      };

      /* ========================================================================
         HELPERS
         ======================================================================== */
      function parseKbPreset(preset) {
        const [hzStr, tech] = (preset || '8000-he').split('-');
        return {
          kbHz: Number(hzStr) || 8000,
          switchTech: tech === 'he' ? 'Hall Effect' : 'Mechanical'
        };
      }

      // NVIDIA Reflex automatic VRR framerate ceiling: Hz - (Hz^2 / 3600)
      function getVrrCap(hz) {
        return Math.round(hz - (hz * hz) / 3600);
      }

      function fmt1(n) {
        return n.toFixed(1);
      }

      function fmtSigned1(n) {
        return (n >= 0 ? '+' : '') + n.toFixed(1);
      }

      function getMaxMultiplier(cfg) {
        if (cfg.fgTech === 'fsr3') return 2;
        if (cfg.fgTech === 'dlss' && cfg.gpuGen === 'rtx40') return 2;
        return 6;
      }

      function enforceConstraints() {
        const maxMult = getMaxMultiplier(state);
        if (state.fgMode > maxMult) {
          state.fgMode = maxMult;
        }
      }

      let toastTimer = null;
      function showToast(msg) {
        el.toast.textContent = msg;
        el.toast.classList.add('show');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => el.toast.classList.remove('show'), 2200);
      }

      function buildShareUrl() {
        const params = new URLSearchParams();
        params.set('fps', String(state.baseFps));
        params.set('tech', state.fgTech);
        params.set('gpu', state.gpuGen);
        params.set('fg', String(state.fgMode));
        params.set('reflex', state.reflexMode);
        params.set('bn', state.bottleneck);
        params.set('res', state.resolution);
        params.set('hz', String(state.refreshRate));
        params.set('panel', state.panelType);
        params.set('sync', state.syncMode);
        params.set('scan', state.scanout);
        params.set('input', state.inputMethod);
        params.set('mouse', String(state.mouseHz));
        params.set('kb', state.kbPreset);
        const base = window.location.href.split(/[?#]/)[0];
        return `${base}?${params.toString()}`;
      }

      function syncUrlFromState() {
        try {
          const url = buildShareUrl();
          if (window.history && window.history.replaceState && window.location.protocol !== 'about:') {
            window.history.replaceState(null, '', url);
          }
        } catch (err) {
          // Ignore replaceState restrictions in sandboxed preview iframes
        }
      }

      function loadStateFromUrl() {
        try {
          const params = new URLSearchParams(window.location.search);
          if (!params.toString()) return;

          const fps = Number(params.get('fps'));
          if (!Number.isNaN(fps) && fps >= 20 && fps <= 240) state.baseFps = Math.round(fps);

          const tech = params.get('tech');
          if (tech && FG_TECH_META[tech]) state.fgTech = tech;

          const gpu = params.get('gpu');
          if (gpu === 'rtx50' || gpu === 'rtx40') state.gpuGen = gpu;

          const fg = Number(params.get('fg'));
          if ([2, 3, 4, 5, 6].includes(fg)) state.fgMode = fg;

          const reflex = params.get('reflex');
          if (['off', 'on', 'boost'].includes(reflex)) state.reflexMode = reflex;

          const bn = params.get('bn');
          if (bn === 'gpu' || bn === 'cpu') state.bottleneck = bn;

          const res = params.get('res');
          if (res && RES_SCALE[res]) state.resolution = res;

          const hz = Number(params.get('hz'));
          if ([60, 120, 144, 165, 240, 360, 480, 540].includes(hz)) state.refreshRate = hz;

          const panel = params.get('panel');
          if (panel && PANEL_GTG[panel]) state.panelType = panel;

          const sync = params.get('sync');
          if (['vrr', 'off', 'vsync'].includes(sync)) state.syncMode = sync;

          const scan = params.get('scan');
          if (scan === 'center' || scan === 'bottom') state.scanout = scan;

          const input = params.get('input');
          if (input === 'mouse' || input === 'controller') state.inputMethod = input;

          const mouse = Number(params.get('mouse'));
          if ([125, 250, 500, 1000, 2000, 4000, 8000].includes(mouse)) state.mouseHz = mouse;

          const kb = params.get('kb');
          if (['1000-mech', '1000-he', '4000-he', '8000-he'].includes(kb)) state.kbPreset = kb;

          enforceConstraints();
        } catch (err) {
          // Fallback silently to defaults on malformed URL
        }
      }

      /* ========================================================================
         CORE LATENCY PIPELINE MODEL
         ======================================================================== */
      function computeMetrics(cfg) {
        const M = cfg.fgMode;
        const resScale = RES_SCALE[cfg.resolution] || 1.0;
        const techMeta = FG_TECH_META[cfg.fgTech] || FG_TECH_META.dlss;
        const isController = cfg.inputMethod === 'controller';
        const [baseAiLow, baseAiHigh] = AI_SYNTH_COST[M] || [0.7, 1.1];
        const aiLow = baseAiLow * (0.85 + 0.15 * resScale);
        const aiHigh = baseAiHigh * (0.85 + 0.15 * resScale);
        const panel = PANEL_GTG[cfg.panelType] || PANEL_GTG.oled;
        const { kbHz, switchTech } = parseKbPreset(cfg.kbPreset);

        // --- 1. Peripheral Electrical Latency (ms) ---
        // Average USB polling wait = 500 / Hz, plus sensor/firmware debounce floor.
        // Controller mode isolates gamepad polling and excludes keyboard polling.
        const mousePollAvg = 500 / cfg.mouseHz;
        const kbPollAvg = 500 / kbHz;
        const periphLow = mousePollAvg + 0.2;
        const periphHigh = isController
          ? (mousePollAvg + 0.65)
          : (Math.max(mousePollAvg, kbPollAvg) + 0.65);
        const periphMid = (periphLow + periphHigh) / 2;

        // --- 2. Display Scanout + Pixel Response + Processing (ms) ---
        const refreshCycle = 1000 / cfg.refreshRate;
        const scanoutFrac = cfg.scanout === 'center' ? 0.5 : 1.0;

        function calcDisplay(fps, isReflexActive, isVsyncCapped) {
          let effectiveScanoutMs = refreshCycle * scanoutFrac;
          let syncLow = 0;
          let syncHigh = 0;
          let lfcActive = false;
          let vrrDisengaged = false;

          if (cfg.syncMode === 'vrr') {
            if (fps > cfg.refreshRate) {
              // Exceeding monitor max refresh disengages VRR (falls back to tearing scanout)
              vrrDisengaged = true;
              effectiveScanoutMs = refreshCycle * 0.5;
            } else if (fps < 48 && cfg.refreshRate >= 120) {
              lfcActive = true;
              syncLow = 0.0;
              syncHigh = 0.8;
            }
          } else if (cfg.syncMode === 'off') {
            // Tearing presents at a random vertical phase, so average wait to reach
            // ANY fixed screen line (center or bottom) is strictly 0.5 * refreshCycle
            effectiveScanoutMs = refreshCycle * 0.5;
          } else if (cfg.syncMode === 'vsync') {
            if (isVsyncCapped && !isReflexActive) {
              // Fixed-refresh V-Sync cap with Reflex OFF saturates the swapchain (2–3 cycles)
              syncLow = refreshCycle * 1.8;
              syncHigh = refreshCycle * 2.8;
            } else {
              // Uncapped or Reflex-throttled V-Sync: V-Blank alignment wait (~0.55 cycles avg)
              syncLow = refreshCycle * 0.35;
              syncHigh = refreshCycle * 0.75;
            }
          }

          const low = Math.max(0.5, effectiveScanoutMs + panel.gtg + panel.procLow + syncLow);
          const high = Math.max(low + 0.2, effectiveScanoutMs + panel.gtg + panel.procHigh + syncHigh);
          return { low, high, mid: (low + high) / 2, lfcActive, vrrDisengaged };
        }

        // --- 3. Native Pipeline ---
        let nativeFps = cfg.baseFps;
        let nativeCappedBySync = false;
        const vrrCap = getVrrCap(cfg.refreshRate);

        if (cfg.syncMode === 'vsync' && nativeFps >= cfg.refreshRate) {
          nativeFps = cfg.refreshRate;
          nativeCappedBySync = true;
        } else if (cfg.syncMode === 'vrr' && cfg.reflexMode !== 'off' && nativeFps > vrrCap) {
          nativeFps = vrrCap;
          nativeCappedBySync = true;
        }

        const uncappedNatFt = 1000 / cfg.baseFps;
        const nativeFt = 1000 / nativeFps;
        const natCadence = 0.5 * nativeFt;

        // GPU draw time obeys uncapped render speed even when a cap sleeps the CPU between frames
        const natRenderFt = Math.min(nativeFt, uncappedNatFt);
        let natRenderLow = 1.0 * natRenderFt;
        let natRenderHigh = 1.48 * natRenderFt;

        // Baseline Native+Reflex ON reference (used to prevent false "Sweet Spot" verdicts when Reflex is OFF)
        const natReflexRefPclMid = natCadence + 1.24 * natRenderFt;

        if (cfg.reflexMode === 'off') {
          if (cfg.bottleneck === 'gpu') {
            // 1–2 frame CPU-to-GPU render queue
            natRenderLow += 1.0 * natRenderFt;
            natRenderHigh += 1.75 * natRenderFt;
          } else {
            natRenderLow += 0.15 * natRenderFt;
            natRenderHigh += 0.35 * natRenderFt;
          }
        } else if (cfg.reflexMode === 'boost' && cfg.bottleneck === 'cpu') {
          // + Boost locks GPU clocks high during CPU-bound dips (scales smoothly at high FPS)
          const boostLow = Math.min(1.8, 0.14 * natRenderFt);
          const boostHigh = Math.min(3.2, 0.24 * natRenderFt);
          natRenderLow = Math.max(0.55 * natRenderFt, natRenderLow - boostLow);
          natRenderHigh = Math.max(0.85 * natRenderFt, natRenderHigh - boostHigh);
        }

        const natPclLow = natCadence + natRenderLow;
        const natPclHigh = natCadence + natRenderHigh;
        const natPclMid = (natPclLow + natPclHigh) / 2;

        const natDisp = calcDisplay(
          nativeFps,
          cfg.reflexMode !== 'off',
          nativeCappedBySync && cfg.syncMode === 'vsync'
        );
        const natE2ELow = periphLow + natPclLow + natDisp.low;
        const natE2EHigh = periphHigh + natPclHigh + natDisp.high;
        const natE2EMid = (natE2ELow + natE2EHigh) / 2;

        // --- 4. Frame Generation Pipeline (2x–6x) ---
        // DLSS FG forces Reflex ON internally; FSR 3 and Driver/LSFG follow the user's Reflex setting.
        const fgReflexActive = techMeta.forcesReflex || cfg.reflexMode !== 'off';
        const baseFt = 1000 / cfg.baseFps;
        const techGpuMult = cfg.fgTech === 'driver' ? 1.15 : 1.0;
        const rawGpuCostMs = (FG_GPU_COST_MS[M] || 1.15) * resScale * techGpuMult;
        const effectiveFgCostMs = cfg.bottleneck === 'cpu' ? rawGpuCostMs * 0.3 : rawGpuCostMs;
        const rawRealFt = baseFt + effectiveFgCostMs;
        const rawRealFps = 1000 / rawRealFt;
        const overheadPct = (1 - rawRealFps / cfg.baseFps) * 100;
        const rawDispFps = rawRealFps * M;

        let fgDispFps = rawDispFps;
        let fgRealFps = rawRealFps;
        let fgCapped = false;
        let fgCapTarget = null;

        if (cfg.fgTech === 'driver') {
          // Post-process FG runs outside the game engine: in-game Reflex only caps the REAL game FPS,
          // so under VRR the multiplied output can overshoot the monitor unless manually capped.
          // Under fixed-refresh V-Sync ON, display output still cannot exceed refreshRate.
          if (cfg.syncMode === 'vrr' && fgReflexActive && rawRealFps > vrrCap) {
            fgRealFps = vrrCap;
            fgDispFps = vrrCap * M;
            fgCapped = true;
            fgCapTarget = vrrCap;
          } else if (cfg.syncMode === 'vsync' && rawDispFps >= cfg.refreshRate) {
            fgDispFps = cfg.refreshRate;
            fgRealFps = Math.min(rawRealFps, cfg.refreshRate / M);
            fgCapped = true;
            fgCapTarget = cfg.refreshRate;
          }
        } else {
          // In-engine FG (DLSS FG / FSR 3) paces displayed output against the VRR / V-Sync ceiling
          if (cfg.syncMode === 'vrr' && fgReflexActive && rawDispFps > vrrCap) {
            fgDispFps = vrrCap;
            fgRealFps = vrrCap / M;
            fgCapped = true;
            fgCapTarget = vrrCap;
          } else if (cfg.syncMode === 'vsync' && rawDispFps >= cfg.refreshRate) {
            fgDispFps = cfg.refreshRate;
            fgRealFps = cfg.refreshRate / M;
            fgCapped = true;
            fgCapTarget = cfg.refreshRate;
          }
        }

        const fgRealFt = 1000 / fgRealFps;
        const fgCadence = 0.5 * fgRealFt;

        // GPU draw time stays tied to uncapped render time (rawRealFt) even when capped by VRR/V-Sync
        const fgRenderFt = Math.min(fgRealFt, rawRealFt);
        let fgRenderLow = 1.0 * fgRenderFt;
        let fgRenderHigh = 1.48 * fgRenderFt;

        if (!fgReflexActive) {
          // FSR 3 / Driver FG without Reflex or Anti-Lag retains the CPU-to-GPU render queue
          if (cfg.bottleneck === 'gpu') {
            fgRenderLow += 0.9 * fgRenderFt;
            fgRenderHigh += 1.65 * fgRenderFt;
          } else {
            fgRenderLow += 0.15 * fgRenderFt;
            fgRenderHigh += 0.35 * fgRenderFt;
          }
        } else if (cfg.reflexMode === 'boost' && cfg.bottleneck === 'cpu') {
          const fgBoostLow = Math.min(2.0, 0.15 * fgRenderFt);
          const fgBoostHigh = Math.min(3.5, 0.25 * fgRenderFt);
          fgRenderLow = Math.max(0.55 * fgRenderFt, fgRenderLow - fgBoostLow);
          fgRenderHigh = Math.max(0.85 * fgRenderFt, fgRenderHigh - fgBoostHigh);
        }

        // Interpolation hold buffer: (M - 1) / M of paced real frame interval + pacing variance + AI synthesis
        // RTX 50-Series Hardware Flip Metering tightens upper pacing variance vs. RTX 40-Series CPU pacing
        const holdFrac = (M - 1) / M;
        const pacingJitterFrac = (cfg.fgTech === 'dlss' && cfg.gpuGen === 'rtx50') ? 0.12 : 0.22;
        const driverCaptureLow = cfg.fgTech === 'driver' ? (0.5 * fgRealFt + 2.0) : 0;
        const driverCaptureHigh = cfg.fgTech === 'driver' ? (1.0 * fgRealFt + 4.0) : 0;

        const interpLow = holdFrac * fgRealFt + aiLow + driverCaptureLow;
        const interpHigh = (holdFrac + pacingJitterFrac) * fgRealFt + aiHigh + driverCaptureHigh;
        const interpMid = (interpLow + interpHigh) / 2;

        const fgPclLow = fgCadence + fgRenderLow + interpLow;
        const fgPclHigh = fgCadence + fgRenderHigh + interpHigh;
        const fgPclMid = (fgPclLow + fgPclHigh) / 2;

        const fgDisp = calcDisplay(
          fgDispFps,
          fgReflexActive,
          fgCapped && cfg.syncMode === 'vsync'
        );
        const fgE2ELow = periphLow + fgPclLow + fgDisp.low;
        const fgE2EHigh = periphHigh + fgPclHigh + fgDisp.high;
        const fgE2EMid = (fgE2ELow + fgE2EHigh) / 2;

        // --- 5. Deltas & Equivalent Mechanical Feel ---
        const deltaLow = fgE2ELow - natE2ELow;
        const deltaHigh = fgE2EHigh - natE2EHigh;
        const deltaMid = fgE2EMid - natE2EMid;
        const deltaPct = natE2EMid > 0 ? (deltaMid / natE2EMid) * 100 : 0;

        // Fair latency tax vs. Native+Reflex ON (avoids false "Sweet Spot" when Reflex is OFF)
        const unfairReflexBaseline = (cfg.reflexMode === 'off' && techMeta.forcesReflex);
        const fairDeltaMid = unfairReflexBaseline
          ? (fgE2EMid - (periphMid + natReflexRefPclMid + natDisp.mid))
          : deltaMid;

        // Native Reflex ON PCL midpoint = (0.5 + 1.24) * (1000 / FPS) = 1740 / FPS
        const feelNativeFps = Math.max(10, Math.round(1740 / fgPclMid));
        const visualGainFps = Math.round(fgDispFps - nativeFps);
        const visualGainRatio = fgDispFps / nativeFps;

        return {
          M,
          techMeta,
          fgReflexActive,
          unfairReflexBaseline,
          holdFrac,
          overheadPct,
          rawGpuCostMs,
          effectiveFgCostMs,
          vrrCap,
          refreshCycle,
          kbHz,
          switchTech,
          panelLabel: panel.label,
          periph: { low: periphLow, high: periphHigh, mid: periphMid, mousePollAvg, kbPollAvg },
          native: {
            fps: nativeFps,
            ft: nativeFt,
            capped: nativeCappedBySync,
            cadence: natCadence,
            renderMid: (natRenderLow + natRenderHigh) / 2,
            pclLow: natPclLow,
            pclHigh: natPclHigh,
            pclMid: natPclMid,
            disp: natDisp,
            e2eLow: natE2ELow,
            e2eHigh: natE2EHigh,
            e2eMid: natE2EMid
          },
          fg: {
            dispFps: fgDispFps,
            realFps: fgRealFps,
            realFt: fgRealFt,
            capped: fgCapped,
            capTarget: fgCapTarget,
            cadence: fgCadence,
            renderMid: (fgRenderLow + fgRenderHigh) / 2,
            interpLow,
            interpHigh,
            interpMid,
            pclLow: fgPclLow,
            pclHigh: fgPclHigh,
            pclMid: fgPclMid,
            disp: fgDisp,
            e2eLow: fgE2ELow,
            e2eHigh: fgE2EHigh,
            e2eMid: fgE2EMid
          },
          delta: {
            low: deltaLow,
            high: deltaHigh,
            mid: deltaMid,
            fairMid: fairDeltaMid,
            pct: deltaPct,
            feelNativeFps,
            visualGainFps,
            visualGainRatio
          }
        };
      }

      /* ========================================================================
         RENDERING: CONTROLS, HERO CARDS, 5-STAGE BARS, SVG CHART, DIAGNOSIS
         ======================================================================== */
      function renderAll() {
        enforceConstraints();
        syncUrlFromState();
        const m = computeMetrics(state);
        const maxMult = getMaxMultiplier(state);
        const isController = state.inputMethod === 'controller';
        const isDlss = state.fgTech === 'dlss';

        // Update inline pill labels
        el.nativeIntervalLabel.textContent = `${(1000 / state.baseFps).toFixed(2)} ms/frame`;
        el.fgTechPill.textContent = m.techMeta.pill;
        el.holdFractionLabel.textContent = `${(m.holdFrac * 100).toFixed(1)}% hold`;
        el.resCostLabel.textContent = `${m.rawGpuCostMs.toFixed(2)} ms AI pass`;
        el.refreshIntervalLabel.textContent = `${m.refreshCycle.toFixed(2)} ms cycle`;
        el.mouseWaitLabel.textContent = `${m.periph.mousePollAvg.toFixed(3)} ms avg`;
        el.kbWaitLabel.textContent = isController ? 'N/A (Gamepad)' : `${m.periph.kbPollAvg.toFixed(3)} ms avg`;
        el.kbPreset.disabled = isController;
        el.kbPreset.style.opacity = isController ? '0.45' : '1';

        // Disable GPU Generation pacing toggle when non-DLSS tech is selected
        el.gpuGenGroup.style.opacity = isDlss ? '1' : '0.45';
        el.gpuGenGroup.querySelectorAll('.seg-btn').forEach(btn => {
          btn.disabled = !isDlss;
          btn.title = isDlss ? '' : 'Hardware Flip Metering toggle applies only to DLSS Frame Gen';
        });

        // Sync preset active states & multiplier hardware gating
        el.fpsPresets.querySelectorAll('.preset-btn').forEach(btn => {
          btn.classList.toggle('active', Number(btn.dataset.fps) === state.baseFps);
        });
        el.fgMultButtons.querySelectorAll('.preset-btn').forEach(btn => {
          const mult = Number(btn.dataset.mult);
          const disallowed = mult > maxMult;
          btn.disabled = disallowed;
          btn.title = disallowed
            ? (state.fgTech === 'fsr3' ? 'FSR 3 supports up to 2x Frame Gen' : '3x–6x Multi Frame Gen requires RTX 50-Series')
            : '';
          btn.classList.toggle('active', mult === state.fgMode);
        });

        // 1. Hero Cards
        el.heroNativeFpsPill.textContent = `${Math.round(m.native.fps)} FPS`;
        el.heroNativeE2E.innerHTML = `${fmt1(m.native.e2eLow)}–${fmt1(m.native.e2eHigh)}<span class="unit">ms</span>`;
        el.heroNativeMid.textContent = `Midpoint: ${fmt1(m.native.e2eMid)} ms click-to-photon`;
        el.heroNativePcl.textContent = `${fmt1(m.native.pclLow)}–${fmt1(m.native.pclHigh)} ms`;
        el.heroExternalFloor.textContent = `${fmt1(m.periph.low + m.native.disp.low)}–${fmt1(m.periph.high + m.native.disp.high)} ms`;

        el.heroFgTitle.textContent = `${m.M}x ${m.techMeta.label}`;
        el.heroFgFpsPill.textContent = `${Math.round(m.fg.dispFps)} FPS`;
        el.heroFgE2E.innerHTML = `${fmt1(m.fg.e2eLow)}–${fmt1(m.fg.e2eHigh)}<span class="unit">ms</span>`;
        el.heroFgMid.textContent = `Midpoint: ${fmt1(m.fg.e2eMid)} ms click-to-photon`;
        el.heroFgPcl.textContent = `${fmt1(m.fg.pclLow)}–${fmt1(m.fg.pclHigh)} ms`;
        el.heroFgRealFps.textContent = `${m.fg.realFps.toFixed(1)} FPS`;

        const dLow = Math.min(m.delta.low, m.delta.high);
        const dHigh = Math.max(m.delta.low, m.delta.high);
        el.heroPenaltyPct.textContent = `${m.delta.pct >= 0 ? '+' : ''}${Math.round(m.delta.pct)}%`;
        el.heroPenaltyRange.innerHTML = `${fmtSigned1(dLow)} to ${fmtSigned1(dHigh)}<span class="unit">ms</span>`;
        el.heroPenaltyMid.textContent = `Midpoint delta: ${fmtSigned1(m.delta.mid)} ms`;
        el.heroFeelFps.textContent = `~${m.delta.feelNativeFps} FPS Native`;
        el.heroVisualGain.textContent = `${m.delta.visualGainFps >= 0 ? '+' : ''}${m.delta.visualGainFps} FPS (${m.delta.visualGainRatio.toFixed(2)}x)`;

        el.heroPenaltyCard.classList.remove('penalty-low', 'penalty-mid', 'penalty-high');
        const severityTax = m.delta.fairMid;
        if (severityTax <= 10) {
          el.heroPenaltyCard.classList.add('penalty-low');
        } else if (severityTax <= 20) {
          el.heroPenaltyCard.classList.add('penalty-mid');
        } else {
          el.heroPenaltyCard.classList.add('penalty-high');
        }

        // 2. 5-Stage Stacked Pipeline Bars
        renderPipelineBars(m);

        // 3. Scaling Chart
        el.chartFgLegendText.textContent = `${m.M}x ${m.techMeta.label}`;
        renderScalingChart(m);

        // 4. Diagnosis
        renderDiagnosis(m);
      }

      function renderPipelineBars(m) {
        const maxVal = Math.max(m.native.e2eMid, m.fg.e2eMid);
        const scaleMax = Math.ceil(maxVal / 15) * 15 || 60;
        el.barScaleNote.textContent = `Scale: 0 – ${scaleMax} ms`;

        el.barNativeLabel.textContent = `Native (${Math.round(m.native.fps)} FPS)`;
        el.barNativeTotal.textContent = `${fmt1(m.native.e2eMid)} ms`;
        el.barFgLabel.textContent = `${m.M}x ${m.techMeta.label} (${Math.round(m.fg.dispFps)} FPS displayed / ${m.fg.realFps.toFixed(1)} FPS real)`;
        el.barFgTotal.textContent = `${fmt1(m.fg.e2eMid)} ms`;

        const stages = [
          { key: 'periph',  cls: 'seg-periph',  color: '#94a3b8', name: '1. Peripherals',    nat: m.periph.mid,       fg: m.periph.mid },
          { key: 'cadence', cls: 'seg-cadence', color: '#38bdf8', name: '2. Input Cadence',  nat: m.native.cadence,   fg: m.fg.cadence },
          { key: 'render',  cls: 'seg-render',  color: '#818cf8', name: '3. Render & Queue', nat: m.native.renderMid, fg: m.fg.renderMid },
          { key: 'interp',  cls: 'seg-interp',  color: '#f59e0b', name: '4. Interp Hold + AI', nat: 0,                fg: m.fg.interpMid },
          { key: 'display', cls: 'seg-display', color: '#10b981', name: '5. Display Scanout', nat: m.native.disp.mid, fg: m.fg.disp.mid }
        ];

        function buildTrackHtml(isFg) {
          return stages.map(s => {
            const val = isFg ? s.fg : s.nat;
            if (val <= 0.01) return '';
            const pct = (val / scaleMax) * 100;
            const showLabel = pct >= 7.5;
            return `<div class="bar-seg ${s.cls}" style="width:${pct.toFixed(2)}%" title="${s.name}: ${fmt1(val)} ms">${showLabel ? fmt1(val) : ''}</div>`;
          }).join('');
        }

        el.trackNative.innerHTML = buildTrackHtml(false);
        el.trackFg.innerHTML = buildTrackHtml(true);

        el.stageLegend.innerHTML = stages.map(s => `
          <div class="legend-item">
            <div class="legend-top">
              <span class="legend-swatch" style="background:${s.color};"></span>
              <span>${s.name}</span>
            </div>
            <div class="legend-vals">
              <span class="v-nat">N: ${fmt1(s.nat)}ms</span>
              <span class="v-fg">FG: ${fmt1(s.fg)}ms</span>
            </div>
          </div>
        `).join('');
      }

      function renderScalingChart() {
        const tiers = [30, 60, 90, 120];
        const points = tiers.map(fps => {
          const res = computeMetrics({ ...state, baseFps: fps });
          return {
            fps,
            nat: res.native.e2eMid,
            fg: res.fg.e2eMid,
            fgDisp: Math.round(res.fg.dispFps)
          };
        });

        const W = 760, H = 280;
        const pad = { top: 26, right: 34, bottom: 48, left: 52 };
        const plotW = W - pad.left - pad.right;
        const plotH = H - pad.top - pad.bottom;

        const maxData = Math.max(...points.map(p => Math.max(p.nat, p.fg)));
        const yMax = Math.ceil(maxData / 20) * 20 || 120;
        const yTicks = 5;

        const xForIdx = i => pad.left + (plotW / (points.length - 1)) * i;
        const yForVal = v => pad.top + plotH - (v / yMax) * plotH;

        let svg = '';

        // Horizontal gridlines & Y-axis labels
        for (let i = 0; i <= yTicks; i++) {
          const val = (yMax / yTicks) * i;
          const y = yForVal(val);
          svg += `<line x1="${pad.left}" y1="${y.toFixed(1)}" x2="${W - pad.right}" y2="${y.toFixed(1)}" stroke="#1e2738" stroke-width="1" />`;
          svg += `<text x="${pad.left - 10}" y="${(y + 4).toFixed(1)}" text-anchor="end" fill="#64748b" font-family="ui-monospace, monospace" font-size="11">${Math.round(val)}ms</text>`;
        }

        // 60 FPS Native reference / crossover line
        const ref60 = points.find(p => p.fps === 60);
        if (ref60) {
          const refY = yForVal(ref60.nat);
          svg += `<line x1="${pad.left}" y1="${refY.toFixed(1)}" x2="${W - pad.right}" y2="${refY.toFixed(1)}" stroke="#10b981" stroke-width="1.2" stroke-dasharray="5 5" opacity="0.7" />`;
          svg += `<text x="${W - pad.right - 4}" y="${(refY - 6).toFixed(1)}" text-anchor="end" fill="#10b981" font-family="ui-monospace, monospace" font-size="10.5" font-weight="600">60 FPS Native Ref (${fmt1(ref60.nat)} ms)</text>`;
        }

        // Shaded area between FG and Native curves
        const areaTop = points.map((p, i) => `${xForIdx(i).toFixed(1)},${yForVal(p.fg).toFixed(1)}`).join(' L ');
        const areaBot = [...points].reverse().map((p, revIdx) => {
          const i = points.length - 1 - revIdx;
          return `${xForIdx(i).toFixed(1)},${yForVal(p.nat).toFixed(1)}`;
        }).join(' L ');
        svg += `<path d="M ${areaTop} L ${areaBot} Z" fill="rgba(245, 158, 11, 0.08)" />`;

        // Lines
        const natPath = points.map((p, i) => `${i === 0 ? 'M' : 'L'} ${xForIdx(i).toFixed(1)} ${yForVal(p.nat).toFixed(1)}`).join(' ');
        const fgPath  = points.map((p, i) => `${i === 0 ? 'M' : 'L'} ${xForIdx(i).toFixed(1)} ${yForVal(p.fg).toFixed(1)}`).join(' ');

        svg += `<path d="${natPath}" fill="none" stroke="#22d3ee" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" />`;
        svg += `<path d="${fgPath}" fill="none" stroke="#f59e0b" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" />`;

        // Data points & labels
        points.forEach((p, i) => {
          const x = xForIdx(i);
          const yNat = yForVal(p.nat);
          const yFg = yForVal(p.fg);
          const isCurrent = p.fps === state.baseFps;

          // Vertical guide
          svg += `<line x1="${x.toFixed(1)}" y1="${pad.top}" x2="${x.toFixed(1)}" y2="${pad.top + plotH}" stroke="${isCurrent ? 'rgba(34,211,238,0.22)' : '#1a2130'}" stroke-width="${isCurrent ? '1.5' : '1'}" />`;

          // Dynamically position labels so Native and FG never collide even when Reflex OFF inverts the curves
          const fgIsHigherLatency = p.fg >= p.nat;
          const fgLabelY = fgIsHigherLatency ? (yFg - 10) : (yFg + 18);
          const natLabelY = fgIsHigherLatency ? (yNat + 18) : (yNat - 10);

          // FG point & label
          svg += `<circle cx="${x.toFixed(1)}" cy="${yFg.toFixed(1)}" r="${isCurrent ? 6 : 4.5}" fill="#f59e0b" stroke="#0b0e14" stroke-width="2" />`;
          svg += `<text x="${x.toFixed(1)}" y="${fgLabelY.toFixed(1)}" text-anchor="middle" fill="#f59e0b" font-family="ui-monospace, monospace" font-size="11" font-weight="700">${fmt1(p.fg)}ms</text>`;

          // Native point & label
          svg += `<circle cx="${x.toFixed(1)}" cy="${yNat.toFixed(1)}" r="${isCurrent ? 6 : 4.5}" fill="#22d3ee" stroke="#0b0e14" stroke-width="2" />`;
          svg += `<text x="${x.toFixed(1)}" y="${natLabelY.toFixed(1)}" text-anchor="middle" fill="#22d3ee" font-family="ui-monospace, monospace" font-size="11" font-weight="700">${fmt1(p.nat)}ms</text>`;

          // X-axis tier label
          svg += `<text x="${x.toFixed(1)}" y="${H - 22}" text-anchor="middle" fill="${isCurrent ? '#f1f5f9' : '#94a3b8'}" font-family="ui-monospace, monospace" font-size="11.5" font-weight="${isCurrent ? '700' : '600'}">${p.fps}${p.fps === 60 ? '*' : ''} FPS</text>`;
          svg += `<text x="${x.toFixed(1)}" y="${H - 7}" text-anchor="middle" fill="#64748b" font-family="ui-monospace, monospace" font-size="10">→ ${p.fgDisp} FG</text>`;
        });

        el.scalingChart.innerHTML = svg;
      }

      function renderDiagnosis(m) {
        const items = [];
        const isController = state.inputMethod === 'controller';

        // 1. VRR / V-Sync Ceiling Warning & VRR Disengagement
        if (m.fg.capped && (state.fgTech !== 'driver' || state.syncMode === 'vsync')) {
          const capLabel = state.syncMode === 'vrr' ? `Reflex VRR cap (${m.fg.capTarget} FPS)` : `V-Sync ceiling (${m.fg.capTarget} Hz)`;
          items.push({
            type: 'danger',
            badge: 'CAP HIT',
            html: `<strong>${m.M}x ${m.techMeta.label} hit your ${capLabel}:</strong> To stay under ${m.fg.capTarget} FPS displayed, your GPU is forced to throttle real base rendering down to <strong>${m.fg.realFps.toFixed(1)} FPS</strong> (${m.fg.capTarget} ÷ ${m.M}), inflating both input cadence and the ${(m.holdFrac * 100).toFixed(1)}% interpolation hold. Drop the multiplier or use a higher refresh rate.`
          });
        }

        if (m.fg.disp.vrrDisengaged || m.native.disp.vrrDisengaged) {
          const who = (m.fg.disp.vrrDisengaged && m.native.disp.vrrDisengaged)
            ? 'Both Native and FG'
            : (m.fg.disp.vrrDisengaged ? `${m.M}x ${m.techMeta.label} (${Math.round(m.fg.dispFps)} FPS)` : `Native (${Math.round(m.native.fps)} FPS)`);
          const tip = state.fgTech === 'driver'
            ? `In-game Reflex cannot see Driver / Lossless Scaling's ${m.M}x output—manually cap your game to <strong>${Math.floor(m.vrrCap / m.M)} FPS</strong> so multiplied frames stay inside VRR.`
            : `Enable NVIDIA Reflex or cap FPS below <strong>${m.vrrCap} FPS</strong> to keep FreeSync / G-Sync engaged.`;
          items.push({
            type: 'warn',
            badge: 'VRR OVERRUN',
            html: `<strong>VRR disengaged above ${state.refreshRate} Hz:</strong> ${who} exceeds your monitor's maximum refresh rate, falling back to screen tearing (or V-Sync queuing if forced in driver). ${tip}`
          });
        }

        // 2. Mechanical Feel vs. Visual Smoothness Tradeoff (Mouse vs. Controller aware, fair Reflex baseline)
        const taxForVerdict = m.delta.fairMid;
        if (m.fg.realFps < 45) {
          items.push({
            type: 'danger',
            badge: 'HIGH LAG',
            html: isController
              ? `<strong>Heavy input lag zone (Controller):</strong> Even though analog sticks mask mild latency better than a mouse, <strong>${m.fg.realFps.toFixed(1)} real FPS</strong> feeding ${m.M}x ${m.techMeta.label} pushes total delay to <strong>${fmt1(m.fg.e2eMid)} ms</strong> (~${m.delta.feelNativeFps} FPS feel). Lower settings or use upscaling to raise base FPS first.`
              : `<strong>Heavy rubber-banding zone (Mouse):</strong> With only <strong>${m.fg.realFps.toFixed(1)} real FPS</strong> feeding ${m.M}x ${m.techMeta.label}, the ${(m.holdFrac * 100).toFixed(1)}% interpolation hold adds <strong>${fmt1(m.fg.interpMid)} ms</strong> on its own. Motion looks like ${Math.round(m.fg.dispFps)} FPS, but mouse aim responds closer to <strong>~${m.delta.feelNativeFps} FPS native</strong>.`
          });
        } else if (taxForVerdict <= (isController ? 18 : 11)) {
          items.push({
            type: 'good',
            badge: isController ? 'CONTROLLER OK' : 'SWEET SPOT',
            html: isController
              ? `<strong>Comfortable on Controller:</strong> At <strong>${fmt1(m.fg.e2eMid)} ms</strong> end-to-end (${fmtSigned1(taxForVerdict)} ms vs. Native+Reflex), analog stick deadzones and turn acceleration largely mask the ${m.M}x interpolation tax while giving you <strong>+${m.delta.visualGainFps} displayed FPS</strong>.`
              : `<strong>Low-tax frame generation:</strong> Starting at ${state.baseFps} FPS keeps the ${m.M}x interpolation hold compact (<strong>${fmt1(m.fg.interpMid)} ms</strong>). You gain <strong>+${m.delta.visualGainFps} displayed FPS</strong> while maintaining roughly <strong>~${m.delta.feelNativeFps} FPS native</strong> mouse responsiveness.`
          });
        } else {
          items.push({
            type: 'warn',
            badge: 'TRADEOFF',
            html: isController
              ? `<strong>Noticeable on Controller:</strong> Motion looks like <strong>${Math.round(m.fg.dispFps)} FPS</strong>, and while a gamepad tolerates the <strong>${fmtSigned1(taxForVerdict)} ms</strong> true interpolation tax better than a mouse, total latency (~${fmt1(m.fg.e2eMid)} ms) will still feel slightly heavier in timing-sensitive combat or parries.`
              : `<strong>Visual vs. mechanical split (Mouse):</strong> Motion looks like <strong>${Math.round(m.fg.dispFps)} FPS</strong>, but the <strong>${fmtSigned1(taxForVerdict)} ms</strong> true interpolation tax makes 1:1 mouse aim respond closer to <strong>~${m.delta.feelNativeFps} FPS native</strong>. Great for single-player / scenic titles; avoid for competitive twitch shooters.`
          });
        }

        // 3. Pacing Jitter & FG Implementation Diagnosis
        if (state.fgTech === 'driver') {
          items.push({
            type: 'warn',
            badge: 'POST-PROCESS',
            html: `<strong>Driver / Lossless Scaling overhead:</strong> Post-process FG runs outside the game engine without motion vectors or Reflex hooks, adding an extra <strong>0.5–1.0 real frame + 2–4 ms</strong> capture/compositor buffer on top of standard interpolation—plus potential UI/crosshair warping during fast pans.`
          });
        } else if (state.fgTech === 'fsr3') {
          items.push({
            type: state.reflexMode === 'off' ? 'warn' : 'info',
            badge: 'FSR 3 PACING',
            html: state.reflexMode === 'off'
              ? `<strong>FSR 3 without Anti-Lag 2 / Reflex:</strong> Unlike DLSS FG, FSR 3 does not automatically clear the CPU-to-GPU render queue. Enable in-game Reflex or AMD Anti-Lag 2 to prevent queue bloat.`
              : `<strong>FSR 3 (2x max):</strong> Runs in-engine with motion vectors and relies on software/CPU frame pacing, which shows higher frametime variance than hardware flip metering in CPU-heavy scenes.`
          });
        } else if (state.gpuGen === 'rtx50') {
          items.push({
            type: 'good',
            badge: 'HW FLIP METERING',
            html: `<strong>RTX 50-Series pacing advantage:</strong> Dedicated Hardware Flip Metering moves frame-display timing off the CPU, cutting output pacing jitter by 5–10× vs. 40-series and reducing OLED VRR flicker. (Base-engine traversal stutters still affect real frames.)`
          });
        } else {
          items.push({
            type: 'info',
            badge: 'CPU PACING',
            html: `<strong>RTX 40-Series pacing (2x max):</strong> Ada uses CPU-based software pacing for DLSS FG, which can introduce uneven frame intervals and OLED VRR flicker under heavy CPU load. Cap framerate with an NVIDIA Reflex-compatible limiter to keep frametimes flat.`
          });
        }

        // 4. Reflex & Bottleneck Interaction
        if (state.reflexMode === 'off') {
          const vsyncQueueNote = (state.syncMode === 'vsync' && m.native.capped)
            ? ` Furthermore, hitting the ${state.refreshRate} Hz V-Sync cap without Reflex saturates the swapchain (+2–3 refresh cycles).`
            : '';
          const fgForceNote = m.techMeta.forcesReflex
            ? ` Because DLSS Frame Generation forces Reflex ON internally, raw delta looks artificially favorable (${fmtSigned1(m.delta.mid)} ms) compared to the true <strong>${fmtSigned1(m.delta.fairMid)} ms</strong> tax against <strong>Native + Reflex ON</strong>.`
            : ` Because ${m.techMeta.label} does not auto-enable Reflex, both Native and FG suffer from render queue latency here.`;
          items.push({
            type: 'warn',
            badge: 'REFLEX OFF',
            html: `<strong>Render queue active:</strong> With Reflex OFF while ${state.bottleneck.toUpperCase()}-bound, native rendering carries a render queue penalty.${vsyncQueueNote}${fgForceNote}`
          });
        } else if (state.reflexMode === 'boost' && state.bottleneck === 'gpu') {
          items.push({
            type: 'info',
            badge: 'REFLEX + BOOST',
            html: `<strong>GPU-bound (~0 ms Boost delta):</strong> Your GPU clocks are already maxed at 95–99% load, so "+ Boost" adds no extra latency savings over standard Reflex ON—though it remains a safe floor-raiser for CPU-limited dips. Fixed ${m.M}x AI pass at <strong>${state.resolution.toUpperCase()}</strong> (~${m.effectiveFgCostMs.toFixed(2)} ms) reduces base FPS by <strong>${m.overheadPct.toFixed(1)}%</strong>.`
          });
        } else if (state.reflexMode === 'boost' && state.bottleneck === 'cpu') {
          items.push({
            type: 'good',
            badge: 'REFLEX + BOOST',
            html: `<strong>CPU-bound boost active:</strong> Locking GPU clocks high shaves ~1.5–3.5 ms off GPU execution time, and spare GPU headroom absorbs most of the ${m.M}x ${state.resolution.toUpperCase()} AI pass (only a <strong>${m.overheadPct.toFixed(1)}%</strong> real FPS dip). However, clock speed still cannot compress the <strong>${fmt1(m.fg.interpMid)} ms</strong> interpolation hold.`
          });
        }

        // 5. Display / Sync / LFC Note
        if (m.native.disp.lfcActive && !m.fg.disp.lfcActive) {
          items.push({
            type: 'info',
            badge: 'VRR / LFC',
            html: `<strong>LFC active at native (${Math.round(m.native.fps)} FPS):</strong> Native falls below the 48 Hz VRR floor, triggering Low Framerate Compensation. Your ${state.refreshRate} Hz ${m.panelLabel} still scans out at full ${m.refreshCycle.toFixed(2)} ms velocity, while ${m.M}x FG (${Math.round(m.fg.dispFps)} FPS) lands back inside the native VRR window.`
          });
        } else if (state.syncMode === 'off' && state.scanout === 'center') {
          items.push({
            type: 'info',
            badge: 'V-SYNC OFF',
            html: `<strong>Tearing at crosshair (${fmt1(m.refreshCycle * 0.5)} ms avg):</strong> At the 50% vertical midpoint, V-Sync OFF has the exact same average scanout delay as VRR (${fmt1(m.refreshCycle * 0.5)} ms), while introducing screen tearing that disrupts the pacing of generated frames.`
          });
        }

        // 6. Optional Physical Actuation / Rapid Trigger Note (Controller vs. Mouse/KB aware)
        if (state.showPhysicalNote) {
          if (isController) {
            items.push({
              type: 'info',
              badge: 'GAMEPAD',
              html: `Your <strong>${state.mouseHz} Hz controller</strong> adds <strong>${m.periph.mousePollAvg.toFixed(2)} ms</strong> average polling wait (keyboard polling is excluded in Gamepad mode). Analog stick deadzones and trigger travel mask minor latency well, though they cannot eliminate the <strong>${fmt1(m.fg.interpMid)} ms</strong> GPU interpolation hold.`
            });
          } else {
            const isHe = m.switchTech === 'Hall Effect';
            items.push({
              type: 'info',
              badge: 'PERIPHERALS',
              html: isHe
                ? `Your <strong>${m.kbHz} Hz Hall Effect keyboard</strong> (adjustable 0.1–0.4 mm actuation + Rapid Trigger) and <strong>${state.mouseHz} Hz mouse</strong> shave roughly <strong>2–10 ms</strong> off physical finger-to-actuation travel compared to standard 2.0 mm mechanical switches. This physical head start applies equally to Native and ${m.M}x FG—it lowers your absolute reaction floor, but cannot compress the <strong>${fmt1(m.fg.interpMid)} ms</strong> GPU interpolation hold.`
                : `Your <strong>${m.kbHz} Hz Mechanical keyboard</strong> and <strong>${state.mouseHz} Hz mouse</strong> keep electrical polling overhead under <strong>${fmt1(m.periph.high)} ms</strong>, though standard mechanical switches add ~2–6 ms of physical pre-travel compared to Hall Effect Rapid Trigger boards.`
            });
          }
        }

        el.diagnosisList.innerHTML = items.map(item => `
          <div class="diag-item ${item.type}">
            <span class="diag-badge">${item.badge}</span>
            <div>${item.html}</div>
          </div>
        `).join('');
      }

      /* ========================================================================
         CLIPBOARD (SHARE LINK & SUMMARY)
         ======================================================================== */
      function copyTextToClipboard(text, successMsg, failMsg) {
        try {
          const ta = document.createElement('textarea');
          ta.value = text;
          ta.setAttribute('readonly', '');
          ta.style.position = 'fixed';
          ta.style.left = '-9999px';
          document.body.appendChild(ta);
          ta.select();
          document.execCommand('copy');
          document.body.removeChild(ta);
          showToast(successMsg);
        } catch (err) {
          showToast(failMsg);
        }
      }

      function copyShareLink() {
        copyTextToClipboard(
          buildShareUrl(),
          'Shareable link copied to clipboard!',
          'Could not copy share link.'
        );
      }

      function copySummary() {
        const m = computeMetrics(state);
        const reflexLabel = { off: 'Low-Latency Sync OFF', on: 'Reflex / Anti-Lag 2 ON', boost: 'Reflex + Boost ON' }[state.reflexMode];
        const syncLabel = { vrr: 'VRR/FreeSync/G-Sync ON', off: 'V-Sync OFF', vsync: 'V-Sync ON' }[state.syncMode];
        const gpuLabel = state.fgTech === 'dlss'
          ? (state.gpuGen === 'rtx50' ? 'RTX 50-Series' : 'RTX 40-Series')
          : 'Software Pacing';
        const inputLine = state.inputMethod === 'controller'
          ? `Input: Controller (${state.mouseHz} Hz Polling)`
          : `Input: Mouse & Keyboard (${state.mouseHz} Hz Mouse | ${m.kbHz} Hz ${m.switchTech} Keyboard)`;
        const summary = [
          `Frame Generation End-to-End Latency Summary`,
          `-------------------------------------------`,
          `Config: ${state.baseFps} FPS Base | ${m.M}x ${m.techMeta.label} (${gpuLabel}) | ${reflexLabel} | ${state.bottleneck.toUpperCase()}-Bound`,
          `Display: ${state.resolution.toUpperCase()} @ ${state.refreshRate} Hz ${m.panelLabel} (${syncLabel}, ${state.scanout === 'center' ? 'Center Crosshair' : 'Bottom Edge'})`,
          inputLine,
          ``,
          `Native (${Math.round(m.native.fps)} FPS): ${fmt1(m.native.e2eLow)}–${fmt1(m.native.e2eHigh)} ms E2E (Mid: ${fmt1(m.native.e2eMid)} ms | PCL: ${fmt1(m.native.pclLow)}–${fmt1(m.native.pclHigh)} ms)`,
          `${m.M}x ${m.techMeta.label} (${Math.round(m.fg.dispFps)} FPS disp / ${m.fg.realFps.toFixed(1)} FPS real): ${fmt1(m.fg.e2eLow)}–${fmt1(m.fg.e2eHigh)} ms E2E (Mid: ${fmt1(m.fg.e2eMid)} ms | PCL: ${fmt1(m.fg.pclLow)}–${fmt1(m.fg.pclHigh)} ms)`,
          `Net Penalty: ${fmtSigned1(m.delta.mid)} ms (${m.delta.pct >= 0 ? '+' : ''}${Math.round(m.delta.pct)}%) — Mechanically feels like ~${m.delta.feelNativeFps} FPS Native`
        ].join('\n');

        copyTextToClipboard(summary, 'Summary copied to clipboard!', 'Could not copy summary.');
      }

      /* ========================================================================
         EVENT BINDINGS & INIT
         ======================================================================== */
      function syncControlsFromState() {
        el.baseFpsRange.value = state.baseFps;
        el.baseFpsInput.value = state.baseFps;
        el.fgTech.value = state.fgTech;
        el.reflexMode.value = state.reflexMode;
        el.refreshRate.value = state.refreshRate;
        el.panelType.value = state.panelType;
        el.syncMode.value = state.syncMode;
        el.mouseHz.value = state.mouseHz;
        el.kbPreset.value = state.kbPreset;
        el.showPhysicalNote.checked = state.showPhysicalNote;

        el.gpuGenGroup.querySelectorAll('.seg-btn').forEach(btn => {
          btn.classList.toggle('active', btn.dataset.gpugen === state.gpuGen);
        });
        el.bottleneckGroup.querySelectorAll('.seg-btn').forEach(btn => {
          btn.classList.toggle('active', btn.dataset.bottleneck === state.bottleneck);
        });
        el.resolutionGroup.querySelectorAll('.seg-btn').forEach(btn => {
          btn.classList.toggle('active', btn.dataset.res === state.resolution);
        });
        el.scanoutGroup.querySelectorAll('.seg-btn').forEach(btn => {
          btn.classList.toggle('active', btn.dataset.scanout === state.scanout);
        });
        el.inputMethodGroup.querySelectorAll('.seg-btn').forEach(btn => {
          btn.classList.toggle('active', btn.dataset.input === state.inputMethod);
        });
      }

      function bindEvents() {
        el.baseFpsRange.addEventListener('input', e => {
          state.baseFps = Math.min(240, Math.max(20, Number(e.target.value) || 60));
          el.baseFpsInput.value = state.baseFps;
          renderAll();
        });

        el.baseFpsInput.addEventListener('input', e => {
          const val = Number(e.target.value);
          if (!Number.isNaN(val) && val >= 20 && val <= 240) {
            state.baseFps = Math.round(val);
            el.baseFpsRange.value = state.baseFps;
            renderAll();
          }
        });

        el.baseFpsInput.addEventListener('blur', () => {
          state.baseFps = Math.min(240, Math.max(20, Math.round(Number(el.baseFpsInput.value) || 60)));
          el.baseFpsInput.value = state.baseFps;
          el.baseFpsRange.value = state.baseFps;
          renderAll();
        });

        el.fpsPresets.addEventListener('click', e => {
          const btn = e.target.closest('.preset-btn');
          if (!btn) return;
          state.baseFps = Number(btn.dataset.fps);
          el.baseFpsRange.value = state.baseFps;
          el.baseFpsInput.value = state.baseFps;
          renderAll();
        });

        el.fgMultButtons.addEventListener('click', e => {
          const btn = e.target.closest('.preset-btn');
          if (!btn || btn.disabled) return;
          state.fgMode = Number(btn.dataset.mult);
          renderAll();
        });

        el.fgTech.addEventListener('change', e => {
          state.fgTech = e.target.value;
          enforceConstraints();
          renderAll();
        });

        el.gpuGenGroup.addEventListener('click', e => {
          const btn = e.target.closest('.seg-btn');
          if (!btn || btn.disabled) return;
          state.gpuGen = btn.dataset.gpugen;
          enforceConstraints();
          syncControlsFromState();
          renderAll();
        });

        el.reflexMode.addEventListener('change', e => {
          state.reflexMode = e.target.value;
          renderAll();
        });

        el.bottleneckGroup.addEventListener('click', e => {
          const btn = e.target.closest('.seg-btn');
          if (!btn) return;
          state.bottleneck = btn.dataset.bottleneck;
          syncControlsFromState();
          renderAll();
        });

        el.resolutionGroup.addEventListener('click', e => {
          const btn = e.target.closest('.seg-btn');
          if (!btn) return;
          state.resolution = btn.dataset.res;
          syncControlsFromState();
          renderAll();
        });

        el.refreshRate.addEventListener('change', e => {
          state.refreshRate = Number(e.target.value);
          renderAll();
        });

        el.panelType.addEventListener('change', e => {
          state.panelType = e.target.value;
          renderAll();
        });

        el.syncMode.addEventListener('change', e => {
          state.syncMode = e.target.value;
          renderAll();
        });

        el.scanoutGroup.addEventListener('click', e => {
          const btn = e.target.closest('.seg-btn');
          if (!btn) return;
          state.scanout = btn.dataset.scanout;
          syncControlsFromState();
          renderAll();
        });

        el.inputMethodGroup.addEventListener('click', e => {
          const btn = e.target.closest('.seg-btn');
          if (!btn) return;
          state.inputMethod = btn.dataset.input;
          syncControlsFromState();
          renderAll();
        });

        el.mouseHz.addEventListener('change', e => {
          state.mouseHz = Number(e.target.value);
          renderAll();
        });

        el.kbPreset.addEventListener('change', e => {
          state.kbPreset = e.target.value;
          renderAll();
        });

        el.showPhysicalNote.addEventListener('change', e => {
          state.showPhysicalNote = e.target.checked;
          renderAll();
        });

        el.btnReset.addEventListener('click', () => {
          state = { ...DEFAULTS };
          syncControlsFromState();
          renderAll();
          showToast('Reset to defaults');
        });

        el.btnShare.addEventListener('click', copyShareLink);
        el.btnCopy.addEventListener('click', copySummary);
      }

      loadStateFromUrl();
      bindEvents();
      syncControlsFromState();
      renderAll();
    })();
  </script>
</body>
</html>
