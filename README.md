<!doctype html>
<html lang="cs">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>SOUTĚŽ STŘELBY MUŽI</title>
  <style>
    :root {
      --bg: #0f172a;
      --panel: #1e293b;
      --panel-2: #0b1220;
      --text: #f8fafc;
      --muted: #94a3b8;
      --line: #334155;
      --accent: #38bdf8;
      --gold: #facc15;
      --silver: #cbd5e1;
      --bronze: #fb923c;
      --ok: #22c55e;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
    }
    header {
      position: sticky;
      top: 0;
      z-index: 10;
      background: rgba(15, 23, 42, 0.94);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--line);
      padding: 12px 16px;
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      justify-content: space-between;
    }
    .title-wrap h1 { margin: 0; font-size: 1.15rem; }
    .meta { font-size: 0.82rem; color: var(--muted); }
    .controls { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
    button, input, select {
      background: var(--panel);
      color: var(--text);
      border: 1px solid var(--line);
      border-radius: 8px;
      padding: 8px 12px;
      font-size: 0.9rem;
    }
    button { cursor: pointer; font-weight: 600; }
    button.active { background: var(--accent); color: #082f49; border-color: var(--accent); }
    main { max-width: 1280px; margin: 0 auto; padding: 16px; }
    .card {
      background: var(--panel);
      border: 1px solid var(--line);
      border-radius: 12px;
      overflow: hidden;
      margin-bottom: 16px;
    }
    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; font-size: 0.92rem; }
    th, td { padding: 9px 10px; border-bottom: 1px solid var(--line); text-align: left; white-space: nowrap; }
    th { background: var(--panel-2); color: var(--muted); font-size: 0.8rem; text-transform: uppercase; }
    tr.clickable:hover { background: rgba(56, 189, 248, 0.08); cursor: pointer; }
    .num { text-align: right; font-variant-numeric: tabular-nums; }
    .rank-1 { color: var(--gold); font-weight: 700; }
    .rank-2 { color: var(--silver); font-weight: 700; }
    .rank-3 { color: var(--bronze); font-weight: 700; }
    .hidden { display: none !important; }
    .admin-bar {
      background: rgba(56, 189, 248, 0.12);
      border: 1px solid var(--accent);
      border-radius: 12px;
      padding: 12px 14px;
      margin-bottom: 16px;
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      justify-content: space-between;
    }
    .shot-input {
      width: 44px;
      padding: 5px 4px;
      text-align: center;
      font-variant-numeric: tabular-nums;
    }
    .detail-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 12px; padding: 14px; }
    .shooter-box { background: var(--panel-2); border: 1px solid var(--line); border-radius: 10px; padding: 12px; }
    .round-row { display: flex; justify-content: space-between; font-size: 0.86rem; padding: 4px 0; border-bottom: 1px dashed #1e293b; }
    .pill { display: inline-block; padding: 2px 8px; border-radius: 999px; font-size: 0.78rem; background: var(--panel-2); color: var(--accent); }
    body.tv-mode th, body.tv-mode td { font-size: 1.25rem; padding: 14px 12px; }
    body.tv-mode .title-wrap h1 { font-size: 1.6rem; }
  </style>
</head>
<body>
  <header>
    <div class="title-wrap">
      <h1 id="pageTitle">SOUTĚŽ STŘELBY MUŽI</h1>
      <div class="meta">
        <span id="updatedLabel">Načítám…</span> ·
        <span id="modeBadge" class="pill">Pouze prohlížení</span>
      </div>
    </div>
    <div class="controls">
      <button id="tabTeams" class="active">Družstva</button>
      <button id="tabShooters">Jednotlivci</button>
      <button id="tabEdit" class="hidden">Úprava ran (PC)</button>
      <input id="searchInput" type="search" placeholder="Hledat družstvo / střelce…" />
      <button id="tvBtn">TV režim</button>
      <button id="refreshBtn">Obnovit</button>
    </div>
  </header>

  <main>
    <div id="adminBar" class="admin-bar hidden">
      <div>
        <strong>Řídicí režim (PC):</strong> Upravte rány 0–10 a stáhněte <code>soutez.json</code> pro nahrání na GitHub.
      </div>
      <div class="controls">
        <button id="exportJsonBtn">Stáhnout soutez.json</button>
        <button id="lockAdminBtn">Zamknout</button>
      </div>
    </div>

    <section id="viewTeams" class="card">
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>#</th>
              <th>Družstvo</th>
              <th class="num">1. kolo</th>
              <th class="num">2. kolo</th>
              <th class="num">3. kolo</th>
              <th class="num">Celkem</th>
            </tr>
          </thead>
          <tbody id="teamsBody"></tbody>
        </table>
      </div>
    </section>

    <section id="viewTeamDetail" class="card hidden">
      <div style="padding:12px 14px; border-bottom:1px solid var(--line); display:flex; justify-content:space-between; align-items:center;">
        <strong id="detailTitle">Detail družstva</strong>
        <button id="closeDetailBtn">Zpět na družstva</button>
      </div>
      <div id="detailGrid" class="detail-grid"></div>
    </section>

    <section id="viewShooters" class="card hidden">
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>#</th>
              <th>Jméno</th>
              <th>Družstvo</th>
              <th class="num">1. kolo</th>
              <th class="num">2. kolo</th>
              <th class="num">3. kolo</th>
              <th class="num">Celkem</th>
            </tr>
          </thead>
          <tbody id="shootersBody"></tbody>
        </table>
      </div>
    </section>

    <section id="viewEdit" class="card hidden">
      <div style="padding:12px 14px; border-bottom:1px solid var(--line); display:flex; gap:10px; align-items:center; flex-wrap:wrap;">
        <label for="editTeamSelect">Družstvo:</label>
        <select id="editTeamSelect"></select>
      </div>
      <div id="editContainer" class="detail-grid"></div>
    </section>
  </main>

  <script>
    const DATA_URL = './data/soutez.json';
    const POLL_MS = 25000;
    const ADMIN_PIN = '2026'; // Změň si PIN před nasazením

    let state = { title: 'SOUTĚŽ STŘELBY MUŽI', updatedAt: '', teams: [] };
    let isAdmin = false;
    let activeTab = 'teams';

    const sum = (arr) => arr.reduce((a, b) => a + Number(b || 0), 0);

    function computeStandings(data) {
      const teams = (data.teams || []).map((t) => {
        const shooters = (t.shooters || []).map((s) => {
          const rounds = s.rounds || [[],[],[]];
          const r1 = sum(rounds[0]);
          const r2 = sum(rounds[1]);
          const r3 = sum(rounds[2]);
          return { ...s, rounds, r1, r2, r3, total: r1 + r2 + r3 };
        });
        const r1 = sum(shooters.map((s) => s.r1));
        const r2 = sum(shooters.map((s) => s.r2));
        const r3 = sum(shooters.map((s) => s.r3));
        return { ...t, shooters, r1, r2, r3, total: r1 + r2 + r3 };
      });

      teams.sort((a, b) => b.total - a.total || a.name.localeCompare(b.name, 'cs'));
      let prevScore = null, rank = 0;
      teams.forEach((t, idx) => {
        if (t.total !== prevScore) { rank = idx + 1; prevScore = t.total; }
        t.rank = rank;
      });

      const shooters = [];
      teams.forEach((t) => t.shooters.forEach((s) => shooters.push({ ...s, teamName: t.name })));
      shooters.sort((a, b) => b.total - a.total || a.name.localeCompare(b.name, 'cs'));
      prevScore = null; rank = 0;
      shooters.forEach((s, idx) => {
        if (s.total !== prevScore) { rank = idx + 1; prevScore = s.total; }
        s.rank = rank;
      });

      return { teams, shooters };
    }

    function rankClass(r) {
      return r === 1 ? 'rank-1' : r === 2 ? 'rank-2' : r === 3 ? 'rank-3' : '';
    }

    function render() {
      const q = document.getElementById('searchInput').value.trim().toLowerCase();
      const { teams, shooters } = computeStandings(state);

      document.getElementById('pageTitle').textContent = state.title || 'SOUTĚŽ STŘELBY MUŽI';
      document.getElementById('updatedLabel').textContent = state.updatedAt
        ? `Aktualizováno: ${new Date(state.updatedAt).toLocaleString('cs-CZ')}`
        : 'Bez časového údaje';

      const filteredTeams = teams.filter((t) =>
        !q || t.name.toLowerCase().includes(q) || t.shooters.some((s) => s.name.toLowerCase().includes(q))
      );
      document.getElementById('teamsBody').innerHTML = filteredTeams.map((t) => `
        <tr class="clickable" data-team-id="${t.id}">
          <td class="${rankClass(t.rank)}">${t.rank}.</td>
          <td><strong>${t.name}</strong></td>
          <td class="num">${t.r1}</td>
          <td class="num">${t.r2}</td>
          <td class="num">${t.r3}</td>
          <td class="num"><strong>${t.total}</strong></td>
        </tr>
      `).join('');

      const filteredShooters = shooters.filter((s) =>
        !q || s.name.toLowerCase().includes(q) || s.teamName.toLowerCase().includes(q)
      );
      document.getElementById('shootersBody').innerHTML = filteredShooters.map((s) => `
        <tr>
          <td class="${rankClass(s.rank)}">${s.rank}.</td>
          <td>${s.name}</td>
          <td>${s.teamName}</td>
          <td class="num">${s.r1}</td>
          <td class="num">${s.r2}</td>
          <td class="num">${s.r3}</td>
          <td class="num"><strong>${s.total}</strong></td>
        </tr>
      `).join('');

      document.querySelectorAll('#teamsBody tr').forEach((tr) => {
        tr.addEventListener('click', () => openTeamDetail(Number(tr.dataset.teamId), teams));
      });

      if (isAdmin) renderEditor(teams);
    }

    function openTeamDetail(teamId, teams) {
      const team = teams.find((t) => t.id === teamId);
      if (!team) return;
      document.getElementById('detailTitle').textContent = `${team.rank}. ${team.name} — ${team.total} b.`;
      document.getElementById('detailGrid').innerHTML = team.shooters.map((s) => `
        <div class="shooter-box">
          <strong>${s.name}</strong> <span class="pill">${s.total} b.</span>
          ${s.rounds.map((shots, idx) => `
            <div class="round-row">
              <span>${idx + 1}. kolo: ${shots.join(' · ')}</span>
              <strong>${sum(shots)}</strong>
            </div>
          `).join('')}
        </div>
      `).join('');
      setTab('detail');
    }

    function renderEditor(teams) {
      const sel = document.getElementById('editTeamSelect');
      const currentId = Number(sel.value) || teams[0]?.id;
      sel.innerHTML = teams.map((t) => `<option value="${t.id}" ${t.id === currentId ? 'selected' : ''}>${t.name}</option>`).join('');
      const team = state.teams.find((t) => t.id === currentId) || state.teams[0];
      if (!team) return;

      document.getElementById('editContainer').innerHTML = team.shooters.map((s, sIdx) => `
        <div class="shooter-box">
          <strong>${s.name}</strong>
          ${[0, 1, 2].map((rIdx) => `
            <div style="margin-top:8px;">
              <div class="meta">${rIdx + 1}. kolo (součet: ${sum(s.rounds[rIdx])})</div>
              <div style="display:flex; gap:4px; margin-top:4px; flex-wrap:wrap;">
                ${[0, 1, 2, 3, 4].map((kIdx) => `
                  <input class="shot-input" type="number" min="0" max="10"
                    value="${s.rounds[rIdx][kIdx] ?? 0}"
                    data-team="${team.id}" data-shooter="${sIdx}" data-round="${rIdx}" data-shot="${kIdx}" />
                `).join('')}
              </div>
            </div>
          `).join('')}
        </div>
      `).join('');

      document.querySelectorAll('.shot-input').forEach((inp) => {
        inp.addEventListener('change', (e) => {
          const val = Math.max(0, Math.min(10, Number(e.target.value) || 0));
          e.target.value = val;
          const t = state.teams.find((x) => x.id === Number(e.target.dataset.team));
          t.shooters[Number(e.target.dataset.shooter)].rounds[Number(e.target.dataset.round)][Number(e.target.dataset.shot)] = val;
          state.updatedAt = new Date().toISOString();
          render();
        });
      });
    }

    function setTab(tab) {
      activeTab = tab;
      document.getElementById('viewTeams').classList.toggle('hidden', tab !== 'teams');
      document.getElementById('viewTeamDetail').classList.toggle('hidden', tab !== 'detail');
      document.getElementById('viewShooters').classList.toggle('hidden', tab !== 'shooters');
      document.getElementById('viewEdit').classList.toggle('hidden', tab !== 'edit');
      document.getElementById('tabTeams').classList.toggle('active', tab === 'teams');
      document.getElementById('tabShooters').classList.toggle('active', tab === 'shooters');
      document.getElementById('tabEdit').classList.toggle('active', tab === 'edit');
    }

    async function loadRemote() {
      try {
        const res = await fetch(`${DATA_URL}?v=${Date.now()}`, { cache: 'no-store' });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        state = await res.json();
        render();
      } catch (err) {
        document.getElementById('updatedLabel').textContent = `Chyba načtení dat (${err.message})`;
      }
    }

    function initAdmin() {
      const params = new URLSearchParams(window.location.search);
      if (params.get('admin') !== '1') return;
      if (sessionStorage.getItem('strelby_admin_ok') !== '1') {
        const pin = prompt('Zadejte PIN pro ovládání z PC:');
        if (pin !== ADMIN_PIN) return;
        sessionStorage.setItem('strelby_admin_ok', '1');
      }
      isAdmin = true;
      document.getElementById('modeBadge').textContent = 'Řídicí PC';
      document.getElementById('tabEdit').classList.remove('hidden');
      document.getElementById('adminBar').classList.remove('hidden');
    }

    document.getElementById('tabTeams').addEventListener('click', () => setTab('teams'));
    document.getElementById('tabShooters').addEventListener('click', () => setTab('shooters'));
    document.getElementById('tabEdit').addEventListener('click', () => setTab('edit'));
    document.getElementById('closeDetailBtn').addEventListener('click', () => setTab('teams'));
    document.getElementById('searchInput').addEventListener('input', render);
    document.getElementById('refreshBtn').addEventListener('click', loadRemote);
    document.getElementById('tvBtn').addEventListener('click', () => document.body.classList.toggle('tv-mode'));
    document.getElementById('editTeamSelect').addEventListener('change', render);
    document.getElementById('lockAdminBtn').addEventListener('click', () => {
      sessionStorage.removeItem('strelby_admin_ok');
      location.href = location.pathname;
    });
    document.getElementById('exportJsonBtn').addEventListener('click', () => {
      state.updatedAt = new Date().toISOString();
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json;charset=utf-8' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'soutez.json';
      a.click();
    });

    initAdmin();
    loadRemote();
    setInterval(loadRemote, POLL_MS);
  </script>
</body>
</html>
