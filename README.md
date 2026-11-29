<!DOCTYPE html>
<html lang="en" class="h-full antialiased selection:bg-mystic-900 selection:text-white">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Warriors: StarClan's Echo | Enhanced RPG</title>

    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;500;600;700;800;900&family=Lora:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600;1,700&family=Outfit:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Outfit', 'sans-serif'],
                        serif: ['Lora', 'serif'],
                        display: ['Cinzel', 'serif'],
                    },
                    colors: {
                        slate: { 850: '#151e2e', 900: '#0f172a', 950: '#020617' },
                        forest: { 950: '#010304', 900: '#03080c', 800: '#07121a', 700: '#0b1b26' },
                        moon: { light: '#f8fafc', base: '#cbd5e1', dark: '#94a3b8' },
                        mystic: { 200: '#c7d2fe', 300: '#a5b4fc', 400: '#818cf8', 500: '#6366f1', 900: '#312e81' },
                        starclan: '#d8b4fe'
                    },
                    animation: {
                        'fade-in-up': 'fadeInUp 0.6s cubic-bezier(0.16, 1, 0.3, 1) forwards',
                        'fade-in': 'fadeIn 0.45s ease-out forwards',
                        'star-twinkle': 'twinkle 4.5s ease-in-out infinite',
                        'pulse-slow': 'pulse 5s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                        'float': 'float 6s ease-in-out infinite',
                        'glow': 'glow 3s ease-in-out infinite alternate',
                        'shimmer': 'shimmer 2.5s linear infinite',
                        'damage': 'damageFlash 0.55s ease-out forwards',
                        'spin-slow': 'spin 28s linear infinite'
                    },
                    keyframes: {
                        fadeInUp: {
                            '0%': { opacity: 0, transform: 'translateY(14px)' },
                            '100%': { opacity: 1, transform: 'translateY(0)' }
                        },
                        fadeIn: {
                            '0%': { opacity: 0 },
                            '100%': { opacity: 1 }
                        },
                        twinkle: {
                            '0%, 100%': { opacity: 0.15, transform: 'scale(0.85)' },
                            '50%': { opacity: 0.95, transform: 'scale(1.25)' }
                        },
                        float: {
                            '0%, 100%': { transform: 'translateY(0)' },
                            '50%': { transform: 'translateY(-7px)' }
                        },
                        glow: {
                            '0%': { boxShadow: '0 0 15px rgba(129, 140, 248, 0.15)' },
                            '100%': { boxShadow: '0 0 35px rgba(129, 140, 248, 0.45)' }
                        },
                        shimmer: {
                            '0%': { backgroundPosition: '200% 0' },
                            '100%': { backgroundPosition: '-200% 0' }
                        },
                        damageFlash: {
                            '0%': { boxShadow: 'inset 0 0 75px rgba(239, 68, 68, 0.78)' },
                            '100%': { boxShadow: 'inset 0 0 0px rgba(239, 68, 68, 0)' }
                        }
                    }
                }
            }
        }
    </script>

    <style>
        :root {
            --glass-bg: rgba(4, 9, 16, 0.86);
            --glass-border: rgba(255, 255, 255, 0.11);
            --glass-highlight: rgba(255, 255, 255, 0.16);
            --chat-width: 980px;
            --sky-top: #0d1627;
            --sky-mid: #040811;
            --sky-horizon: rgba(129, 140, 248, 0.08);
        }

        body, html {
            height: 100dvh;
            margin: 0;
            background-color: #010203;
            color: #cbd5e1;
            overflow: hidden;
            overscroll-behavior-y: none;
        }

        /* Dynamic Atmospheric Sky */
        .ambient-bg {
            position: fixed; inset: 0; z-index: -3;
            background:
                radial-gradient(ellipse 100% 45% at 50% 100%, var(--sky-horizon) 0%, transparent 70%),
                radial-gradient(ellipse 120% 70% at 50% -10%, var(--sky-top) 0%, var(--sky-mid) 55%, #010203 100%);
            transition: background 1.8s ease;
        }

        /* Procedural Twinkling Starfield & Shooting Stars */
        .starfield-layer {
            position: fixed; inset: 0; z-index: -2;
            pointer-events: none; overflow: hidden;
        }
        .star-dot {
            position: absolute;
            border-radius: 9999px;
            background: #ffffff;
            animation: starPulse ease-in-out infinite;
        }
        @keyframes starPulse {
            0%, 100% { opacity: 0.15; transform: scale(0.8); }
            50% { opacity: 0.95; transform: scale(1.25); }
        }
        .shooting-star {
            position: absolute;
            width: 120px;
            height: 1.5px;
            background: linear-gradient(90deg, rgba(233, 213, 255, 0.95), rgba(165, 180, 252, 0.35), transparent);
            border-radius: 9999px;
            opacity: 0;
            transform: rotate(-28deg);
            animation: shootingStar 14s linear infinite;
            filter: drop-shadow(0 0 6px rgba(216, 180, 254, 0.8));
        }
        @keyframes shootingStar {
            0%, 82% { opacity: 0; transform: translate3d(0, 0, 0) rotate(-28deg); }
            85% { opacity: 1; }
            93% { opacity: 0; transform: translate3d(-380px, 210px, 0) rotate(-28deg); }
            100% { opacity: 0; transform: translate3d(-380px, 210px, 0) rotate(-28deg); }
        }

        /* Luminous Moon Orb with Lunar Halo & Subtle Texture */
        .moon-orb {
            position: fixed;
            top: 4.5%;
            right: 12%;
            width: 74px;
            height: 74px;
            border-radius: 9999px;
            z-index: -2;
            pointer-events: none;
            background:
                radial-gradient(circle at 28% 30%, rgba(203, 213, 225, 0.28) 0%, transparent 18%),
                radial-gradient(circle at 60% 58%, rgba(148, 163, 184, 0.22) 0%, transparent 24%),
                radial-gradient(circle at 46% 72%, rgba(148, 163, 184, 0.16) 0%, transparent 15%),
                radial-gradient(circle at 35% 35%, rgba(255, 255, 255, 0.96) 0%, rgba(224, 231, 255, 0.65) 48%, rgba(165, 180, 252, 0.14) 76%, transparent 100%);
            box-shadow:
                0 0 0 12px rgba(199, 210, 254, 0.03),
                0 0 0 28px rgba(165, 180, 252, 0.015),
                0 0 60px rgba(199, 210, 254, 0.34),
                0 0 130px rgba(129, 140, 248, 0.2);
            opacity: 0.6;
            transition: all 2s ease;
        }
        @media (max-width: 1024px) {
            .moon-orb { width: 46px; height: 46px; right: 7%; top: 7%; opacity: 0.38; }
        }

        /* Faint Silverpelt Constellation Lines */
        .constellation-lines {
            position: fixed;
            top: 2%;
            left: 8%;
            width: 340px;
            height: 220px;
            z-index: -2;
            pointer-events: none;
            opacity: 0.22;
        }

        /* Silverpelt Starfield Layer */
        .constellation-overlay {
            position: fixed; inset: 0; z-index: -2;
            opacity: 0.58; mix-blend-mode: screen; pointer-events: none;
            background-image:
                radial-gradient(1.5px 1.5px at 12% 18%, rgba(255,255,255,0.9) 100%, transparent),
                radial-gradient(2px 2px at 34% 42%, rgba(216, 180, 254, 0.95) 100%, transparent),
                radial-gradient(1px 1px at 48% 12%, rgba(255,255,255,0.7) 100%, transparent),
                radial-gradient(2.5px 2.5px at 78% 16%, rgba(255,255,255,0.95) 100%, transparent),
                radial-gradient(1.5px 1.5px at 88% 64%, rgba(165, 180, 252, 0.85) 100%, transparent),
                radial-gradient(2px 2px at 22% 76%, rgba(255,255,255,0.75) 100%, transparent),
                radial-gradient(1.5px 1.5px at 62% 82%, rgba(216, 180, 254, 0.8) 100%, transparent);
            background-size: 320px 320px;
        }

        .silverpelt-band {
            position: fixed; inset: -20%; z-index: -2; pointer-events: none;
            background: linear-gradient(115deg, transparent 35%, rgba(165, 180, 252, 0.055) 48%, rgba(216, 180, 254, 0.095) 50%, rgba(129, 140, 248, 0.055) 52%, transparent 65%);
            filter: blur(22px);
        }

        .moonlight-rays {
            position: fixed; inset: 0; z-index: -2; pointer-events: none;
            background:
                radial-gradient(ellipse 65% 48% at 50% -5%, rgba(199, 210, 254, 0.13) 0%, transparent 72%),
                conic-gradient(from 165deg at 50% -15%, transparent 0deg, rgba(165, 180, 252, 0.055) 12deg, transparent 24deg, rgba(216, 180, 254, 0.05) 36deg, transparent 48deg);
        }

        .forest-mist {
            position: fixed; inset: auto 0 0 0; height: 42vh; z-index: -2; pointer-events: none;
            background: radial-gradient(ellipse 90% 60% at 50% 100%, rgba(15, 28, 46, 0.5) 0%, rgba(4, 9, 18, 0.18) 55%, transparent 100%);
        }

        .woodland-horizon {
            position: fixed; inset: auto 0 0 0; height: 155px; z-index: -2; pointer-events: none;
            opacity: 0.62;
            background: linear-gradient(to top, rgba(1, 3, 6, 0.96) 0%, rgba(2, 6, 12, 0.45) 55%, transparent 100%);
        }
        .woodland-horizon svg {
            width: 100%; height: 100%; display: block;
        }

        .motes-container { position: fixed; inset: 0; z-index: -1; overflow: hidden; pointer-events: none; }
        .mote {
            position: absolute; border-radius: 50%; opacity: 0; filter: blur(1.5px);
            background: radial-gradient(circle, rgba(216,180,254,0.92) 0%, rgba(216,180,254,0) 70%);
            animation: float-mote infinite linear;
        }
        .mote.firefly {
            background: radial-gradient(circle, rgba(253,224,71,0.85) 0%, rgba(167,243,208,0.2) 55%, transparent 75%);
            filter: blur(1px);
        }
        @keyframes float-mote {
            0% { transform: translateY(15vh) translateX(0px) scale(0.5); opacity: 0; }
            20% { opacity: 0.78; }
            50% { transform: translateY(-40vh) translateX(14px) scale(1.15); }
            80% { opacity: 0.78; }
            100% { transform: translateY(-95vh) translateX(-10px) scale(1.45); opacity: 0; }
        }

        .txt-dialogue {
            color: #fde047;
            font-weight: 500;
            font-family: 'Outfit', sans-serif;
            text-shadow: 0 1px 10px rgba(253, 224, 71, 0.25), 0 1px 3px rgba(0, 0, 0, 0.9);
        }
        .txt-thought {
            color: #93c5fd;
            font-style: italic;
            opacity: 0.98;
            text-shadow: 0 1px 8px rgba(147, 197, 253, 0.24);
        }
        .txt-starclan { color: #e9d5ff; font-family: 'Cinzel', serif; font-weight: 700; text-shadow: 0 0 18px rgba(216, 180, 254, 0.88); letter-spacing: 0.04em; }
        .txt-action { font-weight: 700; color: #ffffff; }

        .delta-badge {
            transition: opacity 0.4s ease, transform 0.4s cubic-bezier(0.16, 1, 0.3, 1);
        }

        .glass-panel {
            background: var(--glass-bg);
            backdrop-filter: blur(36px);
            -webkit-backdrop-filter: blur(36px);
            border: 1px solid var(--glass-border);
            box-shadow: 0 30px 70px -15px rgba(0,0,0,0.95), inset 0 1px 0 var(--glass-highlight);
        }

        .glass-input {
            background: rgba(2, 5, 10, 0.78);
            border: 1px solid rgba(255, 255, 255, 0.14);
            box-shadow: inset 0 3px 14px rgba(0,0,0,0.85);
            transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .glass-input:focus-within {
            background: rgba(5, 11, 20, 0.96);
            border-color: rgba(165, 180, 252, 0.75);
            box-shadow: 0 0 30px rgba(129, 140, 248, 0.22), inset 0 2px 10px rgba(0,0,0,0.9);
        }

        .custom-scrollbar { scrollbar-width: thin; scrollbar-color: rgba(255, 255, 255, 0.18) transparent; }
        .custom-scrollbar::-webkit-scrollbar { width: 5px; height: 5px; }
        .custom-scrollbar::-webkit-scrollbar-track { background: transparent; margin-block: 6px; }
        .custom-scrollbar::-webkit-scrollbar-thumb { background: rgba(255, 255, 255, 0.18); border-radius: 10px; }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover { background: rgba(165, 180, 252, 0.55); }

        .story-text {
            font-size: 1.15rem;
            line-height: 1.95;
            color: #f1f5f9;
            letter-spacing: 0.015em;
            text-rendering: optimizeLegibility;
        }
        @media (min-width: 1024px) {
            .story-text { font-size: 1.22rem; line-height: 2.05; }
        }

        .story-block {
            max-width: var(--chat-width);
            margin: 0 auto;
            width: 100%;
        }
        .story-block p { margin-bottom: 1.25em; }
        .story-block p:last-child { margin-bottom: 0; }

        /* Compact, gapless styling for Book of StarClan -> The Tale So Far */
        #chronicle-text p {
            margin-bottom: 0.95rem;
            line-height: 1.88;
            text-indent: 0;
        }
        #chronicle-text p:last-child {
            margin-bottom: 0;
        }

        .action-chip {
            background: linear-gradient(180deg, rgba(255,255,255,0.11) 0%, rgba(255,255,255,0.03) 100%);
            border: 1px solid rgba(255,255,255,0.18);
            box-shadow: 0 6px 18px -5px rgba(0,0,0,0.8), inset 0 1px 0 rgba(255,255,255,0.14);
            backdrop-filter: blur(12px);
            transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .action-chip:hover {
            border-color: rgba(165, 180, 252, 0.85);
            transform: translateY(-2px);
            box-shadow: 0 12px 28px -5px rgba(0,0,0,0.9), 0 0 22px rgba(129, 140, 248, 0.32);
            background: linear-gradient(180deg, rgba(165, 180, 252, 0.16) 0%, rgba(255,255,255,0.06) 100%);
        }
        .action-chip:active {
            transform: translateY(0px) scale(0.985);
        }

        .segmented-control input[type="radio"] { display: none; }
        .segmented-control label { cursor: pointer; transition: all 0.25s ease; border-radius: 0.6rem; }
        .segmented-control input[type="radio"]:checked + label {
            background: linear-gradient(180deg, rgba(255,255,255,0.22) 0%, rgba(255,255,255,0.12) 100%);
            color: #fff; font-weight: 700;
            box-shadow: 0 3px 12px rgba(0,0,0,0.6), inset 0 1px 0 rgba(255,255,255,0.2);
        }

        .loading-dot { animation: pulse-dot 1.4s infinite ease-in-out both; }
        .loading-dot:nth-child(1) { animation-delay: -0.32s; }
        .loading-dot:nth-child(2) { animation-delay: -0.16s; }
        @keyframes pulse-dot {
            0%, 80%, 100% { transform: scale(0); opacity: 0.3; }
            40% { transform: scale(1); opacity: 1; box-shadow: 0 0 12px rgba(255,255,255,0.9); }
        }

        .shimmer-bar {
            background: linear-gradient(90deg, rgba(255,255,255,0) 0%, rgba(255,255,255,0.28) 50%, rgba(255,255,255,0) 100%);
            background-size: 200% 100%;
            animation: shimmer 2.5s infinite;
        }

        #chat-log {
            mask-image: linear-gradient(to bottom, transparent 0%, black 2.5%, black 97.5%, transparent 100%);
            -webkit-mask-image: linear-gradient(to bottom, transparent 0%, black 2.5%, black 97.5%, transparent 100%);
        }

        .roster-card-accent {
            position: absolute;
            left: 0;
            top: 0;
            bottom: 0;
            width: 4px;
            border-radius: 14px 0 0 14px;
            opacity: 0.85;
            transition: width 0.25s ease, opacity 0.25s ease;
        }

        .roster-card:hover .roster-card-accent {
            width: 6px;
            opacity: 1;
        }

        .narrative-card {
            background: linear-gradient(165deg, rgba(12, 22, 39, 0.95) 0%, rgba(3, 6, 13, 0.98) 100%);
            border: 1px solid rgba(255, 255, 255, 0.13);
            border-top-color: rgba(199, 210, 254, 0.28);
            border-left-width: 4px;
            border-left-color: rgba(165, 180, 252, 0.84);
            box-shadow: 0 24px 55px rgba(0,0,0,0.9), 0 0 38px -12px rgba(129, 140, 248, 0.2), inset 0 1px 0 rgba(255,255,255,0.13);
            transition: border-color 0.3s ease, box-shadow 0.3s ease, transform 0.3s ease;
        }
        .narrative-card:hover {
            border-top-color: rgba(199, 210, 254, 0.4);
            box-shadow: 0 28px 60px rgba(0,0,0,0.92), 0 0 44px -10px rgba(129, 140, 248, 0.26), inset 0 1px 0 rgba(255,255,255,0.17);
        }
        .narrative-card::after {
            content: '✦';
            position: absolute;
            top: 14px;
            right: 18px;
            font-size: 0.78rem;
            color: rgba(199, 210, 254, 0.35);
            pointer-events: none;
        }
        .turn-divider {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 0.75rem;
            margin: 0.25rem auto 1.15rem auto;
            opacity: 0.52;
            max-width: 240px;
        }
        .turn-divider::before,
        .turn-divider::after {
            content: '';
            height: 1px;
            flex: 1;
            background: linear-gradient(90deg, transparent, rgba(165, 180, 252, 0.65), transparent);
        }
    </style>
</head>
<body class="flex flex-col text-moon-base font-sans relative">

    <div class="ambient-bg" id="ambient-sky"></div>
    <div class="moon-orb" id="moon-orb"></div>
    <svg class="constellation-lines hidden md:block" viewBox="0 0 340 220" fill="none" aria-hidden="true">
        <g stroke="rgba(199, 210, 254, 0.35)" stroke-width="0.9" stroke-dasharray="2 3">
            <line x1="42" y1="54" x2="108" y2="38" />
            <line x1="108" y1="38" x2="165" y2="76" />
            <line x1="165" y1="76" x2="238" y2="52" />
            <line x1="165" y1="76" x2="146" y2="138" />
            <line x1="146" y1="138" x2="215" y2="156" />
        </g>
        <g fill="rgba(224, 231, 255, 0.75)">
            <circle cx="42" cy="54" r="1.8" />
            <circle cx="108" cy="38" r="2.2" />
            <circle cx="165" cy="76" r="2.4" />
            <circle cx="238" cy="52" r="1.7" />
            <circle cx="146" cy="138" r="1.9" />
            <circle cx="215" cy="156" r="1.6" />
        </g>
    </svg>
    <div class="moonlight-rays"></div>
    <div class="silverpelt-band"></div>
    <div class="starfield-layer" id="starfield"></div>
    <div class="constellation-overlay"></div>
    <div class="forest-mist"></div>
    <div class="woodland-horizon" aria-hidden="true">
        <svg viewBox="0 0 1440 160" preserveAspectRatio="none">
            <path fill="rgba(4, 10, 18, 0.72)" d="M0,160 L0,118 L32,102 L58,116 L96,86 L130,114 L168,94 L205,118 L248,78 L286,112 L332,90 L375,118 L420,82 L462,115 L510,92 L556,120 L608,74 L654,114 L705,88 L752,116 L804,76 L852,112 L902,89 L948,118 L1002,80 L1048,114 L1098,92 L1145,118 L1198,74 L1246,112 L1296,88 L1344,116 L1395,84 L1440,110 L1440,160 Z"/>
            <path fill="rgba(2, 5, 10, 0.92)" d="M0,160 L0,132 L45,118 L85,134 L135,108 L180,132 L232,112 L280,136 L338,104 L390,134 L445,114 L498,136 L560,102 L615,134 L675,112 L732,136 L792,100 L848,134 L910,114 L968,136 L1030,104 L1088,134 L1148,112 L1208,136 L1270,102 L1330,134 L1388,114 L1440,128 L1440,160 Z"/>
        </svg>
    </div>
    <div class="motes-container" id="motes"></div>
    <div id="damage-overlay" class="fixed inset-0 pointer-events-none z-[90] transition-opacity duration-300 opacity-0"></div>

    <!-- Setup Screen -->
    <div id="setup-screen" class="fixed inset-0 z-[60] flex items-center justify-center bg-forest-950/92 backdrop-blur-3xl transition-opacity duration-700 p-4">
        <div id="setup-glow" class="absolute w-[760px] h-[760px] bg-amber-500/15 rounded-full blur-[160px] pointer-events-none animate-pulse-slow transition-colors duration-1000"></div>

        <div class="glass-panel p-7 md:p-11 rounded-[2.25rem] max-w-lg w-full relative shadow-[0_35px_90px_rgba(0,0,0,0.95)] animate-fade-in-up border-t-white/20 bg-[#04070d]/95 overflow-hidden">
            <div class="absolute inset-x-0 top-0 h-px bg-gradient-to-r from-transparent via-mystic-300/70 to-transparent"></div>
            <div class="absolute -top-24 left-1/2 -translate-x-1/2 w-72 h-40 bg-mystic-400/15 rounded-full blur-3xl pointer-events-none"></div>

            <!-- StarClan Crest -->
            <div class="flex justify-center mb-4 relative z-10">
                <div class="relative w-16 h-16 flex items-center justify-center animate-float">
                    <div class="absolute inset-0 rounded-full border border-dashed border-mystic-300/35 animate-spin-slow"></div>
                    <div class="w-13 h-13 p-2.5 rounded-2xl bg-gradient-to-b from-mystic-500/25 to-black/85 border border-mystic-400/40 flex items-center justify-center shadow-[0_0_32px_rgba(129,140,248,0.35)]">
                        <svg class="w-7 h-7 text-mystic-200 drop-shadow-[0_0_10px_rgba(216,180,254,0.85)]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M21 12.79A9 9 0 1111.21 3 7 7 0 0021 12.79z" />
                            <path stroke-linecap="round" stroke-linejoin="round" d="M16 5l.6 1.4L18 7l-1.4.6L16 9l-.6-1.4L14 7l1.4-.6L16 5z" fill="currentColor" />
                        </svg>
                    </div>
                </div>
            </div>

            <div class="text-center mb-8 relative z-10">
                <h1 class="font-display text-3xl sm:text-4xl md:text-5xl text-transparent bg-clip-text bg-gradient-to-r from-white via-mystic-200 to-white mb-2.5 tracking-wider drop-shadow-[0_0_18px_rgba(255,255,255,0.35)] font-bold">StarClan's Echo</h1>
                <p class="font-serif text-mystic-300/90 italic text-sm md:text-base tracking-wide">Where will your paws tread beneath Silverpelt?</p>
            </div>

            <div class="space-y-5 relative z-10">
                <div>
                    <label for="setup-prefix" class="block text-[10.5px] text-moon-dark mb-2 uppercase tracking-[0.22em] font-bold">Your Given Name</label>
                    <div class="flex items-center rounded-xl overflow-hidden glass-input transition-all">
                        <input type="text" id="setup-prefix" class="w-full bg-transparent border-none py-3.5 px-5 text-white focus:outline-none text-xl font-serif placeholder-moon-dark/30 font-medium" value="Fire" placeholder="Fire" autocomplete="off" spellcheck="false" maxlength="20">
                        <span id="setup-suffix-span" class="bg-black/85 py-3.5 px-5 text-mystic-300 font-serif text-xl border-l border-white/10 shadow-inner transition-all select-none">-kit</span>
                    </div>
                </div>

                <div>
                    <label for="setup-clan" class="block text-[10.5px] text-moon-dark mb-2 uppercase tracking-[0.22em] font-bold">Choose Your Allegiance</label>
                    <div class="relative rounded-xl overflow-hidden glass-input">
                        <select id="setup-clan" class="w-full bg-transparent border-none py-3.5 px-5 pr-11 text-white focus:outline-none appearance-none text-lg font-serif cursor-pointer tracking-wide font-medium">
                            <option value="ThunderClan" class="bg-forest-900 text-white">ThunderClan — Brave &amp; True</option>
                            <option value="ShadowClan" class="bg-forest-900 text-white">ShadowClan — Proud &amp; Cunning</option>
                            <option value="RiverClan" class="bg-forest-900 text-white">RiverClan — Graceful &amp; Clever</option>
                            <option value="WindClan" class="bg-forest-900 text-white">WindClan — Swift &amp; Loyal</option>
                            <option value="SkyClan" class="bg-forest-900 text-white">SkyClan — Resilient &amp; Agile</option>
                            <option value="Loner" class="bg-forest-900 text-white">Loner — Free &amp; Unbound</option>
                            <option value="Rogue" class="bg-forest-900 text-white">Rogue — Fierce &amp; Untamed</option>
                            <option value="Kittypet" class="bg-forest-900 text-white">Kittypet — Sheltered &amp; Curious</option>
                        </select>
                        <div class="pointer-events-none absolute inset-y-0 right-0 flex items-center px-4 text-moon-dark">
                            <svg class="w-5 h-5 opacity-80" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        </div>
                    </div>
                    <p id="setup-clan-desc" class="mt-2.5 text-xs font-serif italic text-moon-dark/85 px-1 transition-all leading-relaxed">
                        Dwellers of the sun-dappled deciduous forest, known for courage, loyalty, and fierce protection of the warrior code.
                    </p>
                </div>

                <div class="flex flex-col sm:flex-row gap-3.5 pt-6 mt-2 border-t border-white/10">
                    <button id="btn-start" type="button" class="flex-1 bg-gradient-to-br from-white via-slate-100 to-moon-base text-forest-950 font-bold text-base py-4 px-5 rounded-xl transition-all shadow-[0_0_25px_rgba(255,255,255,0.25)] hover:shadow-[0_0_40px_rgba(255,255,255,0.55)] hover:scale-[1.015] active:scale-[0.985] uppercase tracking-wider relative overflow-hidden group">
                        <span class="relative z-10">Open Your Eyes</span>
                        <div class="absolute inset-0 bg-gradient-to-r from-transparent via-white to-transparent -translate-x-full group-hover:animate-shimmer opacity-60"></div>
                    </button>
                    <button id="btn-continue" type="button" class="hidden flex-1 bg-mystic-900/40 hover:bg-mystic-500/30 text-white font-bold text-base py-4 px-5 rounded-xl border border-mystic-400/40 hover:border-mystic-300 transition-all active:scale-[0.985] uppercase tracking-wider backdrop-blur-md shadow-xl hover:shadow-[0_0_25px_rgba(129,140,248,0.3)]">
                        Awaken Saved Life
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Main Game Interface -->
    <div id="game-ui" class="flex-1 flex w-full h-full overflow-hidden hidden relative mx-auto opacity-0 transition-opacity duration-700 z-10">

        <!-- Left Sidebar: Character Vitals, World & Kin -->
        <aside id="sidebar-left" class="absolute inset-y-0 left-0 transform -translate-x-full lg:relative lg:translate-x-0 w-[315px] xl:w-[330px] h-full glass-panel flex flex-col shrink-0 transition-transform duration-300 ease-out z-40 lg:border-r border-white/10 bg-[#020408]/98 lg:bg-[#020408]/72 shadow-2xl lg:shadow-none backdrop-blur-2xl">

            <div class="p-5 lg:p-6 border-b border-white/10 bg-gradient-to-b from-black/90 to-transparent shrink-0 relative overflow-hidden">
                <div id="sidebar-clan-glow" class="absolute inset-0 opacity-25 pointer-events-none transition-all duration-700" style="background: radial-gradient(circle at top left, var(--clan-color, #a5b4fc), transparent 75%);"></div>
                <div class="flex justify-between items-start relative z-10 gap-2">
                    <div class="min-w-0 flex-1">
                        <h1 id="ui-player-name" class="font-display text-2xl xl:text-3xl text-white font-bold tracking-wide truncate drop-shadow-lg">Namekit</h1>
                        <div class="flex flex-wrap gap-1.5 mt-2.5">
                            <span id="ui-player-clan" class="text-[9px] uppercase tracking-[0.18em] font-extrabold px-2.5 py-1 rounded-md border shadow-md transition-colors bg-black/90 text-white">Clan</span>
                            <span id="ui-rank" class="text-[9px] uppercase tracking-[0.18em] text-moon-light font-bold bg-black/90 px-2.5 py-1 rounded-md border border-white/15 shadow-inner">Rank</span>
                        </div>
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">
                        <button id="btn-show-chronicle" type="button" class="text-mystic-200 hover:text-white bg-white/10 hover:bg-white/20 p-2.5 rounded-xl transition-all border border-white/15 hover:border-mystic-300/50 shadow-lg group relative" title="Book of StarClan">
                            <svg class="w-5 h-5 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.1" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"></path></svg>
                            <span class="absolute -top-1 -right-1 w-2.5 h-2.5 bg-mystic-400 rounded-full animate-pulse shadow-[0_0_10px_rgba(129,140,248,0.9)]"></span>
                        </button>
                    </div>
                </div>
            </div>

            <div class="flex-1 overflow-y-auto p-5 custom-scrollbar space-y-6 relative">

                <!-- Vitals -->
                <div class="space-y-4 relative z-10 bg-black/55 border border-white/10 rounded-2xl p-4 shadow-inner hover:border-white/15 transition-colors">
                    <!-- Health -->
                    <div class="space-y-2">
                        <div class="flex justify-between items-center gap-2">
                            <span class="text-[10.5px] uppercase tracking-[0.2em] text-moon-base/95 font-bold flex items-center gap-1.5">
                                <svg class="w-3.5 h-3.5 text-emerald-400 shrink-0 drop-shadow-[0_0_6px_rgba(52,211,153,0.6)]" fill="currentColor" viewBox="0 0 20 20"><path fill-rule="evenodd" d="M3.172 5.172a4 4 0 015.656 0L10 6.343l1.172-1.171a4 4 0 115.656 5.656L10 17.657l-6.828-6.829a4 4 0 010-5.656z" clip-rule="evenodd"></path></svg>
                                <span>Health</span>
                                <span id="ui-hp-state" class="text-[9px] font-sans font-semibold tracking-wider uppercase px-1.5 py-0.5 rounded bg-emerald-500/15 text-emerald-300 border border-emerald-400/25">Unscathed</span>
                            </span>
                            <div class="flex items-center gap-1.5">
                                <span id="ui-hp-delta" class="delta-badge opacity-0 translate-y-1 text-[10px] font-bold px-1.5 py-0.5 rounded bg-black/90"></span>
                                <span class="font-display font-bold text-white text-sm tracking-wide"><span id="ui-hp-val">100</span><span class="text-moon-dark/60 text-xs font-sans font-normal">/100</span></span>
                            </div>
                        </div>
                        <div class="h-2.5 bg-black/85 rounded-full overflow-hidden relative border border-white/10 shadow-inner">
                            <div id="ui-hp-bar" class="h-full bg-gradient-to-r from-emerald-600 via-emerald-400 to-teal-300 rounded-full transition-all duration-700 ease-out shadow-[0_0_14px_rgba(52,211,153,0.6)] relative overflow-hidden" style="width: 100%;">
                                <div class="absolute inset-0 shimmer-bar"></div>
                            </div>
                            <div class="absolute inset-0 pointer-events-none flex justify-between px-[25%]">
                                <span class="w-px h-full bg-black/45"></span>
                                <span class="w-px h-full bg-black/45"></span>
                                <span class="w-px h-full bg-black/45"></span>
                            </div>
                        </div>
                    </div>

                    <!-- Stamina / Energy -->
                    <div class="space-y-2 pt-1 border-t border-white/[0.06]">
                        <div class="flex justify-between items-center gap-2">
                            <span class="text-[10.5px] uppercase tracking-[0.2em] text-moon-base/95 font-bold flex items-center gap-1.5">
                                <svg class="w-3.5 h-3.5 text-amber-400 shrink-0 drop-shadow-[0_0_6px_rgba(251,191,36,0.6)]" fill="currentColor" viewBox="0 0 20 20"><path fill-rule="evenodd" d="M11.3 1.046A1 1 0 0112 2v5h4a1 1 0 01.82 1.573l-7 10A1 1 0 018 18v-5H4a1 1 0 01-.82-1.573l7-10a1 1 0 011.12-.38z" clip-rule="evenodd"></path></svg>
                                <span>Stamina</span>
                                <span id="ui-energy-state" class="text-[9px] font-sans font-semibold tracking-wider uppercase px-1.5 py-0.5 rounded bg-amber-500/15 text-amber-200 border border-amber-400/25">Energized</span>
                            </span>
                            <div class="flex items-center gap-1.5">
                                <span id="ui-energy-delta" class="delta-badge opacity-0 translate-y-1 text-[10px] font-bold px-1.5 py-0.5 rounded bg-black/90"></span>
                                <span class="font-display font-bold text-white text-sm tracking-wide"><span id="ui-energy-val">100</span><span class="text-moon-dark/60 text-xs font-sans font-normal">/100</span></span>
                            </div>
                        </div>
                        <div class="h-2.5 bg-black/85 rounded-full overflow-hidden relative border border-white/10 shadow-inner">
                            <div id="ui-energy-bar" class="h-full bg-gradient-to-r from-amber-600 via-amber-400 to-yellow-300 rounded-full transition-all duration-700 ease-out shadow-[0_0_14px_rgba(251,191,36,0.6)] relative overflow-hidden" style="width: 100%;">
                                <div class="absolute inset-0 shimmer-bar"></div>
                            </div>
                            <div class="absolute inset-0 pointer-events-none flex justify-between px-[25%]">
                                <span class="w-px h-full bg-black/45"></span>
                                <span class="w-px h-full bg-black/45"></span>
                                <span class="w-px h-full bg-black/45"></span>
                            </div>
                        </div>
                        <p id="ui-energy-warning" class="hidden text-[10.5px] font-serif italic text-amber-300/90 leading-snug pt-0.5">Your paws feel heavy—rest or eat to restore stamina.</p>
                    </div>
                </div>

                <!-- World & Timeline -->
                <div class="space-y-3 relative z-10">
                    <div class="text-[9px] uppercase tracking-[0.28em] text-moon-dark/90 font-bold flex items-center gap-3">
                        <span>World &amp; Territory</span><div class="h-px bg-white/10 flex-1"></div>
                    </div>
                    <div class="bg-black/60 border border-white/10 rounded-2xl p-4 text-[0.88rem] shadow-inner font-medium space-y-2.5 relative overflow-hidden hover:bg-black/70 hover:border-white/15 transition-colors">
                        <div class="flex justify-between items-center gap-2"><span class="text-moon-dark shrink-0">Condition</span> <span id="ui-status" class="text-green-400 font-bold bg-black/80 px-2.5 py-0.5 rounded-md shadow-inner text-xs border border-white/10 transition-colors truncate">Healthy</span></div>
                        <div class="flex justify-between items-center gap-2"><span class="text-moon-dark shrink-0">Age</span> <span id="ui-age" class="text-white drop-shadow-sm font-semibold">1 Moon</span></div>
                        <div class="flex justify-between items-center gap-2"><span class="text-moon-dark shrink-0">Location</span> <span id="ui-geography" class="text-mystic-200 font-bold text-right truncate drop-shadow-sm">The Nursery</span></div>
                        <div class="flex justify-between items-start gap-2"><span class="text-moon-dark shrink-0">Territory</span> <span id="ui-territory" class="text-indigo-200/90 font-semibold text-right leading-snug">Old Forest</span></div>
                        <div class="flex justify-between items-center gap-2"><span class="text-moon-dark shrink-0">Era</span> <span id="ui-era" class="text-amber-200/90 font-serif italic text-right truncate">The Prophecies Begin</span></div>
                        <div class="flex justify-between items-center gap-2"><span class="text-moon-dark shrink-0">Chapter</span> <span id="ui-sub-era" class="text-orange-300/90 font-serif text-right truncate">Into the Wild</span></div>
                        <div class="flex justify-between items-center gap-2"><span class="text-moon-dark shrink-0">Season</span> <span id="ui-season" class="text-emerald-300/90 font-medium text-right truncate">Early Newleaf</span></div>
                        <div class="flex justify-between items-center gap-2"><span class="text-moon-dark shrink-0">Time</span> <span id="ui-time" class="text-indigo-300/90 font-semibold">Dawn</span></div>
                    </div>
                </div>

                <!-- Blood & Kin -->
                <div class="space-y-3 pb-4 relative z-10">
                    <div class="text-[9px] uppercase tracking-[0.28em] text-moon-dark/90 font-bold flex items-center gap-3">
                        <span>Blood &amp; Kin</span><div class="h-px bg-white/10 flex-1"></div>
                    </div>
                    <div class="bg-black/60 border border-white/10 rounded-2xl p-4 space-y-2.5 text-[0.88rem] shadow-inner hover:bg-black/70 hover:border-white/15 transition-colors" id="ui-kin-container">
                        <!-- Injected dynamically -->
                    </div>
                </div>
            </div>
        </aside>

        <!-- Center Narrative Column -->
        <main class="flex-1 flex flex-col min-w-0 bg-transparent h-full relative z-10 lg:border-x border-white/10 shadow-2xl">

            <!-- Mobile Header -->
            <header class="lg:hidden h-14 flex items-center justify-between px-4 glass-panel shrink-0 border-b border-white/10 z-20 bg-[#020408]/98 shadow-md">
                <button type="button" onclick="ui.toggleSidebar('left')" class="p-2 text-moon-base hover:text-white bg-white/10 rounded-lg border border-white/20 transition-colors" aria-label="Open Character Panel">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path></svg>
                </button>
                <span class="font-display text-xs text-mystic-200 tracking-[0.25em] uppercase font-bold drop-shadow">StarClan's Echo</span>
                <div class="flex items-center gap-1.5">
                    <button type="button" onclick="ui.showChronicleModal()" class="p-2 text-mystic-200 hover:text-white bg-white/10 rounded-lg border border-white/20 transition-colors" aria-label="Open Book of StarClan">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"></path></svg>
                    </button>
                    <button type="button" onclick="ui.toggleSidebar('right')" class="p-2 text-moon-base hover:text-white bg-white/10 rounded-lg border border-white/20 transition-colors relative" aria-label="Open Cats Roster">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z"></path></svg>
                    </button>
                </div>
            </header>

            <!-- Story Feed -->
            <div id="chat-log" class="flex-1 overflow-y-auto p-4 md:p-6 lg:p-10 space-y-6 custom-scrollbar flex flex-col scroll-smooth w-full pb-8 relative">
                <div id="system-toast" class="sticky top-2 mx-auto max-w-md z-30 transition-all duration-300 opacity-0 -translate-y-4 pointer-events-none">
                    <div class="bg-red-900/95 backdrop-blur-md border border-red-500 text-red-100 px-5 py-2.5 rounded-xl text-sm text-center shadow-2xl font-bold">
                        <span id="system-toast-msg">Message</span>
                    </div>
                </div>
            </div>

            <!-- Floating Scroll to Bottom Button -->
            <button id="btn-scroll-bottom" type="button" class="hidden absolute bottom-36 right-6 z-25 bg-[#060c18]/90 hover:bg-mystic-900/80 text-mystic-200 hover:text-white border border-mystic-400/40 rounded-full p-2.5 shadow-[0_8px_25px_rgba(0,0,0,0.85)] backdrop-blur-xl transition-all hover:scale-105" title="Scroll to latest narrative" aria-label="Scroll to latest">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.4" d="M19 14l-7 7m0 0l-7-7m7 7V3"></path></svg>
            </button>

            <!-- StarClan Consulting Indicator -->
            <div id="loading-indicator" class="hidden px-4 md:px-8 pb-3 shrink-0 transition-opacity z-10 w-full flex justify-center">
                <div class="flex items-center justify-center space-x-2.5 bg-[#040812]/95 px-6 py-3 rounded-2xl border border-mystic-400/40 backdrop-blur-xl shadow-[0_0_28px_rgba(129,140,248,0.3)] text-starclan italic text-sm font-serif">
                    <svg class="w-4 h-4 animate-spin text-mystic-300 opacity-95 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707"></path></svg>
                    <span id="loading-stage-title" class="opacity-95 tracking-wide">StarClan is inscribing the chronicle...</span>
                    <div class="flex gap-1 ml-1">
                        <div class="w-1.5 h-1.5 bg-mystic-300 rounded-full loading-dot"></div>
                        <div class="w-1.5 h-1.5 bg-mystic-300 rounded-full loading-dot"></div>
                        <div class="w-1.5 h-1.5 bg-mystic-300 rounded-full loading-dot"></div>
                    </div>
                </div>
            </div>

            <!-- Action Input Footer -->
            <footer class="px-4 md:px-8 pb-5 md:pb-7 pt-3 shrink-0 z-20 flex flex-col relative w-full bg-gradient-to-t from-[#010203] via-[#010203]/95 to-transparent">
                <div id="dynamic-options" class="flex flex-wrap justify-center gap-2.5 mb-4 w-full empty:hidden transition-all duration-300 max-w-[var(--chat-width)] mx-auto"></div>

                <div class="relative w-full max-w-[var(--chat-width)] mx-auto group">
                    <div class="flex items-end w-full bg-[#040810]/95 backdrop-blur-3xl border border-white/20 rounded-2xl p-2 focus-within:border-mystic-400/75 focus-within:bg-[#060b16]/98 focus-within:shadow-[0_10px_35px_rgba(129,140,248,0.22)] transition-all duration-300 shadow-2xl">
                        <textarea id="action-input" rows="1" class="flex-1 bg-transparent border-none py-3 px-4 text-white placeholder-moon-dark/45 focus:outline-none font-serif resize-none custom-scrollbar text-[1.08rem] leading-relaxed min-h-[52px] max-h-[160px] transition-all" placeholder='What do you do? ("speak", (think), or ([NOTE: OOC command]))'></textarea>

                        <div class="flex items-center gap-1.5 shrink-0 ml-1">
                            <button id="btn-insert-quote" type="button" class="h-[42px] px-2.5 rounded-xl bg-white/[0.04] hover:bg-amber-400/15 text-amber-200/80 hover:text-amber-200 border border-white/10 hover:border-amber-300/40 text-xs font-sans font-semibold transition-all hidden sm:flex items-center justify-center" title='Wrap selection or insert "dialogue"'>&ldquo;&rdquo;</button>
                            <button id="btn-insert-thought" type="button" class="h-[42px] px-2.5 rounded-xl bg-white/[0.04] hover:bg-sky-400/15 text-sky-200/80 hover:text-sky-200 border border-white/10 hover:border-sky-300/40 text-xs font-sans font-semibold transition-all hidden sm:flex items-center justify-center" title="Wrap selection or insert (thought)">(&thinsp;)</button>
                            <button id="btn-insert-note" type="button" class="h-[42px] px-2.5 rounded-xl bg-white/[0.04] hover:bg-mystic-400/20 text-mystic-300/85 hover:text-mystic-200 border border-white/10 hover:border-mystic-300/45 text-[10px] font-sans font-bold tracking-wider uppercase transition-all hidden sm:flex items-center justify-center" title="Insert ([NOTE: ...]) Out-of-Character Storyteller command">NOTE</button>

                            <button id="btn-send" type="button" disabled class="bg-gradient-to-br from-mystic-500/35 to-mystic-900/55 hover:from-mystic-500/65 hover:to-mystic-500/35 text-mystic-200 hover:text-white rounded-xl p-3 transition-all shrink-0 h-[52px] w-[52px] flex items-center justify-center border border-mystic-400/40 hover:border-mystic-300 shadow-lg ml-1 disabled:opacity-25 disabled:cursor-not-allowed" aria-label="Send Action">
                                <svg class="w-5 h-5 translate-x-[1px]" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8"></path></svg>
                            </button>
                        </div>
                    </div>
                </div>
            </footer>
        </main>

        <!-- Right Sidebar: Known Cats Roster -->
        <aside id="sidebar-right" class="absolute inset-y-0 right-0 transform translate-x-full lg:relative lg:translate-x-0 w-[330px] xl:w-[345px] h-full glass-panel flex flex-col shrink-0 transition-transform duration-300 ease-out z-40 lg:border-l border-white/10 bg-[#020408]/98 lg:bg-[#020408]/72 shadow-2xl lg:shadow-none backdrop-blur-2xl">

            <div class="p-5 border-b border-white/10 shrink-0 bg-gradient-to-b from-black/90 to-transparent">
                <div class="flex p-1 bg-black/95 rounded-xl border border-white/10 shadow-[inset_0_2px_5px_rgba(0,0,0,0.8)] segmented-control relative">
                    <input type="radio" name="roster-tab" id="tab-nearby" checked>
                    <label for="tab-nearby" class="roster-tab flex-1 py-2 text-[9px] text-center font-sans uppercase tracking-[0.18em] text-moon-dark/80 font-bold relative z-10" data-tab="Nearby">Nearby <span id="tab-count-nearby" class="opacity-70"></span></label>

                    <input type="radio" name="roster-tab" id="tab-clan">
                    <label for="tab-clan" class="roster-tab flex-1 py-2 text-[9px] text-center font-sans uppercase tracking-[0.18em] text-moon-dark/80 font-bold relative z-10" data-tab="Clan">Clan <span id="tab-count-clan" class="opacity-70"></span></label>

                    <input type="radio" name="roster-tab" id="tab-world">
                    <label for="tab-world" class="roster-tab flex-1 py-2 text-[9px] text-center font-sans uppercase tracking-[0.18em] text-moon-dark/80 font-bold relative z-10" data-tab="World">World <span id="tab-count-world" class="opacity-70"></span></label>
                </div>
            </div>

            <div id="roster-list" class="flex-1 overflow-y-auto p-4 lg:p-5 space-y-3.5 custom-scrollbar relative">
                <!-- Roster items injected here -->
            </div>
        </aside>

        <!-- Mobile Drawer Backdrop -->
        <div id="mobile-overlay" class="fixed inset-0 z-30 hidden lg:hidden opacity-0 bg-black/80 backdrop-blur-md transition-opacity duration-300" onclick="ui.closeAllSidebars()"></div>
    </div>

    <!-- Book of StarClan (Chronicle Modal) -->
    <div id="chronicle-modal" class="fixed inset-0 z-[100] flex items-center justify-center opacity-0 pointer-events-none transition-opacity duration-400 bg-forest-950/95 backdrop-blur-2xl p-3 md:p-5">
        <div class="relative w-full max-w-[1520px] h-[94dvh] flex flex-col bg-[#04070d]/98 border border-mystic-400/35 rounded-3xl shadow-[0_0_100px_rgba(129,140,248,0.18)] overflow-hidden transform scale-95 transition-all duration-400" id="chronicle-panel">

            <div class="px-5 md:px-8 py-5 border-b border-white/10 flex flex-wrap justify-between items-center gap-3 bg-gradient-to-r from-black/95 to-black/75 shrink-0 shadow-xl relative z-20">
                <h2 class="font-display text-xl md:text-3xl text-white tracking-widest font-bold flex items-center gap-3 drop-shadow-[0_0_10px_rgba(255,255,255,0.2)]">
                    <svg class="w-7 h-7 md:w-8 md:h-8 text-mystic-300 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"></path></svg>
                    Book of StarClan
                </h2>
                <div class="flex items-center gap-2.5 md:gap-3">
                    <button id="btn-new-life-modal" type="button" class="bg-red-950/50 hover:bg-red-900/70 text-red-200 px-4 py-2.5 rounded-xl font-sans font-bold transition-all border border-red-500/30 flex items-center gap-2 tracking-wide uppercase text-[10px]">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"></path></svg>
                        <span>New Life</span>
                    </button>
                    <button id="btn-copy-chronicle-modal" type="button" class="bg-white/10 hover:bg-white/20 text-white px-4 md:px-5 py-2.5 rounded-xl font-sans font-bold transition-all border border-white/20 flex items-center gap-2 shadow-[0_0_15px_rgba(255,255,255,0.08)] tracking-wide uppercase text-[10px]">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.3" d="M8 5H6a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2v-1M8 5a2 2 0 002 2h2a2 2 0 002-2M8 5a2 2 0 012-2h2a2 2 0 012 2m0 0h2a2 2 0 012 2v3m2 4H10m0 0l3-3m-3 3l3 3"></path></svg>
                        Scribe Record
                    </button>
                    <button id="btn-close-chronicle" type="button" class="text-moon-base hover:text-red-400 p-2 rounded-xl hover:bg-white/10 transition-colors border border-transparent hover:border-red-400/30" aria-label="Close Chronicle">
                        <svg class="w-6 h-6 md:w-7 md:h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.4" d="M6 18L18 6M6 6l12 12"></path></svg>
                    </button>
                </div>
            </div>

            <div class="flex-1 overflow-y-auto lg:overflow-hidden p-5 md:p-7 relative z-10 min-h-0">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 md:gap-7 h-full min-h-0 relative">
                    <!-- Column 1: Identity & Bloodline -->
                    <div class="lg:col-span-3 space-y-5 lg:overflow-y-auto custom-scrollbar pr-2 pb-6 min-h-0">
                        <div class="text-center pb-5 border-b border-white/10">
                            <h3 id="chronicle-name" class="font-display text-3xl md:text-4xl text-white font-bold drop-shadow-md">Name</h3>
                            <div class="mt-3"><span id="chronicle-clan" class="text-[10px] text-white font-sans tracking-[0.22em] uppercase font-extrabold bg-black/70 px-4 py-1.5 rounded-md border border-white/20 shadow-md transition-colors">Clan • Rank</span></div>
                        </div>

                        <div class="space-y-2.5 bg-black/60 p-4.5 rounded-2xl border border-white/10 shadow-[inset_0_2px_15px_rgba(0,0,0,0.6)]">
                            <h4 class="text-[10px] uppercase tracking-[0.25em] text-mystic-300 font-bold mb-3.5 flex items-center gap-2"><span class="w-1.5 h-1.5 bg-mystic-400 rounded-full"></span> Vitals &amp; World</h4>
                            <div class="flex justify-between items-center text-[0.92rem]"><span class="text-moon-dark">Status</span> <span id="chronicle-status" class="font-bold">Healthy</span></div>
                            <div class="flex justify-between items-center text-[0.92rem]"><span class="text-moon-dark">Age</span> <span id="chronicle-age" class="text-white font-semibold">1 Moon</span></div>
                            <div class="flex justify-between items-start text-[0.92rem] gap-2"><span class="text-moon-dark shrink-0">Territory</span> <span id="chronicle-territory" class="text-indigo-200/90 text-right leading-snug">Old Forest</span></div>
                            <div class="flex justify-between items-center text-[0.92rem]"><span class="text-moon-dark">Era</span> <span id="chronicle-era" class="text-amber-200/90 italic font-serif truncate ml-2 text-right">The Prophecies Begin</span></div>
                            <div class="flex justify-between items-center text-[0.92rem]"><span class="text-moon-dark">Chapter</span> <span id="chronicle-sub-era" class="text-orange-300/90 italic font-serif truncate ml-2 text-right">Into the Wild</span></div>
                            <div class="flex justify-between items-center text-[0.92rem]"><span class="text-moon-dark">Season</span> <span id="chronicle-season" class="text-emerald-300 text-right truncate ml-2">Early Newleaf</span></div>
                            <div class="flex justify-between items-center text-[0.92rem] mt-2 pt-2.5 border-t border-white/10"><span class="text-moon-dark">Health</span> <span id="chronicle-hp" class="text-white font-bold">100/100</span></div>
                            <div class="flex justify-between items-center text-[0.92rem]"><span class="text-moon-dark">Stamina</span> <span id="chronicle-en" class="text-white font-bold">100/100</span></div>
                        </div>

                        <div class="space-y-2.5 bg-black/60 p-4.5 rounded-2xl border border-white/10 shadow-[inset_0_2px_15px_rgba(0,0,0,0.6)]">
                            <h4 class="text-[10px] uppercase tracking-[0.25em] text-mystic-300 font-bold mb-3.5 flex items-center gap-2"><span class="w-1.5 h-1.5 bg-mystic-400 rounded-full"></span> Blood &amp; Kin</h4>
                            <div id="chronicle-kin" class="text-[0.92rem] space-y-2.5"></div>
                        </div>
                    </div>

                    <!-- Column 2: The Tale So Far -->
                    <div class="lg:col-span-6 bg-[#020407]/95 border border-mystic-500/25 rounded-3xl p-6 lg:p-9 shadow-[0_0_50px_rgba(0,0,0,0.9),inset_0_0_30px_rgba(255,255,255,0.03)] flex flex-col h-full min-h-[320px] lg:min-h-0 lg:overflow-hidden relative">
                        <div class="absolute inset-0 bg-gradient-to-b from-mystic-900/10 to-transparent rounded-3xl pointer-events-none opacity-70"></div>
                        <h4 class="font-display text-2xl md:text-3xl text-mystic-200 border-b border-mystic-500/30 pb-4 mb-5 shrink-0 text-center tracking-[0.15em] font-bold flex items-center justify-center gap-3">
                            <span class="w-10 h-px bg-gradient-to-r from-transparent to-mystic-400/60"></span>
                            The Tale So Far
                            <span class="w-10 h-px bg-gradient-to-l from-transparent to-mystic-400/60"></span>
                        </h4>
                        <div id="chronicle-text" class="story-text font-serif text-left flex-1 overflow-y-auto custom-scrollbar pr-4 text-[1.08rem] md:text-[1.12rem] text-moon-light drop-shadow-sm min-h-0">
                        </div>
                    </div>

                    <!-- Column 3: Notable Bonds -->
                    <div class="lg:col-span-3 flex flex-col lg:overflow-hidden min-h-0 pb-4">
                        <h4 class="text-[10.5px] uppercase tracking-[0.25em] text-moon-light/90 font-bold flex items-center gap-3 mb-4 shrink-0">
                            <span>Notable Bonds</span><div class="h-px bg-white/20 flex-1"></div>
                        </h4>
                        <div id="chronicle-bonds-list" class="space-y-3.5 overflow-y-auto custom-scrollbar pr-2 flex-1 min-h-0">
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Ambient Silverpelt Motes, Twinkling Stars & Shooting Stars
        function createMotes() {
            const container = document.getElementById('motes');
            for (let i = 0; i < 34; i++) {
                const mote = document.createElement('div');
                mote.className = i % 5 === 0 ? 'mote firefly' : 'mote';
                const size = Math.random() * 4.5 + 2;
                mote.style.width = `${size}px`;
                mote.style.height = `${size}px`;
                mote.style.left = `${Math.random() * 100}vw`;
                mote.style.animationDuration = `${Math.random() * 16 + 14}s`;
                mote.style.animationDelay = `${Math.random() * -18}s`;
                container.appendChild(mote);
            }

            const starfield = document.getElementById('starfield');
            if (starfield) {
                const starTints = ['#ffffff', '#e0e7ff', '#f3e8ff', '#fef3c7'];
                for (let i = 0; i < 55; i++) {
                    const star = document.createElement('div');
                    star.className = 'star-dot';
                    const size = Math.random() * 2.2 + 0.8;
                    star.style.width = `${size}px`;
                    star.style.height = `${size}px`;
                    star.style.left = `${Math.random() * 100}%`;
                    star.style.top = `${Math.random() * 72}%`;
                    star.style.backgroundColor = starTints[i % starTints.length];
                    star.style.boxShadow = `0 0 ${size * 3}px ${starTints[i % starTints.length]}`;
                    star.style.animationDuration = `${Math.random() * 4 + 3}s`;
                    star.style.animationDelay = `${Math.random() * -6}s`;
                    starfield.appendChild(star);
                }
                for (let s = 0; s < 2; s++) {
                    const meteor = document.createElement('div');
                    meteor.className = 'shooting-star';
                    meteor.style.top = `${10 + s * 18}%`;
                    meteor.style.left = `${65 + s * 22}%`;
                    meteor.style.animationDelay = `${s * 7.5 + 2}s`;
                    starfield.appendChild(meteor);
                }
            }
        }
        createMotes();

        const STORAGE_KEY = 'warriors_rpg_save_v26';

        const State = {
            player: {
                prefix: '',
                suffix: 'kit',
                clan: '',
                clan_color_hex: '#a5b4fc',
                hp: 100,
                energy: 100,
                rank: 'Kit',
                moons: 1,
                status: 'Healthy',
                kin: { parents: [], siblings: [], mates: [], kits: [] }
            },
            world: {
                season: 'Early Newleaf',
                time: 'Dawn',
                geography: 'The Nursery',
                territory: 'Old Forest — Sun-Dappled Ravine & Oak Woods',
                era: 'The Prophecies Begin',
                sub_era: 'Into the Wild'
            },
            chatHistory: [],
            isProcessing: false,
            rosterData: [],
            groupColors: {},
            currentTab: 'Nearby',
            memorySummary: "",
            uiLogs: [],
            lastSuggestedActions: [],
            lastFailedAction: "",
            prevHp: 100,
            prevEnergy: 100
        };

        // Canonical Allegiance Color Palette
        const ALLEGIANCE_COLORS = {
            'thunderclan': '#fbbf24',
            'shadowclan': '#f87171',
            'riverclan': '#60a5fa',
            'windclan': '#34d399',
            'skyclan': '#a78bfa',
            'loner': '#94a3b8',
            'rogue': '#f97316',
            'kittypet': '#f472b6',
            'starclan': '#d8b4fe',
            'bloodclan': '#ef4444'
        };

        const clanDescriptions = {
            'ThunderClan': 'Dwellers of the sun-dappled deciduous forest, known for courage, loyalty, and fierce protection of the warrior code.',
            'ShadowClan': 'Stalkers of the dark pine marshes, proud, secretive, and resilient in the harshest leaf-bare.',
            'RiverClan': 'Masters of the rushing river and reeds, sleek swimmers blessed with abundance and quiet grace.',
            'WindClan': 'Runners of the open, wind-swept moorland—swift, hardy, and closest to the stars of Silverpelt.',
            'SkyClan': 'Agile leapers of the gorge and high branches, fiercely independent and adaptable.',
            'Loner': 'Free-roaming cats bound to no Clan code, surviving by wit and quiet solitude.',
            'Rogue': 'Hardened outcasts and wanderers who answer to no leader and take what they need to survive.',
            'Kittypet': 'Soft-furred companions of housefolk, living in warmth and comfort beyond the wild forest edge.'
        };

        // Unified group color resolver: guarantees player and any Clan/World cat of the same group share the exact same color
        const getClanColor = (clanName, preferredHex = null) => {
            if (!clanName) return '#a5b4fc';
            const norm = String(clanName).trim().toLowerCase();
            if (!norm) return '#a5b4fc';

            if (ALLEGIANCE_COLORS[norm]) return ALLEGIANCE_COLORS[norm];
            for (const [key, hex] of Object.entries(ALLEGIANCE_COLORS)) {
                if (norm.includes(key)) return hex;
            }

            if (!State.groupColors || typeof State.groupColors !== 'object') {
                State.groupColors = {};
            }

            const existingCat = (State.rosterData || []).find(c =>
                c && c.clan && String(c.clan).trim().toLowerCase() === norm && c.group_color_hex
            );
            if (existingCat && /^#[0-9a-f]{6}$/i.test(existingCat.group_color_hex)) {
                State.groupColors[norm] = existingCat.group_color_hex;
                return existingCat.group_color_hex;
            }

            if (State.groupColors[norm]) {
                return State.groupColors[norm];
            }

            if (preferredHex && /^#[0-9a-f]{6}$/i.test(String(preferredHex).trim())) {
                State.groupColors[norm] = String(preferredHex).trim();
                return State.groupColors[norm];
            }

            let hash = 0;
            for (let i = 0; i < norm.length; i++) {
                hash = norm.charCodeAt(i) + ((hash << 5) - hash);
            }
            const generated = `hsl(${Math.abs(hash % 360)}, 74%, 64%)`;
            State.groupColors[norm] = generated;
            return generated;
        };

        const resolvePlayerColor = (playerObj = State.player) => {
            return getClanColor(playerObj?.clan, playerObj?.clan_color_hex);
        };

        const isNonClanAllegiance = (clanName) => {
            const c = String(clanName || '').trim().toLowerCase();
            return c === 'loner' || c === 'rogue' || c === 'kittypet';
        };

        const cleanChapterTitle = (rawChapter) => {
            if (!rawChapter) return 'Into the Wild';
            return String(rawChapter).replace(/\s+/g, ' ').trim() || 'Into the Wild';
        };

        // Extracts spoken dialogue, private thoughts, OOC/NOTE directives, and physical actions from player input
        const parsePlayerInputChannels = (rawInput) => {
            const text = String(rawInput || '').trim();
            if (!text) return { spoken: [], thoughts: [], oocNotes: [], actionsText: '', hasOoc: false };

            const oocNotes = [];
            let remainder = text;

            // Match ([NOTE: ...]), [NOTE: ...], (NOTE: ...), (OOC: ...), [OOC: ...], ([DEV: ...])
            remainder = remainder.replace(/\(\s*\[?\s*(?:NOTE|OOC|DEV)\s*:\s*([\s\S]*?)\]?\s*\)|\[\s*(?:NOTE|OOC|DEV)\s*:\s*([\s\S]*?)\]/gi, (_, g1, g2) => {
                const note = (g1 ?? g2 ?? '').trim();
                if (note) oocNotes.push(note);
                return ' ';
            });

            // Match standalone line prefixes like OOC: ..., DEV: ..., NOTE: ...
            remainder = remainder.replace(/(?:^|\n)\s*(?:OOC|DEV|NOTE)\s*:\s*(.+)/gi, (_, g1) => {
                const note = (g1 ?? '').trim();
                if (note) oocNotes.push(note);
                return ' ';
            });

            const spoken = [];
            remainder = remainder.replace(/"([^"\n]+)"|“([^”\n]+)”/g, (_, g1, g2) => {
                const line = (g1 ?? g2 ?? '').trim();
                if (line) spoken.push(line);
                return ' ';
            });

            const thoughts = [];
            remainder = remainder.replace(/\(([^()\n]+)\)/g, (_, g1) => {
                const th = (g1 ?? '').trim();
                if (th) thoughts.push(th);
                return ' ';
            });

            const actionsText = remainder.replace(/\s+/g, ' ').trim();
            const metaQuestionRegex = /\b(ooc|out of character|storyteller|system|chronicle|tale so far|change (?:the )?(?:era|chapter|book|age|moons|rank|clan|name|status|season|time|territory|location)|edit (?:the )?(?:chronicle|tale|roster|kin)|retcon|skip \d+ moons?)\b/i;
            const hasOoc = oocNotes.length > 0 || metaQuestionRegex.test(text);

            return { spoken, thoughts, oocNotes, actionsText, hasOoc };
        };

        // Keeps kin clean while preserving all real named parents, siblings, mates, and kits
        const sanitizePlayerKin = (playerObj) => {
            if (!playerObj) return;
            if (!playerObj.kin || typeof playerObj.kin !== 'object') {
                playerObj.kin = { parents: [], siblings: [], mates: [], kits: [] };
            }
            const cleanArr = (arr) => Array.isArray(arr)
                ? arr.map(v => String(v || '').trim()).filter(v => v && !/^(none|n\/a|null|undefined|unknown)$/i.test(v))
                : [];

            playerObj.kin.parents = cleanArr(playerObj.kin.parents);
            playerObj.kin.siblings = cleanArr(playerObj.kin.siblings);
            playerObj.kin.mates = cleanArr(playerObj.kin.mates);
            playerObj.kin.kits = cleanArr(playerObj.kin.kits);
        };

        // Prevents Rogues/Loners/Kittypets from ever getting "-null", "-undefined", or duplicated suffixes
        const sanitizePlayerIdentity = (playerObj) => {
            if (!playerObj) return;
            let pre = String(playerObj.prefix || '').trim();
            if (!pre || /^(null|undefined|none)$/i.test(pre)) pre = 'Fire';
            pre = pre.replace(/(?:null|undefined)$/i, '').trim() || 'Fire';
            playerObj.prefix = pre;

            let suf = playerObj.suffix;
            if (suf === null || suf === undefined) {
                suf = '';
            } else {
                suf = String(suf).trim();
            }

            const lowerSuf = suf.toLowerCase();
            const strippedSuf = lowerSuf.replace(/^-+/, '');
            const lowerPre = pre.toLowerCase();

            if (
                isNonClanAllegiance(playerObj.clan) ||
                !suf ||
                strippedSuf === 'null' ||
                strippedSuf === 'undefined' ||
                strippedSuf === 'none' ||
                strippedSuf === 'n/a' ||
                strippedSuf === lowerPre
            ) {
                playerObj.suffix = '';
            } else {
                playerObj.suffix = suf.replace(/^-+/, '');
            }

            playerObj.clan_color_hex = resolvePlayerColor(playerObj);
            sanitizePlayerKin(playerObj);
        };

        const getPlayerFullName = (playerObj = State.player) => {
            sanitizePlayerIdentity(playerObj);
            return `${playerObj.prefix}${playerObj.suffix}`;
        };

        // Deterministic Feline Stamina & Health Physics Engine
        const VitalsEngine = {
            inferExertionTier: (actionText, aiTier) => {
                const allowed = ['rest', 'feed', 'passive', 'light', 'moderate', 'heavy', 'extreme'];
                const cleaned = String(aiTier || '').trim().toLowerCase();
                if (allowed.includes(cleaned)) return cleaned;

                const low = String(actionText || '').toLowerCase();
                if (/\b(sleep|nap|curl up|doze|rest|slumber|lie down|nest)\b/.test(low)) return 'rest';
                if (/\b(eat|chew|swallow|fresh-kill|vole|mouse|thrush|squirrel|fish|bowl|kibble|feed|drink|lap|suckle|milk)\b/.test(low)) return 'feed';
                if (/\b(battle|fight|claw|bite|flee|bolted|sprint|gallop|all-out|charge)\b/.test(low)) return 'extreme';
                if (/\b(climb|leap|swim|chase|dash|run|spar|wrestle|travel|cross|bound|race)\b/.test(low)) return 'heavy';
                if (/\b(hunt|stalk|patrol|train|search|explore|track|forage|practice|pounce)\b/.test(low)) return 'moderate';
                if (/\b(listen|watch|sit|wait|blink|purr|think|observe|gaze|stay|ask|say|speak|reply|mew)\b/.test(low)) return 'passive';
                return 'light';
            },

            previewTurnVitals: (player, userAction) => {
                const currentHp = Math.max(0, Math.min(100, Math.round(Number(player.hp) ?? 100)));
                const currentEnergy = Math.max(0, Math.min(100, Math.round(Number(player.energy) ?? 100)));
                const moons = Math.max(1, Number(player.moons) || 1);
                const statusLow = String(player.status || '').toLowerCase();
                const isInjuredOrSick = /wound|bleed|injur|sick|fever|poi|greencough|whitecough/.test(statusLow);

                const tier = VitalsEngine.inferExertionTier(userAction, null);
                let energyDelta = 0;
                let passiveHpDelta = 0;

                switch (tier) {
                    case 'rest':
                        energyDelta = 50;
                        passiveHpDelta = currentHp < 100 ? (isInjuredOrSick ? 6 : 10) : 0;
                        break;
                    case 'feed':
                        energyDelta = 30;
                        passiveHpDelta = currentHp < 100 ? 4 : 0;
                        break;
                    case 'passive':
                        energyDelta = -2;
                        break;
                    case 'light':
                        energyDelta = -6;
                        break;
                    case 'moderate':
                        energyDelta = -15;
                        break;
                    case 'heavy':
                        energyDelta = -24;
                        break;
                    case 'extreme':
                        energyDelta = -34;
                        break;
                }

                if (energyDelta < 0) {
                    if (moons < 6) energyDelta = Math.round(energyDelta * 1.2);
                    else if (moons >= 96) energyDelta = Math.round(energyDelta * 1.15);
                    if (isInjuredOrSick) energyDelta -= 3;
                }

                let rawNextEnergy = currentEnergy + energyDelta;
                let exhaustionHpPenalty = 0;
                if (rawNextEnergy < 0) {
                    exhaustionHpPenalty = Math.max(-15, Math.floor(rawNextEnergy * 0.55));
                    rawNextEnergy = 0;
                }

                const nextEnergy = Math.max(0, Math.min(100, rawNextEnergy));
                const nextHp = Math.max(0, Math.min(100, currentHp + passiveHpDelta + exhaustionHpPenalty));

                let physicalNote = 'Alert, steady-pawed, and physically capable.';
                if (nextEnergy === 0) {
                    physicalNote = 'Completely drained of stamina; muscles trembling and lungs burning from exhaustion.';
                } else if (nextEnergy <= 25) {
                    physicalNote = 'Heavy-limbed and winded; every stride feels sluggish and reflexes are dulled.';
                } else if (nextEnergy <= 50) {
                    physicalNote = 'Beginning to tire; steady breath and a growing hunger in the belly.';
                } else if (tier === 'rest') {
                    physicalNote = 'Rested and refreshed after sleeping, muscles loosened and alertness restored.';
                } else if (tier === 'feed') {
                    physicalNote = 'Belly warmed with food or water, restoring strength and stamina.';
                }

                return {
                    tier,
                    predictedEnergy: nextEnergy,
                    predictedEnergyDelta: nextEnergy - currentEnergy,
                    predictedHp: nextHp,
                    physicalNote
                };
            },

            computeTurnVitals: (player, worldPlan, userAction) => {
                const currentHp = Math.max(0, Math.min(100, Math.round(Number(player.hp) ?? 100)));
                const currentEnergy = Math.max(0, Math.min(100, Math.round(Number(player.energy) ?? 100)));
                const moons = Math.max(1, Number(player.moons) || 1);
                const statusLow = String(player.status || '').toLowerCase();
                const isInjuredOrSick = /wound|bleed|injur|sick|fever|poi|greencough|whitecough/.test(statusLow);

                const tier = VitalsEngine.inferExertionTier(userAction, worldPlan?.exertion_tier);
                const directHpDelta = Math.max(-55, Math.min(45, Math.round(Number(worldPlan?.direct_hp_delta) || 0)));
                const directEnergyDelta = Math.max(-35, Math.min(40, Math.round(Number(worldPlan?.direct_energy_delta) || 0)));

                let energyDelta = 0;
                let passiveHpDelta = 0;

                switch (tier) {
                    case 'rest':
                        energyDelta = 50;
                        passiveHpDelta = currentHp < 100 ? (isInjuredOrSick ? 6 : 10) : 0;
                        break;
                    case 'feed':
                        energyDelta = 30;
                        passiveHpDelta = currentHp < 100 ? 4 : 0;
                        break;
                    case 'passive':
                        energyDelta = -2;
                        break;
                    case 'light':
                        energyDelta = -6;
                        break;
                    case 'moderate':
                        energyDelta = -15;
                        break;
                    case 'heavy':
                        energyDelta = -24;
                        break;
                    case 'extreme':
                        energyDelta = -34;
                        break;
                }

                if (energyDelta < 0) {
                    if (moons < 6) energyDelta = Math.round(energyDelta * 1.2);
                    else if (moons >= 96) energyDelta = Math.round(energyDelta * 1.15);
                    if (isInjuredOrSick) energyDelta -= 3;
                }

                let rawNextEnergy = currentEnergy + energyDelta + directEnergyDelta;
                let exhaustionHpPenalty = 0;

                if (rawNextEnergy < 0) {
                    exhaustionHpPenalty = Math.max(-15, Math.floor(rawNextEnergy * 0.55));
                    rawNextEnergy = 0;
                }

                const nextEnergy = Math.max(0, Math.min(100, rawNextEnergy));
                const totalHpDelta = directHpDelta + passiveHpDelta + exhaustionHpPenalty;
                const nextHp = Math.max(0, Math.min(100, currentHp + totalHpDelta));

                let nextStatus = player.status || 'Healthy';
                if (nextHp <= 0) {
                    nextStatus = 'Critically Wounded';
                } else if (nextEnergy === 0) {
                    nextStatus = 'Exhausted';
                } else if (nextEnergy <= 25 && !isInjuredOrSick) {
                    nextStatus = 'Weary';
                } else if ((tier === 'rest' || tier === 'feed' || nextEnergy >= 55) && (statusLow === 'exhausted' || statusLow === 'weary' || statusLow === 'tired')) {
                    nextStatus = nextHp < 70 ? 'Recovering' : 'Healthy';
                } else if (!isInjuredOrSick && nextHp >= 80 && nextEnergy > 25) {
                    nextStatus = 'Healthy';
                }

                return {
                    tier,
                    energyDelta: nextEnergy - currentEnergy,
                    hpDelta: nextHp - currentHp,
                    nextEnergy,
                    nextHp,
                    nextStatus
                };
            }
        };

        const DOM = {
            setup: document.getElementById('setup-screen'),
            setupGlow: document.getElementById('setup-glow'),
            game: document.getElementById('game-ui'),
            input: document.getElementById('action-input'),
            btnSend: document.getElementById('btn-send'),
            btnInsertQuote: document.getElementById('btn-insert-quote'),
            btnInsertThought: document.getElementById('btn-insert-thought'),
            btnInsertNote: document.getElementById('btn-insert-note'),
            chatLog: document.getElementById('chat-log'),
            rosterList: document.getElementById('roster-list'),
            dynOptions: document.getElementById('dynamic-options'),
            loading: document.getElementById('loading-indicator'),
            overlay: document.getElementById('mobile-overlay'),
            damageOverlay: document.getElementById('damage-overlay'),
            toast: document.getElementById('system-toast'),
            toastMsg: document.getElementById('system-toast-msg'),
            sidebars: { left: document.getElementById('sidebar-left'), right: document.getElementById('sidebar-right') },
            modal: document.getElementById('chronicle-modal'),
            modalPanel: document.getElementById('chronicle-panel'),
            btnShowChronicle: document.getElementById('btn-show-chronicle'),
            btnCloseChronicle: document.getElementById('btn-close-chronicle'),
            btnCopyModal: document.getElementById('btn-copy-chronicle-modal'),
            btnNewLifeModal: document.getElementById('btn-new-life-modal'),
            btnScrollBottom: document.getElementById('btn-scroll-bottom'),
            kinContainer: document.getElementById('ui-kin-container')
        };

        const ui = {
            escapeHTML: (str) => {
                if (typeof str !== 'string') return '';
                return str
                    .replace(/&/g, '&amp;')
                    .replace(/</g, '&lt;')
                    .replace(/>/g, '&gt;')
                    .replace(/"/g, '&quot;')
                    .replace(/'/g, '&#39;');
            },

            sanitizeActionOption: (opt) => {
                if (typeof opt !== 'string') return '';
                let cleaned = opt.trim().replace(/^you\s+/i, '');
                if (!cleaned) return '';
                return cleaned.charAt(0).toUpperCase() + cleaned.slice(1);
            },

            formatRichProse: (rawText) => {
                if (!rawText) return '';
                const normalized = String(rawText).replace(/\r\n/g, '\n').replace(/\\n/g, '\n');
                const lines = normalized.split('\n');

                return lines.map(line => {
                    let result = '';
                    let lastIndex = 0;
                    const tokenRegex = /(\(\s*\[?\s*(?:NOTE|OOC|DEV)\s*:[\s\S]*?\]?\s*\)|\[\s*(?:NOTE|OOC|DEV)\s*:[\s\S]*?\])|"([^"\n]+)"|“([^”\n]+)”|\(([^()\n]+)\)|\*\*([^*\n]+)\*\*|~([^~\n]+)~/gi;
                    let match;

                    while ((match = tokenRegex.exec(line)) !== null) {
                        if (match.index > lastIndex) {
                            result += ui.escapeHTML(line.slice(lastIndex, match.index));
                        }

                        if (match[1] !== undefined) {
                            result += `<span class="inline-block bg-mystic-950/90 text-mystic-200 border border-mystic-400/40 rounded-lg px-2 py-0.5 text-[0.86em] font-sans not-italic tracking-wide">${ui.escapeHTML(match[1])}</span>`;
                        } else if (match[2] !== undefined) {
                            result += `<span class="txt-dialogue">&quot;${ui.escapeHTML(match[2])}&quot;</span>`;
                        } else if (match[3] !== undefined) {
                            result += `<span class="txt-dialogue">“${ui.escapeHTML(match[3])}”</span>`;
                        } else if (match[4] !== undefined) {
                            result += `<span class="txt-thought">(${ui.escapeHTML(match[4])})</span>`;
                        } else if (match[5] !== undefined) {
                            result += `<strong class="txt-action">${ui.escapeHTML(match[5])}</strong>`;
                        } else if (match[6] !== undefined) {
                            result += `<span class="txt-starclan">${ui.escapeHTML(match[6])}</span>`;
                        }

                        lastIndex = tokenRegex.lastIndex;
                    }

                    if (lastIndex < line.length) {
                        result += ui.escapeHTML(line.slice(lastIndex));
                    }
                    return result;
                }).join('<br/>');
            },

            flashDelta: (elId, diff, positiveClass = 'text-emerald-300 border-emerald-500/40', negativeClass = 'text-red-300 border-red-500/40') => {
                const badge = document.getElementById(elId);
                if (!badge || !diff) return;
                badge.textContent = diff > 0 ? `+${diff}` : `${diff}`;
                badge.className = `delta-badge text-[10px] font-bold px-1.5 py-0.5 rounded bg-black/95 border shadow-lg opacity-100 translate-y-0 ${diff > 0 ? positiveClass : negativeClass}`;
                clearTimeout(badge._hideTimer);
                badge._hideTimer = setTimeout(() => {
                    badge.classList.remove('opacity-100', 'translate-y-0');
                    badge.classList.add('opacity-0', 'translate-y-1');
                }, 3200);
            },

            updateSkyAtmosphere: (timeStr) => {
                const root = document.documentElement;
                const moon = document.getElementById('moon-orb');
                const t = (timeStr || '').toLowerCase();
                if (t.includes('dawn') || t.includes('sunrise')) {
                    root.style.setProperty('--sky-top', '#211c3b');
                    root.style.setProperty('--sky-mid', '#0b0c18');
                    root.style.setProperty('--sky-horizon', 'rgba(251, 146, 60, 0.11)');
                    if (moon) { moon.style.opacity = '0.32'; moon.style.transform = 'translateY(14px) scale(0.95)'; }
                } else if (t.includes('sunhigh') || t.includes('noon') || t.includes('morning') || t.includes('day')) {
                    root.style.setProperty('--sky-top', '#10283f');
                    root.style.setProperty('--sky-mid', '#040b16');
                    root.style.setProperty('--sky-horizon', 'rgba(52, 211, 153, 0.08)');
                    if (moon) { moon.style.opacity = '0.14'; moon.style.transform = 'translateY(-10px) scale(0.88)'; }
                } else if (t.includes('dusk') || t.includes('sunset') || t.includes('twilight')) {
                    root.style.setProperty('--sky-top', '#2b1630');
                    root.style.setProperty('--sky-mid', '#090713');
                    root.style.setProperty('--sky-horizon', 'rgba(244, 114, 182, 0.10)');
                    if (moon) { moon.style.opacity = '0.45'; moon.style.transform = 'translateY(8px) scale(0.98)'; }
                } else {
                    root.style.setProperty('--sky-top', '#0b1326');
                    root.style.setProperty('--sky-mid', '#03060e');
                    root.style.setProperty('--sky-horizon', 'rgba(129, 140, 248, 0.10)');
                    if (moon) { moon.style.opacity = '0.68'; moon.style.transform = 'translateY(0px) scale(1.04)'; }
                }
            },

            cleanChronicleText: (rawChronicle) => {
                if (!rawChronicle || typeof rawChronicle !== 'string') return '';
                const paragraphs = rawChronicle
                    .replace(/\r\n/g, '\n')
                    .replace(/\\n/g, '\n')
                    .split(/\n{2,}/)
                    .map(p => p
                        .replace(/\n+/g, ' ')
                        .replace(/[ \t]+/g, ' ')
                        .replace(/\s+([,.;:!?])/g, '$1')
                        .trim()
                    )
                    .filter(Boolean);

                const seenNormalized = new Set();
                const uniqueParagraphs = [];

                for (const para of paragraphs) {
                    const norm = para.toLowerCase().replace(/[^a-z0-9\s]/g, '').replace(/\s+/g, ' ').trim();
                    if (!norm) continue;
                    if (seenNormalized.has(norm)) continue;
                    let isSubstringDuplicate = false;
                    for (const existing of seenNormalized) {
                        if (norm.length > 45 && (existing.includes(norm) || (norm.includes(existing) && existing.length > norm.length * 0.8))) {
                            isSubstringDuplicate = true;
                            break;
                        }
                    }
                    if (!isSubstringDuplicate) {
                        seenNormalized.add(norm);
                        uniqueParagraphs.push(para);
                    }
                }
                return uniqueParagraphs.join('\n\n');
            },

            getStatusColorClass: (statusStr) => {
                if (!statusStr) return 'text-green-400 border-green-500/30';
                const low = statusStr.toLowerCase();
                if (low.includes('dead') || low.includes('starclan')) return 'text-red-400 border-red-500/50';
                if (low.includes('bleed') || low.includes('wound') || low.includes('poi') || low.includes('injur') || low.includes('sick') || low.includes('fever') || low.includes('crit')) return 'text-amber-400 border-amber-500/50';
                if (low.includes('exhaust') || low.includes('starv') || low.includes('tired') || low.includes('hung') || low.includes('weary')) return 'text-yellow-200 border-yellow-500/50';
                return 'text-green-400 border-green-500/30';
            },

            getBondMeta: (relVal, isKin = false) => {
                const rel = Math.max(0, Math.min(100, Number(relVal) || 50));
                if (isKin) return { label: 'Kin', colorClass: 'text-indigo-300 border-indigo-400/40', barClass: 'bg-indigo-400' };
                if (rel >= 85) return { label: 'Devoted', colorClass: 'text-green-400 border-green-500/45', barClass: 'bg-green-500' };
                if (rel >= 62) return { label: 'Trusted', colorClass: 'text-emerald-300 border-emerald-500/35', barClass: 'bg-emerald-400' };
                if (rel <= 20) return { label: 'Bitter Foe', colorClass: 'text-red-400 border-red-500/45', barClass: 'bg-red-500' };
                if (rel <= 35) return { label: 'Rival', colorClass: 'text-orange-300 border-orange-500/40', barClass: 'bg-orange-400' };
                return { label: 'Acquaintance', colorClass: 'text-moon-base border-white/20', barClass: 'bg-slate-500' };
            },

            getKinNameSet: () => {
                const p = State.player;
                return new Set([
                    ...(p.kin?.parents || []),
                    ...(p.kin?.siblings || []),
                    ...(p.kin?.mates || []),
                    ...(p.kin?.kits || [])
                ].map(n => String(n).trim().toLowerCase()));
            },

            // Strictly enforces Nearby (physically present right now), Clan (same current Clan/group), and World (everyone else)
            normalizeRosterCategories: () => {
                const playerFullNorm = getPlayerFullName().trim().toLowerCase();
                const playerPreNorm = (State.player.prefix || '').trim().toLowerCase();
                const playerClanNorm = String(State.player.clan || '').trim().toLowerCase();

                State.rosterData = (State.rosterData || [])
                    .filter(cat => {
                        if (!cat || !cat.name) return false;
                        const n = cat.name.trim().toLowerCase();
                        return n !== playerFullNorm && n !== playerPreNorm;
                    })
                    .map(cat => {
                        const rawCat = String(cat.category || '').trim().toLowerCase();
                        const catClanNorm = String(cat.clan || '').trim().toLowerCase();
                        let normalizedCat = 'World';

                        if (rawCat === 'nearby') {
                            normalizedCat = 'Nearby';
                        } else if (playerClanNorm && catClanNorm === playerClanNorm) {
                            normalizedCat = 'Clan';
                        } else {
                            normalizedCat = 'World';
                        }

                        return {
                            ...cat,
                            name: cat.name.trim(),
                            category: normalizedCat,
                            group_color_hex: getClanColor(cat.clan, cat.group_color_hex)
                        };
                    });
            },

            updateStats: () => {
                const p = State.player;
                const fullName = getPlayerFullName(p);
                document.getElementById('ui-player-name').textContent = fullName;

                const clanEl = document.getElementById('ui-player-clan');
                clanEl.textContent = p.clan;
                const activeColor = resolvePlayerColor(p);
                p.clan_color_hex = activeColor;
                clanEl.style.color = activeColor;
                clanEl.style.backgroundColor = `${activeColor}1c`;
                clanEl.style.borderColor = `${activeColor}60`;
                document.getElementById('sidebar-clan-glow').style.background = `radial-gradient(circle at top left, ${activeColor}, transparent 75%)`;

                document.getElementById('ui-rank').textContent = p.rank;

                const hpVal = Math.max(0, Math.min(100, Math.round(Number(p.hp) ?? 0)));
                const hpDiff = hpVal - State.prevHp;
                if (hpDiff < 0) {
                    DOM.damageOverlay.classList.remove('opacity-0');
                    DOM.damageOverlay.classList.add('bg-red-500/25', 'animate-damage');
                    setTimeout(() => {
                        DOM.damageOverlay.classList.add('opacity-0');
                        DOM.damageOverlay.classList.remove('bg-red-500/25', 'animate-damage');
                    }, 550);
                }
                if (hpDiff !== 0) ui.flashDelta('ui-hp-delta', hpDiff);
                State.prevHp = hpVal;

                document.getElementById('ui-hp-val').textContent = hpVal;
                const hpBar = document.getElementById('ui-hp-bar');
                const hpStateEl = document.getElementById('ui-hp-state');
                hpBar.style.width = `${hpVal}%`;
                if (hpVal <= 25) {
                    hpBar.className = 'h-full bg-gradient-to-r from-red-600 via-rose-500 to-red-400 rounded-full transition-all duration-700 ease-out shadow-[0_0_14px_rgba(244,63,94,0.8)] relative overflow-hidden';
                    if (hpStateEl) {
                        hpStateEl.textContent = hpVal === 0 ? 'Fallen' : 'Critical';
                        hpStateEl.className = 'text-[9px] font-sans font-semibold tracking-wider uppercase px-1.5 py-0.5 rounded bg-red-500/20 text-red-300 border border-red-400/35';
                    }
                } else if (hpVal <= 60) {
                    hpBar.className = 'h-full bg-gradient-to-r from-amber-500 via-yellow-400 to-amber-300 rounded-full transition-all duration-700 ease-out shadow-[0_0_12px_rgba(251,191,36,0.6)] relative overflow-hidden';
                    if (hpStateEl) {
                        hpStateEl.textContent = 'Wounded';
                        hpStateEl.className = 'text-[9px] font-sans font-semibold tracking-wider uppercase px-1.5 py-0.5 rounded bg-amber-500/20 text-amber-200 border border-amber-400/30';
                    }
                } else if (hpVal < 90) {
                    hpBar.className = 'h-full bg-gradient-to-r from-emerald-600 via-emerald-400 to-teal-300 rounded-full transition-all duration-700 ease-out shadow-[0_0_12px_rgba(52,211,153,0.55)] relative overflow-hidden';
                    if (hpStateEl) {
                        hpStateEl.textContent = 'Scratched';
                        hpStateEl.className = 'text-[9px] font-sans font-semibold tracking-wider uppercase px-1.5 py-0.5 rounded bg-teal-500/15 text-teal-200 border border-teal-400/25';
                    }
                } else {
                    hpBar.className = 'h-full bg-gradient-to-r from-emerald-600 via-emerald-400 to-teal-300 rounded-full transition-all duration-700 ease-out shadow-[0_0_14px_rgba(52,211,153,0.6)] relative overflow-hidden';
                    if (hpStateEl) {
                        hpStateEl.textContent = 'Unscathed';
                        hpStateEl.className = 'text-[9px] font-sans font-semibold tracking-wider uppercase px-1.5 py-0.5 rounded bg-emerald-500/15 text-emerald-300 border border-emerald-400/25';
                    }
                }

                const enVal = Math.max(0, Math.min(100, Math.round(Number(p.energy) ?? 0)));
                const enDiff = enVal - State.prevEnergy;
                if (enDiff !== 0) ui.flashDelta('ui-energy-delta', enDiff, 'text-amber-200 border-amber-500/40', 'text-orange-300 border-orange-500/40');
                State.prevEnergy = enVal;

                document.getElementById('ui-energy-val').textContent = enVal;
                const enBar = document.getElementById('ui-energy-bar');
                const enStateEl = document.getElementById('ui-energy-state');
                const enWarnEl = document.getElementById('ui-energy-warning');
                enBar.style.width = `${enVal}%`;
                if (enVal <= 20) {
                    enBar.className = 'h-full bg-gradient-to-r from-red-600 via-orange-500 to-amber-400 rounded-full transition-all duration-700 ease-out shadow-[0_0_14px_rgba(249,115,22,0.8)] relative overflow-hidden';
                    if (enStateEl) {
                        enStateEl.textContent = enVal === 0 ? 'Exhausted' : 'Drained';
                        enStateEl.className = 'text-[9px] font-sans font-semibold tracking-wider uppercase px-1.5 py-0.5 rounded bg-red-500/20 text-red-300 border border-red-400/35';
                    }
                    if (enWarnEl) enWarnEl.classList.remove('hidden');
                } else if (enVal <= 50) {
                    enBar.className = 'h-full bg-gradient-to-r from-orange-500 via-amber-400 to-yellow-300 rounded-full transition-all duration-700 ease-out shadow-[0_0_12px_rgba(245,158,11,0.55)] relative overflow-hidden';
                    if (enStateEl) {
                        enStateEl.textContent = 'Winded';
                        enStateEl.className = 'text-[9px] font-sans font-semibold tracking-wider uppercase px-1.5 py-0.5 rounded bg-orange-500/20 text-orange-200 border border-orange-400/30';
                    }
                    if (enWarnEl) enWarnEl.classList.add('hidden');
                } else if (enVal < 85) {
                    enBar.className = 'h-full bg-gradient-to-r from-amber-600 via-amber-400 to-yellow-300 rounded-full transition-all duration-700 ease-out shadow-[0_0_12px_rgba(251,191,36,0.55)] relative overflow-hidden';
                    if (enStateEl) {
                        enStateEl.textContent = 'Steady';
                        enStateEl.className = 'text-[9px] font-sans font-semibold tracking-wider uppercase px-1.5 py-0.5 rounded bg-amber-500/15 text-amber-200 border border-amber-400/25';
                    }
                    if (enWarnEl) enWarnEl.classList.add('hidden');
                } else {
                    enBar.className = 'h-full bg-gradient-to-r from-amber-600 via-amber-400 to-yellow-300 rounded-full transition-all duration-700 ease-out shadow-[0_0_14px_rgba(251,191,36,0.6)] relative overflow-hidden';
                    if (enStateEl) {
                        enStateEl.textContent = 'Energized';
                        enStateEl.className = 'text-[9px] font-sans font-semibold tracking-wider uppercase px-1.5 py-0.5 rounded bg-amber-500/15 text-amber-200 border border-amber-400/25';
                    }
                    if (enWarnEl) enWarnEl.classList.add('hidden');
                }

                const statusEl = document.getElementById('ui-status');
                statusEl.textContent = p.status || 'Healthy';
                statusEl.className = `${ui.getStatusColorClass(p.status)} font-bold bg-black/80 px-2.5 py-0.5 rounded-md shadow-inner text-xs border transition-colors truncate`;

                const cleanedChapter = cleanChapterTitle(State.world.sub_era);
                State.world.sub_era = cleanedChapter;

                document.getElementById('ui-geography').textContent = State.world.geography || 'Unknown Location';
                document.getElementById('ui-territory').textContent = State.world.territory || 'Old Forest — Sun-Dappled Woods';
                document.getElementById('ui-era').textContent = State.world.era || 'The Prophecies Begin';
                document.getElementById('ui-sub-era').textContent = cleanedChapter;
                document.getElementById('ui-season').textContent = State.world.season || 'Early Newleaf';
                document.getElementById('ui-time').textContent = State.world.time || 'Dawn';
                document.getElementById('ui-age').textContent = `${p.moons} Moon${p.moons !== 1 ? 's' : ''}`;

                ui.updateSkyAtmosphere(State.world.time);

                let kinHTML = '';
                if (p.kin) {
                    const parents = p.kin.parents?.length ? ui.escapeHTML(p.kin.parents.join(', ')) : 'None';
                    const siblings = p.kin.siblings?.length ? ui.escapeHTML(p.kin.siblings.join(', ')) : 'None';
                    const mates = p.kin.mates?.length ? ui.escapeHTML(p.kin.mates.join(', ')) : 'None';
                    const kits = p.kin.kits?.length ? ui.escapeHTML(p.kin.kits.join(', ')) : 'None';

                    kinHTML += `<div class="flex justify-between items-start gap-2"><span class="text-moon-dark shrink-0">Parents</span> <span class="text-moon-light font-medium text-right leading-snug">${parents}</span></div>`;
                    kinHTML += `<div class="flex justify-between items-start gap-2"><span class="text-moon-dark shrink-0">Siblings</span> <span class="text-moon-light font-medium text-right leading-snug">${siblings}</span></div>`;
                    if (p.kin.mates?.length) kinHTML += `<div class="flex justify-between items-start gap-2"><span class="text-moon-dark shrink-0">Mate(s)</span> <span class="text-pink-300 font-medium text-right leading-snug">${mates}</span></div>`;
                    if (p.kin.kits?.length) kinHTML += `<div class="flex justify-between items-start gap-2"><span class="text-moon-dark shrink-0">Kits</span> <span class="text-indigo-300 font-medium text-right leading-snug">${kits}</span></div>`;
                }
                DOM.kinContainer.innerHTML = kinHTML || `<div class="text-moon-dark/60 italic text-center font-serif text-[0.9rem]">No known kin.</div>`;

                // Modal Updates
                document.getElementById('chronicle-name').textContent = fullName;
                const modClan = document.getElementById('chronicle-clan');
                modClan.textContent = `${p.clan} • ${p.rank}`;
                modClan.style.color = activeColor;
                modClan.style.borderColor = `${activeColor}70`;
                modClan.style.backgroundColor = `${activeColor}1c`;

                const cStatus = document.getElementById('chronicle-status');
                cStatus.textContent = p.status || 'Healthy';
                cStatus.className = `font-bold px-2.5 py-0.5 rounded-md border bg-black/50 text-xs ${ui.getStatusColorClass(p.status)}`;
                document.getElementById('chronicle-age').textContent = `${p.moons} Moon${p.moons !== 1 ? 's' : ''}`;
                document.getElementById('chronicle-territory').textContent = State.world.territory || 'Old Forest — Sun-Dappled Woods';
                document.getElementById('chronicle-era').textContent = State.world.era || 'The Prophecies Begin';
                document.getElementById('chronicle-sub-era').textContent = cleanedChapter;
                document.getElementById('chronicle-season').textContent = State.world.season || 'Early Newleaf';
                document.getElementById('chronicle-hp').textContent = `${hpVal}/100`;
                document.getElementById('chronicle-en').textContent = `${enVal}/100`;
                document.getElementById('chronicle-kin').innerHTML = kinHTML || `<div class="text-moon-dark/60 italic text-center font-serif text-[0.9rem]">No known kin.</div>`;

                const cleanChronicle = ui.cleanChronicleText(State.memorySummary || '');
                const formattedSummary = cleanChronicle
                    .split(/\n{2,}/)
                    .map(para => para.trim()).filter(para => para !== '')
                    .map((para, idx) => {
                        const rich = ui.formatRichProse(para);
                        if (idx === 0) {
                            return `<p class="text-moon-light drop-shadow-sm first-letter:text-4xl first-letter:font-display first-letter:text-mystic-300 first-letter:mr-1.5 first-letter:float-left">${rich}</p>`;
                        }
                        return `<p class="text-moon-light drop-shadow-sm">${rich}</p>`;
                    })
                    .join('');
                document.getElementById('chronicle-text').innerHTML = formattedSummary || "<p class='italic opacity-50 text-center mt-12 font-serif text-xl'>The pages are currently blank...</p>";

                // Chronicle Bonds Render
                const bondsContainer = document.getElementById('chronicle-bonds-list');
                const playerFullNorm = fullName.trim().toLowerCase();
                const kinNames = ui.getKinNameSet();

                const notableCats = (State.rosterData || []).filter(c => {
                    if (!c || !c.name) return false;
                    const cNorm = c.name.trim().toLowerCase();
                    if (cNorm === playerFullNorm || cNorm === (p.prefix || '').trim().toLowerCase()) return false;
                    const rel = Number(c.relationship);
                    const isKin = kinNames.has(cNorm);
                    const hasStrongBondOrRivalry = !Number.isNaN(rel) && (rel >= 62 || rel <= 35);
                    return isKin || hasStrongBondOrRivalry || c.is_notable_bond === true;
                });

                if (notableCats.length === 0) {
                    bondsContainer.innerHTML = '<p class="text-[0.95rem] italic text-moon-dark/65 text-center mt-8 font-serif px-2">No deep bonds or rivalries forged yet. Interact with cats to shape your ties.</p>';
                } else {
                    bondsContainer.innerHTML = notableCats
                        .sort((a, b) => (b.relationship || 0) - (a.relationship || 0))
                        .map(c => {
                            const rel = Math.max(0, Math.min(100, Number(c.relationship) || 50));
                            const cNorm = c.name.trim().toLowerCase();
                            const isKin = kinNames.has(cNorm);
                            const bondMeta = ui.getBondMeta(rel, isKin);

                            let statusColor = 'text-green-400';
                            const statusText = c.status || 'Alive';
                            const s = statusText.toLowerCase();
                            if (s.includes('dead')) statusColor = 'text-red-400 opacity-85 line-through';
                            else if (s.includes('sick') || s.includes('injur') || s.includes('bleed') || s.includes('wound') || s.includes('poi')) statusColor = 'text-amber-400';
                            else if (s.includes('exhaust') || s.includes('tired')) statusColor = 'text-yellow-200';

                            const clanColor = getClanColor(c.clan, c.group_color_hex);

                            return `
                            <div class="roster-card bg-black/60 p-4 pl-5 rounded-2xl border border-white/10 shadow-[inset_0_1px_5px_rgba(0,0,0,0.6)] flex flex-col gap-2 hover:bg-white/5 transition-all relative overflow-hidden">
                                <div class="roster-card-accent" style="background-color: ${clanColor}"></div>
                                <div class="flex justify-between items-start relative z-10 gap-2">
                                    <div class="min-w-0">
                                        <div class="font-bold text-[1.08rem] truncate drop-shadow-sm flex items-center gap-2">
                                            <span class="${statusColor}">${ui.escapeHTML(c.name)}</span>
                                        </div>
                                        <div class="text-[9.5px] uppercase tracking-widest text-mystic-300/85 truncate font-bold mt-1">
                                            ${ui.escapeHTML(c.clan)} <span class="opacity-50 mx-1">•</span> ${ui.escapeHTML(c.rank)}
                                            ${c.age_moons !== undefined ? `<span class="opacity-50 mx-1">•</span> ${c.age_moons}m` : ''}
                                        </div>
                                    </div>
                                    <div class="flex flex-col items-end gap-1 shrink-0">
                                        <div class="${bondMeta.colorClass} font-bold font-sans bg-black/80 px-2 py-0.5 rounded-lg shadow-inner border text-[10px]">${bondMeta.label} • ${rel}</div>
                                        ${c.status ? `<span class="text-[8.5px] uppercase tracking-wider font-bold ${statusColor} bg-black/50 px-1.5 py-0.5 rounded border border-white/10">${ui.escapeHTML(c.status)}</span>` : ''}
                                    </div>
                                </div>
                                ${c.personality ? `
                                <div class="bg-mystic-950/45 border border-mystic-400/20 rounded-xl px-3 py-2 mt-1 relative z-10">
                                    <div class="text-[9px] uppercase tracking-[0.18em] text-mystic-300/85 font-bold mb-0.5">Personality</div>
                                    <p class="text-[0.86rem] text-mystic-100/95 font-sans leading-relaxed break-words whitespace-normal">${ui.escapeHTML(c.personality)}</p>
                                </div>` : ''}
                                ${c.description ? `<div class="text-[0.88rem] text-moon-base/90 font-serif italic leading-relaxed mt-1 px-0.5 break-words whitespace-normal">${ui.escapeHTML(c.description)}</div>` : ''}
                            </div>`;
                        }).join('');
                }
            },

            updateRosterUI: () => {
                ui.normalizeRosterCategories();
                DOM.rosterList.innerHTML = '';

                const nearbyCount = State.rosterData.filter(c => c.category === 'Nearby').length;
                const clanCount = State.rosterData.filter(c => c.category === 'Clan').length;
                const worldCount = State.rosterData.filter(c => c.category === 'World').length;

                const elNear = document.getElementById('tab-count-nearby');
                const elClan = document.getElementById('tab-count-clan');
                const elWorld = document.getElementById('tab-count-world');
                if (elNear) elNear.textContent = nearbyCount > 0 ? `(${nearbyCount})` : '';
                if (elClan) elClan.textContent = clanCount > 0 ? `(${clanCount})` : '';
                if (elWorld) elWorld.textContent = worldCount > 0 ? `(${worldCount})` : '';

                const filtered = State.rosterData.filter(cat =>
                    (cat.category || '').trim().toLowerCase() === State.currentTab.toLowerCase()
                );

                if (filtered.length === 0) {
                    const emptyHints = {
                        'Nearby': 'No other cats are within whisker-reach right now...',
                        'Clan': 'No other members of your current group are elsewhere yet...',
                        'World': 'No outsiders or distant Clan cats known yet...'
                    };
                    DOM.rosterList.innerHTML = `<p class="text-center text-[0.95rem] text-moon-dark/60 mt-12 italic font-serif px-3">${emptyHints[State.currentTab] || 'The shadows reveal no cats here...'}</p>`;
                    return;
                }

                const kinNames = ui.getKinNameSet();

                filtered.sort((a, b) => (b.relationship || 0) - (a.relationship || 0)).forEach((cat) => {
                    const el = document.createElement('div');
                    el.className = 'roster-card bg-black/60 p-4 pl-5 rounded-2xl border border-white/10 cursor-pointer hover:bg-white/[0.08] transition-all duration-250 group hover:border-mystic-400/50 flex flex-col shadow-[inset_0_1px_5px_rgba(0,0,0,0.7)] relative overflow-hidden';
                    el.title = `Click to address ${cat.name} in your action`;

                    const rel = Math.max(0, Math.min(100, Number(cat.relationship) || 50));
                    const isKin = kinNames.has(cat.name.trim().toLowerCase());
                    const bondMeta = ui.getBondMeta(rel, isKin);

                    let statusColor = 'text-green-400';
                    const statusText = cat.status || 'Alive';
                    const s = statusText.toLowerCase();
                    if (s.includes('dead')) statusColor = 'text-red-400 opacity-85 line-through';
                    else if (s.includes('sick') || s.includes('injur') || s.includes('wound') || s.includes('poi') || s.includes('bleed')) statusColor = 'text-amber-400';
                    else if (s.includes('exhaust') || s.includes('tired')) statusColor = 'text-yellow-200';

                    const clanColor = getClanColor(cat.clan, cat.group_color_hex);

                    el.innerHTML = `
                        <div class="roster-card-accent" style="background-color: ${clanColor}"></div>
                        <div class="flex justify-between items-start mb-2 relative z-10 gap-2">
                            <div class="min-w-0">
                                <p class="font-display text-[1.12rem] font-bold truncate group-hover:opacity-90 transition-opacity drop-shadow-sm"><span class="${statusColor}">${ui.escapeHTML(cat.name)}</span></p>
                                <p class="text-[9.5px] uppercase tracking-widest mt-0.5 font-bold truncate" style="color: ${clanColor}">
                                    ${ui.escapeHTML(cat.rank)} <span class="opacity-50 mx-1 text-moon-dark">•</span> ${ui.escapeHTML(cat.clan)}
                                    ${cat.age_moons !== undefined ? `<span class="opacity-50 mx-1 text-moon-dark">•</span> <span class="text-moon-light">${cat.age_moons}m</span>` : ''}
                                </p>
                            </div>
                            <div class="flex flex-col items-end gap-1 shrink-0">
                                <span class="text-[10px] font-bold ${bondMeta.colorClass} bg-black/80 px-2 py-0.5 rounded-md border shadow-inner" title="Bond Level">${bondMeta.label} • ${rel}</span>
                                ${cat.status ? `<span class="text-[8.5px] uppercase tracking-wider font-bold ${statusColor} bg-black/50 px-1.5 py-0.5 rounded border border-white/10">${ui.escapeHTML(cat.status)}</span>` : ''}
                            </div>
                        </div>
                        ${cat.personality ? `
                        <div class="bg-mystic-950/45 border border-mystic-400/20 rounded-xl px-3 py-2 mb-2.5 relative z-10">
                            <div class="text-[9px] uppercase tracking-[0.18em] text-mystic-300/85 font-bold mb-0.5">Personality</div>
                            <p class="text-[0.85rem] text-mystic-100/95 font-sans leading-relaxed break-words whitespace-normal">${ui.escapeHTML(cat.personality)}</p>
                        </div>` : ''}
                        ${cat.description ? `<p class="text-[0.88rem] text-moon-base/90 font-serif italic mb-3 leading-relaxed relative z-10 break-words whitespace-normal">${ui.escapeHTML(cat.description)}</p>` : ''}
                        <div class="w-full h-1.5 bg-black/90 rounded-full overflow-hidden shadow-inner mt-auto border border-white/5 relative z-10">
                            <div class="h-full ${bondMeta.barClass} transition-all duration-700 shadow-[0_0_8px_rgba(255,255,255,0.35)]" style="width: ${rel}%"></div>
                        </div>
                    `;
                    el.onclick = () => {
                        const current = DOM.input.value;
                        const hasOpenQuote = (current.match(/"/g) || []).length % 2 === 1;
                        const prefix = current && !current.endsWith(' ') && !current.endsWith('"') ? ' ' : '';
                        const quote = hasOpenQuote ? '' : '"';
                        DOM.input.value = `${current}${prefix}${quote}${cat.name}, `;
                        DOM.input.focus();
                        DOM.input.dispatchEvent(new Event('input'));
                        if (window.innerWidth < 1024) ui.closeAllSidebars();
                    };
                    DOM.rosterList.appendChild(el);
                });
            },

            renderOptions: (options) => {
                DOM.dynOptions.innerHTML = '';
                if (!options || !Array.isArray(options) || options.length === 0) return;
                const cleanedOptions = options.map(ui.sanitizeActionOption).filter(Boolean);
                State.lastSuggestedActions = cleanedOptions;

                cleanedOptions.forEach((opt, idx) => {
                    const btn = document.createElement('button');
                    btn.type = 'button';
                    btn.className = `action-chip text-moon-light px-5 py-2.5 rounded-full text-[0.92rem] font-sans font-medium max-w-full text-left sm:text-center animate-fade-in`;
                    btn.style.animationDelay = `${idx * 0.05}s`;

                    btn.innerHTML = ui.formatRichProse(opt);
                    btn.onclick = () => {
                        if (!State.isProcessing) {
                            DOM.input.value = opt;
                            app.submitAction();
                        }
                    };
                    DOM.dynOptions.appendChild(btn);
                });
            },

            renderLogHTML: (text, isPlayer, oocNote = '') => {
                const wrapper = document.createElement('div');
                wrapper.className = `w-full flex ${isPlayer ? 'justify-end' : 'justify-start'} animate-fade-in-up mb-4 story-block relative group`;

                const rawClean = String(text || '').replace(/\r\n/g, '\n').replace(/\\n/g, '\n');

                if (isPlayer) {
                    const formattedPlayer = ui.formatRichProse(rawClean);
                    const clanColor = resolvePlayerColor(State.player);
                    const trimmedUpper = rawClean.trim().toUpperCase();
                    const isPureOoc = trimmedUpper.startsWith('DEV:') ||
                        trimmedUpper.startsWith('OOC:') ||
                        trimmedUpper.startsWith('NOTE:') ||
                        /^\(\s*\[?\s*(?:NOTE|OOC|DEV)\s*:[\s\S]*\]?\s*\)$/i.test(rawClean.trim()) ||
                        /^\[\s*(?:NOTE|OOC|DEV)\s*:[\s\S]*\]$/i.test(rawClean.trim());

                    if (isPureOoc) {
                        wrapper.innerHTML = `
                            <div class="max-w-[85%] md:max-w-[72%] bg-[#0b1324]/95 border border-mystic-400/35 border-r-4 border-r-mystic-400 rounded-2xl rounded-tr-sm px-5 py-3.5 text-mystic-100 text-[0.95rem] shadow-xl text-right backdrop-blur-md">
                                <span class="text-[10px] uppercase tracking-widest text-mystic-300 font-bold block mb-1">OOC / Directive (Player)</span>
                                ${formattedPlayer}
                            </div>`;
                    } else {
                        wrapper.innerHTML = `
                            <div class="max-w-[90%] md:max-w-[78%] border-0 border-r-[3px] rounded-3xl rounded-tr-sm px-6 py-4.5 shadow-[0_12px_30px_rgba(0,0,0,0.65)] text-white font-serif text-[1.12rem] md:text-[1.18rem] leading-[1.7] backdrop-blur-xl text-right relative overflow-hidden transition-all duration-300" style="border-right-color: ${clanColor}; background-color: rgba(6, 12, 22, 0.88);">
                                <div class="absolute inset-0 opacity-20 pointer-events-none transition-opacity duration-300 group-hover:opacity-30" style="background: linear-gradient(to bottom left, ${clanColor}, transparent 78%);"></div>
                                <div class="relative z-10">${formattedPlayer}</div>
                            </div>`;
                    }
                } else {
                    const extractedInlineOoc = [];
                    const strippedNarrative = rawClean
                        .replace(/(?:\n|^)(?:OOC:|DEV:|NOTE:)\s*(.*)/gmi, (_, g1) => {
                            if (g1 && g1.trim()) extractedInlineOoc.push(g1.trim());
                            return '';
                        })
                        .replace(/\[(?:OOC|NOTE|DEV):\s*([\s\S]*?)\]/gi, (_, g1) => {
                            if (g1 && g1.trim()) extractedInlineOoc.push(g1.trim());
                            return '';
                        })
                        .trim();

                    const combinedOoc = [String(oocNote || '').trim(), ...extractedInlineOoc]
                        .filter(Boolean)
                        .join('\n\n');

                    let html = `<div class="max-w-full w-full">`;

                    const paragraphs = strippedNarrative.split(/\n\n+/).filter(p => p.trim() !== '');
                    const proseHTML = paragraphs.map(p => `<p class="mb-5 last:mb-0">${ui.formatRichProse(p.trim())}</p>`).join('');

                    if (proseHTML) {
                        html += `
                            <div class="turn-divider"><span class="text-[10px] text-mystic-300/70">✦</span></div>
                            <div class="narrative-card rounded-[1.85rem] px-6 py-6 md:px-9 md:py-8 mb-3 relative overflow-hidden">
                                <div class="absolute inset-0 bg-gradient-to-br from-white/[0.04] to-transparent pointer-events-none"></div>
                                <div class="story-text relative z-10 drop-shadow-sm text-moon-light">
                                    ${proseHTML}
                                </div>
                            </div>`;
                    }

                    // Dedicated Storyteller (OOC) window underneath the narrative: always ready, hidden when empty, visible whenever OOC is invoked/queried/commanded
                    if (combinedOoc) {
                        const oocFormatted = ui.formatRichProse(combinedOoc);
                        html += `
                            <div class="mt-2 mb-6 bg-[#0a1222]/95 border border-mystic-400/30 border-l-4 border-l-mystic-400 rounded-2xl rounded-tl-sm px-5 py-4 text-[0.94rem] text-moon-base shadow-[0_14px_34px_rgba(0,0,0,0.85)] max-w-[94%] md:max-w-[86%] relative overflow-hidden backdrop-blur-xl animate-fade-in">
                                <div class="absolute inset-0 bg-gradient-to-r from-mystic-500/14 via-transparent to-transparent pointer-events-none"></div>
                                <div class="flex items-center justify-between gap-2 mb-1.5 relative z-10">
                                    <span class="text-[10px] font-bold uppercase tracking-[0.2em] text-mystic-300 flex items-center gap-2">
                                        <svg class="w-3.5 h-3.5 text-mystic-300" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.4" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                                        Storyteller (OOC)
                                    </span>
                                    <span class="text-[9px] uppercase tracking-widest text-mystic-300/60 font-semibold">Out of Character</span>
                                </div>
                                <div class="relative z-10 leading-relaxed text-mystic-100/95 font-sans">${oocFormatted}</div>
                            </div>`;
                    } else {
                        html += `<div class="mb-3"></div>`;
                    }

                    html += `</div>`;
                    wrapper.innerHTML = html;
                }

                DOM.chatLog.appendChild(wrapper);
            },

            addLog: (text, isPlayer = false, oocNote = '') => {
                State.uiLogs.push({ text, isPlayer, oocNote });
                ui.renderLogHTML(text, isPlayer, oocNote);
                ui.scrollToBottom();
                app.save();
            },

            scrollToBottom: () => {
                setTimeout(() => DOM.chatLog.scrollTo({ top: DOM.chatLog.scrollHeight, behavior: 'smooth' }), 50);
            },

            setLoadingStage: (title) => {
                const titleEl = document.getElementById('loading-stage-title');
                if (titleEl && title) titleEl.textContent = title;
            },

            setLoading: (isLoading) => {
                State.isProcessing = isLoading;
                DOM.input.disabled = isLoading;
                DOM.btnSend.disabled = isLoading || DOM.input.value.trim() === '';

                if (isLoading) {
                    DOM.dynOptions.classList.add('opacity-0', 'pointer-events-none');
                    setTimeout(() => {
                        if (State.isProcessing) DOM.dynOptions.innerHTML = '';
                    }, 250);
                    ui.setLoadingStage('StarClan is inscribing the chronicle...');
                    DOM.loading.classList.remove('hidden');
                    ui.scrollToBottom();
                } else {
                    DOM.loading.classList.add('hidden');
                    DOM.dynOptions.classList.remove('opacity-0', 'pointer-events-none');
                    if (window.innerWidth >= 1024) setTimeout(() => DOM.input.focus(), 100);
                }
            },

            showToast: (msg, type = 'error') => {
                DOM.toastMsg.textContent = msg;
                const toastBox = DOM.toast.querySelector('div');
                toastBox.className = type === 'success'
                    ? 'bg-emerald-900/95 backdrop-blur-md border border-emerald-500 text-emerald-100 px-6 py-3 rounded-xl text-sm text-center shadow-2xl font-bold tracking-wide'
                    : 'bg-red-900/95 backdrop-blur-md border border-red-500 text-red-100 px-6 py-3 rounded-xl text-sm text-center shadow-2xl font-bold tracking-wide';

                DOM.toast.classList.remove('opacity-0', '-translate-y-4');
                setTimeout(() => DOM.toast.classList.add('opacity-0', '-translate-y-4'), 3200);
            },

            toggleSidebar: (side) => {
                const sidebar = DOM.sidebars[side];
                const isClosed = side === 'left' ? sidebar.classList.contains('-translate-x-full') : sidebar.classList.contains('translate-x-full');
                ui.closeAllSidebars();

                if (isClosed) {
                    sidebar.classList.remove(side === 'left' ? '-translate-x-full' : 'translate-x-full');
                    DOM.overlay.classList.remove('hidden');
                    setTimeout(() => DOM.overlay.classList.remove('opacity-0'), 10);
                }
            },

            closeAllSidebars: () => {
                DOM.sidebars.left.classList.add('-translate-x-full');
                DOM.sidebars.right.classList.add('translate-x-full');
                DOM.overlay.classList.add('opacity-0');
                setTimeout(() => { if (DOM.overlay.classList.contains('opacity-0')) DOM.overlay.classList.add('hidden'); }, 300);
            },

            showChronicleModal: () => {
                ui.updateStats();
                DOM.modal.classList.remove('pointer-events-none', 'opacity-0');
                DOM.modalPanel.classList.remove('scale-95');
                DOM.modalPanel.classList.add('scale-100');
            },

            hideChronicleModal: () => {
                DOM.modal.classList.add('opacity-0');
                DOM.modalPanel.classList.remove('scale-100');
                DOM.modalPanel.classList.add('scale-95');
                setTimeout(() => DOM.modal.classList.add('pointer-events-none'), 400);
            }
        };

        const api = {
            extractJSON: (str) => {
                const tryParse = (candidate) => {
                    try {
                        return JSON.parse(candidate);
                    } catch (_) {
                        const withoutTrailingCommas = candidate.replace(/,\s*([}\]])/g, '$1');
                        return JSON.parse(withoutTrailingCommas);
                    }
                };

                try {
                    return tryParse(str);
                } catch (e) {
                    const fence = '`'.repeat(3);
                    let cleaned = String(str || '').trim();
                    if (cleaned.startsWith(`${fence}json`)) cleaned = cleaned.substring(fence.length + 4);
                    else if (cleaned.startsWith(fence)) cleaned = cleaned.substring(fence.length);
                    if (cleaned.endsWith(fence)) cleaned = cleaned.substring(0, cleaned.length - fence.length);

                    try {
                        return tryParse(cleaned.trim());
                    } catch (e2) {
                        const firstBrace = cleaned.indexOf('{');
                        const lastBrace = cleaned.lastIndexOf('}');
                        if (firstBrace !== -1 && lastBrace !== -1 && lastBrace > firstBrace) {
                            return tryParse(cleaned.substring(firstBrace, lastBrace + 1));
                        }
                        throw new Error("Could not parse JSON response.");
                    }
                }
            },

            fetchGeminiWithBackoff: async (url, payload, maxRetries = 2, timeoutMs = 32000) => {
                let lastErr;
                for (let attempt = 0; attempt <= maxRetries; attempt++) {
                    const controller = new AbortController();
                    const timer = setTimeout(() => controller.abort(), timeoutMs);
                    try {
                        const response = await fetch(url, {
                            method: 'POST',
                            headers: { 'Content-Type': 'application/json' },
                            body: JSON.stringify(payload),
                            signal: controller.signal
                        });
                        clearTimeout(timer);
                        if (!response.ok) {
                            const errBody = await response.text().catch(() => '');
                            const err = new Error(`API Error ${response.status}: ${errBody.slice(0, 180)}`);
                            err.status = response.status;
                            throw err;
                        }
                        return await response.json();
                    } catch (err) {
                        clearTimeout(timer);
                        lastErr = err;
                        if (err && err.status === 400) break;
                        if (attempt < maxRetries) {
                            await new Promise(res => setTimeout(res, 1000 * Math.pow(2, attempt)));
                        }
                    }
                }
                throw lastErr;
            },

            // Builds a strictly alternating user/model turn history without bloated JSON payloads
            buildCleanContents: (latestUserPrompt) => {
                const rawWindow = State.chatHistory.slice(-12);
                const normalized = [];

                for (const msg of rawWindow) {
                    if (!msg || !msg.role || !Array.isArray(msg.parts)) continue;
                    const role = msg.role === 'model' ? 'model' : 'user';
                    let text = String(msg.parts[0]?.text || '').trim();
                    if (!text) continue;

                    if (role === 'model' && text.startsWith('{')) {
                        try {
                            const parsed = api.extractJSON(text);
                            if (parsed && parsed.narrative) {
                                text = parsed.narrative;
                            }
                        } catch (_) {}
                    }

                    if (normalized.length === 0 && role !== 'user') continue;
                    if (normalized.length > 0 && normalized[normalized.length - 1].role === role) {
                        normalized[normalized.length - 1].parts[0].text += `\n\n${text}`;
                    } else {
                        normalized.push({ role, parts: [{ text }] });
                    }
                }

                if (normalized.length > 0 && normalized[normalized.length - 1].role === 'user') {
                    normalized[normalized.length - 1].parts[0].text = latestUserPrompt;
                } else {
                    normalized.push({ role: 'user', parts: [{ text: latestUserPrompt }] });
                }

                return normalized;
            },

            callGemini: async (userAction) => {
                const apiKey = "";
                const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
                ui.setLoading(true);

                const playerFullName = getPlayerFullName();
                const isNonClan = isNonClanAllegiance(State.player.clan);
                const isKittypet = String(State.player.clan || '').trim().toLowerCase() === 'kittypet';
                const isOpeningTurn = State.chatHistory.length === 0;

                let prompt = userAction;
                if (isOpeningTurn) {
                    let settingDesc = `a 1-moon-old Kit of ${State.player.clan} in the nursery`;
                    if (isKittypet) {
                        settingDesc = `a 6-moon-old Kittypet living in a cozy housefolk garden near the forest edge`;
                    } else if (isNonClan) {
                        settingDesc = `a 6-moon-old ${State.player.clan.toLowerCase()} surviving on the edge of the wild territories`;
                    }
                    prompt = `[SYSTEM INIT] Start the story in strict SECOND-PERSON POV ("you", "your", "yourself"). You are ${playerFullName}, ${settingDesc}. Describe your immediate surroundings with rich feline sensory detail accurate to the territory map, landmarks, and season.
CRITICAL FAMILY & ROSTER REQUIREMENT: Every cat has a family! You MUST give ${playerFullName} 2 lore-authentic named parents (mother and father—or canonical parents if ${playerFullName} matches a canon character like Rusty/Firekit -> Jake & Nutmeg) and 1–2 named littermates/siblings in 'player_state.kin.parents' and 'player_state.kin.siblings' (for example, a nursing queen mother and littermates curled beside a Clan kit in the nursery, or named birth mother/father and littermates for a Loner/Rogue/Kittypet). Include all living parents and siblings in 'roster' (with rich physical 'description' and detailed 'personality'), placing any currently with ${playerFullName} in 'cats_in_scene' & 'Nearby', and any located elsewhere in 'Clan' or 'World'. NEVER add ${playerFullName} to 'roster'.`;
                }

                const vitalsPreview = isOpeningTurn
                    ? { tier: 'passive', predictedEnergy: 100, predictedEnergyDelta: 0, predictedHp: 100, physicalNote: 'Freshly awakened, alert, and full of energy.' }
                    : VitalsEngine.previewTurnVitals(State.player, userAction);

                const parsedChannels = isOpeningTurn
                    ? { spoken: [], thoughts: [], oocNotes: [], actionsText: '', hasOoc: false }
                    : parsePlayerInputChannels(userAction);

                const prevChronicleBackup = isOpeningTurn ? '' : ui.cleanChronicleText(State.memorySummary);

                const schema = {
                    type: "OBJECT",
                    properties: {
                        narrative: {
                            type: "STRING",
                            description: "Rich, immersive literary Warrior Cats prose written strictly in SECOND-PERSON POV ('you', 'your', 'yourself'). Directly answer and react to every spoken word, question, and action from the player (while keeping private (thoughts) private unless StarClan perceives them). Use \\n\\n for paragraph breaks. All spoken words in \"double quotes\", all thoughts in (parentheses)."
                        },
                        ooc_note: {
                            type: "STRING",
                            description: "Dedicated Out-of-Character (OOC) Storyteller window displayed beneath the narrative. MUST be empty string '' on normal in-character turns! Populate ONLY when the player sends ([NOTE: ...]) / OOC: / DEV:, asks if OOC/Storyteller is there, asks an out-of-character question, or commands changes to Era, Chapter, The Tale So Far, Roster, Kin, or Player stats—concisely confirming what was changed or answering their OOC question."
                        },
                        chronicle_significance: {
                            type: "STRING",
                            description: "Magnitude of this turn's events for THE TALE SO FAR: 'minor' (quiet talk/observation), 'notable' (hunt/patrol/training/bonding/meaningful exchange), 'major' (ceremony/battle/omen/border crossing/injury/major decision), or 'epochal' (era/chapter transition, multi-moon OOC time-skip, major death, Great Journey)."
                        },
                        new_turn_summary: {
                            type: "STRING",
                            description: "Polished THIRD-PERSON chronicle entry for THE TALE SO FAR (using the protagonist's name and he/she/they — NEVER 'you' or 'your'). Accurately capture what the protagonist actually said, decided, discovered, and experienced this turn. Scale length smartly to 'chronicle_significance': 1 crisp sentence for 'minor', 2-3 vivid sentences for 'notable', 4-6 rich sentences for 'major', and 1-2 sweeping paragraphs (6-10 sentences, using \\n\\n between paragraphs) for 'epochal' milestones or era/chapter transitions."
                        },
                        chronicle_override: {
                            type: "STRING",
                            description: "Leave as empty string '' on normal turns! Populate ONLY when the player explicitly commands editing, rewriting, deleting, or restructuring 'The Tale So Far' / Chronicle—in which case provide the complete updated third-person chronicle text."
                        },
                        exertion_tier: {
                            type: "STRING",
                            description: "One of: rest, feed, passive, light, moderate, heavy, extreme."
                        },
                        direct_hp_delta: {
                            type: "NUMBER",
                            description: "Direct health change from injuries/combat/falls/poison (negative, e.g. -12) or medicine-cat herbs/treatment (positive, e.g. +15). Use 0 for non-injurious turns."
                        },
                        direct_energy_delta: {
                            type: "NUMBER",
                            description: "Optional extra stamina adjustment (e.g. +15 from energizing herbs/rest, or -10 from freezing leaf-bare chill/illness). Use 0 for normal turns."
                        },
                        suggested_actions: {
                            type: "ARRAY",
                            items: { type: "STRING" },
                            description: "3-4 distinct second-person actions that DO NOT start with 'You' (start directly with an action verb like 'Pad...', 'Ask...', 'Sniff...')."
                        },
                        player_state: {
                            type: "OBJECT",
                            properties: {
                                prefix: { type: "STRING" },
                                suffix: { type: "STRING", description: "Clan suffix ONLY (e.g. 'kit', 'paw', 'heart', 'star'). MUST be empty string '' for Loner, Rogue, or Kittypet." },
                                rank: { type: "STRING" },
                                moons: { type: "NUMBER" },
                                status: { type: "STRING" },
                                clan: { type: "STRING" },
                                clan_color_hex: { type: "STRING" },
                                kin: {
                                    type: "OBJECT",
                                    properties: {
                                        parents: { type: "ARRAY", items: { type: "STRING" }, description: "Named mother and father (e.g. ['Fernpelt', 'Oakclaw']). Always preserve established parents." },
                                        siblings: { type: "ARRAY", items: { type: "STRING" }, description: "Named siblings/littermates (e.g. ['Bramblekit', 'Mosskit']). Always preserve established siblings." },
                                        mates: { type: "ARRAY", items: { type: "STRING" } },
                                        kits: { type: "ARRAY", items: { type: "STRING" } }
                                    }
                                }
                            }
                        },
                        world_state: {
                            type: "OBJECT",
                            properties: {
                                season: { type: "STRING" },
                                time: { type: "STRING" },
                                geography: { type: "STRING" },
                                territory: { type: "STRING" },
                                era: { type: "STRING", description: "Flexible Era/Arc name (e.g. 'Dawn of the Clans', 'The Prophecies Begin', 'The New Prophecy', 'Power of Three', 'Omen of the Stars', 'A Vision of Shadows', 'The Broken Code', 'A Starless Clan', 'Changing Skies', or any custom/commanded Era)." },
                                sub_era: { type: "STRING", description: "Flexible Chapter / Book name (e.g., 'Into the Wild', 'Fire and Ice', 'Chapter 4', or any custom/commanded Chapter). Never fixed—immediately update if commanded by the player." }
                            }
                        },
                        cats_in_scene: {
                            type: "ARRAY",
                            items: { type: "STRING" },
                            description: "Exact names of NPC cats physically present in the immediate scene right now. NEVER include the protagonist."
                        },
                        roster: {
                            type: "ARRAY",
                            items: {
                                type: "OBJECT",
                                properties: {
                                    name: { type: "STRING" },
                                    pastName: { type: "STRING" },
                                    clan: { type: "STRING" },
                                    group_color_hex: { type: "STRING" },
                                    rank: { type: "STRING" },
                                    age_moons: { type: "INTEGER" },
                                    description: { type: "STRING", description: "Vivid 1-2 sentence physical portrait: pelt pattern/colors, eye color, build, scars/ear-nicks/tail, posture, and voice." },
                                    relationship: { type: "NUMBER" },
                                    category: { type: "STRING", description: "Must be EXACTLY 'Nearby' (present right now), 'Clan' (same Clan/group as player, elsewhere), or 'World' (all other cats, including distant kin)." },
                                    status: { type: "STRING" },
                                    personality: { type: "STRING", description: "Rich, expressive 1-2 sentence personality portrait describing their core temperament, emotional depth, attitude toward Clanmates/outsiders, and behavioral quirks." },
                                    is_notable_bond: { type: "BOOLEAN" },
                                    is_relevant: { type: "BOOLEAN" }
                                },
                                required: ["name", "clan", "rank", "description", "relationship", "category", "age_moons", "status", "personality"]
                            }
                        }
                    },
                    required: ["narrative", "ooc_note", "chronicle_significance", "new_turn_summary", "chronicle_override", "exertion_tier", "direct_hp_delta", "direct_energy_delta", "suggested_actions", "player_state", "world_state", "cats_in_scene", "roster"]
                };

                const systemInstruction = `You are an elite literary Game Master for a canonically faithful Warrior Cats text RPG.

[COMPLETE WARRIOR CATS CANON & FLEXIBLE ERA / CHAPTER MASTERY]:
- You possess encyclopedic knowledge of every Warrior Cats era/arc, book/chapter, Super Edition, Novella, and timeline:
  1. **Dawn of the Clans**: *The Sun Trail*, *Thunder Rising*, *The First Battle*, *The Blazing Star*, *A Forest Divided*, *Path of Stars*.
  2. **The Prophecies Begin**: *Into the Wild*, *Fire and Ice*, *Forest of Secrets*, *Rising Storm*, *A Dangerous Path*, *The Darkest Hour*.
  3. **The New Prophecy**: *Midnight*, *Moonrise*, *Dawn*, *Starlight*, *Twilight*, *Sunset*.
  4. **Power of Three**: *The Sight*, *Dark River*, *Outcast*, *Eclipse*, *Long Shadows*, *Sunrise*.
  5. **Omen of the Stars**: *The Fourth Apprentice*, *Fading Echoes*, *Night Whispers*, *Sign of the Moon*, *The Forgotten Warrior*, *The Last Hope*.
  6. **A Vision of Shadows**: *The Apprentice's Quest*, *Thunder and Shadow*, *Shattered Sky*, *Darkest Night*, *River of Fire*, *The Raging Storm*.
  7. **The Broken Code**: *Lost Stars*, *The Silent Thaw*, *Veil of Shadows*, *Darkness Within*, *The Place of No Stars*, *A Light in the Mist*.
  8. **A Starless Clan**: *River*, *Sky*, *Shadow*, *Thunder*, *Wind*, *Star*.
  9. **Changing Skies**: *The Elders' Quest*, *Hidden Moon*, *Chasing Shadows*, *Guiding Light*, *False Dawn*.
- **NOTHING IS FIXED**: Both \`world_state.era\` (Era) and \`world_state.sub_era\` (Chapter) are 100% flexible! They progress naturally as story arcs unfold, AND can be changed immediately to ANY canonical or custom Era/Chapter whenever the player commands it.
- Use Google Search (\`google_search\`) whenever needed to verify exact canon events, leaders, deputies, medicine cats, deaths, or ceremonies in any book/chapter or era so canon accuracy is flawless.

[PLAYER INPUT CHANNELS & OOC / ([NOTE: ...]) COMMAND SYSTEM]:
- Every player message may contain up to four distinct channels:
  1. **Spoken Dialogue (\`"..."\`)**: Words spoken aloud. Nearby NPCs hear and react directly to every question, tone, promise, or remark.
  2. **Private Thoughts (\`(...)\`)**: Internal thoughts inside the protagonist's mind. Other living cats CANNOT hear private thoughts—they only perceive facial expressions, ear twitches, or posture!
  3. **OOC / \`([NOTE: ...])\` Directives**: Out-of-character commands or questions written via \`([NOTE: ...])\`, \`[NOTE: ...]\`, \`NOTE:\`, \`OOC:\`, \`DEV:\`, or direct meta questions to the Storyteller.
  4. **Physical Actions**: What the cat physically does.
- **THE OOC STORYTELLER WINDOW (\`ooc_note\`)**:
  - Under the narrative text sits a dedicated Out-of-Character (OOC) Storyteller window that is **always hidden (\`ooc_note: ""\`) during normal roleplay**, and **appears ONLY when**:
    - The player asks if OOC/Storyteller is present or asks an OOC question (e.g., "are you there OOC?", "what era are we in?", "who is deputy right now?"), OR
    - The player issues an OOC / \`([NOTE: ...])\` / \`DEV:\` command (across a huge range of possibilities: changing \`Era\` or \`Chapter\`, editing/rewriting/trimming \`The Tale So Far\` via \`chronicle_override\`, skipping moons/years, changing rank/name/Clan/kin/health/stamina, adding/removing/reviving/killing NPCs, altering NPC relationships/personalities/descriptions, retconning a scene, or triggering a prophecy/gathering/battle).
  - When triggered, write a clear, helpful, concise confirmation/answer in \`ooc_note\` (without putting \`[OOC:]\` inside \`narrative\`), apply every requested change accurately in the JSON state, and continue the second-person story seamlessly! If the player combined in-character action + \`([NOTE: ...])\`, fulfill the note in the state + \`ooc_note\` while keeping \`narrative\` purely immersive in-character prose.

[DEEP PLAYER ATTENTIVENESS & LITERARY STORYTELLING]:
- **Read & Honor Every Word**: Pay close, immediate attention to everything the player says, asks, or attempts. Never gloss over a question asked to an NPC, a subtle emotional cue, or a creative choice—have nearby cats react believably with genuine emotion, body language, and dialogue.
- **Evocative Feline Craft**: Write like a master Warrior Cats novelist. Ground scenes in rich feline sensory details—scents carried on the breeze (sharp pine-resin, sweet river-reed, stale fox-musk, warm milk-scent), ear-twitches, tail-signals, whisker-brushes, paw-pad textures, and shifting canopy light. Give every NPC a distinct voice, posture, and emotional subtext.

[CORE POV & ADAPTIVE CHRONICLE ("THE TALE SO FAR") RULES]:
1. STORY ('narrative'): Strict **SECOND-PERSON POV ("you", "your", "yourself")**. Address the player directly as "you". Never narrate ${playerFullName} in third-person inside 'narrative', and never put OOC tags inside 'narrative' (use 'ooc_note' instead).
2. INTELLIGENT CHRONICLE ('chronicle_significance' + 'new_turn_summary' + optional 'chronicle_override'):
   - Write 'new_turn_summary' in strict **THIRD-PERSON POV** using '${playerFullName}' and he/she/they (NEVER 'you' or 'your') so 'The Tale So Far' reads like a seamless published Warrior Cats novel.
   - Make sure 'new_turn_summary' accurately records the player's actual spoken vows, choices, discoveries, and interactions from this turn—not vague filler.
   - Dynamically scale the depth and length of 'new_turn_summary' based on how big the player's milestone or turn is:
     - \`"minor"\` (quiet dialogue, resting, small observation): 1 crisp, evocative sentence.
     - \`"notable"\` (hunting catch, patrol, training lesson, meaningful conversation/bonding): 2–3 vivid sentences.
     - \`"major"\` (ceremony, fierce battle, StarClan omen/prophecy, crossing borders, joining/leaving a Clan, pivotal revelation, severe injury): 4–6 rich literary sentences capturing the drama, player choices, and emotional stakes.
     - \`"epochal"\` (transitioning eras or chapters, multi-moon OOC time-skips, the Great Journey, death of a beloved/major cat, becoming leader/deputy/medicine cat): 1–2 sweeping, deeply descriptive paragraphs (6–10 sentences total, separated by \`\\n\\n\`) bridging everything that transpired.
   - If the player commands an edit, rewrite, or deletion to **The Tale So Far** / Chronicle, set \`chronicle_override\` to the full revised third-person chronicle text; otherwise leave \`chronicle_override\` as \`""\`.
3. DIALOGUE & THOUGHTS: Wrap ALL spoken words in double quotes ("...") and ALL internal thoughts in parentheses (...).
4. SUGGESTED ACTIONS ('suggested_actions'): 3-4 engaging, context-rich second-person actions tailored to the immediate moment that DO NOT begin with the word "You" (start directly with a verb like "Pad...", "Ask...", "Crouch...").
5. ALLEGIANCE NAMING: If the player is a Loner, Rogue, or Kittypet, 'player_state.suffix' MUST be "" (empty string). Never use "null".

[SPATIAL AWARENESS, MAP LAYOUTS & DISTANCES]:
- Maintain strict spatial continuity and realistic feline travel times:
  - **Old Forest Map**: ThunderClan camp lies in a sheltered sandy ravine/hollow in the deciduous forest (east/southeast), with Sunningrocks along the river to the west, Fourtrees in the central valley, RiverClan camp on the reed-ringed island across the river, ShadowClan camp in the dark pine marshes to the north near the Carrionplace, WindClan camp in a sandy dip on the open eastern/northern moorland, Highstones & Mothermouth far to the north past WindClan, and Twolegplace/Thunderpath bordering ThunderClan and ShadowClan.
  - **Lake Territories Map**: ThunderClan in the stone hollow, RiverClan on the marshy peninsula, WindClan on the open moor, ShadowClan in the pine forest, and the Moonpool in the hills past WindClan/ShadowClan.
- Respect realistic distances and pacing unless the player commands an OOC skip.

[CHARACTER PORTRAITS, PERSONALITIES & VOCABULARY]:
- Give EVERY NPC in 'roster' TWO distinct, richly written fields:
  1. 'personality': A nuanced, expressive 1-2 sentence psychological portrait detailing their temperament, emotional depth, how they treat others, motivations/insecurities, and signature quirks.
  2. 'description': A vivid 1-2 sentence physical portrait of their pelt color/markings, eye shade, build, scars/ear-nicks/tail length, and characteristic posture or voice.
- Kittypets use housefolk vocabulary ("housefolk", "garden", "fence", "kibble", "vet/cutter", "monster")—NOT Clan terms ("Twolegs", "fresh-kill", "warrior code") unless taught by a forest cat.
- Use \`pastName\` when an existing cat gains a new rank/name (e.g., \`Graypaw\` -> \`Graystripe\`) so their roster card evolves without duplicating.

[KIN, ROSTER CATEGORIES & GROUP COLORS]:
- Always establish and preserve authentic named parents ('player_state.kin.parents') and littermates/siblings ('player_state.kin.siblings') for ${playerFullName} (unless overridden by OOC command).
- NEVER add ${playerFullName} to 'roster' or 'cats_in_scene'.
- 'Nearby': ONLY NPC cats physically present in this immediate scene right now.
- 'Clan': NPC cats NOT present right now who belong to the player's CURRENT Clan/group (${State.player.clan}).
- 'World': NPC cats NOT present right now who belong to other Clans, groups, or territories.
- All cats in the same Clan/group share the same 'group_color_hex'.

[EXISTING THIRD-PERSON CHRONICLE ("THE TALE SO FAR")]:
"""${prevChronicleBackup || `${playerFullName}'s story is just beginning.`}"""
Return ONLY valid JSON matching the schema.`;

                try {
                    ui.setLoadingStage('StarClan is inscribing the chronicle...');

                    const rosterSnapshot = State.rosterData.map(c =>
                        `- ${c.name} (${c.clan}, ${c.rank}, ${c.age_moons}m, Status: ${c.status}, Bond: ${c.relationship}/100, Cat: ${c.category}): Personality=[${c.personality}] | Appearance=[${c.description}]`
                    ).join('\n') || 'None yet.';

                    const parsedBreakdown = isOpeningTurn ? '' : `
[PARSED PLAYER CHANNELS — READ CAREFULLY]:
- Spoken Aloud ("..."): ${parsedChannels.spoken.length ? parsedChannels.spoken.map(s => `"${s}"`).join(' | ') : 'None'}
- Private Thoughts ((...)): ${parsedChannels.thoughts.length ? parsedChannels.thoughts.map(t => `(${t})`).join(' | ') : 'None'}
- OOC / ([NOTE: ...]) Directives: ${parsedChannels.oocNotes.length ? parsedChannels.oocNotes.join(' | ') : (parsedChannels.hasOoc ? 'Possible OOC query/command detected — populate ooc_note!' : 'None (keep ooc_note as "")')}
- Physical Actions: ${parsedChannels.actionsText || 'None'}`;

                    const fullTurnPrompt = `[PLAYER'S LATEST INPUT]:
${prompt}
${parsedBreakdown}

[CURRENT STATE SNAPSHOT]
- Protagonist: ${playerFullName} | Allegiance: ${State.player.clan} | Rank: ${State.player.rank} | Age: ${State.player.moons} Moons | Health: ${State.player.hp}/100 | Stamina: ${State.player.energy}/100 | Status: ${State.player.status}
- Vitals Physics for This Turn: Action Tier='${vitalsPreview.tier}' | Projected Stamina: ${State.player.energy} -> ${vitalsPreview.predictedEnergy}/100 (${vitalsPreview.predictedEnergyDelta >= 0 ? '+' : ''}${vitalsPreview.predictedEnergyDelta}) | Physical State: ${vitalsPreview.physicalNote}
- Kin: ${JSON.stringify(State.player.kin)}
- World (Era & Chapter are flexible): ${JSON.stringify(State.world)}
- Known Roster:
${rosterSnapshot}`;

                    const requestContents = api.buildCleanContents(fullTurnPrompt);

                    let result;
                    try {
                        result = await api.fetchGeminiWithBackoff(apiUrl, {
                            contents: requestContents,
                            systemInstruction: { parts: [{ text: systemInstruction }] },
                            tools: [{ google_search: {} }],
                            generationConfig: {
                                responseMimeType: "application/json",
                                responseSchema: schema,
                                temperature: 0.76
                            }
                        }, 1, 32000);
                    } catch (primaryErr) {
                        // Fallback if endpoint rejects responseSchema alongside google_search grounding
                        result = await api.fetchGeminiWithBackoff(apiUrl, {
                            contents: requestContents,
                            systemInstruction: {
                                parts: [{
                                    text: `${systemInstruction}\n\nCRITICAL OUTPUT FORMAT: Respond with ONLY a single raw JSON object (no markdown fences, no commentary) containing exact keys: "narrative" (string), "ooc_note" (string, empty "" unless OOC/NOTE was invoked or queried), "chronicle_significance" ("minor"|"notable"|"major"|"epochal"), "new_turn_summary" (string), "chronicle_override" (string, empty "" unless rewriting chronicle), "exertion_tier" ("rest"|"feed"|"passive"|"light"|"moderate"|"heavy"|"extreme"), "direct_hp_delta" (number), "direct_energy_delta" (number), "suggested_actions" (array of 3-4 strings), "player_state" (object with prefix, suffix, rank, moons, status, clan, clan_color_hex, kin), "world_state" (object with season, time, geography, territory, era, sub_era), "cats_in_scene" (array of strings), and "roster" (array of objects with name, pastName, clan, group_color_hex, rank, age_moons, description, relationship, category, status, personality, is_notable_bond, is_relevant).`
                                }]
                            },
                            tools: [{ google_search: {} }],
                            generationConfig: {
                                temperature: 0.76
                            }
                        }, 2, 32000);
                    }

                    const rawDraftText = result?.candidates?.[0]?.content?.parts
                        ?.map(part => part.text || '')
                        .join('')
                        .trim();
                    if (!rawDraftText) {
                        throw new Error("Empty response from StarClan.");
                    }

                    const data = api.extractJSON(rawDraftText);
                    if (!data || !data.narrative || !String(data.narrative).trim()) {
                        throw new Error("Incomplete narrative returned from StarClan.");
                    }

                    // Compute deterministic Stamina & Health from exertion tier
                    const vitalsReport = VitalsEngine.computeTurnVitals(State.player, data, userAction);

                    if (data.player_state) {
                        const updatedP = { ...data.player_state };
                        if (!updatedP.prefix || !updatedP.prefix.trim()) delete updatedP.prefix;
                        const prevKin = State.player.kin || { parents: [], siblings: [], mates: [], kits: [] };
                        const nextKin = updatedP.kin || {};
                        const mergedKin = {
                            parents: Array.isArray(nextKin.parents) ? (nextKin.parents.length > 0 || parsedChannels.hasOoc ? nextKin.parents : prevKin.parents) : prevKin.parents,
                            siblings: Array.isArray(nextKin.siblings) ? (nextKin.siblings.length > 0 || parsedChannels.hasOoc ? nextKin.siblings : prevKin.siblings) : prevKin.siblings,
                            mates: Array.isArray(nextKin.mates) ? (nextKin.mates.length > 0 || parsedChannels.hasOoc ? nextKin.mates : prevKin.mates) : prevKin.mates,
                            kits: Array.isArray(nextKin.kits) ? (nextKin.kits.length > 0 || parsedChannels.hasOoc ? nextKin.kits : prevKin.kits) : prevKin.kits
                        };
                        State.player = { ...State.player, ...updatedP, kin: mergedKin };
                        sanitizePlayerIdentity(State.player);
                    } else {
                        sanitizePlayerIdentity(State.player);
                    }

                    if (isOpeningTurn) {
                        State.player.hp = 100;
                        State.player.energy = 100;
                        State.player.status = 'Healthy';
                    } else {
                        State.player.hp = vitalsReport.nextHp;
                        State.player.energy = vitalsReport.nextEnergy;
                        const aiStatusLow = String(data.player_state?.status || '').trim().toLowerCase();
                        const vitalsStatusLow = String(vitalsReport.nextStatus || '').trim().toLowerCase();
                        const isAiEchoingFatigue = ['healthy', 'exhausted', 'weary', 'tired', 'recovering', ''].includes(aiStatusLow);
                        if (vitalsStatusLow === 'critically wounded' || vitalsStatusLow === 'exhausted' || isAiEchoingFatigue) {
                            State.player.status = vitalsReport.nextStatus;
                        }
                    }

                    const prevLocation = State.world.geography;
                    const prevTime = State.world.time;
                    const prevEra = State.world.era;
                    const prevChapter = State.world.sub_era;
                    if (data.world_state) {
                        State.world = { ...State.world, ...data.world_state };
                        State.world.sub_era = cleanChapterTitle(State.world.sub_era);
                        delete State.world.chapter;
                    }

                    // Update THE TALE SO FAR: either apply player-commanded chronicle_override or weave new_turn_summary smoothly
                    const overrideRaw = String(data.chronicle_override || '').trim();
                    if (overrideRaw) {
                        const cleanedOverride = ui.cleanChronicleText(
                            overrideRaw
                                .replace(/\byou\b/gi, playerFullName)
                                .replace(/\byour\b/gi, `${playerFullName}'s`)
                        );
                        if (cleanedOverride) {
                            State.memorySummary = cleanedOverride;
                        }
                    } else {
                        const significance = String(data.chronicle_significance || 'notable').trim().toLowerCase();
                        const newSummaryClean = String(data.new_turn_summary || '')
                            .replace(/\r\n/g, '\n')
                            .replace(/\\n/g, '\n')
                            .split(/\n{2,}/)
                            .map(block => block
                                .replace(/\byou\b/gi, playerFullName)
                                .replace(/\byour\b/gi, `${playerFullName}'s`)
                                .replace(/\s+/g, ' ')
                                .trim()
                            )
                            .filter(Boolean)
                            .join('\n\n');

                        let combinedChronicle = '';
                        if (isOpeningTurn || !prevChronicleBackup) {
                            combinedChronicle = newSummaryClean;
                        } else if (!newSummaryClean) {
                            combinedChronicle = prevChronicleBackup;
                        } else {
                            const existingParas = prevChronicleBackup.split(/\n{2,}/);
                            const lastPara = existingParas[existingParas.length - 1] || '';
                            const majorShift = significance === 'major' ||
                                significance === 'epochal' ||
                                newSummaryClean.includes('\n\n') ||
                                (data.world_state?.era && data.world_state.era !== prevEra) ||
                                (State.world.sub_era && State.world.sub_era !== prevChapter);
                            const sceneChanged = (data.world_state?.geography && data.world_state.geography !== prevLocation) ||
                                (data.world_state?.time && data.world_state.time !== prevTime);
                            const shouldStartNewParagraph = majorShift || sceneChanged || lastPara.length >= 440;
                            const separator = shouldStartNewParagraph ? '\n\n' : ' ';
                            combinedChronicle = `${prevChronicleBackup}${separator}${newSummaryClean}`;
                        }

                        const updatedChronicle = ui.cleanChronicleText(combinedChronicle);
                        if (updatedChronicle) {
                            State.memorySummary = updatedChronicle;
                        }
                    }

                    // Merge & strictly categorize Roster (Nearby vs Clan vs World) and sync group colors
                    const updatedPlayerNorm = getPlayerFullName().trim().toLowerCase();
                    const updatedPlayerPreNorm = (State.player.prefix || '').trim().toLowerCase();

                    if (data.roster && Array.isArray(data.roster)) {
                        let mergedRoster = [...State.rosterData];
                        data.roster.forEach(inCat => {
                            if (!inCat || !inCat.name) return;
                            const inNameNorm = inCat.name.trim().toLowerCase();
                            if (inNameNorm === updatedPlayerNorm || inNameNorm === updatedPlayerPreNorm) return;

                            const unifiedGroupColor = getClanColor(inCat.clan, inCat.group_color_hex);
                            const pastNameNorm = inCat.pastName ? inCat.pastName.trim().toLowerCase() : null;
                            const idx = mergedRoster.findIndex(c => {
                                const cNorm = c.name.trim().toLowerCase();
                                return cNorm === inNameNorm || (pastNameNorm && cNorm === pastNameNorm);
                            });

                            const notableFlag = Boolean(inCat.is_notable_bond || (idx !== -1 && mergedRoster[idx].is_notable_bond));

                            if (inCat.is_relevant === false) {
                                if (idx !== -1) mergedRoster.splice(idx, 1);
                            } else {
                                if (idx !== -1) {
                                    mergedRoster[idx] = {
                                        ...mergedRoster[idx],
                                        ...inCat,
                                        name: inCat.name.trim(),
                                        group_color_hex: unifiedGroupColor,
                                        is_notable_bond: notableFlag
                                    };
                                    delete mergedRoster[idx].pastName;
                                } else {
                                    mergedRoster.push({
                                        ...inCat,
                                        name: inCat.name.trim(),
                                        group_color_hex: unifiedGroupColor,
                                        is_notable_bond: notableFlag
                                    });
                                }
                            }
                        });
                        State.rosterData = mergedRoster;
                    }

                    // Sync player group color with roster group color
                    const syncedPlayerColor = getClanColor(State.player.clan, data.player_state?.clan_color_hex);
                    State.player.clan_color_hex = syncedPlayerColor;

                    const cleanedScene = Array.isArray(data.cats_in_scene)
                        ? data.cats_in_scene.filter(n => {
                            const low = String(n || '').trim().toLowerCase();
                            return low && low !== updatedPlayerNorm && low !== updatedPlayerPreNorm;
                        })
                        : [];
                    const sceneSet = new Set(cleanedScene.map(n => n.trim().toLowerCase()));
                    const playerClanNorm = String(State.player.clan || '').trim().toLowerCase();

                    State.rosterData.forEach(cat => {
                        const catNorm = cat.name.trim().toLowerCase();
                        const catClanNorm = String(cat.clan || '').trim().toLowerCase();
                        cat.group_color_hex = getClanColor(cat.clan, cat.group_color_hex);
                        if (sceneSet.has(catNorm)) {
                            cat.category = 'Nearby';
                        } else if (playerClanNorm && catClanNorm === playerClanNorm) {
                            cat.category = 'Clan';
                        } else {
                            cat.category = 'World';
                        }
                    });

                    // Commit concise, strictly alternating user + model narrative turns to chatHistory
                    State.chatHistory.push({ role: "user", parts: [{ text: userAction || "[Opening Scene]" }] });
                    State.chatHistory.push({ role: "model", parts: [{ text: String(data.narrative).trim() }] });
                    if (State.chatHistory.length > 24) {
                        State.chatHistory = State.chatHistory.slice(-24);
                        if (State.chatHistory[0]?.role === 'model') State.chatHistory.shift();
                    }

                    State.lastFailedAction = "";
                    ui.updateStats();
                    ui.updateRosterUI();
                    ui.renderOptions(data.suggested_actions);
                    ui.addLog(data.narrative, false, String(data.ooc_note || '').trim());

                } catch (error) {
                    console.error("Engine Error:", error);
                    State.lastFailedAction = userAction || "";
                    if (userAction) {
                        DOM.input.value = userAction;
                        DOM.input.dispatchEvent(new Event('input'));
                    }
                    ui.renderOptions(State.lastSuggestedActions);
                    ui.showToast("The clouds veiled StarClan's vision. Your action is restored—try again.", 'error');
                } finally {
                    ui.setLoading(false);
                }
            }
        };

        const app = {
            submitAction: () => {
                const val = DOM.input.value.trim();
                if (val && !State.isProcessing) {
                    const isRetryingSameLog = State.lastFailedAction === val &&
                        State.uiLogs.length > 0 &&
                        State.uiLogs[State.uiLogs.length - 1].isPlayer &&
                        State.uiLogs[State.uiLogs.length - 1].text === val;

                    if (!isRetryingSameLog) {
                        ui.addLog(val, true);
                    }
                    DOM.input.value = '';
                    DOM.input.style.height = '52px';
                    DOM.btnSend.disabled = true;
                    api.callGemini(val);
                }
            },
            wrapInputSelection: (openChar, closeChar) => {
                if (!DOM.input || DOM.input.disabled) return;
                const start = DOM.input.selectionStart ?? DOM.input.value.length;
                const end = DOM.input.selectionEnd ?? DOM.input.value.length;
                const current = DOM.input.value;
                const selected = current.slice(start, end);
                const replacement = `${openChar}${selected}${closeChar}`;
                DOM.input.value = current.slice(0, start) + replacement + current.slice(end);
                const cursorPos = selected ? start + replacement.length : start + openChar.length;
                DOM.input.focus();
                DOM.input.setSelectionRange(cursorPos, cursorPos);
                DOM.input.dispatchEvent(new Event('input'));
            },
            save: () => {
                try {
                    localStorage.setItem(STORAGE_KEY, JSON.stringify({ ...State, isProcessing: false }));
                } catch (e) {
                    console.warn("Could not save progress:", e);
                }
            },
            load: () => {
                const saved = localStorage.getItem(STORAGE_KEY);
                if (saved) {
                    try {
                        const parsed = JSON.parse(saved);
                        Object.assign(State, parsed);
                        sanitizePlayerIdentity(State.player);
                        State.isProcessing = false;
                        State.memorySummary = ui.cleanChronicleText(State.memorySummary || '');
                        State.prevHp = Number(State.player.hp) || 100;
                        State.prevEnergy = Number(State.player.energy) || 100;

                        DOM.setup.classList.add('hidden');
                        DOM.game.classList.remove('hidden');
                        void DOM.game.offsetWidth;
                        DOM.game.classList.remove('opacity-0');

                        ui.updateStats();
                        ui.updateRosterUI();
                        DOM.chatLog.querySelectorAll(':scope > div:not(#system-toast)').forEach(el => el.remove());
                        State.uiLogs.forEach(log => ui.renderLogHTML(log.text, log.isPlayer, log.oocNote || ''));
                        ui.scrollToBottom();

                        if (Array.isArray(State.lastSuggestedActions) && State.lastSuggestedActions.length > 0) {
                            ui.renderOptions(State.lastSuggestedActions);
                        } else if (State.chatHistory.length > 0) {
                            const last = State.chatHistory[State.chatHistory.length - 1];
                            if (last.role === 'model') {
                                try {
                                    const data = api.extractJSON(last.parts[0].text);
                                    if (data && data.suggested_actions) ui.renderOptions(data.suggested_actions);
                                } catch (_) {}
                            }
                        }
                    } catch (e) {
                        console.error("Save corrupted:", e);
                        ui.showToast("Saved scroll was unreadable. Starting anew.", 'error');
                    }
                }
            },
            returnToSetup: () => {
                ui.hideChronicleModal();
                DOM.game.classList.add('opacity-0');
                setTimeout(() => {
                    DOM.game.classList.add('hidden');
                    DOM.setup.classList.remove('hidden');
                    void DOM.setup.offsetWidth;
                    DOM.setup.style.opacity = '1';
                    if (localStorage.getItem(STORAGE_KEY)) {
                        document.getElementById('btn-continue').classList.remove('hidden');
                    }
                }, 400);
            }
        };

        // Input Auto-Resize & Submit Handlers
        DOM.input.addEventListener('input', function() {
            this.style.height = 'auto';
            this.style.height = Math.max(52, Math.min(this.scrollHeight, 160)) + 'px';
            DOM.btnSend.disabled = State.isProcessing || this.value.trim() === '';
        });

        DOM.btnSend.addEventListener('click', (e) => { e.preventDefault(); app.submitAction(); });
        if (DOM.btnInsertQuote) {
            DOM.btnInsertQuote.addEventListener('click', (e) => { e.preventDefault(); app.wrapInputSelection('"', '"'); });
        }
        if (DOM.btnInsertThought) {
            DOM.btnInsertThought.addEventListener('click', (e) => { e.preventDefault(); app.wrapInputSelection('(', ')'); });
        }
        if (DOM.btnInsertNote) {
            DOM.btnInsertNote.addEventListener('click', (e) => { e.preventDefault(); app.wrapInputSelection('([NOTE: ', '])'); });
        }
        DOM.input.addEventListener('keydown', (e) => {
            if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); app.submitAction(); }
        });

        // Floating Scroll-to-Bottom Button Visibility
        if (DOM.chatLog && DOM.btnScrollBottom) {
            DOM.chatLog.addEventListener('scroll', () => {
                const distFromBottom = DOM.chatLog.scrollHeight - DOM.chatLog.scrollTop - DOM.chatLog.clientHeight;
                DOM.btnScrollBottom.classList.toggle('hidden', distFromBottom < 220);
            });
            DOM.btnScrollBottom.addEventListener('click', ui.scrollToBottom);
        }

        // Roster Tabs
        document.querySelectorAll('input[name="roster-tab"]').forEach(radio => {
            radio.addEventListener('change', (e) => {
                State.currentTab = document.querySelector(`label[for="${e.target.id}"]`).dataset.tab;
                ui.updateRosterUI();
            });
        });

        // Setup Screen Clan Selector
        document.getElementById('setup-clan').addEventListener('change', (e) => {
            const val = e.target.value;
            const suffixSpan = document.getElementById('setup-suffix-span');
            const descEl = document.getElementById('setup-clan-desc');

            const color = getClanColor(val);
            DOM.setupGlow.style.backgroundColor = color;
            DOM.setupGlow.style.opacity = '0.2';
            if (descEl && clanDescriptions[val]) {
                descEl.textContent = clanDescriptions[val];
            }

            if (isNonClanAllegiance(val)) {
                suffixSpan.textContent = '';
                suffixSpan.classList.add('hidden');
                document.getElementById('setup-prefix').placeholder = val === 'Kittypet' ? "Rusty" : "Barley";
            } else {
                suffixSpan.textContent = '-kit';
                suffixSpan.classList.remove('hidden');
                document.getElementById('setup-prefix').placeholder = "Fire";
            }
        });

        if (localStorage.getItem(STORAGE_KEY)) {
            document.getElementById('btn-continue').classList.remove('hidden');
            document.getElementById('btn-start').innerHTML = '<span class="relative z-10">Begin New Life</span><div class="absolute inset-0 bg-gradient-to-r from-transparent via-white to-transparent -translate-x-full group-hover:animate-shimmer opacity-60"></div>';
        }

        document.getElementById('btn-continue').addEventListener('click', () => {
            DOM.setup.style.opacity = '0';
            setTimeout(() => app.load(), 600);
        });

        document.getElementById('btn-start').addEventListener('click', () => {
            const clanVal = document.getElementById('setup-clan').value;
            const isNonClan = isNonClanAllegiance(clanVal);
            let rawPre = document.getElementById('setup-prefix').value.trim().replace(/[^a-zA-Z\s-]/g, '');
            if (!rawPre) {
                rawPre = clanVal === 'Kittypet' ? 'Rusty' : (isNonClan ? 'Barley' : 'Fire');
            }
            if (!isNonClan && rawPre.length > 3 && rawPre.toLowerCase().endsWith('kit')) {
                rawPre = rawPre.slice(0, -3);
            }

            State.player.prefix = rawPre.charAt(0).toUpperCase() + rawPre.slice(1).toLowerCase();
            State.player.clan = clanVal;
            State.player.clan_color_hex = getClanColor(clanVal);
            State.player.suffix = isNonClan ? '' : 'kit';
            State.player.rank = isNonClan ? clanVal : 'Kit';
            State.player.moons = isNonClan ? 6 : 1;
            State.player.hp = 100;
            State.player.energy = 100;
            State.player.status = 'Healthy';
            State.player.kin = { parents: [], siblings: [], mates: [], kits: [] };
            sanitizePlayerIdentity(State.player);

            State.prevHp = 100;
            State.prevEnergy = 100;
            State.chatHistory = [];
            State.uiLogs = [];
            State.rosterData = [];
            State.groupColors = {};
            State.lastSuggestedActions = [];
            State.lastFailedAction = "";

            const isKittypet = clanVal.toLowerCase() === 'kittypet';
            State.world = {
                season: 'Early Newleaf',
                time: 'Dawn',
                geography: isKittypet ? 'Twoleg Garden' : (isNonClan ? 'Woodland Edge' : 'The Nursery'),
                territory: isKittypet ? 'Twolegplace — Hedgerow Gardens' : 'Old Forest — Sun-Dappled Ravine & Oak Woods',
                era: 'The Prophecies Begin',
                sub_era: 'Into the Wild'
            };

            State.memorySummary = isKittypet
                ? `As a young kittypet, ${State.player.prefix} stepped out into the sunlit garden, gazing curiously toward the shadowy forest fence.`
                : isNonClan
                    ? `As a young ${clanVal.toLowerCase()}, ${State.player.prefix} took their first cautious steps into the wider, untamed world.`
                    : `As a young kit of ${clanVal}, ${State.player.prefix}kit opened their eyes for the very first time in the warm shelter of the nursery.`;

            DOM.chatLog.querySelectorAll(':scope > div:not(#system-toast)').forEach(el => el.remove());
            DOM.dynOptions.innerHTML = '';
            ui.updateRosterUI();

            DOM.setup.style.opacity = '0';
            setTimeout(() => {
                DOM.setup.classList.add('hidden');
                DOM.game.classList.remove('hidden');
                void DOM.game.offsetWidth;
                DOM.game.classList.remove('opacity-0');
                ui.updateStats();
                api.callGemini("");
            }, 600);
        });

        // Chronicle Modal Controls
        DOM.btnShowChronicle.addEventListener('click', ui.showChronicleModal);
        DOM.btnCloseChronicle.addEventListener('click', ui.hideChronicleModal);
        DOM.modal.addEventListener('click', (e) => { if (e.target === DOM.modal) ui.hideChronicleModal(); });

        // Escape key closes Chronicle Modal or Mobile Drawers
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') {
                if (!DOM.modal.classList.contains('pointer-events-none')) {
                    ui.hideChronicleModal();
                } else {
                    ui.closeAllSidebars();
                }
            }
        });

        let newLifeConfirmPending = false;
        let newLifeResetTimer = null;
        DOM.btnNewLifeModal.addEventListener('click', () => {
            if (!newLifeConfirmPending) {
                newLifeConfirmPending = true;
                DOM.btnNewLifeModal.querySelector('span').textContent = 'Confirm Return';
                DOM.btnNewLifeModal.classList.add('bg-red-700', 'text-white', 'border-red-400');
                clearTimeout(newLifeResetTimer);
                newLifeResetTimer = setTimeout(() => {
                    newLifeConfirmPending = false;
                    DOM.btnNewLifeModal.querySelector('span').textContent = 'New Life';
                    DOM.btnNewLifeModal.classList.remove('bg-red-700', 'text-white', 'border-red-400');
                }, 3500);
            } else {
                newLifeConfirmPending = false;
                clearTimeout(newLifeResetTimer);
                DOM.btnNewLifeModal.querySelector('span').textContent = 'New Life';
                DOM.btnNewLifeModal.classList.remove('bg-red-700', 'text-white', 'border-red-400');
                app.returnToSetup();
            }
        });

        DOM.btnCopyModal.addEventListener('click', () => {
            let kinInfo = '';
            if (State.player.kin) {
                const parents = State.player.kin.parents?.length ? State.player.kin.parents.join(', ') : 'None';
                const siblings = State.player.kin.siblings?.length ? State.player.kin.siblings.join(', ') : 'None';
                const mates = State.player.kin.mates?.length ? State.player.kin.mates.join(', ') : 'None';
                const kits = State.player.kin.kits?.length ? State.player.kin.kits.join(', ') : 'None';
                kinInfo = `• Parents: ${parents}\n• Siblings: ${siblings}\n• Mates: ${mates}\n• Kits: ${kits}`;
            }

            const rels = State.rosterData.length > 0
                ? State.rosterData.map(c => `✦ ${c.name} (${c.clan} - ${c.rank} | ${c.age_moons !== undefined ? c.age_moons + ' Moons' : 'Age Unknown'})\n  Status: ${c.status || 'Alive'}\n  Relationship: ${c.relationship}/100 [${c.category}]\n  Personality: ${c.personality || 'Unknown'}\n  Description: ${c.description || 'No notes.'}`).join('\n\n')
                : '✦ No tracked bonds.';

            const summaryText = `========================================
       STARCLAN'S CHRONICLE RECORD       
========================================

[CHARACTER IDENTITY]
- Name: ${getPlayerFullName()} (${State.player.clan} - ${State.player.rank})
- Age: ${State.player.moons} Moon(s)
- Condition: ${State.player.status}
- Health: ${State.player.hp}/100 | Stamina: ${State.player.energy}/100

[WORLD & LOCATION STATUS]
- Territory: ${State.world.territory || 'Unknown'}
- Location: ${State.world.geography || 'Unknown'}
- Era: ${State.world.era || 'Unknown'}
- Chapter: ${State.world.sub_era || 'Unknown'}
- Season: ${State.world.season || 'Unknown'}
- Time of Day: ${State.world.time || 'Unknown'}

[BLOODLINE & KIN]
${kinInfo}

[NOTABLE BONDS & ROSTER]
${rels}

========================================
          THE TALE SO FAR (LORE)        
========================================
${State.memorySummary}

========================================`;

            const textArea = document.createElement("textarea");
            textArea.value = summaryText;
            document.body.appendChild(textArea);
            textArea.select();
            try {
                document.execCommand('copy');
                ui.showToast("Full chronicle record inscribed to clipboard!", 'success');
            } catch (err) {
                ui.showToast("Failed to scribe record.", 'error');
            }
            document.body.removeChild(textArea);
        });

        // Initialize initial glow color
        DOM.setupGlow.style.backgroundColor = getClanColor(document.getElementById('setup-clan').value);
    </script>
</body>
</html>







Make the visuals a bit btter and make sure every mechanic and every thing works perfectlly!
ALSO REMEMBER: Put no API key use, since you already got it provided by the Canvas function, and don't change too much.
