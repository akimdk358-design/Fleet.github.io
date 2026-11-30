<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FriendsTime — Minecraft Сервер</title>
  <meta name="description" content="Приватный Minecraft сервер для друзей FriendsTime. IP: FriendsTime.aternos.me:14028 — скопируй в один клик и заходи играть!" />
  
  <!-- Иконка вкладки (блок травы Minecraft) -->
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'%3E%3Crect width='16' height='16' rx='3' fill='%2379553a'/%3E%3Cpath d='M0 0h16v6h-2v2h-2V6H9v3H7V6H4v2H2V6H0z' fill='%2359a834'/%3E%3Cpath d='M0 0h16v3H0z' fill='%236ec244'/%3E%3C/svg%3E" />

  <!-- Open Graph / Яндекс / Telegram / Discord обложка (чистый закатный пейзаж без текста) -->
  <meta property="og:type" content="website" />
  <meta property="og:title" content="FriendsTime — Minecraft Сервер" />
  <meta property="og:description" content="IP сервера: FriendsTime.aternos.me:14028. Нажми, чтобы скопировать адрес и зайти на сервер!" />
  <meta property="og:image" content="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='1200' height='630' viewBox='0 0 1200 630'%3E%3Cdefs%3E%3ClinearGradient id='sky' x1='0' y1='0' x2='0' y2='1'%3E%3Cstop offset='0%25' stop-color='%231a103c'/%3E%3Cstop offset='45%25' stop-color='%23582c6d'/%3E%3Cstop offset='78%25' stop-color='%23d95b43'/%3E%3Cstop offset='100%25' stop-color='%23f7b733'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='1200' height='630' fill='url(%23sky)'/%3E%3Crect x='510' y='210' width='180' height='180' fill='%23fff3b0' opacity='0.95'/%3E%3Crect x='490' y='190' width='220' height='220' fill='%23ffd166' opacity='0.28'/%3E%3Cpath d='M0 430 L180 290 L360 410 L540 260 L750 400 L960 270 L1200 390 L1200 630 L0 630 Z' fill='%23231942'/%3E%3Cpath d='M0 470 L240 360 L480 480 L720 350 L980 460 L1200 380 L1200 630 L0 630 Z' fill='%2317112b'/%3E%3Crect x='0' y='510' width='1200' height='120' fill='%230f1a14'/%3E%3Crect x='0' y='510' width='1200' height='14' fill='%232d5a27'/%3E%3C/svg%3E" />
  <meta name="twitter:card" content="summary_large_image" />

  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;700&display=swap" rel="stylesheet" />

  <style>
    :root {
      --bg-dark: #0c0e14;
      --card-bg: rgba(18, 22, 33, 0.86);
      --card-border: rgba(255, 255, 255, 0.1);
      --accent: #38d973;
      --accent-hover: #2ec264;
      --accent-glow: rgba(56, 217, 115, 0.28);
      --amber-bg: rgba(245, 158, 11, 0.12);
      --amber-border: rgba(245, 158, 11, 0.32);
      --amber-text: #fbbf24;
      --text-main: #f3f4f6;
      --text-muted: #9ca3af;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-dark);
      color: var(--text-main);
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
      position: relative;
      overflow-x: hidden;
    }

    /* Фоновый закатный мир Minecraft */
    .bg-scene {
      position: fixed;
      inset: 0;
      z-index: 0;
      pointer-events: none;
      background: linear-gradient(180deg, #130d2e 0%, #3b1e54 42%, #9e3d3b 76%, #d97b38 100%);
    }

    .bg-scene::after {
      content: '';
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at center, rgba(12, 14, 20, 0.25) 0%, rgba(9, 11, 16, 0.82) 100%);
    }

    /* Основная карточка */
    .card {
      position: relative;
      z-index: 1;
      width: 100%;
      max-width: 480px;
      background: var(--card-bg);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border: 1px solid var(--card-border);
      border-radius: 24px;
      overflow: hidden;
      box-shadow: 0 25px 60px rgba(0, 0, 0, 0.6), 0 0 0 1px rgba(255, 255, 255, 0.04) inset;
      animation: fadeUp 0.5s ease-out;
    }

    @keyframes fadeUp {
      from {
        opacity: 0;
        transform: translateY(16px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    /* Верхний арт-баннер без единой надписи */
    .banner {
      width: 100%;
      height: 185px;
      position: relative;
      overflow: hidden;
      border-bottom: 1px solid var(--card-border);
    }

    .banner svg {
      width: 100%;
      height: 100%;
      display: block;
      object-fit: cover;
    }

    /* Светлячки на баннере */
    .firefly {
      position: absolute;
      width: 4px;
      height: 4px;
      background: #fef08a;
      box-shadow: 0 0 8px 2px rgba(250, 204, 21, 0.8);
      border-radius: 1px;
      animation: floatFirefly 4s ease-in-out infinite;
    }

    @keyframes floatFirefly {
      0%, 100% { transform: translate(0, 0); opacity: 0.3; }
      50% { transform: translate(8px, -12px); opacity: 1; }
    }

    .content {
      padding: 26px 26px 28px;
    }

    .header {
      text-align: center;
      margin-bottom: 18px;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 12px;
      font-weight: 600;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      color: #a7f3d0;
      background: rgba(56, 217, 115, 0.12);
      border: 1px solid rgba(56, 217, 115, 0.25);
      padding: 5px 12px;
      border-radius: 999px;
      margin-bottom: 12px;
    }

    h1 {
      font-size: 28px;
      font-weight: 800;
      letter-spacing: -0.02em;
      color: #ffffff;
      margin-bottom: 6px;
    }

    .subtitle {
      font-size: 14px;
      color: var(--text-muted);
      line-height: 1.5;
    }

    /* Информационная плашка о расписании работы */
    .status-notice {
      display: flex;
      align-items: flex-start;
      gap: 11px;
      background: var(--amber-bg);
      border: 1px solid var(--amber-border);
      border-radius: 14px;
      padding: 12px 14px;
      margin-bottom: 20px;
      font-size: 13px;
      line-height: 1.45;
      color: #fde68a;
    }

    .status-dot-wrap {
      padding-top: 4px;
      flex-shrink: 0;
    }

    .status-dot {
      display: block;
      width: 9px;
      height: 9px;
      border-radius: 50%;
      background-color: var(--amber-text);
      box-shadow: 0 0 0 0 rgba(251, 191, 36, 0.7);
      animation: pulseAmber 2s infinite;
    }

    @keyframes pulseAmber {
      0% { box-shadow: 0 0 0 0 rgba(251, 191, 36, 0.65); }
      70% { box-shadow: 0 0 0 7px rgba(251, 191, 36, 0); }
      100% { box-shadow: 0 0 0 0 rgba(251, 191, 36, 0); }
    }

    /* Блок с IP-адресом */
    .ip-label {
      font-size: 12px;
      font-weight: 600;
      color: var(--text-muted);
      margin-bottom: 8px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .ip-box {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: rgba(10, 12, 18, 0.75);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 14px;
      padding: 14px 16px;
      margin-bottom: 14px;
      cursor: pointer;
      transition: all 0.2s ease;
      user-select: all;
    }

    .ip-box:hover {
      border-color: rgba(56, 217, 115, 0.5);
      background: rgba(15, 19, 28, 0.9);
    }

    .ip-text {
      font-family: 'JetBrains Mono', monospace;
      font-size: 15px;
      font-weight: 700;
      color: #ffffff;
      word-break: break-all;
    }

    .copy-icon-mini {
      color: var(--text-muted);
      flex-shrink: 0;
      margin-left: 10px;
      transition: color 0.2s ease;
    }

    .ip-box:hover .copy-icon-mini {
      color: var(--accent);
    }

    /* Главная кнопка копирования */
    .btn-copy {
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      background: var(--accent);
      color: #062110;
      border: none;
      border-radius: 14px;
      padding: 15px 20px;
      font-family: 'Inter', sans-serif;
      font-size: 15px;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 8px 24px var(--accent-glow);
      transition: all 0.2s ease;
    }

    .btn-copy:hover {
      background: var(--accent-hover);
      transform: translateY(-1px);
      box-shadow: 0 12px 28px rgba(56, 217, 115, 0.38);
    }

    .btn-copy:active {
      transform: translateY(0);
    }

    .btn-copy.copied {
      background: #10b981;
      color: #ffffff;
    }

    /* Мини-инструкция */
    .steps {
      margin-top: 22px;
      padding-top: 18px;
      border-top: 1px solid rgba(255, 255, 255, 0.08);
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      text-align: center;
    }

    .step {
      background: rgba(255, 255, 255, 0.03);
      border-radius: 12px;
      padding: 10px 8px;
    }

    .step-num {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 22px;
      height: 22px;
      border-radius: 6px;
      background: rgba(255, 255, 255, 0.08);
      font-size: 12px;
      font-weight: 700;
      color: #e5e7eb;
      margin-bottom: 6px;
    }

    .step-text {
      font-size: 11.5px;
      color: var(--text-muted);
      line-height: 1.35;
    }

    /* Всплывающее уведомление */
    .toast {
      position: fixed;
      bottom: 24px;
      left: 50%;
      transform: translateX(-50%) translateY(80px);
      background: #111827;
      color: #f9fafb;
      border: 1px solid rgba(56, 217, 115, 0.45);
      padding: 12px 20px;
      border-radius: 12px;
      font-size: 14px;
      font-weight: 600;
      display: flex;
      align-items: center;
      gap: 8px;
      box-shadow: 0 14px 34px rgba(0, 0, 0, 0.55);
      opacity: 0;
      pointer-events: none;
      transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
      z-index: 50;
    }

    .toast.show {
      transform: translateX(-50%) translateY(0);
      opacity: 1;
    }

    @media (max-width: 420px) {
      .content {
        padding: 22px 18px 24px;
      }
      .ip-text {
        font-size: 13.5px;
      }
      .steps {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>

  <div class="bg-scene"></div>

  <main class="card">
    <!-- Чистый пейзаж Minecraft с шейдерами и домиком без единой надписи -->
    <div class="banner">
      <svg viewBox="0 0 600 220" preserveAspectRatio="xMidYMid slice" xmlns="http://www.w3.org/2000/svg">
        <defs>
          <linearGradient id="sunsetGrad" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0%" stop-color="#1b1145"/>
            <stop offset="45%" stop-color="#6b2d6c"/>
            <stop offset="78%" stop-color="#e06043"/>
            <stop offset="100%" stop-color="#f9c74f"/>
          </linearGradient>
          <radialGradient id="sunHalo" cx="50%" cy="50%" r="50%">
            <stop offset="0%" stop-color="#fff3b0" stop-opacity="0.65"/>
            <stop offset="100%" stop-color="#f9c74f" stop-opacity="0"/>
          </radialGradient>
        </defs>

        <!-- Небо -->
        <rect width="600" height="220" fill="url(#sunsetGrad)"/>

        <!-- Звёзды -->
        <rect x="65" y="24" width="3" height="3" fill="#ffffff" opacity="0.7"/>
        <rect x="140" y="42" width="2" height="2" fill="#ffffff" opacity="0.5"/>
        <rect x="460" y="28" width="3" height="3" fill="#ffffff" opacity="0.75"/>
        <rect x="520" y="54" width="2" height="2" fill="#ffffff" opacity="0.6"/>
        <rect x="230" y="18" width="2" height="2" fill="#ffffff" opacity="0.5"/>

        <!-- Квадратное солнце Minecraft и свечение -->
        <circle cx="300" cy="112" r="95" fill="url(#sunHalo)"/>
        <rect x="268" y="80" width="64" height="64" fill="#fff8d6"/>

        <!-- Облака в стиле Minecraft -->
        <g fill="#ffd6a5" opacity="0.35">
          <rect x="55" y="58" width="76" height="12"/>
          <rect x="75" y="48" width="42" height="10"/>
          <rect x="435" y="64" width="90" height="12"/>
          <rect x="455" y="54" width="48" height="10"/>
        </g>

        <!-- Дальние горы -->
        <path d="M0 155 L75 102 L150 145 L235 95 L325 148 L415 92 L505 142 L600 105 L600 220 L0 220 Z" fill="#2b1d4e"/>
        <!-- Ближние горы -->
        <path d="M0 172 L110 128 L215 170 L345 122 L465 168 L600 132 L600 220 L0 220 Z" fill="#1c1436"/>

        <!-- Ели слева -->
        <g fill="#122620">
          <polygon points="58,132 42,162 74,162"/>
          <polygon points="58,148 36,182 80,182"/>
          <rect x="54" y="182" width="8" height="14" fill="#2b1b12"/>

          <polygon points="96,144 83,168 109,168"/>
          <polygon points="96,156 79,184 113,184"/>
          <rect x="93" y="184" width="6" height="12" fill="#2b1b12"/>
        </g>

        <!-- Уютный домик справа -->
        <g>
          <!-- Стены -->
          <rect x="440" y="150" width="58" height="36" fill="#5c3a21"/>
          <rect x="440" y="150" width="6" height="36" fill="#3d2514"/>
          <rect x="492" y="150" width="6" height="36" fill="#3d2514"/>
          <!-- Крыша ступеньками -->
          <polygon points="432,150 469,124 506,150" fill="#7f4f24"/>
          <polygon points="436,150 469,128 502,150" fill="#936639"/>
          <!-- Светящиеся окна -->
          <rect x="451" y="160" width="12" height="12" fill="#ffd166"/>
          <rect x="475" y="160" width="12" height="12" fill="#ffd166"/>
          <!-- Фонарь у входа -->
          <rect x="426" y="164" width="3" height="22" fill="#3d2514"/>
          <rect x="424" y="162" width="7" height="7" fill="#ffbe0b"/>
        </g>

        <!-- Блоки земли и травы на переднем плане -->
        <rect x="0" y="186" width="600" height="34" fill="#593d2b"/>
        <rect x="0" y="186" width="600" height="8" fill="#4c9a2a"/>
        <rect x="0" y="186" width="600" height="3" fill="#68be3b"/>
      </svg>

      <!-- Анимированные светлячки -->
      <span class="firefly" style="top: 62%; left: 26%; animation-delay: 0s;"></span>
      <span class="firefly" style="top: 54%; left: 68%; animation-delay: 1.4s;"></span>
      <span class="firefly" style="top: 70%; left: 82%; animation-delay: 2.3s;"></span>
    </div>

    <div class="content">
      <div class="header">
        <div class="badge">Minecraft Java &amp; Bedrock</div>
        <h1>FriendsTime</h1>
        <p class="subtitle">Уютное выживание с друзьями. Скопируй IP ниже и заходи в игру!</p>
      </div>

      <!-- Уведомление, что сервер работает не постоянно -->
      <div class="status-notice">
        <div class="status-dot-wrap">
          <span class="status-dot"></span>
        </div>
        <div>
          <strong>Сервер работает не всегда:</strong> он размещён на Aternos и запускается, когда мы собираемся играть. Если сервер оффлайн — напиши в чат, чтобы его включили!
        </div>
      </div>

      <div class="ip-label">
        <span>АДРЕС СЕРВЕРА (IP)</span>
        <span>Нажми для копирования</span>
      </div>

      <div class="ip-box" id="ipBox" title="Нажми, чтобы скопировать IP">
        <span class="ip-text" id="serverIp">FriendsTime.aternos.me:14028</span>
        <svg class="copy-icon-mini" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect>
          <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path>
        </svg>
      </div>

      <button class="btn-copy" id="copyBtn" type="button">
        <svg id="btnIcon" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
          <rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect>
          <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path>
        </svg>
        <span id="btnText">Скопировать IP</span>
      </button>

      <div class="steps">
        <div class="step">
          <div class="step-num">1</div>
          <div class="step-text">Скопируй адрес выше</div>
        </div>
        <div class="step">
          <div class="step-num">2</div>
          <div class="step-text">Открой Сетевую игру</div>
        </div>
        <div class="step">
          <div class="step-num">3</div>
          <div class="step-text">Вставь IP и заходи</div>
        </div>
      </div>
    </div>
  </main>

  <div class="toast" id="toast">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#38d973" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
      <polyline points="20 6 9 17 4 12"></polyline>
    </svg>
    <span>IP скопирован в буфер обмена!</span>
  </div>

  <script>
    const ipAddress = 'FriendsTime.aternos.me:14028';
    const copyBtn = document.getElementById('copyBtn');
    const ipBox = document.getElementById('ipBox');
    const btnText = document.getElementById('btnText');
    const btnIcon = document.getElementById('btnIcon');
    const toast = document.getElementById('toast');

    let resetTimer;

    function copyServerIp() {
      if (navigator.clipboard && window.isSecureContext) {
        navigator.clipboard.writeText(ipAddress).then(showCopiedState).catch(fallbackCopy);
      } else {
        fallbackCopy();
      }
    }

    function fallbackCopy() {
      const textarea = document.createElement('textarea');
      textarea.value = ipAddress;
      textarea.style.position = 'fixed';
      textarea.style.opacity = '0';
      document.body.appendChild(textarea);
      textarea.focus();
      textarea.select();
      try {
        document.execCommand('copy');
        showCopiedState();
      } catch (err) {
        console.error('Ошибка копирования:', err);
      }
      document.body.removeChild(textarea);
    }

    function showCopiedState() {
      clearTimeout(resetTimer);
      copyBtn.classList.add('copied');
      btnText.textContent = 'Скопировано!';
      btnIcon.innerHTML = '<polyline points="20 6 9 17 4 12"></polyline>';
      toast.classList.add('show');

      resetTimer = setTimeout(() => {
        copyBtn.classList.remove('copied');
        btnText.textContent = 'Скопировать IP';
        btnIcon.innerHTML = '<rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path>';
        toast.classList.remove('show');
      }, 2500);
    }

    copyBtn.addEventListener('click', copyServerIp);
    ipBox.addEventListener('click', copyServerIp);
  </script>
</body>
</html>
