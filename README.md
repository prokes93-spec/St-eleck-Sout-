<!DOCTYPE html>
<html lang="cs" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SOUTĚŽ STŘELBY MUŽI – Přehled a úpravy</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            range: {
              bg: '#070b12',
              panel: '#0f1726',
              card: '#152035',
              border: '#253552',
              gold: '#fbbf24',
              silver: '#cbd5e1',
              bronze: '#fb923c',
              accent: '#38bdf8',
            }
          }
        }
      }
    };
  </script>

  <!-- Inter Font -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />

  <!-- SheetJS (CDN with CSV fallback) -->
  <script src="https://cdn.sheetjs.com/xlsx-0.20.3/package/dist/xlsx.full.min.js"></script>

  <style>
    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background-color: #070b12;
      color: #f8fafc;
      overflow-x: hidden;
    }

    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }

    /* TV / Broadcast mode scaling */
    body.tv-mode .tv-hide {
      display: none !important;
    }
    body.tv-mode .tv-title {
      font-size: 1.75rem !important;
    }
    body.tv-mode table th,
    body.tv-mode table td {
      padding-top: 0.95rem !important;
      padding-bottom: 0.95rem !important;
      font-size: 1.125rem !important;
    }

    /* Subtle target reticle background */
    .target-grid {
      background-image: radial-gradient(circle at 1px 1px, rgba(56, 189, 248, 0.08) 1px, transparent 0);
      background-size: 24px 24px;
    }

    /* Hide number spinners for clean numpad editing */
    input[type="number"].shot-input::-webkit-inner-spin-button,
    input[type="number"].shot-input::-webkit-outer-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }
    input[type="number"].shot-input {
      -moz-appearance: textfield;
    }

    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #0b1220;
    }
    ::-webkit-scrollbar-thumb {
      background: #273857;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #3d5682;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-range-bg target-grid text-slate-100 selection:bg-sky-500/30 selection:text-sky-200">

  <!-- Top Navigation & Broadcast Bar -->
  <header class="sticky top-0 z-40 border-b border-range-border bg-range-panel/95 backdrop-blur-md">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
      <!-- Title & Target Emblem -->
      <div class="flex items-center gap-3 min-w-0">
        <div class="h-11 w-11 rounded-2xl bg-gradient-to-br from-amber-400 via-sky-500 to-indigo-600 p-[1.5px] shadow-lg shadow-sky-500/15 shrink-0">
          <div class="w-full h-full rounded-[14px] bg-range-panel flex items-center justify-center">
            <svg class="w-6 h-6 text-amber-300" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
              <circle cx="12" cy="12" r="9" />
              <circle cx="12" cy="12" r="5" />
              <circle cx="12" cy="12" r="1.5" fill="currentColor" />
            </svg>
          </div>
        </div>
        <div class="min-w-0">
          <h1 class="tv-title text-base sm:text-xl font-black tracking-tight text-white truncate">
            SOUTĚŽ STŘELBY MUŽI – Přehled a úpravy
          </h1>
          <p id="saveStatusMeta" class="text-xs text-slate-400 truncate">
            18 družstev • 54 střelců • 3×5 ran (max. 150 / 450 b.)
          </p>
        </div>
      </div>

      <!-- Toolbar Actions -->
      <div class="flex flex-wrap items-center gap-2">
        <button id="exportXlsxBtn" type="button" class="tv-hide inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs sm:text-sm font-bold bg-emerald-500 hover:bg-emerald-400 text-slate-950 transition shadow-sm shadow-emerald-500/20">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.3" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
          </svg>
          <span>Export XLSX / CSV</span>
        </button>

        <button id="exportJsonBtn" type="button" class="tv-hide inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-range-card hover:bg-slate-700/70 text-slate-200 border border-range-border transition">
          <span>Export JSON</span>
        </button>

        <label for="importJsonInput" class="tv-hide cursor-pointer inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-range-card hover:bg-slate-700/70 text-slate-200 border border-range-border transition">
          <span>Import JSON</span>
        </label>
        <input id="importJsonInput" type="file" accept=".json,application/json" class="hidden" />

        <button id="resetDataBtn" type="button" class="tv-hide inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-rose-500/15 hover:bg-rose-500/25 text-rose-300 border border-rose-500/35 transition">
          <span>Obnovit původní data</span>
        </button>

        <button id="tvModeBtn" type="button" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs sm:text-sm font-bold bg-sky-500 hover:bg-sky-400 text-slate-950 transition">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
          </svg>
          <span id="tvModeLabel">TV režim</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Notification Banner (replaces alert/confirm) -->
  <div id="banner" class="hidden max-w-7xl w-full mx-auto px-3 sm:px-6 pt-3">
    <div id="bannerInner" class="flex flex-wrap items-center justify-between gap-3 px-4 py-3 rounded-xl border text-sm">
      <span id="bannerText" class="font-medium"></span>
      <div class="flex items-center gap-2">
        <button id="bannerConfirmBtn" type="button" class="hidden px-3 py-1 rounded-lg text-xs font-bold bg-rose-500 text-white hover:bg-rose-400">
          Potvrdit obnovení
        </button>
        <button id="bannerCloseBtn" type="button" class="text-xs font-bold uppercase opacity-75 hover:opacity-100">
          Zavřít
        </button>
      </div>
    </div>
  </div>

  <!-- Main Workspace -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-3 sm:px-6 py-5 space-y-5">

    <!-- KPI Summary Strip -->
    <section class="tv-hide grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
      <div class="rounded-2xl bg-range-panel border border-range-border p-4">
        <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Nejlepší družstvo</div>
        <div id="kpiTopTeam" class="text-base sm:text-lg font-extrabold text-amber-300 truncate mt-1">–</div>
        <div id="kpiTopTeamPts" class="text-2xl font-black text-white tabular-nums mt-0.5">0 b.</div>
      </div>
      <div class="rounded-2xl bg-range-panel border border-range-border p-4">
        <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Nejlepší jednotlivec</div>
        <div id="kpiTopShooter" class="text-base sm:text-lg font-extrabold text-sky-300 truncate mt-1">–</div>
        <div id="kpiTopShooterPts" class="text-2xl font-black text-white tabular-nums mt-0.5">0 b.</div>
      </div>
      <div class="rounded-2xl bg-range-panel border border-range-border p-4">
        <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Průměr družstva</div>
        <div id="kpiAvgTeam" class="text-2xl sm:text-3xl font-black text-emerald-400 tabular-nums mt-1">0.0</div>
        <div class="text-[11px] text-slate-400 mt-0.5">z 450 max. bodů</div>
      </div>
      <div class="rounded-2xl bg-range-panel border border-range-border p-4">
        <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Zapsané rány (0–10)</div>
        <div id="kpiShotsCount" class="text-2xl sm:text-3xl font-black text-white tabular-nums mt-1">810</div>
        <div id="kpiEditedBadge" class="text-[11px] text-slate-400 mt-0.5">Původní data z Excelu</div>
      </div>
    </section>

    <!-- Tabs & Search Bar -->
    <section class="flex flex-col md:flex-row md:items-center justify-between gap-3 bg-range-panel border border-range-border rounded-2xl p-3">
      <div class="flex flex-wrap items-center gap-1.5" role="tablist">
        <button data-tab="teams" class="tab-btn px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-sky-500 text-slate-950 transition">
          Pořadí družstev
        </button>
        <button data-tab="shooters" class="tab-btn px-4 py-2 rounded-xl text-xs sm:text-sm font-bold text-slate-300 hover:bg-slate-800 transition">
          Pořadí jednotlivců
        </button>
        <button data-tab="edit" class="tab-btn tv-hide px-4 py-2 rounded-xl text-xs sm:text-sm font-bold text-slate-300 hover:bg-slate-800 transition">
          Úprava ran
        </button>
        <button data-tab="detail" class="tab-btn px-4 py-2 rounded-xl text-xs sm:text-sm font-bold text-slate-300 hover:bg-slate-800 transition">
          Detail družstva
        </button>
      </div>

      <div class="tv-hide flex items-center gap-2">
        <div class="relative flex-1 sm:w-72">
          <input id="searchInput" type="text" placeholder="Hledat družstvo nebo střelce..." class="w-full pl-9 pr-3 py-2 rounded-xl text-xs sm:text-sm bg-range-bg border border-range-border text-white placeholder-slate-500 focus:outline-none focus:border-sky-400" />
          <svg class="w-4 h-4 text-slate-500 absolute left-3 top-1/2 -translate-y-1/2" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
          </svg>
        </div>
      </div>
    </section>

    <!-- TAB 1: TEAMS STANDINGS -->
    <section id="tab-teams" class="tab-panel space-y-4">
      <div class="rounded-2xl border border-range-border bg-range-panel overflow-hidden">
        <div class="px-4 sm:px-6 py-4 border-b border-range-border flex flex-wrap items-center justify-between gap-2">
          <div>
            <h2 class="text-base sm:text-lg font-extrabold text-white">Pořadí družstev</h2>
            <p class="text-xs text-slate-400">Kliknutím na řádek otevřete detail družstva a jeho střelců</p>
          </div>
          <span class="text-xs font-semibold text-slate-400">Dělená místa (standard competition ranking)</span>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="border-b border-range-border bg-range-bg/75 text-[11px] font-bold uppercase tracking-wider text-slate-400">
                <th class="py-3 px-4">Poř.</th>
                <th class="py-3 px-4">Družstvo</th>
                <th class="py-3 px-3 text-center">1. kolo</th>
                <th class="py-3 px-3 text-center">2. kolo</th>
                <th class="py-3 px-3 text-center">3. kolo</th>
                <th class="py-3 px-4 text-right">Celkem</th>
              </tr>
            </thead>
            <tbody id="teamsBody" class="divide-y divide-range-border/60 text-sm tabular-nums"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- TAB 2: SHOOTERS STANDINGS -->
    <section id="tab-shooters" class="tab-panel hidden space-y-4">
      <div class="rounded-2xl border border-range-border bg-range-panel overflow-hidden">
        <div class="px-4 sm:px-6 py-4 border-b border-range-border flex flex-wrap items-center justify-between gap-2">
          <div>
            <h2 class="text-base sm:text-lg font-extrabold text-white">Pořadí jednotlivců</h2>
            <p class="text-xs text-slate-400">54 střelců • součet 3 kol po 5 ranách (max. 150 bodů)</p>
          </div>
          <span class="text-xs font-semibold text-slate-400">Dělená místa</span>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="border-b border-range-border bg-range-bg/75 text-[11px] font-bold uppercase tracking-wider text-slate-400">
                <th class="py-3 px-4">Poř.</th>
                <th class="py-3 px-4">Střelec</th>
                <th class="py-3 px-4">Družstvo</th>
                <th class="py-3 px-3 text-center">1. kolo</th>
                <th class="py-3 px-3 text-center">2. kolo</th>
                <th class="py-3 px-3 text-center">3. kolo</th>
                <th class="py-3 px-4 text-right">Celkem</th>
              </tr>
            </thead>
            <tbody id="shootersBody" class="divide-y divide-range-border/60 text-sm tabular-nums"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- TAB 3: LIVE SHOT EDITOR -->
    <section id="tab-edit" class="tab-panel hidden space-y-4">
      <div class="rounded-2xl border border-range-border bg-range-panel p-4 sm:p-5 space-y-4">
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-3 border-b border-range-border pb-4">
          <div>
            <h2 class="text-base sm:text-lg font-extrabold text-white">Interaktivní úprava ran (3×5 ran)</h2>
            <p class="text-xs text-slate-400">
              Hodnoty 0–10. Použijte <span class="text-slate-200 font-semibold">Tab / Enter</span> nebo šipky pro rychlé zadávání z numerické klávesnice. Změny se ukládají automaticky.
            </p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <label for="editTeamSelect" class="text-xs font-bold uppercase text-slate-400">Družstvo:</label>
            <select id="editTeamSelect" class="px-3.5 py-2 rounded-xl text-sm font-bold bg-range-bg border border-range-border text-white focus:outline-none focus:border-sky-400"></select>
          </div>
        </div>

        <div id="editorContainer" class="space-y-4"></div>
      </div>
    </section>

    <!-- TAB 4: TEAM DETAIL -->
    <section id="tab-detail" class="tab-panel hidden space-y-4">
      <div class="rounded-2xl border border-range-border bg-range-panel p-4 sm:p-5 space-y-4">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-range-border pb-4">
          <div>
            <h2 id="detailTeamTitle" class="text-lg sm:text-2xl font-black text-white">Detail družstva</h2>
            <p id="detailTeamSubtitle" class="text-xs sm:text-sm text-slate-400"></p>
          </div>
          <div class="flex items-center gap-2">
            <select id="detailTeamSelect" class="px-3.5 py-2 rounded-xl text-sm font-bold bg-range-bg border border-range-border text-white focus:outline-none focus:border-sky-400"></select>
            <button id="jumpToEditBtn" type="button" class="tv-hide px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-sky-500 hover:bg-sky-400 text-slate-950 transition">
              Upravit rány
            </button>
          </div>
        </div>

        <div id="detailShootersGrid" class="grid grid-cols-1 lg:grid-cols-3 gap-4"></div>
      </div>
    </section>

  </main>

  <footer class="border-t border-range-border bg-range-panel/70 mt-10">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 py-3.5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400">
      <span>SOUTĚŽ STŘELBY MUŽI • Lokální úložiště localStorage • Standard competition ranking</span>
      <span id="footerTime">Připraveno</span>
    </div>
  </footer>

  <script>
    (function () {
      'use strict';

      const STORAGE_KEY = 'soutez_strelby_muzi_v1';

      // =========================================================================
      // 1. EXACT INITIAL DATA FROM SOUTĚŽ STŘELBY MUŽI.xlsx
      // =========================================================================
      const INITIAL_TEAMS = [
        {
          id: 1,
          name: 'Halže A',
          shooters: [
            { id: '1-1', name: 'Zdeněk Krasinský', r1: [8,8,9,9,10], r2: [10,7,6,6,5], r3: [7,6,6,4,1] },
            { id: '1-2', name: 'František Škrabal', r1: [9,9,9,9,7], r2: [9,8,7,7,6], r3: [10,9,7,5,6] },
            { id: '1-3', name: 'Miroslav Kofl', r1: [3,5,7,8,8], r2: [9,9,7,7,6], r3: [6,6,5,3,3] }
          ]
        },
        {
          id: 2,
          name: 'Stříbro 2',
          shooters: [
            { id: '2-1', name: 'Šulcová Adelá', r1: [4,8,8,9,9], r2: [9,7,7,7,4], r3: [10,9,8,7,7] },
            { id: '2-2', name: 'Šíp Milan', r1: [6,6,6,6,9], r2: [9,8,4,2,0], r3: [9,9,8,8,4] },
            { id: '2-3', name: 'Nedvěd František', r1: [9,9,9,6,10], r2: [8,7,7,5,5], r3: [8,7,6,5,5] }
          ]
        },
        {
          id: 3,
          name: 'Stříbro 1',
          shooters: [
            { id: '3-1', name: 'Václav Doha', r1: [10,10,10,9,9], r2: [9,8,7,6,2], r3: [9,8,8,5,5] },
            { id: '3-2', name: 'Tomáš Schun', r1: [7,7,7,5,0], r2: [9,7,6,3,2], r3: [9,9,8,7,8] },
            { id: '3-3', name: 'Roman Jarabica', r1: [5,5,6,7,9], r2: [9,8,8,5,1], r3: [8,5,4,3,4] }
          ]
        },
        {
          id: 4,
          name: 'Halže Sport',
          shooters: [
            { id: '4-1', name: 'Pavel Jendrichovský', r1: [10,9,8,8,8], r2: [6,6,7,5,3], r3: [8,7,5,2,1] },
            { id: '4-2', name: 'Štěpán Švejda', r1: [9,8,7,6,6], r2: [9,9,8,5,5], r3: [9,7,7,3,5] },
            { id: '4-3', name: 'Petr Trávníček', r1: [9,9,9,9,5], r2: [4,6,3,6,3], r3: [5,0,0,0,0] }
          ]
        },
        {
          id: 5,
          name: 'UDH - DRÁTI',
          shooters: [
            { id: '5-1', name: 'Stankov Jan', r1: [6,3,3,2,1], r2: [8,5,3,1,0], r3: [10,8,6,5,1] },
            { id: '5-2', name: 'Šebesta Jakub', r1: [6,8,6,4,0], r2: [6,6,6,0,0], r3: [8,8,5,4,3] },
            { id: '5-3', name: 'Dvořáček Vítěslav', r1: [9,9,9,6,4], r2: [10,9,8,5,3], r3: [10,4,4,3,0] }
          ]
        },
        {
          id: 6,
          name: 'Ošelín ml',
          shooters: [
            { id: '6-1', name: 'Hubert Heimlich', r1: [6,7,9,8,8], r2: [10,6,6,6,5], r3: [9,7,4,3,0] },
            { id: '6-2', name: 'Oskar Vlk', r1: [2,7,7,0,0], r2: [5,3,2,0,0], r3: [8,4,1,0,0] },
            { id: '6-3', name: 'Lukáš Šperl', r1: [8,7,6,0,0], r2: [6,3,2,1,0], r3: [5,5,4,4,0] }
          ]
        },
        {
          id: 7,
          name: 'Ošelín',
          shooters: [
            { id: '7-1', name: 'Bedřich Vaňáč', r1: [6,1,1,0,0], r2: [5,3,1,0,0], r3: [8,6,5,3,0] },
            { id: '7-2', name: 'Luděk Šediví', r1: [9,7,4,3,0], r2: [5,5,2,0,0], r3: [9,7,7,0,0] },
            { id: '7-3', name: 'Jiří Ševčík', r1: [10,10,9,8,5], r2: [9,7,5,4,4], r3: [8,7,7,4,6] }
          ]
        },
        {
          id: 8,
          name: 'Bezdružice muži',
          shooters: [
            { id: '8-1', name: 'Martin Štefanisko', r1: [10,9,8,4,3], r2: [9,9,7,6,1], r3: [9,9,8,7,4] },
            { id: '8-2', name: 'Lukáš Traxhandl', r1: [7,7,10,8,6], r2: [10,7,7,7,2], r3: [10,9,9,7,7] },
            { id: '8-3', name: 'Petr Fiala', r1: [8,8,9,6,6], r2: [9,8,5,4,0], r3: [9,6,5,5,4] }
          ]
        },
        {
          id: 9,
          name: 'Bezdružice Muži II',
          shooters: [
            { id: '9-1', name: 'Miroslav Honz', r1: [10,10,9,9,7], r2: [8,8,6,5,0], r3: [10,10,9,5,5] },
            { id: '9-2', name: 'Miroslav Honz ml', r1: [10,10,8,8,6], r2: [8,6,6,5,3], r3: [9,7,7,7,6] },
            { id: '9-3', name: 'Jaromír Sulík', r1: [9,8,6,5,5], r2: [9,7,7,6,3], r3: [6,6,5,2,2] }
          ]
        },
        {
          id: 10,
          name: 'Tachov A',
          shooters: [
            { id: '10-1', name: 'Tomáš Abrahám', r1: [9,8,6,6,4], r2: [8,5,4,2,0], r3: [8,7,6,0,0] },
            { id: '10-2', name: 'Štěpán Nagy', r1: [9,8,8,7,4], r2: [9,9,6,4,2], r3: [5,5,4,3,1] },
            { id: '10-3', name: 'Martin Hlohinec', r1: [10,9,7,6,6], r2: [7,7,5,5,4], r3: [8,7,5,3,2] }
          ]
        },
        {
          id: 11,
          name: 'Tachov B',
          shooters: [
            { id: '11-1', name: 'Martin Volka', r1: [9,9,9,9,9], r2: [10,10,9,8,6], r3: [10,8,7,6,6] },
            { id: '11-2', name: 'Vojta Lukeš', r1: [8,7,7,6,5], r2: [8,7,6,3,3], r3: [9,7,6,5,4] },
            { id: '11-3', name: 'Luboš Valenta', r1: [8,8,7,6,4], r2: [9,8,7,6,6], r3: [10,8,8,7,5] }
          ]
        },
        {
          id: 12,
          name: 'Kladruby I',
          shooters: [
            { id: '12-1', name: 'Martin Větrovec', r1: [10,9,9,8,7], r2: [10,6,5,5,2], r3: [9,9,7,6,6] },
            { id: '12-2', name: 'Radek Budín', r1: [10,10,8,7,6], r2: [9,9,7,6,2], r3: [10,8,6,4,2] },
            { id: '12-3', name: 'Filip Sirový', r1: [9,9,9,6,1], r2: [8,2,2,1,0], r3: [0,0,0,0,0] }
          ]
        },
        {
          id: 13,
          name: 'Kladruby II',
          shooters: [
            { id: '13-1', name: 'Bohuslav Polívka', r1: [10,8,8,6,5], r2: [7,4,4,1,1], r3: [6,4,2,0,0] },
            { id: '13-2', name: 'Josef Švarc', r1: [9,9,9,8,8], r2: [10,10,9,6,6], r3: [9,6,4,4,4] },
            { id: '13-3', name: 'David Svoboda', r1: [7,6,3,2,1], r2: [2,2,6,8,0], r3: [8,3,1,0,0] }
          ]
        },
        {
          id: 14,
          name: 'Lom u Tachova',
          shooters: [
            { id: '14-1', name: 'Petr Levý', r1: [9,9,8,7,4], r2: [9,7,6,6,5], r3: [9,9,7,5,5] },
            { id: '14-2', name: 'Jiří Burian', r1: [9,9,9,8,8], r2: [7,7,7,3,2], r3: [10,9,8,5,2] },
            { id: '14-3', name: 'Zdeněk Pražák', r1: [10,10,9,8,7], r2: [8,8,8,7,5], r3: [10,9,8,7,4] }
          ]
        },
        {
          id: 15,
          name: 'Staré Sedliště',
          shooters: [
            { id: '15-1', name: 'Miroslav Krasinský', r1: [9,6,5,4,4], r2: [7,5,5,4,4], r3: [7,6,6,5,4] },
            { id: '15-2', name: 'Jan Krasinský', r1: [10,10,10,9,3], r2: [9,8,8,7,5], r3: [1,4,8,5,6] },
            { id: '15-3', name: 'Václav Černý', r1: [10,9,9,8,6], r2: [10,7,6,4,0], r3: [4,5,6,7,3] }
          ]
        },
        {
          id: 16,
          name: 'Staré Sedliště B',
          shooters: [
            { id: '16-1', name: 'Jiří Vacek', r1: [8,6,6,6,4], r2: [8,8,10,6,3], r3: [3,6,3,3,1] },
            { id: '16-2', name: 'Eliška Říhová', r1: [4,0,0,0,0], r2: [1,1,2,0,0], r3: [6,0,0,0,0] },
            { id: '16-3', name: 'Zuzana Vacková', r1: [5,5,6,4,4], r2: [10,7,7,7,0], r3: [10,9,8,8,1] }
          ]
        },
        {
          id: 17,
          name: 'Halže Bufet',
          shooters: [
            { id: '17-1', name: 'Trávníček Pavel', r1: [9,9,8,8,8], r2: [9,8,8,7,7], r3: [10,10,9,8,8] },
            { id: '17-2', name: 'Zídek Martin', r1: [10,9,8,7,7], r2: [10,7,7,4,3], r3: [9,9,8,4,1] },
            { id: '17-3', name: 'Stankov Jan ml', r1: [9,7,7,6,6], r2: [4,6,5,2,0], r3: [9,4,3,3,1] }
          ]
        },
        {
          id: 18,
          name: 'Halže B',
          shooters: [
            { id: '18-1', name: 'Petr Bolek', r1: [9,9,8,8,8], r2: [9,8,6,5,4], r3: [8,7,6,4,0] },
            { id: '18-2', name: 'Jaroslav Baxa', r1: [10,8,5,4,1], r2: [8,6,4,4,2], r3: [10,9,9,5,4] },
            { id: '18-3', name: 'Miroslav Kundrát', r1: [8,7,6,6,5], r2: [8,7,6,2,0], r3: [5,3,2,2,1] }
          ]
        }
      ];

      // =========================================================================
      // 2. STATE & STORAGE
      // =========================================================================
      function cloneInitial() {
        return JSON.parse(JSON.stringify(INITIAL_TEAMS));
      }

      function clampShot(v) {
        const n = parseInt(String(v ?? 0), 10);
        if (!Number.isFinite(n)) return 0;
        return Math.max(0, Math.min(10, n));
      }

      function sanitizeTeams(raw) {
        if (!Array.isArray(raw) || raw.length === 0) return cloneInitial();
        return raw.map((t, ti) => ({
          id: t.id ?? ti + 1,
          name: String(t.name ?? `Družstvo ${ti + 1}`).trim(),
          shooters: (Array.isArray(t.shooters) ? t.shooters : []).map((s, si) => ({
            id: s.id ?? `${ti + 1}-${si + 1}`,
            name: String(s.name ?? `Střelec ${si + 1}`).trim(),
            r1: [0, 1, 2, 3, 4].map(i => clampShot(s.r1?.[i])),
            r2: [0, 1, 2, 3, 4].map(i => clampShot(s.r2?.[i])),
            r3: [0, 1, 2, 3, 4].map(i => clampShot(s.r3?.[i]))
          }))
        }));
      }

      let teams = loadFromStorage();
      let isModified = false;
      let activeTab = 'teams';
      let selectedTeamId = teams[0]?.id ?? 1;
      let pendingResetConfirm = false;

      function loadFromStorage() {
        try {
          const saved = localStorage.getItem(STORAGE_KEY);
          if (!saved) return cloneInitial();
          const parsed = JSON.parse(saved);
          if (parsed && Array.isArray(parsed.teams)) {
            isModified = Boolean(parsed.isModified);
            return sanitizeTeams(parsed.teams);
          }
          return cloneInitial();
        } catch (err) {
          return cloneInitial();
        }
      }

      function saveToStorage(markModified = true) {
        if (markModified) isModified = true;
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify({ isModified, teams }));
          document.getElementById('footerTime').textContent =
            `Uloženo v prohlížeči: ${new Date().toLocaleTimeString('cs-CZ')}`;
        } catch (err) {
          showBanner('Nepodařilo se uložit data do localStorage.', 'error');
        }
      }

      // =========================================================================
      // 3. CALCULATIONS & STANDARD COMPETITION RANKING
      // =========================================================================
      const sumArr = (arr) => arr.reduce((a, b) => a + clampShot(b), 0);

      function getShooterStats(shooter, teamName, teamId) {
        const s1 = sumArr(shooter.r1);
        const s2 = sumArr(shooter.r2);
        const s3 = sumArr(shooter.r3);
        const total = s1 + s2 + s3;
        return {
          id: shooter.id,
          name: shooter.name,
          teamName,
          teamId,
          r1: shooter.r1,
          r2: shooter.r2,
          r3: shooter.r3,
          s1,
          s2,
          s3,
          total
        };
      }

      function getTeamStats(team) {
        const shooters = team.shooters.map(s => getShooterStats(s, team.name, team.id));
        const s1 = shooters.reduce((acc, s) => acc + s.s1, 0);
        const s2 = shooters.reduce((acc, s) => acc + s.s2, 0);
        const s3 = shooters.reduce((acc, s) => acc + s.s3, 0);
        const total = s1 + s2 + s3;
        return { id: team.id, name: team.name, shooters, s1, s2, s3, total };
      }

      function attachStandardRanks(items, valueSelector) {
        const sorted = [...items].sort((a, b) => valueSelector(b) - valueSelector(a));
        let prevVal = null;
        let currentRank = 0;
        sorted.forEach((item, idx) => {
          const val = valueSelector(item);
          if (val !== prevVal) {
            currentRank = idx + 1;
            prevVal = val;
          }
          item.rank = currentRank;
          item.isTied = sorted.filter(x => valueSelector(x) === val).length > 1;
        });
        return sorted;
      }

      function escapeHtml(str) {
        return String(str ?? '')
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;');
      }

      function rankBadgeHtml(rank, isTied) {
        const suffix = isTied ? 'T' : '';
        if (rank === 1) {
          return `<span class="inline-flex items-center justify-center min-w-[2.25rem] px-2 py-0.5 rounded-lg text-xs font-black bg-amber-400/20 text-amber-300 border border-amber-400/50">🥇 ${rank}${suffix}</span>`;
        }
        if (rank === 2) {
          return `<span class="inline-flex items-center justify-center min-w-[2.25rem] px-2 py-0.5 rounded-lg text-xs font-black bg-slate-300/20 text-slate-200 border border-slate-300/40">🥈 ${rank}${suffix}</span>`;
        }
        if (rank === 3) {
          return `<span class="inline-flex items-center justify-center min-w-[2.25rem] px-2 py-0.5 rounded-lg text-xs font-black bg-orange-500/20 text-orange-300 border border-orange-500/50">🥉 ${rank}${suffix}</span>`;
        }
        return `<span class="inline-flex items-center justify-center min-w-[2rem] px-1.5 py-0.5 rounded-lg text-xs font-bold bg-slate-800/90 text-slate-300">${rank}${isTied ? ' (dělené)' : ''}</span>`;
      }

      // =========================================================================
      // 4. BANNER NOTIFICATIONS
      // =========================================================================
      const banner = document.getElementById('banner');
      const bannerInner = document.getElementById('bannerInner');
      const bannerText = document.getElementById('bannerText');
      const bannerConfirmBtn = document.getElementById('bannerConfirmBtn');
      const bannerCloseBtn = document.getElementById('bannerCloseBtn');

      function showBanner(msg, type = 'info', requireConfirm = false) {
        bannerText.textContent = msg;
        bannerInner.className = 'flex flex-wrap items-center justify-between gap-3 px-4 py-3 rounded-xl border text-sm ';
        if (type === 'error') bannerInner.className += 'bg-rose-500/15 border-rose-500/40 text-rose-200';
        else if (type === 'success') bannerInner.className += 'bg-emerald-500/15 border-emerald-500/40 text-emerald-200';
        else if (type === 'warn') bannerInner.className += 'bg-amber-500/15 border-amber-500/40 text-amber-200';
        else bannerInner.className += 'bg-sky-500/15 border-sky-500/40 text-sky-200';

        pendingResetConfirm = requireConfirm;
        bannerConfirmBtn.classList.toggle('hidden', !requireConfirm);
        banner.classList.remove('hidden');
      }

      bannerCloseBtn.addEventListener('click', () => {
        pendingResetConfirm = false;
        banner.classList.add('hidden');
      });

      bannerConfirmBtn.addEventListener('click', () => {
        if (!pendingResetConfirm) return;
        teams = cloneInitial();
        isModified = false;
        localStorage.removeItem(STORAGE_KEY);
        selectedTeamId = teams[0].id;
        pendingResetConfirm = false;
        banner.classList.add('hidden');
        renderAll();
        showBanner('Obnovena původní data ze sešitu SOUTĚŽ STŘELBY MUŽI.xlsx.', 'success');
      });

      // =========================================================================
      // 5. RENDERING
      // =========================================================================
      function getQuery() {
        return document.getElementById('searchInput').value.trim().toLowerCase();
      }

      function renderKPIs(rankedTeams, rankedShooters) {
        const topTeam = rankedTeams[0];
        const topShooter = rankedShooters[0];
        const avgTeam = rankedTeams.length
          ? rankedTeams.reduce((a, t) => a + t.total, 0) / rankedTeams.length
          : 0;

        document.getElementById('kpiTopTeam').textContent = topTeam ? topTeam.name : '–';
        document.getElementById('kpiTopTeamPts').textContent = topTeam ? `${topTeam.total} b.` : '0 b.';
        document.getElementById('kpiTopShooter').textContent = topShooter ? topShooter.name : '–';
        document.getElementById('kpiTopShooterPts').textContent = topShooter ? `${topShooter.total} b.` : '0 b.';
        document.getElementById('kpiAvgTeam').textContent = avgTeam.toFixed(1);

        const totalShots = teams.reduce((acc, t) => acc + t.shooters.length * 15, 0);
        document.getElementById('kpiShotsCount').textContent = totalShots;
        document.getElementById('kpiEditedBadge').textContent = isModified
          ? 'Upraveno (uloženo v localStorage)'
          : 'Původní data z Excelu';
      }

      function renderTeamsTable(rankedTeams) {
        const q = getQuery();
        const filtered = rankedTeams.filter(t => {
          if (!q) return true;
          return t.name.toLowerCase().includes(q) ||
            t.shooters.some(s => s.name.toLowerCase().includes(q));
        });

        const tbody = document.getElementById('teamsBody');
        if (!filtered.length) {
          tbody.innerHTML = `<tr><td colspan="6" class="py-8 text-center text-slate-400">Žádné družstvo neodpovídá hledání.</td></tr>`;
          return;
        }

        tbody.innerHTML = filtered.map(t => {
          const rowHighlight = t.rank === 1
            ? 'bg-amber-400/[0.06]'
            : t.rank === 2
              ? 'bg-slate-300/[0.04]'
              : t.rank === 3
                ? 'bg-orange-500/[0.05]'
                : '';

          return `
            <tr data-team-id="${t.id}" class="team-row cursor-pointer hover:bg-sky-500/10 transition ${rowHighlight}">
              <td class="py-3 px-4">${rankBadgeHtml(t.rank, t.isTied)}</td>
              <td class="py-3 px-4 font-extrabold text-white">${escapeHtml(t.name)}</td>
              <td class="py-3 px-3 text-center text-slate-300">${t.s1}</td>
              <td class="py-3 px-3 text-center text-slate-300">${t.s2}</td>
              <td class="py-3 px-3 text-center text-slate-300">${t.s3}</td>
              <td class="py-3 px-4 text-right font-black text-sky-400 text-base">${t.total}</td>
            </tr>
          `;
        }).join('');

        tbody.querySelectorAll('.team-row').forEach(tr => {
          tr.addEventListener('click', () => {
            selectedTeamId = Number(tr.dataset.teamId);
            switchTab('detail');
          });
        });
      }

      function renderShootersTable(rankedShooters) {
        const q = getQuery();
        const filtered = rankedShooters.filter(s => {
          if (!q) return true;
          return s.name.toLowerCase().includes(q) || s.teamName.toLowerCase().includes(q);
        });

        const tbody = document.getElementById('shootersBody');
        if (!filtered.length) {
          tbody.innerHTML = `<tr><td colspan="7" class="py-8 text-center text-slate-400">Žádný střelec neodpovídá hledání.</td></tr>`;
          return;
        }

        tbody.innerHTML = filtered.map(s => `
          <tr class="hover:bg-slate-800/50 transition">
            <td class="py-3 px-4">${rankBadgeHtml(s.rank, s.isTied)}</td>
            <td class="py-3 px-4 font-bold text-white">${escapeHtml(s.name)}</td>
            <td class="py-3 px-4">
              <button type="button" data-team-id="${s.teamId}" class="jump-team-btn text-sky-300 hover:text-sky-200 hover:underline font-medium">
                ${escapeHtml(s.teamName)}
              </button>
            </td>
            <td class="py-3 px-3 text-center text-slate-300">${s.s1}</td>
            <td class="py-3 px-3 text-center text-slate-300">${s.s2}</td>
            <td class="py-3 px-3 text-center text-slate-300">${s.s3}</td>
            <td class="py-3 px-4 text-right font-black text-emerald-400 text-base">${s.total}</td>
          </tr>
        `).join('');

        tbody.querySelectorAll('.jump-team-btn').forEach(btn => {
          btn.addEventListener('click', () => {
            selectedTeamId = Number(btn.dataset.teamId);
            switchTab('detail');
          });
        });
      }

      function populateTeamSelects() {
        const options = teams.map(t => `<option value="${t.id}">${escapeHtml(t.name)}</option>`).join('');
        const editSelect = document.getElementById('editTeamSelect');
        const detailSelect = document.getElementById('detailTeamSelect');
        editSelect.innerHTML = options;
        detailSelect.innerHTML = options;
        editSelect.value = String(selectedTeamId);
        detailSelect.value = String(selectedTeamId);
      }

      function renderEditor() {
        const team = teams.find(t => t.id === selectedTeamId) || teams[0];
        if (!team) return;
        const stats = getTeamStats(team);
        const container = document.getElementById('editorContainer');

        container.innerHTML = stats.shooters.map((sh, sIdx) => {
          const roundsHtml = ['r1', 'r2', 'r3'].map((rk, rIdx) => {
            const sumVal = rk === 'r1' ? sh.s1 : rk === 'r2' ? sh.s2 : sh.s3;
            const inputsHtml = [0, 1, 2, 3, 4].map(shotIdx => {
              const val = sh[rk][shotIdx];
              const isTen = val === 10;
              return `
                <input
                  type="number"
                  min="0"
                  max="10"
                  inputmode="numeric"
                  value="${val}"
                  data-team-id="${team.id}"
                  data-shooter-idx="${sIdx}"
                  data-round="${rk}"
                  data-shot-idx="${shotIdx}"
                  aria-label="${escapeHtml(sh.name)}, kolo ${rIdx + 1}, rána ${shotIdx + 1}"
                  class="shot-input w-12 sm:w-14 h-10 text-center rounded-xl font-extrabold tabular-nums border focus:outline-none focus:ring-2 focus:ring-sky-400 transition ${
                    isTen
                      ? 'bg-amber-400/15 border-amber-400/50 text-amber-300'
                      : 'bg-range-bg border-range-border text-white'
                  }"
                />
              `;
            }).join('');

            return `
              <div class="rounded-xl bg-range-bg/70 border border-range-border p-3 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                <div class="text-xs font-bold uppercase tracking-wider text-slate-400 w-24 shrink-0">
                  ${rIdx + 1}. kolo (5 ran)
                </div>
                <div class="flex flex-wrap items-center gap-1.5 sm:gap-2">
                  ${inputsHtml}
                </div>
                <div class="text-right font-extrabold text-sm text-sky-300 tabular-nums w-20 shrink-0">
                  ${sumVal} / 50
                </div>
              </div>
            `;
          }).join('');

          return `
            <div class="rounded-2xl bg-range-card/70 border border-range-border p-4 space-y-3">
              <div class="flex flex-wrap items-center justify-between gap-2">
                <h3 class="text-base font-extrabold text-white">${escapeHtml(sh.name)}</h3>
                <div class="flex items-center gap-2 text-xs font-bold tabular-nums">
                  <span class="px-2.5 py-1 rounded-lg bg-range-bg text-slate-300">Kola: ${sh.s1} + ${sh.s2} + ${sh.s3}</span>
                  <span class="px-3 py-1 rounded-lg bg-emerald-500/20 text-emerald-300 border border-emerald-500/35 text-sm">
                    Celkem: ${sh.total} / 150
                  </span>
                </div>
              </div>
              <div class="space-y-2">${roundsHtml}</div>
            </div>
          `;
        }).join('') + `
          <div class="rounded-2xl bg-sky-500/10 border border-sky-500/30 p-4 flex flex-wrap items-center justify-between gap-3">
            <span class="text-sm font-extrabold text-white">Součet družstva ${escapeHtml(team.name)}</span>
            <span class="text-lg font-black text-sky-300 tabular-nums">
              ${stats.s1} + ${stats.s2} + ${stats.s3} = ${stats.total} / 450 b.
            </span>
          </div>
        `;

        // Attach input & keyboard navigation events
        const inputs = Array.from(container.querySelectorAll('.shot-input'));
        inputs.forEach((inp, idx) => {
          inp.addEventListener('focus', () => inp.select());

          inp.addEventListener('input', () => {
            const tId = Number(inp.dataset.teamId);
            const sIdx = Number(inp.dataset.shooterIdx);
            const rk = inp.dataset.round;
            const shotIdx = Number(inp.dataset.shotIdx);
            const val = clampShot(inp.value);

            const targetTeam = teams.find(t => t.id === tId);
            if (!targetTeam || !targetTeam.shooters[sIdx]) return;
            targetTeam.shooters[sIdx][rk][shotIdx] = val;

            saveToStorage(true);
            updateTopAndTablesOnly();
            renderEditor();

            // Restore focus to same cell
            const nextInp = document.querySelector(
              `.shot-input[data-team-id="${tId}"][data-shooter-idx="${sIdx}"][data-round="${rk}"][data-shot-idx="${shotIdx}"]`
            );
            if (nextInp) {
              nextInp.focus();
              nextInp.select();
            }
          });

          inp.addEventListener('keydown', (e) => {
            let targetIdx = -1;
            if (e.key === 'Enter' || e.key === 'ArrowRight') {
              targetIdx = idx + 1;
            } else if (e.key === 'ArrowLeft') {
              targetIdx = idx - 1;
            } else if (e.key === 'ArrowDown') {
              targetIdx = idx + 5;
            } else if (e.key === 'ArrowUp') {
              targetIdx = idx - 5;
            }
            if (targetIdx >= 0 && targetIdx < inputs.length) {
              e.preventDefault();
              inputs[targetIdx].focus();
              inputs[targetIdx].select();
            }
          });
        });
      }

      function renderDetail(rankedTeams) {
        const teamStats = rankedTeams.find(t => t.id === selectedTeamId) || rankedTeams[0];
        if (!teamStats) return;

        document.getElementById('detailTeamTitle').textContent = `${teamStats.rank}. ${teamStats.name}`;
        document.getElementById('detailTeamSubtitle').textContent =
          `Celkem ${teamStats.total} / 450 bodů • 1. kolo: ${teamStats.s1} • 2. kolo: ${teamStats.s2} • 3. kolo: ${teamStats.s3}`;

        const grid = document.getElementById('detailShootersGrid');
        grid.innerHTML = teamStats.shooters.map(sh => {
          const rounds = [
            { label: '1. kolo', arr: sh.r1, sum: sh.s1 },
            { label: '2. kolo', arr: sh.r2, sum: sh.s2 },
            { label: '3. kolo', arr: sh.r3, sum: sh.s3 }
          ];
          return `
            <div class="rounded-2xl bg-range-card border border-range-border p-4 space-y-3">
              <div class="flex items-center justify-between gap-2 border-b border-range-border pb-2.5">
                <h3 class="font-extrabold text-white text-base">${escapeHtml(sh.name)}</h3>
                <span class="px-2.5 py-1 rounded-lg text-xs font-black bg-sky-500/15 text-sky-300 border border-sky-500/30 tabular-nums">
                  ${sh.total} / 150
                </span>
              </div>
              <div class="space-y-2.5">
                ${rounds.map(r => `
                  <div class="rounded-xl bg-range-bg/80 border border-range-border/80 p-3">
                    <div class="flex items-center justify-between text-xs mb-2">
                      <span class="font-bold text-slate-400 uppercase">${r.label}</span>
                      <span class="font-extrabold text-emerald-400 tabular-nums">${r.sum} b.</span>
                    </div>
                    <div class="grid grid-cols-5 gap-1.5 text-center tabular-nums">
                      ${r.arr.map(v => `
                        <div class="py-1.5 rounded-lg text-xs font-extrabold ${
                          v === 10
                            ? 'bg-amber-400/20 text-amber-300 border border-amber-400/40'
                            : 'bg-range-panel text-slate-200 border border-range-border'
                        }">${v}</div>
                      `).join('')}
                    </div>
                  </div>
                `).join('')}
              </div>
            </div>
          `;
        }).join('');
      }

      function computeAllRanked() {
        const teamStats = teams.map(getTeamStats);
        const rankedTeams = attachStandardRanks(teamStats, t => t.total);

        const allShooters = [];
        teamStats.forEach(t => {
          t.shooters.forEach(s => allShooters.push(s));
        });
        const rankedShooters = attachStandardRanks(allShooters, s => s.total);
        return { rankedTeams, rankedShooters };
      }

      function updateTopAndTablesOnly() {
        const { rankedTeams, rankedShooters } = computeAllRanked();
        renderKPIs(rankedTeams, rankedShooters);
        renderTeamsTable(rankedTeams);
        renderShootersTable(rankedShooters);
        renderDetail(rankedTeams);
      }

      function renderAll() {
        populateTeamSelects();
        const { rankedTeams, rankedShooters } = computeAllRanked();
        renderKPIs(rankedTeams, rankedShooters);
        renderTeamsTable(rankedTeams);
        renderShootersTable(rankedShooters);
        renderEditor();
        renderDetail(rankedTeams);
      }

      function switchTab(tabName) {
        activeTab = tabName;
        document.querySelectorAll('.tab-btn').forEach(btn => {
          const isActive = btn.dataset.tab === tabName;
          btn.className = isActive
            ? 'tab-btn px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-sky-500 text-slate-950 transition'
            : 'tab-btn px-4 py-2 rounded-xl text-xs sm:text-sm font-bold text-slate-300 hover:bg-slate-800 transition';
        });
        document.querySelectorAll('.tab-panel').forEach(panel => {
          panel.classList.toggle('hidden', panel.id !== `tab-${tabName}`);
        });
        populateTeamSelects();
        renderEditor();
        const { rankedTeams } = computeAllRanked();
        renderDetail(rankedTeams);
      }

      // =========================================================================
      // 6. EXPORT & IMPORT (XLSX / CSV / JSON)
      // =========================================================================
      function buildExportRows() {
        const { rankedTeams, rankedShooters } = computeAllRanked();
        const shooterRankMap = new Map(rankedShooters.map(s => [s.id, s.rank]));
        const rows = [];

        rankedTeams.forEach(t => {
          t.shooters.forEach(s => {
            rows.push({
              Poradi_druzstva: t.rank,
              Druzstvo: t.name,
              Soucet_druzstva: t.total,
              Poradi_jednotlivce: shooterRankMap.get(s.id) ?? '',
              Strelec: s.name,
              R1_1: s.r1[0], R1_2: s.r1[1], R1_3: s.r1[2], R1_4: s.r1[3], R1_5: s.r1[4], Soucet_1_kolo: s.s1,
              R2_1: s.r2[0], R2_2: s.r2[1], R2_3: s.r2[2], R2_4: s.r2[3], R2_5: s.r2[4], Soucet_2_kolo: s.s2,
              R3_1: s.r3[0], R3_2: s.r3[1], R3_3: s.r3[2], R3_4: s.r3[3], R3_5: s.r3[4], Soucet_3_kolo: s.s3,
              Celkem_strelec: s.total
            });
          });
        });
        return { rows, rankedTeams, rankedShooters };
      }

      function downloadCsvFallback(rows) {
        if (!rows.length) return;
        const headers = Object.keys(rows[0]);
        const escapeCsv = (v) => `"${String(v ?? '').replace(/"/g, '""')}"`;
        const csv = [
          headers.map(escapeCsv).join(';'),
          ...rows.map(r => headers.map(h => escapeCsv(r[h])).join(';'))
        ].join('\r\n');
        const blob = new Blob(['\uFEFF' + csv], { type: 'text/csv;charset=utf-8;' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'soutez_strelby_muzi_vysledky.csv';
        a.click();
        URL.revokeObjectURL(url);
      }

      function exportXlsxOrCsv() {
        const { rows, rankedTeams, rankedShooters } = buildExportRows();
        if (typeof XLSX !== 'undefined') {
          try {
            const wb = XLSX.utils.book_new();
            const wsAll = XLSX.utils.json_to_sheet(rows);
            XLSX.utils.book_append_sheet(wb, wsAll, 'Vysledky_3x5');

            const wsTeams = XLSX.utils.json_to_sheet(rankedTeams.map(t => ({
              Poradi: t.rank,
              Druzstvo: t.name,
              Kolo_1: t.s1,
              Kolo_2: t.s2,
              Kolo_3: t.s3,
              Celkem: t.total
            })));
            XLSX.utils.book_append_sheet(wb, wsTeams, 'Poradi_druzstva');

            const wsShooters = XLSX.utils.json_to_sheet(rankedShooters.map(s => ({
              Poradi: s.rank,
              Strelec: s.name,
              Druzstvo: s.teamName,
              Kolo_1: s.s1,
              Kolo_2: s.s2,
              Kolo_3: s.s3,
              Celkem: s.total
            })));
            XLSX.utils.book_append_sheet(wb, wsShooters, 'Poradi_jednotlivci');

            XLSX.writeFile(wb, 'soutez_strelby_muzi_vysledky.xlsx');
            showBanner('Exportován soubor soutez_strelby_muzi_vysledky.xlsx (3 listy).', 'success');
            return;
          } catch (err) {
            // Fallback to CSV below
          }
        }
        downloadCsvFallback(rows);
        showBanner('SheetJS CDN nebylo dostupné – exportováno jako CSV.', 'warn');
      }

      function exportJson() {
        const payload = JSON.stringify({ exportedAt: new Date().toISOString(), teams }, null, 2);
        const blob = new Blob([payload], { type: 'application/json;charset=utf-8;' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'soutez_strelby_muzi.json';
        a.click();
        URL.revokeObjectURL(url);
        showBanner('Exportován JSON soubor soutez_strelby_muzi.json.', 'success');
      }

      function importJsonFile(file) {
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (e) => {
          try {
            const parsed = JSON.parse(String(e.target.result));
            const rawTeams = Array.isArray(parsed) ? parsed : parsed.teams;
            if (!Array.isArray(rawTeams) || !rawTeams.length) {
              throw new Error('JSON neobsahuje platný seznam družstev.');
            }
            teams = sanitizeTeams(rawTeams);
            selectedTeamId = teams[0].id;
            saveToStorage(true);
            renderAll();
            showBanner(`Importováno ${teams.length} družstev ze souboru "${file.name}".`, 'success');
          } catch (err) {
            showBanner(`Chyba při importu JSON: ${err.message}`, 'error');
          }
        };
        reader.readAsText(file, 'utf-8');
      }

      // =========================================================================
      // 7. EVENT LISTENERS
      // =========================================================================
      document.querySelectorAll('.tab-btn').forEach(btn => {
        btn.addEventListener('click', () => switchTab(btn.dataset.tab));
      });

      document.getElementById('searchInput').addEventListener('input', updateTopAndTablesOnly);

      document.getElementById('editTeamSelect').addEventListener('change', (e) => {
        selectedTeamId = Number(e.target.value);
        document.getElementById('detailTeamSelect').value = String(selectedTeamId);
        renderEditor();
        updateTopAndTablesOnly();
      });

      document.getElementById('detailTeamSelect').addEventListener('change', (e) => {
        selectedTeamId = Number(e.target.value);
        document.getElementById('editTeamSelect').value = String(selectedTeamId);
        updateTopAndTablesOnly();
      });

      document.getElementById('jumpToEditBtn').addEventListener('click', () => switchTab('edit'));

      document.getElementById('exportXlsxBtn').addEventListener('click', exportXlsxOrCsv);
      document.getElementById('exportJsonBtn').addEventListener('click', exportJson);

      document.getElementById('importJsonInput').addEventListener('change', (e) => {
        if (e.target.files?.[0]) {
          importJsonFile(e.target.files[0]);
          e.target.value = '';
        }
      });

      document.getElementById('resetDataBtn').addEventListener('click', () => {
        showBanner('Opravdu chcete obnovit původní data z Excelu a smazat místní úpravy?', 'warn', true);
      });

      document.getElementById('tvModeBtn').addEventListener('click', async () => {
        const enableTv = !document.body.classList.contains('tv-mode');
        document.body.classList.toggle('tv-mode', enableTv);
        document.getElementById('tvModeLabel').textContent = enableTv ? 'Ukončit TV' : 'TV režim';
        try {
          if (enableTv && !document.fullscreenElement) {
            await document.documentElement.requestFullscreen();
          } else if (!enableTv && document.fullscreenElement) {
            await document.exitFullscreen();
          }
        } catch (_) {
          // Fullscreen can be blocked in embedded previews
        }
      });

      // Initial render
      renderAll();
    })();
  </script>
</body>
</html>
