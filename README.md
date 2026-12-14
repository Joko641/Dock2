<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>Dock — iOS 27 Glass</title>

    <!-- Balises d'affichage plein écran / application web & écran d'accueil -->
    <meta name="application-name" content="Dock">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Dock">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="theme-color" content="#e8eef7">

    <!-- Liens d'icônes d'écran d'accueil et manifeste (mis à jour dynamiquement en PNG haute résolution via Canvas) -->
    <link id="apple-touch-icon-link" rel="apple-touch-icon" sizes="180x180" href="">
    <link id="favicon-link" rel="icon" type="image/png" sizes="512x512" href="">
    <link id="pwa-manifest-link" rel="manifest" href="">

    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">

    <style>
        :root {
            --ios-spring: cubic-bezier(0.22, 1.32, 0.36, 1);
            --spring-duration: 0.56s;
            --glass-blur: 28px;
            --bg-gradient: radial-gradient(circle at 15% 15%, rgba(125, 211, 252, 0.72), transparent 45%),
                           radial-gradient(circle at 85% 20%, rgba(244, 114, 182, 0.52), transparent 48%),
                           radial-gradient(circle at 50% 88%, rgba(167, 139, 250, 0.58), transparent 52%),
                           linear-gradient(145deg, #e8eef7 0%, #f5f7fb 52%, #e6ecf5 100%);
            --glass-surface: rgba(255, 255, 255, 0.56);
            --glass-surface-strong: rgba(255, 255, 255, 0.78);
            --glass-border: rgba(255, 255, 255, 0.85);
            --pill-bg: rgba(255, 255, 255, 0.52);
            --text-primary: #0f172a;
            --text-secondary: #475569;
        }

        [data-theme="light-pure"] {
            --bg-gradient: radial-gradient(circle at 20% 10%, rgba(186, 230, 253, 0.55), transparent 45%),
                           radial-gradient(circle at 80% 85%, rgba(224, 231, 255, 0.65), transparent 50%),
                           linear-gradient(180deg, #f8fafc 0%, #f1f5f9 100%);
            --glass-surface: rgba(255, 255, 255, 0.68);
            --glass-surface-strong: rgba(255, 255, 255, 0.88);
            --glass-border: rgba(255, 255, 255, 0.95);
            --pill-bg: rgba(255, 255, 255, 0.65);
            --text-primary: #0f172a;
            --text-secondary: #64748b;
        }

        [data-theme="dark"] {
            --bg-gradient: radial-gradient(circle at 18% 15%, rgba(56, 189, 248, 0.24), transparent 45%),
                           radial-gradient(circle at 82% 22%, rgba(192, 132, 252, 0.22), transparent 48%),
                           radial-gradient(circle at 50% 90%, rgba(45, 212, 191, 0.16), transparent 52%),
                           linear-gradient(155deg, #070b14 0%, #0d1322 55%, #080c16 100%);
            --glass-surface: rgba(20, 27, 45, 0.58);
            --glass-surface-strong: rgba(24, 33, 55, 0.82);
            --glass-border: rgba(255, 255, 255, 0.16);
            --pill-bg: rgba(255, 255, 255, 0.09);
            --text-primary: #f8fafc;
            --text-secondary: #94a3b8;
        }

        * {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            -webkit-tap-highlight-color: transparent;
            box-sizing: border-box;
        }

        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100dvh;
            overflow: hidden;
            background: var(--bg-gradient);
            color: var(--text-primary);
            transition: background 0.55s ease, color 0.35s ease;
        }

        body {
            padding: env(safe-area-inset-top, 0px) env(safe-area-inset-right, 0px) env(safe-area-inset-bottom, 0px) env(safe-area-inset-left, 0px);
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Adaptation automatique Téléphone, Tablette et PC */
        #main-shell {
            width: calc(100% - 16px);
            height: calc(100dvh - env(safe-area-inset-top, 0px) - env(safe-area-inset-bottom, 0px) - 16px);
        }

        @media (min-width: 640px) {
            #main-shell {
                width: calc(100% - 32px);
                height: calc(100dvh - env(safe-area-inset-top, 0px) - env(safe-area-inset-bottom, 0px) - 32px);
            }
        }

        @media (min-width: 1024px) {
            #main-shell {
                width: calc(100% - 48px);
                height: calc(100dvh - env(safe-area-inset-top, 0px) - env(safe-area-inset-bottom, 0px) - 48px);
            }
        }

        .ios-glass {
            background: var(--glass-surface);
            backdrop-filter: blur(var(--glass-blur)) saturate(185%);
            -webkit-backdrop-filter: blur(var(--glass-blur)) saturate(185%);
            border: 1px solid var(--glass-border);
            box-shadow:
                0 24px 60px -15px rgba(15, 23, 42, 0.16),
                inset 0 1px 0 0 rgba(255, 255, 255, 0.55);
        }

        .ios-glass-elevated {
            background: var(--glass-surface-strong);
            backdrop-filter: blur(calc(var(--glass-blur) + 8px)) saturate(200%);
            -webkit-backdrop-filter: blur(calc(var(--glass-blur) + 8px)) saturate(200%);
            border: 1px solid var(--glass-border);
            box-shadow:
                0 30px 70px -15px rgba(15, 23, 42, 0.24),
                inset 0 1.5px 0 0 rgba(255, 255, 255, 0.65);
        }

        .ios-pill {
            background: var(--pill-bg);
            backdrop-filter: blur(var(--glass-blur)) saturate(180%);
            -webkit-backdrop-filter: blur(var(--glass-blur)) saturate(180%);
            border: 1px solid var(--glass-border);
            box-shadow:
                0 10px 28px -8px rgba(15, 23, 42, 0.12),
                inset 0 1px 0 0 rgba(255, 255, 255, 0.5);
        }

        .dock-icon-btn, .top-action-btn {
            transition: transform 0.42s var(--ios-spring), box-shadow 0.3s ease, background-color 0.25s ease, opacity 0.25s ease;
            will-change: transform;
        }

        .dock-icon-btn:hover, .top-action-btn:hover {
            transform: translateY(-2px) scale(1.07);
        }

        .dock-icon-btn:active, .top-action-btn:active {
            transform: scale(0.9);
        }

        .active-trigger-ring {
            box-shadow: 0 0 0 2.5px rgba(59, 130, 246, 0.85), 0 10px 24px -6px rgba(59, 130, 246, 0.45) !important;
            transform: translateY(-2px) scale(1.08);
        }

        /* Morphing 100 % rond en continu sans aucun angle carré visible */
        #universal-morph-window {
            position: fixed;
            z-index: 50;
            overflow: hidden;
            border-radius: 38px;
            clip-path: inset(0 round 38px);
            -webkit-clip-path: inset(0 round 38px);
            transform-origin: center center;
            will-change: transform, width, height, top, left, border-radius, clip-path, opacity;
            transition:
                top var(--spring-duration) var(--ios-spring),
                left var(--spring-duration) var(--ios-spring),
                width var(--spring-duration) var(--ios-spring),
                height var(--spring-duration) var(--ios-spring),
                border-radius var(--spring-duration) var(--ios-spring),
                clip-path var(--spring-duration) var(--ios-spring),
                transform var(--spring-duration) var(--ios-spring),
                opacity 0.24s ease;
        }

        .ios-spring-popover {
            position: fixed;
            z-index: 70;
            overflow: hidden;
            border-radius: 28px;
            clip-path: inset(0 round 28px);
            -webkit-clip-path: inset(0 round 28px);
            will-change: top, left, width, height, border-radius, clip-path, transform, opacity;
            transition:
                top 0.44s var(--ios-spring),
                left 0.44s var(--ios-spring),
                width 0.44s var(--ios-spring),
                height 0.44s var(--ios-spring),
                border-radius 0.44s var(--ios-spring),
                clip-path 0.44s var(--ios-spring),
                transform 0.44s var(--ios-spring),
                opacity 0.22s ease;
        }

        #stage-backdrop {
            position: fixed;
            inset: 0;
            z-index: 40;
            background: rgba(15, 23, 42, 0.14);
            backdrop-filter: blur(4px);
            -webkit-backdrop-filter: blur(4px);
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.35s ease;
        }

        #stage-backdrop.active {
            opacity: 1;
            pointer-events: auto;
        }

        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        .custom-scroll::-webkit-scrollbar {
            width: 5px;
        }
        .custom-scroll::-webkit-scrollbar-track {
            background: transparent;
        }
        .custom-scroll::-webkit-scrollbar-thumb {
            background: rgba(148, 163, 184, 0.35);
            border-radius: 9999px;
        }

        @keyframes toastSlide {
            0% { transform: translateY(-14px) scale(0.92); opacity: 0; }
            15% { transform: translateY(0) scale(1); opacity: 1; }
            85% { transform: translateY(0) scale(1); opacity: 1; }
            100% { transform: translateY(-10px) scale(0.95); opacity: 0; }
        }

        .toast-anim {
            animation: toastSlide 2.2s var(--ios-spring) forwards;
        }
    </style>
