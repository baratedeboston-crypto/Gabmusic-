```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>GabMusic — Streaming & Téléchargement 241</title>
  <style>
    :root {
      --bg: #090d10;
      --surface: #111820;
      --surface-2: #17202b;
      --border: rgba(255, 255, 255, 0.09);
      --text: #f3f6f9;
      --muted: #9aa7b6;
      --green: #009e49;
      --green-dark: #007a38;
      --yellow: #fcd116;
      --blue: #3a75c4;
      --danger: #ef4444;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      background: var(--bg);
      color: var(--text);
      font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      line-height: 1.45;
      min-height: 100vh;
      overflow-x: hidden;
      padding-bottom: 84px;
    }

    button, input, select, textarea {
      font-family: inherit;
      color: inherit;
    }

    button {
      cursor: pointer;
      border: none;
      background: none;
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
      padding: 0 12px;
    }

    /* Barre supérieure compacte */
    .topbar {
      position: sticky;
      top: 0;
      z-index: 30;
      background: rgba(9, 13, 16, 0.94);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
    }

    .topbar-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding: 8px 0;
      flex-wrap: wrap;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 8px;
      font-weight: 800;
      font-size: 16px;
      letter-spacing: -0.02em;
    }

    .brand-badge {
      font-size: 10px;
      font-weight: 800;
      padding: 2px 6px;
      border-radius: 999px;
      background: rgba(0, 158, 73, 0.18);
      color: #4ade80;
      border: 1px solid rgba(0, 158, 73, 0.35);
    }

    .topbar-actions {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
    }

    .pill-btn {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      padding: 5px 9px;
      border-radius: 9px;
      font-size: 11px;
      font-weight: 700;
      border: 1px solid var(--border);
      background: var(--surface);
      transition: transform 0.12s ease, background 0.15s ease;
    }

    .pill-btn:active {
      transform: scale(0.97);
    }

    .pill-phone {
      border-color: rgba(58, 117, 196, 0.45);
      background: rgba(58, 117, 196, 0.14);
      color: #93c5fd;
    }

    .pill-wallet {
      border-color: rgba(252, 209, 22, 0.4);
      background: rgba(252, 209, 22, 0.12);
      color: var(--yellow);
    }

    .pill-artist {
      border-color: rgba(0, 158, 73, 0.45);
      background: rgba(0, 158, 73, 0.18);
      color: #6ee7b7;
    }

    /* Onglets compacts */
    .tabs {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 4px;
      padding-bottom: 8px;
    }

    .tab-btn {
      padding: 7px 6px;
      border-radius: 9px;
      font-size: 12px;
      font-weight: 700;
      color: var(--muted);
      background: var(--surface);
      border: 1px solid transparent;
      text-align: center;
      transition: all 0.15s ease;
    }

    .tab-btn.active {
      background: var(--green);
      color: #fff;
      border-color: rgba(255, 255, 255, 0.12);
    }

    /* Bandeau d'accueil discret */
    .welcome-strip {
      margin-top: 10px;
      padding: 9px 12px;
      border-radius: 12px;
      background: var(--surface);
      border: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
      font-size: 12px;
    }

    .welcome-meta {
      color: var(--muted);
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .welcome-meta strong {
      color: var(--text);
    }

    .welcome-actions {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
    }

    .btn-primary {
      background: var(--green);
      color: #fff;
      padding: 6px 11px;
      border-radius: 9px;
      font-size: 11px;
      font-weight: 700;
      display: inline-flex;
      align-items: center;
      gap: 5px;
    }

    .btn-primary:hover {
      background: var(--green-dark);
    }

    .btn-secondary {
      background: var(--surface-2);
      color: var(--yellow);
      border: 1px solid rgba(252, 209, 22, 0.3);
      padding: 6px 10px;
      border-radius: 9px;
      font-size: 11px;
      font-weight: 700;
      display: inline-flex;
      align-items: center;
      gap: 5px;
    }

    .btn-ghost {
      background: var(--surface-2);
      color: var(--text);
      border: 1px solid var(--border);
      padding: 6px 10px;
      border-radius: 9px;
      font-size: 11px;
      font-weight: 600;
      display: inline-flex;
      align-items: center;
      gap: 5px;
    }

    /* Sections */
    .section {
      display: none;
      margin-top: 14px;
    }

    .section.active {
      display: block;
    }

    .section-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 10px;
      flex-wrap: wrap;
    }

    .section-title {
      font-size: 15px;
      font-weight: 800;
      display: flex;
      align-items: center;
      gap: 7px;
    }

    .section-sub {
      font-size: 11px;
      color: var(--muted);
    }

    /* Grilles */
    .grid-2 {
      display: grid;
      grid-template-columns: 1fr;
      gap: 10px;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: 1fr;
      gap: 10px;
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
      margin-bottom: 12px;
    }

    @media (min-width: 640px) {
      .grid-2 {
        grid-template-columns: repeat(2, 1fr);
      }
      .stats-grid {
        grid-template-columns: repeat(4, 1fr);
      }
    }

    @media (min-width: 900px) {
      .grid-3 {
        grid-template-columns: repeat(3, 1fr);
      }
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 12px;
    }

    .stat-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px 12px;
    }

    .stat-label {
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--muted);
      font-weight: 700;
    }

    .stat-val {
      font-size: 16px;
      font-weight: 800;
      margin-top: 3px;
    }

    /* Cartes Artistes */
    .artist-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .artist-left {
      display: flex;
      align-items: center;
      gap: 10px;
      min-width: 0;
    }

    .rank-tag {
      font-size: 11px;
      font-weight: 800;
      color: var(--yellow);
      background: rgba(252, 209, 22, 0.12);
      border: 1px solid rgba(252, 209, 22, 0.25);
      padding: 2px 6px;
      border-radius: 7px;
      flex-shrink: 0;
    }

    .artist-name {
      font-size: 13px;
      font-weight: 700;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .artist-meta {
      font-size: 11px;
      color: var(--muted);
    }

    .follow-btn {
      padding: 6px 10px;
      border-radius: 9px;
      font-size: 11px;
      font-weight: 700;
      border: 1px solid rgba(0, 158, 73, 0.45);
      background: rgba(0, 158, 73, 0.16);
      color: #6ee7b7;
      flex-shrink: 0;
    }

    .follow-btn.following {
      background: var(--green);
      color: #fff;
      border-color: var(--green);
    }

    /* Cartes Morceaux */
    .song-top {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .song-cover-wrap {
      width: 54px;
      height: 54px;
      border-radius: 10px;
      overflow: hidden;
      flex-shrink: 0;
      border: 1px solid var(--border);
      background: var(--surface-2);
    }

    .song-info {
      min-width: 0;
      flex: 1;
    }

    .song-title {
      font-size: 13px;
      font-weight: 800;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .song-artist {
      font-size: 11px;
      color: var(--yellow);
      font-weight: 600;
    }

    .song-stats {
      display: flex;
      gap: 10px;
      font-size: 11px;
      color: var(--muted);
      margin-top: 3px;
    }

    .song-actions {
      display: flex;
      gap: 8px;
      margin-top: 10px;
      padding-top: 9px;
      border-top: 1px solid var(--border);
    }

    .song-actions button {
      flex: 1;
      padding: 7px 8px;
      border-radius: 9px;
      font-size: 11px;
      font-weight: 700;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 5px;
    }

    .btn-play-song {
      background: var(--surface-2);
      border: 1px solid var(--border);
      color: var(--text);
    }

    .btn-dl-song {
      background: rgba(252, 209, 22, 0.14);
      border: 1px solid rgba(252, 209, 22, 0.35);
      color: var(--yellow);
    }

    /* Catalogue filtres */
    .filters-box {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-bottom: 12px;
    }

    .search-input, .field-input, .field-select, .field-textarea {
      width: 100%;
      background: var(--surface-2);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 8px 10px;
      font-size: 12px;
      color: var(--text);
    }

    .search-input:focus, .field-input:focus, .field-select:focus, .field-textarea:focus {
      outline: none;
      border-color: var(--green);
    }

    .genre-pills {
      display: flex;
      gap: 6px;
      overflow-x: auto;
      padding-bottom: 4px;
    }

    .genre-pill {
      padding: 5px 10px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 700;
      background: var(--surface);
      border: 1px solid var(--border);
      color: var(--muted);
      white-space: nowrap;
    }

    .genre-pill.active {
      background: rgba(58, 117, 196, 0.22);
      border-color: rgba(58, 117, 196, 0.5);
      color: #93c5fd;
    }

    /* Formulaires */
    .form-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 10px;
    }

    @media (min-width: 768px) {
      .form-grid-2 {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    .field-group {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .field-label {
      font-size: 11px;
      font-weight: 700;
      color: #cbd5e1;
    }

    .field-hint {
      font-size: 10px;
      color: var(--muted);
    }

    /* Tableau archives / dashboard */
    .table-wrap {
      width: 100%;
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 12px;
    }

    th, td {
      text-align: left;
      padding: 8px;
      border-bottom: 1px solid var(--border);
      white-space: nowrap;
    }

    th {
      font-size: 10px;
      text-transform: uppercase;
      color: var(--muted);
      letter-spacing: 0.04em;
    }

    .badge-perm {
      display: inline-block;
      padding: 2px 7px;
      border-radius: 999px;
      font-size: 10px;
      font-weight: 700;
      background: rgba(0, 158, 73, 0.16);
      color: #6ee7b7;
      border: 1px solid rgba(0, 158, 73, 0.35);
    }

    /* État vide */
    .empty-box {
      text-align: center;
      padding: 24px 14px;
      background: var(--surface);
      border: 1px dashed var(--border);
      border-radius: 14px;
      color: var(--muted);
      font-size: 12px;
    }

    .empty-box strong {
      display: block;
      color: var(--text);
      font-size: 13px;
      margin-bottom: 4px;
    }

    /* Lecteur audio compact (~64px) */
    .player-bar {
      position: fixed;
      left: 0;
      right: 0;
      bottom: 0;
      height: 64px;
      z-index: 40;
      background: rgba(12, 17, 23, 0.96);
      backdrop-filter: blur(12px);
      border-top: 1px solid var(--border);
      padding: 0 10px;
    }

    .player-inner {
      max-width: 1120px;
      height: 100%;
      margin: 0 auto;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .player-play {
      width: 34px;
      height: 34px;
      border-radius: 50%;
      background: var(--green);
      color: #fff;
      font-size: 12px;
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .player-meta {
      min-width: 0;
      width: 108px;
      flex-shrink: 0;
    }

    @media (min-width: 640px) {
      .player-meta {
        width: 175px;
      }
    }

    .player-title {
      font-size: 11px;
      font-weight: 700;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .player-sub {
      font-size: 10px;
      color: var(--muted);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .player-scrubber {
      flex: 1;
      display: flex;
      align-items: center;
      gap: 6px;
      min-width: 60px;
    }

    .player-time {
      font-size: 10px;
      color: var(--muted);
      font-variant-numeric: tabular-nums;
      flex-shrink: 0;
    }

    input[type="range"].range-bar {
      width: 100%;
      accent-color: var(--yellow);
      height: 4px;
      cursor: pointer;
    }

    .player-dl {
      padding: 6px 9px;
      border-radius: 8px;
      background: rgba(252, 209, 22, 0.16);
      border: 1px solid rgba(252, 209, 22, 0.4);
      color: var(--yellow);
      font-size: 11px;
      font-weight: 800;
      flex-shrink: 0;
    }

    /* Modale & Toast */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      z-index: 60;
      background: rgba(0, 0, 0, 0.72);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 14px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-card {
      width: 100%;
      max-width: 440px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 16px;
      max-height: 90vh;
      overflow-y: auto;
    }

    .modal-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 10px;
    }

    .modal-title {
      font-size: 15px;
      font-weight: 800;
    }

    .toast {
      position: fixed;
      top: 66px;
      right: 12px;
      z-index: 80;
      max-width: 340px;
      background: var(--surface-2);
      border: 1px solid rgba(0, 158, 73, 0.5);
      color: var(--text);
      padding: 9px 12px;
      border-radius: 11px;
      font-size: 12px;
      font-weight: 600;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.45);
      display: none;
    }

    .toast.show {
      display: block;
    }

    .footer-utility {
      margin-top: 22px;
      padding: 12px;
      border-radius: 12px;
      background: var(--surface);
      border: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
      font-size: 11px;
      color: var(--muted);
    }
  </style>
</head>
<body>

  <!-- En-tête compact -->
  <header class="topbar">
    <div class="container">
      <div class="topbar-top">
        <div class="brand" onclick="switchTab('public')" style="cursor:pointer;">
          <svg width="26" height="26" viewBox="0 0 36 36" aria-hidden="true">
            <rect width="36" height="36" rx="9" fill="#111820" stroke="#fcd116" stroke-width="1.5"/>
            <rect x="3" y="6" width="30" height="8" rx="2" fill="#009e49" opacity="0.85"/>
            <rect x="3" y="14" width="30" height="8" fill="#fcd116" opacity="0.85"/>
            <rect x="3" y="22" width="30" height="8" rx="2" fill="#3a75c4" opacity="0.85"/>
            <circle cx="18" cy="18" r="8" fill="#090d10"/>
            <path d="M16 22V14.5L22.5 13V20.5" fill="none" stroke="#ffffff" stroke-width="2" stroke-linecap="round"/>
            <circle cx="14.5" cy="22" r="2.2" fill="#fcd116"/>
            <circle cx="21" cy="20.5" r="2.2" fill="#009e49"/>
          </svg>
          <span>GabMusic</span>
          <span class="brand-badge">241</span>
        </div>

        <div class="topbar-actions">
          <button type="button" class="pill-btn pill-phone" onclick="copyPaymentNumber()" title="Copier le numéro 065724456">
            <span>📞 065724456</span>
            <span>📋</span>
          </button>

          <button type="button" class="pill-btn pill-wallet" onclick="openWalletModal('recharge', 1000)" title="Solde & Paiement 065724456">
            <span>💳</span>
            <span id="header-balance">0 FCFA</span>
          </button>

          <button type="button" class="pill-btn pill-artist" onclick="openArtistRegistration()" title="Inscription Artiste">
            <span>🎤 Inscription Artiste</span>
          </button>
        </div>
      </div>

      <nav class="tabs" aria-label="Navigation principale">
        <button type="button" class="tab-btn active" data-tab="public" onclick="switchTab('public')">Public</button>
        <button type="button" class="tab-btn" data-tab="catalogue" onclick="switchTab('catalogue')">Catalogue</button>
        <button type="button" class="tab-btn" data-tab="artiste" onclick="switchTab('artiste')">Artiste</button>
        <button type="button" class="tab-btn" data-tab="archives" onclick="switchTab('archives')">Archives</button>
      </nav>
    </div>
  </header>

  <main class="container">
    <!-- Bandeau d'accueil compact -->
    <div class="welcome-strip">
      <div class="welcome-meta">
        <span>Paiement : <strong>065724456</strong></span>
        <span>•</span>
        <span>Publication : <strong>1 000 FCFA</strong> (Définitif)</span>
        <span>•</span>
        <span>Téléchargement : <strong>100 FCFA</strong> (50 F artiste / 50 F GabMusic)</span>
      </div>
      <div class="welcome-actions">
        <button type="button" class="btn-secondary" onclick="copyArtistInviteLink()">
          <span>🔗 Lien Artiste</span>
        </button>
        <button type="button" class="btn-primary" onclick="goToPublishSong()">
          <span>+ Publier un son (1 000 F)</span>
        </button>
      </div>
    </div>

    <!-- 1. ESPACE PUBLIC -->
    <section id="section-public" class="section active">
      <div class="section-head">
        <div>
          <h1 class="section-title">🏆 Tableau d'Affichage des Artistes</h1>
          <p class="section-sub">Classé par abonnés et écoutes — Abonnez-vous à tout compte artiste inscrit</p>
        </div>
        <button type="button" class="btn-ghost" onclick="switchTab('catalogue')">Voir tout le catalogue →</button>
      </div>

      <div id="public-artists-list" class="grid-2"></div>

      <div class="section-head" style="margin-top:18px;">
        <div>
          <h2 class="section-title">🎧 Derniers Sons Publiés</h2>
          <p class="section-sub">Écoute gratuite • Téléchargement 100 FCFA</p>
        </div>
      </div>

      <div id="public-latest-tracks" class="grid-3"></div>
    </section>

    <!-- 2. CATALOGUE -->
    <section id="section-catalogue" class="section">
      <div class="section-head">
        <div>
          <h1 class="section-title">💿 Catalogue GabMusic</h1>
          <p class="section-sub">Recherchez un titre, un artiste ou un style • Écoute gratuite • Téléchargement 100 FCFA</p>
        </div>
      </div>

      <div class="filters-box">
        <input type="text" id="catalog-search" class="search-input" placeholder="Rechercher un son, un artiste ou un style..." oninput="renderCatalogue()" />
        <div id="catalog-genre-pills" class="genre-pills"></div>
      </div>

      <div id="catalogue-tracks-list" class="grid-3"></div>
    </section>

    <!-- 3. ESPACE ARTISTE -->
    <section id="section-artiste" class="section">
      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-label">Mon Solde</div>
          <div id="artist-stat-balance" class="stat-val" style="color:var(--yellow);">0 FCFA</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Écoutes Totales</div>
          <div id="artist-stat-plays" class="stat-val" style="color:#4ade80;">0</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Téléchargements</div>
          <div id="artist-stat-downloads" class="stat-val" style="color:#93c5fd;">0</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Mes Gains (50 F / DL)</div>
          <div id="artist-stat-earnings" class="stat-val" style="color:var(--yellow);">0 FCFA</div>
        </div>
      </div>

      <!-- Inscription & Profil Artiste -->
      <div id="inscription-artiste" class="card" style="margin-bottom:12px;">
        <div class="section-head">
          <div>
            <h2 class="section-title">🎤 Profil & Inscription Artiste</h2>
            <p class="section-sub">Créez ou mettez à jour votre profil artiste et partagez le lien d'inscription</p>
          </div>
          <button type="button" class="btn-secondary" onclick="copyArtistInviteLink()">
            <span>🔗 Copier lien d'inscription</span>
          </button>
        </div>

        <form id="artist-profile-form" class="form-grid form-grid-2" onsubmit="saveArtistProfile(event)">
          <div class="field-group">
            <label class="field-label" for="artist-stage-name">Nom d'artiste / Compte *</label>
            <input type="text" id="artist-stage-name" class="field-input" placeholder="Ex : Koumba 241" required />
          </div>

          <div class="field-group">
            <label class="field-label" for="artist-genre">Style musical principal *</label>
            <select id="artist-genre" class="field-select">
              <option value="Afrobeat / Ntcham">Afrobeat / Ntcham</option>
              <option value="Rap Gabonais">Rap Gabonais</option>
              <option value="Rumba / Soukous">Rumba / Soukous</option>
              <option value="Amapiano 241">Amapiano 241</option>
              <option value="Tradi-Moderne">Tradi-Moderne</option>
              <option value="R&B / Soul">R&B / Soul</option>
            </select>
          </div>

          <div class="field-group">
            <label class="field-label" for="artist-color">Couleur emblème du profil</label>
            <select id="artist-color" class="field-select">
              <option value="#009e49">Vert Gabon (#009e49)</option>
              <option value="#fcd116">Or Gabon (#fcd116)</option>
              <option value="#3a75c4">Bleu Gabon (#3a75c4)</option>
              <option value="#ec4899">Rose Studio (#ec4899)</option>
              <option value="#f97316">Ambre Scène (#f97316)</option>
            </select>
          </div>

          <div class="field-group">
            <label class="field-label" for="artist-bio">Biographie courte</label>
            <input type="text" id="artist-bio" class="field-input" placeholder="Présentation de l'artiste..." />
          </div>

          <div class="field-group" style="grid-column: 1 / -1;">
            <button type="submit" class="btn-primary">Enregistrer mon profil artiste</button>
          </div>
        </form>
      </div>

      <!-- Mise en ligne d'un son (1 000 FCFA définitif) -->
      <div id="publish-song-card" class="card" style="margin-bottom:12px;">
        <div class="section-head">
          <div>
            <h2 class="section-title">☁️ Envoyer un Son (Définitif : 1 000 FCFA)</h2>
            <p class="section-sub">Paiement sur le numéro <strong>065724456</strong> • Fichier audio + pochette • Lien optionnel</p>
          </div>
          <button type="button" class="btn-secondary" onclick="openWalletModal('recharge', 1000)">
            <span>+ Recharger solde (065724456)</span>
          </button>
        </div>

        <form id="publish-song-form" class="form-grid form-grid-2" onsubmit="publishSong(event)">
          <div class="field-group">
            <label class="field-label" for="song-title">Titre du son *</label>
            <input type="text" id="song-title" class="field-input" placeholder="Ex : Nuit à Libreville" required />
          </div>

          <div class="field-group">
            <label class="field-label" for="song-genre">Genre *</label>
            <select id="song-genre" class="field-select">
              <option value="Afrobeat / Ntcham">Afrobeat / Ntcham</option>
              <option value="Rap Gabonais">Rap Gabonais</option>
              <option value="Rumba / Soukous">Rumba / Soukous</option>
              <option value="Amapiano 241">Amapiano 241</option>
              <option value="Tradi-Moderne">Tradi-Moderne</option>
              <option value="R&B / Soul">R&B / Soul</option>
            </select>
          </div>

          <div class="field-group">
            <label class="field-label" for="song-audio-file">Fichier audio (MP3, WAV, OGG, M4A) *</label>
            <input type="file" id="song-audio-file" class="field-input" accept="audio/*" required />
            <span class="field-hint">Sélectionnez un fichier audio depuis votre appareil.</span>
          </div>

          <div class="field-group">
            <label class="field-label" for="song-cover-file">Pochette (Image optionnelle — SVG auto si vide)</label>
            <input type="file" id="song-cover-file" class="field-input" accept="image/*" />
            <span class="field-hint">Si aucune image n'est choisie, une pochette SVG GabMusic est générée automatiquement.</span>
          </div>

          <div class="field-group" style="grid-column: 1 / -1;">
            <label class="field-label" for="song-external-link">Lien externe (Optionnel)</label>
            <input type="url" id="song-external-link" class="field-input" placeholder="https://... (facultatif)" />
          </div>

          <div class="field-group" style="grid-column: 1 / -1;">
            <button type="submit" class="btn-primary">Publier définitivement — 1 000 FCFA (065724456)</button>
          </div>
        </form>
      </div>

      <!-- Tableau de bord artiste -->
      <div class="card">
        <div class="section-head">
          <div>
            <h2 class="section-title">📊 Tableau de Bord Artiste</h2>
            <p class="section-sub">Suivi des écoutes, téléchargements (100 FCFA) et gains artiste (50 FCFA / téléchargement)</p>
          </div>
        </div>
        <div id="artist-dashboard-table" class="table-wrap"></div>
      </div>
    </section>

    <!-- 4. ARCHIVES -->
    <section id="section-archives" class="section">
      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-label">Sons Archivés</div>
          <div id="archive-stat-count" class="stat-val">0</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Revenus GabMusic</div>
          <div id="archive-stat-platform" class="stat-val" style="color:#4ade80;">0 FCFA</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Revenus Artistes (50 F)</div>
          <div id="archive-stat-artists" class="stat-val" style="color:var(--yellow);">0 FCFA</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Numéro Paiement</div>
          <div class="stat-val" style="color:#93c5fd;font-size:14px;">065724456</div>
        </div>
      </div>

      <div class="card">
        <div class="section-head">
          <div>
            <h1 class="section-title">🗄️ Stockage d'Archives Définitives</h1>
            <p class="section-sub">Chaque son publié reste archivé définitivement avec sa pochette, son fichier audio et son lien éventuel</p>
          </div>
        </div>
        <div id="archives-table-wrap" class="table-wrap"></div>
      </div>
    </section>

    <div class="footer-utility">
      <span>GabMusic • Paiements sur le <strong>065724456</strong> • Données enregistrées localement</span>
      <button type="button" class="btn-ghost" onclick="resetAllGabMusicData()">Réinitialiser les données</button>
    </div>
  </main>

  <!-- Lecteur audio compact (~64px) -->
  <footer class="player-bar" aria-label="Lecteur audio">
    <audio id="audio-engine" preload="metadata"></audio>
    <div class="player-inner">
      <button type="button" id="player-play-btn" class="player-play" onclick="togglePlay()" aria-label="Lecture ou pause">▶</button>

      <div class="player-meta">
        <div id="player-title" class="player-title">Aucun son sélectionné</div>
        <div id="player-artist" class="player-sub">Choisissez un son dans le catalogue</div>
      </div>

      <div class="player-scrubber">
        <span id="player-current" class="player-time">0:00</span>
        <input type="range" id="player-seek" class="range-bar" min="0" max="100" step="0.1" value="0" oninput="seekTrack(this.value)" />
        <span id="player-duration" class="player-time">0:00</span>
      </div>

      <button type="button" class="player-dl" onclick="downloadActiveTrack()">⬇ 100 F</button>
    </div>
  </footer>

  <!-- Modale de paiement / recharge (065724456) -->
  <div id="wallet-modal" class="modal-backdrop" role="dialog" aria-modal="true">
    <div class="modal-card">
      <div class="modal-head">
        <h3 id="wallet-modal-title" class="modal-title">Paiement & Solde — 065724456</h3>
        <button type="button" class="btn-ghost" onclick="closeWalletModal()">✕</button>
      </div>
      <p id="wallet-modal-desc" style="font-size:12px;color:var(--muted);margin-bottom:10px;">
        Envoyez ou validez votre paiement sur le numéro officiel <strong>065724456</strong>.
      </p>

      <div style="background:var(--surface-2);border:1px solid var(--border);border-radius:10px;padding:9px 10px;margin-bottom:12px;display:flex;align-items:center;justify-content:space-between;font-size:12px;">
        <span>Numéro GabMusic : <strong>065724456</strong></span>
        <button type="button" class="btn-secondary" onclick="copyPaymentNumber()">Copier</button>
      </div>

      <div class="field-group" style="margin-bottom:12px;">
        <label class="field-label" for="wallet-amount-input">Montant (FCFA)</label>
        <input type="number" id="wallet-amount-input" class="field-input" min="100" step="50" value="1000" />
      </div>

      <div style="display:flex;gap:8px;justify-content:flex-end;">
        <button type="button" class="btn-ghost" onclick="closeWalletModal()">Annuler</button>
        <button type="button" id="wallet-confirm-btn" class="btn-primary" onclick="confirmWalletAction()">Confirmer sur 065724456</button>
      </div>
    </div>
  </div>

  <!-- Toast -->
  <div id="toast-box" class="toast" role="status" aria-live="polite"></div>

  <script>
    (function () {
      const STORAGE_KEY = 'gabmusic_state_v3';
      const PAYMENT_NUMBER = '065724456';
      const PUBLISH_FEE = 1000;
      const DOWNLOAD_FEE = 100;
      const ARTIST_SHARE = 50;
      const PLATFORM_SHARE = 50;

      const GENRES = [
        'Tous',
        'Afrobeat / Ntcham',
        'Rap Gabonais',
        'Rumba / Soukous',
        'Amapiano 241',
        'Tradi-Moderne',
        'R&B / Soul'
      ];

      // État initial sans aucun faux artiste ni faux morceau
      function createInitialState() {
        return {
          currentTab: 'public',
          selectedGenre: 'Tous',
          walletBalance: 0,
          platformRevenue: 0,
          artists: [],
          tracks: [],
          subscriptions: {},
          activeTrackId: null,
          isPlaying: false,
          pendingAction: null
        };
      }

      let state = createInitialState();
      let audioCtx = null;
      let demoOsc = null;
      let demoGain = null;
      let demoInterval = null;
      let demoElapsed = 0;
      let demoDuration = 30;
      let countedPlayIds = new Set();

      const audioEl = document.getElementById('audio-engine');

      function showToast(message) {
        const toast = document.getElementById('toast-box');
        toast.textContent = message;
        toast.classList.add('show');
        clearTimeout(showToast._timer);
        showToast._timer = setTimeout(() => {
          toast.classList.remove('show');
        }, 3200);
      }

      function formatFCFA(amount) {
        return `${Number(amount || 0).toLocaleString('fr-FR')} FCFA`;
      }

      function formatTime(sec) {
        if (!Number.isFinite(sec) || sec < 0) return '0:00';
        const s = Math.floor(sec);
        const mins = Math.floor(s / 60);
        const rem = s % 60;
        return `${mins}:${rem < 10 ? '0' : ''}${rem}`;
      }

      function escapeHtml(str) {
        return String(str || '')
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;');
      }

      function saveState() {
        try {
          const serializable = {
            ...state,
            // Évite de bloquer localStorage si un fichier audio dataURL est très volumineux
            tracks: state.tracks.map(t => ({
              ...t,
              audioDataUrl: t.audioDataUrl && t.audioDataUrl.length > 1800000 ? null : t.audioDataUrl
            }))
          };
          localStorage.setItem(STORAGE_KEY, JSON.stringify(serializable));
        } catch (err) {
          console.warn('Sauvegarde locale limitée :', err);
        }
      }

      function loadState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) {
            state = createInitialState();
            return;
          }
          const parsed = JSON.parse(raw);
          state = {
            ...createInitialState(),
            ...parsed,
            artists: Array.isArray(parsed.artists) ? parsed.artists : [],
            tracks: Array.isArray(parsed.tracks) ? parsed.tracks : [],
            subscriptions: parsed.subscriptions && typeof parsed.subscriptions === 'object' ? parsed.subscriptions : {}
          };
        } catch (err) {
          state = createInitialState();
        }
      }

      // Génère une pochette SVG intégrée fiable (0 dépendance externe)
      function generateSvgCoverDataUrl(title, artist, color) {
        const safeColor = /^#[0-9a-fA-F]{6}$/.test(color) ? color : '#009e49';
        const initials = (title || 'GM').trim().slice(0, 2).toUpperCase();
        const label = escapeHtml((artist || 'GabMusic').slice(0, 18));
        const svg = `
          <svg xmlns="http://www.w3.org/2000/svg" width="120" height="120" viewBox="0 0 120 120">
            <rect width="120" height="120" rx="16" fill="#111820"/>
            <circle cx="60" cy="52" r="30" fill="${safeColor}" opacity="0.28"/>
            <circle cx="60" cy="52" r="22" fill="none" stroke="${safeColor}" stroke-width="3"/>
            <text x="60" y="59" text-anchor="middle" fill="#fcd116" font-family="sans-serif" font-size="18" font-weight="800">${escapeHtml(initials)}</text>
            <text x="60" y="98" text-anchor="middle" fill="#f3f6f9" font-family="sans-serif" font-size="10" font-weight="700">${label}</text>
          </svg>
        `.trim();
        return 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svg);
      }

      function renderCoverImg(track, sizePx) {
        const src = track.coverDataUrl || generateSvgCoverDataUrl(track.title, track.artistName, '#009e49');
        return `<img src="${src}" alt="${escapeHtml(track.title)}" style="width:${sizePx}px;height:${sizePx}px;object-fit:cover;display:block;" />`;
      }

      window.copyPaymentNumber = function () {
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(PAYMENT_NUMBER).catch(() => {});
        }
        showToast(`Numéro ${PAYMENT_NUMBER} copié.`);
      };

      window.getArtistInviteUrl = function () {
        const base = window.location.href.split('#')[0].split('?')[0];
        return `${base}?inscription=artiste#inscription-artiste`;
      };

      window.copyArtistInviteLink = function () {
        const link = getArtistInviteUrl();
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(link).catch(() => {});
        }
        showToast(`Lien artiste copié : ${link}`);
      };

      window.switchTab = function (tabName) {
        state.currentTab = tabName;
        saveState();

        document.querySelectorAll('.tab-btn').forEach(btn => {
          btn.classList.toggle('active', btn.dataset.tab === tabName);
        });

        document.querySelectorAll('.section').forEach(sec => {
          sec.classList.toggle('active', sec.id === `section-${tabName}`);
        });

        renderAll();
      };

      window.openArtistRegistration = function () {
        switchTab('artiste');
        const el = document.getElementById('inscription-artiste');
        if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
        const input = document.getElementById('artist-stage-name');
        if (input) input.focus();
      };

      window.goToPublishSong = function () {
        switchTab('artiste');
        const el = document.getElementById('publish-song-card');
        if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
      };

      window.saveArtistProfile = function (event) {
        event.preventDefault();
        const nameInput = document.getElementById('artist-stage-name');
        const genreInput = document.getElementById('artist-genre');
        const colorInput = document.getElementById('artist-color');
        const bioInput = document.getElementById('artist-bio');

        const stageName = (nameInput.value || '').trim();
        if (!stageName) {
          showToast('Veuillez entrer un nom d\'artiste.');
          return;
        }

        const genre = genreInput.value || 'Afrobeat / Ntcham';
        const color = colorInput.value || '#009e49';
        const bio = (bioInput.value || '').trim() || `Artiste officiel GabMusic (${genre}).`;

        const existingIndex = state.artists.findIndex(
          a => a.name.toLowerCase() === stageName.toLowerCase()
        );

        if (existingIndex >= 0) {
          state.artists[existingIndex] = {
            ...state.artists[existingIndex],
            name: stageName,
            genre,
            color,
            bio
          };
        } else {
          state.artists.push({
            id: 'art_' + Date.now(),
            name: stageName,
            genre,
            color,
            bio,
            subscribers: 0,
            earnings: 0,
            createdAt: new Date().toLocaleDateString('fr-FR')
          });
        }

        saveState();
        renderAll();
        showToast(`Profil artiste "${stageName}" enregistré.`);
      };

      function readFileAsDataUrl(file) {
        return new Promise((resolve, reject) => {
          const reader = new FileReader();
          reader.onload = () => resolve(reader.result);
          reader.onerror = () => reject(new Error('Lecture du fichier impossible.'));
          reader.readAsDataURL(file);
        });
      }

      function ensureArtistExistsForName(artistName, genre) {
        let artist = state.artists.find(a => a.name.toLowerCase() === artistName.toLowerCase());
        if (!artist) {
          artist = {
            id: 'art_' + Date.now() + '_' + Math.floor(Math.random() * 1000),
            name: artistName,
            genre: genre || 'Afrobeat / Ntcham',
            color: '#009e49',
            bio: `Artiste inscrit sur GabMusic (${genre || 'Musique 241'}).`,
            subscribers: 0,
            earnings: 0,
            createdAt: new Date().toLocaleDateString('fr-FR')
          };
          state.artists.push(artist);
        }
        return artist;
      }

      window.publishSong = async function (event) {
        event.preventDefault();

        const title = (document.getElementById('song-title').value || '').trim();
        const genre = document.getElementById('song-genre').value || 'Afrobeat / Ntcham';
        const audioFile = document.getElementById('song-audio-file').files[0];
        const coverFile = document.getElementById('song-cover-file').files[0];
        const externalLink = (document.getElementById('song-external-link').value || '').trim();

        let stageName = (document.getElementById('artist-stage-name').value || '').trim();
        if (!stageName && state.artists.length > 0) {
          stageName = state.artists[0].name;
        }
        if (!stageName) {
          showToast('Créez d\'abord votre profil artiste (Nom d\'artiste).');
          document.getElementById('artist-stage-name').focus();
          return;
        }

        if (!title) {
          showToast('Veuillez saisir le titre du son.');
          return;
        }

        if (!audioFile) {
          showToast('Veuillez sélectionner un fichier audio.');
          return;
        }

        if (state.walletBalance < PUBLISH_FEE) {
          state.pendingAction = {
            type: 'publish',
            payload: { title, genre, stageName, externalLink, audioFile, coverFile }
          };
          openWalletModal('publish', PUBLISH_FEE);
          return;
        }

        await finalizePublishSong({ title, genre, stageName, externalLink, audioFile, coverFile });
      };

      async function finalizePublishSong({ title, genre, stageName, externalLink, audioFile, coverFile }) {
        try {
          state.walletBalance -= PUBLISH_FEE;
          state.platformRevenue += PUBLISH_FEE;

          const artist = ensureArtistExistsForName(stageName, genre);

          let audioDataUrl = null;
          if (audioFile) {
            audioDataUrl = await readFileAsDataUrl(audioFile);
          }

          let coverDataUrl = null;
          if (coverFile) {
            coverDataUrl = await readFileAsDataUrl(coverFile);
          } else {
            coverDataUrl = generateSvgCoverDataUrl(title, stageName, artist.color);
          }

          const newTrack = {
            id: 'trk_' + Date.now(),
            title,
            artistId: artist.id,
            artistName: artist.name,
            genre,
            audioFileName: audioFile ? audioFile.name : 'audio-gabmusic.mp3',
            audioDataUrl,
            coverDataUrl,
            externalLink: externalLink || '',
            plays: 0,
            downloads: 0,
            artistEarnings: 0,
            platformEarnings: PUBLISH_FEE,
            status: 'Définitif à vie',
            paymentNumber: PAYMENT_NUMBER,
            createdAt: new Date().toLocaleString('fr-FR')
          };

          state.tracks.unshift(newTrack);
          state.activeTrackId = newTrack.id;

          document.getElementById('publish-song-form').reset();
          saveState();
          renderAll();
          showToast(`"${title}" publié définitivement (1 000 FCFA sur ${PAYMENT_NUMBER}).`);
        } catch (err) {
          showToast('Erreur lors de la publication du son.');
        }
      }

      window.toggleSubscribe = function (artistId) {
        const artist = state.artists.find(a => a.id === artistId);
        if (!artist) return;

        const isSub = Boolean(state.subscriptions[artistId]);
        if (isSub) {
          delete state.subscriptions[artistId];
          artist.subscribers = Math.max(0, (artist.subscribers || 0) - 1);
          showToast(`Abonnement retiré pour ${artist.name}.`);
        } else {
          state.subscriptions[artistId] = true;
          artist.subscribers = (artist.subscribers || 0) + 1;
          showToast(`Vous êtes abonné à ${artist.name}.`);
        }

        saveState();
        renderAll();
      };

      function stopDemoSynth() {
        if (demoInterval) {
          clearInterval(demoInterval);
          demoInterval = null;
        }
        try {
          if (demoOsc) {
            demoOsc.stop();
            demoOsc.disconnect();
            demoOsc = null;
          }
          if (demoGain) {
            demoGain.disconnect();
            demoGain = null;
          }
        } catch (_) {}
      }

      function startDemoSynth(track) {
        stopDemoSynth();
        demoElapsed = 0;
        demoDuration = 30;
        try {
          const Ctx = window.AudioContext || window.webkitAudioContext;
          if (Ctx) {
            if (!audioCtx) audioCtx = new Ctx();
            if (audioCtx.state === 'suspended') audioCtx.resume().catch(() => {});
            demoOsc = audioCtx.createOscillator();
            demoGain = audioCtx.createGain();
            demoOsc.type = 'sine';
            demoOsc.frequency.value = 261.63;
            demoGain.gain.value = 0.03;
            demoOsc.connect(demoGain);
            demoGain.connect(audioCtx.destination);
            demoOsc.start();
          }
        } catch (_) {}

        state.isPlaying = true;
        updatePlayerUI();

        demoInterval = setInterval(() => {
          if (!state.isPlaying) return;
          demoElapsed += 0.25;
          if (demoElapsed >= demoDuration) {
            stopDemoSynth();
            state.isPlaying = false;
            updatePlayerUI();
            return;
          }
          const pct = (demoElapsed / demoDuration) * 100;
          document.getElementById('player-seek').value = pct;
          document.getElementById('player-current').textContent = formatTime(demoElapsed);
          document.getElementById('player-duration').textContent = formatTime(demoDuration);
        }, 250);
      }

      function recordPlayIfNeeded(track) {
        if (!track || countedPlayIds.has(track.id)) return;
        countedPlayIds.add(track.id);
        track.plays = (track.plays || 0) + 1;
        saveState();
        renderAll();
      }

      window.playTrackById = function (trackId) {
        const track = state.tracks.find(t => t.id === trackId);
        if (!track) return;

        if (state.activeTrackId === trackId && state.isPlaying) {
          pauseCurrent();
          return;
        }

        state.activeTrackId = track.id;
        recordPlayIfNeeded(track);
        stopDemoSynth();

        if (track.audioDataUrl) {
          audioEl.src = track.audioDataUrl;
          audioEl.play().then(() => {
            state.isPlaying = true;
            saveState();
            updatePlayerUI();
          }).catch(() => {
            startDemoSynth(track);
          });
        } else {
          audioEl.removeAttribute('src');
          startDemoSynth(track);
        }

        saveState();
        updatePlayerUI();
      };

      function pauseCurrent() {
        state.isPlaying = false;
        stopDemoSynth();
        try {
          audioEl.pause();
        } catch (_) {}
        saveState();
        updatePlayerUI();
      }

      window.togglePlay = function () {
        if (!state.activeTrackId) {
          if (state.tracks.length > 0) {
            playTrackById(state.tracks[0].id);
          } else {
            showToast('Aucun son disponible pour la lecture.');
          }
          return;
        }
        if (state.isPlaying) {
          pauseCurrent();
        } else {
          playTrackById(state.activeTrackId);
        }
      };

      window.seekTrack = function (percentVal) {
        const pct = Number(percentVal) || 0;
        if (audioEl.src && Number.isFinite(audioEl.duration) && audioEl.duration > 0) {
          audioEl.currentTime = (pct / 100) * audioEl.duration;
        } else if (demoInterval) {
          demoElapsed = (pct / 100) * demoDuration;
          document.getElementById('player-current').textContent = formatTime(demoElapsed);
        }
      };

      audioEl.addEventListener('timeupdate', () => {
        if (!Number.isFinite(audioEl.duration) || audioEl.duration <= 0) return;
        const pct = (audioEl.currentTime / audioEl.duration) * 100;
        document.getElementById('player-seek').value = pct;
        document.getElementById('player-current').textContent = formatTime(audioEl.currentTime);
        document.getElementById('player-duration').textContent = formatTime(audioEl.duration);
      });

      audioEl.addEventListener('ended', () => {
        state.isPlaying = false;
        updatePlayerUI();
      });

      function updatePlayerUI() {
        const playBtn = document.getElementById('player-play-btn');
        const titleEl = document.getElementById('player-title');
        const artistEl = document.getElementById('player-artist');

        playBtn.textContent = state.isPlaying ? '❚❚' : '▶';

        const track = state.tracks.find(t => t.id === state.activeTrackId);
        if (!track) {
          titleEl.textContent = 'Aucun son sélectionné';
          artistEl.textContent = 'Choisissez un son dans le catalogue';
          document.getElementById('player-seek').value = 0;
          document.getElementById('player-current').textContent = '0:00';
          document.getElementById('player-duration').textContent = '0:00';
          return;
        }

        titleEl.textContent = track.title;
        artistEl.textContent = `${track.artistName} • ${track.genre}`;
      }

      window.requestDownloadTrack = function (trackId) {
        const track = state.tracks.find(t => t.id === trackId);
        if (!track) return;

        if (state.walletBalance < DOWNLOAD_FEE) {
          state.pendingAction = { type: 'download', trackId };
          openWalletModal('download', DOWNLOAD_FEE, track);
          return;
        }

        finalizeDownloadTrack(track);
      };

      window.downloadActiveTrack = function () {
        if (!state.activeTrackId) {
          showToast('Sélectionnez un son à télécharger (100 FCFA).');
          return;
        }
        requestDownloadTrack(state.activeTrackId);
      };

      function finalizeDownloadTrack(track) {
        state.walletBalance -= DOWNLOAD_FEE;
        track.downloads = (track.downloads || 0) + 1;
        track.artistEarnings = (track.artistEarnings || 0) + ARTIST_SHARE;
        track.platformEarnings = (track.platformEarnings || 0) + PLATFORM_SHARE;
        state.platformRevenue += PLATFORM_SHARE;

        const artist = state.artists.find(a => a.id === track.artistId);
        if (artist) {
          artist.earnings = (artist.earnings || 0) + ARTIST_SHARE;
        }

        if (track.audioDataUrl) {
          try {
            const link = document.createElement('a');
            link.href = track.audioDataUrl;
            link.download = track.audioFileName || `${track.title}.mp3`;
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
          } catch (_) {}
        }

        saveState();
        renderAll();
        showToast(`Téléchargement validé (100 FCFA sur ${PAYMENT_NUMBER}) : 50 F artiste / 50 F GabMusic.`);
      }

      window.openWalletModal = function (mode, amount, track) {
        const modal = document.getElementById('wallet-modal');
        const title = document.getElementById('wallet-modal-title');
        const desc = document.getElementById('wallet-modal-desc');
        const input = document.getElementById('wallet-amount-input');

        input.value = amount || 1000;

        if (mode === 'publish') {
          title.textContent = 'Publication Définitive — 1 000 FCFA';
          desc.innerHTML = `Solde insuffisant pour publier (1 000 FCFA requis). Rechargez votre compte sur le <strong>${PAYMENT_NUMBER}</strong> puis confirmez.`;
        } else if (mode === 'download') {
          title.textContent = 'Téléchargement — 100 FCFA';
          desc.innerHTML = `Téléchargement de <strong>${escapeHtml(track ? track.title : 'ce son')}</strong> : <strong>50 FCFA</strong> artiste / <strong>50 FCFA</strong> GabMusic sur le <strong>${PAYMENT_NUMBER}</strong>.`;
        } else {
          title.textContent = 'Recharger — Numéro 065724456';
          desc.innerHTML = `Ajoutez du crédit sur votre solde GabMusic via le numéro <strong>${PAYMENT_NUMBER}</strong>.`;
        }

        modal.classList.add('open');
      };

      window.closeWalletModal = function () {
        document.getElementById('wallet-modal').classList.remove('open');
        state.pendingAction = null;
      };

      window.confirmWalletAction = async function () {
        const amount = Number(document.getElementById('wallet-amount-input').value) || 0;
        if (amount < 100) {
          showToast('Montant minimum : 100 FCFA.');
          return;
        }

        state.walletBalance += amount;
        const pending = state.pendingAction;
        state.pendingAction = null;
        document.getElementById('wallet-modal').classList.remove('open');

        if (pending && pending.type === 'publish' && state.walletBalance >= PUBLISH_FEE) {
          await finalizePublishSong(pending.payload);
          return;
        }

        if (pending && pending.type === 'download' && state.walletBalance >= DOWNLOAD_FEE) {
          const track = state.tracks.find(t => t.id === pending.trackId);
          if (track) {
            finalizeDownloadTrack(track);
            return;
          }
        }

        saveState();
        renderAll();
        showToast(`+${amount.toLocaleString('fr-FR')} FCFA ajoutés via le ${PAYMENT_NUMBER}.`);
      };

      function getArtistTotalPlays(artistId) {
        return state.tracks
          .filter(t => t.artistId === artistId)
          .reduce((sum, t) => sum + (t.plays || 0), 0);
      }

      function renderTrackCard(track) {
        const isCurrent = state.activeTrackId === track.id && state.isPlaying;
        return `
          <article class="card">
            <div class="song-top">
              <div class="song-cover-wrap">${renderCoverImg(track, 54)}</div>
              <div class="song-info">
                <div class="song-title">${escapeHtml(track.title)}</div>
                <div class="song-artist">${escapeHtml(track.artistName)} • ${escapeHtml(track.genre)}</div>
                <div class="song-stats">
                  <span>▶ ${track.plays || 0} écoutes</span>
                  <span>⬇ ${track.downloads || 0} DL</span>
                </div>
              </div>
            </div>
            <div class="song-actions">
              <button type="button" class="btn-play-song" onclick="playTrackById('${track.id}')">
                ${isCurrent ? '❚❚ Pause' : '▶ Écouter'}
              </button>
              <button type="button" class="btn-dl-song" onclick="requestDownloadTrack('${track.id}')">
                ⬇ 100 FCFA
              </button>
            </div>
          </article>
        `;
      }

      function renderPublic() {
        const artistsWrap = document.getElementById('public-artists-list');
        const latestWrap = document.getElementById('public-latest-tracks');

        const sortedArtists = [...state.artists].sort((a, b) => {
          const subDiff = (b.subscribers || 0) - (a.subscribers || 0);
          if (subDiff !== 0) return subDiff;
          return getArtistTotalPlays(b.id) - getArtistTotalPlays(a.id);
        });

        if (sortedArtists.length === 0) {
          artistsWrap.innerHTML = `
            <div class="empty-box" style="grid-column:1 / -1;">
              <strong>Aucun artiste inscrit pour le moment</strong>
              <span>Utilisez "Inscription Artiste" ou partagez le lien d'inscription pour faire apparaître les artistes ici.</span>
            </div>
          `;
        } else {
          artistsWrap.innerHTML = sortedArtists.map((artist, idx) => {
            const totalPlays = getArtistTotalPlays(artist.id);
            const isSub = Boolean(state.subscriptions[artist.id]);
            return `
              <div class="card artist-row">
                <div class="artist-left">
                  <span class="rank-tag">#${idx + 1}</span>
                  <div style="min-width:0;">
                    <div class="artist-name">${escapeHtml(artist.name)}</div>
                    <div class="artist-meta">${escapeHtml(artist.genre)} • <strong>${artist.subscribers || 0}</strong> abonnés • <strong>${totalPlays}</strong> écoutes</div>
                  </div>
                </div>
                <button type="button" class="follow-btn ${isSub ? 'following' : ''}" onclick="toggleSubscribe('${artist.id}')">
                  ${isSub ? '✓ Abonné' : "+ S'abonner"}
                </button>
              </div>
            `;
          }).join('');
        }

        if (state.tracks.length === 0) {
          latestWrap.innerHTML = `
            <div class="empty-box" style="grid-column:1 / -1;">
              <strong>Aucun son publié pour le moment</strong>
              <span>Seuls vos sons et ceux des artistes inscrits apparaissent ici (1 000 FCFA par publication sur le ${PAYMENT_NUMBER}).</span>
            </div>
          `;
        } else {
          latestWrap.innerHTML = state.tracks.slice(0, 6).map(renderTrackCard).join('');
        }
      }

      window.selectGenreFilter = function (genre) {
        state.selectedGenre = genre;
        saveState();
        renderCatalogue();
      };

      function renderCatalogue() {
        const pillsEl = document.getElementById('catalog-genre-pills');
        const listEl = document.getElementById('catalogue-tracks-list');
        const searchVal = (document.getElementById('catalog-search').value || '').trim().toLowerCase();

        pillsEl.innerHTML = GENRES.map(g => `
          <button type="button" class="genre-pill ${state.selectedGenre === g ? 'active' : ''}" onclick="selectGenreFilter('${escapeHtml(g)}')">
            ${escapeHtml(g)}
          </button>
        `).join('');

        const filtered = state.tracks.filter(t => {
          const matchesGenre = state.selectedGenre === 'Tous' || t.genre === state.selectedGenre;
          const matchesSearch =
            !searchVal ||
            (t.title || '').toLowerCase().includes(searchVal) ||
            (t.artistName || '').toLowerCase().includes(searchVal) ||
            (t.genre || '').toLowerCase().includes(searchVal);
          return matchesGenre && matchesSearch;
        });

        if (filtered.length === 0) {
          listEl.innerHTML = `
            <div class="empty-box" style="grid-column:1 / -1;">
              <strong>Aucun son trouvé dans le catalogue</strong>
              <span>Publiez un son dans l'espace Artiste ou modifiez votre recherche.</span>
            </div>
          `;
        } else {
          listEl.innerHTML = filtered.map(renderTrackCard).join('');
        }
      }

      function renderArtistSection() {
        const myArtist = state.artists[0] || null;
        const myTracks = myArtist
          ? state.tracks.filter(t => t.artistId === myArtist.id)
          : state.tracks;

        const totalPlays = myTracks.reduce((sum, t) => sum + (t.plays || 0), 0);
        const totalDownloads = myTracks.reduce((sum, t) => sum + (t.downloads || 0), 0);
        const totalEarnings = myTracks.reduce((sum, t) => sum + (t.artistEarnings || 0), 0);

        document.getElementById('artist-stat-balance').textContent = formatFCFA(state.walletBalance);
        document.getElementById('artist-stat-plays').textContent = String(totalPlays);
        document.getElementById('artist-stat-downloads').textContent = String(totalDownloads);
        document.getElementById('artist-stat-earnings').textContent = formatFCFA(totalEarnings);

        if (myArtist) {
          const nameEl = document.getElementById('artist-stage-name');
          if (!nameEl.value) nameEl.value = myArtist.name;
          document.getElementById('artist-genre').value = myArtist.genre || 'Afrobeat / Ntcham';
          document.getElementById('artist-color').value = myArtist.color || '#009e49';
          document.getElementById('artist-bio').value = myArtist.bio || '';
        }

        const dashWrap = document.getElementById('artist-dashboard-table');
        if (myTracks.length === 0) {
          dashWrap.innerHTML = `
            <div class="empty-box">
              <strong>Aucune statistique de son disponible</strong>
              <span>Publiez votre premier son (1 000 FCFA) pour suivre ses écoutes, téléchargements et gains (50 FCFA / DL).</span>
            </div>
          `;
        } else {
          dashWrap.innerHTML = `
            <table>
              <thead>
                <tr>
                  <th>Titre</th>
                  <th>Écoutes</th>
                  <th>Téléchargements (100 F)</th>
                  <th>Gains Artiste (50 F)</th>
                  <th>Statut</th>
                </tr>
              </thead>
              <tbody>
                ${myTracks.map(t => `
                  <tr>
                    <td><strong>${escapeHtml(t.title)}</strong></td>
                    <td>${t.plays || 0}</td>
                    <td>${t.downloads || 0}</td>
                    <td style="color:var(--yellow);font-weight:700;">${formatFCFA(t.artistEarnings || 0)}</td>
                    <td><span class="badge-perm">${escapeHtml(t.status || 'Définitif à vie')}</span></td>
                  </tr>
                `).join('')}
              </tbody>
            </table>
          `;
        }
      }

      function renderArchives() {
        const artistTotal = state.tracks.reduce((sum, t) => sum + (t.artistEarnings || 0), 0);

        document.getElementById('archive-stat-count').textContent = String(state.tracks.length);
        document.getElementById('archive-stat-platform').textContent = formatFCFA(state.platformRevenue);
        document.getElementById('archive-stat-artists').textContent = formatFCFA(artistTotal);

        const wrap = document.getElementById('archives-table-wrap');
        if (state.tracks.length === 0) {
          wrap.innerHTML = `
            <div class="empty-box">
              <strong>Archives vides</strong>
              <span>Chaque son publié à 1 000 FCFA sur le ${PAYMENT_NUMBER} est archivé ici définitivement.</span>
            </div>
          `;
          return;
        }

        wrap.innerHTML = `
          <table>
            <thead>
              <tr>
                <th>Pochette</th>
                <th>Titre & Artiste</th>
                <th>Fichier Audio</th>
                <th>Lien</th>
                <th>Conservation</th>
                <th>Date</th>
              </tr>
            </thead>
            <tbody>
              ${state.tracks.map(t => `
                <tr>
                  <td><div class="song-cover-wrap" style="width:38px;height:38px;">${renderCoverImg(t, 38)}</div></td>
                  <td>
                    <div><strong>${escapeHtml(t.title)}</strong></div>
                    <div style="font-size:11px;color:var(--muted);">${escapeHtml(t.artistName)}</div>
                  </td>
                  <td>${escapeHtml(t.audioFileName || 'audio')}</td>
                  <td>${t.externalLink ? `<a href="${escapeHtml(t.externalLink)}" target="_blank" rel="noopener noreferrer" style="color:#93c5fd;">Ouvrir</a>` : '<span style="color:var(--muted);">—</span>'}</td>
                  <td><span class="badge-perm">Définitif à vie</span></td>
                  <td style="font-size:11px;color:var(--muted);">${escapeHtml(t.createdAt || '')}</td>
                </tr>
              `).join('')}
            </tbody>
          </table>
        `;
      }

      function renderAll() {
        document.getElementById('header-balance').textContent = formatFCFA(state.walletBalance);
        renderPublic();
        renderCatalogue();
        renderArtistSection();
        renderArchives();
        updatePlayerUI();
      }

      window.resetAllGabMusicData = function () {
        stopDemoSynth();
        try {
          audioEl.pause();
          audioEl.removeAttribute('src');
        } catch (_) {}
        countedPlayIds.clear();
        state = createInitialState();
        localStorage.removeItem(STORAGE_KEY);
        document.querySelectorAll('.tab-btn').forEach(btn => {
          btn.classList.toggle('active', btn.dataset.tab === 'public');
        });
        document.querySelectorAll('.section').forEach(sec => {
          sec.classList.toggle('active', sec.id === 'section-public');
        });
        renderAll();
        showToast('Données GabMusic réinitialisées.');
      };

      loadState();
      renderAll();

      const params = new URLSearchParams(window.location.search);
      if (params.get('inscription') === 'artiste' || window.location.hash === '#inscription-artiste') {
        openArtistRegistration();
      }
    })();
  </script>
</body>
</html>
```
