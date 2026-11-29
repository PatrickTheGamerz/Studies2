<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Global Empires: Supreme Strategy</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- D3.js for Holographic World Map -->
    <script src="https://d3js.org/d3.v7.min.js"></script>
    
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;700;800&family=Oswald:wght@500;700;900&display=swap');

        :root {
            --board-size: 61; 
            --cell-size: 84px;
            --board-px: calc(var(--board-size) * var(--cell-size));
            --bg-color: #020617;
            --panel-bg: rgba(11, 18, 34, 0.88);
        }

        * {
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background-color: var(--bg-color);
            color: #f8fafc;
            font-family: 'Inter', sans-serif;
            overflow: hidden;
            margin: 0;
            padding: 0;
            user-select: none;
            touch-action: none;
        }

        .font-mono-tech { font-family: 'JetBrains Mono', monospace; }
        .font-display { font-family: 'Oswald', sans-serif; }

        /* Custom Scrollbars */
        ::-webkit-scrollbar { width: 5px; height: 5px; }
        ::-webkit-scrollbar-track { background: rgba(15, 23, 42, 0.4); border-radius: 4px; }
        ::-webkit-scrollbar-thumb { background: rgba(56, 189, 248, 0.6); border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #38bdf8; }
        .hide-scrollbar::-webkit-scrollbar { display: none; }
        
        /* Tactical Viewport Background */
        .board-container {
            cursor: grab;
            overflow: hidden;
            position: absolute;
            inset: 0;
            background: #020617;
            background-image: 
                radial-gradient(circle at 50% 50%, rgba(14, 116, 144, 0.14) 0%, rgba(2, 6, 23, 0.96) 75%, #01040f 100%),
                linear-gradient(rgba(56, 189, 248, 0.05) 1px, transparent 1px),
                linear-gradient(90deg, rgba(56, 189, 248, 0.05) 1px, transparent 1px);
            background-size: 100% 100%, 84px 84px, 84px 84px;
            z-index: 1;
        }
        .board-container:active { cursor: grabbing; }

        /* 61x61 Perimeter Board */
        .game-board {
            position: absolute;
            width: var(--board-px);
            height: var(--board-px);
            transform-origin: 0 0;
            display: grid;
            grid-template-columns: repeat(var(--board-size), var(--cell-size));
            grid-template-rows: repeat(var(--board-size), var(--cell-size));
            gap: 0;
            box-shadow: 0 0 250px rgba(0, 0, 0, 0.98), 0 0 80px rgba(14, 165, 233, 0.18);
            background: #070d19;
            border: 6px solid #1e293b;
            will-change: transform;
        }

        /* Center Holographic War Room */
        .board-center {
            grid-row: 2 / span 59;
            grid-column: 2 / span 59;
            background: 
                radial-gradient(circle at 50% 48%, rgba(15, 34, 66, 0.85) 0%, rgba(5, 11, 24, 0.96) 65%, #020617 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            flex-direction: column;
            border: 3px solid rgba(56, 189, 248, 0.25);
            position: relative;
            overflow: hidden;
            box-shadow: inset 0 0 180px rgba(0, 0, 0, 0.92);
        }

        /* Holographic Radar Sweep */
        .radar-ring {
            position: absolute;
            width: 3400px;
            height: 3400px;
            border-radius: 50%;
            border: 2px solid rgba(56, 189, 248, 0.08);
            box-shadow: inset 0 0 120px rgba(56, 189, 248, 0.04);
            pointer-events: none;
        }
        .radar-sweep {
            position: absolute;
            width: 3400px;
            height: 3400px;
            border-radius: 50%;
            background: conic-gradient(from 0deg, rgba(56, 189, 248, 0.08) 0deg, transparent 55deg, transparent 360deg);
            animation: radar-spin 24s linear infinite;
            pointer-events: none;
        }
        @keyframes radar-spin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        /* D3 Interactive Map Styles */
        .map-country {
            transition: fill 0.5s ease, filter 0.4s ease, stroke 0.25s ease;
            cursor: pointer;
            pointer-events: auto;
        }
        .map-country:hover {
            stroke: #ffffff !important;
            stroke-width: 2.5px !important;
            filter: brightness(1.35) drop-shadow(0 0 12px rgba(255, 255, 255, 0.6)) !important;
        }
        .graticule { pointer-events: none; }

        /* Board Spaces */
        .space {
            border: 1px solid #1e293b;
            display: flex;
            flex-direction: column;
            position: relative;
            background: linear-gradient(180deg, #0f172a 0%, #090f1d 100%);
            transition: filter 0.15s ease, border-color 0.15s ease;
            cursor: pointer;
        }
        .space:hover {
            filter: brightness(1.4);
            z-index: 20;
            box-shadow: 0 0 28px rgba(56, 189, 248, 0.55);
            border-color: #38bdf8;
        }
        .space.selected-space {
            z-index: 25;
            border: 2px solid #ffffff !important;
            box-shadow: 0 0 35px rgba(255, 255, 255, 0.75) !important;
        }

        .space-top-row { flex-direction: column-reverse; }
        .space-right-col { flex-direction: row-reverse; }
        .space-left-col { flex-direction: row; }
        .space-bottom-row { flex-direction: column; }
        
        .color-bar {
            min-height: 21px;
            min-width: 21px;
            background: #475569;
            border-bottom: 2px solid rgba(0, 0, 0, 0.85);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 13px;
            box-shadow: inset 0 2px 5px rgba(255, 255, 255, 0.25);
            position: relative;
        }

        .space-top-row .color-bar { border-bottom: none; border-top: 2px solid rgba(0, 0, 0, 0.85); }
        .space-right-col .color-bar { border-bottom: none; border-right: 2px solid rgba(0, 0, 0, 0.85); }
        .space-left-col .color-bar { border-bottom: none; border-left: 2px solid rgba(0, 0, 0, 0.85); }

        .space-content {
            flex: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 2px;
            text-align: center;
            overflow: hidden;
            z-index: 2;
        }

        .space-name {
            font-family: 'Oswald', sans-serif;
            font-size: 10.5px;
            font-weight: 700;
            text-transform: uppercase;
            line-height: 1.05;
            margin-bottom: 2px;
            text-shadow: 0 1px 3px rgba(0, 0, 0, 0.95);
            letter-spacing: 0.3px;
        }
        .zoomed-out .space-name,
        .zoomed-out .space-price,
        .zoomed-out .tile-badges { display: none; }
        .space-price {
            font-size: 9.5px;
            color: #94a3b8;
            font-family: 'JetBrains Mono', monospace;
            font-weight: 700;
        }

        .corner-space {
            font-family: 'Oswald', sans-serif;
            font-size: 13px;
            font-weight: 900;
            text-transform: uppercase;
            background: radial-gradient(circle, #1e293b 0%, #0f172a 100%);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 4px;
            border: 2px solid #38bdf8;
            box-shadow: inset 0 0 20px rgba(56, 189, 248, 0.2);
        }

        /* Player Token Pawns */
        .token-wrapper {
            position: absolute;
            width: 28px;
            height: 28px;
            z-index: 50;
            transition: transform 0.22s cubic-bezier(0.22, 1, 0.36, 1);
            pointer-events: none;
        }
        .token-inner {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            border: 2.5px solid #ffffff;
            box-shadow: 0 6px 14px rgba(0, 0, 0, 0.9), inset 0 2px 5px rgba(255, 255, 255, 0.55);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 12px;
            font-weight: 900;
            color: #ffffff;
            text-shadow: 0 1px 3px rgba(0, 0, 0, 0.9);
            position: relative;
        }
        .token-active-ring {
            position: absolute;
            inset: -6px;
            border-radius: 50%;
            border: 2px solid #ffffff;
            animation: token-pulse 1.4s ease-out infinite;
        }
        @keyframes token-pulse {
            0% { transform: scale(0.85); opacity: 0.95; }
            100% { transform: scale(1.65); opacity: 0; }
        }
        @keyframes hop {
            0%, 100% { transform: translateY(0) scale(1); }
            50% { transform: translateY(-38px) scale(1.35); }
        }
        .is-hopping { animation: hop 0.22s cubic-bezier(0.25, 1, 0.5, 1); }

        /* Floating Board Popups */
        .board-floater {
            position: absolute;
            z-index: 80;
            font-family: 'Oswald', sans-serif;
            font-weight: 900;
            font-size: 28px;
            pointer-events: none;
            text-shadow: 0 4px 12px rgba(0,0,0,0.95);
            animation: float-up 1.6s cubic-bezier(0.16, 1, 0.3, 1) forwards;
            white-space: nowrap;
        }
        @keyframes float-up {
            0% { opacity: 0; transform: translate(-50%, 0) scale(0.7); }
            20% { opacity: 1; transform: translate(-50%, -25px) scale(1.1); }
            100% { opacity: 0; transform: translate(-50%, -95px) scale(1); }
        }

        .owner-overlay {
            position: absolute;
            inset: 0;
            opacity: 0.32;
            pointer-events: none;
            transition: background-color 0.4s ease;
        }
        .owner-marker {
            position: absolute;
            width: 100%;
            height: 6px;
            bottom: 0;
            left: 0;
            opacity: 1;
            box-shadow: 0 -2px 8px rgba(0, 0, 0, 0.85);
            z-index: 5;
            transition: background-color 0.4s ease;
        }

        /* Glassmorphism Panels */
        .glass-panel {
            background: var(--panel-bg);
            backdrop-filter: blur(18px);
            -webkit-backdrop-filter: blur(18px);
            border: 1px solid rgba(71, 85, 105, 0.65);
        }

        /* 3D CSS Dice */
        .dice-scene { width: 52px; height: 52px; perspective: 800px; }
        .cube {
            width: 100%;
            height: 100%;
            position: relative;
            transform-style: preserve-3d;
            transition: transform 0.9s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }
        .cube-face {
            position: absolute;
            width: 52px;
            height: 52px;
            background: linear-gradient(145deg, #ffffff, #e2e8f0);
            border: 2px solid #64748b;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            font-weight: 900;
            color: #0f172a;
            box-shadow: inset 0 0 12px rgba(0, 0, 0, 0.18);
            backface-visibility: hidden;
        }
        .cube-face.front  { transform: rotateY(0deg) translateZ(26px); }
        .cube-face.right  { transform: rotateY(90deg) translateZ(26px); }
        .cube-face.back   { transform: rotateY(180deg) translateZ(26px); }
        .cube-face.left   { transform: rotateY(-90deg) translateZ(26px); }
        .cube-face.top    { transform: rotateX(90deg) translateZ(26px); }
        .cube-face.bottom { transform: rotateX(-90deg) translateZ(26px); }

        @keyframes rolling-cube {
            0% { transform: rotateX(0deg) rotateY(0deg) rotateZ(0deg); }
            100% { transform: rotateX(1080deg) rotateY(1440deg) rotateZ(360deg); }
        }
        .is-rolling { animation: rolling-cube 0.55s linear infinite; }

        /* 3D Directive Card Deck */
        .card-scene { perspective: 1200px; position: relative; cursor: pointer; }
        .card-inner {
            position: relative;
            width: 100%;
            height: 100%;
            transition: transform 0.8s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            transform-style: preserve-3d;
            z-index: 10;
        }
        .card-scene:hover:not(.is-flipped) .card-inner {
            transform: translateY(-10px) scale(1.04);
        }
        .card-scene.is-flipped .card-inner {
            transform: translateY(-28px) scale(1.08) rotateY(180deg);
            cursor: default;
        }
        .card-face {
            backface-visibility: hidden;
            position: absolute;
            inset: 0;
            border-radius: 1.25rem;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.9);
            overflow: hidden;
            border: 2px solid rgba(56, 189, 248, 0.55);
        }
        .card-front {
            background: linear-gradient(135deg, #0f172a, #020617);
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .card-front::after {
            content: '';
            position: absolute;
            inset: 0;
            background: repeating-linear-gradient(0deg, transparent, transparent 4px, rgba(56, 189, 248, 0.12) 4px, rgba(56, 189, 248, 0.12) 8px);
            pointer-events: none;
        }
        .card-front-glow {
            position: absolute;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle, rgba(56, 189, 248, 0.35) 0%, transparent 70%);
            animation: pulse-glow 2s infinite alternate;
            pointer-events: none;
        }
        @keyframes pulse-glow {
            from { opacity: 0.6; transform: scale(0.92); }
            to { opacity: 1; transform: scale(1.08); }
        }
        .card-back {
            transform: rotateY(180deg);
            background: linear-gradient(135deg, #1e1b4b, #090d1f);
            border-color: #818cf8;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 1.75rem;
            text-align: center;
        }

        /* Progress Bars & Badges */
        .stat-bar-container {
            width: 100%;
            background: #1e293b;
            height: 6px;
            border-radius: 999px;
            overflow: hidden;
            margin-top: 3px;
            border: 1px solid #334155;
        }
        .stat-bar { height: 100%; transition: width 0.35s ease; }

        .ideology-badge {
            font-size: 9.5px;
            padding: 2px 7px;
            border-radius: 5px;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 0.6px;
        }
        .ideo-dem { background: rgba(59, 130, 246, 0.22); color: #60a5fa; border: 1px solid #3b82f6; }
        .ideo-aut { background: rgba(239, 68, 68, 0.22); color: #f87171; border: 1px solid #ef4444; }
        .ideo-com { background: rgba(168, 85, 247, 0.22); color: #c084fc; border: 1px solid #a855f7; }
        .ideo-oli { background: rgba(245, 158, 11, 0.22); color: #fbbf24; border: 1px solid #f59e0b; }
        .ideo-ana { background: rgba(153, 27, 27, 0.45); color: #fca5a5; border: 1px solid #ef4444; }

        .war-zone-glow { animation: war-pulse 1.5s infinite alternate; }
        @keyframes war-pulse {
            from { box-shadow: inset 0 0 12px rgba(220, 38, 38, 0.45); border-color: rgba(220, 38, 38, 0.7); }
            to { box-shadow: inset 0 0 36px rgba(220, 38, 38, 0.95); border-color: rgba(248, 113, 113, 1); }
        }
        
        .strike-glow { animation: strike-pulse 1.5s infinite alternate; }
        @keyframes strike-pulse {
            from { box-shadow: inset 0 0 12px rgba(245, 158, 11, 0.45); border-color: rgba(245, 158, 11, 0.7); }
            to { box-shadow: inset 0 0 36px rgba(245, 158, 11, 0.95); border-color: rgba(251, 191, 36, 1); }
        }

        .news-item-new { animation: slideIn 0.35s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards; }
        @keyframes slideIn {
            from { opacity: 0; transform: translateX(-20px); }
            to { opacity: 1; transform: translateX(0); }
        }

        .resource-icon {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 26px;
            height: 26px;
            border-radius: 6px;
            font-size: 13px;
            background: rgba(15, 23, 42, 0.8);
            border: 1px solid #475569;
            position: relative;
        }
        .resource-count {
            position: absolute;
            top: -5px;
            right: -5px;
            font-size: 9px;
            font-weight: 800;
            background: #0284c7;
            color: #ffffff;
            padding: 0 4px;
            border-radius: 4px;
            border: 1px solid #38bdf8;
        }
        
        .upgrade-tooltip { pointer-events: none; z-index: 100; }
    </style>
</head>
<body>

    <!-- SETUP MODAL -->
    <div id="setup-screen" class="fixed inset-0 z-[300] flex items-center justify-center bg-slate-950/95 backdrop-blur-xl p-4">
        <div class="bg-slate-900/95 border border-slate-700 border-t-4 border-t-sky-400 p-6 md:p-8 rounded-2xl shadow-[0_0_80px_rgba(14,165,233,0.28)] w-full max-w-lg flex flex-col gap-5 relative overflow-hidden">
            <div class="text-center">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-500/10 border border-sky-400/30 text-sky-300 text-[10px] font-bold uppercase tracking-[0.25em] mb-2">
                    <span>🌐</span> Geopolitical Grand Strategy
                </div>
                <h1 class="text-4xl md:text-5xl font-black uppercase text-transparent bg-clip-text bg-gradient-to-r from-sky-300 via-blue-400 to-indigo-400 font-display tracking-wider drop-shadow">GLOBAL EMPIRES</h1>
                <p class="text-slate-400 text-xs mt-1 tracking-[0.2em] uppercase font-bold">Supreme Strategy • 240-Tile World Board</p>
            </div>
            
            <div class="space-y-4 bg-slate-950/70 p-5 rounded-xl border border-slate-800 shadow-inner">
                <div>
                    <label class="flex justify-between text-slate-300 font-semibold mb-1.5">
                        <span class="uppercase tracking-wider text-xs">Human Commanders</span>
                        <span id="val-humans" class="text-sky-400 font-bold text-base font-mono-tech">1</span>
                    </label>
                    <input type="range" id="input-humans" min="0" max="8" value="1" class="w-full accent-sky-400 cursor-pointer">
                </div>
                <div>
                    <label class="flex justify-between text-slate-300 font-semibold mb-1.5">
                        <span class="uppercase tracking-wider text-xs">AI Superpowers</span>
                        <span id="val-bots" class="text-indigo-400 font-bold text-base font-mono-tech">3</span>
                    </label>
                    <input type="range" id="input-bots" min="0" max="8" value="3" class="w-full accent-indigo-400 cursor-pointer">
                </div>
                <div class="grid grid-cols-2 gap-3 pt-2 border-t border-slate-800">
                    <div>
                        <label class="block text-[10px] text-slate-400 font-bold uppercase tracking-widest mb-1">Starting Treasury</label>
                        <select id="input-treasury" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-2 text-xs font-bold text-emerald-400 focus:outline-none focus:border-sky-400">
                            <option value="30000">$30,000B (Hardcore)</option>
                            <option value="50000" selected>$50,000B (Standard)</option>
                            <option value="100000">$100,000B (Superpower)</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-[10px] text-slate-400 font-bold uppercase tracking-widest mb-1">Simulation Pace</label>
                        <select id="input-speed" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-2 text-xs font-bold text-sky-300 focus:outline-none focus:border-sky-400">
                            <option value="900">1x Tactical</option>
                            <option value="450" selected>2x Fast</option>
                            <option value="160">4x Blitz</option>
                        </select>
                    </div>
                </div>
                <div id="setup-warning" class="text-amber-400 text-[10px] text-center font-bold uppercase tracking-widest hidden">
                    Select at least 2 total factions (Humans + AI).
                </div>
            </div>

            <button id="btn-start-game" class="w-full py-4 bg-gradient-to-r from-sky-500 via-blue-600 to-indigo-600 hover:from-sky-400 hover:to-indigo-500 text-white font-black text-xl rounded-xl transition-all shadow-[0_0_25px_rgba(14,165,233,0.45)] transform active:scale-95 font-display tracking-widest uppercase">
                INITIALIZE WORLD
            </button>
        </div>
    </div>

    <!-- MAIN INTERACTIVE BOARD CANVAS -->
    <div id="board-wrapper" class="board-container">
        <div id="board" class="game-board"></div>
    </div>

    <!-- HOVER TOOLTIP FOR HOLOGRAPHIC WORLD MAP -->
    <div id="map-tooltip" class="fixed z-[120] pointer-events-none hidden bg-slate-950/95 border border-sky-400/60 px-3 py-2 rounded-lg shadow-2xl backdrop-blur-md text-xs">
        <div class="font-display font-bold text-white uppercase tracking-wider text-sm" id="map-tt-name">Nation</div>
        <div class="text-[10px] text-slate-300 font-mono-tech mt-0.5" id="map-tt-info">Unclaimed</div>
    </div>

    <!-- HUD TOP LEFT: FACTION RANKINGS & CAMERA CONTROLS -->
    <div class="fixed top-3 left-3 bottom-32 w-60 sm:w-68 md:w-72 flex flex-col gap-2.5 z-20 pointer-events-none">
        <div class="glass-panel p-2.5 rounded-xl pointer-events-auto flex justify-between items-center shadow-xl border-t-2 border-sky-400/70">
            <div class="flex items-center gap-2">
                <span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span>
                <h2 class="font-display text-base font-bold tracking-widest text-white uppercase">Factions</h2>
                <span id="hud-turn-badge" class="text-[10px] font-mono-tech bg-slate-800 text-sky-300 px-1.5 py-0.5 rounded border border-slate-700">T1</span>
            </div>
            <div class="flex items-center gap-1">
                <button onclick="toggleSound()" id="btn-sound" class="p-1.5 bg-slate-800 hover:bg-slate-700 rounded-lg border border-slate-600 text-xs text-slate-200 transition-colors" title="Toggle Audio">🔊</button>
                <button onclick="cycleSpeed()" id="btn-speed" class="px-2 py-1.5 bg-slate-800 hover:bg-slate-700 rounded-lg border border-slate-600 text-[10px] font-mono-tech font-bold text-sky-300 transition-colors" title="Simulation Speed">2x</button>
                <button onclick="toggleAutoFollow()" id="btn-follow" class="p-1.5 bg-sky-900/70 hover:bg-sky-800 rounded-lg border border-sky-500/60 text-xs text-sky-200 transition-colors" title="Auto-Follow Active Player">🎥</button>
                <button onclick="centerCamera()" class="p-1.5 bg-slate-800 hover:bg-slate-700 rounded-lg border border-slate-600 text-xs text-slate-200 transition-colors" title="Overview Map">🌐</button>
            </div>
        </div>
        <div id="players-container" class="flex flex-col gap-2 overflow-y-auto pointer-events-auto hide-scrollbar pb-2"></div>
    </div>

    <!-- ZOOM CONTROLS (FLOATING ABOVE BOTTOM BAR RIGHT) -->
    <div class="fixed bottom-32 right-4 flex items-center gap-1.5 z-20 pointer-events-auto">
        <button onclick="adjustZoom(-0.08)" class="w-9 h-9 glass-panel hover:bg-slate-800 text-white font-bold rounded-lg shadow-lg flex items-center justify-center text-lg transition-transform active:scale-90" title="Zoom Out">−</button>
        <button onclick="centerOnActivePlayer()" class="px-3 h-9 glass-panel hover:bg-slate-800 text-sky-300 font-bold rounded-lg shadow-lg flex items-center justify-center text-[11px] uppercase tracking-wider transition-transform active:scale-90" title="Focus Active Commander">🎯 Focus</button>
        <button onclick="adjustZoom(0.08)" class="w-9 h-9 glass-panel hover:bg-slate-800 text-white font-bold rounded-lg shadow-lg flex items-center justify-center text-lg transition-transform active:scale-90" title="Zoom In">+</button>
    </div>

    <!-- HUD RIGHT: TACTICAL INTEL PANEL -->
    <div id="intel-panel" class="fixed top-3 right-3 bottom-32 w-[calc(100%-1.5rem)] max-w-[330px] glass-panel rounded-2xl shadow-[0_0_50px_rgba(0,0,0,0.75)] z-30 flex flex-col transform transition-transform duration-300 translate-x-[120%] pointer-events-auto overflow-hidden border border-slate-600">
        
        <div class="bg-slate-950/90 p-3.5 border-b border-slate-700/80 flex gap-3 items-center relative overflow-hidden shrink-0">
            <img id="intel-flag-img" class="w-14 h-9 object-cover rounded shadow-md z-10 border border-slate-600 hidden" src="" alt="flag" onerror="this.classList.add('hidden'); document.getElementById('intel-flag').classList.remove('hidden');" />
            <div id="intel-flag" class="text-3xl drop-shadow-md z-10">🇺🇳</div>
            <div class="z-10 flex-1 min-w-0">
                <h2 id="intel-name" class="font-display text-xl font-black uppercase tracking-wider text-white leading-tight truncate">Nation</h2>
                <div class="flex gap-1.5 items-center mt-1 flex-wrap">
                    <span id="intel-ideo" class="ideology-badge ideo-dem">Regime</span>
                    <span id="intel-price" class="font-mono-tech text-emerald-400 font-bold text-[10px] bg-emerald-950/90 px-1.5 py-0.5 rounded border border-emerald-800">$0B</span>
                </div>
            </div>
            <div id="intel-bg-glow" class="absolute inset-0 opacity-25 pointer-events-none transition-colors"></div>
            
            <button onclick="closeIntel()" class="text-slate-400 hover:text-white bg-slate-800/90 hover:bg-slate-700 rounded-lg w-7 h-7 flex items-center justify-center z-20 shadow text-xs transition-colors shrink-0">✕</button>
        </div>
        
        <!-- Status Banners -->
        <div id="intel-war-banner" class="bg-red-700 text-white text-[10px] font-black uppercase tracking-widest text-center py-1.5 hidden animate-pulse shrink-0">⚠️ ACTIVE WAR ZONE • NO YIELD ⚠️</div>
        <div id="intel-occupied-banner" class="bg-amber-600 text-white text-[10px] font-black uppercase tracking-widest text-center py-1.5 hidden shrink-0">🛡️ MILITARY OCCUPATION • -50% YIELD 🛡️</div>
        <div id="intel-strike-banner" class="bg-orange-600 text-white text-[10px] font-black uppercase tracking-widest text-center py-1.5 hidden animate-pulse shrink-0">⛔ MASSIVE STRIKES • HALTED ⛔</div>
        <div id="intel-recovering-banner" class="bg-slate-700 text-slate-200 text-[10px] font-black uppercase tracking-widest text-center py-1.5 hidden shrink-0">⏳ RECOVERING ECONOMY ⏳</div>

        <div id="intel-body" class="p-3.5 flex-1 overflow-y-auto space-y-2.5 bg-slate-900/75 hide-scrollbar flex flex-col">
            <!-- Dynamic Nation or Special Tile Intel -->
            <div id="intel-property-details" class="space-y-2.5 flex-1 flex flex-col">
                <div class="flex justify-between items-center bg-slate-800/80 p-2.5 rounded-lg border border-slate-700/80">
                    <span class="text-[10px] text-slate-400 font-bold uppercase tracking-widest">Sovereignty</span>
                    <span id="intel-owner" class="font-bold text-xs text-white flex items-center gap-2">Independent <div class="w-3 h-3 rounded-full bg-slate-600"></div></span>
                </div>

                <div class="flex justify-between items-center bg-slate-800/80 p-2.5 rounded-lg border border-slate-700/80">
                    <span class="text-[10px] text-slate-400 font-bold uppercase tracking-widest">Head of State</span>
                    <span id="intel-leader" class="font-bold text-[11px] text-amber-300 truncate max-w-[160px]">Unknown</span>
                </div>

                <div class="grid grid-cols-2 gap-2">
                    <div class="bg-slate-950/90 p-2.5 rounded-lg border border-slate-800">
                        <div class="text-[9px] text-slate-500 uppercase font-bold tracking-widest mb-0.5">Net Yield / Turn</div>
                        <div id="intel-net-yield" class="font-mono-tech text-emerald-400 font-bold text-sm">$0B</div>
                    </div>
                    <div class="bg-slate-950/90 p-2.5 rounded-lg border border-slate-800">
                        <div class="text-[9px] text-slate-500 uppercase font-bold tracking-widest mb-0.5">Transit Tariff</div>
                        <div id="intel-rent-percent" class="font-mono-tech text-rose-400 font-bold text-sm">0%</div>
                    </div>
                </div>

                <div class="bg-slate-800/60 p-2.5 rounded-lg border border-slate-700/60">
                    <div class="text-[9px] text-slate-400 font-bold uppercase tracking-widest mb-1.5">Domestic Resources</div>
                    <div id="intel-resources" class="flex flex-wrap gap-1.5"></div>
                </div>

                <div class="space-y-2.5 bg-slate-800/60 p-3 rounded-lg border border-slate-700/60 relative flex-1">
                    <div id="action-points-overlay" class="absolute -top-2.5 right-2 bg-sky-900 text-[9px] font-bold px-2.5 py-0.5 rounded-full text-sky-200 border border-sky-500/60 hidden shadow-lg z-10">
                        Policy AP: <span id="intel-ap" class="text-white font-mono-tech">2/2</span>
                    </div>
                    
                    <div>
                        <div class="flex justify-between text-[9px] font-bold uppercase tracking-widest mb-0.5">
                            <span class="text-emerald-400">GDP Infrastructure</span> <span id="intel-gdp-val" class="text-slate-300 font-mono-tech">Lvl 0</span>
                        </div>
                        <div id="intel-gdp-dots" class="flex gap-1 h-1.5 mt-1">
                            <div class="flex-1 rounded-sm bg-slate-700"></div><div class="flex-1 rounded-sm bg-slate-700"></div>
                            <div class="flex-1 rounded-sm bg-slate-700"></div><div class="flex-1 rounded-sm bg-slate-700"></div>
                            <div class="flex-1 rounded-sm bg-slate-700"></div>
                        </div>
                    </div>
                    
                    <div>
                        <div class="flex justify-between text-[9px] font-bold uppercase tracking-widest mb-0.5">
                            <span class="text-blue-400">Industrial Capacity</span> <span id="intel-ind-val" class="text-slate-300 font-mono-tech">0%</span>
                        </div>
                        <div class="stat-bar-container"><div id="intel-ind-bar" class="stat-bar bg-blue-500 w-0"></div></div>
                    </div>
                    
                    <div>
                        <div class="flex justify-between text-[9px] font-bold uppercase tracking-widest mb-0.5">
                            <span class="text-purple-400">Stability Index</span> <span id="intel-stab-val" class="text-slate-300 font-mono-tech">100%</span>
                        </div>
                        <div class="stat-bar-container"><div id="intel-stab-bar" class="stat-bar bg-purple-500 w-full"></div></div>
                    </div>
                    
                    <div>
                        <div class="flex justify-between text-[9px] font-bold uppercase tracking-widest mb-0.5">
                            <span class="text-orange-400">Corruption</span> <span id="intel-cor-val" class="text-slate-300 font-mono-tech">0%</span>
                        </div>
                        <div class="stat-bar-container"><div id="intel-cor-bar" class="stat-bar bg-orange-500 w-0"></div></div>
                    </div>
                    
                    <div>
                        <div class="flex justify-between text-[9px] font-bold uppercase tracking-widest mb-0.5">
                            <span class="text-red-400">Crime Rate</span> <span id="intel-cri-val" class="text-slate-300 font-mono-tech">0%</span>
                        </div>
                        <div class="stat-bar-container"><div id="intel-cri-bar" class="stat-bar bg-red-500 w-0"></div></div>
                    </div>
                </div>
            </div>

            <div id="intel-special-details" class="hidden space-y-3 bg-slate-800/60 p-4 rounded-xl border border-slate-700/70">
                <div class="text-xs text-slate-300 leading-relaxed" id="intel-special-desc">Details</div>
                <div class="bg-slate-950/80 p-3 rounded-lg border border-slate-800 space-y-1.5" id="intel-special-stats"></div>
            </div>
        </div>
        
        <div id="intel-actions" class="p-2.5 bg-slate-950/95 border-t border-slate-700/80 flex flex-col gap-1.5 overflow-y-auto max-h-[240px] hide-scrollbar shrink-0"></div>
    </div>

    <!-- HUD BOTTOM: COMMAND DECK -->
    <div class="fixed bottom-0 left-0 right-0 h-28 glass-panel border-t-2 border-slate-700 z-30 flex items-center justify-center pointer-events-auto bg-slate-950/95 shadow-[0_-10px_40px_rgba(0,0,0,0.8)]">
        <div class="px-4 md:px-8 py-2 flex items-center justify-between w-full max-w-7xl gap-3">
            <div class="flex-1 text-left min-w-0">
                <h2 id="action-title" class="text-2xl md:text-3xl font-black font-display uppercase tracking-wider text-white drop-shadow truncate">Standby</h2>
                <p id="action-desc" class="text-[11px] md:text-xs text-slate-400 mt-0.5 font-semibold tracking-wide truncate">Initialize match to begin.</p>
            </div>

            <!-- 3D CSS Dice -->
            <div id="dice-display" class="flex gap-4 md:gap-6 hidden px-2 md:px-6 shrink-0">
                <div class="dice-scene">
                    <div id="die1" class="cube">
                        <div class="cube-face front">1</div><div class="cube-face back">6</div><div class="cube-face right">3</div>
                        <div class="cube-face left">4</div><div class="cube-face top">2</div><div class="cube-face bottom">5</div>
                    </div>
                </div>
                <div class="dice-scene">
                    <div id="die2" class="cube">
                        <div class="cube-face front">1</div><div class="cube-face back">6</div><div class="cube-face right">3</div>
                        <div class="cube-face left">4</div><div class="cube-face top">2</div><div class="cube-face bottom">5</div>
                    </div>
                </div>
            </div>
            
            <div id="main-action-buttons" class="flex-1 flex gap-2.5 justify-end items-center shrink-0"></div>
        </div>
    </div>

    <!-- HUD BOTTOM LEFT: QUICK COMMAND DRAWERS -->
    <div class="fixed bottom-32 left-3 flex flex-wrap gap-2 z-20 pointer-events-auto">
        <button onclick="toggleEmpire()" id="btn-empire" class="hidden bg-slate-900/95 hover:bg-slate-800 text-sky-400 border border-slate-600 text-xs font-bold px-3.5 py-2.5 rounded-xl shadow-lg transition-all active:scale-95 uppercase tracking-wider flex items-center gap-1.5">
            <span>👑</span> Empire
        </button>
        <button onclick="toggleTrade()" id="btn-trade" class="hidden bg-slate-900/95 hover:bg-slate-800 text-indigo-400 border border-slate-600 text-xs font-bold px-3.5 py-2.5 rounded-xl shadow-lg transition-all active:scale-95 uppercase tracking-wider flex items-center gap-1.5">
            <span>🤝</span> Market
        </button>
        <button onclick="toggleNews()" id="btn-news" class="hidden bg-slate-900/95 hover:bg-slate-800 text-emerald-400 border border-slate-600 text-xs font-bold px-3.5 py-2.5 rounded-xl shadow-lg transition-all active:scale-95 uppercase tracking-wider flex items-center gap-1.5 relative">
            <span>📡</span> Intel Feed
        </button>
    </div>

    <!-- TRADE & GLOBAL MARKET MODAL -->
    <div id="trade-panel" class="fixed top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 w-[94%] max-w-4xl h-[78vh] min-h-[460px] glass-panel rounded-2xl shadow-[0_0_80px_rgba(0,0,0,0.95)] z-[150] hidden flex-col border border-slate-500 transition-all duration-300 pointer-events-auto">
        <div class="bg-slate-950 p-4 border-b border-slate-700 flex justify-between items-center rounded-t-2xl shrink-0">
            <h2 class="font-display text-2xl font-bold tracking-widest text-indigo-400 uppercase flex items-center gap-2"><span>🤝</span> Global Commodity Market & Diplomacy</h2>
            <button onclick="toggleTrade()" class="text-slate-400 hover:text-white bg-slate-800 hover:bg-slate-700 px-3 py-1.5 rounded-lg text-sm shadow transition-colors">✕</button>
        </div>
        
        <div class="flex flex-col md:flex-row flex-1 overflow-hidden min-h-0">
            <!-- Left: Stockpile & Sell -->
            <div class="w-full md:w-2/5 bg-slate-900/95 border-b md:border-b-0 md:border-r border-slate-700 p-4 flex flex-col gap-3 overflow-hidden">
                <div class="shrink-0">
                    <h3 class="text-slate-300 font-bold uppercase tracking-widest text-xs border-b border-slate-700 pb-1.5">Strategic Stockpile</h3>
                    <div id="my-inventory" class="flex flex-wrap gap-2 mt-2"></div>
                    
                    <h3 class="text-slate-300 font-bold uppercase tracking-widest text-xs border-b border-slate-700 pb-1.5 mt-4 flex justify-between">
                        <span>Export to World Market</span>
                        <span id="market-limit-text" class="text-amber-400 font-mono-tech">0/2</span>
                    </h3>
                    <p id="market-tariff-note" class="text-[10px] text-slate-400 mt-1">15% Export Tariff (−2% per Transit Hub owned).</p>
                </div>
                
                <div id="global-market-sell-list" class="flex flex-col gap-2 overflow-y-auto pr-1 flex-1 min-h-0"></div>
            </div>
            
            <!-- Right: Foreign Imports -->
            <div class="w-full md:w-3/5 p-4 bg-slate-900/80 flex flex-col gap-3 overflow-hidden">
                <div class="shrink-0">
                    <h3 class="text-slate-300 font-bold uppercase tracking-widest text-xs border-b border-slate-700 pb-1.5 flex justify-between">
                        <span>Foreign Bilateral Imports (Min $5B)</span>
                        <span id="request-limit-text" class="text-sky-400 font-mono-tech">0/1</span>
                    </h3>
                    <p class="text-[10px] text-slate-400 mt-1">Negotiate resources from rival factions. Allied blocs offer lower rates; rivals demand premiums.</p>
                </div>
                <div id="trade-list" class="flex flex-col gap-2.5 overflow-y-auto pr-1 flex-1 min-h-0"></div>
            </div>
        </div>
    </div>

    <!-- EMPIRE MANAGER DRAWER -->
    <div id="empire-panel" class="fixed bottom-44 left-3 w-80 h-[25rem] glass-panel rounded-2xl shadow-2xl z-25 flex flex-col transform translate-y-[150%] opacity-0 pointer-events-none border border-slate-600 transition-all duration-300">
        <div class="bg-slate-950 p-3 border-b border-slate-700 flex justify-between items-center rounded-t-2xl shrink-0">
            <h2 class="font-display text-lg font-bold tracking-widest text-sky-400 uppercase flex items-center gap-2"><span>👑</span> Sovereign Territories</h2>
            <button onclick="toggleEmpire()" class="text-slate-400 hover:text-white bg-slate-800 px-2.5 py-0.5 rounded text-xs transition-colors">✕</button>
        </div>
        <div id="empire-list" class="p-2.5 flex-1 overflow-y-auto space-y-2 bg-slate-900/75 min-h-0"></div>
    </div>

    <!-- GLOBAL HEADLINES DRAWER -->
    <div id="news-panel" class="fixed bottom-44 left-3 w-[350px] max-w-[calc(100vw-1.5rem)] h-[28rem] glass-panel rounded-2xl shadow-[0_0_50px_rgba(0,0,0,0.85)] z-25 flex flex-col transform translate-y-[150%] opacity-0 pointer-events-none border border-slate-600 transition-all duration-300">
        <div class="bg-slate-950 p-3 border-b border-slate-700 flex justify-between items-center rounded-t-2xl shrink-0">
            <h2 class="font-display text-lg font-bold tracking-widest text-emerald-400 uppercase flex items-center gap-2"><span>📡</span> Global Intelligence Feed</h2>
            <button onclick="toggleNews()" class="text-slate-400 hover:text-white bg-slate-800 px-2.5 py-0.5 rounded text-xs transition-colors">✕</button>
        </div>
        <div id="news-list" class="p-3 flex-1 overflow-y-auto space-y-2.5 bg-slate-900/75 flex flex-col min-h-0">
            <div class="text-slate-500 text-[10px] text-center font-bold uppercase tracking-widest mt-4">Awaiting Geopolitical Events...</div>
        </div>
    </div>

    <!-- ALERTS & VICTORY MODAL -->
    <div id="modal-overlay" class="fixed inset-0 z-[350] flex items-center justify-center hidden bg-slate-950/85 backdrop-blur-md p-4">
        <div id="modal-content" class="bg-slate-900 border-2 border-slate-600 p-7 rounded-2xl shadow-2xl max-w-md w-full text-center flex flex-col gap-4 relative overflow-hidden">
            <div class="absolute top-0 left-0 right-0 h-1.5 bg-gradient-to-r from-sky-400 via-blue-500 to-indigo-500"></div>
            <div class="text-5xl" id="modal-icon">⚠️</div>
            <h2 id="modal-title" class="text-3xl font-black font-display text-white uppercase tracking-wider">Alert</h2>
            <p id="modal-desc" class="text-slate-200 text-sm leading-relaxed font-semibold bg-slate-950/90 p-3.5 rounded-xl border border-slate-800"></p>
            <div id="modal-buttons" class="mt-1 w-full flex flex-col gap-2">
                <button onclick="closeModal()" class="w-full py-3 bg-blue-600 hover:bg-blue-500 text-white font-black text-base tracking-widest rounded-xl transition-all shadow active:scale-95 uppercase">Acknowledge</button>
            </div>
        </div>
    </div>

    <!-- 3D GLOBAL DIRECTIVE CARD MODAL -->
    <div id="card-modal" class="fixed inset-0 z-[260] flex flex-col items-center justify-center hidden bg-slate-950/90 backdrop-blur-md p-4">
        <h2 class="text-3xl md:text-4xl font-black font-display text-white uppercase tracking-[0.2em] mb-10 animate-pulse drop-shadow-lg text-center" id="card-header-text">Tap Deck to Draw Directive</h2>
        
        <div class="card-scene w-64 h-[21rem]" id="card-scene-container" onclick="triggerCardFlip()">
            <div class="absolute inset-0 bg-slate-800 rounded-2xl border-2 border-slate-600 shadow-[4px_4px_0_#334155,8px_8px_0_#0f172a] transform translate-y-3 translate-x-3 opacity-80 pointer-events-none"></div>
            <div class="absolute inset-0 bg-slate-800 rounded-2xl border-2 border-slate-600 shadow-[2px_2px_0_#475569] transform translate-y-1.5 translate-x-1.5 opacity-90 pointer-events-none"></div>
            
            <div id="card-inner" class="card-inner pointer-events-none">
                <div class="card-face card-front">
                    <div class="card-front-glow"></div>
                    <div class="text-center z-10 px-4">
                        <div class="text-7xl drop-shadow-[0_0_20px_rgba(56,189,248,0.85)] mb-3">🌍</div>
                        <div class="font-display text-sky-300 font-bold tracking-widest uppercase text-base border-t border-b border-sky-400/40 py-1.5">Global Directive</div>
                        <div class="text-[10px] text-slate-400 uppercase tracking-widest mt-2">Tap to Decrypt</div>
                    </div>
                </div>
                <div class="card-face card-back">
                    <div class="text-5xl drop-shadow-[0_0_15px_rgba(255,255,255,0.5)] mb-3 z-10" id="card-icon">📜</div>
                    <h2 class="text-2xl font-black font-display text-white uppercase tracking-widest border-b border-indigo-400/50 pb-2 w-full mb-3 z-10">Directive</h2>
                    <p id="card-text" class="text-slate-100 font-bold text-sm leading-relaxed drop-shadow-md z-10"></p>
                </div>
            </div>
        </div>
        
        <div id="card-btn-container" class="mt-14 opacity-0 pointer-events-none transition-opacity duration-500">
            <button id="card-btn" class="px-10 py-3.5 bg-indigo-600 hover:bg-indigo-500 text-white font-black text-lg uppercase tracking-widest rounded-xl shadow-[0_0_25px_rgba(79,70,229,0.6)] transition-all active:scale-95 border border-indigo-400">Execute Directive</button>
        </div>
    </div>

    <script>
        /* ============================================================================
           PROCEDURAL WEB AUDIO SYNTHESIZER (ZERO EXTERNAL ASSETS)
           ============================================================================ */
        const SoundFX = (() => {
            let ctx = null;
            let muted = false;

            function ensureCtx() {
                if (!ctx) {
                    const AudioCtx = window.AudioContext || window.webkitAudioContext;
                    if (AudioCtx) ctx = new AudioCtx();
                }
                if (ctx && ctx.state === 'suspended') ctx.resume();
                return ctx;
            }

            function playTone(freq, type = 'sine', duration = 0.12, gainVal = 0.08, delay = 0) {
                if (muted) return;
                const c = ensureCtx();
                if (!c) return;
                const now = c.currentTime + delay;
                const osc = c.createOscillator();
                const gain = c.createGain();
                osc.type = type;
                osc.frequency.setValueAtTime(freq, now);
                gain.gain.setValueAtTime(gainVal, now);
                gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);
                osc.connect(gain);
                gain.connect(c.destination);
                osc.start(now);
                osc.stop(now + duration);
            }

            return {
                toggleMute() { muted = !muted; return muted; },
                isMuted() { return muted; },
                hop() { playTone(380, 'triangle', 0.07, 0.05); },
                dice() {
                    for (let i = 0; i < 5; i++) {
                        playTone(180 + Math.random() * 240, 'square', 0.05, 0.04, i * 0.08);
                    }
                },
                coin() {
                    playTone(587.33, 'sine', 0.12, 0.09, 0);
                    playTone(880, 'sine', 0.22, 0.09, 0.08);
                },
                alert() {
                    playTone(220, 'sawtooth', 0.16, 0.07, 0);
                    playTone(175, 'sawtooth', 0.24, 0.07, 0.14);
                },
                card() {
                    playTone(440, 'triangle', 0.14, 0.08, 0);
                    playTone(659.25, 'triangle', 0.25, 0.08, 0.1);
                },
                war() {
                    playTone(130, 'sawtooth', 0.35, 0.1, 0);
                    playTone(110, 'sawtooth', 0.45, 0.1, 0.2);
                }
            };
        })();

        function toggleSound() {
            const isMuted = SoundFX.toggleMute();
            document.getElementById('btn-sound').innerText = isMuted ? '🔇' : '🔊';
        }

        /* ============================================================================
           CONSTANTS, COLOR MAPS & WORLD DATA
           ============================================================================ */
        const BOARD_SIZE = 61;
        const CELL_PX = 84;
        const TOTAL_SPACES = 240;

        // Safe static Tailwind button palettes (prevents dynamic class purging issues)
        const BTN_STYLES = {
            emerald: 'bg-emerald-600 hover:bg-emerald-500 border-emerald-400 shadow-emerald-950/50',
            amber:   'bg-amber-600 hover:bg-amber-500 border-amber-400 shadow-amber-950/50',
            orange:  'bg-orange-600 hover:bg-orange-500 border-orange-400 shadow-orange-950/50',
            purple:  'bg-purple-600 hover:bg-purple-500 border-purple-400 shadow-purple-950/50',
            red:     'bg-red-600 hover:bg-red-500 border-red-400 shadow-red-950/50',
            blue:    'bg-blue-600 hover:bg-blue-500 border-blue-400 shadow-blue-950/50',
            indigo:  'bg-indigo-600 hover:bg-indigo-500 border-indigo-400 shadow-indigo-950/50',
            slate:   'bg-slate-700 hover:bg-slate-600 border-slate-500 shadow-slate-950/50'
        };

        const REGIONS = [
            { id: 1, color: '#0284c7', name: 'North America', base: 450 }, { id: 2, color: '#b45309', name: 'Central America', base: 140 },
            { id: 3, color: '#0d9488', name: 'Caribbean', base: 120 }, { id: 4, color: '#16a34a', name: 'Andes & Amazon', base: 180 },
            { id: 5, color: '#65a30d', name: 'South Cone', base: 220 }, { id: 6, color: '#2563eb', name: 'Western Europe I', base: 400 },
            { id: 7, color: '#4f46e5', name: 'Western Europe II', base: 420 }, { id: 8, color: '#7c3aed', name: 'Scandinavia', base: 360 },
            { id: 9, color: '#9333ea', name: 'Eastern Europe I', base: 200 }, { id: 10, color: '#c026d3', name: 'Eastern Europe II', base: 170 },
            { id: 11, color: '#db2777', name: 'Balkans', base: 150 }, { id: 12, color: '#e11d48', name: 'North Africa', base: 140 },
            { id: 13, color: '#ea580c', name: 'West Africa', base: 120 }, { id: 14, color: '#d97706', name: 'Central Africa', base: 100 },
            { id: 15, color: '#ca8a04', name: 'East Africa', base: 110 }, { id: 16, color: '#a16207', name: 'Southern Africa', base: 180 },
            { id: 17, color: '#be123c', name: 'Levant & Gulf', base: 300 }, { id: 18, color: '#9f1239', name: 'Middle East', base: 240 },
            { id: 19, color: '#1d4ed8', name: 'Central Asia', base: 160 }, { id: 20, color: '#047857', name: 'South Asia', base: 280 },
            { id: 21, color: '#b91c1c', name: 'East Asia', base: 400 }, { id: 22, color: '#f59e0b', name: 'Southeast Asia', base: 220 },
            { id: 23, color: '#0ea5e9', name: 'Archipelagos', base: 190 }, { id: 24, color: '#0891b2', name: 'Oceania', base: 260 }
        ];

        const ISO2_TO_3 = {
            "us":"USA", "ca":"CAN", "mx":"MEX", "gl":"GRL", "bm":"BMU", "pm":"SPM",
            "gt":"GTM", "bz":"BLZ", "hn":"HND", "sv":"SLV", "ni":"NIC", "cr":"CRI", "pa":"PAN",
            "cu":"CUB", "ht":"HTI", "do":"DOM", "jm":"JAM", "bs":"BHS", "tt":"TTO", "bb":"BRB", "lc":"LCA",
            "co":"COL", "ve":"VEN", "ec":"ECU", "pe":"PER", "bo":"BOL", "gy":"GUY", "sr":"SUR", "gf":"GUF",
            "br":"BRA", "ar":"ARG", "cl":"CHL", "uy":"URY", "py":"PRY", "fk":"FLK",
            "gb":"GBR", "ie":"IRL", "fr":"FRA", "mc":"MCO", "be":"BEL", "nl":"NLD", "lu":"LUX", "ad":"AND",
            "de":"DEU", "ch":"CHE", "at":"AUT", "li":"LIE", "it":"ITA", "sm":"SMR", "va":"VAT", "mt":"MLT",
            "se":"SWE", "no":"NOR", "dk":"DNK", "fi":"FIN", "is":"ISL", "fo":"FRO",
            "ru":"RUS", "ua":"UKR", "by":"BLR", "pl":"POL", "cz":"CZE", "sk":"SVK", "hu":"HUN", "md":"MDA",
            "ee":"EST", "lv":"LVA", "lt":"LTU", "ro":"ROU", "bg":"BGR", "ge":"GEO", "am":"ARM", "az":"AZE",
            "gr":"GRC", "tr":"TUR", "rs":"SRB", "hr":"HRV", "ba":"BIH", "al":"ALB", "mk":"MKD", "me":"MNE",
            "eg":"EGY", "ly":"LBY", "tn":"TUN", "dz":"DZA", "ma":"MAR", "eh":"ESH", "mr":"MRT", "sd":"SDN",
            "ng":"NGA", "gh":"GHA", "sn":"SEN", "ml":"MLI", "ne":"NER", "ci":"CIV", "gn":"GIN", "bf":"BFA",
            "cd":"COD", "cg":"COG", "ao":"AGO", "cm":"CMR", "td":"TCD", "cf":"CAF", "ga":"GAB", "gq":"GNQ",
            "et":"ETH", "ke":"KEN", "tz":"TZA", "ug":"UGA", "rw":"RWA", "bi":"BDI", "so":"SOM", "dj":"DJI",
            "za":"ZAF", "na":"NAM", "bw":"BWA", "zw":"ZWE", "zm":"ZMB", "mw":"MWI", "mz":"MOZ", "mg":"MDG",
            "sa":"SAU", "ae":"ARE", "qa":"QAT", "kw":"KWT", "om":"OMN", "bh":"BHR", "ye":"YEM", "iq":"IRQ",
            "ir":"IRN", "sy":"SYR", "jo":"JOR", "lb":"LBN", "il":"ISR", "ps":"PSE", "cy":"CYP",
            "kz":"KAZ", "uz":"UZB", "tm":"TKM", "tj":"TJK", "kg":"KGZ", "af":"AFG", "mn":"MNG", "cn":"CHN",
            "in":"IND", "pk":"PAK", "bd":"BGD", "lk":"LKA", "np":"NPL", "bt":"BTN", "mv":"MDV",
            "jp":"JPN", "kr":"KOR", "kp":"PRK", "tw":"TWN", "hk":"HKG",
            "id":"IDN", "th":"THA", "vn":"VNM", "ph":"PHL", "my":"MYS", "mm":"MMR", "kh":"KHM", "la":"LAO",
            "sg":"SGP", "bn":"BRN", "tl":"TLS", "pg":"PNG", "fj":"FJI", "sb":"SLB", "vu":"VUT",
            "au":"AUS", "nz":"NZL"
        };

        const ISO3_TO_SPACE_IDX = {};

        const RESOURCE_TYPES = {
            OIL: { id: 'OIL', icon: '🛢️', name: 'Oil', basePrice: 3 },
            IRON: { id: 'IRON', icon: '⚙️', name: 'Iron', basePrice: 1 },
            STEEL: { id: 'STEEL', icon: '🏗️', name: 'Steel', basePrice: 2 },
            GOLD: { id: 'GOLD', icon: '🪙', name: 'Gold', basePrice: 5 },
            DIAMONDS: { id: 'DIAMONDS', icon: '💎', name: 'Diamonds', basePrice: 8 },
            GOODS: { id: 'GOODS', icon: '📦', name: 'Consumer Goods', basePrice: 4 },
            TECH: { id: 'TECH', icon: '💻', name: 'High Tech', basePrice: 6 },
            AGRI: { id: 'AGRI', icon: '🌾', name: 'Agriculture', basePrice: 2 },
            URANIUM: { id: 'URANIUM', icon: '☢️', name: 'Uranium', basePrice: 10 },
            LITHIUM: { id: 'LITHIUM', icon: '🔋', name: 'Lithium', basePrice: 4 },
            RARE_EARTH: { id: 'RARE_EARTH', icon: '🪨', name: 'Rare Earths', basePrice: 7 }
        };

        const IDEOLOGIES = ['Democracy', 'Autocracy', 'Communism', 'Oligarchy', 'Anarchy'];

        const COUNTRY_DATA = [
            "USA|🇺🇸|340|27300|9833|J. Biden|Democracy|us|31|47|0", "Canada|🇨🇦|40|2100|9984|J. Trudeau|Democracy|ca|24|41|0", "Mexico|🇲🇽|128|1800|1964|C. Sheinbaum|Democracy|mx|69|54|1", "Greenland|🇬🇱|0.05|3|2166|M. Egede|Democracy|gl|15|20|0", "Bermuda|🇧🇲|0.06|7|0.05|D. Burt|Democracy|bm|20|30|0", "St. Pierre|🇵🇲|0.006|0.3|0.2|B. Briand|Democracy|pm|20|20|0", "Clipperton|🇨🇵|0|0|0.006|None|Autocracy|cp-sub|0|0|0", "Navassa|🇺🇲|0|0|0.005|None|Autocracy|us-nav|0|0|0",
            "Guatemala|🇬🇹|18|102|108|B. Arévalo|Democracy|gt|76|60|0", "Belize|🇧🇿|0.4|3|22|J. Briceño|Democracy|bz|65|50|0", "Honduras|🇭🇳|10.6|34|112|X. Castro|Democracy|hn|77|65|1", "El Salvador|🇸🇻|6.3|35|21|N. Bukele|Autocracy|sv|67|45|0", "Nicaragua|🇳🇮|7.0|17|130|D. Ortega|Autocracy|ni|81|55|0", "Costa Rica|🇨🇷|5.2|86|51|R. Chaves|Democracy|cr|46|40|0", "Panama|🇵🇦|4.4|83|75|J. Mulino|Democracy|pa|64|48|0", "Cocos Is|🇨🇨|0.001|0|0.01|None|Democracy|cc|10|10|0",
            "Cuba|🇨🇺|11|107|109|M. Díaz-Canel|Communism|cu|55|35|0", "Haiti|🇭🇹|11.7|26|27|E. Leblanc|Oligarchy|ht|83|80|1", "Dominican Rep|🇩🇴|11.3|121|48|L. Abinader|Democracy|do|68|52|0", "Jamaica|🇯🇲|2.8|19|10|A. Holness|Democracy|jm|56|67|0", "Bahamas|🇧🇸|0.4|13|13|P. Davis|Democracy|bs|36|55|0", "Trinidad|🇹🇹|1.5|28|5|K. Rowley|Democracy|tt|60|71|0", "Barbados|🇧🇧|0.28|6|0.4|M. Mottley|Democracy|bb|35|40|0", "St. Lucia|🇱🇨|0.18|2|0.6|P. Pierre|Democracy|lc|45|45|0",
            "Colombia|🇨🇴|52|363|1141|G. Petro|Democracy|co|61|60|1", "Venezuela|🇻🇪|28|97|916|N. Maduro|Autocracy|ve|86|82|0", "Ecuador|🇪🇨|18|118|283|D. Noboa|Democracy|ec|66|65|1", "Peru|🇵🇪|34|264|1285|D. Boluarte|Democracy|pe|64|58|0", "Bolivia|🇧🇴|12|45|1098|L. Arce|Democracy|bo|71|50|0", "Guyana|🇬🇾|0.8|16|214|I. Ali|Democracy|gy|60|52|0", "Suriname|🇸🇷|0.6|3|163|C. Santokhi|Democracy|sr|61|48|0", "Fr. Guiana|🇬🇫|0.3|4|83|G. Serville|Democracy|gf|30|45|0",
            "Brazil|🇧🇷|215|2170|8515|L. Inácio Lula|Democracy|br|62|65|0", "Argentina|🇦🇷|46|641|2780|J. Milei|Democracy|ar|62|50|0", "Chile|🇨🇱|19|344|756|G. Boric|Democracy|cl|33|48|0", "Uruguay|🇺🇾|3.4|77|176|L. Lacalle Pou|Democracy|uy|27|40|0", "Paraguay|🇵🇾|6.8|42|406|S. Peña|Democracy|py|72|55|0", "Falklands|🇫🇰|0.003|0.2|12|A. Blake|Democracy|fk|15|10|0", "S. Georgia|🇬🇸|0|0|3.9|None|Autocracy|gs|10|10|0", "S. Sandwich|🇬🇸|0|0|0.3|None|Autocracy|gs|10|10|0",
            "UK|🇬🇧|67|3340|242|K. Starmer|Democracy|gb|29|46|0", "Ireland|🇮🇪|5.1|545|70|S. Harris|Democracy|ie|23|35|0", "France|🇫🇷|68|3030|551|E. Macron|Democracy|fr|28|47|0", "Monaco|🇲🇨|0.03|8|0.002|Albert II|Oligarchy|mc|15|15|0", "Belgium|🇧🇪|11.6|627|30|A. De Croo|Democracy|be|27|42|0", "Netherlands|🇳🇱|17.8|1110|41|D. Schoof|Democracy|nl|20|27|0", "Luxembourg|🇱🇺|0.6|85|2.5|L. Frieden|Democracy|lu|22|25|0", "Andorra|🇦🇩|0.08|3|0.4|X. Espot|Democracy|ad|20|20|0",
            "Germany|🇩🇪|83.3|4430|357|O. Scholz|Democracy|de|20|35|0", "Switzerland|🇨🇭|8.8|885|41|V. Amherd|Democracy|ch|18|25|0", "Austria|🇦🇹|9.1|526|83|K. Nehammer|Democracy|at|29|28|0", "Liechtenstein|🇱🇮|0.03|7|0.1|D. Risch|Oligarchy|li|15|15|0", "Italy|🇮🇹|58|2250|301|G. Meloni|Democracy|it|44|44|0", "San Marino|🇸🇲|0.03|1|0.06|Regent|Democracy|sm|20|20|0", "Vatican|🇻🇦|0.001|0.02|0.0004|Pope Francis|Autocracy|va|30|10|0", "Malta|🇲🇹|0.5|20|0.3|R. Abela|Democracy|mt|49|38|0",
            "Sweden|🇸🇪|10.5|593|450|U. Kristersson|Democracy|se|17|48|0", "Norway|🇳🇴|5.5|485|323|J. Støre|Democracy|no|16|33|0", "Denmark|🇩🇰|5.9|420|42|M. Frederiksen|Democracy|dk|10|26|0", "Finland|🇫🇮|5.5|300|338|P. Orpo|Democracy|fi|13|27|0", "Iceland|🇮🇸|0.3|31|103|B. Benediktsson|Democracy|is|26|23|0", "Faroe Is|🇫🇴|0.05|3|1.3|A. Johannesen|Democracy|fo|15|20|0", "Svalbard|🇸🇯|0.002|0|61|L. Fause|Democracy|sj-sub|10|10|0", "Åland|🇦🇽|0.03|1|1.5|V. Sjögren|Democracy|ax|10|15|0",
            "Russia|🇷🇺|144|2240|17098|V. Putin|Autocracy|ru|72|40|1", "Ukraine|🇺🇦|38|173|603|V. Zelenskyy|Democracy|ua|67|40|1", "Belarus|🇧🇾|9.2|71|207|A. Lukashenko|Autocracy|by|61|32|0", "Poland|🇵🇱|36|811|312|D. Tusk|Democracy|pl|45|30|0", "Czechia|🇨🇿|10.8|330|78|P. Fiala|Democracy|cz|44|25|0", "Slovakia|🇸🇰|5.4|132|49|R. Fico|Democracy|sk|46|29|0", "Hungary|🇭🇺|9.6|212|93|V. Orbán|Oligarchy|hu|58|34|0", "Moldova|🇲🇩|2.5|16|33|D. Recean|Democracy|md|61|45|0",
            "Estonia|🇪🇪|1.3|41|45|K. Kallas|Democracy|ee|26|23|0", "Latvia|🇱🇻|1.8|43|64|E. Siliņa|Democracy|lv|41|37|0", "Lithuania|🇱🇹|2.8|77|65|I. Šimonytė|Democracy|lt|38|33|0", "Romania|🇷🇴|19|351|238|M. Ciolacu|Democracy|ro|54|28|0", "Bulgaria|🇧🇬|6.4|101|110|D. Glavchev|Democracy|bg|57|38|0", "Georgia|🇬🇪|3.7|30|69|I. Kobakhidze|Oligarchy|ge|44|20|0", "Armenia|🇦🇲|2.7|24|29|N. Pashinyan|Democracy|am|53|22|0", "Azerbaijan|🇦🇿|10.1|78|86|I. Aliyev|Autocracy|az|77|31|0",
            "Greece|🇬🇷|10.3|238|131|K. Mitsotakis|Democracy|gr|48|46|0", "Turkey|🇹🇷|85|1100|783|R. Erdoğan|Oligarchy|tr|66|39|1", "Serbia|🇷🇸|6.6|75|88|A. Vučić|Oligarchy|rs|64|38|0", "Croatia|🇭🇷|3.8|82|56|A. Plenković|Democracy|hr|50|24|0", "Bosnia|🇧🇦|3.2|26|51|B. Krišto|Democracy|ba|65|43|0", "Albania|🇦🇱|2.7|23|28|E. Rama|Democracy|al|64|45|0", "N. Macedonia|🇲🇰|1.8|14|25|H. Mickoski|Democracy|mk|58|38|0", "Montenegro|🇲🇪|0.6|7|13|M. Spajić|Democracy|me|54|38|0",
            "Egypt|🇪🇬|112|398|1002|A. el-Sisi|Autocracy|eg|65|46|0", "Libya|🇱🇾|7|40|1759|A. Dbeibeh|Oligarchy|ly|82|60|1", "Tunisia|🇹🇳|12|51|163|K. Saied|Autocracy|tn|60|42|0", "Algeria|🇩🇿|45|239|2381|A. Tebboune|Autocracy|dz|64|52|0", "Morocco|🇲🇦|37|141|446|A. Akhannouch|Oligarchy|ma|62|46|0", "W. Sahara|🇪🇭|0.6|0.9|266|B. Ghali|Autocracy|eh|80|50|1", "Mauritania|🇲🇷|4.8|10|1030|M. Ghazouani|Oligarchy|mr|70|55|0", "Sudan|🇸🇩|48|25|1886|A. al-Burhan|Autocracy|sd|84|70|1",
            "Nigeria|🇳🇬|223|362|923|B. Tinubu|Democracy|ng|75|65|1", "Ghana|🇬🇭|34|76|238|N. Akufo-Addo|Democracy|gh|57|46|0", "Senegal|🇸🇳|17.8|31|196|O. Sonko|Democracy|sn|57|40|0", "Mali|🇲🇱|23|21|1240|A. Goïta|Autocracy|ml|72|70|1", "Niger|🇳🇪|27|17|1267|A. Tchiani|Autocracy|ne|68|60|1", "Ivory Coast|🇨🇮|29|79|322|A. Ouattara|Democracy|ci|63|55|0", "Guinea|🇬🇳|14|23|245|M. Doumbouya|Autocracy|gn|74|62|0", "Burkina Faso|🇧🇫|23|20|274|I. Traoré|Autocracy|bf|70|75|1",
            "DR Congo|🇨🇩|102|69|2344|F. Tshisekedi|Oligarchy|cd|80|80|1", "Congo|🇨🇬|6.1|15|342|D. Sassou|Autocracy|cg|79|65|0", "Angola|🇦🇴|36|93|1246|J. Lourenço|Oligarchy|ao|67|60|0", "Cameroon|🇨🇲|28|49|475|P. Biya|Autocracy|cm|73|65|1", "Chad|🇹🇩|18|13|1284|M. Déby|Autocracy|td|80|68|1", "CAR|🇨🇫|5.7|2.7|622|F. Touadéra|Autocracy|cf|76|75|1", "Gabon|🇬🇦|2.4|20|267|B. Nguema|Autocracy|ga|71|55|0", "Eq. Guinea|🇬🇶|1.7|12|28|T. Obiang|Autocracy|gq|83|60|0",
            "Ethiopia|🇪🇹|126|155|1104|A. Ahmed|Autocracy|et|62|50|1", "Kenya|🇰🇪|55|113|580|W. Ruto|Democracy|ke|69|60|0", "Tanzania|🇹🇿|67|79|947|S. Hassan|Democracy|tz|62|45|0", "Uganda|🇺🇬|48|49|241|Y. Museveni|Autocracy|ug|74|55|0", "Rwanda|🇷🇼|14|13|26|P. Kagame|Autocracy|rw|47|25|0", "Burundi|🇧🇮|13|4|27|É. Ndayishimiye|Autocracy|bi|83|65|0", "Somalia|🇸🇴|18|11|637|H. Mohamud|Oligarchy|so|89|75|1", "Djibouti|🇩🇯|1.1|3.8|23|I. Guelleh|Autocracy|dj|70|40|0",
            "South Africa|🇿🇦|60|377|1221|C. Ramaphosa|Democracy|za|59|75|0", "Namibia|🇳🇦|2.6|13|825|N. Mbumba|Democracy|na|51|45|0", "Botswana|🇧🇼|2.6|20|581|M. Masisi|Democracy|bw|41|35|0", "Zimbabwe|🇿🇼|16|32|390|E. Mnangagwa|Autocracy|zw|76|60|0", "Zambia|🇿🇲|20|29|752|H. Hichilema|Democracy|zm|63|42|0", "Malawi|🇲🇼|21|11|118|L. Chakwera|Democracy|mw|66|40|0", "Mozambique|🇲🇿|34|21|801|F. Nyusi|Oligarchy|mz|75|50|1", "Madagascar|🇲🇬|30|16|587|A. Rajoelina|Democracy|mg|75|45|0",
            "Saudi Arabia|🇸🇦|36|1060|2149|MBS|Autocracy|sa|48|24|0", "UAE|🇦🇪|9.4|504|83|MBZ|Autocracy|ae|32|15|0", "Qatar|🇶🇦|3|235|11|T. Al Thani|Autocracy|qa|42|14|0", "Kuwait|🇰🇼|4.3|160|17|M. Al Sabah|Autocracy|kw|54|30|0", "Oman|🇴🇲|4.6|108|309|H. Tariq|Autocracy|om|57|22|0", "Bahrain|🇧🇭|1.5|44|0.7|H. Isa|Autocracy|bh|58|28|0", "Yemen|🇾🇪|34|21|527|R. al-Alimi|Oligarchy|ye|84|70|1", "Iraq|🇮🇶|45|250|438|M. al-Sudani|Oligarchy|iq|77|55|1",
            "Iran|🇮🇷|89|366|1648|M. Pezeshkian|Autocracy|ir|76|50|0", "Syria|🇸🇾|23|18|185|B. al-Assad|Autocracy|sy|87|75|1", "Jordan|🇯🇴|11|50|89|Abdullah II|Oligarchy|jo|54|35|0", "Lebanon|🇱🇧|5.3|21|10|N. Mikati|Oligarchy|lb|76|45|1", "Israel|🇮🇱|9|509|22|B. Netanyahu|Democracy|il|38|30|1", "Palestine|🇵🇸|5.4|18|6|M. Abbas|Oligarchy|ps|80|65|1", "Cyprus|🇨🇾|1.2|32|9|Christodoulides|Democracy|cy|47|32|0", "N. Cyprus|🇨🇾|0.3|3|3|E. Tatar|Democracy|cy-sub|50|35|0",
            "Kazakhstan|🇰🇿|20|259|2724|K. Tokayev|Autocracy|kz|61|45|0", "Uzbekistan|🇺🇿|36|90|448|S. Mirziyoyev|Autocracy|uz|67|35|0", "Turkmenistan|🇹🇲|6.5|81|491|S. Berdimuhamedow|Autocracy|tm|82|40|0", "Tajikistan|🇹🇯|10|12|143|E. Rahmon|Autocracy|tj|80|42|0", "Kyrgyzstan|🇰🇬|7|13|199|S. Japarov|Autocracy|kg|73|48|0", "Afghanistan|🇦🇫|42|14|652|H. Akhundzada|Autocracy|af|80|75|1", "Mongolia|🇲🇳|3.4|18|1564|Oyun-Erdene|Democracy|mn|67|40|0", "Tibet|🇨🇳|3.6|29|1228|Y. Jianhua|Communism|cn-tib|60|30|0",
            "India|🇮🇳|1428|3730|3287|N. Modi|Democracy|in|61|44|0", "Pakistan|🇵🇰|240|338|881|S. Sharif|Oligarchy|pk|71|55|1", "Bangladesh|🇧🇩|172|446|148|M. Yunus|Democracy|bd|76|65|0", "Sri Lanka|🇱🇰|22|74|65|Wickremesinghe|Democracy|lk|66|45|0", "Nepal|🇳🇵|30|40|147|P. Dahal|Democracy|np|65|35|0", "Bhutan|🇧🇹|0.78|2.8|38|T. Tobgay|Democracy|bt|32|15|0", "Maldives|🇲🇻|0.5|6|0.2|M. Muizzu|Democracy|mv|61|30|0", "BIOT|🇮🇴|0.003|0|0.06|None|Autocracy|io|10|10|0",
            "China|🇨🇳|1410|17700|9596|Xi Jinping|Communism|cn|58|25|0", "Japan|🇯🇵|124|4210|377|F. Kishida|Democracy|jp|27|22|0", "South Korea|🇰🇷|51|1710|100|Y. Suk-yeol|Democracy|kr|37|25|0", "North Korea|🇰🇵|26|18|120|Kim Jong-un|Communism|kp|83|60|0", "Taiwan|🇹🇼|23|756|36|Lai Ching-te|Democracy|tw|32|15|0", "Hong Kong|🇭🇰|7.3|359|1.1|J. Lee|Autocracy|hk|27|20|0", "Macau|🇲🇴|0.6|38|0.03|H. Iat Seng|Autocracy|mo|30|20|0", "Ryukyu|🇯🇵|1.4|40|2.2|D. Tamaki|Democracy|jp-sub|30|20|0",
            "Indonesia|🇮🇩|277|1370|1904|J. Widodo|Democracy|id|66|45|0", "Thailand|🇹🇭|71|512|513|S. Thavisin|Oligarchy|th|65|40|0", "Vietnam|🇻🇳|100|429|331|P. Minh Chinh|Communism|vn|59|42|0", "Philippines|🇵🇭|117|436|300|B. Marcos Jr.|Democracy|ph|66|42|0", "Malaysia|🇲🇾|34|430|330|A. Ibrahim|Democracy|my|50|38|0", "Myanmar|🇲🇲|54|68|676|Aung Hlaing|Autocracy|mm|80|70|1", "Cambodia|🇰🇭|17|31|181|H. Manet|Autocracy|kh|78|50|0", "Laos|🇱🇦|7.6|15|236|S. Siphandone|Communism|la|72|45|0",
            "Singapore|🇸🇬|5.9|466|0.7|L. Wong|Democracy|sg|17|25|0", "Brunei|🇧🇳|0.4|15|5.7|H. Bolkiah|Autocracy|bn|40|20|0", "Timor-Leste|🇹🇱|1.3|3|14|X. Gusmão|Democracy|tl|57|30|0", "Papua NG|🇵🇬|10|31|462|J. Marape|Democracy|pg|70|80|0", "Fiji|🇫🇯|0.9|5|18|S. Rabuka|Democracy|fj|47|40|0", "Solomon Is|🇸🇧|0.7|1.6|28|J. Manele|Democracy|sb|58|40|0", "Vanuatu|🇻🇺|0.3|1|12|C. Salwai|Democracy|vu|52|30|0", "Samoa|🇼🇸|0.2|0.9|2.8|F. Mata'afa|Democracy|ws|49|25|0",
            "Australia|🇦🇺|26|1790|7692|A. Albanese|Democracy|au|25|42|0", "New Zealand|🇳🇿|5.2|253|268|C. Luxon|Democracy|nz|15|40|0", "Micronesia|🇫🇲|0.1|0.4|0.7|W. Simina|Democracy|fm|50|30|0", "Marshall Is|🇲🇭|0.04|0.2|0.1|H. Heine|Democracy|mh|50|30|0", "Palau|🇵🇼|0.01|0.2|0.4|S. Whipps Jr.|Democracy|pw|40|25|0", "Kiribati|🇰🇮|0.1|0.2|0.8|T. Maamau|Democracy|ki|50|30|0", "Tonga|🇹🇴|0.1|0.5|0.7|S. Sovaleni|Democracy|to|50|35|0", "Tuvalu|🇹🇻|0.01|0.06|0.02|F. Teo|Democracy|tv|40|20|0"
        ];
        
        const AIRPORT_DATA = [
            { name: 'JFK INTL 🇺🇸', code: 'JFK', color: '#0284c7', price: 8000, baseFee: 1000, trait: 'Transatlantic Trade Hub' },
            { name: 'HEATHROW 🇬🇧', code: 'LHR', color: '#dc2626', price: 7500, baseFee: 900, trait: 'European Air Gateway' },
            { name: 'HANEDA 🇯🇵', code: 'HND', color: '#2563eb', price: 7000, baseFee: 850, trait: 'Pacific Rim Hub' },
            { name: 'DUBAI INTL 🇦🇪', code: 'DXB', color: '#d97706', price: 9000, baseFee: 1200, trait: 'Global Luxury Nexus' },
            { name: 'CDG PARIS 🇫🇷', code: 'CDG', color: '#4f46e5', price: 6500, baseFee: 700, trait: 'Continental Hub' },
            { name: 'FRANKFURT 🇩🇪', code: 'FRA', color: '#eab308', price: 6800, baseFee: 750, trait: 'Central Cargo Nexus' },
            { name: 'CHANGI 🇸🇬', code: 'SIN', color: '#0d9488', price: 8500, baseFee: 1100, trait: 'ASEAN Transit Hub' },
            { name: 'HONG KONG 🇭🇰', code: 'HKG', color: '#e11d48', price: 7800, baseFee: 950, trait: 'East Asian Financial Hub' }
        ];

        function createAirportBadgeSVG(code, accentColor) {
            return `
                <div class="w-9 h-7 rounded bg-slate-900 border flex flex-col items-center justify-center shadow-md mb-0.5" style="border-color:${accentColor}">
                    <svg viewBox="0 0 24 24" class="w-3.5 h-3.5" fill="${accentColor}">
                        <path d="M21 16v-2l-8-5V3.5c0-.83-.67-1.5-1.5-1.5S10 2.67 10 3.5V9l-8 5v2l8-2.5V19l-2 1.5V22l3.5-1 3.5 1v-1.5L13 19v-5.5l8 2.5z"/>
                    </svg>
                    <span class="text-[7px] font-mono-tech font-extrabold text-white leading-none">${code}</span>
                </div>
            `;
        }

        /* ============================================================================
           D3 INTERACTIVE HOLOGRAPHIC WORLD MAP
           ============================================================================ */
        let geoData = null;
        async function initMap() {
            const width = 1000;
            const height = 680;
            const svg = d3.select("#world-map-svg")
                          .attr("viewBox", `0 0 ${width} ${height}`)
                          .attr("preserveAspectRatio", "xMidYMid meet");

            const defs = svg.append("defs");
            const glow = defs.append("filter").attr("id", "holo-glow");
            glow.append("feGaussianBlur").attr("stdDeviation", "2.5").attr("result", "coloredBlur");
            const feMerge = glow.append("feMerge");
            feMerge.append("feMergeNode").attr("in", "coloredBlur");
            feMerge.append("feMergeNode").attr("in", "SourceGraphic");

            const projection = d3.geoNaturalEarth1().scale(185).translate([500, 355]);
            const path = d3.geoPath().projection(projection);
            
            const graticule = d3.geoGraticule().step([15, 15]);
            svg.append("path")
               .datum(graticule)
               .attr("class", "graticule")
               .attr("d", path)
               .style("fill", "none")
               .style("stroke", "rgba(56, 189, 248, 0.14)")
               .style("stroke-width", "1px");

            try {
                const response = await fetch("https://raw.githubusercontent.com/holtzy/D3-graph-gallery/master/DATA/world.geojson");
                if (!response.ok) throw new Error("GeoJSON fetch failed");
                geoData = await response.json();
                
                const tooltip = document.getElementById('map-tooltip');

                svg.append("g")
                   .selectAll("path")
                   .data(geoData.features)
                   .join("path")
                   .attr("class", "map-country")
                   .attr("d", path)
                   .attr("id", d => "map-" + d.id)
                   .style("fill", "rgba(15, 23, 42, 0.65)")
                   .style("stroke", "rgba(56, 189, 248, 0.38)")
                   .style("stroke-width", "1px")
                   .on("mousemove", (event, d) => {
                       const spaceIdx = ISO3_TO_SPACE_IDX[d.id];
                       const space = spaceIdx !== undefined ? boardData[spaceIdx] : null;
                       const name = space ? `${space.flag} ${space.name}` : (d.properties?.name || d.id);
                       let status = "Unclaimed Territory";
                       if (space) {
                           const owner = space.owner !== null ? players.find(p => p.id === space.owner) : null;
                           status = owner ? `Controlled by ${owner.name} • Yield $${calculateNetYield(space)}B` : `Available • Value $${space.price}B`;
                           if (space.state === 'WAR') status += " • ⚠️ WAR";
                       }
                       document.getElementById('map-tt-name').innerText = name;
                       document.getElementById('map-tt-info').innerText = status;
                       tooltip.style.left = (event.clientX + 14) + "px";
                       tooltip.style.top = (event.clientY + 14) + "px";
                       tooltip.classList.remove("hidden");
                   })
                   .on("mouseleave", () => {
                       tooltip.classList.add("hidden");
                   })
                   .on("click", (event, d) => {
                       event.stopPropagation();
                       const spaceIdx = ISO3_TO_SPACE_IDX[d.id];
                       if (spaceIdx !== undefined) {
                           showIntel(spaceIdx, true);
                       }
                   });
                updateMapColors();
            } catch(e) {
                console.warn("GeoJSON offline fallback active", e);
            }
        }

        function updateMapColors() {
            if (!geoData) return;
            d3.selectAll(".map-country")
              .style("fill", "rgba(15, 23, 42, 0.65)")
              .style("stroke", "rgba(56, 189, 248, 0.35)")
              .style("filter", "none");
            
            boardData.forEach(space => {
                if (space && space.type === 'property') {
                    const iso3 = ISO2_TO_3[space.iso];
                    if (iso3) {
                        const sel = d3.select("#map-" + iso3);
                        if (space.owner !== null) {
                            const player = players.find(p => p.id === space.owner);
                            if (player) {
                                sel.style("fill", player.color)
                                   .style("stroke", space.state === 'WAR' ? "#ef4444" : "rgba(255,255,255,0.65)")
                                   .style("filter", `drop-shadow(0 0 10px ${player.color})`);
                            }
                        } else if (space.state === 'WAR') {
                            sel.style("fill", "rgba(153, 27, 27, 0.55)")
                               .style("stroke", "rgba(248, 113, 113, 0.7)");
                        }
                    }
                }
            });
        }

        /* ============================================================================
           GAME STATE & DATA INITIALIZATION
           ============================================================================ */
        function getGeopolitics(countryName) {
            const west = ['usa', 'canada', 'uk', 'france', 'germany', 'japan', 'south korea', 'australia', 'italy', 'poland', 'israel', 'taiwan'];
            const east = ['russia', 'china', 'north korea', 'iran', 'belarus', 'syria', 'cuba', 'venezuela'];
            let name = countryName.toLowerCase();
            if (west.some(c => name.includes(c))) return 'WEST';
            if (east.some(c => name.includes(c))) return 'EAST';
            return 'NEUTRAL';
        }

        function assignResources(name, gdp, regionId) {
            let res = []; name = name.toLowerCase();
            if (gdp > 1000) res.push('GOODS');
            if (gdp > 3000) res.push('TECH');
            if (gdp > 500 && (regionId === 1 || regionId === 6 || regionId === 20)) res.push('AGRI');

            if (regionId === 17 || regionId === 18) res.push('OIL'); 
            if (regionId >= 11 && regionId <= 16) { res.push('GOLD'); res.push('DIAMONDS'); } 
            if (regionId === 4 || regionId === 5) { res.push('LITHIUM'); res.push('AGRI'); } 

            if (name.includes('usa') || name.includes('china')) { res.push('TECH', 'STEEL', 'OIL', 'RARE_EARTH'); }
            if (name.includes('russia') || name.includes('canada')) { res.push('OIL', 'URANIUM', 'IRON'); }
            if (name.includes('australia')) { res.push('URANIUM', 'GOLD', 'IRON', 'LITHIUM'); }
            if (name.includes('taiwan') || name.includes('japan') || name.includes('korea')) { res.push('TECH', 'GOODS'); }
            if (name.includes('france') || name.includes('germany') || name.includes('uk')) { res.push('TECH', 'STEEL', 'AGRI'); }
            
            if (res.length === 0) {
                let r = Math.random();
                if (r < 0.3) res.push('IRON'); else if (r < 0.6) res.push('AGRI'); else res.push('GOODS');
            }
            return [...new Set(res)];
        }

        let boardData = new Array(TOTAL_SPACES).fill(null);
        let players = [];
        let currentTurn = 0;
        let gameState = 'SETUP'; 
        let doubleCount = 0;
        let botWaitTime = 450; 
        let speedMode = 2;
        let autoFollow = true;
        let inspectingIndex = null;
        let isProcessingTurn = false;
        
        let upgradesThisTurn = 0; 
        let marketSellsThisTurn = 0;
        let tradeRequestsThisTurn = 0;
        let pendingEventContext = null;

        const inputHumans = document.getElementById('input-humans');
        const inputBots = document.getElementById('input-bots');
        const valHumans = document.getElementById('val-humans');
        const valBots = document.getElementById('val-bots');

        function validateSetup() {
            const h = parseInt(inputHumans.value);
            const b = parseInt(inputBots.value);
            const warn = document.getElementById('setup-warning');
            const btn = document.getElementById('btn-start-game');
            if (h + b < 2) {
                warn.classList.remove('hidden');
                btn.disabled = true;
                btn.classList.add('opacity-50', 'cursor-not-allowed');
            } else {
                warn.classList.add('hidden');
                btn.disabled = false;
                btn.classList.remove('opacity-50', 'cursor-not-allowed');
            }
        }

        inputHumans.oninput = (e) => {
            let h = parseInt(e.target.value); let b = parseInt(inputBots.value);
            if (h + b > 8) { b = 8 - h; inputBots.value = b; valBots.innerText = b; }
            valHumans.innerText = h;
            validateSetup();
        };
        inputBots.oninput = (e) => {
            let b = parseInt(e.target.value); let h = parseInt(inputHumans.value);
            if (h + b > 8) { h = 8 - b; inputHumans.value = h; valHumans.innerText = h; }
            valBots.innerText = b;
            validateSetup();
        };

        function cycleSpeed() {
            if (speedMode === 1) { speedMode = 2; botWaitTime = 450; }
            else if (speedMode === 2) { speedMode = 4; botWaitTime = 160; }
            else { speedMode = 1; botWaitTime = 900; }
            document.getElementById('btn-speed').innerText = `${speedMode}x`;
        }

        function toggleAutoFollow() {
            autoFollow = !autoFollow;
            const btn = document.getElementById('btn-follow');
            if (autoFollow) {
                btn.classList.add('bg-sky-900/70', 'border-sky-500/60', 'text-sky-200');
                btn.classList.remove('bg-slate-800', 'border-slate-600', 'text-slate-400');
            } else {
                btn.classList.remove('bg-sky-900/70', 'border-sky-500/60', 'text-sky-200');
                btn.classList.add('bg-slate-800', 'border-slate-600', 'text-slate-400');
            }
        }

        function initializeBoardData() {
            boardData[0] = { type: 'go', spaceIdx: 0, name: 'GLOBAL SUMMIT', desc: 'Pass / Land: +$2,000B', detail: 'The headquarters of global diplomacy and reserve liquidity. Every faction passing or landing here receives a $2,000B stimulus grant.' };
            boardData[60] = { type: 'jail', spaceIdx: 60, name: 'UN SANCTIONS', desc: 'Containment Zone', detail: 'Sanctioned factions are frozen here for up to 3 turns unless they roll doubles or pay a $500B diplomatic waiver.' };
            boardData[120] = { type: 'parking', spaceIdx: 120, name: 'NEUTRAL ZONE', desc: 'Peacekeepers +5% Stab', detail: 'International demilitarized sanctuary. Landing here restores +5% stability to your most unstable territory.' };
            boardData[180] = { type: 'gotojail', spaceIdx: 180, name: 'EMBARGO', desc: 'Seized -> Sanctions', detail: 'Immediate trade embargo! Any faction landing here is dispatched directly to UN Sanctions.' };

            let countryIndex = 0;
            let airportIdx = 0;
            for (let i = 1; i < TOTAL_SPACES; i++) {
                if (i % 60 === 0) continue; 
                const edgeIndex = i % 60;
                const specials = [5, 10, 15, 22, 28, 35, 42, 48, 52, 56];
                
                if (specials.includes(edgeIndex)) {
                    if (edgeIndex === 15 || edgeIndex === 42) {
                        let ap = AIRPORT_DATA[airportIdx % AIRPORT_DATA.length];
                        boardData[i] = {
                            type: 'airport',
                            spaceIdx: i,
                            name: ap.name,
                            code: ap.code,
                            accentColor: ap.color,
                            price: ap.price,
                            baseFee: ap.baseFee,
                            trait: ap.trait,
                            owner: null
                        };
                        airportIdx++;
                    }
                    else if (edgeIndex === 5 || edgeIndex === 35 || edgeIndex === 56) boardData[i] = { type: 'chance', spaceIdx: i, name: 'GLOBAL EVENT', detail: 'Triggers an immediate geopolitical directive card.' };
                    else if (edgeIndex === 10 || edgeIndex === 28 || edgeIndex === 52) boardData[i] = { type: 'chance', spaceIdx: i, name: 'INTEL BRIEFING', detail: 'Classified intelligence directive affecting global treasuries or positioning.' }; 
                    else if (edgeIndex === 22 || edgeIndex === 48) {
                        let tName = edgeIndex === 22 ? 'CARBON TAX' : 'TRADE DEFICIT';
                        boardData[i] = { type: 'tax', spaceIdx: i, name: tName, amount: 1500, detail: `Mandatory global levy of $1,500B upon arrival.` };
                    }
                } else {
                    if (countryIndex < COUNTRY_DATA.length) {
                        let parts = COUNTRY_DATA[countryIndex].split('|');
                        let groupIndex = Math.floor(countryIndex / 8);
                        let baseGdp = parseFloat(parts[3]) || 1;
                        let pop = parseFloat(parts[2]) || 1;
                        let land = parseFloat(parts[4]) || 1;
                        let isWar = parseInt(parts[10]) === 1;
                        let iso2 = parts[7].trim().toLowerCase();
                        
                        boardData[i] = {
                            type: 'property',
                            spaceIdx: i,
                            id: countryIndex,
                            name: parts[0],
                            flag: parts[1],
                            iso: iso2,
                            group: REGIONS[groupIndex],
                            price: Math.max(100, Math.floor((Math.sqrt(baseGdp) * 15) + (land * 0.01) + (pop * 0.2))),
                            owner: null,
                            turnsOwned: 0,
                            gdp: 0,
                            pop: pop,
                            baseGdp: baseGdp,
                            land: land,
                            leader: parts[5] || "Unknown",
                            industry: Math.floor(Math.random() * 20) + (baseGdp > 1000 ? 40 : 0), 
                            stability: Math.max(15, Math.round(100 - (parseInt(parts[8]) * 0.4) - (parseInt(parts[9]) * 0.4) - (isWar ? 25 : 0))), 
                            corruption: parseInt(parts[8]) || 0,
                            crime: parseInt(parts[9]) || 0,
                            ideology: parts[6],
                            bloc: getGeopolitics(parts[0]),
                            resources: assignResources(parts[0], baseGdp, groupIndex + 1),
                            state: isWar ? 'WAR' : 'NORMAL', 
                            recoveryTurns: 0,
                            upgradesThisTurn: 0,
                            polLevel: 0,
                            corLevel: 0,
                            propLevel: 0,
                            indLevel: 0
                        };

                        const iso3 = ISO2_TO_3[iso2];
                        if (iso3 && ISO3_TO_SPACE_IDX[iso3] === undefined) {
                            ISO3_TO_SPACE_IDX[iso3] = i;
                        }
                        countryIndex++;
                    } else {
                        boardData[i] = { type: 'tax', spaceIdx: i, name: 'LOCAL TARIFF', amount: 1000, detail: 'Border customs levy of $1,000B.' };
                    }
                }
            }
        }

        function getGridCoords(index) {
            if (index === 0) return { r: BOARD_SIZE, c: BOARD_SIZE };
            if (index < 60) return { r: BOARD_SIZE, c: BOARD_SIZE - index };
            if (index === 60) return { r: BOARD_SIZE, c: 1 };
            if (index < 120) return { r: BOARD_SIZE - (index - 60), c: 1 };
            if (index === 120) return { r: 1, c: 1 };
            if (index < 180) return { r: 1, c: 1 + (index - 120) };
            if (index === 180) return { r: 1, c: BOARD_SIZE };
            if (index < 240) return { r: 1 + (index - 180), c: BOARD_SIZE };
            return { r: 1, c: 1 };
        }

        function renderSpaceStatusBadge(space) {
            if (!space || space.type !== 'property') return '';
            let icons = [];
            if (space.gdp > 0) icons.push(`<span class="text-emerald-300">★${space.gdp}</span>`);
            if (space.state === 'WAR') icons.push(`🔥`);
            else if (space.state === 'STRIKE') icons.push(`⚡`);
            else if (space.state === 'OCCUPIED') icons.push(`🛡️`);
            else if (space.state === 'RECOVERING') icons.push(`⏳`);
            if (icons.length === 0) return '';
            return `<div class="tile-badges text-[8px] font-bold leading-none mt-0.5 flex gap-1 justify-center">${icons.join('')}</div>`;
        }

        function refreshSpaceTile(spaceIdx) {
            const space = boardData[spaceIdx];
            const el = document.getElementById(`space-${spaceIdx}`);
            if (!el || !space) return;

            el.classList.remove('war-zone-glow', 'strike-glow');
            if (space.type === 'property') {
                if (space.state === 'WAR') el.classList.add('war-zone-glow');
                if (space.state === 'STRIKE') el.classList.add('strike-glow');

                const nameEl = el.querySelector('.space-name');
                if (nameEl) {
                    nameEl.className = `space-name ${space.state === 'WAR' ? 'text-red-400' : 'text-slate-100'}`;
                }
                const badgeWrap = el.querySelector('.tile-badge-slot');
                if (badgeWrap) badgeWrap.innerHTML = renderSpaceStatusBadge(space);
            }

            const overlay = document.getElementById(`owner-overlay-${spaceIdx}`);
            const marker = document.getElementById(`owner-marker-${spaceIdx}`);
            if (space.owner !== null) {
                const owner = players.find(p => p.id === space.owner);
                if (owner && overlay && marker) {
                    overlay.style.backgroundColor = owner.color;
                    marker.style.backgroundColor = owner.color;
                    marker.classList.remove('hidden');
                }
            } else if (overlay && marker) {
                overlay.style.backgroundColor = 'transparent';
                marker.classList.add('hidden');
            }
        }

        function renderBoard() {
            const boardEl = document.getElementById('board');
            let globalPop = 0;
            let globalEcon = 0;
            
            boardEl.innerHTML = `
                <div class="board-center relative">
                    <div class="radar-ring"></div>
                    <div class="radar-sweep"></div>
                    <svg id="world-map-svg" class="absolute inset-0 w-full h-full opacity-95"></svg>
                    
                    <div class="z-10 flex flex-col items-center justify-center text-center pointer-events-none select-none">
                        <div class="text-sky-400/80 font-mono-tech text-2xl md:text-4xl tracking-[0.5em] uppercase mb-4 font-bold">GLOBAL COMMAND NETWORK</div>
                        <h1 class="text-[90px] md:text-[150px] font-black text-slate-900/80 uppercase tracking-[0.22em] font-display drop-shadow-[0_0_40px_rgba(56,189,248,0.28)]" style="-webkit-text-stroke: 2.5px rgba(56,189,248,0.75);">GLOBAL</h1>
                        <h1 class="text-[90px] md:text-[150px] font-black text-slate-900/80 uppercase tracking-[0.22em] font-display drop-shadow-[0_0_40px_rgba(56,189,248,0.28)] -mt-10 md:-mt-20" style="-webkit-text-stroke: 2.5px rgba(56,189,248,0.75);">EMPIRES</h1>
                        <p class="text-sky-200 mt-8 font-mono-tech tracking-[0.22em] bg-slate-950/90 px-8 py-3.5 rounded-full border border-sky-500/40 z-20 shadow-[0_0_30px_rgba(0,0,0,0.85)] font-bold uppercase text-sm md:text-lg backdrop-blur-md">
                            Click Any Nation on Map or Board • Drag / Pinch to Navigate
                        </p>
                    </div>
                    
                    <div class="absolute bottom-14 md:bottom-24 flex gap-12 md:gap-24 font-mono-tech text-sm md:text-base text-slate-300 z-20 bg-slate-950/90 px-10 py-6 rounded-3xl border border-sky-500/30 backdrop-blur-xl shadow-[0_0_60px_rgba(0,0,0,0.9)] pointer-events-none">
                        <div class="text-center">
                            <div class="font-extrabold text-sky-400 text-3xl md:text-5xl mb-1" id="global-pop">0B</div>
                            <div class="uppercase tracking-widest text-xs text-slate-400">World Population</div>
                        </div>
                        <div class="text-center border-l border-slate-700 pl-12 md:pl-24">
                            <div class="font-extrabold text-emerald-400 text-3xl md:text-5xl mb-1" id="global-econ">$0T</div>
                            <div class="uppercase tracking-widest text-xs text-slate-400">Gross World Product</div>
                        </div>
                        <div class="text-center border-l border-slate-700 pl-12 md:pl-24">
                            <div class="font-extrabold text-amber-400 text-3xl md:text-5xl mb-1" id="global-claimed">0 / 192</div>
                            <div class="uppercase tracking-widest text-xs text-slate-400">Nations Annexed</div>
                        </div>
                    </div>
                </div>
            `;

            boardData.forEach((space, i) => {
                const coords = getGridCoords(i);
                const el = document.createElement('div');
                let oClass = '';
                if (coords.r === BOARD_SIZE && coords.c !== 1 && coords.c !== BOARD_SIZE) oClass = 'space-bottom-row';
                else if (coords.c === 1 && coords.r !== 1 && coords.r !== BOARD_SIZE) oClass = 'space-left-col';
                else if (coords.r === 1 && coords.c !== 1 && coords.c !== BOARD_SIZE) oClass = 'space-top-row';
                else if (coords.c === BOARD_SIZE && coords.r !== 1 && coords.r !== BOARD_SIZE) oClass = 'space-right-col';

                let bgGlow = '';
                if (space && space.type === 'property') {
                    if (space.state === 'WAR') bgGlow = 'war-zone-glow';
                    if (space.state === 'STRIKE') bgGlow = 'strike-glow';
                }

                el.className = `space ${oClass} ${bgGlow}`;
                el.style.gridRow = coords.r;
                el.style.gridColumn = coords.c;
                el.id = `space-${i}`;
                el.onclick = () => showIntel(i, false);

                if (space.type === 'property') {
                    globalPop += space.pop;
                    globalEcon += space.baseGdp;
                    el.innerHTML = `
                        <div class="color-bar" style="background-color: ${space.group.color}">${space.flag}</div>
                        <div class="space-content">
                            <div class="space-name ${space.state === 'WAR' ? 'text-red-400' : 'text-slate-100'}">${space.name}</div>
                            <div class="space-price">$${space.price}B</div>
                            <div class="tile-badge-slot">${renderSpaceStatusBadge(space)}</div>
                        </div>
                        <div id="owner-overlay-${i}" class="owner-overlay"></div>
                        <div id="owner-marker-${i}" class="owner-marker hidden"></div>
                    `;
                } else if (['go', 'jail', 'parking', 'gotojail'].includes(space.type)) {
                    const cornerIcons = { go: '🏛️', jail: '⛓️', parking: '🕊️', gotojail: '🚫' };
                    el.className += ' corner-space text-white';
                    el.innerHTML = `
                        <div class="text-xl mb-0.5">${cornerIcons[space.type]}</div>
                        <div class="leading-tight text-sky-300">${space.name}</div>
                        <div class="text-[8px] text-slate-300 mt-0.5 font-sans font-bold">${space.desc || ''}</div>
                    `;
                } else {
                    let contentHtml = '';
                    if (space.type === 'airport') {
                        contentHtml = createAirportBadgeSVG(space.code, space.accentColor);
                    } else {
                        let icon = space.type === 'chance' ? '🌍' : '💸';
                        contentHtml = `<div class="text-2xl mb-0.5">${icon}</div>`;
                    }
                    
                    let color = space.type === 'tax' ? 'text-rose-400' : (space.type === 'airport' ? 'text-sky-300' : 'text-indigo-300');
                    el.innerHTML = `
                        <div class="space-content">
                            ${contentHtml}
                            <div class="space-name ${color}">${space.name}</div>
                            ${space.price || space.amount ? `<div class="space-price">$${space.price || space.amount}B</div>` : ''}
                        </div>
                        <div id="owner-overlay-${i}" class="owner-overlay"></div>
                        <div id="owner-marker-${i}" class="owner-marker hidden"></div>
                    `;
                }
                boardEl.appendChild(el);
            });

            document.getElementById('global-pop').innerText = (globalPop / 1000).toFixed(2) + 'B';
            document.getElementById('global-econ').innerText = '$' + (globalEcon / 1000).toFixed(2) + 'T';
            updateClaimedCounter();
            initMap();
        }

        function updateClaimedCounter() {
            const totalProps = boardData.filter(s => s && s.type === 'property').length;
            const ownedProps = boardData.filter(s => s && s.type === 'property' && s.owner !== null).length;
            const el = document.getElementById('global-claimed');
            if (el) el.innerText = `${ownedProps} / ${totalProps}`;
        }

        function spawnBoardFloater(spaceIdx, text, colorHex = '#34d399') {
            const coords = getGridCoords(spaceIdx);
            const left = (coords.c - 0.5) * CELL_PX;
            const top = (coords.r - 0.5) * CELL_PX;
            const div = document.createElement('div');
            div.className = 'board-floater';
            div.style.left = `${left}px`;
            div.style.top = `${top}px`;
            div.style.color = colorHex;
            div.innerText = text;
            document.getElementById('board').appendChild(div);
            setTimeout(() => div.remove(), 1650);
        }

        /* ============================================================================
           CAMERA PAN, WHEEL ZOOM & MULTI-TOUCH PINCH ENGINE
           ============================================================================ */
        const boardWrapper = document.getElementById('board-wrapper');
        const boardEl = document.getElementById('board');
        let scale = window.innerWidth < 768 ? 0.11 : 0.19; 
        let isDragging = false;
        let startX = 0, startY = 0;
        let translateX = 0, translateY = 0;
        let initialPinchDist = null;
        let initialPinchScale = scale;

        function updateTransform() {
            boardEl.style.transform = `translate(${translateX}px, ${translateY}px) scale(${scale})`;
            if (scale < 0.24) boardEl.classList.add('zoomed-out');
            else boardEl.classList.remove('zoomed-out');
        }

        function adjustZoom(delta) {
            const cx = window.innerWidth / 2;
            const cy = window.innerHeight / 2;
            const newScale = Math.max(0.06, Math.min(1.4, scale + delta));
            translateX = cx - (cx - translateX) * (newScale / scale);
            translateY = cy - (cy - translateY) * (newScale / scale);
            scale = newScale;
            updateTransform();
        }

        function centerCamera() {
            const boardPx = BOARD_SIZE * CELL_PX;
            scale = Math.min(window.innerWidth, window.innerHeight - 100) / (boardPx * 1.06);
            translateX = (window.innerWidth - boardPx * scale) / 2;
            translateY = ((window.innerHeight - 90) - boardPx * scale) / 2;
            updateTransform();
        }
        
        function centerOnIndex(index, zoomInIfFar = false) {
            if (zoomInIfFar && scale < 0.34) {
                scale = 0.42;
            }
            const coords = getGridCoords(index);
            const centerX = (coords.c - 0.5) * CELL_PX;
            const centerY = (coords.r - 0.5) * CELL_PX;
            const rect = boardWrapper.getBoundingClientRect();
            translateX = (rect.width / 2) - (centerX * scale);
            translateY = ((rect.height - 80) / 2) - (centerY * scale);
            updateTransform();
        }

        function centerOnActivePlayer() {
            const p = players[currentTurn];
            if (p) centerOnIndex(p.pos, true);
        }

        // Mouse Pan & Zoom
        boardWrapper.addEventListener('mousedown', (e) => {
            if (e.button !== 0 || e.target.closest('.glass-panel') || e.target.closest('#card-scene-container')) return;
            isDragging = true;
            startX = e.clientX - translateX;
            startY = e.clientY - translateY;
            boardWrapper.style.cursor = 'grabbing';
        });
        window.addEventListener('mousemove', (e) => {
            if (!isDragging) return;
            translateX = e.clientX - startX;
            translateY = e.clientY - startY;
            updateTransform();
        });
        window.addEventListener('mouseup', () => {
            isDragging = false;
            boardWrapper.style.cursor = 'grab';
        });
        
        boardWrapper.addEventListener('wheel', (e) => {
            if (e.target.closest('.glass-panel') || e.target.closest('#card-scene-container')) return;
            e.preventDefault();
            const delta = -e.deltaY * 0.001;
            let newScale = Math.max(0.06, Math.min(scale * (1 + delta), 1.4));
            translateX = e.clientX - (e.clientX - translateX) * (newScale / scale);
            translateY = e.clientY - (e.clientY - translateY) * (newScale / scale);
            scale = newScale;
            updateTransform();
        }, { passive: false });

        // Touch Pan & Pinch-to-Zoom
        boardWrapper.addEventListener('touchstart', (e) => {
            if (e.target.closest('.glass-panel') || e.target.closest('#card-scene-container')) return;
            if (e.touches.length === 1) {
                isDragging = true;
                startX = e.touches[0].clientX - translateX;
                startY = e.touches[0].clientY - translateY;
            } else if (e.touches.length === 2) {
                isDragging = false;
                const dx = e.touches[0].clientX - e.touches[1].clientX;
                const dy = e.touches[0].clientY - e.touches[1].clientY;
                initialPinchDist = Math.hypot(dx, dy);
                initialPinchScale = scale;
            }
        }, { passive: true });

        boardWrapper.addEventListener('touchmove', (e) => {
            if (e.touches.length === 1 && isDragging) {
                translateX = e.touches[0].clientX - startX;
                translateY = e.touches[0].clientY - startY;
                updateTransform();
            } else if (e.touches.length === 2 && initialPinchDist) {
                e.preventDefault();
                const dx = e.touches[0].clientX - e.touches[1].clientX;
                const dy = e.touches[0].clientY - e.touches[1].clientY;
                const dist = Math.hypot(dx, dy);
                const midX = (e.touches[0].clientX + e.touches[1].clientX) / 2;
                const midY = (e.touches[0].clientY + e.touches[1].clientY) / 2;
                const newScale = Math.max(0.06, Math.min(1.4, initialPinchScale * (dist / initialPinchDist)));
                translateX = midX - (midX - translateX) * (newScale / scale);
                translateY = midY - (midY - translateY) * (newScale / scale);
                scale = newScale;
                updateTransform();
            }
        }, { passive: false });

        boardWrapper.addEventListener('touchend', () => {
            isDragging = false;
            initialPinchDist = null;
        });

        /* ============================================================================
           MATCH INITIALIZATION
           ============================================================================ */
        const P_COLORS = ['#3b82f6', '#ef4444', '#10b981', '#f59e0b', '#a855f7', '#ec4899', '#14b8a6', '#f97316'];
        const BOT_TRAITS = ['CAPITALIST', 'DICTATOR', 'EXPANSIONIST', 'BUREAUCRAT', 'DIPLOMAT', 'OLIGARCH', 'NATIONALIST', 'TECHNOCRAT'];

        document.getElementById('btn-start-game').onclick = () => {
            let h = parseInt(inputHumans.value);
            let b = parseInt(inputBots.value);
            if (h + b < 2 || h + b > 8) return;

            const startMoney = parseInt(document.getElementById('input-treasury').value) || 50000;
            botWaitTime = parseInt(document.getElementById('input-speed').value) || 450;
            speedMode = botWaitTime === 900 ? 1 : (botWaitTime === 450 ? 2 : 4);
            document.getElementById('btn-speed').innerText = `${speedMode}x`;

            initializeBoardData();
            renderBoard();
            let availableTraits = [...BOT_TRAITS].sort(() => Math.random() - 0.5);

            for (let i = 0; i < h; i++) {
                players.push({
                    id: i, name: `Commander ${i + 1}`, isBot: false, color: P_COLORS[i],
                    money: startMoney, pos: 0, inJail: false, jailTurns: 0, score: startMoney,
                    inventory: {}, bloc: i % 2 === 0 ? 'WEST' : 'EAST', tradeQueue: [], incomingTrades: []
                });
            }
            for (let i = 0; i < b; i++) {
                let tr = availableTraits.pop() || 'BALANCED';
                players.push({
                    id: h + i, name: `AI ${tr}`, isBot: true, trait: tr, color: P_COLORS[h + i],
                    money: startMoney, pos: 0, inJail: false, jailTurns: 0, score: startMoney,
                    inventory: {}, bloc: (h + i) % 2 === 0 ? 'WEST' : 'EAST', tradeQueue: [], incomingTrades: []
                });
            }

            players.forEach(p => {
                const wrap = document.createElement('div');
                wrap.id = `token-wrap-${p.id}`;
                wrap.className = 'token-wrapper';
                const inner = document.createElement('div');
                inner.id = `token-inner-${p.id}`;
                inner.className = 'token-inner';
                inner.style.backgroundColor = p.color;
                inner.innerHTML = `<span>${p.id + 1}</span><div id="token-ring-${p.id}" class="token-active-ring hidden"></div>`;
                wrap.appendChild(inner);
                boardEl.appendChild(wrap);
            });

            document.getElementById('setup-screen').classList.add('hidden');
            SoundFX.coin();
            centerCamera();
            updateTokenPositions();
            
            worldNews("GLOBAL MARKET OPEN", `World simulation initiated with $${startMoney.toLocaleString()}B treasury per superpower.`, 'good');
            startGameLoop();
        };

        /* ============================================================================
           ECONOMICS & SCORING
           ============================================================================ */
        function calculateNetYield(space) {
            if (!space) return 0;
            if (space.type === 'airport') return space.baseFee;
            if (space.state === 'RECOVERING' || space.state === 'WAR' || space.state === 'STRIKE') return 0;
            let gross = Math.floor(Math.sqrt(space.baseGdp) * 2.5 * (1 + (space.gdp * 0.14)) * (1 + (space.industry / 250)));
            gross = Math.max(15, gross); 
            let maintenance = (gross * (space.corruption / 100)) + (space.state === 'OCCUPIED' ? gross * 0.5 : 0);
            return Math.floor(gross - maintenance);
        }

        function calculateTariffPercent(space) {
            if (space.state === 'WAR' || space.state === 'RECOVERING' || space.state === 'STRIKE') return 0;
            let pct = 0.02 + (space.gdp * 0.02) + ((space.industry / 100) * 0.05);
            if (space.state === 'OCCUPIED') pct *= 0.5;
            pct *= (space.stability / 100);
            return Math.min(0.20, pct);
        }

        function getPlayerAirportsCount(playerId) {
            return boardData.filter(s => s && s.owner === playerId && s.type === 'airport').length;
        }

        function calculateScore() {
            players.forEach(p => {
                if (p.money < 0) { p.score = -1; return; }
                let propValue = 0;
                boardData.forEach(s => {
                    if (!s) return;
                    if (s.owner === p.id && s.type === 'property') {
                        let val = s.price + (s.price * s.gdp * 0.5) + (s.industry * 15);
                        val *= (s.stability / 100);
                        if (s.state === 'WAR' || s.state === 'RECOVERING') val *= 0.4;
                        propValue += val;
                    } else if (s.owner === p.id && s.type === 'airport') {
                        propValue += s.price;
                    }
                });
                p.score = p.money + Math.floor(propValue);
            });
        }

        function updateSidebar() {
            calculateScore();
            const container = document.getElementById('players-container');
            container.innerHTML = '';
            let sorted = [...players].sort((a, b) => b.score - a.score);
            
            sorted.forEach((p, rankIndex) => {
                if (p.money < 0) return; 
                const isActive = p.id === currentTurn;
                const territoryCount = boardData.filter(s => s && s.owner === p.id).length;
                let rankColor = rankIndex === 0 ? 'text-yellow-400' : (rankIndex === 1 ? 'text-slate-300' : (rankIndex === 2 ? 'text-amber-500' : 'text-slate-500'));
                
                container.innerHTML += `
                    <div onclick="centerOnIndex(${p.pos}, true)" class="cursor-pointer p-2.5 md:p-3 rounded-xl border transition-all ${isActive ? 'bg-slate-800/95 border-sky-400 shadow-[0_0_18px_rgba(56,189,248,0.35)]' : 'bg-slate-900/90 border-slate-700/80 hover:border-slate-500'}">
                        <div class="flex justify-between items-center gap-2">
                            <div class="flex items-center gap-2.5 min-w-0">
                                <div class="font-black text-base ${rankColor} w-4 text-center shrink-0">#${rankIndex + 1}</div>
                                <div class="w-4 h-4 rounded-full shadow flex items-center justify-center text-[9px] font-black border border-white/70 shrink-0" style="background-color: ${p.color}">${p.id + 1}</div>
                                <div class="min-w-0">
                                    <div class="font-bold text-xs ${isActive ? 'text-white' : 'text-slate-300'} truncate">${p.name} ${p.inJail ? '⛓️' : ''}</div>
                                    <div class="text-[8px] ${p.isBot ? 'text-slate-400' : 'text-sky-400'} uppercase font-bold tracking-wider">
                                        ${p.isBot ? p.trait : 'Human'} • ${territoryCount} Terr
                                    </div>
                                </div>
                            </div>
                            <div class="text-right shrink-0">
                                <div class="font-mono-tech text-emerald-400 font-bold text-xs bg-emerald-950/70 px-1.5 py-0.5 rounded border border-emerald-800/70">$${p.money.toLocaleString()}B</div>
                                <div class="text-[8px] text-slate-400 mt-0.5 uppercase font-mono-tech">NW $${p.score.toLocaleString()}B</div>
                            </div>
                        </div>
                    </div>
                `;
            });
        }

        let turnCounter = 1;
        function worldNews(title, details, type = 'info') {
            const list = document.getElementById('news-list');
            const item = document.createElement('div');
            let color = type === 'crit' ? 'text-red-400' : (type === 'warn' ? 'text-orange-400' : (type === 'good' ? 'text-emerald-400' : 'text-sky-300'));
            let border = type === 'crit' ? 'border-red-900/60 bg-red-950/30' : (type === 'warn' ? 'border-orange-900/60 bg-orange-950/30' : (type === 'good' ? 'border-emerald-900/60 bg-emerald-950/30' : 'border-slate-700 bg-slate-800/50'));
            
            item.className = `p-2.5 rounded-xl border ${border} shadow-sm news-item-new shrink-0`;
            item.innerHTML = `
                <div class="flex justify-between items-start mb-1 border-b border-white/10 pb-1">
                    <span class="font-black text-[10px] uppercase tracking-widest ${color}">${title}</span>
                    <span class="text-[9px] text-slate-400 font-mono-tech bg-slate-950 px-1.5 py-0.5 rounded">T${turnCounter}</span>
                </div>
                <div class="text-[11px] text-slate-200 font-medium leading-snug">${details}</div>
            `;
            list.prepend(item);
            if (list.children.length > 35) list.lastChild.remove();
            
            const btn = document.getElementById('btn-news');
            if (btn && document.getElementById('news-panel').classList.contains('opacity-0')) {
                btn.classList.add('animate-pulse', 'border-emerald-400');
                setTimeout(() => btn.classList.remove('animate-pulse', 'border-emerald-400'), 2400);
            }
        }

        /* ============================================================================
           TACTICAL INTEL PANEL (SUPPORTS NATIONS, AIRPORTS & SPECIAL SPACES)
           ============================================================================ */
        function closeIntel() {
            if (inspectingIndex !== null) {
                const prevEl = document.getElementById(`space-${inspectingIndex}`);
                if (prevEl) prevEl.classList.remove('selected-space');
            }
            inspectingIndex = null;
            document.getElementById('intel-panel').classList.add('translate-x-[120%]');
        }
        
        function showIntel(index, shouldPan = false) {
            const panel = document.getElementById('intel-panel');
            if (inspectingIndex !== null && inspectingIndex !== index) {
                const prevEl = document.getElementById(`space-${inspectingIndex}`);
                if (prevEl) prevEl.classList.remove('selected-space');
            }

            inspectingIndex = index;
            const spaceEl = document.getElementById(`space-${index}`);
            if (spaceEl) spaceEl.classList.add('selected-space');
            if (shouldPan) centerOnIndex(index, true);

            const space = boardData[index];
            if (!space) return;
            panel.classList.remove('translate-x-[120%]');

            const flagImg = document.getElementById('intel-flag-img');
            const flagEmoji = document.getElementById('intel-flag');
            const propDetails = document.getElementById('intel-property-details');
            const specDetails = document.getElementById('intel-special-details');

            ['war', 'occupied', 'strike', 'recovering'].forEach(b => document.getElementById(`intel-${b}-banner`).classList.add('hidden'));
            panel.classList.remove('border-red-600', 'border-amber-600', 'border-orange-600');

            if (space.type !== 'property') {
                propDetails.classList.add('hidden');
                specDetails.classList.remove('hidden');
                flagImg.classList.add('hidden');
                flagEmoji.classList.remove('hidden');

                const typeIcons = { airport: '✈️', go: '🏛️', jail: '⛓️', parking: '🕊️', gotojail: '🚫', chance: '🌍', tax: '💸' };
                flagEmoji.innerText = typeIcons[space.type] || '🌐';
                document.getElementById('intel-name').innerText = space.name;
                document.getElementById('intel-ideo').innerText = space.type.toUpperCase();
                document.getElementById('intel-ideo').className = 'ideology-badge ideo-dem';
                document.getElementById('intel-bg-glow').style.backgroundColor = space.accentColor || '#0284c7';

                if (space.type === 'airport') {
                    const ownerObj = space.owner !== null ? players.find(p => p.id === space.owner) : null;
                    const hubCount = ownerObj ? getPlayerAirportsCount(ownerObj.id) : 1;
                    document.getElementById('intel-price').innerText = `Hub: $${space.price}B`;
                    document.getElementById('intel-special-desc').innerText = `${space.trait}. Reduces global market export tariffs by 2% per hub owned and charges scaling transit fees to visitors.`;
                    document.getElementById('intel-special-stats').innerHTML = `
                        <div class="flex justify-between text-xs"><span class="text-slate-400">Operator:</span><span class="font-bold text-white">${ownerObj ? ownerObj.name : 'Unclaimed'}</span></div>
                        <div class="flex justify-between text-xs"><span class="text-slate-400">Base Passive Yield:</span><span class="font-mono-tech text-emerald-400 font-bold">+$${space.baseFee}B / turn</span></div>
                        <div class="flex justify-between text-xs"><span class="text-slate-400">Landing Transit Fee:</span><span class="font-mono-tech text-rose-400 font-bold">$${space.baseFee * Math.max(1, hubCount)}B</span></div>
                    `;
                } else {
                    document.getElementById('intel-price').innerText = space.amount ? `Levy: $${space.amount}B` : 'Special Sector';
                    document.getElementById('intel-special-desc').innerText = space.detail || space.desc || 'Strategic board sector.';
                    document.getElementById('intel-special-stats').innerHTML = `
                        <div class="flex justify-between text-xs"><span class="text-slate-400">Sector Coordinate:</span><span class="font-mono-tech text-sky-300 font-bold">#${index} / 240</span></div>
                    `;
                }
                document.getElementById('intel-actions').innerHTML = '';
                return;
            }

            // Standard Country Intel
            propDetails.classList.remove('hidden');
            specDetails.classList.add('hidden');

            if (space.iso && space.iso.length === 2) {
                flagImg.src = `https://flagcdn.com/w80/${space.iso}.png`;
                flagImg.classList.remove('hidden');
                flagEmoji.classList.add('hidden');
            } else {
                flagImg.classList.add('hidden');
                flagEmoji.classList.remove('hidden');
                flagEmoji.innerText = space.flag;
            }

            document.getElementById('intel-name').innerText = space.name;
            document.getElementById('intel-price').innerText = `Value: $${space.price}B`;
            
            let ideoClass = space.ideology === 'Democracy' ? 'ideo-dem' : (space.ideology === 'Autocracy' ? 'ideo-aut' : (space.ideology === 'Communism' ? 'ideo-com' : (space.ideology === 'Anarchy' ? 'ideo-ana' : 'ideo-oli')));
            document.getElementById('intel-ideo').innerText = space.ideology;
            document.getElementById('intel-ideo').className = `ideology-badge ${ideoClass}`;
            document.getElementById('intel-bg-glow').style.backgroundColor = space.group.color;

            if (space.state === 'WAR') { document.getElementById('intel-war-banner').classList.remove('hidden'); panel.classList.add('border-red-600'); } 
            else if (space.state === 'OCCUPIED') { document.getElementById('intel-occupied-banner').classList.remove('hidden'); panel.classList.add('border-amber-600'); } 
            else if (space.state === 'STRIKE') { document.getElementById('intel-strike-banner').classList.remove('hidden'); panel.classList.add('border-orange-600'); } 
            else if (space.state === 'RECOVERING') { document.getElementById('intel-recovering-banner').innerText = `⏳ RECOVERING (${space.recoveryTurns} TURNS) ⏳`; document.getElementById('intel-recovering-banner').classList.remove('hidden'); }

            let ownerObj = space.owner !== null ? players.find(p => p.id === space.owner) : null;
            document.getElementById('intel-owner').innerHTML = ownerObj ? `${ownerObj.name} <div class="w-3 h-3 rounded-full border border-white/60" style="background-color: ${ownerObj.color}"></div>` : `Independent <div class="w-3 h-3 rounded-full bg-slate-600"></div>`;
            document.getElementById('intel-leader').innerText = space.leader || 'Unknown';

            document.getElementById('intel-net-yield').innerText = `$${calculateNetYield(space)}B`;
            document.getElementById('intel-rent-percent').innerText = `${(calculateTariffPercent(space) * 100).toFixed(1)}%`;

            const resContainer = document.getElementById('intel-resources');
            resContainer.innerHTML = '';
            if (space.resources.length === 0) resContainer.innerHTML = '<span class="text-[10px] text-slate-500">None.</span>';
            space.resources.forEach(r => {
                resContainer.innerHTML += `<div class="resource-icon" title="${RESOURCE_TYPES[r].name}">${RESOURCE_TYPES[r].icon}<span class="resource-count">+1</span></div>`;
            });
            
            if (space.gdp < 1 && space.resources.length > 0) {
                resContainer.innerHTML += `<div class="text-[9px] text-amber-400 font-bold block w-full mt-1">Build Basic Trade (GDP Lv1) to extract resources</div>`;
            }

            document.getElementById('intel-gdp-val').innerText = `Lvl ${space.gdp}`;
            const gdpDots = document.getElementById('intel-gdp-dots').children;
            for (let i = 0; i < 5; i++) {
                gdpDots[i].className = `flex-1 rounded-sm ${i < space.gdp ? 'bg-emerald-400 shadow-[0_0_8px_#10b981]' : 'bg-slate-700'}`;
            }

            document.getElementById('intel-ind-val').innerText = `${space.industry}%`;
            document.getElementById('intel-ind-bar').style.width = `${space.industry}%`;
            document.getElementById('intel-stab-val').innerText = `${space.stability}%`;
            document.getElementById('intel-stab-bar').style.width = `${space.stability}%`;
            document.getElementById('intel-stab-bar').className = `stat-bar ${space.stability > 70 ? 'bg-purple-500' : (space.stability > 30 ? 'bg-orange-500' : 'bg-red-500 animate-pulse')}`;
            document.getElementById('intel-cor-val').innerText = `${space.corruption}%`;
            document.getElementById('intel-cor-bar').style.width = `${space.corruption}%`;
            document.getElementById('intel-cri-val').innerText = `${space.crime}%`;
            document.getElementById('intel-cri-bar').style.width = `${space.crime}%`;
            
            updateIntelActions(space);
        }

        function updateIntelActions(space) {
            const container = document.getElementById('intel-actions');
            container.innerHTML = '';
            const apOverlay = document.getElementById('action-points-overlay');
            const p = players[currentTurn];
            if (!p) return;
            
            const maxActions = p.isBot ? 1 : 2; 
            const canAct = !p.isBot && p.id === currentTurn && gameState === 'AWAITING_ROLL';

            if (!canAct) {
                apOverlay.classList.add('hidden');
                container.innerHTML = `<div class="text-[9px] text-center text-slate-500 font-bold uppercase tracking-widest py-1.5">Enact policies during your pre-roll phase.</div>`;
                return;
            }

            if (space.owner === p.id) {
                apOverlay.classList.remove('hidden');
                document.getElementById('intel-ap').innerText = `${maxActions - upgradesThisTurn}/${maxActions}`;
                document.getElementById('intel-ap').className = upgradesThisTurn >= maxActions ? 'text-red-400 font-mono-tech' : 'text-white font-mono-tech';

                let inv = p.inventory;
                let hasFunds = (cost) => p.money >= cost;
                let hasBasicTrade = space.gdp >= 1;

                if (space.state === 'WAR') {
                    container.appendChild(createIntelBtn(`Deploy Peacekeepers ($5,000B)`, 'amber', () => resolveState(p, space, 'WAR', 5000), `Halts active warfare & transitions to Military Occupation.`, !hasFunds(5000)));
                    return;
                } else if (space.state === 'STRIKE') {
                    container.appendChild(createIntelBtn(`Negotiate Demands ($2,000B)`, 'orange', () => resolveState(p, space, 'STRIKE', 2000), `Ends labor strikes & boosts Stability +30%.`, !hasFunds(2000)));
                    return;
                } else if (space.state === 'OCCUPIED') {
                    if (space.stability >= 60) {
                        container.appendChild(createIntelBtn(`Demilitarize State ($2,000B)`, 'emerald', () => resolveState(p, space, 'OCCUPIED', 2000), `Restores full sovereignty & 100% economic yield.`, !hasFunds(2000)));
                    } else {
                        container.innerHTML += `<div class="text-[9px] text-amber-300 text-center font-bold uppercase border border-amber-800/80 rounded p-1 bg-amber-950/40">Requires 60% Stability to Demilitarize</div>`;
                        if (space.propLevel < 3) {
                            container.appendChild(createIntelBtn(`Emergency Relief ($1,000B)`, 'purple', () => execUpgrade(p, space, 'stability', 1000, space.propLevel + 1), `Boosts Stability by +20% to end occupation.`, !hasFunds(1000)));
                        }
                    }
                    return;
                }

                // Economy Tech Tree
                let gdpCost = Math.floor(space.price * (1 + (space.gdp * 0.8)));
                if (space.gdp === 0) container.appendChild(createIntelBtn(`Basic Trade ($${gdpCost}B)`, 'emerald', () => execUpgrade(p, space, 'gdp', gdpCost), `GDP Lv1: Boosts yield & unlocks resource extraction.`, !hasFunds(gdpCost)));
                else if (space.gdp === 1) container.appendChild(createIntelBtn(`Heavy Industry ($${gdpCost}B) [5 ⚙️]`, 'emerald', () => execUpgrade(p, space, 'gdp', gdpCost, null, {IRON:5}), `GDP Lv2: Boosts yield & +15% Industry. Consumes 5 Iron.`, !hasFunds(gdpCost) || (inv['IRON']||0) < 5, !hasBasicTrade));
                else if (space.gdp === 2) container.appendChild(createIntelBtn(`Global Hub ($${gdpCost}B) [5 🛢️ 5 🏗️]`, 'emerald', () => execUpgrade(p, space, 'gdp', gdpCost, null, {OIL:5, STEEL:5}), `GDP Lv3: Boosts yield & tariffs. Consumes 5 Oil & 5 Steel.`, !hasFunds(gdpCost) || (inv['OIL']||0) < 5 || (inv['STEEL']||0) < 5, !hasBasicTrade));
                else if (space.gdp === 3) container.appendChild(createIntelBtn(`High-Tech Econ ($${gdpCost}B) [5 💻 5 🪨]`, 'emerald', () => execUpgrade(p, space, 'gdp', gdpCost, null, {TECH:5, RARE_EARTH:5}), `GDP Lv4: Major yield surge. Consumes 5 Tech & 5 Rare Earths.`, !hasFunds(gdpCost) || (inv['TECH']||0) < 5 || (inv['RARE_EARTH']||0) < 5, !hasBasicTrade));
                else if (space.gdp === 4) container.appendChild(createIntelBtn(`Supreme Economy ($${gdpCost}B) [5 🪙 10 💻]`, 'emerald', () => execUpgrade(p, space, 'gdp', gdpCost, null, {GOLD:5, TECH:10}), `GDP Lv5 Max: Requires 100% Stability, 5 Gold & 10 Tech.`, !hasFunds(gdpCost) || (inv['GOLD']||0) < 5 || (inv['TECH']||0) < 10 || space.stability < 100, !hasBasicTrade));

                // Crime Branch
                if (space.crime > 0) {
                    if (space.polLevel === 0) container.appendChild(createIntelBtn(`Local Patrols ($800B)`, 'red', () => execUpgrade(p, space, 'crime', 800, 1), `-15% Crime.`, !hasFunds(800)));
                    else if (space.polLevel === 1) container.appendChild(createIntelBtn(`Riot Police ($1,500B) [2 🏗️]`, 'red', () => execUpgrade(p, space, 'crime', 1500, 2, {STEEL:2}), `-30% Crime. Consumes 2 Steel.`, !hasFunds(1500) || (inv['STEEL']||0) < 2, !hasBasicTrade));
                    else if (space.polLevel === 2) container.appendChild(createIntelBtn(`Surveillance Grid ($3,000B) [5 💻]`, 'red', () => execUpgrade(p, space, 'crime', 3000, 3, {TECH:5}), `-50% Crime. Consumes 5 Tech.`, !hasFunds(3000) || (inv['TECH']||0) < 5, !hasBasicTrade));
                }

                // Stability Branch
                if (space.stability < 100) {
                    if (space.propLevel === 0) container.appendChild(createIntelBtn(`Civic Campaign ($500B)`, 'purple', () => execUpgrade(p, space, 'stability', 500, 1), `+20% Stability.`, !hasFunds(500)));
                    else if (space.propLevel === 1) container.appendChild(createIntelBtn(`Welfare Programs ($1,200B) [5 🌾]`, 'purple', () => execUpgrade(p, space, 'stability', 1200, 2, {AGRI:5}), `+30% Stability. Consumes 5 Agriculture.`, !hasFunds(1200) || (inv['AGRI']||0) < 5, !hasBasicTrade));
                    else if (space.propLevel === 2) container.appendChild(createIntelBtn(`Utopia Subsidies ($2,500B) [10 📦]`, 'purple', () => execUpgrade(p, space, 'stability', 2500, 3, {GOODS:10}), `+50% Stability. Consumes 10 Consumer Goods.`, !hasFunds(2500) || (inv['GOODS']||0) < 10, !hasBasicTrade));
                }
                
                // Anti-Corruption
                if (space.corruption > 0) {
                    if (space.corLevel === 0) container.appendChild(createIntelBtn(`Internal Audits ($1,000B)`, 'orange', () => execUpgrade(p, space, 'corruption', 1000, 1), `-20% Corruption.`, !hasFunds(1000)));
                    else if (space.corLevel === 1) container.appendChild(createIntelBtn(`Anti-Graft Bureau ($2,000B)`, 'orange', () => execUpgrade(p, space, 'corruption', 2000, 2), `-40% Corruption.`, !hasFunds(2000)));
                    else if (space.corLevel === 2) container.appendChild(createIntelBtn(`Digital Governance ($3,500B) [3 💻]`, 'orange', () => execUpgrade(p, space, 'corruption', 3500, 3, {TECH:3}), `-60% Corruption. Consumes 3 Tech.`, !hasFunds(3500) || (inv['TECH']||0) < 3, !hasBasicTrade));
                }
            } else {
                apOverlay.classList.add('hidden');
                container.innerHTML = `<div class="text-[9px] text-center text-slate-500 font-bold uppercase tracking-widest py-1.5">Territory outside your sovereignty.</div>`;
            }
        }

        function createIntelBtn(text, color, onClick, tooltip = '', isDisabled = false, reqBasicTrade = false) {
            let btn = document.createElement('button');
            const maxActions = players[currentTurn].isBot ? 1 : 2;
            let actMaxed = upgradesThisTurn >= maxActions;
            let blocked = actMaxed || isDisabled || reqBasicTrade;
            const styleClasses = BTN_STYLES[color] || BTN_STYLES.blue;
            
            btn.className = `w-full py-2 px-2.5 text-[10px] font-bold text-white rounded-lg transition-all shadow uppercase tracking-wider relative group flex justify-center items-center gap-1 border shrink-0 ${styleClasses} `;
            if (blocked) {
                btn.classList.add('opacity-40', 'cursor-not-allowed');
                btn.disabled = true;
            } else {
                btn.disabled = false;
            }
            
            let extraWarning = '';
            let lockIcon = blocked ? '🔒 ' : '';
            if (actMaxed) extraWarning = '<div class="text-amber-400 font-black uppercase mb-0.5">No Policy AP Remaining This Turn</div>';
            else if (reqBasicTrade) extraWarning = '<div class="text-red-400 font-black uppercase mb-0.5">Requires Basic Trade (GDP Lv1)</div>';
            else if (isDisabled) extraWarning = '<div class="text-red-400 font-black uppercase mb-0.5">Insufficient Funds or Stockpile</div>';

            btn.innerHTML = `${lockIcon}${text}
                <div class="upgrade-tooltip absolute bottom-full mb-1.5 left-1/2 -translate-x-1/2 w-56 bg-slate-950 border border-slate-600 text-slate-200 text-[10px] p-2 rounded-lg hidden group-hover:block shadow-2xl normal-case tracking-normal text-center">
                    ${extraWarning}
                    ${tooltip}
                </div>
            `;
            btn.onclick = onClick;
            return btn;
        }

        function execUpgrade(p, space, type, cost, tier, consumed = null) {
            const maxActions = p.isBot ? 1 : 2;
            if (upgradesThisTurn >= maxActions || p.money < cost) return;
            
            if (consumed) {
                if (space.gdp < 1) return;
                for (let k in consumed) {
                    if (!p.inventory[k] || p.inventory[k] < consumed[k]) return;
                    p.inventory[k] -= consumed[k];
                }
            }
            
            p.money -= cost;
            upgradesThisTurn++;
            space.upgradesThisTurn++;
            SoundFX.coin();
            
            if (space.upgradesThisTurn > 1) {
                space.stability = Math.max(0, space.stability - 25);
                worldNews("RAPID REFORM SHOCK", `Back-to-back decrees in ${space.name} caused civil unrest (−25% Stability).`, 'warn');
            }

            if (type === 'gdp') {
                space.gdp++;
                space.industry = Math.min(100, space.industry + 12);
                worldNews("INFRASTRUCTURE EXPANSION", `${p.name} upgraded ${space.name} to GDP Tier ${space.gdp}.`, 'good');
            }
            if (type === 'crime') {
                space.polLevel = tier;
                let drops = [15, 30, 50];
                space.crime = Math.max(0, space.crime - drops[tier - 1]);
                worldNews("LAW & ORDER", `${p.name} enacted Tier ${tier} Policing in ${space.name}.`, 'good');
            }
            if (type === 'stability') {
                space.propLevel = tier;
                let gains = [20, 30, 50];
                space.stability = Math.min(100, space.stability + gains[tier - 1]);
                worldNews("PUBLIC WELFARE", `${p.name} deployed Tier ${tier} Social Reforms in ${space.name}.`, 'good');
            }
            if (type === 'corruption') {
                space.corLevel = tier;
                let drops = [20, 40, 60];
                space.corruption = Math.max(0, space.corruption - drops[tier - 1]);
                worldNews("TRANSPARENCY ACT", `${p.name} enacted Tier ${tier} Anti-Corruption reforms in ${space.name}.`, 'good');
            }
            
            refreshSpaceTile(space.spaceIdx);
            updateSidebar();
            if (!p.isBot) showIntel(space.spaceIdx, false);
        }

        function resolveState(p, space, targetState, cost) {
            const maxActions = p.isBot ? 1 : 2;
            if (upgradesThisTurn >= maxActions || p.money < cost) return;
            p.money -= cost;
            upgradesThisTurn++;
            SoundFX.coin();
            
            if (targetState === 'WAR') {
                space.state = 'OCCUPIED';
                space.stability = 45;
                worldNews("PEACEKEEPERS DEPLOYED", `${p.name} halted hostilities in ${space.name}. Now under Military Occupation.`, 'good');
            } else if (targetState === 'OCCUPIED') {
                space.state = 'NORMAL';
                worldNews("SOVEREIGNTY RESTORED", `${p.name} lifted military occupation in ${space.name}.`, 'good');
            } else if (targetState === 'STRIKE') {
                space.state = 'NORMAL';
                space.stability = Math.min(100, space.stability + 30);
                worldNews("STRIKES RESOLVED", `${p.name} settled labor disputes in ${space.name}.`, 'good');
            }
            refreshSpaceTile(space.spaceIdx);
            updateSidebar();
            if (!p.isBot) showIntel(space.spaceIdx, false);
        }

        /* ============================================================================
           DYNAMIC WORLD SIMULATION (COUPS, WARS, STRIKES)
           ============================================================================ */
        const LEADER_TITLES = {
            'Anarchy': ['Warlord', 'General', 'Commander', 'Rebel Leader', 'Syndicate Boss'],
            'Autocracy': ['Supreme Leader', 'Chairman', 'President for Life', 'Marshal'],
            'Democracy': ['Prime Minister', 'President', 'Chancellor', 'Chief Minister'],
            'Oligarchy': ['Director', 'Emir', 'Magnate', 'Chancellor'],
            'Communism': ['Premier', 'General Secretary', 'Chairman', 'Comrade']
        };
        const LEADER_NAMES = ['Smith', 'Ivanov', 'Chen', 'Singh', 'Garcia', 'Silva', 'Müller', 'Kim', 'Ali', 'Okafor', 'Popov', 'Katz', 'Santos', 'Takahashi', 'Mensah', 'Novak', 'López', 'Kowalski', 'Smirnov', 'Wang'];

        function generateLeader(ideology) {
            return `${LEADER_TITLES[ideology][Math.floor(Math.random() * LEADER_TITLES[ideology].length)]} ${LEADER_NAMES[Math.floor(Math.random() * LEADER_NAMES.length)]}`;
        }

        function simulateWorldEvents() {
            let ownedProps = boardData.filter(s => s && s.type === 'property' && s.owner !== null && s.turnsOwned > 0); 
            if (ownedProps.length === 0) return;

            ownedProps.forEach(s => {
                if (s.crime > 65) s.stability -= 4;
                if (s.corruption > 75) s.stability -= 6;
                if (s.state === 'WAR') s.stability -= 12;
                if (s.state === 'OCCUPIED') s.stability -= 4; 
                
                if (s.stability > 80 && s.ideology === 'Democracy' && s.state === 'NORMAL') {
                    s.crime = Math.max(0, s.crime - 2);
                    s.corruption = Math.max(0, s.corruption - 2);
                }
                s.stability = Math.max(0, s.stability);

                if (s.stability === 0 && s.state !== 'RECOVERING') {
                    const oldP = players.find(x => x.id === s.owner);
                    let randType = Math.random();

                    if (randType < 0.4) { 
                        let financialHit = Math.floor(oldP.money * 0.20);
                        SoundFX.war();
                        worldNews("VIOLENT REVOLUTION!", `Regime collapsed in ${s.name}! ${oldP.name} lost control & $${financialHit.toLocaleString()}B in market panic!`, 'crit');
                        oldP.money -= financialHit;
                        s.owner = null;
                        s.gdp = Math.max(0, s.gdp - 2);
                        s.stability = 35;
                        s.ideology = IDEOLOGIES[Math.floor(Math.random() * IDEOLOGIES.length)];
                        s.leader = generateLeader(s.ideology);
                        s.state = 'RECOVERING';
                        s.recoveryTurns = 3;
                        s.turnsOwned = 0;
                        s.polLevel = 0; s.corLevel = 0; s.propLevel = 0;
                        
                        refreshSpaceTile(s.spaceIdx);
                        if (inspectingIndex === s.spaceIdx) showIntel(s.spaceIdx, false);
                        updateMapColors();
                        updateClaimedCounter();
                    } else if (randType < 0.7) { 
                        SoundFX.alert();
                        worldNews("PEACEFUL COUP", `Bloodless coup in ${s.name} ousted ${oldP.name}. Democratic transition underway.`, 'warn');
                        s.owner = null;
                        s.stability = 70;
                        s.ideology = 'Democracy';
                        s.leader = generateLeader(s.ideology);
                        s.state = 'NORMAL';
                        s.turnsOwned = 0;
                        
                        refreshSpaceTile(s.spaceIdx);
                        if (inspectingIndex === s.spaceIdx) showIntel(s.spaceIdx, false);
                        updateMapColors();
                        updateClaimedCounter();
                    } else if (s.state !== 'STRIKE') {
                        SoundFX.alert();
                        s.state = 'STRIKE';
                        worldNews("GENERAL STRIKE!", `Workers in ${s.name} halted all economic output!`, 'crit');
                        refreshSpaceTile(s.spaceIdx);
                        if (inspectingIndex === s.spaceIdx) showIntel(s.spaceIdx, false);
                    }
                } else if (s.stability < 28 && s.state === 'NORMAL' && Math.random() < 0.12) {
                    SoundFX.war();
                    s.state = 'WAR';
                    worldNews("CIVIL WAR ERUPTS!", `Armed conflict broke out in ${s.name}. Yield frozen.`, 'crit');
                    refreshSpaceTile(s.spaceIdx);
                    if (inspectingIndex === s.spaceIdx) showIntel(s.spaceIdx, false);
                }
            });
            updateSidebar();
        }

        /* ============================================================================
           AI STRATEGIC DECISION ENGINE
           ============================================================================ */
        function executeBotPreRollStrategy(bot) {
            const owned = boardData.filter(s => s && s.type === 'property' && s.owner === bot.id);
            if (owned.length === 0) return;

            // 1. Resolve crises if reserves allow
            const warZone = owned.find(s => s.state === 'WAR');
            if (warZone && bot.money > 14000) {
                resolveState(bot, warZone, 'WAR', 5000);
                return;
            }
            const strikeZone = owned.find(s => s.state === 'STRIKE');
            if (strikeZone && bot.money > 9000) {
                resolveState(bot, strikeZone, 'STRIKE', 2000);
                return;
            }
            const occupiedZone = owned.find(s => s.state === 'OCCUPIED' && s.stability >= 60);
            if (occupiedZone && bot.money > 9000) {
                resolveState(bot, occupiedZone, 'OCCUPIED', 2000);
                return;
            }

            // 2. Stabilize endangered high-value nations
            const unstable = owned.filter(s => s.state === 'NORMAL' && s.stability < 45 && s.propLevel === 0).sort((a, b) => b.price - a.price)[0];
            if (unstable && bot.money > 7000) {
                execUpgrade(bot, unstable, 'stability', 500, 1);
                return;
            }

            // 3. Develop Basic Trade (GDP Lv1) on top territories so resources flow
            const undeveloped = owned.filter(s => s.state === 'NORMAL' && s.gdp === 0).sort((a, b) => b.baseGdp - a.baseGdp)[0];
            if (undeveloped && bot.money > undeveloped.price + 6000) {
                execUpgrade(bot, undeveloped, 'gdp', undeveloped.price);
                return;
            }

            // 4. Sell surplus resources if cash buffer is getting tight
            if (bot.money < 8000) {
                for (let k in bot.inventory) {
                    if (bot.inventory[k] >= 3 && marketSellsThisTurn < 2) {
                        sellResource(k, RESOURCE_TYPES[k].basePrice);
                        break;
                    }
                }
            }
        }

        /* ============================================================================
           TOKEN MOVEMENT & TURN LOOP
           ============================================================================ */
        function updateTokenPositions() {
            players.forEach(p => {
                const wrap = document.getElementById(`token-wrap-${p.id}`);
                const ring = document.getElementById(`token-ring-${p.id}`);
                if (!wrap) return;
                if (p.money < 0) {
                    wrap.style.display = 'none';
                    return;
                }
                if (ring) {
                    if (p.id === currentTurn) ring.classList.remove('hidden');
                    else ring.classList.add('hidden');
                }
                const coords = getGridCoords(p.pos);
                const top = (coords.r - 1) * CELL_PX;
                const left = (coords.c - 1) * CELL_PX;
                const offsets = [{x:8, y:8}, {x:48, y:8}, {x:8, y:48}, {x:48, y:48}, {x:28, y:8}, {x:28, y:48}, {x:8, y:28}, {x:48, y:28}];
                const off = offsets[p.id % offsets.length];
                wrap.style.transform = `translate(${left + off.x}px, ${top + off.y}px)`;
            });
        }

        async function processIncomingTrades(p) {
            while (p.incomingTrades && p.incomingTrades.length > 0) {
                let trade = p.incomingTrades.shift();
                let fromP = players.find(x => x.id === trade.from);
                if (!fromP) continue;
                
                await new Promise(resolve => {
                    const acceptBtn = `<button onclick="resolveP2PTrade(true, ${p.id}, ${fromP.id}, '${trade.resource}', ${trade.offer});" class="w-full py-3 bg-emerald-600 hover:bg-emerald-500 text-white font-black text-base tracking-widest rounded-xl transition-all shadow active:scale-95 uppercase">ACCEPT DEAL</button>`;
                    const rejectBtn = `<button onclick="resolveP2PTrade(false, ${p.id}, ${fromP.id}, '${trade.resource}', ${trade.offer});" class="w-full py-3 bg-red-600 hover:bg-red-500 text-white font-black text-base tracking-widest rounded-xl transition-all shadow active:scale-95 uppercase">REJECT</button>`;
                    
                    document.getElementById('modal-icon').innerText = "🤝";
                    document.getElementById('modal-title').innerText = "Diplomatic Trade Offer";
                    document.getElementById('modal-desc').innerText = `${fromP.name} offers $${trade.offer}B for 1 ${RESOURCE_TYPES[trade.resource].name}.`;
                    document.getElementById('modal-buttons').innerHTML = acceptBtn + rejectBtn;
                    document.getElementById('modal-overlay').classList.remove('hidden');
                    
                    window.pendingTradeResolve = resolve;
                });
            }
        }

        window.resolveP2PTrade = function(accepted, targetId, fromId, resource, offer) {
            document.getElementById('modal-overlay').classList.add('hidden');
            let target = players.find(x => x.id === targetId);
            let fromP = players.find(x => x.id === fromId);
            
            if (accepted) {
                if (target.inventory[resource] >= 1) {
                    target.inventory[resource] -= 1;
                    target.money += offer;
                    fromP.tradeQueue.push({ resource: resource, from: target.name });
                    SoundFX.coin();
                    worldNews("TRADE ACCEPTED", `${target.name} sold 1 ${RESOURCE_TYPES[resource].name} to ${fromP.name} for $${offer}B.`, "good");
                } else {
                    fromP.money += offer;
                    worldNews("TRADE FAILED", `${target.name} lacked the resources to fulfill the deal with ${fromP.name}.`, "warn");
                }
            } else {
                fromP.money += offer;
                worldNews("TRADE REJECTED", `${target.name} declined ${fromP.name}'s offer for ${RESOURCE_TYPES[resource].name}.`, "crit");
            }
            
            updateSidebar();
            if (window.pendingTradeResolve) {
                let res = window.pendingTradeResolve;
                window.pendingTradeResolve = null;
                res();
            }
        };

        async function startGameLoop() {
            let activePlayers = players.filter(p => p.money >= 0);
            if (activePlayers.length <= 1) {
                const winner = activePlayers[0] || players[0];
                SoundFX.coin();
                showVictoryScreen(winner);
                return;
            }

            upgradesThisTurn = 0; 
            marketSellsThisTurn = 0;
            tradeRequestsThisTurn = 0;
            isProcessingTurn = false; 
            
            const p = players[currentTurn];
            document.getElementById('hud-turn-badge').innerText = `T${turnCounter}`;
            boardData.forEach(s => { if (s && s.type === 'property') s.upgradesThisTurn = 0; });
            
            if (!p.isBot && p.incomingTrades && p.incomingTrades.length > 0) {
                await processIncomingTrades(p);
            }

            if (p.tradeQueue.length > 0) {
                let arrived = p.tradeQueue.shift();
                p.inventory[arrived.resource] = (p.inventory[arrived.resource] || 0) + 1;
                worldNews("SHIPMENT ARRIVED", `${p.name} received 1 ${RESOURCE_TYPES[arrived.resource].name} from ${arrived.from}.`, 'good');
            }

            if (!p.inventory) p.inventory = {};
            
            if (!p.inJail) {
                let netSum = 0;
                boardData.forEach(s => {
                    if (!s || s.owner !== p.id) return;
                    if (s.type === 'airport') {
                        netSum += s.baseFee;
                    } else if (s.type === 'property') {
                        netSum += calculateNetYield(s);
                        if (s.state === 'NORMAL' && s.gdp >= 1) {
                            s.resources.forEach(r => p.inventory[r] = (p.inventory[r] || 0) + 1);
                        }
                        if (s.state === 'RECOVERING' && s.recoveryTurns > 0) {
                            s.recoveryTurns--;
                            if (s.recoveryTurns === 0) {
                                s.state = 'NORMAL';
                                refreshSpaceTile(s.spaceIdx);
                                worldNews("RECOVERY COMPLETE", `${s.name} is fully operational again.`, 'good');
                            }
                        }
                    }
                });
                
                if (netSum !== 0) {
                    p.money += netSum;
                    if (netSum > 0) spawnBoardFloater(p.pos, `+$${netSum.toLocaleString()}B`, '#34d399');
                    if (p.money < 0) {
                        let survived = processPayment(p, 0);
                        if (!survived) { endTurn(); return; } 
                    }
                }
            }

            updateTokenPositions();
            updateSidebar();
            if (autoFollow) centerOnIndex(p.pos, false);
            simulateWorldEvents();
            turnCounter++;

            if (p.isBot) {
                gameState = 'ANIMATING';
                setupUIForWait(`${p.name} executing strategic directives...`);
                executeBotPreRollStrategy(p);
                await sleep(botWaitTime);
                performRoll(); 
            } else {
                gameState = 'AWAITING_ROLL';
                setupUIForHumanRoll(p);
            }
        }

        function sleep(ms) { return new Promise(resolve => setTimeout(resolve, ms)); }

        function setupUIForWait(msg) {
            document.getElementById('btn-empire').classList.add('hidden'); 
            document.getElementById('btn-news').classList.add('hidden');
            document.getElementById('btn-trade').classList.add('hidden');
            document.getElementById('trade-panel').classList.add('hidden');
            document.getElementById('action-title').innerText = players[currentTurn].name;
            document.getElementById('action-title').style.color = players[currentTurn].color;
            document.getElementById('action-desc').innerText = msg;
            document.getElementById('main-action-buttons').innerHTML = '';
            if (inspectingIndex !== null) showIntel(inspectingIndex, false);
        }

        function setupUIForHumanRoll(p) {
            document.getElementById('btn-empire').classList.remove('hidden'); 
            document.getElementById('btn-news').classList.remove('hidden');
            document.getElementById('btn-trade').classList.remove('hidden');
            document.getElementById('action-title').innerText = `${p.name}`;
            document.getElementById('action-title').style.color = p.color;
            document.getElementById('action-desc').innerText = p.inJail
                ? `Detained under UN Sanctions (Turn ${p.jailTurns + 1}/3). Roll doubles or pay $500B waiver.`
                : `Inspect territories to enact policies, open Market, or roll dice.`;
            renderEmpire();
            if (inspectingIndex !== null) showIntel(inspectingIndex, false);
            
            const c = document.getElementById('main-action-buttons');
            c.innerHTML = '';

            if (p.inJail && p.money >= 500) {
                const bailBtn = document.createElement('button');
                bailBtn.className = `px-4 py-3 bg-amber-600 hover:bg-amber-500 text-white font-black font-display tracking-wider text-sm md:text-base rounded-xl shadow-lg transition-all active:scale-95 border border-amber-400 uppercase`;
                bailBtn.innerText = 'PAY WAIVER ($500B)';
                bailBtn.onclick = () => {
                    p.money -= 500;
                    p.inJail = false;
                    p.jailTurns = 0;
                    SoundFX.coin();
                    worldNews("SANCTIONS LIFTED", `${p.name} paid a $500B diplomatic waiver.`, 'good');
                    updateSidebar();
                    setupUIForHumanRoll(p);
                };
                c.appendChild(bailBtn);
            }

            const btn = document.createElement('button');
            btn.className = `w-36 md:w-52 py-3 bg-gradient-to-r from-sky-500 to-blue-600 hover:from-sky-400 hover:to-blue-500 text-white font-black font-display tracking-widest text-lg rounded-xl shadow-[0_0_24px_rgba(14,165,233,0.55)] transform hover:scale-105 active:scale-95 transition-all border border-sky-300/50`;
            btn.innerText = '🎲 ROLL DICE';
            btn.onclick = () => performRoll();
            c.appendChild(btn);
        }

        function getDiceRotation(num) {
            switch(num) {
                case 1: return {x: 0, y: 0};
                case 6: return {x: 0, y: 180};
                case 3: return {x: 0, y: -90};
                case 4: return {x: 0, y: 90};
                case 2: return {x: -90, y: 0};
                case 5: return {x: 90, y: 0};
                default: return {x: 0, y: 0};
            }
        }

        async function performRoll() {
            if (isProcessingTurn) return;
            if (gameState !== 'AWAITING_ROLL' && !players[currentTurn].isBot) return;
            isProcessingTurn = true;
            gameState = 'ANIMATING';
            if (inspectingIndex !== null) showIntel(inspectingIndex, false);
            
            const p = players[currentTurn];
            const d1 = Math.floor(Math.random() * 6) + 1;
            const d2 = Math.floor(Math.random() * 6) + 1;
            const isDouble = d1 === d2;

            document.getElementById('main-action-buttons').innerHTML = ''; 
            const dDisp = document.getElementById('dice-display');
            dDisp.classList.remove('hidden');
            const die1Cube = document.getElementById('die1');
            const die2Cube = document.getElementById('die2');
            die1Cube.classList.add('is-rolling');
            die2Cube.classList.add('is-rolling');
            SoundFX.dice();
            
            await sleep(520); 
            die1Cube.classList.remove('is-rolling');
            die2Cube.classList.remove('is-rolling');
            const r1 = getDiceRotation(d1);
            const r2 = getDiceRotation(d2);
            die1Cube.style.transform = `rotateX(${r1.x + 360}deg) rotateY(${r1.y + 360}deg)`;
            die2Cube.style.transform = `rotateX(${r2.x + 360}deg) rotateY(${r2.y + 360}deg)`;
            await sleep(650);

            if (p.inJail) {
                if (isDouble) {
                    p.inJail = false;
                    p.jailTurns = 0;
                    worldNews("SANCTIONS BYPASSED", `${p.name} rolled doubles (${d1}+${d2}) and escaped UN Sanctions!`, 'good');
                } else {
                    p.jailTurns++;
                    if (p.jailTurns >= 3) {
                        processPayment(p, 500);
                        p.inJail = false;
                        p.jailTurns = 0;
                        worldNews("SANCTIONS EXPIRED", `${p.name} paid $500B compliance fine and resumed operations.`, 'warn');
                    } else {
                        worldNews("SANCTIONS HELD", `${p.name} failed to roll doubles (${p.jailTurns}/3).`, 'warn');
                        setTimeout(() => endTurn(false), p.isBot ? botWaitTime : 350);
                        return;
                    }
                }
            }

            if (isDouble && !p.inJail) {
                doubleCount++;
                if (doubleCount === 3) {
                    worldNews("EXCESSIVE AGGRESSION", `${p.name} rolled 3 consecutive doubles and was placed under UN Sanctions!`, 'crit');
                    sendToJail(p);
                    return;
                }
            } else {
                doubleCount = 0;
            }

            movePlayer(p, d1 + d2, isDouble);
        }

        async function movePlayer(p, steps, isDouble) {
            const inner = document.getElementById(`token-inner-${p.id}`);
            const stepDelay = p.isBot && speedMode === 4 ? 110 : 210;

            for (let step = 0; step < steps; step++) {
                p.pos = (p.pos + 1) % TOTAL_SPACES;
                updateTokenPositions();
                if (autoFollow) centerOnIndex(p.pos, false);
                
                inner.classList.add('is-hopping');
                SoundFX.hop();
                if (p.pos === 0) {
                    p.money += 2000;
                    SoundFX.coin();
                    spawnBoardFloater(0, '+$2,000B SUMMIT', '#34d399');
                    worldNews("SUMMIT GRANT", `${p.name} passed Global Summit and collected $2,000B.`, 'good');
                    updateSidebar();
                }
                await sleep(stepDelay); 
                inner.classList.remove('is-hopping');
            }
            showIntel(p.pos, autoFollow);
            setTimeout(() => resolveSpace(p, isDouble), 260);
        }

        function sendToJail(p) {
            p.pos = 60;
            p.inJail = true;
            p.jailTurns = 0;
            doubleCount = 0;
            SoundFX.alert();
            updateTokenPositions();
            if (autoFollow) centerOnIndex(p.pos, true);
            setTimeout(() => endTurn(false), p.isBot ? botWaitTime : 400);
        }

        async function resolveSpace(p, isDouble) {
            const space = boardData[p.pos];
            if (space.type === 'property') {
                if (space.owner === null) await handleUnowned(p, space, isDouble);
                else if (space.owner !== p.id) await handleRent(p, space, isDouble);
                else setTimeout(() => endTurn(isDouble), p.isBot ? botWaitTime : 150);
            } else if (space.type === 'airport') {
                if (space.owner === null) await handleUnowned(p, space, isDouble);
                else if (space.owner !== p.id) await handleAirportRent(p, space, isDouble);
                else setTimeout(() => endTurn(isDouble), p.isBot ? botWaitTime : 150);
            } else if (space.type === 'gotojail') {
                worldNews("EMBARGO ENFORCED", `${p.name} hit an Embargo and was sent to UN Sanctions!`, 'crit');
                sendToJail(p);
            } else if (space.type === 'parking') {
                const owned = boardData.filter(s => s && s.type === 'property' && s.owner === p.id && s.stability < 100);
                if (owned.length > 0) {
                    owned.sort((a, b) => a.stability - b.stability);
                    owned[0].stability = Math.min(100, owned[0].stability + 5);
                    worldNews("NEUTRAL SANCTUARY", `${p.name} rested in Neutral Zone (+5% Stability in ${owned[0].name}).`, 'good');
                }
                setTimeout(() => endTurn(isDouble), p.isBot ? botWaitTime : 200);
            } else if (space.type === 'tax') {
                SoundFX.alert();
                spawnBoardFloater(p.pos, `-$${space.amount}B`, '#f87171');
                worldNews("GLOBAL LEVY", `${p.name} paid $${space.amount}B in ${space.name}.`, 'warn');
                processPayment(p, space.amount);
                setTimeout(() => endTurn(isDouble), p.isBot ? botWaitTime : 200);
            } else if (space.type === 'chance' || space.type === 'chest') {
                handleGlobalEvent(p, isDouble);
            } else {
                setTimeout(() => endTurn(isDouble), p.isBot ? botWaitTime : 150);
            }
        }

        async function handleUnowned(p, space, isDouble) {
            if (p.isBot) {
                await sleep(botWaitTime);
                let reserve = p.trait === 'EXPANSIONIST' ? 2500 : 4500;
                let budget = p.money - reserve; 
                let choice = 'pass';
                if (budget >= space.price) {
                    if (space.type === 'airport') {
                        choice = 'buy';
                    } else {
                        let expectedYield = calculateNetYield({ ...space, owner: p.id });
                        let roi = expectedYield / space.price;
                        if (roi < 0.01 && p.trait !== 'EXPANSIONIST' && space.resources.length === 0) choice = 'pass';
                        else choice = 'buy'; 
                    }
                }
                if (choice === 'buy') buyProperty(p, space, isDouble);
                else endTurn(isDouble);
            } else {
                gameState = 'AWAITING_ACTION';
                const canAfford = p.money >= space.price;
                const btns = [];
                if (canAfford) {
                    btns.push({ text: `ANNEX ($${space.price}B)`, color: 'emerald', action: () => buyProperty(p, space, isDouble) });
                }
                btns.push({ text: 'PASS', color: 'slate', action: () => endTurn(isDouble) });
                showActionPanel(
                    space.type === 'airport' ? `Unclaimed Transit Hub` : `Unclaimed Nation`,
                    `${space.name} is available for $${space.price}B${canAfford ? '.' : ' (Insufficient Treasury).'}`,
                    btns
                );
            }
        }

        function buyProperty(p, space, isDouble) {
            if (p.money >= space.price) {
                p.money -= space.price;
                space.owner = p.id;
                space.turnsOwned = 0; 
                if (space.type === 'property' && space.state !== 'WAR' && space.state !== 'RECOVERING') {
                    space.state = 'NORMAL';
                }
                
                SoundFX.coin();
                spawnBoardFloater(space.spaceIdx, `ANNEXED!`, p.color);
                worldNews("TERRITORY ANNEXED", `${p.name} claimed ${space.name} for $${space.price.toLocaleString()}B.`, 'good');
                refreshSpaceTile(space.spaceIdx);
                updateMapColors();
                updateClaimedCounter();
                updateSidebar();
                showIntel(space.spaceIdx, false);
                endTurn(isDouble);
            }
        }

        async function handleRent(p, space, isDouble) {
            const owner = players.find(x => x.id === space.owner);
            if (!owner || space.state === 'WAR' || space.state === 'STRIKE' || space.state === 'RECOVERING') {
                await sleep(p.isBot ? botWaitTime : 350);
                endTurn(isDouble);
                return;
            }

            let pct = calculateTariffPercent(space);
            let rentTaken, rentReceived;

            if (p.money < 10000) {
                rentTaken = Math.min(p.money, 1000);
                rentReceived = Math.max(100, Math.floor(rentTaken * 0.25));
            } else {
                rentTaken = Math.max(25, Math.floor(p.money * pct));
                rentReceived = rentTaken;
            }
            
            if (p.isBot) {
                await sleep(botWaitTime);
                payRent(p, owner, rentTaken, rentReceived, isDouble);
            } else {
                gameState = 'AWAITING_ACTION';
                let msg = p.money < 10000 ? `Developing economy tariff cap applied.` : `${(pct * 100).toFixed(1)}% Sovereign Transit Tariff due.`;
                showActionPanel(`Sovereign Territory`, `Controlled by ${owner.name}. ${msg}`, [
                    { text: `PAY $${rentTaken.toLocaleString()}B`, color: 'red', action: () => payRent(p, owner, rentTaken, rentReceived, isDouble) }
                ]);
            }
        }

        async function handleAirportRent(p, space, isDouble) {
            const owner = players.find(x => x.id === space.owner);
            let airportsOwned = getPlayerAirportsCount(owner.id); 
            let rent = space.baseFee * Math.max(1, airportsOwned); 
            if (p.isBot) {
                await sleep(botWaitTime);
                payRent(p, owner, rent, rent, isDouble);
            } else {
                gameState = 'AWAITING_ACTION';
                showActionPanel(`Transit Authority`, `Hub operated by ${owner.name} (${airportsOwned} hubs). Landing fees due.`, [
                    { text: `PAY $${rent.toLocaleString()}B`, color: 'red', action: () => payRent(p, owner, rent, rent, isDouble) }
                ]);
            }
        }

        function processPayment(payer, amountTaken, receiver = null, amountReceived = null) {
            payer.money -= amountTaken; 
            if (receiver && amountReceived !== null) receiver.money += amountReceived;
            else if (receiver) receiver.money += amountTaken;
            
            while (payer.money < 0) {
                let allOwned = boardData.filter(s => s && s.owner === payer.id && (s.type === 'property' || s.type === 'airport'));
                if (allOwned.length === 0) break; 
                
                allOwned.sort((a, b) => a.price - b.price);
                let toSell = allOwned[0];
                let sellPrice = Math.floor(toSell.price * 0.5);
                payer.money += sellPrice;
                toSell.owner = null;
                if (toSell.type === 'property') {
                    toSell.gdp = 0;
                    toSell.industry = 0;
                    toSell.stability = 50;
                    toSell.state = 'RECOVERING';
                    toSell.recoveryTurns = 2;
                    toSell.polLevel = 0; toSell.corLevel = 0; toSell.propLevel = 0;
                }
                
                worldNews("FORCED LIQUIDATION", `${payer.name} liquidated ${toSell.name} for $${sellPrice}B to cover debts.`, 'warn');
                refreshSpaceTile(toSell.spaceIdx);
                updateMapColors();
                updateClaimedCounter();
                if (inspectingIndex === toSell.spaceIdx) showIntel(toSell.spaceIdx, false);
            }
            
            if (payer.money < 0) {
                SoundFX.war();
                worldNews("FACTION COLLAPSE", `${payer.name} is completely bankrupt and eliminated!`, 'crit');
                const wrap = document.getElementById(`token-wrap-${payer.id}`);
                if (wrap) wrap.style.display = 'none';
                updateSidebar();
                return false;
            }
            updateSidebar();
            return true;
        }

        function payRent(payer, receiver, amountTaken, amountReceived, isDouble) {
            SoundFX.alert();
            spawnBoardFloater(payer.pos, `-$${amountTaken.toLocaleString()}B`, '#f87171');
            worldNews("TARIFF PAID", `${payer.name} paid $${amountTaken.toLocaleString()}B transit tariff to ${receiver.name}.`);
            processPayment(payer, amountTaken, receiver, amountReceived);
            endTurn(isDouble);
        }

        /* ============================================================================
           GLOBAL DIRECTIVE EVENTS (3D FLIP CARD)
           ============================================================================ */
        function handleGlobalEvent(p, isDouble) {
            const events = [
                { msg: "Global Supply Chain Shock! Emergency relief costs $3,000B.", icon: "☣️", a: () => processPayment(p, 3000) },
                { msg: "Quantum AI Breakthrough! Tech dividends yield +$4,000B.", icon: "🚀", a: () => { p.money += 4000; SoundFX.coin(); } },
                { msg: "Emergency G20 Summons! Advance to Global Summit & collect $2,000B.", icon: "🏛️", a: () => { p.pos = 0; p.money += 2000; updateTokenPositions(); if (autoFollow) centerOnIndex(0, true); SoundFX.coin(); } },
                { msg: "UN Climate Tribunal! Fined $1,500B for carbon overruns.", icon: "⚖️", a: () => processPayment(p, 1500) },
                { msg: "Sovereign Cyberattack! Central bank defenses breached for $2,000B.", icon: "💻", a: () => processPayment(p, 2000) },
                { msg: "Rare Earth Megadeposit Discovered! Treasury surges +$5,000B.", icon: "💎", a: () => { p.money += 5000; SoundFX.coin(); } },
                { msg: "IMF Liquidity Injection! Receive $1,500B stabilization grant.", icon: "🏦", a: () => { p.money += 1500; SoundFX.coin(); } },
                { msg: "Global Peace Accord! Receive $1,000B & +10% stability across all territories.", icon: "🕊️", a: () => { p.money += 1000; boardData.forEach(s => { if (s && s.owner === p.id && s.type === 'property') s.stability = Math.min(100, s.stability + 10); }); SoundFX.coin(); } },
                { msg: "Offshore Assets Frozen by Interpol! Pay $2,500B settlement.", icon: "🚔", a: () => processPayment(p, 2500) }
            ];
            const ev = events[Math.floor(Math.random() * events.length)];
            
            if (p.isBot) {
                setTimeout(() => {
                    ev.a();
                    worldNews("DIRECTIVE EXECUTED", `${p.name}: ${ev.msg}`);
                    updateSidebar();
                    endTurn(isDouble);
                }, botWaitTime);
            } else {
                gameState = 'AWAITING_ACTION';
                document.getElementById('action-title').innerText = "Global Directive";
                document.getElementById('action-desc').innerText = "Tap the holographic deck in the center to decrypt.";
                pendingEventContext = { ev, p, isDouble };
                const modal = document.getElementById('card-modal'); 
                const scene = document.getElementById('card-scene-container');
                
                scene.classList.remove('is-flipped'); 
                document.getElementById('card-btn-container').classList.add('opacity-0', 'pointer-events-none');
                document.getElementById('card-header-text').innerText = "Tap Deck to Draw Directive"; 
                document.getElementById('main-action-buttons').innerHTML = ''; 
                
                scene.style.pointerEvents = 'auto';
                modal.classList.remove('hidden');
            }
        }

        function triggerCardFlip() {
            const scene = document.getElementById('card-scene-container'); 
            if (scene.classList.contains('is-flipped')) return; 
            
            SoundFX.card();
            const ev = pendingEventContext.ev;
            document.getElementById('card-text').innerText = ev.msg; 
            document.getElementById('card-icon').innerText = ev.icon; 
            document.getElementById('card-header-text').innerText = "Directive Decrypted";
            scene.classList.add('is-flipped');
            scene.style.pointerEvents = 'none';

            setTimeout(() => {
                const btnContainer = document.getElementById('card-btn-container');
                btnContainer.classList.remove('opacity-0', 'pointer-events-none');
                document.getElementById('card-btn').onclick = () => {
                    document.getElementById('card-modal').classList.add('hidden');
                    ev.a();
                    worldNews("DIRECTIVE", ev.msg);
                    updateSidebar();
                    renderEmpire();
                    endTurn(pendingEventContext.isDouble);
                };
            }, 650);
        }

        /* ============================================================================
           UI PANELS, MODALS, MARKET & EMPIRE DRAWER
           ============================================================================ */
        function showActionPanel(title, desc, buttons) {
            document.getElementById('action-title').innerText = title;
            document.getElementById('action-desc').innerText = desc;
            const container = document.getElementById('main-action-buttons');
            container.innerHTML = '';
            buttons.forEach(b => {
                const btn = document.createElement('button');
                const styleClasses = BTN_STYLES[b.color] || BTN_STYLES.blue;
                btn.className = `px-5 md:px-7 py-3 text-white font-black font-display text-sm md:text-lg rounded-xl shadow-lg transform hover:scale-105 active:scale-95 transition-all uppercase tracking-widest border ${styleClasses}`;
                btn.innerText = b.text;
                btn.onclick = () => { container.innerHTML = ''; b.action(); };
                container.appendChild(btn);
            });
        }

        function showModal(title, desc, customBtns = null, icon = "⚠️") { 
            document.getElementById('modal-icon').innerText = icon;
            document.getElementById('modal-title').innerText = title;
            document.getElementById('modal-desc').innerText = desc; 
            const btnCont = document.getElementById('modal-buttons');
            btnCont.innerHTML = '';
            
            if (customBtns) {
                customBtns.forEach(b => {
                    const styleClasses = BTN_STYLES[b.color] || BTN_STYLES.blue;
                    btnCont.innerHTML += `<button onclick="${b.onclick}" class="w-full py-3 ${styleClasses} text-white font-black text-base tracking-widest rounded-xl transition-all shadow active:scale-95 uppercase border">${b.text}</button>`;
                });
            } else {
                btnCont.innerHTML = `<button onclick="closeModal()" class="w-full py-3 bg-blue-600 hover:bg-blue-500 text-white font-black text-base tracking-widest rounded-xl transition-all shadow active:scale-95 uppercase">Acknowledge</button>`;
            }
            document.getElementById('modal-overlay').classList.remove('hidden'); 
        }
        function closeModal() { document.getElementById('modal-overlay').classList.add('hidden'); }

        function showVictoryScreen(winner) {
            const ownedCount = boardData.filter(s => s && s.owner === winner.id).length;
            showModal(
                "GLOBAL HEGEMONY ACHIEVED",
                `${winner.name} has outlasted all rival superpowers with a Net Worth of $${winner.score.toLocaleString()}B across ${ownedCount} sovereign territories in ${turnCounter} turns!`,
                [{ text: "NEW CAMPAIGN", color: "emerald", onclick: "location.reload()" }],
                "🏆"
            );
        }

        function toggleEmpire() {
            const panel = document.getElementById('empire-panel');
            document.getElementById('news-panel').classList.add('translate-y-[150%]', 'opacity-0', 'pointer-events-none');
            document.getElementById('trade-panel').classList.add('hidden');
            if (panel.classList.contains('translate-y-[150%]')) {
                renderEmpire();
                panel.classList.remove('translate-y-[150%]', 'opacity-0', 'pointer-events-none');
            } else {
                panel.classList.add('translate-y-[150%]', 'opacity-0', 'pointer-events-none');
            }
        }
        
        function toggleNews() {
            const panel = document.getElementById('news-panel');
            document.getElementById('empire-panel').classList.add('translate-y-[150%]', 'opacity-0', 'pointer-events-none');
            document.getElementById('trade-panel').classList.add('hidden');
            if (panel.classList.contains('translate-y-[150%]')) {
                panel.classList.remove('translate-y-[150%]', 'opacity-0', 'pointer-events-none');
            } else {
                panel.classList.add('translate-y-[150%]', 'opacity-0', 'pointer-events-none');
            }
        }

        function toggleTrade() {
            const panel = document.getElementById('trade-panel');
            document.getElementById('empire-panel').classList.add('translate-y-[150%]', 'opacity-0', 'pointer-events-none');
            document.getElementById('news-panel').classList.add('translate-y-[150%]', 'opacity-0', 'pointer-events-none');
            if (panel.classList.contains('hidden')) {
                renderTrade();
                panel.classList.remove('hidden');
            } else {
                panel.classList.add('hidden');
            }
        }

        function sellResource(resId, basePrice) {
            if (marketSellsThisTurn >= 2) return;
            const p = players[currentTurn];
            if (p.inventory[resId] > 0) {
                let airportsOwned = getPlayerAirportsCount(p.id);
                let tariffMult = Math.max(0, 0.15 - (airportsOwned * 0.02)); 
                let finalPrice = Math.max(1, Math.floor(basePrice * (1 - tariffMult)));
                
                p.inventory[resId] -= 1;
                p.money += finalPrice;
                marketSellsThisTurn++;
                SoundFX.coin();
                
                renderTrade();
                updateSidebar();
                let tariffMsg = tariffMult > 0 ? `(Tariff: ${(tariffMult * 100).toFixed(0)}%)` : `(Duty-Free Hubs)`;
                worldNews("COMMODITY EXPORT", `${p.name} exported 1 ${RESOURCE_TYPES[resId].name} for $${finalPrice}B ${tariffMsg}.`, 'good');
            }
        }

        function proposeTrade(targetId, resource, offerAmount) {
            if (tradeRequestsThisTurn >= 1) return;
            
            const p = players[currentTurn];
            const target = players.find(x => x.id === targetId);
            offerAmount = parseInt(offerAmount);
            
            if (p.money < offerAmount) { showModal("Trade Failed", "Insufficient treasury funds to back this offer."); return; }
            if (isNaN(offerAmount) || offerAmount < 5) { showModal("Invalid Offer", "Minimum diplomatic offer is $5B."); return; }
            if (!target || (target.inventory[resource] || 0) <= 0) { showModal("Empty Stock", `${target.name} has no stock available.`); return; }
            
            p.money -= offerAmount;
            
            if (target.isBot) {
                showModal("Diplomatic Cable Sent", `Negotiating bilateral import with ${target.name}...`, [], "📡");
                setTimeout(() => {
                    let costMultiplier = 1.0;
                    if (p.bloc !== target.bloc && target.bloc !== 'NEUTRAL' && p.bloc !== 'NEUTRAL') costMultiplier = 2.2; 
                    else if (p.bloc === target.bloc) costMultiplier = 0.85; 
                    let requiredValue = Math.max(5, Math.floor(RESOURCE_TYPES[resource].basePrice * 2.2 * costMultiplier));
                    if (target.trait === 'EXPANSIONIST') requiredValue = Math.floor(requiredValue * 1.3);
                    if (target.trait === 'CAPITALIST') requiredValue = Math.floor(requiredValue * 0.85);
                    
                    if (offerAmount >= requiredValue) {
                        target.money += offerAmount;
                        target.inventory[resource] -= 1;
                        p.tradeQueue.push({ resource: resource, from: target.name });
                        tradeRequestsThisTurn++;
                        closeModal();
                        SoundFX.coin();
                        worldNews("IMPORT DEAL SIGNED", `${target.name} accepted $${offerAmount}B for 1 ${RESOURCE_TYPES[resource].name}. Arrives next turn.`, "good");
                        renderTrade();
                        updateSidebar();
                    } else {
                        p.money += offerAmount;
                        closeModal();
                        SoundFX.alert();
                        worldNews("OFFER REJECTED", `${target.name} rejected $${offerAmount}B for ${RESOURCE_TYPES[resource].name} (Wanted ~$${requiredValue}B).`, "crit");
                        setTimeout(() => showModal("Offer Rejected", `${target.name} declined your $${offerAmount}B bid. Rival blocs and strategic traits require higher compensation (~$${requiredValue}B).`), 150);
                    }
                }, 650);
            } else {
                target.incomingTrades = target.incomingTrades || [];
                target.incomingTrades.push({ from: p.id, resource: resource, offer: offerAmount });
                tradeRequestsThisTurn++;
                worldNews("PROPOSAL DISPATCHED", `Sent $${offerAmount}B offer to ${target.name} for ${RESOURCE_TYPES[resource].name}.`, "info");
                renderTrade();
                updateSidebar();
            }
        }

        function renderTrade() {
            const p = players[currentTurn];
            const list = document.getElementById('trade-list');
            const invDiv = document.getElementById('my-inventory');
            const sellList = document.getElementById('global-market-sell-list');
            list.innerHTML = ''; invDiv.innerHTML = ''; sellList.innerHTML = '';
            
            document.getElementById('market-limit-text').innerText = `${marketSellsThisTurn}/2`;
            document.getElementById('request-limit-text').innerText = `${tradeRequestsThisTurn}/1`;

            const airportsOwned = getPlayerAirportsCount(p.id);
            const tariffPct = Math.max(0, 15 - airportsOwned * 2);
            document.getElementById('market-tariff-note').innerText = `Current Export Tariff: ${tariffPct}% (${airportsOwned} Transit Hubs owned).`;
            
            if (p.isBot) return;

            let hasAny = false;
            for (let key in p.inventory) {
                if (p.inventory[key] > 0) {
                    hasAny = true;
                    invDiv.innerHTML += `<div class="resource-icon" title="${RESOURCE_TYPES[key].name}">${RESOURCE_TYPES[key].icon}<span class="resource-count">${p.inventory[key]}</span></div>`;
                }
            }
            if (!hasAny) invDiv.innerHTML = '<span class="text-[10px] text-slate-500">No resources stockpiled. Upgrade nations to GDP Lv1+ to extract.</span>';

            for (let key in RESOURCE_TYPES) {
                let res = RESOURCE_TYPES[key];
                let count = p.inventory[key] || 0;
                let canSell = count > 0 && marketSellsThisTurn < 2;
                let netSale = Math.max(1, Math.floor(res.basePrice * (1 - tariffPct / 100)));
                sellList.innerHTML += `
                    <div class="flex justify-between items-center bg-slate-950/90 p-2 rounded-lg border border-slate-800 shrink-0 ${canSell ? '' : 'opacity-40'}">
                        <div class="flex items-center gap-2">
                            <div class="resource-icon">${res.icon}<span class="resource-count">${count}</span></div>
                            <div>
                                <div class="text-xs font-bold text-slate-200">${res.name}</div>
                                <div class="text-[9px] font-mono-tech text-emerald-400">Net: $${netSale}B</div>
                            </div>
                        </div>
                        <button onclick="sellResource('${key}', ${res.basePrice})" class="bg-amber-600 hover:bg-amber-500 text-white text-[10px] font-bold px-3 py-1.5 rounded-lg shadow uppercase" ${canSell ? '' : 'disabled'}>Export 1</button>
                    </div>
                `;
            }

            players.forEach(target => {
                if (target.id === p.id || target.money < 0) return;
                let resHtml = '';
                for (let r in target.inventory) {
                    if (target.inventory[r] > 0) {
                        let disabledStr = tradeRequestsThisTurn >= 1 ? 'disabled opacity-50' : '';
                        let suggested = Math.max(5, RESOURCE_TYPES[r].basePrice * (p.bloc === target.bloc ? 2 : 4));
                        resHtml += `
                            <div class="flex items-center justify-between bg-slate-950/90 p-2 rounded-lg border border-slate-800">
                                <div class="flex items-center gap-2">
                                    <div class="resource-icon relative">${RESOURCE_TYPES[r].icon}<span class="resource-count">${target.inventory[r]}</span></div>
                                    <span class="text-xs font-bold text-slate-200">${RESOURCE_TYPES[r].name}</span>
                                </div>
                                <div class="flex items-center gap-2">
                                    <input type="number" id="trade-offer-${target.id}-${r}" class="w-16 bg-slate-900 border border-slate-600 rounded-lg text-xs px-2 py-1 text-emerald-400 font-mono-tech" value="${suggested}" min="5" step="1" ${disabledStr}>
                                    <button onclick="proposeTrade(${target.id}, '${r}', document.getElementById('trade-offer-${target.id}-${r}').value)" class="bg-indigo-600 hover:bg-indigo-500 text-white text-[10px] font-bold px-3 py-1.5 rounded-lg shadow uppercase tracking-wider transition-colors" ${disabledStr}>Bid $B</button>
                                </div>
                            </div>
                        `;
                    }
                }

                if (resHtml !== '') {
                    let blocColor = target.bloc === 'WEST' ? 'text-sky-400' : (target.bloc === 'EAST' ? 'text-rose-400' : 'text-slate-400');
                    list.innerHTML += `
                        <div class="bg-slate-800/75 p-3 rounded-xl border border-slate-700 shadow-sm shrink-0">
                            <div class="flex items-center gap-2 mb-2.5 border-b border-slate-700 pb-2">
                                <div class="w-3.5 h-3.5 rounded-full border border-white/60" style="background-color: ${target.color}"></div>
                                <span class="font-bold text-sm text-white">${target.name}</span>
                                <span class="text-[9px] ${blocColor} font-mono-tech font-bold uppercase tracking-widest ml-auto">[${target.bloc} BLOC]</span>
                            </div>
                            <div class="space-y-1.5">${resHtml}</div>
                        </div>
                    `;
                }
            });
            
            if (list.innerHTML === '') {
                list.innerHTML = '<div class="text-center text-slate-500 font-bold uppercase tracking-widest mt-10 text-xs">Rival factions have no stockpiled resources available for import yet.</div>';
            }
        }

        function renderEmpire() {
            const p = players[currentTurn];
            const container = document.getElementById('empire-list');
            container.innerHTML = ''; 
            if (!p || p.isBot) {
                container.innerHTML = '<div class="p-4 text-slate-400 text-center text-xs uppercase font-bold tracking-widest mt-10">AI factions manage their own empires.</div>';
                return;
            }

            let owned = boardData.filter(s => s && s.owner === p.id);
            if (owned.length === 0) {
                container.innerHTML = '<div class="p-4 text-slate-400 text-center text-xs uppercase font-bold tracking-widest mt-10">No territories under your flag yet.</div>';
                return;
            }
            owned.sort((a, b) => b.price - a.price);

            owned.forEach(s => {
                let idx = s.spaceIdx;
                let stateLabel = s.type === 'airport' ? 'TRANSIT HUB' : s.state;
                let stateColor = s.type === 'airport' ? 'text-sky-400' : (s.state === 'WAR' ? 'text-red-400' : (s.state === 'OCCUPIED' ? 'text-amber-400' : (s.state === 'STRIKE' ? 'text-orange-400' : (s.state === 'RECOVERING' ? 'text-slate-400' : 'text-emerald-400'))));
                
                let badgeHtml = '';
                if (s.type === 'airport') {
                    badgeHtml = `<span class="text-lg">✈️</span>`;
                } else {
                    badgeHtml = (s.iso && s.iso.length === 2)
                        ? `<img src="https://flagcdn.com/w40/${s.iso}.png" class="w-6 h-4 object-cover rounded border border-slate-600" onerror="this.outerHTML='<span class=\\'text-base\\'>${s.flag}</span>'">`
                        : `<span class="text-base">${s.flag}</span>`;
                }
                
                container.innerHTML += `
                    <div class="bg-slate-800/85 p-2.5 rounded-xl border border-slate-700 flex justify-between items-center hover:bg-slate-700/90 hover:border-sky-400 cursor-pointer transition-colors shadow-sm group shrink-0" onclick="showIntel(${idx}, true);">
                        <div class="flex gap-2.5 items-center min-w-0">
                            ${badgeHtml}
                            <div class="min-w-0">
                                <div class="font-bold text-[11px] text-white group-hover:text-sky-300 transition-colors uppercase tracking-wider truncate">${s.name}</div>
                                <div class="text-[8.5px] ${stateColor} uppercase font-bold tracking-wider mt-0.5">${stateLabel}${s.type === 'property' ? ` • Stab ${s.stability}%` : ''}</div>
                            </div>
                        </div>
                        <div class="text-right shrink-0">
                            <div class="text-[10px] text-emerald-400 font-mono-tech font-bold">+$${calculateNetYield(s)}B</div>
                            ${s.type === 'property' ? `<div class="text-[8px] text-slate-400 font-mono-tech">GDP Lv${s.gdp}</div>` : ''}
                        </div>
                    </div>
                `;
            });
        }

        function endTurn(isDouble = false) {
            if (!isProcessingTurn && gameState !== 'AWAITING_ACTION') return;
            
            boardData.forEach(s => {
                if (s && s.type === 'property' && s.owner === players[currentTurn].id) s.turnsOwned++;
            });
            if (players[currentTurn].money < 0) isDouble = false; 

            if (!isDouble || players[currentTurn].inJail) {
                let next = (currentTurn + 1) % players.length;
                let attempts = 0;
                while (players[next].money < 0 && attempts < players.length) {
                    next = (next + 1) % players.length;
                    attempts++;
                }
                currentTurn = next;
            } else {
                worldNews("BONUS TURN", `${players[currentTurn].name} rolled doubles and takes another turn!`, 'good');
            }
            
            document.getElementById('empire-panel').classList.add('translate-y-[150%]', 'opacity-0', 'pointer-events-none');
            document.getElementById('news-panel').classList.add('translate-y-[150%]', 'opacity-0', 'pointer-events-none');
            const dDisp = document.getElementById('dice-display');
            document.getElementById('die1').style.transform = 'rotateX(0deg) rotateY(0deg)';
            document.getElementById('die2').style.transform = 'rotateX(0deg) rotateY(0deg)';
            dDisp.classList.add('hidden');
            
            setTimeout(() => startGameLoop(), 150);
        }
    </script>
</body>
</html>