</head>
<body>

    <!-- Voile léger lorsque la fenêtre est ouverte -->
    <div id="stage-backdrop" onclick="closeUniversalWindow()"></div>

    <!-- Notification flottante discrète -->
    <div id="toast-container" class="fixed top-20 left-1/2 -translate-x-1/2 z-[80] pointer-events-none flex flex-col items-center gap-2"></div>

    <!-- Cadre principal adaptatif Mobile / Tablette / PC -->
    <main id="main-shell" class="ios-glass max-w-6xl rounded-[34px] sm:rounded-[42px] lg:rounded-[46px] p-3 sm:p-5 lg:p-6 flex flex-col justify-between relative overflow-hidden">

        <!-- BARRE SUPÉRIEURE -->
        <header class="flex items-center gap-2.5 sm:gap-4 w-full z-[60] shrink-0 relative">
            <!-- Grande pilule supérieure : Cœur, Corbeille, Plus (+) -->
            <div class="ios-pill flex-1 h-14 sm:h-16 rounded-full px-3.5 sm:px-6 flex items-center justify-between gap-2 sm:gap-3">
                <div class="flex items-center gap-2 sm:gap-3">
                    <!-- Bouton Cœur (Favoris) -->
                    <button id="btn-open-favorites" onclick="toggleSystemView('favorites', this)" title="Favoris"
                        class="top-action-btn relative w-11 h-11 rounded-full bg-white/55 dark:bg-white/10 hover:bg-rose-500/15 flex items-center justify-center border border-white/50">
                        <svg class="w-5 h-5 text-rose-500" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
                        </svg>
                        <span id="badge-favorites" class="hidden -top-1 -right-1 absolute min-w-[18px] h-[18px] px-1 rounded-full bg-rose-500 text-white text-[10px] font-bold flex items-center justify-center shadow">0</span>
                    </button>

                    <!-- Bouton Corbeille -->
                    <button id="btn-open-trash" onclick="toggleSystemView('trash', this)" title="Corbeille"
                        class="top-action-btn relative w-11 h-11 rounded-full bg-white/55 dark:bg-white/10 hover:bg-amber-500/15 flex items-center justify-center border border-white/50">
                        <svg class="w-5 h-5 opacity-85" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/>
                        </svg>
                        <span id="badge-trash" class="hidden -top-1 -right-1 absolute min-w-[18px] h-[18px] px-1 rounded-full bg-amber-500 text-white text-[10px] font-bold flex items-center justify-center shadow">0</span>
                    </button>
                </div>

                <!-- Bouton Plus (+) -->
                <button id="btn-open-add" onclick="toggleSystemView('add', this)" title="Raccourcis"
                    class="top-action-btn w-11 h-11 rounded-full bg-slate-900 text-white dark:bg-white dark:text-slate-900 flex items-center justify-center shadow-sm">
                    <svg id="plus-btn-icon" class="w-5 h-5 transition-transform duration-300" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M12 5v14M5 12h14"/>
                    </svg>
                </button>
            </div>

            <!-- Bouton Paramètres circulaire isolé à droite -->
            <button id="btn-open-settings" onclick="toggleSystemView('settings', this)" title="Paramètres"
                class="top-action-btn ios-pill w-14 h-14 sm:w-16 sm:h-16 rounded-full flex items-center justify-center shrink-0">
                <svg id="gear-btn-icon" class="w-6 h-6 transition-transform duration-500" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/>
                    <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
                </svg>
            </button>
        </header>

        <!-- ZONE CENTRALE ÉPURÉE (aucun texte d'introduction) -->
        <section id="center-stage" class="flex-1 my-2.5 sm:my-4 lg:my-5 rounded-[34px] relative flex flex-col items-center justify-center p-2 sm:p-4 overflow-hidden">
        </section>

        <!-- BARRE INFÉRIEURE : 3 PILULES GLASSMORPHISM -->
        <footer class="grid grid-cols-3 gap-2 sm:gap-4 lg:gap-6 w-full z-[60] shrink-0 relative">
            <div id="dock-pill-0" class="ios-pill h-14 sm:h-16 rounded-full px-2 sm:px-4 flex items-center justify-start gap-1.5 sm:gap-2.5 overflow-x-auto no-scrollbar"></div>
            <div id="dock-pill-1" class="ios-pill h-14 sm:h-16 rounded-full px-2 sm:px-4 flex items-center justify-center gap-1.5 sm:gap-2.5 overflow-x-auto no-scrollbar"></div>
            <div id="dock-pill-2" class="ios-pill h-14 sm:h-16 rounded-full px-2 sm:px-4 flex items-center justify-end sm:justify-center gap-1.5 sm:gap-2.5 overflow-x-auto no-scrollbar"></div>
        </footer>
    </main>

    <!-- FENÊTRE UNIVERSELLE À MORPHING 100 % ROND EN CONTINU -->
    <div id="universal-morph-window" class="ios-glass-elevated hidden flex-col">
        <div id="morph-window-content" class="w-full h-full flex flex-col overflow-hidden"></div>
    </div>

    <!-- POPOVER DÉPLIANT 1 : EMPLACEMENT DOCK -->
    <div id="popover-dock-slot" class="ios-spring-popover ios-glass-elevated hidden flex-col p-3.5">
        <div class="flex items-center justify-between mb-2.5 px-1">
            <span class="text-xs font-semibold uppercase tracking-wider opacity-70">Emplacement Dock</span>
            <button onclick="closeAllSubPopovers(false)" class="w-7 h-7 rounded-full bg-black/5 dark:bg-white/10 flex items-center justify-center text-xs font-bold">✕</button>
        </div>
        <div id="dock-slot-options" class="grid grid-cols-3 gap-2 flex-1 items-center"></div>
    </div>

    <!-- POPOVER DÉPLIANT 2 : COULEUR BOUTON -->
    <div id="popover-btn-color" class="ios-spring-popover ios-glass-elevated hidden flex-col p-3.5">
        <div class="flex items-center justify-between mb-2.5 px-1">
            <span class="text-xs font-semibold uppercase tracking-wider opacity-70">Couleur bouton</span>
            <button onclick="closeAllSubPopovers(false)" class="w-7 h-7 rounded-full bg-black/5 dark:bg-white/10 flex items-center justify-center text-xs font-bold">✕</button>
        </div>
        <div id="btn-color-options" class="grid grid-cols-4 gap-2.5 flex-1 items-center justify-items-center"></div>
    </div>

    <script>
        // Icônes vectorielles des réseaux sociaux
        const SNAPCHAT_SVG = `
            <svg class="w-6 h-6" viewBox="0 0 24 24" fill="#ffffff">
                <path d="M12 2.2c-3.3 0-5.4 2.2-5.4 5.3 0 1.1.2 2.1.4 2.8-.3.1-.7.2-1 .2-.5 0-.9-.2-1.2-.4-.2-.1-.5-.2-.7-.2-.5 0-.9.4-.9.9 0 .6.6 1.2 1.6 1.6.4.1.6.3.6.5 0 .4-.8 1.8-2.6 2.6-.5.2-.8.6-.7 1.1.1.4.5.7 1.1.8.8.1 1.5.4 1.9.9.3.4.5.9 1.1 1.1.5.2 1.1.1 1.7-.1.6-.2 1.2-.3 1.7-.1.6.2 1.1.8 1.9.8.8 0 1.3-.6 1.9-.8.5-.2 1.1-.1 1.7.1.6.2 1.2.3 1.7.1.6-.2.8-.7 1.1-1.1.4-.5 1.1-.8 1.9-.9.6-.1 1-.4 1.1-.8.1-.5-.2-.9-.7-1.1-1.8-.8-2.6-2.2-2.6-2.6 0-.2.2-.4.6-.5 1-.4 1.6-1 1.6-1.6 0-.5-.4-.9-.9-.9-.2 0-.5.1-.7.2-.3.2-.7.4-1.2.4-.3 0-.7-.1-1-.2.2-.7.4-1.7.4-2.8 0-3.1-2.1-5.3-5.4-5.3z"/>
            </svg>`;

        const INSTAGRAM_SVG = `
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" stroke-width="2.1" viewBox="0 0 24 24">
                <rect x="3" y="3" width="18" height="18" rx="5"/>
                <circle cx="12" cy="12" r="4"/>
                <circle cx="17.5" cy="6.5" r="1.1" fill="currentColor" stroke="none"/>
            </svg>`;

        const YOUTUBE_SVG = `
            <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 24 24">
                <path d="M21.58 7.19a2.75 2.75 0 00-1.94-1.95C17.92 4.78 12 4.78 12 4.78s-5.92 0-7.64.46A2.75 2.75 0 002.42 7.19 28.8 28.8 0 002 12a28.8 28.8 0 00.42 4.81 2.75 2.75 0 001.94 1.95c1.72.46 7.64.46 7.64.46s5.92 0 7.64-.46a2.75 2.75 0 001.94-1.95A28.8 28.8 0 0022 12a28.8 28.8 0 00-.42-4.81zM10 15.02V8.98L15.2 12 10 15.02z"/>
            </svg>`;

        const TIKTOK_SVG = `
            <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 24 24">
                <path d="M19.59 6.69a4.83 4.83 0 01-3.77-4.25V2h-3.45v13.67a2.89 2.89 0 01-2.88 2.5 2.89 2.89 0 01-2.89-2.89 2.89 2.89 0 012.89-2.89c.28 0 .54.04.79.1V9.01a6.33 6.33 0 00-.79-.05 6.34 6.34 0 00-6.34 6.34 6.34 6.34 0 006.34 6.34 6.34 6.34 0 006.33-6.34V8.69a8.2 8.2 0 004.79 1.53V6.77a4.85 4.85 0 01-1.02-.08z"/>
            </svg>`;

        const X_SVG = `
            <svg class="w-4 h-4 text-white" fill="currentColor" viewBox="0 0 24 24">
                <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/>
            </svg>`;

        const DISCORD_SVG = `
            <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 24 24">
                <path d="M20.317 4.37a19.791 19.791 0 00-4.885-1.515.074.074 0 00-.079.037c-.21.375-.444.864-.608 1.25a18.27 18.27 0 00-5.487 0 12.64 12.64 0 00-.617-1.25.077.077 0 00-.079-.037A19.736 19.736 0 003.677 4.37a.07.07 0 00-.032.027C.533 9.046-.32 13.58.099 18.057a.082.082 0 00.031.057 19.9 19.9 0 005.993 3.03.078.078 0 00.084-.028c.462-.63.874-1.295 1.226-1.994a.076.076 0 00-.041-.106 13.107 13.107 0 01-1.872-.892.077.077 0 01-.008-.128 10.2 10.2 0 00.372-.292.074.074 0 01.077-.01c3.928 1.793 8.18 1.793 12.062 0a.074.074 0 01.078.01c.12.098.246.198.373.292a.077.077 0 01-.006.127 12.299 12.299 0 01-1.873.892.077.077 0 00-.041.107c.36.698.772 1.362 1.225 1.993a.076.076 0 00.084.028 19.839 19.839 0 006.002-3.03.077.077 0 00.032-.054c.5-5.177-.838-9.674-3.549-13.66a.061.061 0 00-.031-.028z"/>
            </svg>`;

        const SPOTIFY_SVG = `
            <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12 2C6.477 2 2 6.477 2 12s4.477 10 10 10 10-4.477 10-10S17.523 2 12 2zm4.586 14.424a.622.622 0 01-.857.207c-2.348-1.435-5.304-1.76-8.785-.964a.623.623 0 01-.277-1.215c3.809-.87 7.076-.496 9.712 1.115a.622.622 0 01.207.857zm1.224-2.723a.78.78 0 01-1.072.257c-2.687-1.652-6.785-2.131-9.965-1.166a.78.78 0 01-.973-.519.781.781 0 01.52-.972c3.632-1.102 8.147-.568 11.234 1.328a.78.78 0 01.256 1.072zm.105-2.835C14.692 8.95 9.375 8.775 6.297 9.71a.937.937 0 11-.543-1.795c3.534-1.072 9.404-.865 13.115 1.338a.937.937 0 01-.954 1.614z"/>
            </svg>`;

        const PINTEREST_SVG = `
            <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12 2C6.477 2 2 6.477 2 12c0 4.237 2.636 7.855 6.356 9.312-.088-.791-.167-2.005.035-2.868.181-.78 1.172-4.97 1.172-4.97s-.299-.6-.299-1.486c0-1.39.806-2.428 1.81-2.428.852 0 1.264.64 1.264 1.408 0 .858-.546 2.14-.828 3.33-.236.995.5 1.807 1.48 1.807 1.778 0 3.144-1.874 3.144-4.58 0-2.393-1.72-4.068-4.176-4.068-2.845 0-4.516 2.135-4.516 4.34 0 .859.331 1.781.745 2.281a.3.3 0 01.069.288l-.278 1.133c-.044.183-.145.223-.335.134-1.249-.581-2.03-2.407-2.03-3.874 0-3.154 2.292-6.052 6.608-6.052 3.469 0 6.165 2.473 6.165 5.776 0 3.447-2.173 6.22-5.19 6.22-1.013 0-1.965-.525-2.291-1.148l-.623 2.378c-.226.869-.835 1.958-1.244 2.621.937.29 1.931.446 2.962.446 5.523 0 10-4.477 10-10S17.523 2 12 2z"/>
            </svg>`;

        const DEFAULT_APPS = [
            { id: 'snapchat', name: 'Snapchat', handle: '@snap_dock', url: 'https://www.snapchat.com', slot: 0, order: 0, bgClass: 'bg-[#FFFC00]', colorKey: 'yellow', svg: SNAPCHAT_SVG, desc: 'Snaps instantanés, Stories et discussions rapides.' },
            { id: 'instagram', name: 'Instagram', handle: '@insta_dock', url: 'https://www.instagram.com', slot: 0, order: 1, bgClass: 'bg-gradient-to-tr from-amber-500 via-pink-500 to-purple-600', colorKey: 'pink', svg: INSTAGRAM_SVG, desc: 'Photos, Reels et inspirations du quotidien.' },
            { id: 'youtube', name: 'YouTube', handle: '@yt_dock', url: 'https://www.youtube.com', slot: 0, order: 2, bgClass: 'bg-red-600', colorKey: 'red', svg: YOUTUBE_SVG, desc: 'Vidéos, chaînes et créateurs en direct.' },
            { id: 'tiktok', name: 'TikTok', handle: '@tiktok_dock', url: 'https://www.tiktok.com', slot: 0, order: 3, bgClass: 'bg-neutral-900', colorKey: 'dark', svg: TIKTOK_SVG, desc: 'Formats courts, tendances et musique.' },
            { id: 'x', name: 'X', handle: '@x_dock', url: 'https://x.com', slot: 1, order: 0, bgClass: 'bg-slate-900', colorKey: 'dark', svg: X_SVG, desc: 'Actualités en temps réel et fils de discussion.' },
            { id: 'discord', name: 'Discord', handle: 'dock#2027', url: 'https://discord.com', slot: 1, order: 1, bgClass: 'bg-indigo-600', colorKey: 'indigo', svg: DISCORD_SVG, desc: 'Salons vocaux, communautés et projets.' },
            { id: 'spotify', name: 'Spotify', handle: '@spotify_dock', url: 'https://open.spotify.com', slot: 2, order: 0, bgClass: 'bg-emerald-500', colorKey: 'emerald', svg: SPOTIFY_SVG, desc: 'Playlists, albums et podcasts à portée de main.' },
            { id: 'pinterest', name: 'Pinterest', handle: '@pin_dock', url: 'https://www.pinterest.com', slot: 2, order: 1, bgClass: 'bg-rose-600', colorKey: 'rose', svg: PINTEREST_SVG, desc: 'Tableaux visuels, design et idées créatives.' }
        ];

        const COLOR_CHOICES = [
            { key: 'yellow', label: 'Jaune Snap', bgClass: 'bg-[#FFFC00]', swatch: '#FFFC00' },
            { key: 'pink', label: 'Rose Insta', bgClass: 'bg-gradient-to-tr from-amber-500 via-pink-500 to-purple-600', swatch: '#ec4899' },
            { key: 'red', label: 'Rouge', bgClass: 'bg-red-600', swatch: '#dc2626' },
            { key: 'dark', label: 'Noir Verre', bgClass: 'bg-neutral-900', swatch: '#171717' },
            { key: 'blue', label: 'Bleu Ciel', bgClass: 'bg-sky-500', swatch: '#0ea5e9' },
            { key: 'indigo', label: 'Indigo', bgClass: 'bg-indigo-600', swatch: '#4f46e5' },
            { key: 'emerald', label: 'Émeraude', bgClass: 'bg-emerald-500', swatch: '#10b981' },
            { key: 'rose', label: 'Corail', bgClass: 'bg-rose-600', swatch: '#e11d48' }
        ];

        const SLOT_NAMES = ['Dock Gauche', 'Dock Centre', 'Dock Droite'];

        let state = {
            apps: [],
            favorites: [],
            trash: [],
            settings: {
                theme: 'aurora',
                blur: 28,
                speed: 0.56
            }
        };

        let activeViewKey = null;
        let activeTriggerId = null;
        let lastTriggerRect = null;
        let activeSubPopover = null;
        let activeSubTriggerEl = null;

        let draftShortcut = {
            slot: 1,
            colorKey: 'blue'
        };

        /**
         * Dessine le logo 'Dock' haute résolution sur un canvas pour l'écran d'accueil
         * (iOS Apple Touch Icon 180x180, Android/Bureau 512x512 et Favicon).
         */
        function renderDockLogoCanvas(size) {
            const canvas = document.createElement('canvas');
            canvas.width = size;
            canvas.height = size;
            const ctx = canvas.getContext('2d');
            if (!ctx) return '';

            const s = size / 512;
            ctx.save();
            ctx.scale(s, s);

            // Fond dégradé iOS 27 Aurore
            const bgGrad = ctx.createLinearGradient(0, 0, 512, 512);
            bgGrad.addColorStop(0, '#0f172a');
            bgGrad.addColorStop(0.5, '#1e293b');
            bgGrad.addColorStop(1, '#090d16');
            ctx.fillStyle = bgGrad;
            ctx.fillRect(0, 0, 512, 512);

            // Halos lumineux glassmorphism
            const haloBlue = ctx.createRadialGradient(130, 120, 10, 130, 120, 260);
            haloBlue.addColorStop(0, 'rgba(56, 189, 248, 0.75)');
            haloBlue.addColorStop(1, 'rgba(56, 189, 248, 0)');
            ctx.fillStyle = haloBlue;
            ctx.fillRect(0, 0, 512, 512);

            const haloPink = ctx.createRadialGradient(395, 150, 10, 395, 150, 250);
            haloPink.addColorStop(0, 'rgba(244, 114, 182, 0.65)');
            haloPink.addColorStop(1, 'rgba(244, 114, 182, 0)');
            ctx.fillStyle = haloPink;
            ctx.fillRect(0, 0, 512, 512);

            const haloViolet = ctx.createRadialGradient(260, 410, 15, 260, 410, 260);
            haloViolet.addColorStop(0, 'rgba(167, 139, 250, 0.65)');
            haloViolet.addColorStop(1, 'rgba(167, 139, 250, 0)');
            ctx.fillStyle = haloViolet;
            ctx.fillRect(0, 0, 512, 512);

            // Fonction utilitaire pour pilule arrondie
            function drawPill(x, y, w, h, fillStyle, strokeStyle) {
                const r = h / 2;
                ctx.beginPath();
                ctx.roundRect(x, y, w, h, r);
                ctx.fillStyle = fillStyle;
                ctx.fill();
                if (strokeStyle) {
                    ctx.lineWidth = 5;
                    ctx.strokeStyle = strokeStyle;
                    ctx.stroke();
                }
            }

            // Pilule supérieure translucide
            drawPill(76, 104, 360, 96, 'rgba(255, 255, 255, 0.22)', 'rgba(255, 255, 255, 0.55)');

            // Points supérieurs (Favori, Corbeille, Plus)
            ctx.beginPath();
            ctx.arc(132, 152, 20, 0, Math.PI * 2);
            ctx.fillStyle = '#fb7185';
            ctx.fill();

            ctx.beginPath();
            ctx.arc(192, 152, 20, 0, Math.PI * 2);
            ctx.fillStyle = '#fbbf24';
            ctx.fill();

            ctx.beginPath();
            ctx.arc(380, 152, 24, 0, Math.PI * 2);
            ctx.fillStyle = '#ffffff';
            ctx.fill();

            // Dock inférieur en verre dépoli
            drawPill(64, 296, 384, 112, 'rgba(255, 255, 255, 0.28)', 'rgba(255, 255, 255, 0.65)');

            // Trois icônes circulaires dans le dock
            const dockIcons = [
                { cx: 136, cy: 352, color: '#facc15' },
                { cx: 256, cy: 352, color: '#ec4899' },
                { cx: 376, cy: 352, color: '#38bdf8' }
            ];
            dockIcons.forEach(ic => {
                ctx.beginPath();
                ctx.arc(ic.cx, ic.cy, 34, 0, Math.PI * 2);
                ctx.fillStyle = ic.color;
                ctx.fill();
                ctx.lineWidth = 4;
                ctx.strokeStyle = 'rgba(255, 255, 255, 0.75)';
                ctx.stroke();
            });

            ctx.restore();
            return canvas.toDataURL('image/png');
        }

        /**
         * Configure les icônes d'écran d'accueil (180x180 & 512x512) et le manifeste PWA.
         */
        function setupHomeScreenIcons() {
            try {
                const icon180 = renderDockLogoCanvas(180);
                const icon512 = renderDockLogoCanvas(512);

                const appleLink = document.getElementById('apple-touch-icon-link');
                const favLink = document.getElementById('favicon-link');
                const manifestLink = document.getElementById('pwa-manifest-link');

                if (appleLink && icon180) {
                    appleLink.href = icon180;
                }
                if (favLink && icon512) {
                    favLink.href = icon512;
                }
                if (manifestLink && icon180 && icon512) {
                    const manifestObj = {
                        name: 'Dock — iOS 27 Glass',
                        short_name: 'Dock',
                        start_url: './',
                        scope: './',
                        display: 'standalone',
                        background_color: '#e8eef7',
                        theme_color: '#e8eef7',
                        icons: [
                            {
                                src: icon180,
                                sizes: '180x180',
                                type: 'image/png',
                                purpose: 'any'
                            },
                            {
                                src: icon512,
                                sizes: '512x512',
                                type: 'image/png',
                                purpose: 'any maskable'
                            }
                        ]
                    };
                    const jsonStr = JSON.stringify(manifestObj);
                    manifestLink.href = 'data:application/manifest+json;charset=utf-8,' + encodeURIComponent(jsonStr);
                }
            } catch (e) {}
        }

        function loadState() {
            try {
                const raw = localStorage.getItem('dock_ios27_state_v1');
                if (raw) {
                    const parsed = JSON.parse(raw);
                    const mapById = new Map(DEFAULT_APPS.map(a => [a.id, a]));
                    state.apps = (parsed.apps || DEFAULT_APPS).map(item => {
                        const base = mapById.get(item.id);
                        return {
                            ...item,
                            svg: item.svg || (base ? base.svg : createLetterSvg(item.name))
                        };
                    });
                    state.favorites = Array.isArray(parsed.favorites) ? parsed.favorites : ['instagram', 'spotify'];
                    state.trash = Array.isArray(parsed.trash) ? parsed.trash : [];
                    state.settings = {
                        theme: parsed.settings?.theme || 'aurora',
                        blur: typeof parsed.settings?.blur === 'number' ? parsed.settings.blur : 28,
                        speed: typeof parsed.settings?.speed === 'number' ? parsed.settings.speed : 0.56
                    };
                } else {
                    state.apps = structuredClone(DEFAULT_APPS);
                    state.favorites = ['instagram', 'spotify'];
                    state.trash = [];
                }
            } catch (e) {
                state.apps = structuredClone(DEFAULT_APPS);
                state.favorites = ['instagram', 'spotify'];
                state.trash = [];
            }
            applySettings();
        }

        function saveState() {
            try {
                const serializableApps = state.apps.map(a => ({
                    id: a.id,
                    name: a.name,
                    handle: a.handle,
                    url: a.url,
                    slot: a.slot,
                    order: a.order,
                    bgClass: a.bgClass,
                    colorKey: a.colorKey,
                    desc: a.desc
                }));
                localStorage.setItem('dock_ios27_state_v1', JSON.stringify({
                    apps: serializableApps,
                    favorites: state.favorites,
                    trash: state.trash,
                    settings: state.settings
                }));
            } catch (e) {}
        }

        function applySettings() {
            const root = document.documentElement;
            const { theme, blur, speed } = state.settings;
            const themeMeta = document.querySelector('meta[name="theme-color"]');

            if (theme === 'dark') {
                root.setAttribute('data-theme', 'dark');
                root.classList.add('dark');
                if (themeMeta) themeMeta.setAttribute('content', '#070b14');
            } else if (theme === 'light-pure') {
                root.setAttribute('data-theme', 'light-pure');
                root.classList.remove('dark');
                if (themeMeta) themeMeta.setAttribute('content', '#f8fafc');
            } else {
                root.setAttribute('data-theme', 'aurora');
                root.classList.remove('dark');
                if (themeMeta) themeMeta.setAttribute('content', '#e8eef7');
            }

            root.style.setProperty('--glass-blur', `${blur}px`);
            root.style.setProperty('--spring-duration', `${speed}s`);
        }

        function createLetterSvg(name) {
            const letter = (name || '?').trim().charAt(0).toUpperCase() || '?';
            return `<span class="text-white font-bold text-sm tracking-tight select-none">${escapeHtml(letter)}</span>`;
        }

        function escapeHtml(str) {
            return String(str || '').replace(/[&<>"']/g, m => ({
                '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
            }[m]));
        }

        function showToast(message) {
            const container = document.getElementById('toast-container');
            const el = document.createElement('div');
            el.className = 'toast-anim ios-glass-elevated px-4 py-2 rounded-full text-xs sm:text-sm font-medium shadow-lg';
            el.textContent = message;
            container.appendChild(el);
            setTimeout(() => el.remove(), 2250);
        }

        function updateBadges() {
            const favBadge = document.getElementById('badge-favorites');
            const trashBadge = document.getElementById('badge-trash');

            if (state.favorites.length > 0) {
                favBadge.textContent = state.favorites.length;
                favBadge.classList.remove('hidden');
            } else {
                favBadge.classList.add('hidden');
            }

            if (state.trash.length > 0) {
                trashBadge.textContent = state.trash.length;
                trashBadge.classList.remove('hidden');
            } else {
                trashBadge.classList.add('hidden');
            }
        }

        function renderDocks() {
            for (let slot = 0; slot < 3; slot++) {
                const container = document.getElementById(`dock-pill-${slot}`);
                container.innerHTML = '';

                const slotApps = state.apps
                    .filter(a => a.slot === slot)
                    .sort((a, b) => a.order - b.order);

                slotApps.forEach(app => {
                    const btn = document.createElement('button');
                    btn.id = `dock-btn-${app.id}`;
                    btn.title = app.name;
                    const isOpen = activeViewKey === `app:${app.id}`;
                    btn.className = `dock-icon-btn w-10 h-10 sm:w-11 sm:h-11 rounded-full ${app.bgClass} ${isOpen ? 'active-trigger-ring' : ''} flex items-center justify-center shrink-0 shadow-sm`;
                    btn.innerHTML = app.svg || createLetterSvg(app.name);
                    btn.onclick = (e) => toggleAppView(app.id, e.currentTarget);
                    container.appendChild(btn);
                });
            }
            updateBadges();
        }

        function getTargetWindowBounds(isSystem) {
            const stageRect = document.getElementById('center-stage').getBoundingClientRect();
            const vw = window.innerWidth;

            if (isSystem) {
                const maxW = vw < 640 ? Math.min(stageRect.width, vw - 20) : (vw < 1024 ? 460 : 480);
                const maxH = vw < 640 ? Math.min(stageRect.height, 430) : Math.min(stageRect.height, 450);
                const width = Math.min(stageRect.width, maxW);
                const height = Math.min(stageRect.height, maxH);
                return {
                    width,
                    height,
                    left: stageRect.left + (stageRect.width - width) / 2,
                    top: stageRect.top + (stageRect.height - height) / 2
                };
            }

            return {
                width: stageRect.width,
                height: stageRect.height,
                left: stageRect.left,
                top: stageRect.top
            };
        }

        function clearActiveButtonHighlights() {
            document.querySelectorAll('.active-trigger-ring').forEach(el => el.classList.remove('active-trigger-ring'));
            const plusIcon = document.getElementById('plus-btn-icon');
            const gearIcon = document.getElementById('gear-btn-icon');
            if (plusIcon) plusIcon.style.transform = 'rotate(0deg)';
            if (gearIcon) gearIcon.style.transform = 'rotate(0deg)';
        }

        function toggleAppView(appId, triggerEl) {
            const targetKey = `app:${appId}`;
            if (activeViewKey === targetKey) {
                closeUniversalWindow();
                return;
            }
            const app = state.apps.find(a => a.id === appId);
            if (!app) return;

            openUniversalWindow({
                viewKey: targetKey,
                triggerEl,
                isSystem: false,
                renderFn: () => renderAppPage(appId)
            });
        }

        function toggleSystemView(sysName, triggerEl) {
            const targetKey = `sys:${sysName}`;
            if (activeViewKey === targetKey) {
                closeUniversalWindow();
                return;
            }

            const renderMap = {
                favorites: renderFavoritesPage,
                trash: renderTrashPage,
                add: renderAddShortcutPage,
                settings: renderSettingsPage
            };

            openUniversalWindow({
                viewKey: targetKey,
                triggerEl,
                isSystem: true,
                renderFn: renderMap[sysName]
            });
        }

        function openUniversalWindow({ viewKey, triggerEl, isSystem, renderFn }) {
            closeAllSubPopovers(true);
            clearActiveButtonHighlights();

            const win = document.getElementById('universal-morph-window');
            const backdrop = document.getElementById('stage-backdrop');

            const btnRect = triggerEl.getBoundingClientRect();
            const bounds = getTargetWindowBounds(isSystem);

            activeViewKey = viewKey;
            activeTriggerId = triggerEl.id;
            lastTriggerRect = btnRect;

            triggerEl.classList.add('active-trigger-ring');
            if (viewKey === 'sys:add') {
                const plusIcon = document.getElementById('plus-btn-icon');
                if (plusIcon) plusIcon.style.transform = 'rotate(45deg)';
            } else if (viewKey === 'sys:settings') {
                const gearIcon = document.getElementById('gear-btn-icon');
                if (gearIcon) gearIcon.style.transform = 'rotate(90deg)';
            }

            renderFn();

            const startRadius = Math.max(btnRect.width, btnRect.height);
            win.style.transition = 'none';
            win.style.top = `${btnRect.top}px`;
            win.style.left = `${btnRect.left}px`;
            win.style.width = `${btnRect.width}px`;
            win.style.height = `${btnRect.height}px`;
            win.style.borderRadius = `${startRadius}px`;
            win.style.clipPath = `inset(0 round ${startRadius}px)`;
            win.style.webkitClipPath = `inset(0 round ${startRadius}px)`;
            win.style.transform = 'scale(0.88)';
            win.style.opacity = '0.25';
            win.classList.remove('hidden');
            win.classList.add('flex');

            win.offsetHeight;

            win.style.transition = '';
            win.style.top = `${bounds.top}px`;
            win.style.left = `${bounds.left}px`;
            win.style.width = `${bounds.width}px`;
            win.style.height = `${bounds.height}px`;
            win.style.borderRadius = '38px';
            win.style.clipPath = 'inset(0 round 38px)';
            win.style.webkitClipPath = 'inset(0 round 38px)';
            win.style.transform = 'scale(1)';
            win.style.opacity = '1';

            backdrop.classList.add('active');
        }

        function closeUniversalWindow(callbackAfterClose) {
            closeAllSubPopovers(true);
            clearActiveButtonHighlights();

            const win = document.getElementById('universal-morph-window');
            const backdrop = document.getElementById('stage-backdrop');
            backdrop.classList.remove('active');

            if (win.classList.contains('hidden')) {
                activeViewKey = null;
                activeTriggerId = null;
                if (callbackAfterClose) callbackAfterClose();
                return;
            }

            const originBtn = activeTriggerId ? document.getElementById(activeTriggerId) : null;
            const targetRect = originBtn ? originBtn.getBoundingClientRect() : lastTriggerRect;

            if (targetRect) {
                const endRadius = Math.max(targetRect.width, targetRect.height);
                win.style.top = `${targetRect.top}px`;
                win.style.left = `${targetRect.left}px`;
                win.style.width = `${targetRect.width}px`;
                win.style.height = `${targetRect.height}px`;
                win.style.borderRadius = `${endRadius}px`;
                win.style.clipPath = `inset(0 round ${endRadius}px)`;
                win.style.webkitClipPath = `inset(0 round ${endRadius}px)`;
                win.style.transform = 'scale(0.85)';
                win.style.opacity = '0';
            } else {
                win.style.opacity = '0';
            }

            activeViewKey = null;
            activeTriggerId = null;

            const delay = Math.round(state.settings.speed * 1000 * 0.85);
            setTimeout(() => {
                win.classList.add('hidden');
                win.classList.remove('flex');
                win.style.transform = 'scale(1)';
                if (callbackAfterClose) callbackAfterClose();
            }, delay);
        }

        function renderAppPage(appId) {
            const app = state.apps.find(a => a.id === appId);
            const container = document.getElementById('morph-window-content');
            if (!app) return;

            const isFav = state.favorites.includes(app.id);

            container.innerHTML = `
                <div class="flex items-center justify-between px-4 sm:px-6 py-3.5 sm:py-4 border-b border-black/5 dark:border-white/10 shrink-0">
                    <div class="flex items-center gap-3 min-w-0">
                        <div class="w-11 h-11 rounded-full ${app.bgClass} flex items-center justify-center shrink-0 shadow">
                            ${app.svg || createLetterSvg(app.name)}
                        </div>
                        <div class="min-w-0">
                            <h2 class="font-semibold text-base sm:text-lg truncate">${escapeHtml(app.name)}</h2>
                            <p class="text-xs opacity-65 truncate">${escapeHtml(app.handle)} • ${SLOT_NAMES[app.slot]}</p>
                        </div>
                    </div>

                    <div class="flex items-center gap-2 shrink-0">
                        <button onclick="toggleFavorite('${app.id}')" title="${isFav ? 'Retirer des favoris' : 'Ajouter aux favoris'}"
                            class="w-10 h-10 rounded-full ${isFav ? 'bg-rose-500 text-white' : 'bg-white/60 dark:bg-white/10 text-rose-500'} flex items-center justify-center border border-white/50 transition-transform active:scale-90">
                            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                                <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
                            </svg>
                        </button>

                        <button onclick="moveAppToTrash('${app.id}')" title="Envoyer dans la corbeille"
                            class="w-10 h-10 rounded-full bg-white/60 dark:bg-white/10 hover:bg-amber-500/20 text-amber-600 dark:text-amber-400 flex items-center justify-center border border-white/50 transition-transform active:scale-90">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/>
                            </svg>
                        </button>

                        <button onclick="closeUniversalWindow()" title="Fermer"
                            class="w-10 h-10 rounded-full bg-black/5 dark:bg-white/10 flex items-center justify-center font-semibold text-sm transition-transform active:scale-90">
                            ✕
                        </button>
                    </div>
                </div>

                <div class="flex-1 p-5 sm:p-8 flex flex-col items-center justify-center text-center overflow-y-auto custom-scroll">
                    <div class="w-20 h-20 rounded-full ${app.bgClass} flex items-center justify-center shadow-lg mb-4 scale-110">
                        ${app.svg || createLetterSvg(app.name)}
                    </div>
                    <h3 class="text-xl sm:text-2xl font-bold mb-1.5">${escapeHtml(app.name)}</h3>
                    <p class="text-sm opacity-75 max-w-md mb-6">${escapeHtml(app.desc || 'Espace dédié à votre réseau social.')}</p>

                    <div class="flex flex-wrap items-center justify-center gap-3">
                        <a href="${escapeHtml(app.url)}" target="_blank" rel="noopener noreferrer"
                            class="px-5 py-2.5 rounded-full bg-slate-900 text-white dark:bg-white dark:text-slate-900 text-sm font-semibold shadow hover:opacity-90 transition">
                            Ouvrir ${escapeHtml(app.name)}
                        </a>
                        <button onclick="toggleFavorite('${app.id}')"
                            class="px-5 py-2.5 rounded-full bg-white/65 dark:bg-white/10 border border-white/60 text-sm font-semibold transition">
                            ${isFav ? 'Dans les favoris ♥' : 'Ajouter aux favoris ♡'}
                        </button>
                    </div>
                </div>
            `;
        }

        function toggleFavorite(appId) {
            const idx = state.favorites.indexOf(appId);
            const app = state.apps.find(a => a.id === appId);
            if (idx >= 0) {
                state.favorites.splice(idx, 1);
                showToast(`${app ? app.name : 'Réseau'} retiré des favoris`);
            } else {
                state.favorites.push(appId);
                showToast(`${app ? app.name : 'Réseau'} ajouté aux favoris`);
            }
            saveState();
            updateBadges();
            if (activeViewKey === `app:${appId}`) {
                renderAppPage(appId);
            } else if (activeViewKey === 'sys:favorites') {
                renderFavoritesPage();
            }
        }

        function moveAppToTrash(appId) {
            const idx = state.apps.findIndex(a => a.id === appId);
            if (idx === -1) return;
            const [removed] = state.apps.splice(idx, 1);
            state.trash.unshift(removed);
            saveState();
            renderDocks();
            showToast(`${removed.name} envoyé dans la corbeille`);
            closeUniversalWindow();
        }

        function renderFavoritesPage() {
            const container = document.getElementById('morph-window-content');
            const favApps = state.favorites
                .map(id => state.apps.find(a => a.id === id))
                .filter(Boolean);

            container.innerHTML = `
                <div class="flex items-center justify-between px-5 py-4 border-b border-black/5 dark:border-white/10 shrink-0">
                    <div class="flex items-center gap-2.5">
                        <span class="w-8 h-8 rounded-full bg-rose-500/15 text-rose-500 flex items-center justify-center">♥</span>
                        <h2 class="font-semibold text-base">Favoris</h2>
                    </div>
                    <button onclick="closeUniversalWindow()" class="w-8 h-8 rounded-full bg-black/5 dark:bg-white/10 flex items-center justify-center text-xs font-bold">✕</button>
                </div>

                <div class="flex-1 p-4 overflow-y-auto custom-scroll space-y-2.5">
                    ${favApps.length === 0 ? `
                        <div class="h-full flex flex-col items-center justify-center text-center opacity-60 py-8">
                            <p class="text-sm font-medium">Aucun favori pour le moment</p>
                            <p class="text-xs mt-1">Ouvrez un réseau en bas puis appuyez sur le cœur.</p>
                        </div>
                    ` : favApps.map(app => `
                        <div class="flex items-center justify-between p-2.5 rounded-full bg-white/55 dark:bg-white/10 border border-white/50">
                            <button onclick="openFavApp('${app.id}')" class="flex items-center gap-3 min-w-0 flex-1 text-left">
                                <span class="w-10 h-10 rounded-full ${app.bgClass} flex items-center justify-center shrink-0 shadow-sm">
                                    ${app.svg || createLetterSvg(app.name)}
                                </span>
                                <div class="min-w-0">
                                    <p class="text-sm font-semibold truncate">${escapeHtml(app.name)}</p>
                                    <p class="text-xs opacity-65 truncate">${escapeHtml(app.handle)}</p>
                                </div>
                            </button>
                            <button onclick="toggleFavorite('${app.id}')" title="Retirer" class="w-9 h-9 rounded-full text-rose-500 hover:bg-rose-500/15 flex items-center justify-center shrink-0">
                                ♥
                            </button>
                        </div>
                    `).join('')}
                </div>
            `;
        }

        function openFavApp(appId) {
            closeUniversalWindow(() => {
                const btn = document.getElementById(`dock-btn-${appId}`);
                if (btn) toggleAppView(appId, btn);
            });
        }

        function renderTrashPage() {
            const container = document.getElementById('morph-window-content');

            container.innerHTML = `
                <div class="flex items-center justify-between px-5 py-4 border-b border-black/5 dark:border-white/10 shrink-0">
                    <div class="flex items-center gap-2.5">
                        <span class="w-8 h-8 rounded-full bg-amber-500/15 text-amber-600 dark:text-amber-400 flex items-center justify-center text-sm">🗑</span>
                        <h2 class="font-semibold text-base">Corbeille</h2>
                    </div>
                    <button onclick="closeUniversalWindow()" class="w-8 h-8 rounded-full bg-black/5 dark:bg-white/10 flex items-center justify-center text-xs font-bold">✕</button>
                </div>

                <div class="flex-1 p-4 overflow-y-auto custom-scroll space-y-2.5">
                    ${state.trash.length === 0 ? `
                        <div class="h-full flex flex-col items-center justify-center text-center opacity-60 py-8">
                            <p class="text-sm font-medium">La corbeille est vide</p>
                            <p class="text-xs mt-1">Les icônes envoyées ici pourront être restaurées à leur place.</p>
                        </div>
                    ` : state.trash.map((app, index) => `
                        <div class="flex items-center justify-between p-2.5 rounded-full bg-white/55 dark:bg-white/10 border border-white/50">
                            <div class="flex items-center gap-3 min-w-0">
                                <span class="w-10 h-10 rounded-full ${app.bgClass} flex items-center justify-center shrink-0 shadow-sm">
                                    ${app.svg || createLetterSvg(app.name)}
                                </span>
                                <div class="min-w-0">
                                    <p class="text-sm font-semibold truncate">${escapeHtml(app.name)}</p>
                                    <p class="text-xs opacity-65 truncate">${SLOT_NAMES[app.slot] || 'Dock'}</p>
                                </div>
                            </div>
                            <button onclick="restoreFromTrash(${index})"
                                class="px-3.5 py-1.5 rounded-full bg-slate-900 text-white dark:bg-white dark:text-slate-900 text-xs font-semibold shrink-0">
                                Restaurer
                            </button>
                        </div>
                    `).join('')}
                </div>
            `;
        }

        function restoreFromTrash(index) {
            const [item] = state.trash.splice(index, 1);
            if (!item) return;

            const sameSlot = state.apps.filter(a => a.slot === item.slot);
            const targetOrder = typeof item.order === 'number' ? item.order : sameSlot.length;

            state.apps.forEach(a => {
                if (a.slot === item.slot && a.order >= targetOrder) {
                    a.order += 1;
                }
            });

            item.order = targetOrder;
            state.apps.push(item);
            saveState();
            renderDocks();
            renderTrashPage();
            showToast(`${item.name} restauré dans ${SLOT_NAMES[item.slot]}`);
        }

        function renderAddShortcutPage() {
            const container = document.getElementById('morph-window-content');
            const colorObj = COLOR_CHOICES.find(c => c.key === draftShortcut.colorKey) || COLOR_CHOICES[4];

            container.innerHTML = `
                <div class="flex items-center justify-between px-5 py-4 border-b border-black/5 dark:border-white/10 shrink-0">
                    <h2 class="font-semibold text-base">Nouveau raccourci</h2>
                    <button onclick="closeUniversalWindow()" class="w-8 h-8 rounded-full bg-black/5 dark:bg-white/10 flex items-center justify-center text-xs font-bold">✕</button>
                </div>

                <form onsubmit="createShortcut(event)" class="flex-1 p-4 sm:p-5 flex flex-col justify-between gap-3 overflow-y-auto custom-scroll">
                    <div class="space-y-3">
                        <div>
                            <label class="block text-xs font-semibold opacity-70 mb-1 px-1">Nom</label>
                            <input id="shortcut-name" type="text" required placeholder="Ex : Telegram"
                                class="w-full px-4 py-2.5 rounded-full bg-white/70 dark:bg-white/10 border border-white/60 text-sm outline-none focus:ring-2 focus:ring-sky-400">
                        </div>

                        <div>
                            <label class="block text-xs font-semibold opacity-70 mb-1 px-1">Lien (optionnel)</label>
                            <input id="shortcut-url" type="url" placeholder="https://..."
                                class="w-full px-4 py-2.5 rounded-full bg-white/70 dark:bg-white/10 border border-white/60 text-sm outline-none focus:ring-2 focus:ring-sky-400">
                        </div>

                        <!-- Deux boutons dépliants à ressort iOS 27 -->
                        <div class="grid grid-cols-2 gap-2.5 pt-1">
                            <button id="btn-trigger-dock-slot" type="button" onclick="openSubPopover('dock', this)"
                                class="h-12 px-3.5 rounded-full bg-white/70 dark:bg-white/10 border border-white/60 flex items-center justify-between gap-2 text-left transition active:scale-95">
                                <span class="text-xs font-semibold truncate">${SLOT_NAMES[draftShortcut.slot]}</span>
                                <span class="text-xs opacity-60">▾</span>
                            </button>

                            <button id="btn-trigger-btn-color" type="button" onclick="openSubPopover('color', this)"
                                class="h-12 px-3.5 rounded-full bg-white/70 dark:bg-white/10 border border-white/60 flex items-center justify-between gap-2 text-left transition active:scale-95">
                                <span class="flex items-center gap-2 min-w-0">
                                    <span class="w-5 h-5 rounded-full ${colorObj.bgClass} shrink-0 border border-white/70"></span>
                                    <span class="text-xs font-semibold truncate">${colorObj.label}</span>
                                </span>
                                <span class="text-xs opacity-60">▾</span>
                            </button>
                        </div>
                    </div>

                    <button type="submit"
                        class="w-full py-3 rounded-full bg-slate-900 text-white dark:bg-white dark:text-slate-900 text-sm font-semibold shadow transition active:scale-98">
                        Ajouter au Dock
                    </button>
                </form>
            `;
        }

        function openSubPopover(type, triggerEl) {
            const popId = type === 'dock' ? 'popover-dock-slot' : 'popover-btn-color';
            const pop = document.getElementById(popId);

            if (activeSubPopover === type && !pop.classList.contains('hidden')) {
                closeAllSubPopovers(false);
                return;
            }

            closeAllSubPopovers(true);
            activeSubPopover = type;
            activeSubTriggerEl = triggerEl;

            if (type === 'dock') {
                const optContainer = document.getElementById('dock-slot-options');
                optContainer.innerHTML = SLOT_NAMES.map((name, idx) => {
                    const active = draftShortcut.slot === idx;
                    return `
                        <button type="button" onclick="selectDraftSlot(${idx})"
                            class="py-2.5 px-2 rounded-full text-xs font-semibold border transition ${active ? 'bg-slate-900 text-white dark:bg-white dark:text-slate-900 border-transparent' : 'bg-white/60 dark:bg-white/10 border-white/50'}">
                            ${name.replace('Dock ', '')}
                        </button>
                    `;
                }).join('');
            } else {
                const colorContainer = document.getElementById('btn-color-options');
                colorContainer.innerHTML = COLOR_CHOICES.map(c => {
                    const active = draftShortcut.colorKey === c.key;
                    return `
                        <button type="button" onclick="selectDraftColor('${c.key}')" title="${c.label}"
                            class="w-10 h-10 rounded-full ${c.bgClass} border-2 ${active ? 'border-slate-900 dark:border-white scale-110 shadow-md' : 'border-white/70'} transition">
                        </button>
                    `;
                }).join('');
            }

            const rect = triggerEl.getBoundingClientRect();
            const popWidth = Math.min(280, window.innerWidth - 32);
            const popHeight = 112;
            const targetLeft = Math.max(16, Math.min(window.innerWidth - popWidth - 16, rect.left + rect.width / 2 - popWidth / 2));
            const targetTop = Math.max(16, rect.top - popHeight - 10);

            const startRadius = Math.max(rect.width, rect.height);
            pop.style.transition = 'none';
            pop.style.top = `${rect.top}px`;
            pop.style.left = `${rect.left}px`;
            pop.style.width = `${rect.width}px`;
            pop.style.height = `${rect.height}px`;
            pop.style.borderRadius = `${startRadius}px`;
            pop.style.clipPath = `inset(0 round ${startRadius}px)`;
            pop.style.webkitClipPath = `inset(0 round ${startRadius}px)`;
            pop.style.transform = 'scale(0.88)';
            pop.style.opacity = '0.25';
            pop.classList.remove('hidden');
            pop.classList.add('flex');

            pop.offsetHeight;

            pop.style.transition = '';
            pop.style.top = `${targetTop}px`;
            pop.style.left = `${targetLeft}px`;
            pop.style.width = `${popWidth}px`;
            pop.style.height = `${popHeight}px`;
            pop.style.borderRadius = '28px';
            pop.style.clipPath = 'inset(0 round 28px)';
            pop.style.webkitClipPath = 'inset(0 round 28px)';
            pop.style.transform = 'scale(1)';
            pop.style.opacity = '1';
        }

        function closeAllSubPopovers(instant) {
            ['dock', 'color'].forEach(type => {
                const popId = type === 'dock' ? 'popover-dock-slot' : 'popover-btn-color';
                const pop = document.getElementById(popId);
                if (!pop || pop.classList.contains('hidden')) return;

                if (instant) {
                    pop.classList.add('hidden');
                    pop.classList.remove('flex');
                    return;
                }

                const trigger = type === 'dock'
                    ? document.getElementById('btn-trigger-dock-slot')
                    : document.getElementById('btn-trigger-btn-color');

                if (trigger) {
                    const rect = trigger.getBoundingClientRect();
                    const endRadius = Math.max(rect.width, rect.height);
                    pop.style.top = `${rect.top}px`;
                    pop.style.left = `${rect.left}px`;
                    pop.style.width = `${rect.width}px`;
                    pop.style.height = `${rect.height}px`;
                    pop.style.borderRadius = `${endRadius}px`;
                    pop.style.clipPath = `inset(0 round ${endRadius}px)`;
                    pop.style.webkitClipPath = `inset(0 round ${endRadius}px)`;
                    pop.style.transform = 'scale(0.88)';
                    pop.style.opacity = '0';
                } else {
                    pop.style.opacity = '0';
                }

                setTimeout(() => {
                    pop.classList.add('hidden');
                    pop.classList.remove('flex');
                    pop.style.transform = 'scale(1)';
                }, 320);
            });

            activeSubPopover = null;
            activeSubTriggerEl = null;
        }

        function selectDraftSlot(slotIdx) {
            draftShortcut.slot = slotIdx;
            closeAllSubPopovers(false);
            renderAddShortcutPage();
        }

        function selectDraftColor(colorKey) {
            draftShortcut.colorKey = colorKey;
            closeAllSubPopovers(false);
            renderAddShortcutPage();
        }

        function createShortcut(e) {
            e.preventDefault();
            const nameInput = document.getElementById('shortcut-name');
            const urlInput = document.getElementById('shortcut-url');
            const name = nameInput.value.trim();
            if (!name) return;

            const colorObj = COLOR_CHOICES.find(c => c.key === draftShortcut.colorKey) || COLOR_CHOICES[4];
            const slotApps = state.apps.filter(a => a.slot === draftShortcut.slot);
            const newApp = {
                id: `custom_${Date.now()}`,
                name,
                handle: `@${name.toLowerCase().replace(/[^a-z0-9]/g, '') || 'dock'}`,
                url: urlInput.value.trim() || 'https://example.com',
                slot: draftShortcut.slot,
                order: slotApps.length,
                bgClass: colorObj.bgClass,
                colorKey: colorObj.key,
                svg: createLetterSvg(name),
                desc: `Raccourci personnalisé vers ${name}.`
            };

            state.apps.push(newApp);
            saveState();
            renderDocks();
            showToast(`${name} ajouté au ${SLOT_NAMES[newApp.slot]}`);
            closeUniversalWindow();
        }

        function renderSettingsPage() {
            const container = document.getElementById('morph-window-content');
            const { theme, blur, speed } = state.settings;

            container.innerHTML = `
                <div class="flex items-center justify-between px-5 py-4 border-b border-black/5 dark:border-white/10 shrink-0">
                    <h2 class="font-semibold text-base">Paramètres</h2>
                    <button onclick="closeUniversalWindow()" class="w-8 h-8 rounded-full bg-black/5 dark:bg-white/10 flex items-center justify-center text-xs font-bold">✕</button>
                </div>

                <div class="flex-1 p-5 space-y-5 overflow-y-auto custom-scroll">
                    <div>
                        <label class="block text-xs font-semibold uppercase tracking-wider opacity-70 mb-2">Thème</label>
                        <div class="grid grid-cols-3 gap-2">
                            <button onclick="updateSetting('theme', 'aurora')"
                                class="py-2.5 px-3 rounded-full text-xs font-semibold border transition ${theme === 'aurora' ? 'bg-slate-900 text-white dark:bg-white dark:text-slate-900 border-transparent' : 'bg-white/60 dark:bg-white/10 border-white/50'}">
                                Aurore 27
                            </button>
                            <button onclick="updateSetting('theme', 'light-pure')"
                                class="py-2.5 px-3 rounded-full text-xs font-semibold border transition ${theme === 'light-pure' ? 'bg-slate-900 text-white dark:bg-white dark:text-slate-900 border-transparent' : 'bg-white/60 dark:bg-white/10 border-white/50'}">
                                Clair Pur
                            </button>
                            <button onclick="updateSetting('theme', 'dark')"
                                class="py-2.5 px-3 rounded-full text-xs font-semibold border transition ${theme === 'dark' ? 'bg-slate-900 text-white dark:bg-white dark:text-slate-900 border-transparent' : 'bg-white/60 dark:bg-white/10 border-white/50'}">
                                Sombre
                            </button>
                        </div>
                    </div>

                    <div>
                        <div class="flex items-center justify-between text-xs font-semibold mb-1.5">
                            <span class="uppercase tracking-wider opacity-70">Flou Glassmorphism</span>
                            <span id="blur-val">${blur}px</span>
                        </div>
                        <input type="range" min="10" max="48" value="${blur}"
                            oninput="updateSetting('blur', Number(this.value)); document.getElementById('blur-val').textContent = this.value + 'px';"
                            class="w-full accent-sky-500 cursor-pointer">
                    </div>

                    <div>
                        <div class="flex items-center justify-between text-xs font-semibold mb-1.5">
                            <span class="uppercase tracking-wider opacity-70">Durée ressort iOS 27</span>
                            <span id="speed-val">${speed.toFixed(2)}s</span>
                        </div>
                        <input type="range" min="0.28" max="0.95" step="0.02" value="${speed}"
                            oninput="updateSetting('speed', Number(this.value)); document.getElementById('speed-val').textContent = Number(this.value).toFixed(2) + 's';"
                            class="w-full accent-sky-500 cursor-pointer">
                    </div>

                    <div class="pt-2">
                        <button onclick="resetAllDock()"
                            class="w-full py-2.5 rounded-full bg-rose-500/15 hover:bg-rose-500/25 text-rose-600 dark:text-rose-400 text-xs font-semibold transition">
                            Réinitialiser les raccourcis
                        </button>
                    </div>
                </div>
            `;
        }

        function updateSetting(key, value) {
            state.settings[key] = value;
            applySettings();
            saveState();
        }

        function resetAllDock() {
            state.apps = structuredClone(DEFAULT_APPS);
            state.favorites = ['instagram', 'spotify'];
            state.trash = [];
            saveState();
            renderDocks();
            showToast('Raccourcis réinitialisés');
            renderSettingsPage();
        }

        function handleViewportChange() {
            closeAllSubPopovers(true);
            const win = document.getElementById('universal-morph-window');
            if (!win.classList.contains('hidden') && activeViewKey) {
                const isSystem = activeViewKey.startsWith('sys:');
                const bounds = getTargetWindowBounds(isSystem);
                win.style.top = `${bounds.top}px`;
                win.style.left = `${bounds.left}px`;
                win.style.width = `${bounds.width}px`;
                win.style.height = `${bounds.height}px`;
            }
        }

        window.addEventListener('resize', handleViewportChange);
        window.addEventListener('orientationchange', () => setTimeout(handleViewportChange, 120));

        window.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') {
                if (activeSubPopover) {
                    closeAllSubPopovers(false);
                } else if (activeViewKey) {
                    closeUniversalWindow();
                }
            }
        });

        window.addEventListener('DOMContentLoaded', () => {
            setupHomeScreenIcons();
            loadState();
            renderDocks();
        });
    </script>
</body>
</html>