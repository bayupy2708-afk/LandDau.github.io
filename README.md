<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LandDau - Guts & Blackpowder Inspired Ticker</title>
<style>
  :root {
    --coal: rgba(13, 12, 11, .96);
    --iron: #282522;
    --brass: #b18a4a;
    --brass-light: #dfc28a;
    --blood: #8f2024;
    --parchment: #e6d8b8;
  }

  * { box-sizing: border-box; }

  html, body {
    width: 100%;
    height: 100%;
    margin: 0;
    overflow: hidden;
    background: transparent;
  }

  body {
    font-family: Georgia, "Times New Roman", serif;
  }

  .ticker {
    position: absolute;
    left: 0;
    bottom: 0;
    width: 100%;
    height: 76px;
    display: flex;
    align-items: stretch;
    overflow: hidden;
    background:
      linear-gradient(180deg, rgba(48,43,35,.98), var(--coal) 32%, rgba(8,8,8,.98));
    border-top: 2px solid var(--brass);
    border-bottom: 3px solid var(--blood);
    box-shadow: 0 -5px 22px rgba(0,0,0,.55), 0 0 14px rgba(143,32,36,.18);
  }

  /* Subtle engraved / aged-metal texture made with CSS only */
  .ticker::before {
    content: "";
    position: absolute;
    inset: 5px 0;
    pointer-events: none;
    opacity: .17;
    background: repeating-linear-gradient(
      90deg,
      transparent 0 34px,
      rgba(223,194,138,.28) 35px,
      transparent 36px 70px
    );
  }

  .live-tag {
    position: relative;
    z-index: 2;
    flex: 0 0 auto;
    min-width: 112px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 0 17px;
    color: var(--parchment);
    background: linear-gradient(135deg, #64191c, #351012);
    border-right: 1px solid var(--brass);
    box-shadow: 5px 0 15px rgba(0,0,0,.45);
    text-transform: uppercase;
  }

  .live-tag strong {
    font-size: 19px;
    letter-spacing: 3px;
    line-height: 1;
  }

  .live-tag small {
    margin-top: 5px;
    color: var(--brass-light);
    font: 9px Arial, sans-serif;
    letter-spacing: 2px;
  }

  .track-window {
    position: relative;
    z-index: 1;
    flex: 1;
    min-width: 0;
    overflow: hidden;
    display: flex;
    align-items: center;
    white-space: nowrap;
  }

  .track {
    display: inline-flex;
    align-items: center;
    width: max-content;
    will-change: transform;
    animation: march 32s linear infinite;
  }

  .message {
    display: inline-flex;
    align-items: center;
    gap: 27px;
    padding-left: 38px;
    color: var(--parchment);
    font-size: 22px;
    font-weight: bold;
    letter-spacing: 1.6px;
    text-transform: uppercase;
    text-shadow: 1px 2px 3px #000;
  }

  .separator {
    color: var(--brass);
    font-size: 23px;
  }

  .username {
    color: #d2a45c;
  }

  .blood-text {
    color: #c05a54;
  }

  .ornament {
    color: var(--brass-light);
    font-size: 18px;
  }

  @keyframes march {
    from { transform: translateX(0); }
    to { transform: translateX(-50%); }
  }

  @media (max-width: 700px) {
    .ticker { height: 62px; }
    .live-tag { min-width: 82px; padding: 0 10px; }
    .live-tag strong { font-size: 15px; }
    .message { font-size: 17px; gap: 17px; }
  }
</style>
</head>
<body>
  <div class="ticker">
    <div class="live-tag">
      <strong>LIVE</strong>
      <small>ON DUTY</small>
    </div>
    <div class="track-window">
      <div class="track">
        <div class="message">
          <span class="ornament">✦</span>
          <span>WELCOME TO MY STREAM</span>
          <span class="separator">◆</span>
          <span>USERNAME : <span class="username">LANDDAU</span></span>
          <span class="separator">◆</span>
          <span class="blood-text">JOIN DISCORD DI BIO</span>
          <span class="separator">◆</span>
          <span>ENJOY</span>
          <span class="ornament">✦</span>
        </div>
        <div class="message" aria-hidden="true">
          <span class="ornament">✦</span>
          <span>WELCOME TO MY STREAM</span>
          <span class="separator">◆</span>
          <span>USERNAME : <span class="username">LANDDAU</span></span>
          <span class="separator">◆</span>
          <span class="blood-text">JOIN DISCORD DI BIO</span>
          <span class="separator">◆</span>
          <span>ENJOY</span>
          <span class="ornament">✦</span>
        </div>
      </div>
    </div>
  </div>
</body>
</html>
