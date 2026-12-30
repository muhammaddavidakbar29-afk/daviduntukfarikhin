# <!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Pesan</title>
  <meta name="description" content="Sebuah pesan spesial untukmu.">
  <meta property="og:title" content="Pesan">
  <meta property="og:description" content="Buka untuk melihat isi pesan.">
  <meta property="og:type" content="website">
  <style>
    /* =========================================
       RESET & VARIABEL TEMA
       ========================================= */
    :root {
      --bg-top: #070b1a;
      --bg-mid: #111c3a;
      --bg-bottom: #1a2442;
      --gold: #ffd166;
      --gold-light: #fff0b3;
      --coral: #ff6b6b;
      --pink: #ff4d8d;
      --magenta: #d6246d;
      --glass-bg: rgba(17, 28, 58, 0.78);
      --glass-border: rgba(255, 255, 255, 0.18);
      --text-main: #f8fafc;
      --text-muted: #cbd5e1;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      font-family: system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
      background: linear-gradient(180deg, var(--bg-top) 0%, var(--bg-mid) 56%, var(--bg-bottom) 100%);
      color: var(--text-main);
      user-select: none;
    }

    /* =========================================
       CANVAS & LATAR LANGIT MALAM
       ========================================= */
    #skyCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
      cursor: crosshair;
      display: block;
    }

    .moon {
      position: fixed;
      top: clamp(26px, 7vh, 62px);
      left: clamp(20px, 8vw, 88px);
      width: clamp(50px, 8vw, 80px);
      height: clamp(50px, 8vw, 80px);
      border-radius: 50%;
      box-shadow: -14px 10px 0 0 #fff6cc, -18px 12px 32px rgba(255, 240, 179, 0.45);
      transform: rotate(-18deg);
      z-index: 2;
      pointer-events: none;
      opacity: 0.92;
      animation: moonGlow 5s ease-in-out infinite alternate;
    }

    @keyframes moonGlow {
      from { filter: drop-shadow(0 0 12px rgba(255, 240, 179, 0.35)); }
      to   { filter: drop-shadow(0 0 26px rgba(255, 240, 179, 0.72)); }
    }

    .horizon-glow {
      position: fixed;
      bottom: -80px;
      left: 50%;
      transform: translateX(-50%);
      width: 140vw;
      height: 210px;
      background: radial-gradient(ellipse at center, rgba(214, 36, 109, 0.22) 0%, rgba(17, 28, 58, 0.65) 55%, rgba(7, 11, 26, 0) 75%);
      z-index: 2;
      pointer-events: none;
    }

    /* =========================================
       KONTROL ATAS & TOMBOL NYALAKAN PETASAN
       ========================================= */
    .top-controls {
      position: fixed;
      top: 16px;
      right: 16px;
      display: flex;
      gap: 10px;
      z-index: 45;
    }

    .icon-btn {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 10px 14px;
      border-radius: 999px;
      border: 1px solid var(--glass-border);
      background: var(--glass-bg);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      color: var(--text-main);
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.28);
      transition: transform 0.2s ease, background 0.2s ease, border-color 0.2s ease;
    }

    .icon-btn:hover {
      transform: translateY(-2px);
      background: rgba(30, 41, 90, 0.88);
      border-color: rgba(255, 209, 102, 0.55);
    }

    .icon-btn:active {
      transform: scale(0.95);
    }

    .icon-btn svg {
      width: 16px;
      height: 16px;
      flex-shrink: 0;
    }

    .icon-btn.muted {
      color: #94a3b8;
    }

    .sky-hint {
      position: fixed;
      top: 20px;
      left: 50%;
      transform: translateX(-50%);
      font-size: 12px;
      letter-spacing: 0.3px;
      color: rgba(248, 250, 252, 0.82);
      background: rgba(7, 11, 26, 0.5);
      border: 1px solid rgba(255, 255, 255, 0.14);
      padding: 6px 14px;
      border-radius: 999px;
      z-index: 20;
      pointer-events: none;
      backdrop-filter: blur(6px);
      white-space: nowrap;
    }

    /* Bar tombol Nyalakan Petasan yang selalu terlihat */
    .firework-bar {
      position: fixed;
      bottom: clamp(18px, 4.5vh, 34px);
      left: 50%;
      transform: translateX(-50%);
      z-index: 45;
      display: flex;
      justify-content: center;
      pointer-events: auto;
    }

    .firework-btn {
      display: inline-flex;
      align-items: center;
      gap: 9px;
      padding: 13px 26px;
      border-radius: 999px;
      border: 1.5px solid rgba(255, 240, 179, 0.72);
      background: linear-gradient(135deg, #ffd166 0%, #ff9f43 48%, #ff6b6b 100%);
      color: #1f1305;
      font-size: 15px;
      font-weight: 800;
      letter-spacing: 0.2px;
      cursor: pointer;
      box-shadow:
        0 10px 28px rgba(255, 107, 107, 0.42),
        0 0 22px rgba(255, 209, 102, 0.38),
        inset 0 1px 0 rgba(255, 255, 255, 0.65);
      transition: transform 0.18s ease, box-shadow 0.2s ease, filter 0.2s ease;
      white-space: nowrap;
    }

    .firework-btn:hover {
      transform: translateY(-2px) scale(1.03);
      filter: brightness(1.06);
      box-shadow:
        0 14px 34px rgba(255, 107, 107, 0.55),
        0 0 30px rgba(255, 209, 102, 0.52);
    }

    .firework-btn:active,
    .firework-btn.pulse {
      transform: scale(0.94);
    }

    .firework-btn svg {
      width: 19px;
      height: 19px;
      flex-shrink: 0;
    }

    @media (max-width: 600px) {
      .sky-hint {
        top: 66px;
        font-size: 11px;
      }
      .btn-label {
        display: none;
      }
      .icon-btn {
        padding: 10px 11px;
      }
      .firework-btn {
        padding: 12px 22px;
        font-size: 14px;
      }
    }

    /* =========================================
       BALON MELAYANG
       ========================================= */
    #balloonsLayer {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 8;
      overflow: hidden;
    }

    .balloon {
      position: absolute;
      bottom: -140px;
      width: 52px;
      height: 64px;
      border-radius: 50% 50% 48% 48%;
      box-shadow: inset -8px -10px 16px rgba(0, 0, 0, 0.22), inset 8px 8px 14px rgba(255, 255, 255, 0.35), 0 8px 20px rgba(0, 0, 0, 0.25);
      animation: floatUp linear forwards;
      opacity: 0.94;
    }

    .balloon::before {
      content: "";
      position: absolute;
      bottom: -7px;
      left: 50%;
      transform: translateX(-50%);
      border-left: 6px solid transparent;
      border-right: 6px solid transparent;
      border-bottom: 8px solid currentColor;
    }

    .balloon::after {
      content: "";
      position: absolute;
      bottom: -58px;
      left: 50%;
      width: 1.5px;
      height: 52px;
      background: rgba(255, 255, 255, 0.45);
      transform-origin: top center;
      animation: swayString 2.6s ease-in-out infinite alternate;
    }

    @keyframes floatUp {
      0% { transform: translateY(0) translateX(0) rotate(0deg); opacity: 0; }
      8% { opacity: 0.96; }
      90% { opacity: 0.92; }
      100% { transform: translateY(-130vh) translateX(var(--drift, 35px)) rotate(var(--rot, 10deg)); opacity: 0; }
    }

    @keyframes swayString {
      from { transform: rotate(-7deg); }
      to   { transform: rotate(7deg); }
    }

    /* =========================================
       PANGGUNG & KARTU GLASSMORPHISM
       ========================================= */
    .stage {
      position: fixed;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px 16px 86px;
      z-index: 15;
      pointer-events: none;
    }

    .message-card {
      position: fixed;
      top: 47%;
      left: 50%;
      width: min(92vw, 480px);
      padding: clamp(24px, 5vw, 36px) clamp(20px, 5vw, 32px);
      border-radius: 26px;
      background: linear-gradient(145deg, rgba(20, 29, 64, 0.88) 0%, rgba(44, 18, 66, 0.88) 100%);
      border: 1.5px solid rgba(255, 209, 102, 0.52);
      box-shadow:
        0 24px 60px rgba(0, 0, 0, 0.55),
        0 0 40px rgba(255, 77, 141, 0.25),
        inset 0 1px 0 rgba(255, 255, 255, 0.25);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      text-align: center;
      z-index: 30;
      pointer-events: none;
      opacity: 0;
      transform: translate(-50%, 34vh) scale(0.28);
      transition: transform 0.9s cubic-bezier(0.22, 1.28, 0.38, 1), opacity 0.55s ease;
    }

    .message-card.visible {
      opacity: 1;
      pointer-events: auto;
      transform: translate(-50%, -50%) scale(1);
    }

    .card-badge {
      display: inline-block;
      padding: 5px 14px;
      border-radius: 999px;
      background: linear-gradient(90deg, rgba(255, 209, 102, 0.22), rgba(255, 77, 141, 0.22));
      border: 1px solid rgba(255, 209, 102, 0.45);
      color: var(--gold-light);
      font-size: 12px;
      font-weight: 700;
      letter-spacing: 1px;
      text-transform: uppercase;
      margin-bottom: 14px;
    }

    .card-title {
      font-size: clamp(23px, 5.8vw, 33px);
      font-weight: 800;
      line-height: 1.25;
      margin-bottom: 14px;
      background: linear-gradient(90deg, #fff5cc 0%, #ffd166 45%, #ff85b3 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      filter: drop-shadow(0 2px 10px rgba(255, 209, 102, 0.25));
      word-wrap: break-word;
    }

    .card-divider {
      width: 68px;
      height: 3px;
      margin: 0 auto 16px;
      border-radius: 99px;
      background: linear-gradient(90deg, transparent, var(--gold), transparent);
    }

    .card-message {
      font-size: clamp(14px, 3.6vw, 16px);
      line-height: 1.7;
      color: #e2e8f0;
      margin-bottom: 24px;
      word-wrap: break-word;
    }

    .card-actions {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
    }

    .action-btn {
      padding: 11px 20px;
      border-radius: 999px;
      border: none;
      font-size: 13.5px;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 7px;
      transition: transform 0.2s ease, box-shadow 0.2s ease, filter 0.2s ease;
    }

    .action-btn:hover {
      transform: translateY(-2px);
      filter: brightness(1.08);
    }

    .action-btn:active {
      transform: scale(0.95);
    }

    .btn-primary {
      background: linear-gradient(135deg, #ff4d8d 0%, #d6246d 100%);
      color: #fff;
      box-shadow: 0 8px 22px rgba(214, 36, 109, 0.48);
    }

    .btn-secondary {
      background: rgba(255, 255, 255, 0.12);
      color: var(--gold-light);
      border: 1px solid rgba(255, 209, 102, 0.42);
    }

    /* =========================================
       KOTAK KADO 3D INTERAKTIF
       ========================================= */
    .box-wrapper {
      position: relative;
      display: flex;
      flex-direction: column;
      align-items: center;
      pointer-events: auto;
      cursor: pointer;
      transition: opacity 0.55s ease, transform 0.6s ease;
    }

    .box-wrapper.opened {
      pointer-events: none;
      transform: translateY(28vh) scale(0.68);
      opacity: 0.35;
    }

    .gift-box {
      position: relative;
      width: 156px;
      height: 142px;
      transform-origin: center bottom;
      animation: gentleFloat 3.2s ease-in-out infinite;
      transition: transform 0.25s ease;
    }

    .box-wrapper:not(.opened):hover .gift-box {
      animation: inviteWiggle 0.55s ease-in-out infinite;
    }

    .box-hint {
      margin-top: 22px;
      padding: 8px 18px;
      border-radius: 999px;
      background: rgba(255, 209, 102, 0.16);
      border: 1px solid rgba(255, 209, 102, 0.5);
      color: var(--gold-light);
      font-size: 14px;
      font-weight: 600;
      letter-spacing: 0.3px;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.25);
      animation: pulseHint 2s ease-in-out infinite;
      transition: opacity 0.3s ease, transform 0.3s ease;
    }

    .box-wrapper.opened .box-hint,
    .box-wrapper.shaking .box-hint {
      opacity: 0;
      transform: translateY(8px);
    }

    @keyframes pulseHint {
      0%, 100% { transform: translateY(0); }
      50%      { transform: translateY(-5px); }
    }

    @keyframes gentleFloat {
      0%, 100% { transform: translateY(0) rotate(0deg); }
      50%      { transform: translateY(-6px) rotate(1deg); }
    }

    @keyframes inviteWiggle {
      0%, 100% { transform: rotate(0deg) scale(1.04); }
      25%      { transform: rotate(-4deg) scale(1.05); }
      75%      { transform: rotate(4deg) scale(1.05); }
    }

    .box-wrapper.shaking .gift-box {
      animation: intenseShake 0.42s ease-in-out 2;
    }

    @keyframes intenseShake {
      0%, 100% { transform: translateX(0) rotate(0deg) scale(1.06); }
      20%      { transform: translateX(-8px) rotate(-6deg) scale(1.08); }
      40%      { transform: translateX(8px) rotate(6deg) scale(1.08); }
      60%      { transform: translateX(-7px) rotate(-5deg) scale(1.07); }
      80%      { transform: translateX(7px) rotate(5deg) scale(1.07); }
    }

    .gift-shadow {
      position: absolute;
      bottom: -14px;
      left: 50%;
      transform: translateX(-50%);
      width: 176px;
      height: 28px;
      border-radius: 50%;
      background: radial-gradient(ellipse at center, rgba(0, 0, 0, 0.55) 0%, rgba(0, 0, 0, 0) 72%);
      z-index: -1;
    }

    .gift-glow {
      position: absolute;
      top: 12px;
      left: 50%;
      transform: translateX(-50%) scale(0.2);
      width: 150px;
      height: 150px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(255, 246, 196, 0.95) 0%, rgba(255, 209, 102, 0.72) 32%, rgba(255, 77, 141, 0.35) 60%, rgba(255, 77, 141, 0) 78%);
      opacity: 0;
      z-index: 1;
      pointer-events: none;
      transition: transform 0.75s cubic-bezier(0.16, 1, 0.3, 1), opacity 0.55s ease;
    }

    .box-wrapper.opened .gift-glow {
      opacity: 1;
      transform: translateX(-50%) translateY(-48px) scale(2.4);
    }

    .box-body {
      position: absolute;
      bottom: 0;
      left: 8px;
      width: 140px;
      height: 106px;
      border-radius: 6px 6px 12px 12px;
      background: linear-gradient(135deg, #ff3e7f 0%, #c81b63 55%, #8f0f45 100%);
      box-shadow:
        inset -16px 0 24px rgba(0, 0, 0, 0.25),
        inset 10px 0 18px rgba(255, 255, 255, 0.16),
        0 10px 26px rgba(0, 0, 0, 0.38);
      z-index: 2;
      overflow: hidden;
    }

    .box-body::before {
      content: "";
      position: absolute;
      top: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 26px;
      height: 100%;
      background: linear-gradient(90deg, #b88414 0%, #ffe07d 38%, #ffd166 62%, #b88414 100%);
      box-shadow: 0 0 10px rgba(0, 0, 0, 0.25);
    }

    .box-body::after {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 12px;
      background: linear-gradient(180deg, rgba(0, 0, 0, 0.35), transparent);
    }

    .box-lid {
      position: absolute;
      top: 14px;
      left: 0;
      width: 156px;
      height: 36px;
      border-radius: 9px 9px 5px 5px;
      background: linear-gradient(135deg, #ff5490 0%, #d6246d 55%, #9c134b 100%);
      box-shadow:
        inset -14px -4px 18px rgba(0, 0, 0, 0.24),
        inset 10px 6px 14px rgba(255, 255, 255, 0.24),
        0 6px 16px rgba(0, 0, 0, 0.35);
      z-index: 4;
      transform-origin: center bottom;
      transition: transform 0.85s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.85s ease;
    }

    .box-lid::before {
      content: "";
      position: absolute;
      top: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 28px;
      height: 100%;
      background: linear-gradient(90deg, #b88414 0%, #ffe694 40%, #ffd166 65%, #b88414 100%);
      border-radius: 2px;
    }

    .box-wrapper.opened .box-lid {
      transform: translate(110px, -310px) rotate(138deg) scale(0.75);
      opacity: 0;
    }

    .bow {
      position: absolute;
      top: -28px;
      left: 50%;
      transform: translateX(-50%);
      width: 84px;
      height: 34px;
      z-index: 5;
    }

    .bow-loop {
      position: absolute;
      bottom: 0;
      width: 40px;
      height: 32px;
      border: 8px solid #ffd166;
      border-radius: 50% 50% 10% 50%;
      box-shadow: inset 0 2px 6px rgba(255, 255, 255, 0.65), 0 4px 10px rgba(0, 0, 0, 0.28);
    }

    .bow-loop.left {
      left: 2px;
      transform: rotate(22deg) skewX(-8deg);
    }

    .bow-loop.right {
      right: 2px;
      border-radius: 50% 50% 50% 10%;
      transform: rotate(-22deg) skewX(8deg);
    }

    .bow-center {
      position: absolute;
      bottom: -2px;
      left: 50%;
      transform: translateX(-50%);
      width: 22px;
      height: 20px;
      border-radius: 8px;
      background: linear-gradient(135deg, #fff0b3 0%, #ffd166 50%, #c9921a 100%);
      box-shadow: 0 3px 8px rgba(0, 0, 0, 0.35);
      z-index: 6;
    }

    .box-wrapper.opened .gift-box {
      animation: none;
    }

    /* =========================================
       NOTIFIKASI TOAST
       ========================================= */
    .toast {
      position: fixed;
      bottom: 84px;
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      padding: 11px 20px;
      border-radius: 999px;
      background: rgba(17, 28, 58, 0.94);
      border: 1px solid rgba(255, 209, 102, 0.55);
      color: var(--gold-light);
      font-size: 13.5px;
      font-weight: 600;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.45);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      opacity: 0;
      pointer-events: none;
      z-index: 80;
      transition: opacity 0.28s ease, transform 0.28s ease;
      white-space: nowrap;
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }
  </style>
</head>
<body>
  <div class="moon" aria-hidden="true"></div>
  <div class="horizon-glow" aria-hidden="true"></div>

  <!-- Canvas Langit, Bintang, Kembang Api & Konfeti -->
  <canvas id="skyCanvas"></canvas>

  <!-- Lapisan Balon -->
  <div id="balloonsLayer" aria-hidden="true"></div>

  <!-- Petunjuk Ketuk Langit -->
  <div class="sky-hint">✨ Ketuk langit di mana saja untuk kembang api</div>

  <!-- Kontrol Suara Kanan Atas -->
  <div class="top-controls">
    <button class="icon-btn muted" id="soundBtn" type="button" title="Nyalakan/Matikan Suara">
      <svg id="soundIconOff" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
        <line x1="23" y1="9" x2="17" y2="15"></line>
        <line x1="17" y1="9" x2="23" y2="15"></line>
      </svg>
      <svg id="soundIconOn" style="display:none;" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
        <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>
        <path d="M19.07 4.93a10 10 0 0 1 0 14.14"></path>
      </svg>
      <span class="btn-label" id="soundLabel">Suara: Mati</span>
    </button>
  </div>

  <!-- Kartu Pesan Glassmorphism -->
  <section class="message-card" id="messageCard" aria-live="polite">
    <div class="card-badge">✨ Pesan Spesial</div>
    <h1 class="card-title">Selamat Ulang Tahun Mas ku Tercinta</h1>
    <div class="card-divider"></div>
    <p class="card-message">Semoga sehat selalu Mas Farikhin dan diberikan panjang umur, diberikan kemudahan rezeki. Terimakasih atas tahun tahun yang kamu berikan Mas Farikhin. Sebagai adik aku bangga mempunyai mas atau kakak seperti Mas Farikhin.</p>
    <div class="card-actions">
      <button class="action-btn btn-primary" id="resetBtn" type="button">Buka Lagi</button>
      <button class="action-btn btn-secondary" id="shareBtn" type="button">Salin Link</button>
    </div>
  </section>

  <!-- Panggung Kotak Kado 3D Interaktif -->
  <main class="stage">
    <div class="box-wrapper" id="boxWrapper" role="button" tabindex="0" aria-label="Ketuk kado untuk membuka">
      <div class="gift-box">
        <div class="gift-glow"></div>
        <div class="box-lid">
          <div class="bow">
            <div class="bow-loop left"></div>
            <div class="bow-loop right"></div>
            <div class="bow-center"></div>
          </div>
        </div>
        <div class="box-body"></div>
        <div class="gift-shadow"></div>
      </div>
      <div class="box-hint">Ketuk kado untuk membuka</div>
    </div>
  </main>

  <!-- Tombol Nyalakan Petasan (Selalu Terlihat) -->
  <div class="firework-bar">
    <button class="firework-btn" id="fireworkBtn" type="button">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M12 2v4M12 18v4M4.93 4.93l2.83 2.83M16.24 16.24l2.83 2.83M2 12h4M18 12h4M4.93 19.07l2.83-2.83M16.24 7.76l2.83-2.83"/>
      </svg>
      <span>Nyalakan Petasan</span>
    </button>
  </div>

  <!-- Notifikasi Toast -->
  <div class="toast" id="toast" role="status" aria-live="polite">Link berhasil disalin</div>

  <script>
    (function () {
      'use strict';

      const canvas = document.getElementById('skyCanvas');
      const ctx = canvas.getContext('2d');
      const balloonsLayer = document.getElementById('balloonsLayer');
      const boxWrapper = document.getElementById('boxWrapper');
      const messageCard = document.getElementById('messageCard');
      const resetBtn = document.getElementById('resetBtn');
      const shareBtn = document.getElementById('shareBtn');
      const fireworkBtn = document.getElementById('fireworkBtn');
      const soundBtn = document.getElementById('soundBtn');
      const soundIconOff = document.getElementById('soundIconOff');
      const soundIconOn = document.getElementById('soundIconOn');
      const soundLabel = document.getElementById('soundLabel');
      const toastEl = document.getElementById('toast');

      let width = window.innerWidth;
      let height = window.innerHeight;
      let isOpened = false;
      let isAnimatingOpen = false;
      let soundEnabled = false;
      let audioCtx = null;
      let toastTimer = null;

      /* =========================================
         1. SALIN LINK BERSIH (TANPA QUERY / HASH)
         ========================================= */
      function showToast(text) {
        toastEl.textContent = text;
        toastEl.classList.add('show');
        if (toastTimer) clearTimeout(toastTimer);
        toastTimer = setTimeout(() => {
          toastEl.classList.remove('show');
        }, 2200);
      }

      function fallbackCopy(text) {
        const ta = document.createElement('textarea');
        ta.value = text;
        ta.setAttribute('readonly', '');
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        ta.style.left = '-9999px';
        document.body.appendChild(ta);
        ta.select();
        ta.setSelectionRange(0, text.length);
        let ok = false;
        try {
          ok = document.execCommand('copy');
        } catch (err) {
          ok = false;
        }
        document.body.removeChild(ta);
        return ok;
      }

      function copyCleanLink() {
        const cleanUrl = window.location.href.split('?')[0].split('#')[0];
        if (navigator.clipboard && typeof navigator.clipboard.writeText === 'function') {
          navigator.clipboard.writeText(cleanUrl)
            .then(() => showToast('Link berhasil disalin'))
            .catch(() => {
              showToast(fallbackCopy(cleanUrl) ? 'Link berhasil disalin' : 'Gagal menyalin link');
            });
        } else {
          showToast(fallbackCopy(cleanUrl) ? 'Link berhasil disalin' : 'Gagal menyalin link');
        }
      }

      /* =========================================
         2. WEB AUDIO API (SUARA SINTETIS MURNI)
         ========================================= */
      function initAudio() {
        if (!audioCtx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) audioCtx = new AudioCtx();
        }
        if (audioCtx && audioCtx.state === 'suspended') {
          audioCtx.resume();
        }
      }

      function toggleSound() {
        soundEnabled = !soundEnabled;
        if (soundEnabled) {
          initAudio();
          soundBtn.classList.remove('muted');
          soundIconOff.style.display = 'none';
          soundIconOn.style.display = 'block';
          soundLabel.textContent = 'Suara: Nyala';
          playPop(523.25, 0.1, 0.09);
        } else {
          soundBtn.classList.add('muted');
          soundIconOff.style.display = 'block';
          soundIconOn.style.display = 'none';
          soundLabel.textContent = 'Suara: Mati';
        }
      }

      function playLaunchWhoosh() {
        if (!soundEnabled || !audioCtx || audioCtx.state !== 'running') return;
        try {
          const now = audioCtx.currentTime;
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = 'sine';
          osc.frequency.setValueAtTime(180, now);
          osc.frequency.exponentialRampToValueAtTime(640, now + 0.24);
          gain.gain.setValueAtTime(0.001, now);
          gain.gain.linearRampToValueAtTime(0.04, now + 0.05);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.26);
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start(now);
          osc.stop(now + 0.27);
        } catch (err) {
          // Abaikan jika audio dibatasi
        }
      }

      function playPop(freq, duration, volume) {
        if (!soundEnabled || !audioCtx || audioCtx.state !== 'running') return;
        const now = audioCtx.currentTime;
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(freq, now);
        osc.frequency.exponentialRampToValueAtTime(freq * 0.45, now + duration);
        gain.gain.setValueAtTime(volume, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start(now);
        osc.stop(now + duration);
      }

      function playFireworkBoom() {
        if (!soundEnabled || !audioCtx || audioCtx.state !== 'running') return;
        try {
          const now = audioCtx.currentTime;
          const bufferSize = Math.floor(audioCtx.sampleRate * 0.28);
          const buffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
          const data = buffer.getChannelData(0);
          for (let i = 0; i < bufferSize; i++) {
            data[i] = (Math.random() * 2 - 1) * Math.pow(1 - i / bufferSize, 2.2);
          }

          const noise = audioCtx.createBufferSource();
          noise.buffer = buffer;

          const filter = audioCtx.createBiquadFilter();
          filter.type = 'lowpass';
          filter.frequency.setValueAtTime(980, now);
          filter.frequency.exponentialRampToValueAtTime(140, now + 0.26);

          const gain = audioCtx.createGain();
          gain.gain.setValueAtTime(0.14, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.28);

          noise.connect(filter);
          filter.connect(gain);
          gain.connect(audioCtx.destination);
          noise.start(now);
        } catch (err) {
          // Abaikan jika browser membatasi audio
        }
      }

      function playSoftMelody() {
        if (!soundEnabled || !audioCtx || audioCtx.state !== 'running') return;
        const notes = [
          [261.63, 0.22], [261.63, 0.16], [293.66, 0.34], [261.63, 0.34], [349.23, 0.34], [329.63, 0.56],
          [261.63, 0.22], [261.63, 0.16], [293.66, 0.34], [261.63, 0.34], [392.00, 0.34], [349.23, 0.58]
        ];
        let offset = 0.08;
        notes.forEach(([freq, dur]) => {
          const start = audioCtx.currentTime + offset;
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = 'sine';
          osc.frequency.setValueAtTime(freq, start);
          gain.gain.setValueAtTime(0.001, start);
          gain.gain.linearRampToValueAtTime(0.1, start + 0.03);
          gain.gain.exponentialRampToValueAtTime(0.001, start + dur);
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start(start);
          osc.stop(start + dur + 0.02);
          offset += dur + 0.06;
        });
      }

      soundBtn.addEventListener('click', toggleSound);

      /* =========================================
         3. ANIMASI BINTANG, KEMBANG API & KONFETI
         ========================================= */
      const COLORS = ['#ffd166', '#ff66a3', '#22d3ee', '#c084fc', '#fbbf24', '#34d399', '#ffffff'];
      let stars = [];
      let rockets = [];
      let sparks = [];
      let confetti = [];

      function resizeCanvas() {
        width = window.innerWidth;
        height = window.innerHeight;
        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        canvas.width = Math.floor(width * dpr);
        canvas.height = Math.floor(height * dpr);
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

        stars = [];
        const count = Math.min(180, Math.floor((width * height) / 7000));
        for (let i = 0; i < count; i++) {
          stars.push({
            x: Math.random() * width,
            y: Math.random() * height * 0.85,
            r: Math.random() * 1.6 + 0.4,
            baseA: Math.random() * 0.65 + 0.25,
            speed: Math.random() * 0.03 + 0.008,
            phase: Math.random() * Math.PI * 2
          });
        }
      }

      class Rocket {
        constructor(tx, ty) {
          this.x = tx + (Math.random() - 0.5) * 90;
          this.y = height + 10;
          this.tx = tx;
          this.ty = ty;
          this.color = COLORS[Math.floor(Math.random() * COLORS.length)];
          const distY = Math.max(120, this.y - ty);
          this.vy = -Math.sqrt(distY * 0.28) - (Math.random() * 2.2 + 2.2);
          this.vx = (tx - this.x) / Math.max(22, Math.abs(this.y - ty) / Math.abs(this.vy));
          this.trail = [];
          this.exploded = false;
        }
        update() {
          this.trail.push({ x: this.x, y: this.y });
          if (this.trail.length > 10) this.trail.shift();
          this.x += this.vx;
          this.y += this.vy;
          this.vy += 0.14;
          if (this.vy >= -0.8 || this.y <= this.ty) {
            this.exploded = true;
            explode(this.x, this.y, this.color);
          }
        }
        draw() {
          ctx.save();
          for (let i = 0; i < this.trail.length; i++) {
            const p = this.trail[i];
            const ratio = i / this.trail.length;
            ctx.beginPath();
            ctx.arc(p.x, p.y, ratio * 2.4 + 0.6, 0, Math.PI * 2);
            ctx.fillStyle = this.color;
            ctx.globalAlpha = ratio * 0.65;
            ctx.fill();
          }
          ctx.beginPath();
          ctx.arc(this.x, this.y, 2.8, 0, Math.PI * 2);
          ctx.fillStyle = '#ffffff';
          ctx.globalAlpha = 1;
          ctx.fill();
          ctx.restore();
        }
      }

      class Spark {
        constructor(x, y, color, speedMul) {
          this.x = x;
          this.y = y;
          this.color = Math.random() < 0.22 ? '#fff6cc' : color;
          const angle = Math.random() * Math.PI * 2;
          const speed = (Math.random() * 5.0 + 1.2) * speedMul;
          this.vx = Math.cos(angle) * speed;
          this.vy = Math.sin(angle) * speed;
          this.alpha = 1;
          this.decay = Math.random() * 0.015 + 0.009;
          this.r = Math.random() * 2.2 + 1.1;
          this.twinkle = Math.random() < 0.45;
          this.trail = [];
        }
        update() {
          this.trail.push({ x: this.x, y: this.y });
          if (this.trail.length > 5) this.trail.shift();
          this.vx *= 0.965;
          this.vy = this.vy * 0.965 + 0.068;
          this.x += this.vx;
          this.y += this.vy;
          this.alpha -= this.decay;
        }
        draw() {
          if (this.alpha <= 0) return;
          ctx.save();
          if (this.trail.length > 1) {
            ctx.beginPath();
            ctx.moveTo(this.trail[0].x, this.trail[0].y);
            ctx.lineTo(this.x, this.y);
            ctx.strokeStyle = this.color;
            ctx.lineWidth = this.r * 0.85;
            ctx.globalAlpha = Math.max(0, this.alpha * 0.45);
            ctx.stroke();
          }
          const flicker = this.twinkle && Math.random() < 0.3 ? 0.35 : 1;
          ctx.beginPath();
          ctx.arc(this.x, this.y, this.r, 0, Math.PI * 2);
          ctx.fillStyle = this.color;
          ctx.globalAlpha = Math.max(0, this.alpha * flicker);
          ctx.shadowBlur = 8;
          ctx.shadowColor = this.color;
          ctx.fill();
          ctx.restore();
        }
      }

      class ConfettiPiece {
        constructor(ox, oy) {
          this.x = ox + (Math.random() - 0.5) * 44;
          this.y = oy;
          this.vx = (Math.random() - 0.5) * 14;
          this.vy = -(Math.random() * 11 + 8);
          this.w = Math.random() * 9 + 5;
          this.h = Math.random() * 5 + 4;
          this.color = COLORS[Math.floor(Math.random() * COLORS.length)];
          this.rot = Math.random() * 360;
          this.rotSpeed = (Math.random() - 0.5) * 12;
          this.alpha = 1;
        }
        update() {
          this.vx *= 0.985;
          this.vy += 0.24;
          this.x += this.vx;
          this.y += this.vy;
          this.rot += this.rotSpeed;
          if (this.y > height - 60) this.alpha -= 0.025;
        }
        draw() {
          if (this.alpha <= 0) return;
          ctx.save();
          ctx.translate(this.x, this.y);
          ctx.rotate((this.rot * Math.PI) / 180);
          ctx.fillStyle = this.color;
          ctx.globalAlpha = Math.max(0, this.alpha);
          ctx.fillRect(-this.w / 2, -this.h / 2, this.w, this.h);
          ctx.restore();
        }
      }

      function explode(x, y, baseColor) {
        const count = Math.floor(Math.random() * 32) + 56;
        const speedMul = Math.random() * 0.35 + 0.9;
        for (let i = 0; i < count; i++) {
          sparks.push(new Spark(x, y, baseColor, speedMul));
        }
        playFireworkBoom();
      }

      function launchRocket(tx, ty, playSound) {
        const x = tx !== undefined ? tx : Math.random() * (width * 0.78) + width * 0.11;
        const y = ty !== undefined ? ty : Math.random() * (height * 0.36) + height * 0.12;
        rockets.push(new Rocket(x, y));
        if (playSound) playLaunchWhoosh();
      }

      function launchSalvo(count) {
        for (let i = 0; i < count; i++) {
          setTimeout(() => {
            launchRocket(
              Math.random() * (width * 0.82) + width * 0.09,
              Math.random() * (height * 0.36) + height * 0.1,
              true
            );
          }, i * 210);
        }
      }

      function spawnConfetti(ox, oy, count) {
        for (let i = 0; i < count; i++) {
          confetti.push(new ConfettiPiece(ox, oy));
        }
      }

      function spawnBalloons(count) {
        const palette = ['#ff4d8d', '#ffd166', '#22d3ee', '#c084fc', '#fb7185', '#34d399'];
        for (let i = 0; i < count; i++) {
          const el = document.createElement('div');
          el.className = 'balloon';
          const color = palette[i % palette.length];
          el.style.left = `${8 + Math.random() * 84}%`;
          el.style.background = `radial-gradient(circle at 32% 30%, #ffffff55 0%, ${color} 42%, ${color}cc 100%)`;
          el.style.color = color;
          el.style.animationDuration = `${6.2 + Math.random() * 3.8}s`;
          el.style.animationDelay = `${Math.random() * 0.9}s`;
          el.style.setProperty('--drift', `${(Math.random() - 0.5) * 90}px`);
          el.style.setProperty('--rot', `${(Math.random() - 0.5) * 20}deg`);
          balloonsLayer.appendChild(el);
          setTimeout(() => el.remove(), 11500);
        }
      }

      let tick = 0;
      let autoTimer = 0;

      function animate() {
        requestAnimationFrame(animate);
        tick++;
        ctx.clearRect(0, 0, width, height);

        for (let i = 0; i < stars.length; i++) {
          const s = stars[i];
          const a = s.baseA + Math.sin(tick * s.speed + s.phase) * 0.25;
          ctx.beginPath();
          ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
          ctx.fillStyle = '#fff9e6';
          ctx.globalAlpha = Math.max(0.08, Math.min(1, a));
          ctx.fill();
        }
        ctx.globalAlpha = 1;

        autoTimer++;
        const interval = isOpened ? 62 : 140;
        if (autoTimer >= interval) {
          autoTimer = 0;
          launchRocket();
          if (isOpened && Math.random() < 0.4) {
            setTimeout(() => launchRocket(), 220);
          }
        }

        for (let i = rockets.length - 1; i >= 0; i--) {
          rockets[i].update();
          rockets[i].draw();
          if (rockets[i].exploded) rockets.splice(i, 1);
        }

        for (let i = sparks.length - 1; i >= 0; i--) {
          sparks[i].update();
          sparks[i].draw();
          if (sparks[i].alpha <= 0) sparks.splice(i, 1);
        }

        for (let i = confetti.length - 1; i >= 0; i--) {
          confetti[i].update();
          confetti[i].draw();
          if (confetti[i].alpha <= 0) confetti.splice(i, 1);
        }
      }

      /* =========================================
         4. INTERAKSI KADO, PETASAN & TOMBOL
         ========================================= */
      function openBox() {
        if (isOpened || isAnimatingOpen) return;
        isAnimatingOpen = true;
        initAudio();
        boxWrapper.classList.add('shaking');

        setTimeout(() => {
          boxWrapper.classList.remove('shaking');
          boxWrapper.classList.add('opened');
          isOpened = true;
          isAnimatingOpen = false;

          const rect = boxWrapper.getBoundingClientRect();
          playPop(440, 0.14, 0.16);
          spawnConfetti(rect.left + rect.width / 2, rect.top + 48, 105);
          spawnBalloons(12);
          launchSalvo(6);
          playSoftMelody();

          setTimeout(() => {
            messageCard.classList.add('visible');
          }, 260);
        }, 720);
      }

      function resetBox() {
        messageCard.classList.remove('visible');
        setTimeout(() => {
          boxWrapper.classList.remove('opened');
          isOpened = false;
          isAnimatingOpen = false;
        }, 240);
      }

      boxWrapper.addEventListener('click', openBox);
      boxWrapper.addEventListener('keydown', (e) => {
        if (e.key === 'Enter' || e.key === ' ') {
          e.preventDefault();
          openBox();
        }
      });

      resetBtn.addEventListener('click', resetBox);
      shareBtn.addEventListener('click', copyCleanLink);

      fireworkBtn.addEventListener('click', () => {
        initAudio();
        fireworkBtn.classList.add('pulse');
        setTimeout(() => fireworkBtn.classList.remove('pulse'), 180);
        const volleyCount = Math.floor(Math.random() * 3) + 5; // 5 sampai 7 petasan
        launchSalvo(volleyCount);
      });

      canvas.addEventListener('pointerdown', (e) => {
        initAudio();
        launchRocket(e.clientX, e.clientY, true);
      });

      window.addEventListener('resize', resizeCanvas);
      window.addEventListener('load', () => {
        resizeCanvas();
        animate();
        setTimeout(() => launchRocket(width * 0.3, height * 0.28), 350);
        setTimeout(() => launchRocket(width * 0.72, height * 0.24), 850);
      });
    })();
  </script>
</body>
</html> 
