<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Moja Zdjęciowa Społeczność</title>
  <script src="https://accounts.google.com/gsi/client" async defer></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif; }
    body { background: var(--bg-main, #ffffff); color: #111111; transition: background 0.25s ease; }
    button, a, input, select, textarea { touch-action: manipulation; }
    button, a, select { cursor: pointer; }
    input[type="text"], input[type="password"], input[type="email"], input[type="number"], input[type="file"], input[type="date"], input[type="time"], input[type="range"], textarea { cursor: text; }

    /* Ekran logowania */
    .screen { min-height: 100vh; display: flex; align-items: center; justify-content: center; padding: 20px; background: #f7f7f7; }
    .box { width: 100%; max-width: 430px; background: #fff; border-radius: 24px; padding: 30px 26px; box-shadow: 0 10px 30px rgba(0,0,0,0.08); text-align: center; }
    .auth-logo { width: 48px; height: 48px; border-radius: 50%; background: #e60023; color: #fff; font-size: 24px; font-weight: bold; display: inline-flex; align-items: center; justify-content: center; margin-bottom: 12px; }
    .box h1 { color: #111111; font-size: 22px; margin-bottom: 6px; }
    .box p { color: #767676; font-size: 14px; margin-bottom: 18px; }

    .tabs { display: flex; gap: 8px; margin-bottom: 16px; }
    .tab { flex: 1; padding: 11px; border: none; background: #efefef; color: #111; border-radius: 999px; font-weight: 600; font-size: 14px; }
    .tab.active { background: #111111; color: #fff; }

    input[type="text"], input[type="password"], input[type="email"], input[type="number"], input[type="file"], input[type="date"], input[type="time"], select, textarea {
      width: 100%; padding: 12px 14px; margin-bottom: 12px; border: 1px solid #cdcdcd; border-radius: 16px; font-size: 15px; background: #fff; color: #111; outline: none;
    }
    textarea { min-height: 92px; resize: vertical; }
    input:focus, textarea:focus { border-color: #111; }
    .field-label { display: block; text-align: left; font-size: 12px; font-weight: 700; color: #334155; margin-bottom: 4px; }
    .btn { width: 100%; padding: 13px; background: #e60023; color: #fff; border: none; border-radius: 999px; font-size: 15px; font-weight: 700; }
    .btn:hover { background: #ad081b; }
    .err { color: #cc0000; background: #ffeaea; padding: 8px 12px; border-radius: 12px; font-size: 13px; margin-bottom: 12px; display: none; }
    .auth-divider { margin: 14px 0 10px; font-size: 12px; color: #767676; font-weight: 600; }

    /* Animacja urodzinowa 5s */
    .birthday-overlay {
      position: fixed; inset: 0; z-index: 95; display: none; align-items: center; justify-content: center; flex-direction: column;
      background: radial-gradient(circle at 50% 35%, rgba(125, 211, 252, 0.94), rgba(14, 165, 233, 0.9) 55%, rgba(15, 23, 42, 0.88) 100%);
      color: #ffffff; text-align: center; padding: 24px; overflow: hidden;
    }
    .birthday-balloon { font-size: 92px; animation: balloonFloat 2.4s ease-in-out infinite alternate; filter: drop-shadow(0 14px 24px rgba(0,0,0,0.25)); margin-bottom: 14px; }
    @keyframes balloonFloat { 0% { transform: translateY(24px) rotate(-5deg) scale(0.95); } 100% { transform: translateY(-28px) rotate(6deg) scale(1.06); } }
    .birthday-title { font-size: 34px; font-weight: 900; line-height: 1.25; text-shadow: 0 6px 22px rgba(0,0,0,0.3); max-width: 680px; }
    .birthday-sub { margin-top: 10px; font-size: 15px; opacity: 0.95; font-weight: 600; }

    /* Układ główny */
    .app-shell { display: flex; min-height: 100vh; }
    .sidebar { width: 72px; background: rgba(255,255,255,0.94); border-right: 1px solid #efefef; display: flex; flex-direction: column; align-items: center; padding: 14px 0; position: fixed; top: 0; left: 0; bottom: 0; z-index: 40; gap: 6px; }
    .side-logo { width: 44px; height: 44px; border-radius: 50%; background: #e60023; color: #fff; border: none; font-size: 20px; font-weight: 800; display: flex; align-items: center; justify-content: center; margin-bottom: 10px; }
    .side-btn { width: 48px; height: 48px; border-radius: 14px; border: none; background: transparent; color: #111; font-size: 21px; display: flex; align-items: center; justify-content: center; transition: background 0.15s; }
    .side-btn:hover { background: #efefef; }
    .side-btn.active-nav { background: #111111; color: #fff; }
    .side-spacer { flex: 1; }

    .main-area { flex: 1; margin-left: 72px; min-width: 0; display: flex; flex-direction: column; }
    .topbar { position: sticky; top: 0; z-index: 30; background: rgba(255,255,255,0.94); backdrop-filter: blur(8px); padding: 12px 18px; display: flex; align-items: center; gap: 12px; flex-wrap: wrap; }
    .search-pill { flex: 1; min-width: 180px; display: flex; align-items: center; background: #efefef; border-radius: 999px; padding: 0 16px; height: 44px; gap: 8px; }
    .search-pill span { color: #767676; font-size: 16px; }
    .search-pill input { border: none; background: transparent; margin: 0; padding: 0; height: 100%; font-size: 15px; color: #111; width: 100%; outline: none; }
    .top-actions { display: flex; align-items: center; gap: 8px; flex-shrink: 0; }
    .mode-badge { padding: 6px 12px; border-radius: 999px; font-size: 12px; font-weight: 800; background: #bae6fd; color: #0369a1; }
    .mode-badge.kids { background: #fef08a; color: #854d0e; }
    .mode-badge.admin { background: #fee2e2; color: #991b1b; }
    .top-pill { padding: 9px 13px; border-radius: 999px; border: none; background: #efefef; color: #111; font-weight: 600; font-size: 13px; white-space: nowrap; }
    .top-avatar-btn { width: 36px; height: 36px; border-radius: 50%; border: none; background: #efefef; color: #111; font-weight: 700; font-size: 14px; display: inline-flex; align-items: center; justify-content: center; overflow: hidden; padding: 0; }
    .top-avatar-btn img { width: 100%; height: 100%; object-fit: cover; }

    main { padding: 8px 18px 60px; }

    /* Motywy / Tapety */
    .theme-bar { background: rgba(255,255,255,0.92); border: 1px solid #ececec; border-radius: 18px; padding: 12px 14px; margin-bottom: 16px; max-width: 920px; }
    .theme-bar-title { font-size: 13px; font-weight: 800; margin-bottom: 10px; color: #111; }
    .theme-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 10px; }
    .theme-card { border: 2px solid transparent; border-radius: 14px; padding: 10px; text-align: left; background: #f8fafc; }
    .theme-card.active { border-color: #111111; }
    .theme-preview { height: 54px; border-radius: 10px; margin-bottom: 6px; background-size: cover; background-position: center; }
    .theme-name { font-size: 12px; font-weight: 800; color: #111; }

    /* Awatary */
    .avatar { width: 28px; height: 28px; border-radius: 50%; object-fit: cover; background: #efefef; display: inline-flex; align-items: center; justify-content: center; font-weight: 700; color: #111; font-size: 12px; vertical-align: middle; margin-right: 6px; }
    .avatar-lg { width: 88px; height: 88px; border-radius: 50%; object-fit: cover; background: #efefef; display: flex; align-items: center; justify-content: center; font-weight: 700; color: #111; font-size: 32px; margin: 0 auto 10px; }

    /* Siatka Masonry */
    .masonry-grid { column-count: 4; column-gap: 16px; }
    @media (max-width: 1100px) { .masonry-grid { column-count: 3; } }
    @media (max-width: 780px) { .masonry-grid { column-count: 2; } }
    @media (max-width: 480px) { .masonry-grid { column-count: 1; } }

    .pin-card { break-inside: avoid; margin-bottom: 20px; background: #fff; border-radius: 16px; overflow: hidden; position: relative; border: 1px solid #f1f1f1; padding: 6px; }
    .pin-media { position: relative; border-radius: 14px; overflow: hidden; background: #f5f5f5; }
    .pin-media img, .pin-media video { width: 100%; display: block; object-fit: cover; max-height: 460px; }
    .pin-text-card { min-height: 210px; padding: 24px 18px; display: flex; align-items: center; justify-content: center; text-align: center; font-size: 20px; font-weight: 800; line-height: 1.35; color: #ffffff; word-break: break-word; }
    .pin-body { padding: 8px 4px 4px; }
    .pin-title { font-weight: 700; font-size: 14px; color: #111; margin-bottom: 6px; line-height: 1.3; }
    .author { font-weight: 600; color: #111; background: none; border: none; font-size: 12px; display: inline-flex; align-items: center; text-align: left; }
    .pill-btn { padding: 5px 10px; border-radius: 999px; border: none; background: #efefef; color: #111; font-size: 11px; font-weight: 600; }
    .pill-btn.primary { background: #e60023; color: #fff; }
    .comment-form { display: flex; gap: 6px; margin-top: 6px; flex-wrap: wrap; }
    .comment-form input { margin: 0; padding: 8px 12px; font-size: 13px; border-radius: 999px; border: 1px solid #ddd; flex: 1; min-width: 140px; }
    .comment-send { padding: 8px 14px; border-radius: 999px; border: none; background: #111; color: #fff; font-weight: 600; font-size: 12px; }

    /* Gry, Kółko i krzyżyk, Zagadki */
    .game-panel { background: #fff; border-radius: 24px; padding: 24px 20px; border: 1px solid #efefef; max-width: 820px; margin-bottom: 16px; }
    .ttt-board { display: grid; grid-template-columns: repeat(3, 88px); gap: 8px; justify-content: center; margin: 14px auto; }
    .ttt-cell { width: 88px; height: 88px; border-radius: 16px; border: 2px solid #cbd5e1; background: #f8fafc; font-size: 34px; font-weight: 900; color: #111; }
    .riddle-box { background: #fafafa; border: 1px solid #efefef; border-radius: 18px; padding: 16px; margin-bottom: 12px; text-align: left; }
    .riddle-feedback { margin-top: 8px; font-size: 13px; font-weight: 700; }

    .empty { background: #f9f9f9; padding: 36px 20px; border-radius: 20px; text-align: center; color: #767676; }
    .panel { background: #fff; border-radius: 20px; padding: 20px; margin-bottom: 16px; border: 1px solid #efefef; max-width: 920px; }
    .panel h2 { font-size: 18px; margin-bottom: 12px; color: #111; }
    .form-2col { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    @media (max-width: 560px) { .form-2col { grid-template-columns: 1fr; } }

    .event-card { border: 1px solid #efefef; background: #fafafa; border-radius: 16px; padding: 12px 14px; margin-bottom: 10px; display: flex; justify-content: space-between; align-items: flex-start; gap: 10px; flex-wrap: wrap; }
    .ai-messages, .messages-box { height: 340px; overflow-y: auto; background: #f7f7f7; border-radius: 16px; padding: 12px; margin-bottom: 12px; display: flex; flex-direction: column; gap: 8px; }
    .ai-msg, .msg { padding: 10px 14px; border-radius: 16px; font-size: 13px; line-height: 1.45; max-width: 88%; white-space: pre-line; background: #fff; color: #111; align-self: flex-start; }
    .ai-msg.user, .msg.mine { background: #111111; color: #fff; align-self: flex-end; }
    .msg img, .msg video, .msg audio { max-width: 240px; width: 100%; border-radius: 12px; margin-top: 6px; display: block; }
    .ai-section-label { font-size: 12px; font-weight: 800; color: #334155; margin: 10px 0 6px; }
    .ai-chips { display: flex; flex-wrap: wrap; gap: 7px; margin-bottom: 12px; }
    .ai-chip { padding: 8px 13px; border-radius: 999px; border: none; background: #efefef; font-size: 12px; font-weight: 600; color: #111; }
    .ai-chip.fairy { background: #fef08a; color: #854d0e; }
    .ai-chip.community { background: #e0f2fe; color: #0369a1; }
    .chat-layout { display: grid; grid-template-columns: 220px 1fr; gap: 14px; }
    @media (max-width: 600px) { .chat-layout { grid-template-columns: 1fr; } }
    .chat-list-item { padding: 10px 12px; border-radius: 14px; background: #f7f7f7; border: none; margin-bottom: 6px; font-size: 13px; font-weight: 600; display: block; width: 100%; text-align: left; }
    .chat-list-item.active { background: #111; color: #fff; }
    .voice-banner { background: #dcfce7; color: #166534; padding: 10px 14px; border-radius: 14px; font-size: 13px; margin-bottom: 12px; display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
    .inapp-toast { background: #efefef; color: #111; padding: 10px 14px; border-radius: 14px; font-size: 13px; margin-bottom: 12px; font-weight: 600; }

    /* Modale */
    .modal { position: fixed; inset: 0; background: rgba(0,0,0,0.55); display: none; align-items: center; justify-content: center; padding: 16px; z-index: 70; }
    .modal-box { background: #fff; width: 100%; max-width: 460px; border-radius: 24px; padding: 24px; max-height: 90vh; overflow-y: auto; position: relative; }
    .color-row { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 12px; }
    .color-dot { width: 32px; height: 32px; border-radius: 50%; border: 3px solid transparent; }
    .color-dot.selected { border-color: #111111; transform: scale(1.1); }
  </style>
</head>
<body>

  <div id="birthdayOverlay" class="birthday-overlay">
    <div class="birthday-balloon">🎈</div>
    <div class="birthday-title">Wszystkiego najlepszego z okazji urodzin!</div>
    <div id="birthdayUserLabel" class="birthday-sub"></div>
  </div>

  <!-- Ekran logowania / rejestracji -->
  <div id="authView" class="screen">
    <div class="box">
      <div class="auth-logo">P</div>
      <h1>Moja Zdjęciowa Społeczność</h1>
      <p>Logowanie przez nazwę użytkownika lub e-mail oraz konto Google.</p>

      <div class="tabs">
        <button type="button" id="tabReg" class="tab active" onclick="pokazAuth('reg')">Utwórz konto</button>
        <button type="button" id="tabLog" class="tab" onclick="pokazAuth('log')">Zaloguj się</button>
      </div>

      <div id="panelReg">
        <div class="form-2col">
          <input type="text" id="regImie" placeholder="Imię..." />
          <input type="text" id="regNazwisko" placeholder="Nazwisko..." />
        </div>
        <label class="field-label" for="regUsername">Nazwa użytkownika (wymagana)</label>
        <input type="text" id="regUsername" placeholder="np. michal_kowalski" />
        <label class="field-label" for="regEmail">Adres e-mail (wymagany)</label>
        <input type="email" id="regEmail" placeholder="twoj@email.pl" />
        <label class="field-label" for="regDataUrodzenia">Data urodzenia (wymagana)</label>
        <input type="date" id="regDataUrodzenia" />
        <input type="password" id="regPass" placeholder="Wpisz hasło..." />
        <div id="regErr" class="err"></div>
        <button type="button" class="btn" onclick="utworzKonto()">Utwórz konto</button>
      </div>

      <div id="panelLog" style="display:none;">
        <label class="field-label" for="logLogin">Nazwa użytkownika lub e-mail</label>
        <input type="text" id="logLogin" placeholder="np. michal_kowalski lub twoj@email.pl" />
        <label class="field-label" for="logPass">Hasło</label>
        <input type="password" id="logPass" placeholder="Hasło..." />
        <div id="logErr" class="err"></div>
        <button type="button" class="btn" onclick="zalogujSie()">Zaloguj się</button>
      </div>

      <div class="auth-divider">lub</div>
      <div id="googleBtnWrap" style="display:flex; justify-content:center; min-height:44px;"></div>
      <div id="googleErr" class="err" style="margin-top:10px;"></div>
    </div>
  </div>

  <!-- Modal: TYLKO przy pierwszym logowaniu przez Google -->
  <div id="googleFirstLoginModal" class="modal">
    <div class="modal-box">
      <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
        <strong>Pierwsze logowanie przez Google</strong>
        <button type="button" class="top-pill" onclick="wyloguj()">✕</button>
      </div>
      <p id="googleFirstInfo" style="font-size:13px; color:#555; margin-bottom:12px;">
        Uzupełnij nazwę użytkownika i datę urodzenia, aby przejść do ekranu głównego.
      </p>
      <label class="field-label" for="gFirstUsername">Nazwa użytkownika</label>
      <input type="text" id="gFirstUsername" placeholder="np. michal_kowalski" />
      <label class="field-label" for="gFirstBirth">Data urodzenia</label>
      <input type="date" id="gFirstBirth" />
      <div id="gFirstErr" class="err"></div>
      <button type="button" class="btn" onclick="zapiszPierwszeLogowanieGoogle()">Dalej do ekranu głównego</button>
    </div>
  </div>

  <!-- Aplikacja główna -->
  <div id="appView" class="app-shell" style="display:none;">
    <aside class="sidebar">
      <button type="button" class="side-logo" onclick="zmienZakladke('glowna')" title="Strona główna">P</button>
      <button type="button" id="navGlowna" class="side-btn active-nav" onclick="zmienZakladke('glowna')" title="Posty">🏠</button>
      <button type="button" id="navGry" class="side-btn" onclick="zmienZakladke('gry')" title="Gry, Kółko i krzyżyk, Zagadki">🎮</button>
      <button type="button" id="navKalendarz" class="side-btn" onclick="zmienZakladke('kalendarz')" title="Kalendarz">📅</button>
      <button type="button" class="side-btn" onclick="otworzModal()" title="Dodaj post">➕</button>
      <button type="button" id="navZnajomi" class="side-btn" onclick="zmienZakladke('znajomi')" title="Znajomi i powiadomienia">🔔</button>
      <button type="button" id="navCzat" class="side-btn" onclick="zmienZakladke('czat')" title="Czat">💬</button>
      <button type="button" id="navAi" class="side-btn" onclick="zmienZakladke('ai')" title="Chmurka AI i pomoc społeczności">☁️</button>
      <button type="button" id="navAdmin" class="side-btn" style="display:none;" onclick="zmienZakladke('admin')" title="Panel Administratora">🛡️</button>
      <div class="side-spacer"></div>
      <button type="button" id="navProfil" class="side-btn" onclick="otworzMojProfil()" title="Profil i ustawienia">⚙️</button>
    </aside>

    <div class="main-area">
      <header class="topbar">
        <div class="search-pill">
          <span>🔍</span>
          <input type="text" id="searchInput" value="" oninput="szukajPostow(this.value)" placeholder="Wyszukaj po imieniu, nazwisku lub postach..." />
        </div>
        <div class="top-actions">
          <span id="trybBadge" class="mode-badge">Tryb</span>
          <button type="button" id="mojProfilBtn" class="top-avatar-btn" onclick="otworzMojProfil()" title="Mój profil">U</button>
          <button type="button" class="top-pill" onclick="wyloguj()">Wyloguj</button>
        </div>
      </header>
      <main id="tresc"></main>
    </div>
  </div>

  <!-- Modal: Nowy post -->
  <div id="postModal" class="modal">
    <div class="modal-box">
      <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:14px;">
        <strong>Nowy post</strong>
        <button type="button" class="top-pill" onclick="zamknijModal()">✕</button>
      </div>

      <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">Rodzaj posta:</label>
      <select id="postTyp" onchange="zmienTypPostu(this.value)">
        <option value="image">Zdjęcie</option>
        <option value="video">Filmik</option>
        <option value="text">Post z napisem</option>
      </select>

      <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">Przeznaczenie wiekowe:</label>
      <select id="postWiek">
        <option value="kids">Dla dzieci (widoczne także w trybie Kids)</option>
        <option value="adults">Dla dorosłych (tylko 18+ / Admin)</option>
      </select>

      <input type="text" id="postNazwa" placeholder="Opis / tytuł (niewymagany)..." />

      <div id="poleZdjecia">
        <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">Zdjęcie:</label>
        <input type="file" id="postPl
