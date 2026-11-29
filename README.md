<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>StarClan Lineage Archive — 22-Agent Deep AI Warrior Cats Genealogy</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800;900&family=Plus+Jakarta+Sans:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            display: ['Cinzel', 'serif'],
            sans: ['Plus Jakarta Sans', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            obsidian: {
              950: '#05070c',
              900: '#0a0f1a',
              850: '#0f1626',
              800: '#151f34',
              700: '#1e2c49',
            }
          }
        }
      }
    };
  </script>
  <style>
    /* Deep celestial twilight theme & custom atmospheric styling */
    body {
      background-color: #05070c;
      color: #e2e8f0;
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* Ambient Starfield Canvas */
    #starfieldCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 0;
    }

    /* Glassmorphism archival panels */
    .archive-panel {
      background: linear-gradient(165deg, rgba(15, 22, 38, 0.88) 0%, rgba(10, 15, 26, 0.94) 100%);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid rgba(148, 163, 184, 0.12);
      box-shadow: 0 20px 50px -15px rgba(0, 0, 0, 0.7), inset 0 1px 0 0 rgba(255, 255, 255, 0.05);
    }

    .archive-subcard {
      background: rgba(6, 10, 18, 0.78);
      border: 1px solid rgba(148, 163, 184, 0.1);
      transition: all 0.25s cubic-bezier(0.16, 1, 0.3, 1);
    }

    .archive-subcard:hover {
      border-color: rgba(251, 191, 36, 0.32);
      background: rgba(12, 18, 32, 0.9);
    }

    /* Custom Scrollbars */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #070b14;
    }
    ::-webkit-scrollbar-thumb {
      background: #253452;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #3b5280;
    }

    /* Pillar Active Aura */
    @keyframes pillarPulse {
      0%, 100% {
        border-color: rgba(245, 158, 11, 0.45);
        box-shadow: 0 0 28px -4px rgba(245, 158, 11, 0.22);
      }
      50% {
        border-color: rgba(251, 191, 36, 0.85);
        box-shadow: 0 0 38px -2px rgba(245, 158, 11, 0.38);
      }
    }
    .pillar-active {
      animation: pillarPulse 2.4s infinite ease-in-out;
    }

    /* Smooth Fade-In */
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(12px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-up {
      animation: fadeUp 0.45s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    /* Subtle holographic border shimmer for forensic callouts */
    .forensic-callout {
      background: linear-gradient(135deg, rgba(245, 158, 11, 0.08) 0%, rgba(14, 165, 233, 0.07) 100%);
      border: 1px solid rgba(251, 191, 36, 0.25);
    }
  </style>
</head>
<body class="font-sans antialiased selection:bg-amber-500/30 selection:text-amber-200">

  <!-- Animated StarClan Celestial Backdrop -->
  <canvas id="starfieldCanvas"></canvas>

  <!-- Floating Toast Notification (Replaces any browser alerts) -->
  <div id="toastBanner" class="fixed bottom-5 right-5 z-50 hidden items-center gap-2.5 px-4 py-3 rounded-xl bg-obsidian-850 border border-emerald-500/40 text-emerald-200 text-xs font-mono shadow-2xl">
    <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
    <span id="toastText">Copied to clipboard</span>
  </div>

  <!-- Main Content Wrapper -->
  <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-7 sm:py-11">

    <!-- Top Celestial Header -->
    <header class="text-center mb-8 sm:mb-11">
      <div class="inline-flex items-center gap-2.5 px-4 py-1.5 rounded-full bg-amber-500/10 border border-amber-400/25 text-amber-300 text-xs font-mono tracking-wider uppercase mb-4 shadow-lg shadow-amber-500/5">
        <span class="w-2 h-2 rounded-full bg-amber-400 animate-pulse"></span>
        <span>7 Research Pillars • 22 Specialist AI Sub-Agents</span>
      </div>

      <h1 class="font-display text-3xl sm:text-5xl lg:text-6xl font-black tracking-tight text-transparent bg-clip-text bg-gradient-to-r from-amber-100 via-amber-300 to-sky-300 drop-shadow-sm">
        StarClan Lineage Archive
      </h1>

      <p class="mt-3.5 text-sm sm:text-base text-slate-400 max-w-3xl mx-auto leading-relaxed">
        Enter any <span class="text-slate-200 font-semibold">Warrior Cats</span> character. Our 7-pillar forensic engine deploys <span class="text-amber-300 font-medium">22 specialized AI sub-agents</span> to excavate all four grandparent quadrants back to founding ancestors, catch ancient SkyClan &amp; outsider roots, resolve pedigree collapse, and verify exact 100.00% bloodline math.
      </p>
    </header>

    <!-- Search Command Console -->
    <section class="archive-panel rounded-2xl p-4 sm:p-6 mb-8">
      <form id="searchForm" class="flex flex-col md:flex-row gap-3">
        <div class="relative flex-1">
          <div class="absolute inset-y-0 left-0 pl-4 flex items-center pointer-events-none">
            <svg class="w-5 h-5 text-amber-400/80" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-4.35-4.35M17 11A6 6 0 115 11a6 6 0 0112 0z" />
            </svg>
          </div>
          <input
            type="text"
            id="catNameInput"
            placeholder="Type any Warrior Cat name (e.g., Nightheart, Shadowsight, Dovewing, Rootspring, Spottedleaf)..."
            autocomplete="off"
            required
            class="w-full pl-12 pr-4 py-4 bg-obsidian-950/90 border border-slate-700/80 rounded-xl text-slate-100 placeholder-slate-500 focus:outline-none focus:ring-2 focus:ring-amber-400/50 focus:border-amber-400 transition text-sm sm:text-base shadow-inner"
          />
        </div>

        <div class="flex gap-2.5">
          <button
            type="submit"
            id="analyzeBtn"
            class="flex-1 md:flex-initial inline-flex items-center justify-center gap-2.5 px-7 py-4 rounded-xl bg-gradient-to-r from-amber-400 via-amber-500 to-orange-500 hover:from-amber-300 hover:to-orange-400 text-slate-950 font-bold text-sm sm:text-base shadow-lg shadow-amber-500/25 transition transform active:scale-[0.99] disabled:opacity-50 disabled:cursor-not-allowed cursor-pointer"
          >
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.2" d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z" />
            </svg>
            <span>Launch 22-Agent Deep Trace</span>
          </button>

          <button
            type="button"
            id="cancelBtn"
            class="hidden inline-flex items-center justify-center px-5 py-4 rounded-xl bg-rose-500/15 hover:bg-rose-500/25 border border-rose-500/40 text-rose-300 font-semibold text-sm transition cursor-pointer"
          >
            Abort
          </button>
        </div>
      </form>

      <!-- Curated Complex Bloodline Presets -->
      <div class="mt-4 pt-3.5 border-t border-slate-800/70 flex flex-wrap items-center gap-2 text-xs">
        <span class="text-slate-400 font-mono uppercase tracking-wider text-[11px] mr-1">Deep Pedigree Presets:</span>
        <button type="button" data-cat="Nightheart" class="preset-chip px-3 py-1.5 rounded-lg bg-amber-500/15 hover:bg-amber-500/25 text-amber-200 border border-amber-500/35 font-semibold transition cursor-pointer">Nightheart</button>
        <button type="button" data-cat="Shadowsight" class="preset-chip px-3 py-1.5 rounded-lg bg-slate-800/70 hover:bg-amber-500/20 hover:text-amber-200 hover:border-amber-500/40 text-slate-300 border border-slate-700/60 transition cursor-pointer">Shadowsight</button>
        <button type="button" data-cat="Rootspring" class="preset-chip px-3 py-1.5 rounded-lg bg-slate-800/70 hover:bg-amber-500/20 hover:text-amber-200 hover:border-amber-500/40 text-slate-300 border border-slate-700/60 transition cursor-pointer">Rootspring</button>
        <button type="button" data-cat="Dovewing" class="preset-chip px-3 py-1.5 rounded-lg bg-slate-800/70 hover:bg-amber-500/20 hover:text-amber-200 hover:border-amber-500/40 text-slate-300 border border-slate-700/60 transition cursor-pointer">Dovewing</button>
        <button type="button" data-cat="Spottedleaf" class="preset-chip px-3 py-1.5 rounded-lg bg-slate-800/70 hover:bg-amber-500/20 hover:text-amber-200 hover:border-amber-500/40 text-slate-300 border border-slate-700/60 transition cursor-pointer">Spottedleaf</button>
        <button type="button" data-cat="Darktail" class="preset-chip px-3 py-1.5 rounded-lg bg-slate-800/70 hover:bg-amber-500/20 hover:text-amber-200 hover:border-amber-500/40 text-slate-300 border border-slate-700/60 transition cursor-pointer">Darktail</button>
        <button type="button" data-cat="Tigerstar" class="preset-chip px-3 py-1.5 rounded-lg bg-slate-800/70 hover:bg-amber-500/20 hover:text-amber-200 hover:border-amber-500/40 text-slate-300 border border-slate-700/60 transition cursor-pointer">Tigerstar</button>
        <button type="button" data-cat="Mistystar" class="preset-chip px-3 py-1.5 rounded-lg bg-slate-800/70 hover:bg-amber-500/20 hover:text-amber-200 hover:border-amber-500/40 text-slate-300 border border-slate-700/60 transition cursor-pointer">Mistystar</button>
      </div>
    </section>

    <!-- Non-intrusive Status / Error Banner -->
    <div id="statusBanner" class="hidden mb-6 p-4 rounded-xl border text-sm flex items-start gap-3 animate-fade-up">
      <svg class="w-5 h-5 shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4m0 4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
      </svg>
      <div id="statusMessage" class="flex-1 leading-relaxed"></div>
    </div>

    <!-- =========================================================================
         LIVE MULTI-PILLAR / 22-AGENT COMMAND MATRIX
         ========================================================================= -->
    <section id="pipelineSection" class="hidden mb-10 archive-panel rounded-2xl p-5 sm:p-7 animate-fade-up">
      <!-- Top Telemetry Header -->
      <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4 pb-5 border-b border-slate-800/90">
        <div>
          <div class="flex items-center gap-3">
            <span id="pipelinePulseDot" class="w-3 h-3 rounded-full bg-amber-400 animate-ping"></span>
            <h2 class="font-display text-xl sm:text-2xl font-bold text-white">
              Forensic Investigation: <span id="pipelineTargetName" class="text-amber-300"></span>
            </h2>
          </div>
          <p id="pipelineSubtitle" class="text-xs sm:text-sm text-slate-400 mt-1">
            Dispatching 7 specialized research pillars (22 individual AI sub-agents) to excavate every ancestor, book, guide, and author statement...
          </p>
        </div>

        <!-- Live Telemetry Counters -->
        <div class="grid grid-cols-3 gap-2.5 sm:gap-3 bg-obsidian-950/90 p-3 rounded-xl border border-slate-800 shrink-0">
          <div class="px-2">
            <div class="text-[10px] uppercase tracking-wider text-slate-500 font-mono">Elapsed</div>
            <div id="elapsedTimer" class="font-mono text-sm sm:text-base font-bold text-amber-300">00:00</div>
          </div>
          <div class="px-2 border-x border-slate-800">
            <div class="text-[10px] uppercase tracking-wider text-slate-500 font-mono">Pillars</div>
            <div id="pillarCounter" class="font-mono text-sm sm:text-base font-bold text-sky-300">0 / 7</div>
          </div>
          <div class="px-2">
            <div class="text-[10px] uppercase tracking-wider text-slate-500 font-mono">AI Agents</div>
            <div id="agentCounter" class="font-mono text-sm sm:text-base font-bold text-emerald-400">0 / 22</div>
          </div>
        </div>
      </div>

      <!-- Master Progress Bar -->
      <div class="w-full h-2.5 bg-obsidian-950 rounded-full overflow-hidden my-5 border border-slate-800">
        <div id="overallProgressBar" class="h-full bg-gradient-to-r from-amber-500 via-orange-400 to-emerald-400 transition-all duration-500 ease-out" style="width: 0%"></div>
      </div>

      <!-- 7 Pillars Grid (Each containing 2–4 Specialist Sub-Agents) -->
      <div id="pillarsGrid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-4">
        <!-- Rendered dynamically by JS -->
      </div>
    </section>

    <!-- =========================================================================
         FINAL FORENSIC LINEAGE DOSSIER REPORT
         ========================================================================= -->
    <main id="resultsSection" class="hidden space-y-7 animate-fade-up">

      <!-- 1. Hero Character Identity & Canon Verdict Dossier -->
      <section class="archive-panel rounded-2xl overflow-hidden">
        <!-- Decorative Top Clan Spectrum Strip -->
        <div id="heroTopStrip" class="h-2 w-full bg-gradient-to-r from-amber-500 via-sky-500 to-emerald-500"></div>

        <div class="p-6 sm:p-8">
          <div class="flex flex-col lg:flex-row lg:items-start justify-between gap-6 pb-6 border-b border-slate-800/90">
            <div class="flex items-start gap-4 sm:gap-5">
              <!-- Dynamic Clan Crest Medallion -->
              <div id="heroClanCrest" class="w-16 h-16 sm:w-20 sm:h-20 rounded-2xl bg-obsidian-950 border border-slate-700/80 flex items-center justify-center shrink-0 shadow-xl">
                <!-- SVG Emblem injected dynamically -->
              </div>

              <div>
                <div class="flex flex-wrap items-center gap-2 mb-2">
                  <span id="canonBadge" class="px-3 py-1 rounded-full text-xs font-mono font-bold uppercase tracking-wider border"></span>
                  <span id="allegianceBadge" class="px-3 py-1 rounded-full text-xs font-semibold bg-slate-800/90 text-slate-200 border border-slate-700"></span>
                  <span id="rankBadge" class="hidden px-3 py-1 rounded-full text-xs font-mono bg-amber-500/10 text-amber-300 border border-amber-500/30"></span>
                </div>

                <h2 id="resultCatName" class="font-display text-3xl sm:text-5xl font-black text-white tracking-tight"></h2>
                <p id="resultEra" class="text-xs sm:text-sm text-slate-400 mt-1.5 font-medium"></p>
              </div>
            </div>

            <!-- Circular SVG Confidence Gauge -->
            <div class="flex items-center gap-4 bg-obsidian-950/90 border border-slate-800 rounded-2xl px-5 py-4 shrink-0 self-start lg:self-center">
              <div class="relative w-16 h-16 flex items-center justify-center">
                <svg class="w-full h-full transform -rotate-90" viewBox="0 0 64 64">
                  <circle cx="32" cy="32" r="26" fill="transparent" stroke="#1e293b" stroke-width="6"></circle>
                  <circle id="confidenceRingCircle" cx="32" cy="32" r="26" fill="transparent" stroke="#10b981" stroke-width="6" stroke-dasharray="163.36" stroke-dashoffset="0" stroke-linecap="round"></circle>
                </svg>
                <span id="confidenceValue" class="absolute font-mono text-sm font-bold text-emerald-400">99%</span>
              </div>
              <div>
                <div class="text-[11px] font-mono uppercase tracking-wider text-slate-500">Forensic Certainty</div>
                <div class="text-sm font-bold text-slate-200 mt-0.5">22-Agent Consensus</div>
                <div class="text-[11px] text-slate-400">Cross-verified canon</div>
              </div>
            </div>
          </div>

          <!-- Executive Lineage Narrative -->
          <p id="resultSummary" class="mt-6 text-sm sm:text-base text-slate-300 leading-relaxed"></p>

          <!-- Pedigree Collapse / Shared Ancestor Telemetry Banner -->
          <div id="pedigreeCollapseBox" class="hidden mt-5 p-4 rounded-xl forensic-callout">
            <div class="flex items-start gap-3">
              <div class="w-7 h-7 rounded-lg bg-amber-500/20 border border-amber-400/40 text-amber-300 flex items-center justify-center shrink-0 mt-0.5 font-mono text-xs font-bold">
                🧬
              </div>
              <div>
                <div class="text-xs font-mono uppercase tracking-wider text-amber-300 font-bold">
                  Pedigree Collapse &amp; Shared Bloodlines Detected
                </div>
                <p id="pedigreeCollapseText" class="text-xs sm:text-sm text-slate-200 mt-1 leading-relaxed"></p>
              </div>
            </div>
          </div>

          <!-- Book & Media Appearance Pills -->
          <div id="mediaAppearancesRow" class="mt-5 pt-5 border-t border-slate-800/70 grid grid-cols-1 sm:grid-cols-3 gap-3">
            <div class="p-3.5 rounded-xl bg-obsidian-950/80 border border-slate-800/80">
              <div class="text-[10px] font-mono uppercase tracking-wider text-amber-400 mb-1">Main Arcs</div>
              <div id="mainArcsText" class="text-xs text-slate-300 leading-relaxed">—</div>
            </div>
            <div class="p-3.5 rounded-xl bg-obsidian-950/80 border border-slate-800/80">
              <div class="text-[10px] font-mono uppercase tracking-wider text-sky-400 mb-1">Super Editions &amp; Novellas</div>
              <div id="sideBooksText" class="text-xs text-slate-300 leading-relaxed">—</div>
            </div>
            <div class="p-3.5 rounded-xl bg-obsidian-950/80 border border-slate-800/80">
              <div class="text-[10px] font-mono uppercase tracking-wider text-purple-400 mb-1">Mangas, Guides &amp; Author Canon</div>
              <div id="guidesAndAuthorText" class="text-xs text-slate-300 leading-relaxed">—</div>
            </div>
          </div>

          <!-- Closest Canon Matches (Shown if Non-Canon or Multiple Namesakes Exist) -->
          <div id="closestMatchesBox" class="hidden mt-5 p-4 rounded-xl bg-amber-500/10 border border-amber-500/30">
            <h3 class="text-xs font-mono uppercase tracking-wider text-amber-300 font-bold mb-2">Canon Namesakes &amp; Closest Matches Found:</h3>
            <div id="closestMatchesList" class="flex flex-wrap gap-2"></div>
          </div>
        </div>
      </section>

      <!-- 2. Clan & Group Heritage Percentages + Visual Spectrum -->
      <section id="heritageGridContainer" class="space-y-6">
        <!-- Full-Width 100% Genetic Spectrum Bar -->
        <div class="archive-panel rounded-2xl p-5 sm:p-6">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
            <div>
              <h3 class="font-display text-lg sm:text-xl font-bold text-white">Complete Bloodline Spectrum (100%)</h3>
              <p class="text-xs text-slate-400">Combined ancestral proportion across all Clans &amp; outsider groups</p>
            </div>
            <span class="px-3 py-1 rounded-lg bg-emerald-500/10 border border-emerald-500/30 text-emerald-300 font-mono text-xs font-semibold">
              Verified Sum: 100.00%
            </span>
          </div>
          <div id="stackedSpectrumBar" class="w-full h-5 rounded-xl overflow-hidden flex bg-obsidian-950 border border-slate-800 p-0.5 gap-0.5">
            <!-- Segments injected dynamically -->
          </div>
        </div>

        <!-- Donut Chart + Detailed Percentage Cards -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <!-- Left: Interactive Radial Donut Ring -->
          <div class="lg:col-span-5 archive-panel rounded-2xl p-6 flex flex-col items-center justify-between">
            <div class="w-full">
              <h3 class="font-display text-lg font-bold text-white">Ancestral Ring Breakdown</h3>
              <p class="text-xs text-slate-400 mt-0.5">Proportional distribution by Clan &amp; outsider origin</p>
            </div>

            <div class="relative w-64 h-64 sm:w-72 sm:h-72 flex items-center justify-center my-4">
              <svg id="heritageDonutSvg" viewBox="0 0 240 240" class="w-full h-full transform -rotate-90 drop-shadow-2xl"></svg>
              <div class="absolute inset-0 flex flex-col items-center justify-center text-center pointer-events-none px-8">
                <span class="text-[10px] font-mono uppercase tracking-widest text-slate-400">Primary Heritage</span>
                <span id="dominantGroupLabel" class="font-display text-lg sm:text-xl font-extrabold text-white mt-1 leading-tight">—</span>
                <span id="dominantPercentLabel" class="font-mono text-sm font-bold text-amber-400 mt-1">—</span>
              </div>
            </div>

            <div id="donutLegend" class="w-full grid grid-cols-2 gap-2 text-xs"></div>
          </div>

          <!-- Right: Detailed Clan/Group Cards -->
          <div class="lg:col-span-7 archive-panel rounded-2xl p-6">
            <div class="flex items-center justify-between mb-4">
              <div>
                <h3 class="font-display text-lg font-bold text-white">Detailed Clan &amp; Group Percentages</h3>
                <p class="text-xs text-slate-400">Click any key ancestor badge below to run a deep trace on that cat</p>
              </div>
            </div>

            <div id="percentageBarsList" class="space-y-4">
              <!-- Populated dynamically -->
            </div>
          </div>
        </div>

        <!-- Forensic Ancestral Branch & Fraction Ledger (Every Single Traced Path) -->
        <div id="branchLedgerSection" class="archive-panel rounded-2xl p-5 sm:p-6">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 pb-4 border-b border-slate-800/80">
            <div>
              <h3 class="font-display text-lg sm:text-xl font-bold text-white">Forensic Ancestral Branch &amp; Fraction Ledger</h3>
              <p class="text-xs text-slate-400 mt-0.5">Every terminal lineage path traced from Subject down to root Clan or outsider ancestor ($1/2^n$ binary weighting)</p>
            </div>
            <span id="branchCountBadge" class="px-3 py-1 rounded-lg bg-sky-500/10 border border-sky-500/30 text-sky-300 font-mono text-xs font-semibold self-start sm:self-center">
              0 Branches Traced
            </span>
          </div>

          <div id="branchLedgerGrid" class="mt-4 grid grid-cols-1 md:grid-cols-2 gap-3">
            <!-- Populated dynamically -->
          </div>
        </div>
      </section>

      <!-- 3. Interactive Multi-Generational Pedigree Diagram -->
      <section id="pedigreeCard" class="archive-panel rounded-2xl p-6 sm:p-7">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-6">
          <div>
            <h3 class="font-display text-xl font-bold text-white">Verified Biological Pedigree Architecture</h3>
            <p class="text-xs sm:text-sm text-slate-400 mt-0.5">Click any ancestor card in the tree to launch an immediate lineage investigation on them</p>
          </div>
          <div id="adoptiveTag" class="hidden text-xs px-3.5 py-2 rounded-xl bg-purple-500/15 border border-purple-500/35 text-purple-200 font-medium"></div>
        </div>

        <div class="space-y-5">
          <!-- Tier 1: Subject -->
          <div class="flex justify-center">
            <div id="treeSubjectNode" class="w-full sm:w-96 p-4 rounded-2xl bg-gradient-to-b from-amber-500/15 to-obsidian-950 border border-amber-400/45 text-center shadow-lg shadow-amber-500/5"></div>
          </div>

          <!-- Tier Connector -->
          <div class="hidden sm:flex justify-center">
            <div class="w-1/2 h-5 border-t-2 border-x-2 border-slate-700/80 rounded-t-xl"></div>
          </div>

          <!-- Tier 2: Biological Parents (50% each) -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div id="treeMotherNode" class="p-4 rounded-xl archive-subcard"></div>
            <div id="treeFatherNode" class="p-4 rounded-xl archive-subcard"></div>
          </div>

          <!-- Tier 3: Biological Grandparents (25% each) -->
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5 pt-1">
            <div id="treeMGMNode" class="p-3.5 rounded-xl archive-subcard"></div>
            <div id="treeMGFNode" class="p-3.5 rounded-xl archive-subcard"></div>
            <div id="treePGMNode" class="p-3.5 rounded-xl archive-subcard"></div>
            <div id="treePGFNode" class="p-3.5 rounded-xl archive-subcard"></div>
          </div>

          <!-- Tier 4: Notable Great-Grandparents & Root Ancestors -->
          <div id="rootAncestorsWrapper" class="pt-4 border-t border-slate-800/80">
            <div class="text-xs font-mono uppercase tracking-wider text-slate-400 mb-3">Deeper Generations &amp; Cross-Clan Root Ancestors:</div>
            <div id="rootAncestorsList" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-2.5"></div>
          </div>
        </div>
      </section>

      <!-- 4. Complete Related Cats Registry ("ALL Related Cats") -->
      <section id="allRelativesSection" class="archive-panel rounded-2xl p-6 sm:p-7">
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4 pb-5 border-b border-slate-800/80">
          <div>
            <h3 class="font-display text-xl font-bold text-white">Complete Related Cats Directory</h3>
            <p class="text-xs sm:text-sm text-slate-400 mt-0.5">Every verified relative across books &amp; author records — search, filter by kin type, or click any cat to trace</p>
          </div>

          <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-2.5">
            <!-- Live Search inside Relatives -->
            <input
              type="text"
              id="relativeSearchInput"
              placeholder="Filter relatives by name or Clan..."
              class="px-3.5 py-2 rounded-xl bg-obsidian-950/90 border border-slate-700/80 text-xs text-slate-200 placeholder-slate-500 focus:outline-none focus:border-amber-400"
            />

            <!-- Category Filter Pills -->
            <div id="relativeFilterBar" class="flex flex-wrap gap-1.5 text-xs">
              <button type="button" data-filter="ALL" class="rel-filter-btn px-3 py-1.5 rounded-lg bg-amber-500/20 text-amber-200 border border-amber-500/40 font-semibold cursor-pointer">All Kin</button>
              <button type="button" data-filter="Parent" class="rel-filter-btn px-3 py-1.5 rounded-lg bg-slate-800/80 text-slate-300 border border-slate-700/70 hover:bg-slate-700 cursor-pointer">Parents</button>
              <button type="button" data-filter="Sibling" class="rel-filter-btn px-3 py-1.5 rounded-lg bg-slate-800/80 text-slate-300 border border-slate-700/70 hover:bg-slate-700 cursor-pointer">Siblings</button>
              <button type="button" data-filter="Mate" class="rel-filter-btn px-3 py-1.5 rounded-lg bg-slate-800/80 text-slate-300 border border-slate-700/70 hover:bg-slate-700 cursor-pointer">Mates &amp; Kits</button>
              <button type="button" data-filter="Ancestor" class="rel-filter-btn px-3 py-1.5 rounded-lg bg-slate-800/80 text-slate-300 border border-slate-700/70 hover:bg-slate-700 cursor-pointer">Ancestors</button>
            </div>
          </div>
        </div>

        <div id="allRelativesGrid" class="mt-5 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-3">
          <!-- Populated dynamically -->
        </div>
      </section>

      <!-- 5. Author Confirmations, Retcons & Grounded Sources -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <!-- Author Confirmations & Retcon Audit -->
        <div class="lg:col-span-7 archive-panel rounded-2xl p-6">
          <h3 class="font-display text-lg font-bold text-white mb-1">Author Confirmations, Retcons &amp; Canon Audit</h3>
          <p class="text-xs text-slate-400 mb-4">Findings from Vicky Holmes, Kate Cary, Su Susann updates, The Ultimate Guide &amp; WarriorCats.com</p>
          <ul id="authorNotesList" class="space-y-3 text-sm text-slate-300"></ul>
        </div>

        <!-- Grounding Web Citations & Agent Vault Trigger -->
        <div class="lg:col-span-5 archive-panel rounded-2xl p-6 flex flex-col justify-between">
          <div>
            <h3 class="font-display text-lg font-bold text-white mb-1">Grounded Archive Citations</h3>
            <p class="text-xs text-slate-400 mb-4">Verified web sources consulted across all 22 specialist AI agents</p>
            <div id="sourcesList" class="space-y-2 max-h-56 overflow-y-auto pr-1 text-xs"></div>
          </div>

          <div class="mt-6 pt-4 border-t border-slate-800/80 space-y-2.5">
            <button
              type="button"
              id="copyDossierBtn"
              class="w-full py-2.5 px-4 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 text-amber-200 text-xs font-mono font-semibold uppercase tracking-wider border border-amber-500/35 transition flex items-center justify-center gap-2 cursor-pointer"
            >
              <span>Copy Complete Lineage Summary</span>
            </button>

            <button
              type="button"
              id="toggleAuditDrawerBtn"
              class="w-full py-3 px-4 rounded-xl bg-gradient-to-r from-slate-800 to-slate-800/80 hover:from-amber-500/20 hover:to-orange-500/20 text-slate-200 text-xs font-mono font-semibold uppercase tracking-wider border border-slate-700 hover:border-amber-500/40 transition flex items-center justify-center gap-2 cursor-pointer"
            >
              <span>Open Full 22-Agent Forensic Vault</span>
              <svg id="auditDrawerChevron" class="w-4 h-4 transition-transform duration-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
              </svg>
            </button>
          </div>
        </div>
      </div>

      <!-- 6. Expandable Full 22-Agent Forensic Transcript Vault -->
      <section id="fullAuditDrawer" class="hidden archive-panel rounded-2xl p-6 sm:p-7 space-y-5">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 pb-4 border-b border-slate-800">
          <div>
            <h3 class="font-display text-xl font-bold text-amber-300">Complete Multi-Agent Forensic Transcript Vault</h3>
            <p class="text-xs text-slate-400 mt-0.5">Raw step-by-step intelligence reports produced by every individual specialist AI sub-agent across all 7 pillars</p>
          </div>
          <span class="text-xs font-mono px-3 py-1 rounded-lg bg-obsidian-950 text-slate-300 border border-slate-800">22 Sub-Agent Reports</span>
        </div>

        <div id="fullAuditContent" class="space-y-5"></div>
      </section>

    </main>
  </div>

  <script>
    /**
     * ============================================================================
     * STARCLAN LINEAGE ARCHIVE — 7-PILLAR / 22-SPECIALIST-AGENT AI ARCHITECTURE
     * ============================================================================
     * Pillar I   : Canon & Media Cross-Examination (4 Parallel Specialist AIs)
     * Pillar II  : Immediate Kin & True Biological Parentage (3 Parallel Specialist AIs)
     * Pillar III : 4-Quadrant Deep Pedigree Excavation (4 Parallel Specialist AIs: MGM, MGF, PGM, PGF)
     * Pillar IV  : Ancient SkyClan, Kittypet, Rogue & Tribe Bloodlines (3 Parallel Specialist AIs)
     * Pillar V   : Retcons, Pedigree Collapse & Canon Dispute Audit (3 Parallel Specialist AIs)
     * Pillar VI  : Exact Mendelian Binary Fraction & Percentage Engine (3 Parallel Specialist AIs)
     * Pillar VII : Chief Archivist Kinship & Master Dossier Compilation (2 Sequential AIs)
     * Total      : 22 Specialized AI Checks working in concert with step-by-step reasoning.
     */

    const apiKey = ""; // Provided automatically by runtime
    const MODEL_NAME = "gemini-3-flash-preview";
    const API_URL = `https://generativelanguage.googleapis.com/v1beta/models/${MODEL_NAME}:generateContent?key=${apiKey}`;

    // ============================================================================
    // 1. AMBIENT STARFIELD CANVAS ANIMATION
    // ============================================================================
    (function initStarfield() {
      const canvas = document.getElementById("starfieldCanvas");
      if (!canvas) return;
      const ctx = canvas.getContext("2d");
      let width = (canvas.width = window.innerWidth);
      let height = (canvas.height = window.innerHeight);

      const stars = Array.from({ length: 110 }, () => ({
        x: Math.random() * width,
        y: Math.random() * height,
        r: Math.random() * 1.4 + 0.3,
        alpha: Math.random() * 0.7 + 0.15,
        speed: Math.random() * 0.14 + 0.03,
        twinkleOffset: Math.random() * Math.PI * 2
      }));

      window.addEventListener("resize", () => {
        width = canvas.width = window.innerWidth;
        height = canvas.height = window.innerHeight;
      });

      function drawStars(time) {
        ctx.clearRect(0, 0, width, height);
        for (const s of stars) {
          s.y -= s.speed;
          if (s.y < 0) {
            s.y = height;
            s.x = Math.random() * width;
          }
          const twinkle = Math.sin(time * 0.0018 + s.twinkleOffset) * 0.25;
          const currentAlpha = Math.max(0.08, Math.min(0.95, s.alpha + twinkle));
          ctx.beginPath();
          ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
          ctx.fillStyle = `rgba(226, 232, 240, ${currentAlpha})`;
          ctx.fill();
        }
        requestAnimationFrame(drawStars);
      }

      window.addEventListener("load", () => requestAnimationFrame(drawStars));
      requestAnimationFrame(drawStars);
    })();

    // ============================================================================
    // 2. CLAN & GROUP STYLING + CUSTOM SVG CREST EMBLEMS
    // ============================================================================
    const GROUP_PALETTE = {
      "ThunderClan": {
        hex: "#f97316",
        bg: "bg-orange-500/15",
        text: "text-orange-300",
        border: "border-orange-500/40",
        svg: `<svg class="w-6 h-6 text-orange-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M13 2L3 14h9l-1 8 10-12h-9l1-8z"/></svg>`
      },
      "RiverClan": {
        hex: "#0ea5e9",
        bg: "bg-sky-500/15",
        text: "text-sky-300",
        border: "border-sky-500/40",
        svg: `<svg class="w-6 h-6 text-sky-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M2 12c2.5-3 5.5-3 8 0s5.5 3 8 0 3.5-2 4-1.5M2 17c2.5-3 5.5-3 8 0s5.5 3 8 0 3.5-2 4-1.5M2 7c2.5-3 5.5-3 8 0s5.5 3 8 0 3.5-2 4-1.5"/></svg>`
      },
      "WindClan": {
        hex: "#22c55e",
        bg: "bg-emerald-500/15",
        text: "text-emerald-300",
        border: "border-emerald-500/40",
        svg: `<svg class="w-6 h-6 text-emerald-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M9.59 4.59A2 2 0 1111 8H2m10.59 11.41A2 2 0 1014 16H2m15.73-8.27A2.5 2.5 0 1119.5 12H2"/></svg>`
      },
      "ShadowClan": {
        hex: "#a855f7",
        bg: "bg-purple-500/15",
        text: "text-purple-300",
        border: "border-purple-500/40",
        svg: `<svg class="w-6 h-6 text-purple-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M21 12.79A9 9 0 1111.21 3 7 7 0 0021 12.79z"/></svg>`
      },
      "SkyClan": {
        hex: "#38bdf8",
        bg: "bg-cyan-500/15",
        text: "text-cyan-300",
        border: "border-cyan-500/40",
        svg: `<svg class="w-6 h-6 text-cyan-300" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M12 3l2.2 5.4L20 9l-4.4 3.8L16.9 18.5 12 15.4 7.1 18.5 8.4 12.8 4 9l5.8-.6L12 3z"/></svg>`
      },
      "Kittypet": {
        hex: "#f43f5e",
        bg: "bg-rose-500/15",
        text: "text-rose-300",
        border: "border-rose-500/40",
        svg: `<svg class="w-6 h-6 text-rose-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="13" r="6"/><path stroke-linecap="round" d="M9 4h6l-1.5 3h-3L9 4z"/><circle cx="12" cy="14" r="1.5" fill="currentColor"/></svg>`
      },
      "Rogue / Loner": {
        hex: "#eab308",
        bg: "bg-yellow-500/15",
        text: "text-yellow-300",
        border: "border-yellow-500/40",
        svg: `<svg class="w-6 h-6 text-yellow-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M4 20L18 6M8 20L20 8M4 15L14 5"/></svg>`
      },
      "Tribe of Rushing Water": {
        hex: "#6366f1",
        bg: "bg-indigo-500/15",
        text: "text-indigo-300",
        border: "border-indigo-500/40",
        svg: `<svg class="w-6 h-6 text-indigo-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M3 20l6-11 4 6 3-4 5 9H3z"/></svg>`
      },
      "The Sisters": {
        hex: "#e879f9",
        bg: "bg-fuchsia-500/15",
        text: "text-fuchsia-300",
        border: "border-fuchsia-500/40",
        svg: `<svg class="w-6 h-6 text-fuchsia-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="7"/><path stroke-linecap="round" d="M12 2v3M12 19v3M2 12h3M19 12h3"/></svg>`
      },
      "Ancient / Other": {
        hex: "#94a3b8",
        bg: "bg-slate-500/15",
        text: "text-slate-300",
        border: "border-slate-500/40",
        svg: `<svg class="w-6 h-6 text-slate-300" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="8"/><path stroke-linecap="round" d="M12 8v4l3 2"/></svg>`
      }
    };

    function getGroupStyle(groupName) {
      if (!groupName) return GROUP_PALETTE["Ancient / Other"];
      const lower = groupName.toLowerCase();
      if (lower.includes("thunder")) return GROUP_PALETTE["ThunderClan"];
      if (lower.includes("river")) return GROUP_PALETTE["RiverClan"];
      if (lower.includes("wind")) return GROUP_PALETTE["WindClan"];
      if (lower.includes("shadow")) return GROUP_PALETTE["ShadowClan"];
      if (lower.includes("sky")) return GROUP_PALETTE["SkyClan"];
      if (lower.includes("kittypet")) return GROUP_PALETTE["Kittypet"];
      if (lower.includes("rogue") || lower.includes("loner") || lower.includes("bloodclan")) return GROUP_PALETTE["Rogue / Loner"];
      if (lower.includes("tribe")) return GROUP_PALETTE["Tribe of Rushing Water"];
      if (lower.includes("sister")) return GROUP_PALETTE["The Sisters"];
      return GROUP_PALETTE["Ancient / Other"];
    }

    // ============================================================================
    // 3. DEFINITION OF THE 7 PILLARS & 22 SPECIALIST SUB-AGENTS
    // ============================================================================
    const RESEARCH_PILLARS = [
      {
        id: 1,
        name: "Pillar I: Canon & Bibliography Audit",
        subtitle: "4 Specialist AIs auditing every book format & author canon",
        agents: [
          {
            id: "1A",
            label: "Main Arcs 1–9 AI",
            focus: "Prophecies Begin through Changing Skies",
            promptFn: (cat) => `Think step-by-step as Specialist Agent 1A (Main Arcs Archivist) for Warrior Cats. Search specifically across all 9 main book arcs (The Prophecies Begin, The New Prophecy, Power of Three, Omen of the Stars, Dawn of the Clans, A Vision of Shadows, The Broken Code, A Starless Clan, Changing Skies) for "${cat}". List exact arcs/books they appear in, their allegiance(s), ranks, and note if multiple cats share this name.`
          },
          {
            id: "1B",
            label: "Super Editions & Novellas AI",
            focus: "All Super Editions & e-Book Novellas",
            promptFn: (cat) => `Think step-by-step as Specialist Agent 1B (Super Editions & Novellas Specialist) for Warrior Cats. Search across ALL Super Editions (Firestar's Quest, Bluestar's Prophecy, Crookedstar's Promise, Tallstar's Revenge, Yellowfang's Secret, Crowfeather's Trial, Squirrelflight's Hope, Leopardstar's Honor, Onestar's Confession, Riverstar's Home, Ivypool's Heart, etc.) and ALL Novellas (Hollyleaf's Story, Dovewing's Silence, Mapleshade's Vengeance, Pinestar's Choice, Spottedleaf's Heart, Tawnypelt's Clan, Blackfoot's Reckoning, Daisy's Kin, etc.) for "${cat}".`
          },
          {
            id: "1C",
            label: "Mangas & Field Guides AI",
            focus: "Graphic Novels, Ultimate Guide & Secrets/Code",
            promptFn: (cat) => `Think step-by-step as Specialist Agent 1C (Graphic Novels & Field Guides Auditor) for Warrior Cats. Search across all Warrior Cats graphic novels/mangas (Graystripe's Adventure, Tigerstar & Sasha, Ravenpaw's Path, SkyClan & the Stranger, A Shadow in RiverClan, Winds of Change, Exile from ShadowClan, Thief in ThunderClan) and Field Guides (Secrets of the Clans, Code of the Clans, Battles of the Clans, The Ultimate Guide 2013 & 2023) for "${cat}".`
          },
          {
            id: "1D",
            label: "Author Canon & Official Tree AI",
            focus: "Erin Hunter Q&As, Su Susann & WarriorCats.com",
            promptFn: (cat) => `Think step-by-step as Specialist Agent 1D (Author Statements & Official Tree Verifier) for Warrior Cats. Check if "${cat}" exists in official canon, Erin Hunter author statements (Vicky Holmes Facebook, Kate Cary BlogClan, Cherith Baldry), Su Susann's Missing Kits posts, or the WarriorCats.com Official Family Tree. If "${cat}" is NOT a canon cat, state that clearly and list closest canonical namesakes.`
          }
        ]
      },
      {
        id: 2,
        name: "Pillar II: Immediate Kin & Parentage",
        subtitle: "3 Specialist AIs separating biological vs. adoptive relatives",
        agents: [
          {
            id: "2A",
            label: "Biological Mother AI",
            focus: "True Dam vs. Adoptive/Foster Queens",
            promptFn: (cat, ctx) => `Think step-by-step as Specialist Agent 2A (Biological Mother Verifier) for "${cat}". Using Pillar I context:\n${ctx}\nVerify "${cat}"'s exact BIOLOGICAL mother (distinguishing any adoptive/foster mothers like Squirrelflight vs Leafpool, Ferncloud, Daisy, Goldenflower, etc.). State her mother's birth Clan/group.`
          },
          {
            id: "2B",
            label: "Biological Father AI",
            focus: "True Sire & Secret Cross-Clan Fathers",
            promptFn: (cat, ctx) => `Think step-by-step as Specialist Agent 2B (Biological Father & Forbidden Romance Auditor) for "${cat}". Using Pillar I context:\n${ctx}\nVerify "${cat}"'s exact BIOLOGICAL father (catching secret/cross-clan fathers like Crowfeather, Oakheart, Graystripe, Tigerstar, Onestar, Jake, etc., vs adoptive fathers like Bramblestar or Thrushpelt). State his birth Clan/group.`
          },
          {
            id: "2C",
            label: "Siblings, Mates & Kits AI",
            focus: "Full/Half Siblings, Mates & Offspring",
            promptFn: (cat, ctx) => `Think step-by-step as Specialist Agent 2C (Littermates, Mates & Descendants Registrar) for "${cat}". Using Pillar I context:\n${ctx}\nList ALL canonical full siblings, half-siblings (maternal & paternal), mates/former mates, and kits/descendants of "${cat}", with each relative's Clan/group.`
          }
        ]
      },
      {
        id: 3,
        name: "Pillar III: 4-Quadrant Pedigree Excavation",
        subtitle: "4 Dedicated AIs excavating every grandparent branch to its root",
        agents: [
          {
            id: "3A",
            label: "Maternal Grandmother Line AI",
            focus: "Mother's Mother → Founding Ancestors",
            promptFn: (cat, ctx) => `Think step-by-step as Specialist Agent 3A (Maternal Grandmother Quadrant Excavator) for "${cat}". Using prior findings:\n${ctx}\nIdentify "${cat}"'s MATERNAL GRANDMOTHER (mother's mother—e.g. for Nightheart, Squirrelflight's mother is Sandstorm) and trace HER entire upstream ancestry (e.g. Sandstorm's parents Redtail & Brindleface, grandparents Swiftbreeze & Adderfang / Robinwing & Fuzzypelt, back to ancient SkyClan Birdflight & Cloudstar, etc.). Do NOT stop at ThunderClan if an upstream ancestor came from another Clan or group!`
          },
          {
            id: "3B",
            label: "Maternal Grandfather Line AI",
            focus: "Mother's Father → Founding Ancestors",
            promptFn: (cat, ctx) => `Think step-by-step as Specialist Agent 3B (Maternal Grandfather Quadrant Excavator) for "${cat}". Using prior findings:\n${ctx}\nIdentify "${cat}"'s MATERNAL GRANDFATHER (mother's father—e.g. for Nightheart, Squirrelflight's father is Firestar) and trace HIS entire upstream ancestry (e.g. Firestar's parents Jake & Nutmeg -> 100% Kittypet; or if another cat, trace every parent/grandparent back to root Clans or outsider groups).`
          },
          {
            id: "3C",
            label: "Paternal Grandmother Line AI",
            focus: "Father's Mother → Founding Ancestors",
            promptFn: (cat, ctx) => `Think step-by-step as Specialist Agent 3C (Paternal Grandmother Quadrant Excavator) for "${cat}". Using prior findings:\n${ctx}\nIdentify "${cat}"'s PATERNAL GRANDMOTHER (father's mother—e.g. for Nightheart, Bramblestar's mother is Goldenflower) and trace HER entire upstream ancestry (e.g. Goldenflower's parents Speckletail & Smallear, Harepounce, Stagleap, etc.) back to root Clans or outsider groups.`
          },
          {
            id: "3D",
            label: "Paternal Grandfather Line AI",
            focus: "Father's Father → Founding Ancestors",
            promptFn: (cat, ctx) => `Think step-by-step as Specialist Agent 3D (Paternal Grandfather Quadrant Excavator) for "${cat}". Using prior findings:\n${ctx}\nIdentify "${cat}"'s PATERNAL GRANDFATHER (father's father—e.g. for Nightheart, Bramblestar's father is Tigerstar) and trace HIS entire upstream ancestry (e.g. Tigerstar's parents Pinestar & Leopardfoot -> Oakstar, Sweetbriar, Adderfang, Swiftbreeze, Flashnose, Daisytoe -> ancient SkyClan Birdflight & Cloudstar, etc.).`
          }
        ]
      },
      {
        id: 4,
        name: "Pillar IV: Ancient Clan & Outsider Hunter",
        subtitle: "3 Specialist AIs catching hidden SkyClan, Kittypet & Tribe roots",
        agents: [
          {
            id: "4A",
            label: "Ancient SkyClan & Founders AI",
            focus: "Birdflight/Cloudstar, Dawn of the Clans & Redtail/Spottedleaf Line",
            promptFn: (cat, ctx) => `Think step-by-step as Specialist Agent 4A (Ancient SkyClan & Founding Bloodlines Auditor) for "${cat}". Carefully audit every ancestor discovered so far:\n${ctx}\nCheck specifically whether "${cat}" descends from Ancient SkyClan (especially through Birdflight & Cloudstar's kits Spottedpelt and Gorseclaw -> Swiftbreeze & Adderfang -> Redtail, Spottedleaf, Willowpelt -> Sandstorm, Squirrelflight, Leafpool, Nightheart, Tigerstar's kin, etc.) or Dawn of the Clans founders (Windstar, Thunderstar, Riverstar, Shadowstar, Skystar). Calculate exact generation depth and fraction of SkyClan or ancient blood if present!`
          },
          {
            id: "4B",
            label: "Kittypet, Rogue & BloodClan AI",
            focus: "Jake, Nutmeg, Quince, Princess, Sasha, Scourge, Barley & Loners",
            promptFn: (cat, ctx) => `Think step-by-step as Specialist Agent 4B (Kittypet, Rogue & Loner Bloodline Hunter) for "${cat}". Audit all branches:\n${ctx}\nVerify every Kittypet (Jake, Nutmeg, Quince, Princess, Sasha, Crystal, Ferrin, etc.) or Rogue/Loner/BloodClan ancestor (Scourge, Barley, Violet, Hal, Dodge, Darktail's line, Bess, etc.) in "${cat}"'s family tree and their exact generation depth.`
          },
          {
            id: "4C",
            label: "Tribe & The Sisters Hunter AI",
            focus: "Tribe of Rushing Water (Brook/Stormfur) & The Sisters (Tree/Moonlight)",
            promptFn: (cat, ctx) => `Think step-by-step as Specialist Agent 4C (Tribe of Rushing Water & The Sisters Hunter) for "${cat}". Audit all branches:\n${ctx}\nCheck if "${cat}" has any bloodline connection to the Tribe of Rushing Water (e.g. Brook Where Small Fish Swim, Stormfur's descendants, Crag, Swoop) or The Sisters (e.g. Tree, Moonlight, Sunrise, Rootspring, Needleclaw).`
          }
        ]
      },
      {
        id: 5,
        name: "Pillar V: Retcons & Pedigree Collapse Audit",
        subtitle: "3 Forensic AIs resolving book errors & shared ancestor overlaps",
        agents: [
          {
            id: "5A",
            label: "Retcons & Book Errors AI",
            focus: "Patchpelt/Willowpelt, Redtail's Parents & Textual Contradictions",
            promptFn: (cat, ctx) => `Think step-by-step as Specialist Agent 5A (Textual Inconsistency & Retcon Hunter) for "${cat}". Review:\n${ctx}\nIdentify any known Erin Hunter retcons or book errors affecting "${cat}"'s lineage (such as Patchpelt/Willowpelt being retconned out as Graystripe's parents, Redtail's parents Adderfang & Swiftbreeze, Mistystar/Stonefur errors, etc.).`
          },
          {
            id: "5B",
            label: "Pedigree Collapse & Kin Overlap AI",
            focus: "Shared Ancestors on Maternal & Paternal Sides",
            promptFn: (cat, ctx) => `Think step-by-step as Specialist Agent 5B (Pedigree Collapse & Shared Ancestor Auditor) for "${cat}". Review:\n${ctx}\nCheck whether "${cat}"'s mother and father share any common ancestors (pedigree collapse / kin marriage—for example, Nightheart's parents Bramblestar and Squirrelflight both descend from Swiftbreeze & Adderfang / ancient SkyClan Birdflight & Cloudstar; or Ferncloud & Dustpelt; or Lionblaze & Cinderheart). List every shared ancestor and how their bloodline fractions combine across multiple paths!`
          },
          {
            id: "5C",
            label: "Official Tree vs. Guide Judge AI",
            focus: "WarriorCats.com Tree vs. Ultimate Guide 2023 Consensus",
            promptFn: (cat, ctx) => `Think step-by-step as Specialist Agent 5C (Official Canon Consensus Judge) for "${cat}". Review:\n${ctx}\nReconcile the WarriorCats.com Official Family Tree and The Ultimate Guide (2023) with author confirmations, separating hard canon from fan theory, and assign an overall forensic confidence score (0–100).`
          }
        ]
      },
      {
        id: 6,
        name: "Pillar VI: Exact Mendelian Binary Math",
        subtitle: "3 Mathematical AIs computing terminal leaf fractions to 100.00%",
        agents: [
          {
            id: "6A",
            label: "Terminal Leaf Enumerator AI",
            focus: "Every Ancestral Branch Weighted by 1/2^n",
            promptFn: (cat, ctx) => `Think step-by-step as Specialist Agent 6A (Binary Pedigree Tree Enumerator) for "${cat}". Using the complete verified pedigree:\n${ctx}\nTrace EVERY branch from "${cat}" down to its earliest known root ancestor or group (Parent = 1/2, Grandparent = 1/4, Great-Grandparent = 1/8, Gen 4 = 1/16, Gen 5 = 1/32, Gen 6 = 1/64, Gen 7 = 1/128, Gen 8 = 1/256, etc.). List every single terminal leaf branch with its exact fraction and Clan/group (e.g., ThunderClan, RiverClan, WindClan, ShadowClan, SkyClan, Kittypet, Rogue / Loner, Tribe of Rushing Water, The Sisters, Ancient / Other).`
          },
          {
            id: "6B",
            label: "Cross-Branch Aggregator AI",
            focus: "Summing Fractions Across All Maternal & Paternal Paths",
            promptFn: (cat, ctx) => `Think step-by-step as Specialist Agent 6B (Fractional Summation & Decimal Converter) for "${cat}". Review the enumerated branches:\n${ctx}\nSum all terminal fractions belonging to each Clan or outsider group (including small ancient fractions like 1/64 or 1/128 SkyClan if verified in Pillar IV!), convert every fraction to exact decimal percentages (to 2 decimal places), and display the full arithmetic.`
          },
          {
            id: "6C",
            label: "100.00% Integrity Auditor AI",
            focus: "Zero-Slip Verification That All Fractions Sum to 1",
            promptFn: (cat, ctx) => `Think step-by-step as Specialist Agent 6C (100.00% Mathematical Integrity Auditor) for "${cat}". Verify the arithmetic:\n${ctx}\nConfirm that all terminal leaf fractions sum to EXACTLY 1 (100.00%) with zero double-counting and zero omitted branches. State the final verified table of percentages.`
          }
        ]
      },
      {
        id: 7,
        name: "Pillar VII: Chief Archivist Dossier Synthesis",
        subtitle: "2 Master Engines compiling the complete graph & visual dossier",
        agents: [
          {
            id: "7A",
            label: "Complete Kinship Graph AI",
            focus: "Deduplicating Every Relative & Relationship Path",
            promptFn: (cat, ctx) => `Think step-by-step as Specialist Agent 7A (Complete Kinship Graph Builder) for "${cat}". Consolidate every single relative mentioned across Pillars I–VI:\n${ctx}\nProduce a clean, deduplicated master roster of ALL biological and adoptive relatives (Parents, Adoptive Parents, Full Siblings, Half-Siblings, Mates, Kits, Grandparents, Great-Grandparents, and Root Ancestors) with each cat's exact relationship label, category, and primary Clan/group.`
          },
          {
            id: "7B",
            label: "Master Dossier Synthesizer AI",
            focus: "Compiling Final Interactive Report & Branch Ledger",
            isSynthesis: true
          }
        ]
      }
    ];

    // ============================================================================
    // 4. APPLICATION STATE & DOM REFERENCES
    // ============================================================================
    let abortController = null;
    let timerInterval = null;
    let startTime = 0;
    let currentAllRelatives = [];
    let currentActiveFilter = "ALL";
    let lastRenderedReportData = null;

    const searchForm = document.getElementById("searchForm");
    const catNameInput = document.getElementById("catNameInput");
    const analyzeBtn = document.getElementById("analyzeBtn");
    const cancelBtn = document.getElementById("cancelBtn");
    const statusBanner = document.getElementById("statusBanner");
    const statusMessage = document.getElementById("statusMessage");
    const pipelineSection = document.getElementById("pipelineSection");
    const pipelineTargetName = document.getElementById("pipelineTargetName");
    const pipelineSubtitle = document.getElementById("pipelineSubtitle");
    const pipelinePulseDot = document.getElementById("pipelinePulseDot");
    const elapsedTimer = document.getElementById("elapsedTimer");
    const pillarCounter = document.getElementById("pillarCounter");
    const agentCounter = document.getElementById("agentCounter");
    const overallProgressBar = document.getElementById("overallProgressBar");
    const pillarsGrid = document.getElementById("pillarsGrid");
    const resultsSection = document.getElementById("resultsSection");
    const toggleAuditDrawerBtn = document.getElementById("toggleAuditDrawerBtn");
    const fullAuditDrawer = document.getElementById("fullAuditDrawer");
    const auditDrawerChevron = document.getElementById("auditDrawerChevron");
    const relativeSearchInput = document.getElementById("relativeSearchInput");
    const copyDossierBtn = document.getElementById("copyDossierBtn");
    const toastBanner = document.getElementById("toastBanner");
    const toastText = document.getElementById("toastText");

    function showToast(message) {
      toastText.textContent = message;
      toastBanner.classList.remove("hidden");
      toastBanner.classList.add("flex");
      setTimeout(() => {
        toastBanner.classList.add("hidden");
        toastBanner.classList.remove("flex");
      }, 2800);
    }

    // Copy Dossier Summary Button (Uses document.execCommand('copy') safely)
    copyDossierBtn.addEventListener("click", () => {
      if (!lastRenderedReportData) return;
      const d = lastRenderedReportData;
      const lines = [
        `STARCLAN LINEAGE ARCHIVE — FORENSIC REPORT: ${d.catName.toUpperCase()}`,
        `Canon Status: ${d.canonStatus} (${d.confidenceScore}% Certainty) | Allegiance: ${d.primaryAllegiance}`,
        ``,
        `HERITAGE BREAKDOWN (100.00%):`,
        ...(d.heritagePercentages || []).map(h => `• ${h.group}: ${h.percentage}% (${h.fraction}) — ${h.explanation}`),
        ``,
        `SUMMARY:`,
        d.summary
      ];
      const tempArea = document.createElement("textarea");
      tempArea.value = lines.join("\n");
      document.body.appendChild(tempArea);
      tempArea.select();
      try {
        document.execCommand("copy");
        showToast(`Copied ${d.catName}'s forensic lineage report!`);
      } catch (e) {
        showToast("Unable to copy report automatically.");
      }
      document.body.removeChild(tempArea);
    });

    // Live Search Input inside Related Cats Directory
    relativeSearchInput.addEventListener("input", () => {
      renderRelativesGrid(currentAllRelatives, currentActiveFilter, relativeSearchInput.value.trim());
    });

    // Preset Chips
    document.querySelectorAll(".preset-chip").forEach(btn => {
      btn.addEventListener("click", () => {
        const name = btn.getAttribute("data-cat");
        catNameInput.value = name;
        startDeepAnalysis(name);
      });
    });

    // Search Form Submit
    searchForm.addEventListener("submit", (e) => {
      e.preventDefault();
      const rawName = catNameInput.value.trim();
      if (!rawName) return;
      startDeepAnalysis(rawName);
    });

    // Cancel Button
    cancelBtn.addEventListener("click", () => {
      if (abortController) {
        abortController.abort();
        abortController = null;
      }
      stopTimer();
      setRunningUI(false);
      showStatus("Deep investigation aborted by user.", "warning");
    });

    // Full Audit Vault Drawer Toggle
    toggleAuditDrawerBtn.addEventListener("click", () => {
      const isHidden = fullAuditDrawer.classList.contains("hidden");
      fullAuditDrawer.classList.toggle("hidden");
      auditDrawerChevron.style.transform = isHidden ? "rotate(180deg)" : "rotate(0deg)";
    });

    // Relative Directory Filter Buttons
    document.querySelectorAll(".rel-filter-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".rel-filter-btn").forEach(b => {
          b.className = "rel-filter-btn px-3 py-1.5 rounded-lg bg-slate-800/80 text-slate-300 border border-slate-700/70 hover:bg-slate-700 cursor-pointer";
        });
        btn.className = "rel-filter-btn px-3 py-1.5 rounded-lg bg-amber-500/20 text-amber-200 border border-amber-500/40 font-semibold cursor-pointer";
        currentActiveFilter = btn.getAttribute("data-filter");
        renderRelativesGrid(currentAllRelatives, currentActiveFilter, relativeSearchInput.value.trim());
      });
    });

    function showStatus(msg, type = "error") {
      statusBanner.classList.remove("hidden", "bg-rose-500/10", "border-rose-500/30", "text-rose-200", "bg-amber-500/10", "border-amber-500/30", "text-amber-200");
      if (type === "warning") {
        statusBanner.classList.add("bg-amber-500/10", "border-amber-500/30", "text-amber-200");
      } else {
        statusBanner.classList.add("bg-rose-500/10", "border-rose-500/30", "text-rose-200");
      }
      statusMessage.textContent = msg;
    }

    function hideStatus() {
      statusBanner.classList.add("hidden");
    }

    function startTimer() {
      startTime = Date.now();
      elapsedTimer.textContent = "00:00";
      clearInterval(timerInterval);
      timerInterval = setInterval(() => {
        const diff = Math.floor((Date.now() - startTime) / 1000);
        const mins = String(Math.floor(diff / 60)).padStart(2, "0");
        const secs = String(diff % 60).padStart(2, "0");
        elapsedTimer.textContent = `${mins}:${secs}`;
      }, 500);
    }

    function stopTimer() {
      clearInterval(timerInterval);
    }

    function setRunningUI(isRunning) {
      analyzeBtn.disabled = isRunning;
      catNameInput.disabled = isRunning;
      if (isRunning) {
        cancelBtn.classList.remove("hidden");
        pipelinePulseDot.classList.remove("hidden");
      } else {
        cancelBtn.classList.add("hidden");
        pipelinePulseDot.classList.add("hidden");
      }
    }

    // ============================================================================
    // 5. RENDERING & UPDATING THE 7-PILLAR / 22-AGENT MATRIX
    // ============================================================================
    function renderInitialPillarMatrix() {
      pillarsGrid.innerHTML = RESEARCH_PILLARS.map(pillar => {
        const spanClass = pillar.id === 7 ? "md:col-span-2 xl:col-span-3" : "";
        const subAgentsGridClass = pillar.id === 7 ? "grid grid-cols-1 md:grid-cols-2 gap-2.5" : "space-y-2";

        const subAgentsHtml = pillar.agents.map(ag => `
          <div id="agent-row-${ag.id}" class="p-2.5 rounded-lg bg-obsidian-950/90 border border-slate-800/80 transition-all duration-300">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span id="agent-dot-${ag.id}" class="w-2 h-2 rounded-full bg-slate-600 shrink-0"></span>
                <span class="text-xs font-semibold text-slate-200 truncate">${ag.label}</span>
              </div>
              <span id="agent-state-${ag.id}" class="text-[10px] font-mono uppercase text-slate-500 shrink-0">Queued</span>
            </div>
            <div id="agent-snippet-${ag.id}" class="text-[11px] text-slate-500 mt-1 truncate">
              ${ag.focus}
            </div>
          </div>
        `).join("");

        return `
          <div id="pillar-card-${pillar.id}" class="${spanClass} p-4 sm:p-5 rounded-2xl bg-obsidian-900/90 border border-slate-800/90 flex flex-col justify-between transition-all duration-300">
            <div>
              <div class="flex items-center justify-between gap-2 mb-1">
                <span id="pillar-badge-${pillar.id}" class="text-[10px] font-mono font-bold uppercase tracking-wider px-2 py-0.5 rounded bg-slate-800 text-slate-400">
                  Standby
                </span>
                <span class="text-[11px] font-mono text-slate-500">${pillar.agents.length} AI${pillar.agents.length > 1 ? "s" : ""}</span>
              </div>
              <h3 class="font-display text-sm sm:text-base font-bold text-slate-100 mt-1">${pillar.name}</h3>
              <p class="text-xs text-slate-400 mt-0.5 mb-3">${pillar.subtitle}</p>
            </div>
            <div class="${subAgentsGridClass}">
              ${subAgentsHtml}
            </div>
          </div>
        `;
      }).join("");
    }

    function setPillarStatus(pillarId, state) {
      const card = document.getElementById(`pillar-card-${pillarId}`);
      const badge = document.getElementById(`pillar-badge-${pillarId}`);
      if (!card || !badge) return;

      card.classList.remove("pillar-active", "border-emerald-500/40", "border-slate-800/90");
      if (state === "running") {
        card.classList.add("pillar-active");
        badge.className = "text-[10px] font-mono font-bold uppercase tracking-wider px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 border border-amber-500/40";
        badge.textContent = "Active Sweep";
      } else if (state === "done") {
        card.classList.add("border-emerald-500/40");
        badge.className = "text-[10px] font-mono font-bold uppercase tracking-wider px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-300 border border-emerald-500/35";
        badge.textContent = "✓ Verified";
      }
    }

    function setSubAgentStatus(agentId, state, snippetText) {
      const row = document.getElementById(`agent-row-${agentId}`);
      const dot = document.getElementById(`agent-dot-${agentId}`);
      const stateLabel = document.getElementById(`agent-state-${agentId}`);
      const snippet = document.getElementById(`agent-snippet-${agentId}`);
      if (!row) return;

      if (state === "running") {
        row.className = "p-2.5 rounded-lg bg-amber-500/10 border border-amber-500/40 transition-all duration-300";
        dot.className = "w-2 h-2 rounded-full bg-amber-400 animate-ping shrink-0";
        stateLabel.className = "text-[10px] font-mono uppercase text-amber-300 font-semibold shrink-0";
        stateLabel.textContent = "Scanning...";
        if (snippetText) {
          snippet.className = "text-[11px] text-amber-200/80 mt-1 truncate";
          snippet.textContent = snippetText;
        }
      } else if (state === "done") {
        row.className = "p-2.5 rounded-lg bg-obsidian-950/95 border border-emerald-500/30 transition-all duration-300";
        dot.className = "w-2 h-2 rounded-full bg-emerald-400 shrink-0";
        stateLabel.className = "text-[10px] font-mono uppercase text-emerald-400 font-semibold shrink-0";
        stateLabel.textContent = "Done";
        if (snippetText) {
          snippet.className = "text-[11px] text-slate-300 mt-1 truncate";
          snippet.textContent = snippetText;
        }
      }
    }

    // ============================================================================
    // 6. GEMINI API ENGINE WITH EXPONENTIAL BACKOFF & GROUNDING EXTRACTION
    // ============================================================================
    function sleepWithAbort(ms, signal) {
      return new Promise((resolve, reject) => {
        if (signal?.aborted) {
          reject(new DOMException("Aborted", "AbortError"));
          return;
        }
        const timer = setTimeout(() => {
          signal?.removeEventListener("abort", onAbort);
          resolve();
        }, ms);
        function onAbort() {
          clearTimeout(timer);
          reject(new DOMException("Aborted", "AbortError"));
        }
        signal?.addEventListener("abort", onAbort, { once: true });
      });
    }

    /**
     * Calls Gemini generateContent with exponential backoff, abort support,
     * and deep canon-verification system instructions.
     */
    async function callGeminiWithRetry(payload, signal, maxRetries = 5) {
      const enrichedPayload = {
        ...payload,
        systemInstruction: payload.systemInstruction || {
          parts: [{
            text: "You are an exhaustive, methodical forensic genealogist for the Erin Hunter Warrior Cats series. Take your time to analyze every detail carefully. Verify all claims against main arcs, Super Editions, novellas, graphic novels, field guides, Erin Hunter author statements (Vicky Holmes, Kate Cary, Cherith Baldry), Su Susann's Missing Kits, and the official WarriorCats.com family tree. Never invent or guess unconfirmed kin; clearly separate confirmed canon from book errors, retcons, and unknown ancestry."
          }]
        }
      };

      let attempt = 0;
      while (true) {
        if (signal?.aborted) {
          throw new DOMException("Aborted", "AbortError");
        }

        try {
          const response = await fetch(API_URL, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(enrichedPayload),
            signal
          });

          if (!response.ok) {
            const errBody = await response.text().catch(() => "");
            // Retry on rate limit (429) or transient server errors (5xx)
            if ((response.status === 429 || response.status >= 500) && attempt < maxRetries) {
              attempt++;
              const backoffMs = Math.min(20000, 1500 * Math.pow(2, attempt - 1) + Math.floor(Math.random() * 500));
              await sleepWithAbort(backoffMs, signal);
              continue;
            }
            throw new Error(`API HTTP ${response.status}${errBody ? `: ${errBody.slice(0, 140)}` : ""}`);
          }

          const result = await response.json();
          const candidate = result?.candidates?.[0];
          const textParts = candidate?.content?.parts?.filter(p => typeof p.text === "string");

          if (!textParts || textParts.length === 0) {
            if (attempt < maxRetries) {
              attempt++;
              const backoffMs = 1500 * Math.pow(2, attempt - 1);
              await sleepWithAbort(backoffMs, signal);
              continue;
            }
            throw new Error("Empty model response after multiple verification attempts.");
          }

          return result;
        } catch (err) {
          if (err.name === "AbortError") throw err;
          if (attempt < maxRetries) {
            attempt++;
            const backoffMs = Math.min(20000, 1500 * Math.pow(2, attempt - 1) + Math.floor(Math.random() * 500));
            await sleepWithAbort(backoffMs, signal);
            continue;
          }
          throw err;
        }
      }
    }

    /**
     * Extracts full multi-part text and all Google Search grounding citations.
     */
    function extractGeminiOutput(result) {
      const candidate = result?.candidates?.[0];
      const parts = candidate?.content?.parts || [];
      const text = parts
        .map(p => (typeof p.text === "string" ? p.text : ""))
        .join("\n")
        .trim();

      const sources = [];
      const seenUris = new Set();
      const groundingMetadata = candidate?.groundingMetadata;

      if (groundingMetadata?.groundingAttributions) {
        for (const attr of groundingMetadata.groundingAttributions) {
          const uri = attr?.web?.uri;
          const title = attr?.web?.title || uri;
          if (uri && !seenUris.has(uri)) {
            seenUris.add(uri);
            sources.push({ uri, title });
          }
        }
      }

      if (groundingMetadata?.groundingChunks) {
        for (const chunk of groundingMetadata.groundingChunks) {
          const uri = chunk?.web?.uri;
          const title = chunk?.web?.title || uri;
          if (uri && !seenUris.has(uri)) {
            seenUris.add(uri);
            sources.push({ uri, title });
          }
        }
      }

      return { text, sources };
    }

    // ============================================================================
    // 7. ORCHESTRATOR: RUNS ALL 7 PILLARS & 22 SPECIALIST AI SUB-AGENTS
    // ============================================================================
    async function startDeepAnalysis(catName) {
      if (abortController) abortController.abort();
      abortController = new AbortController();
      const signal = abortController.signal;

      const totalPillars = RESEARCH_PILLARS.length;
      const totalAgents = RESEARCH_PILLARS.reduce((acc, p) => acc + p.agents.length, 0);
      let completedAgents = 0;

      hideStatus();
      resultsSection.classList.add("hidden");
      fullAuditDrawer.classList.add("hidden");
      pipelineSection.classList.remove("hidden");
      pipelineTargetName.textContent = catName;
      pipelineSubtitle.textContent = `Running ${totalAgents} specialist AI sub-agents across ${totalPillars} forensic pillars...`;
      pillarCounter.textContent = `0 / ${totalPillars}`;
      agentCounter.textContent = `0 / ${totalAgents}`;
      overallProgressBar.style.width = "3%";

      renderInitialPillarMatrix();
      setRunningUI(true);
      startTimer();

      const allAgentLogs = [];
      const collectedSourcesMap = new Map();

      const addSources = (srcList) => {
        srcList.forEach(s => {
          if (s.uri && !collectedSourcesMap.has(s.uri)) {
            collectedSourcesMap.set(s.uri, s.title);
          }
        });
      };

      const markAgentDone = (pillar, agent, outputText) => {
        completedAgents++;
        agentCounter.textContent = `${completedAgents} / ${totalAgents}`;
        const pct = Math.min(97, Math.round((completedAgents / totalAgents) * 100));
        overallProgressBar.style.width = `${pct}%`;
        const cleanSnippet = outputText.replace(/[#*`]/g, "").replace(/\s+/g, " ").trim().slice(0, 95) + "...";
        setSubAgentStatus(agent.id, "done", cleanSnippet);
        allAgentLogs.push({
          pillarName: pillar.name,
          agentId: agent.id,
          agentLabel: agent.label,
          focus: agent.focus,
          output: outputText
        });
      };

      // Helper to run all sub-agents in a Pillar concurrently (with gentle stagger)
      const runPillarAgents = async (pillar, contextString) => {
        setPillarStatus(pillar.id, "running");
        const promises = pillar.agents.map(async (agent, idx) => {
          if (idx > 0) {
            await sleepWithAbort(idx * 250, signal);
          }
          setSubAgentStatus(agent.id, "running", `Auditing ${agent.focus}...`);
          const promptText = agent.promptFn(catName, contextString);
          const res = await callGeminiWithRetry({
            contents: [{ parts: [{ text: promptText }] }],
            tools: [{ google_search: {} }]
          }, signal);
          const out = extractGeminiOutput(res);
          addSources(out.sources);
          markAgentDone(pillar, agent, out.text);
          return `[${agent.id} — ${agent.label}]:\n${out.text}`;
        });

        const results = await Promise.all(promises);
        setPillarStatus(pillar.id, "done");
        pillarCounter.textContent = `${pillar.id} / ${totalPillars}`;
        return results.join("\n\n");
      };

      try {
        // PILLAR I: 4 Parallel Sub-Agents (Main Arcs, Super Editions/Novellas, Mangas/Guides, Author/Website Canon)
        const pillar1Digest = await runPillarAgents(RESEARCH_PILLARS[0], "");

        // PILLAR II: 3 Parallel Sub-Agents (Biological Mother, Biological Father, Siblings/Mates/Kits)
        const pillar2Digest = await runPillarAgents(RESEARCH_PILLARS[1], pillar1Digest);

        // PILLAR III: 4 Parallel Sub-Agents (MGM Line, MGF Line, PGM Line, PGF Line)
        const pillar3Digest = await runPillarAgents(RESEARCH_PILLARS[2], `${pillar1Digest}\n\n${pillar2Digest}`);

        // PILLAR IV: 3 Parallel Sub-Agents (Ancient SkyClan/Founders, Kittypets/Rogues, Tribe/Sisters)
        const pillar4Digest = await runPillarAgents(
          RESEARCH_PILLARS[3],
          `${pillar1Digest}\n\n${pillar2Digest}\n\n${pillar3Digest}`
        );

        // PILLAR V: 3 Parallel Sub-Agents (Retcons/Book Errors, Pedigree Collapse/Shared Ancestors, Official Tree vs Guide)
        const pillar5Digest = await runPillarAgents(
          RESEARCH_PILLARS[4],
          `${pillar2Digest}\n\n${pillar3Digest}\n\n${pillar4Digest}`
        );

        // PILLAR VI: 3 Parallel Sub-Agents (Terminal Leaf Enumerator, Cross-Branch Aggregator, 100.00% Integrity Auditor)
        const pillar6Digest = await runPillarAgents(
          RESEARCH_PILLARS[5],
          `${pillar2Digest}\n\n${pillar3Digest}\n\n${pillar4Digest}\n\n${pillar5Digest}`
        );

        // PILLAR VII: Agent 7A (Complete Kinship Graph Builder) -> Agent 7B (Master Dossier Synthesizer)
        const pillar7 = RESEARCH_PILLARS[6];
        const kinGraphAgent = pillar7.agents[0];
        const synthAgent = pillar7.agents[1];

        setPillarStatus(7, "running");
        setSubAgentStatus(kinGraphAgent.id, "running", "Deduplicating every relative & relationship path...");
        const kinRes = await callGeminiWithRetry({
          contents: [{ parts: [{ text: kinGraphAgent.promptFn(catName, `${pillar1Digest}\n\n${pillar2Digest}\n\n${pillar3Digest}\n\n${pillar4Digest}\n\n${pillar5Digest}`) }] }],
          tools: [{ google_search: {} }]
        }, signal);
        const kinOut = extractGeminiOutput(kinRes);
        addSources(kinOut.sources);
        markAgentDone(pillar7, kinGraphAgent, kinOut.text);

        setSubAgentStatus(synthAgent.id, "running", "Compiling 21 specialist intelligence reports into interactive forensic dossier...");

        const synthesisPrompt = `You are the Chief Archivist Synthesis Engine (Agent 7B) for the StarClan Lineage Archive.
Consolidate all 21 specialist sub-agent intelligence reports below for "${catName}" into a definitive, zero-slip JSON forensic dossier.

=== PILLAR I (Canon & Media Appearances) ===
${pillar1Digest}

=== PILLAR II (Immediate Kin & True Biological Parentage) ===
${pillar2Digest}

=== PILLAR III (4-Quadrant Deep Pedigree Excavation) ===
${pillar3Digest}

=== PILLAR IV (Ancient SkyClan, Kittypets, Rogues, Tribe & Sisters) ===
${pillar4Digest}

=== PILLAR V (Retcons, Pedigree Collapse & Official Canon Consensus) ===
${pillar5Digest}

=== PILLAR VI (Mendelian Binary Fractions & 100.00% Integrity Math) ===
${pillar6Digest}

=== AGENT 7A (Complete Deduplicated Kinship Roster) ===
${kinOut.text}

Strict Compilation Rules:
1. "heritagePercentages": Must sum to EXACTLY 100 (or be empty [] ONLY if existsInCanon is false). Include EVERY verified group fraction—even small ancient fractions like SkyClan (e.g. 1.56% / 1/64 or 3.13% / 1/32 via Birdflight & Cloudstar -> Redtail/Spottedleaf -> Sandstorm -> Nightheart) or Kittypet (via Jake -> Firestar). Sort from highest percentage to lowest. Use clean group names: "ThunderClan", "RiverClan", "WindClan", "ShadowClan", "SkyClan", "Kittypet", "Rogue / Loner", "Tribe of Rushing Water", "The Sisters", or "Ancient / Other".
2. "ancestralBranches": Provide EVERY terminal branch traced in Pillar VI (e.g., path: "Nightheart → Squirrelflight → Sandstorm → Redtail → Swiftbreeze/Adderfang → Birdflight/Cloudstar", rootAncestor: "Birdflight & Cloudstar", group: "SkyClan", fraction: "1/64", percentage: 1.56, generationDepth: 6, notes: "Ancient SkyClan ancestry via Sandstorm & Redtail").
3. "pedigreeCollapseDetected" & "pedigreeCollapseSummary": Set to true and explain clearly if the cat's parents share common ancestors (e.g., Bramblestar & Squirrelflight sharing Swiftbreeze/Adderfang/Birdflight/Cloudstar).
4. "allRelatedCats": Include EVERY verified biological and adoptive relative from Agent 7A (Mother, Father, Adoptive Parents, Full Siblings, Half-Siblings, Mates, Kits, Grandparents, Great-Grandparents, and Root Ancestors).
5. For unknown parents/grandparents in the "pedigree" object, set name to "Unknown" and group to "Unknown".`;

        const responseSchema = {
          type: "OBJECT",
          properties: {
            catName: { type: "STRING" },
            existsInCanon: { type: "BOOLEAN" },
            canonStatus: { type: "STRING" },
            confidenceScore: { type: "NUMBER" },
            primaryAllegiance: { type: "STRING" },
            notableRanks: { type: "STRING" },
            eraAndAppearances: { type: "STRING" },
            mediaBreakdown: {
              type: "OBJECT",
              properties: {
                mainArcs: { type: "STRING" },
                superEditionsAndNovellas: { type: "STRING" },
                mangasGuidesAndAuthor: { type: "STRING" }
              },
              required: ["mainArcs", "superEditionsAndNovellas", "mangasGuidesAndAuthor"]
            },
            summary: { type: "STRING" },
            pedigreeCollapseDetected: { type: "BOOLEAN" },
            pedigreeCollapseSummary: { type: "STRING" },
            heritagePercentages: {
              type: "ARRAY",
              items: {
                type: "OBJECT",
                properties: {
                  group: { type: "STRING" },
                  percentage: { type: "NUMBER" },
                  fraction: { type: "STRING" },
                  explanation: { type: "STRING" },
                  keyAncestors: {
                    type: "ARRAY",
                    items: { type: "STRING" }
                  }
                },
                required: ["group", "percentage", "fraction", "explanation", "keyAncestors"]
              }
            },
            ancestralBranches: {
              type: "ARRAY",
              items: {
                type: "OBJECT",
                properties: {
                  path: { type: "STRING" },
                  rootAncestor: { type: "STRING" },
                  group: { type: "STRING" },
                  fraction: { type: "STRING" },
                  percentage: { type: "NUMBER" },
                  generationDepth: { type: "NUMBER" },
                  notes: { type: "STRING" }
                },
                required: ["path", "rootAncestor", "group", "fraction", "percentage", "generationDepth", "notes"]
              }
            },
            pedigree: {
              type: "OBJECT",
              properties: {
                mother: {
                  type: "OBJECT",
                  properties: { name: { type: "STRING" }, group: { type: "STRING" } },
                  required: ["name", "group"]
                },
                father: {
                  type: "OBJECT",
                  properties: { name: { type: "STRING" }, group: { type: "STRING" } },
                  required: ["name", "group"]
                },
                maternalGrandmother: {
                  type: "OBJECT",
                  properties: { name: { type: "STRING" }, group: { type: "STRING" } },
                  required: ["name", "group"]
                },
                maternalGrandfather: {
                  type: "OBJECT",
                  properties: { name: { type: "STRING" }, group: { type: "STRING" } },
                  required: ["name", "group"]
                },
                paternalGrandmother: {
                  type: "OBJECT",
                  properties: { name: { type: "STRING" }, group: { type: "STRING" } },
                  required: ["name", "group"]
                },
                paternalGrandfather: {
                  type: "OBJECT",
                  properties: { name: { type: "STRING" }, group: { type: "STRING" } },
                  required: ["name", "group"]
                },
                adoptiveParents: {
                  type: "ARRAY",
                  items: { type: "STRING" }
                },
                notableRootAncestors: {
                  type: "ARRAY",
                  items: {
                    type: "OBJECT",
                    properties: {
                      name: { type: "STRING" },
                      group: { type: "STRING" },
                      relation: { type: "STRING" }
                    },
                    required: ["name", "group", "relation"]
                  }
                }
              },
              required: [
                "mother", "father",
                "maternalGrandmother", "maternalGrandfather",
                "paternalGrandmother", "paternalGrandfather",
                "adoptiveParents", "notableRootAncestors"
              ]
            },
            allRelatedCats: {
              type: "ARRAY",
              items: {
                type: "OBJECT",
                properties: {
                  name: { type: "STRING" },
                  relation: { type: "STRING" },
                  category: { type: "STRING" },
                  group: { type: "STRING" }
                },
                required: ["name", "relation", "category", "group"]
              }
            },
            authorAndRetconNotes: {
              type: "ARRAY",
              items: { type: "STRING" }
            },
            closestCanonMatches: {
              type: "ARRAY",
              items: { type: "STRING" }
            }
          },
          required: [
            "catName", "existsInCanon", "canonStatus", "confidenceScore",
            "primaryAllegiance", "notableRanks", "eraAndAppearances", "mediaBreakdown",
            "summary", "pedigreeCollapseDetected", "pedigreeCollapseSummary",
            "heritagePercentages", "ancestralBranches", "pedigree", "allRelatedCats",
            "authorAndRetconNotes", "closestCanonMatches"
          ]
        };

        const res7 = await callGeminiWithRetry({
          contents: [{ parts: [{ text: synthesisPrompt }] }],
          generationConfig: {
            responseMimeType: "application/json",
            responseSchema: responseSchema
          }
        }, signal);

        const out7 = extractGeminiOutput(res7);
        const cleanedJson = out7.text.replace(/^```(?:json)?\s*/i, "").replace(/\s*```$/i, "").trim();
        const finalData = JSON.parse(cleanedJson);

        markAgentDone(pillar7, synthAgent, `Compiled dossier with ${finalData.ancestralBranches?.length || 0} traced branches & ${finalData.allRelatedCats?.length || 0} related cats.`);
        setPillarStatus(7, "done");
        pillarCounter.textContent = `${totalPillars} / ${totalPillars}`;
        overallProgressBar.style.width = "100%";
        pipelineSubtitle.textContent = `Investigation complete: all ${totalAgents} specialist AI agents verified ${finalData.catName}.`;

        stopTimer();
        setRunningUI(false);

        renderFinalReport(finalData, Array.from(collectedSourcesMap.entries()), allAgentLogs);

      } catch (err) {
        if (err.name === "AbortError") return;
        stopTimer();
        setRunningUI(false);
        showStatus(`Investigation interrupted: ${err.message}`, "error");
      }
    }

    // ============================================================================
    // 8. RENDER THE FORENSIC LINEAGE DOSSIER REPORT
    // ============================================================================
    function renderFinalReport(data, sourcesArray, allAgentLogs) {
      lastRenderedReportData = data;
      resultsSection.classList.remove("hidden");

      // 1. Hero Header & Clan Crest
      const primaryStyle = getGroupStyle(data.primaryAllegiance);
      document.getElementById("heroClanCrest").innerHTML = primaryStyle.svg;
      document.getElementById("heroTopStrip").style.background = `linear-gradient(90deg, ${primaryStyle.hex}, #fbbf24, #38bdf8)`;

      document.getElementById("resultCatName").textContent = data.catName || "Unknown Cat";
      document.getElementById("resultEra").textContent = data.eraAndAppearances || "Warrior Cats Universe";
      document.getElementById("resultSummary").textContent = data.summary || "";

      // Pedigree Collapse Callout
      const pedigreeCollapseBox = document.getElementById("pedigreeCollapseBox");
      const pedigreeCollapseText = document.getElementById("pedigreeCollapseText");
      if (data.pedigreeCollapseDetected && data.pedigreeCollapseSummary) {
        pedigreeCollapseBox.classList.remove("hidden");
        pedigreeCollapseText.textContent = data.pedigreeCollapseSummary;
      } else {
        pedigreeCollapseBox.classList.add("hidden");
      }

      // Confidence Ring Gauge
      const conf = Math.max(0, Math.min(100, Math.round(data.confidenceScore || 0)));
      document.getElementById("confidenceValue").textContent = `${conf}%`;
      const circumference = 2 * Math.PI * 26;
      const offset = circumference - (conf / 100) * circumference;
      const ringEl = document.getElementById("confidenceRingCircle");
      ringEl.style.strokeDashoffset = offset;
      ringEl.style.stroke = conf >= 85 ? "#10b981" : conf >= 60 ? "#f59e0b" : "#f43f5e";

      // Canon Status Badge
      const canonBadge = document.getElementById("canonBadge");
      if (data.existsInCanon) {
        canonBadge.className = "px-3 py-1 rounded-full text-xs font-mono font-bold uppercase tracking-wider border bg-emerald-500/15 border-emerald-500/40 text-emerald-300";
        canonBadge.textContent = `✓ ${data.canonStatus || "Verified Canon"}`;
      } else {
        canonBadge.className = "px-3 py-1 rounded-full text-xs font-mono font-bold uppercase tracking-wider border bg-rose-500/15 border-rose-500/40 text-rose-300";
        canonBadge.textContent = `✕ ${data.canonStatus || "Non-Canon / Not Found"}`;
      }

      document.getElementById("allegianceBadge").textContent = `Allegiance: ${data.primaryAllegiance || "Unconfirmed"}`;

      const rankBadge = document.getElementById("rankBadge");
      if (data.notableRanks && data.notableRanks.toLowerCase() !== "none" && data.notableRanks.toLowerCase() !== "unknown") {
        rankBadge.classList.remove("hidden");
        rankBadge.textContent = data.notableRanks;
      } else {
        rankBadge.classList.add("hidden");
      }

      // Media Breakdown Cards
      document.getElementById("mainArcsText").textContent = data.mediaBreakdown?.mainArcs || "No main arc appearances recorded.";
      document.getElementById("sideBooksText").textContent = data.mediaBreakdown?.superEditionsAndNovellas || "No Super Edition or Novella appearances recorded.";
      document.getElementById("guidesAndAuthorText").textContent = data.mediaBreakdown?.mangasGuidesAndAuthor || "No graphic novel or separate author notes.";

      // Closest Canon Matches
      const closestMatchesBox = document.getElementById("closestMatchesBox");
      const closestMatchesList = document.getElementById("closestMatchesList");
      if (data.closestCanonMatches && data.closestCanonMatches.length > 0 && (!data.existsInCanon || data.closestCanonMatches.length > 1)) {
        closestMatchesBox.classList.remove("hidden");
        closestMatchesList.innerHTML = data.closestCanonMatches.map(name => `
          <button type="button" onclick="triggerSearchFromTag('${name.replace(/'/g, "\\'")}')" class="px-3 py-1.5 rounded-lg bg-amber-500/20 hover:bg-amber-500/35 border border-amber-500/40 text-amber-200 text-xs font-semibold transition cursor-pointer">
            Trace "${escapeHtml(name)}" →
          </button>
        `).join("");
      } else {
        closestMatchesBox.classList.add("hidden");
      }

      // 2. Heritage Percentages, Pedigree & Related Cats
      const heritageGridContainer = document.getElementById("heritageGridContainer");
      const pedigreeCard = document.getElementById("pedigreeCard");
      const allRelativesSection = document.getElementById("allRelativesSection");

      if (!data.existsInCanon || !data.heritagePercentages || data.heritagePercentages.length === 0) {
        heritageGridContainer.classList.add("hidden");
        pedigreeCard.classList.add("hidden");
        allRelativesSection.classList.add("hidden");
      } else {
        heritageGridContainer.classList.remove("hidden");
        pedigreeCard.classList.remove("hidden");
        allRelativesSection.classList.remove("hidden");

        renderHeritageVisuals(data.heritagePercentages);
        renderAncestralBranchesLedger(data.ancestralBranches || []);
        renderPedigreeArchitecture(data.catName, data.primaryAllegiance, data.pedigree);

        currentAllRelatives = data.allRelatedCats || [];
        currentActiveFilter = "ALL";
        relativeSearchInput.value = "";
        // Reset filter buttons to ALL
        document.querySelectorAll(".rel-filter-btn").forEach((b, idx) => {
          b.className = idx === 0
            ? "rel-filter-btn px-3 py-1.5 rounded-lg bg-amber-500/20 text-amber-200 border border-amber-500/40 font-semibold cursor-pointer"
            : "rel-filter-btn px-3 py-1.5 rounded-lg bg-slate-800/80 text-slate-300 border border-slate-700/70 hover:bg-slate-700 cursor-pointer";
        });
        renderRelativesGrid(currentAllRelatives, "ALL", "");
      }

      // 3. Author Confirmations & Retcon Notes
      const authorNotesList = document.getElementById("authorNotesList");
      if (data.authorAndRetconNotes && data.authorAndRetconNotes.length > 0) {
        authorNotesList.innerHTML = data.authorAndRetconNotes.map(note => `
          <li class="flex items-start gap-3 p-3.5 rounded-xl archive-subcard">
            <span class="w-5 h-5 rounded-full bg-amber-500/15 border border-amber-500/35 text-amber-300 flex items-center justify-center text-xs font-bold shrink-0 mt-0.5">!</span>
            <span class="leading-relaxed text-slate-300">${escapeHtml(note)}</span>
          </li>
        `).join("");
      } else {
        authorNotesList.innerHTML = `<li class="text-slate-500 italic">No major retcons or disputed lineages flagged across the 22-agent audit.</li>`;
      }

      // 4. Grounding Citations
      const sourcesList = document.getElementById("sourcesList");
      if (sourcesArray.length > 0) {
        sourcesList.innerHTML = sourcesArray.map(([uri, title]) => `
          <a href="${escapeHtml(uri)}" target="_blank" rel="noopener noreferrer" class="flex items-center justify-between gap-2 p-2.5 rounded-xl archive-subcard text-slate-300 hover:text-amber-300 transition">
            <span class="truncate">${escapeHtml(title)}</span>
            <svg class="w-3.5 h-3.5 shrink-0 text-slate-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
            </svg>
          </a>
        `).join("");
      } else {
        sourcesList.innerHTML = `<div class="text-slate-500 italic">Verified via internal Warriors archive knowledge &amp; multi-agent cross-validation.</div>`;
      }

      // 5. Full 16-Agent Transcript Vault
      const fullAuditContent = document.getElementById("fullAuditContent");
      fullAuditContent.innerHTML = allAgentLogs.map(log => `
        <details class="group rounded-xl bg-obsidian-950/90 border border-slate-800 overflow-hidden">
          <summary class="flex items-center justify-between gap-3 p-4 cursor-pointer hover:bg-slate-900/70 transition select-none">
            <div class="flex flex-wrap items-center gap-2.5">
              <span class="px-2 py-0.5 rounded bg-amber-500/15 border border-amber-500/30 text-amber-300 font-mono text-xs font-bold">Agent ${escapeHtml(log.agentId)}</span>
              <span class="font-semibold text-sm text-slate-100">${escapeHtml(log.agentLabel)}</span>
              <span class="text-xs text-slate-500 hidden sm:inline">• ${escapeHtml(log.pillarName)}</span>
            </div>
            <svg class="w-4 h-4 text-slate-400 group-open:rotate-180 transition-transform shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
            </svg>
          </summary>
          <div class="px-4 pb-4 pt-2 border-t border-slate-800/70 text-xs sm:text-sm text-slate-300 whitespace-pre-line leading-relaxed">
            ${escapeHtml(log.output)}
          </div>
        </details>
      `).join("");

      resultsSection.scrollIntoView({ behavior: "smooth", block: "start" });
    }

    /**
     * Renders the 100% Bloodline Spectrum Bar, Radial Donut Ring,
     * and Detailed Clan & Group Percentage Cards.
     */
    function renderHeritageVisuals(heritagePercentages) {
      const spectrumBar = document.getElementById("stackedSpectrumBar");
      const donutSvg = document.getElementById("heritageDonutSvg");
      const donutLegend = document.getElementById("donutLegend");
      const barsList = document.getElementById("percentageBarsList");
      const dominantGroupLabel = document.getElementById("dominantGroupLabel");
      const dominantPercentLabel = document.getElementById("dominantPercentLabel");

      if (!heritagePercentages || heritagePercentages.length === 0) return;

      const sorted = [...heritagePercentages].sort((a, b) => (b.percentage || 0) - (a.percentage || 0));
      const totalRaw = sorted.reduce((sum, item) => sum + (Number(item.percentage) || 0), 0) || 100;

      // Normalize slightly for SVG geometry if rounding left a tiny 0.01% gap
      const items = sorted.map(item => {
        const pct = Number(item.percentage) || 0;
        return {
          ...item,
          pct,
          normPct: (pct / totalRaw) * 100,
          style: getGroupStyle(item.group)
        };
      });

      // 1. Primary Heritage Center Readout
      const primary = items[0];
      dominantGroupLabel.textContent = primary.group;
      dominantPercentLabel.textContent = `${primary.pct.toFixed(2).replace(/\.00$/, "")}%`;

      // 2. Full-Width 100% Spectrum Bar
      spectrumBar.innerHTML = items.map(item => {
        const pctLabel = item.pct.toFixed(2).replace(/\.00$/, "");
        const showInlineLabel = item.normPct >= 11;
        return `
          <div
            title="${escapeHtml(item.group)}: ${pctLabel}% (${escapeHtml(item.fraction || "")})"
            style="width: ${Math.max(1.2, item.normPct)}%; background-color: ${item.style.hex};"
            class="h-full first:rounded-l-lg last:rounded-r-lg flex items-center justify-center text-[10px] font-mono font-bold text-slate-950 overflow-hidden transition-all duration-500"
          >
            ${showInlineLabel ? `${pctLabel}%` : ""}
          </div>
        `;
      }).join("");

      // 3. Radial Donut Ring SVG
      const radius = 86;
      const circumference = 2 * Math.PI * radius;
      let cumulativeOffset = 0;

      const baseTrack = `<circle cx="120" cy="120" r="${radius}" fill="transparent" stroke="#0f172a" stroke-width="26"></circle>`;
      const arcs = items.map(item => {
        const segLen = (item.normPct / 100) * circumference;
        const gap = items.length > 1 ? Math.min(2.5, segLen * 0.25) : 0;
        const dashArray = `${Math.max(0, segLen - gap)} ${circumference}`;
        const dashOffset = -cumulativeOffset;
        cumulativeOffset += segLen;

        return `
          <circle
            cx="120"
            cy="120"
            r="${radius}"
            fill="transparent"
            stroke="${item.style.hex}"
            stroke-width="26"
            stroke-dasharray="${dashArray}"
            stroke-dashoffset="${dashOffset}"
            class="transition-all duration-500 hover:opacity-85"
          >
            <title>${escapeHtml(item.group)}: ${item.pct.toFixed(2).replace(/\.00$/, "")}% (${escapeHtml(item.fraction || "")})</title>
          </circle>
        `;
      }).join("");

      donutSvg.innerHTML = baseTrack + arcs;

      // 4. Donut Legend
      donutLegend.innerHTML = items.map(item => {
        const pctLabel = item.pct.toFixed(2).replace(/\.00$/, "");
        return `
          <div class="flex items-center justify-between gap-2 px-2.5 py-1.5 rounded-lg bg-obsidian-950/80 border border-slate-800/80">
            <div class="flex items-center gap-2 min-w-0">
              <span class="w-2.5 h-2.5 rounded-full shrink-0" style="background-color: ${item.style.hex}"></span>
              <span class="text-slate-300 truncate">${escapeHtml(item.group)}</span>
            </div>
            <span class="font-mono font-bold text-slate-100 shrink-0">${pctLabel}%</span>
          </div>
        `;
      }).join("");

      // 5. Detailed Clan & Group Percentage Cards
      barsList.innerHTML = items.map(item => {
        const pctLabel = item.pct.toFixed(2).replace(/\.00$/, "");
        const ancestorChips = (item.keyAncestors || []).map(anc => {
          const cleanName = anc.split("(")[0].trim();
          const clickable = cleanName && cleanName.toLowerCase() !== "unknown";
          if (!clickable) {
            return `<span class="px-2 py-0.5 rounded bg-slate-800 text-slate-400 text-[11px]">${escapeHtml(anc)}</span>`;
          }
          return `
            <button
              type="button"
              onclick="triggerSearchFromTag('${cleanName.replace(/'/g, "\\'")}')"
              class="px-2.5 py-0.5 rounded-md bg-obsidian-950 hover:bg-amber-500/20 text-slate-200 hover:text-amber-200 border border-slate-700/80 hover:border-amber-500/40 text-[11px] font-medium transition cursor-pointer"
            >
              ${escapeHtml(anc)} ↗
            </button>
          `;
        }).join("");

        return `
          <div class="p-4 rounded-xl archive-subcard space-y-2.5">
            <div class="flex items-center justify-between gap-3">
              <div class="flex items-center gap-3 min-w-0">
                <div class="w-9 h-9 rounded-xl ${item.style.bg} border ${item.style.border} flex items-center justify-center shrink-0">
                  ${item.style.svg}
                </div>
                <div class="min-w-0">
                  <div class="font-display text-sm sm:text-base font-bold text-white truncate">${escapeHtml(item.group)}</div>
                  <div class="text-[11px] font-mono text-slate-400">Binary Weight: ${escapeHtml(item.fraction || "—")}</div>
                </div>
              </div>

              <div class="text-right shrink-0">
                <div class="font-mono text-lg sm:text-xl font-extrabold" style="color: ${item.style.hex}">${pctLabel}%</div>
              </div>
            </div>

            <div class="w-full h-2 bg-obsidian-950 rounded-full overflow-hidden border border-slate-800/80">
              <div class="h-full rounded-full transition-all duration-700" style="width: ${Math.max(1.5, item.normPct)}%; background-color: ${item.style.hex}"></div>
            </div>

            <p class="text-xs text-slate-300 leading-relaxed">${escapeHtml(item.explanation || "")}</p>

            ${ancestorChips ? `<div class="pt-1 flex flex-wrap gap-1.5">${ancestorChips}</div>` : ""}
          </div>
        `;
      }).join("");
    }

    /**
     * Renders the Forensic Ancestral Branch & Fraction Ledger
     */
    function renderAncestralBranchesLedger(branches) {
      const section = document.getElementById("branchLedgerSection");
      const grid = document.getElementById("branchLedgerGrid");
      const badge = document.getElementById("branchCountBadge");

      if (!branches || branches.length === 0) {
        section.classList.add("hidden");
        return;
      }

      section.classList.remove("hidden");
      badge.textContent = `${branches.length} Terminal Branch${branches.length === 1 ? "" : "es"} Traced`;

      grid.innerHTML = branches.map(b => {
        const style = getGroupStyle(b.group);
        const pctStr = Number(b.percentage || 0).toFixed(2).replace(/\.00$/, "");
        const clickableRoot = b.rootAncestor && b.rootAncestor.toLowerCase() !== "unknown";

        return `
          <div class="p-4 rounded-xl archive-subcard flex flex-col justify-between gap-2.5">
            <div class="flex items-start justify-between gap-2">
              <div class="flex flex-wrap items-center gap-1.5">
                <span class="px-2 py-0.5 rounded text-[10px] font-mono font-bold ${style.bg} ${style.text} border ${style.border}">
                  ${escapeHtml(b.group)}
                </span>
                <span class="px-2 py-0.5 rounded bg-slate-800 text-slate-300 font-mono text-[10px] border border-slate-700">
                  Gen ${escapeHtml(String(b.generationDepth || "?"))}
                </span>
              </div>
              <div class="text-right font-mono shrink-0">
                <span class="text-sm font-extrabold" style="color: ${style.hex}">${pctStr}%</span>
                <span class="text-[11px] text-slate-400 ml-1">(${escapeHtml(b.fraction || "")})</span>
              </div>
            </div>

            <div class="text-xs font-mono text-slate-200 bg-obsidian-950/90 p-2.5 rounded-lg border border-slate-800/80 leading-relaxed break-words">
              ${escapeHtml(b.path || "")}
            </div>

            <div class="flex items-center justify-between gap-2 text-[11px] text-slate-400">
              <span class="truncate">${escapeHtml(b.notes || "")}</span>
              ${clickableRoot ? `
                <button
                  type="button"
                  onclick="triggerSearchFromTag('${b.rootAncestor.split("&")[0].trim().replace(/'/g, "\\'")}')"
                  class="text-amber-300 hover:text-amber-200 font-mono font-semibold shrink-0 cursor-pointer"
                >
                  Trace Root ↗
                </button>
              ` : ""}
            </div>
          </div>
        `;
      }).join("");
    }

    /**
     * Renders the Clickable 4-Layer Pedigree Tree
     */
    function renderPedigreeArchitecture(catName, primaryAllegiance, pedigree) {
      if (!pedigree) return;

      const buildNodeHTML = (roleLabel, person, isSubject = false) => {
        const name = person?.name || "Unknown";
        const group = person?.group || "Unknown";
        const style = getGroupStyle(group);
        const isClickable = !isSubject && name.toLowerCase() !== "unknown" && !name.toLowerCase().includes("unconfirmed");

        const nameEl = isClickable
          ? `<button type="button" onclick="triggerSearchFromTag('${name.replace(/'/g, "\\'")}')" class="font-bold text-sm sm:text-base text-slate-100 hover:text-amber-300 transition text-left truncate cursor-pointer">${escapeHtml(name)} ↗</button>`
          : `<div class="font-bold ${isSubject ? "text-lg text-amber-300" : "text-sm text-slate-400"} truncate">${escapeHtml(name)}</div>`;

        return `
          <div class="text-[10px] font-mono uppercase tracking-wider text-slate-500 mb-1">${escapeHtml(roleLabel)}</div>
          ${nameEl}
          <div class="mt-2 inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-md text-[11px] font-semibold ${style.bg} ${style.text} border ${style.border}">
            <span class="w-1.5 h-1.5 rounded-full" style="background-color: ${style.hex}"></span>
            <span>${escapeHtml(group)}</span>
          </div>
        `;
      };

      document.getElementById("treeSubjectNode").innerHTML = buildNodeHTML("Subject (100%)", { name: catName, group: primaryAllegiance }, true);
      document.getElementById("treeMotherNode").innerHTML = buildNodeHTML("Biological Mother (50% / 1/2)", pedigree.mother);
      document.getElementById("treeFatherNode").innerHTML = buildNodeHTML("Biological Father (50% / 1/2)", pedigree.father);

      document.getElementById("treeMGMNode").innerHTML = buildNodeHTML("Maternal Grandmother (25%)", pedigree.maternalGrandmother);
      document.getElementById("treeMGFNode").innerHTML = buildNodeHTML("Maternal Grandfather (25%)", pedigree.maternalGrandfather);
      document.getElementById("treePGMNode").innerHTML = buildNodeHTML("Paternal Grandmother (25%)", pedigree.paternalGrandmother);
      document.getElementById("treePGFNode").innerHTML = buildNodeHTML("Paternal Grandfather (25%)", pedigree.paternalGrandfather);

      // Adoptive Tag
      const adoptiveTag = document.getElementById("adoptiveTag");
      if (pedigree.adoptiveParents && pedigree.adoptiveParents.length > 0) {
        adoptiveTag.classList.remove("hidden");
        adoptiveTag.textContent = `Adoptive / Foster Kin: ${pedigree.adoptiveParents.join(", ")}`;
      } else {
        adoptiveTag.classList.add("hidden");
      }

      // Root Ancestors
      const rootAncestorsWrapper = document.getElementById("rootAncestorsWrapper");
      const rootAncestorsList = document.getElementById("rootAncestorsList");
      if (pedigree.notableRootAncestors && pedigree.notableRootAncestors.length > 0) {
        rootAncestorsWrapper.classList.remove("hidden");
        rootAncestorsList.innerHTML = pedigree.notableRootAncestors.map(anc => {
          const style = getGroupStyle(anc.group);
          return `
            <button
              type="button"
              onclick="triggerSearchFromTag('${anc.name.replace(/'/g, "\\'")}')"
              class="flex items-center justify-between gap-2 p-3 rounded-xl archive-subcard text-left cursor-pointer"
            >
              <div class="min-w-0">
                <div class="font-semibold text-xs sm:text-sm text-slate-100 hover:text-amber-300 truncate">${escapeHtml(anc.name)} ↗</div>
                <div class="text-[11px] text-slate-400 truncate">${escapeHtml(anc.relation)}</div>
              </div>
              <span class="px-2 py-0.5 rounded text-[10px] font-semibold ${style.bg} ${style.text} border ${style.border} shrink-0">${escapeHtml(anc.group)}</span>
            </button>
          `;
        }).join("");
      } else {
        rootAncestorsWrapper.classList.add("hidden");
      }
    }

    /**
     * Renders the Filterable & Searchable "ALL Related Cats" Directory
     */
    function renderRelativesGrid(relatives, filterCategory = "ALL", searchQuery = "") {
      const grid = document.getElementById("allRelativesGrid");
      if (!relatives || relatives.length === 0) {
        grid.innerHTML = `<div class="col-span-full text-sm text-slate-500 italic">No additional relatives recorded in canon.</div>`;
        return;
      }

      const q = (searchQuery || "").toLowerCase();

      const filtered = relatives.filter(rel => {
        const matchesSearch = !q ||
          (rel.name || "").toLowerCase().includes(q) ||
          (rel.relation || "").toLowerCase().includes(q) ||
          (rel.group || "").toLowerCase().includes(q);

        if (!matchesSearch) return false;
        if (filterCategory === "ALL") return true;

        const cat = (rel.category || "").toLowerCase();
        const f = filterCategory.toLowerCase();
        if (f === "mate") return cat.includes("mate") || cat.includes("kit");
        return cat.includes(f);
      });

      if (filtered.length === 0) {
        grid.innerHTML = `<div class="col-span-full text-sm text-slate-500 italic">No relatives match the current search or filter criteria.</div>`;
        return;
      }

      grid.innerHTML = filtered.map(rel => {
        const style = getGroupStyle(rel.group);
        return `
          <button
            type="button"
            onclick="triggerSearchFromTag('${rel.name.replace(/'/g, "\\'")}')"
            class="p-3.5 rounded-xl archive-subcard text-left flex flex-col justify-between gap-2 group cursor-pointer"
          >
            <div class="flex items-start justify-between gap-2">
              <div class="font-bold text-sm text-slate-100 group-hover:text-amber-300 transition truncate">
                ${escapeHtml(rel.name)}
              </div>
              <span class="text-[10px] font-mono text-slate-500 group-hover:text-amber-400 shrink-0">Trace →</span>
            </div>

            <div class="text-xs text-slate-400 truncate">${escapeHtml(rel.relation)}</div>

            <div class="pt-1 flex items-center gap-1.5">
              <span class="inline-flex items-center gap-1.5 px-2 py-0.5 rounded text-[10px] font-semibold ${style.bg} ${style.text} border ${style.border}">
                <span class="w-1.5 h-1.5 rounded-full" style="background-color: ${style.hex}"></span>
                ${escapeHtml(rel.group)}
              </span>
            </div>
          </button>
        `;
      }).join("");
    }

    function triggerSearchFromTag(name) {
      if (!name || name.toLowerCase() === "unknown") return;
      catNameInput.value = name;
      startDeepAnalysis(name);
    }

    function escapeHtml(str) {
      if (typeof str !== "string") return "";
      return str
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;");
    }
  </script>
</body>
</html>
