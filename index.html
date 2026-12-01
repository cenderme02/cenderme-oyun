<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>ANADOLU VİCE & İHA-1 — Entegre İlçe, KNP/GBT ve Keşif Simülasyonu</title>
  <style>
    :root {
      --bg: #070b10;
      --panel: rgba(11, 17, 29, 0.9);
      --border: rgba(251, 191, 36, 0.34);
      --text: #f1f5f9;
      --muted: #94a3b8;
      --accent: #fbbf24;
      --sky: #38bdf8;
      --ok: #22c55e;
      --warn: #f59e0b;
      --danger: #ef4444;
    }
    * { box-sizing: border-box; user-select: none; -webkit-user-select: none; touch-action: none; }
    html, body {
      margin: 0; padding: 0; width: 100%; height: 100%;
      overflow: hidden; background: var(--bg); color: var(--text);
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
    }
    #canvas-wrap { position: fixed; inset: 0; z-index: 1; }
    canvas { display: block; width: 100%; height: 100%; }

    #gfx-vignette {
      position: fixed; inset: 0; z-index: 2; pointer-events: none;
      background: radial-gradient(circle at center, transparent 58%, rgba(3, 7, 14, 0.42) 100%);
    }
    #uav-reticle-overlay {
      position: fixed; inset: 0; z-index: 3; pointer-events: none;
      display: none; align-items: center; justify-content: center;
    }
    body.uav-hud-on #uav-reticle-overlay { display: flex; }
    .reticle-box {
      width: 150px; height: 150px; border: 1px solid rgba(56, 189, 248, 0.5);
      border-radius: 16px; position: relative;
      box-shadow: inset 0 0 28px rgba(56, 189, 248, 0.14);
    }
    .reticle-box::before, .reticle-box::after {
      content: ""; position: absolute; background: rgba(56, 189, 248, 0.72);
    }
    .reticle-box::before { width: 18px; height: 2px; top: 50%; left: 50%; transform: translate(-50%, -50%); }
    .reticle-box::after { width: 2px; height: 18px; top: 50%; left: 50%; transform: translate(-50%, -50%); }
    .reticle-tag {
      position: absolute; bottom: -22px; left: 50%; transform: translateX(-50%);
      font-size: 10.5px; font-weight: 700; color: #7dd3fc; white-space: nowrap;
      background: rgba(7, 15, 25, 0.88); padding: 2px 7px; border-radius: 6px;
      border: 1px solid rgba(56, 189, 248, 0.35);
    }

    #thermal-hud-fx {
      position: fixed; inset: 0; z-index: 3; pointer-events: none;
      opacity: 0; transition: opacity 0.2s ease;
      background:
        radial-gradient(circle at center, transparent 48%, rgba(6, 24, 38, 0.68) 100%),
        repeating-linear-gradient(0deg, rgba(255,255,255,0.03) 0px, rgba(255,255,255,0.03) 1px, transparent 2px, transparent 4px);
    }
    body.thermal-active #thermal-hud-fx { opacity: 1; }

    #photo-flash {
      position: fixed; inset: 0; z-index: 25; pointer-events: none;
      background: #ffffff; opacity: 0; transition: opacity 0.14s ease-out;
    }
    #photo-flash.active { opacity: 0.78; }

    #crosshair {
      position: fixed; top: 50%; left: 50%; width: 22px; height: 22px;
      transform: translate(-50%, -50%); pointer-events: none; z-index: 18; display: none;
    }
    #crosshair.active { display: block; }
    #crosshair::before, #crosshair::after {
      content: ""; position: absolute; background: rgba(251, 191, 36, 0.95);
    }
    #crosshair::before { left: 10px; top: 0; width: 2px; height: 22px; }
    #crosshair::after { top: 10px; left: 0; width: 22px; height: 2px; }
    #crosshair.aiming { width: 12px; height: 12px; border: 1.5px solid #ef4444; border-radius: 50%; }

    .hud-top {
      position: fixed; top: 8px; left: 8px; right: 8px; z-index: 12;
      display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 6px;
      pointer-events: none;
    }
    .panel {
      background: var(--panel); border: 1px solid var(--border);
      backdrop-filter: blur(8px); border-radius: 10px; padding: 6px 10px;
      pointer-events: auto; box-shadow: 0 8px 24px rgba(0,0,0,0.48);
    }
    .stats-row { display: flex; flex-wrap: wrap; gap: 8px; font-size: 11px; align-items: center; }
    .brand-tag { font-weight: 900; color: var(--accent); letter-spacing: 0.6px; }
    .stat strong { color: var(--sky); font-variant-numeric: tabular-nums; }
    .stat.gold strong { color: var(--accent); }
    .stat.warn strong { color: var(--warn); }
    .stat.ok strong { color: var(--ok); }
    .stat.danger strong { color: var(--danger); }

    .btn-row { display: flex; flex-wrap: wrap; gap: 4px; align-items: center; }
    button {
      background: rgba(30, 41, 59, 0.92); color: var(--text);
      border: 1px solid rgba(148, 163, 184, 0.28); border-radius: 8px;
      padding: 5px 8px; font-size: 11px; font-weight: 600; cursor: pointer;
      transition: transform 0.08s ease, background 0.15s ease, border-color 0.15s ease;
    }
    button:hover { background: rgba(51, 65, 85, 0.96); border-color: var(--accent); }
    button:active { transform: scale(0.96); }
    button.active { background: rgba(2, 132, 199, 0.35); border-color: var(--sky); color: #bae6fd; }
    button.thermal-btn.active { background: rgba(234, 88, 12, 0.35); border-color: #fb923c; color: #fed7aa; }
    button.lock-btn.active { background: rgba(220, 38, 38, 0.35); border-color: #f87171; color: #fecaca; }
    button.bomb-btn { background: rgba(185, 28, 28, 0.28); border-color: #f87171; }
    button.mission-picker-btn { background: rgba(180, 83, 9, 0.35); border-color: #fbbf24; color: #fef3c7; }

    #x-ticker {
      position: fixed; top: 72px; left: 50%; transform: translateX(-50%); z-index: 12;
      background: rgba(11, 17, 29, 0.92); border: 1px solid rgba(251, 146, 60, 0.45);
      padding: 4px 14px; border-radius: 999px; font-size: 11px; font-weight: 600;
      display: flex; align-items: center; gap: 8px; max-width: 68vw;
      white-space: nowrap; overflow: hidden; text-overflow: ellipsis; pointer-events: none;
    }
    .x-badge {
      background: #f59e0b; color: #090e1a; font-weight: 900; font-size: 10px;
      padding: 1px 6px; border-radius: 4px;
    }

    #mission-picker-popover {
      position: fixed; top: 96px; right: 8px; z-index: 24;
      width: min(440px, calc(100vw - 16px)); max-height: calc(100vh - 130px);
      display: none; flex-direction: column; gap: 8px; padding: 12px;
      background: rgba(9, 15, 24, 0.97); border: 1px solid rgba(251, 191, 36, 0.48);
      border-radius: 12px; box-shadow: 0 18px 44px rgba(0, 0, 0, 0.78); pointer-events: auto;
    }
    #mission-picker-popover.open { display: flex; }
    .picker-header { display: flex; align-items: center; justify-content: space-between; gap: 8px; border-bottom: 1px solid rgba(148,163,184,0.2); padding-bottom: 6px; }
    .picker-header strong { font-size: 12px; color: var(--accent); }
    .picker-filters { display: flex; flex-wrap: wrap; gap: 4px; }
    .filter-btn { padding: 4px 7px; font-size: 10px; border-radius: 7px; }
    .filter-btn.active { background: rgba(2, 132, 199, 0.38); border-color: #38bdf8; color: #e0f2fe; }
    .picker-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 6px; overflow-y: auto; touch-action: pan-y; }
    .mission-item-btn { text-align: left; display: flex; flex-direction: column; gap: 2px; padding: 7px 8px; border-radius: 9px; background: rgba(20, 30, 46, 0.92); }
    .mission-item-btn.current { background: rgba(2, 132, 199, 0.34); border-color: #38bdf8; }
    .mission-item-btn.done { border-color: rgba(34, 197, 94, 0.5); }
    .mission-item-top { display: flex; justify-content: space-between; font-size: 10.5px; font-weight: 700; color: #bae6fd; }
    .mission-item-badge { font-size: 9px; padding: 1px 5px; border-radius: 999px; background: rgba(148,163,184,0.2); color: #e2e8f0; }
    .mission-item-title { font-size: 10.5px; color: var(--text); }

    .mission-box {
      position: fixed; top: 98px; left: 8px; z-index: 12; max-width: 375px; pointer-events: none;
    }
    .mission-title { font-size: 12px; font-weight: 800; color: var(--accent); margin-bottom: 3px; }
    .mission-text { font-size: 11.3px; color: var(--text); line-height: 1.35; }
    .mission-prog { margin-top: 5px; height: 6px; width: 100%; border-radius: 999px; background: rgba(30, 41, 59, 0.9); overflow: hidden; }
    .mission-prog-bar { height: 100%; width: 0%; background: linear-gradient(90deg, #38bdf8, #22c55e); transition: width 0.2s ease; }
    .event-toast {
      margin-top: 6px; padding: 6px 9px; border-radius: 8px; font-size: 11px;
      background: rgba(15, 23, 42, 0.94); border-left: 3px solid var(--warn); color: #fde68a;
    }

    #knp-panel {
      position: fixed; top: 98px; right: 176px; z-index: 20; width: 340px;
      background: rgba(11, 17, 29, 0.96); border: 1px solid rgba(251, 191, 36, 0.72);
      border-radius: 10px; padding: 10px 12px; font-size: 11px; line-height: 1.45;
      display: none; pointer-events: auto; box-shadow: 0 12px 28px rgba(0,0,0,0.7);
    }
    #knp-panel.open { display: block; }
    #knp-panel h4 { margin: 0 0 5px; color: var(--accent); font-size: 12px; display: flex; justify-content: space-between; }
    #knp-dialogue {
      margin-top: 6px; padding: 6px 8px; border-radius: 7px;
      background: rgba(30, 41, 59, 0.92); border-left: 3px solid var(--accent); color: #f8fafc;
    }
    .knp-keys { margin-top: 6px; color: #cbd5e1; font-size: 10.5px; }

    #telemetry-panel {
      position: fixed; top: 248px; left: 8px; z-index: 20; width: 256px;
      background: rgba(11, 17, 29, 0.95); border: 1px solid rgba(56, 189, 248, 0.55);
      border-radius: 10px; padding: 9px 11px; font-size: 10.8px; line-height: 1.45;
      display: none; pointer-events: auto;
    }
    #telemetry-panel.open { display: block; }

    .minimap-wrap {
      position: fixed; top: 98px; right: 8px; z-index: 12;
      width: 158px; height: 158px; padding: 5px; border-radius: 12px; pointer-events: auto;
    }
    #minimap { width: 100%; height: 100%; border-radius: 8px; display: block; background: #09121c; cursor: crosshair; }

    .controls-bottom {
      position: fixed; bottom: 10px; left: 10px; right: 10px; z-index: 12;
      display: flex; justify-content: space-between; align-items: flex-end; gap: 10px; pointer-events: none;
    }
    .dpad { display: grid; grid-template-columns: repeat(3, 46px); grid-template-rows: repeat(2, 46px); gap: 5px; pointer-events: auto; }
    .touch-btn {
      width: 46px; height: 46px; border-radius: 12px; padding: 0;
      display: flex; align-items: center; justify-content: center; font-size: 14px;
      background: rgba(15, 23, 42, 0.88); border: 1px solid rgba(148, 163, 184, 0.34);
    }
    .right-actions { display: flex; flex-direction: column; align-items: flex-end; gap: 6px; pointer-events: auto; }
    .action-cluster { display: flex; gap: 5px; flex-wrap: wrap; justify-content: flex-end; max-width: 460px; }
    .mobile-act-btn { padding: 7px 9px; font-size: 11px; border-radius: 10px; }
    .help-hint {
      font-size: 10px; color: var(--muted); background: var(--panel);
      border: 1px solid var(--border); border-radius: 8px; padding: 5px 8px;
      pointer-events: none; text-align: right; max-width: 540px;
    }

    #day-report-modal {
      position: fixed; inset: 0; z-index: 30;
      background: rgba(3, 7, 14, 0.78); backdrop-filter: blur(5px);
      display: none; align-items: center; justify-content: center; padding: 16px;
    }
    #day-report-modal.open { display: flex; }
    .report-card {
      width: 100%; max-width: 440px; background: #0d1522;
      border: 1px solid rgba(56, 189, 248, 0.38); border-radius: 14px; padding: 18px;
    }
    .report-card h3 { margin: 0 0 6px; font-size: 16px; color: var(--accent); }
    .report-sub { font-size: 12px; color: var(--muted); margin-bottom: 12px; }
    .report-list { font-size: 12.5px; line-height: 1.65; margin-bottom: 14px; }
    .report-actions { display: flex; gap: 8px; justify-content: flex-end; }
  </style>
</head>
<body class="uav-hud-on">
  <div id="canvas-wrap"></div>
  <div id="gfx-vignette"></div>
  <div id="uav-reticle-overlay">
    <div class="reticle-box">
      <div class="reticle-tag" id="uav-zoom-tag">İHA-1 OPTİK • 1.0x</div>
    </div>
  </div>
  <div id="thermal-hud-fx"></div>
  <div id="photo-flash"></div>
  <div id="crosshair"></div>

  <div class="hud-top">
    <div class="panel stats-row">
      <span class="brand-tag">ANADOLU VİCE &amp; İHA-1</span>
      <div class="stat">Görev: <strong id="hud-task">1/20</strong></div>
      <div class="stat">Gün: <strong id="hud-day">1</strong> (<strong id="hud-day-timer">90s</strong>)</div>
      <div class="stat ok">Rütbe: <strong id="hud-rank">Çavuş</strong></div>
      <div class="stat gold">Kasa: <strong id="hud-money">50.000 TL</strong></div>
      <div class="stat">Nüfus: <strong id="hud-pop">2.450</strong></div>
      <div class="stat">Mod: <strong id="hud-mode">İHA-1 KEŞİF</strong></div>
      <div class="stat">Optik: <strong id="hud-zoom">1.0x</strong></div>
      <div class="stat">Hava: <strong id="hud-weather">AÇIK</strong></div>
      <div class="stat danger">Yangın: <strong id="hud-fire">YOK</strong></div>
      <div class="stat">Destek: <strong id="hud-support">HAZIR</strong></div>
      <div class="stat">Bölge: <strong id="hud-zone">Güçlükonak Vadi Hattı</strong></div>
      <div class="stat ok">Asayiş: <strong id="hud-score">100</strong></div>
      <div class="stat">Zırh: <strong id="hud-armor">100%</strong></div>
      <div class="stat warn">Bomba: <strong id="hud-bombs">5</strong></div>
      <div class="stat warn">Mermi: <strong id="hud-ammo">30/120</strong></div>
      <div class="stat danger">Tehdit: <strong id="hud-threats">0</strong></div>
      <div class="stat">Nesne: <strong id="hud-objs">450.000</strong></div>
      <div class="stat">FPS: <strong id="hud-fps">60</strong></div>
    </div>

    <div class="panel btn-row">
      <button id="btn-mission-picker" class="mission-picker-btn">🎯 GÖREVLER (1-20)</button>
      <button id="btn-switch" class="active">🛰️ / 🚓 MOD (TAB)</button>
      <button id="btn-fps">🔫 FPS SİLAH (V)</button>
      <button id="btn-knp-ui">🪪 KNP/GBT (K)</button>
      <button id="btn-zoom">🔍 ZOOM: 1x (Z)</button>
      <button id="btn-thermal" class="thermal-btn">🌡️ TERMAL (T)</button>
      <button id="btn-lock" class="lock-btn">🎯 KİLİTLE (F)</button>
      <button id="btn-bomb" class="bomb-btn">💣 BOMBA (B)</button>
      <button id="btn-weather">🌫️ HAVA (H)</button>
      <button id="btn-cam">📷 KAMERA (C)</button>
      <button id="btn-light">🌓 IŞIK</button>
      <button id="btn-sound" class="active">🔊 SES: AÇIK (M)</button>
      <button id="btn-gfx">✨ GRAFİK: ULTRA HD</button>
      <button id="btn-reset-save">🔄 SIFIRLA</button>
    </div>
  </div>

  <div id="x-ticker">
    <span class="x-badge">X</span>
    <span id="x-ticker-text">@AnadoluAsayis: Anadolu ilçe devriyesi, KNP/GBT noktaları, İHA-1 keşif ve acil ekipler hazır.</span>
  </div>

  <div id="mission-picker-popover">
    <div class="picker-header">
      <strong>20 GÖREV HIZLI GEÇİŞ &amp; FİLTRE MENÜSÜ</strong>
      <button id="btn-close-picker">✕ KAPAT</button>
    </div>
    <div class="picker-filters" id="mission-filter-row">
      <button class="filter-btn active" data-filter="ALL">TÜMÜ (20)</button>
      <button class="filter-btn" data-filter="PHOTO">GÖRÜNTÜ</button>
      <button class="filter-btn" data-filter="SEARCH_KNP">KNP ARA</button>
      <button class="filter-btn" data-filter="FIRE_RAID">BASKIN</button>
      <button class="filter-btn" data-filter="ELIMINATE">OPERASYON</button>
    </div>
    <div class="picker-grid" id="mission-picker-list"></div>
  </div>

  <div class="panel mission-box">
    <div class="mission-title" id="mission-title">GÖREV 1/20: VADİ KÖYÜ GÖRÜNTÜ KEŞFİ</div>
    <div class="mission-text" id="mission-desc">İHA-1 ile Vadi Köyü üzerinde alçalıp görüntü alın ve bölgeyi tarayın.</div>
    <div class="mission-prog"><div class="mission-prog-bar" id="mission-prog-bar"></div></div>
    <div class="event-toast" id="event-toast">2200m HD harita, gözetleme kuleleri, projeksiyon ışıkları, KNP/GBT ve 450.000 taş/kaya nesnesi aktif.</div>
  </div>

  <div id="knp-panel">
    <h4><span>KİMLİK, GBT, TELSİZ &amp; K9 SORGUSU</span><span id="knp-close-hint" style="cursor:pointer;color:#94a3b8;">[K]</span></h4>
    <div id="knp-details">KNP kontrol noktasına veya şüpheli hedefe yaklaşın ve [K] ile sorgulayın.</div>
    <div id="knp-dialogue">Merkez: "Sorgu için [1] Onay, [2] Bagaj/Çanta, [3] Kenara Al, [4] Tutukla, [5] Telsiz, [6] K9 kullanabilirsiniz."</div>
    <div class="knp-keys">[1] İzin • [2] Bagaj • [3] Kenara Al • [4] Tutukla (+5.000 TL) • [5] Telsiz • [6] K9</div>
  </div>

  <div id="telemetry-panel">
    <div style="display:flex;justify-content:space-between;border-bottom:1px solid rgba(255,255,255,0.12);padding-bottom:4px;margin-bottom:5px;">
      <strong style="color:#38bdf8;">TELEMETRİ &amp; SÜRE [P]</strong>
      <span id="tel-session" style="color:#94a3b8;"></span>
    </div>
    <div id="tel-body"></div>
  </div>

  <div class="panel minimap-wrap" title="Hedef kilitlemek için haritaya tıklayın">
    <canvas id="minimap" width="148" height="148"></canvas>
  </div>

  <div class="controls-bottom">
    <div class="dpad">
      <div class="empty"></div>
      <button class="touch-btn" data-key="KeyW">▲</button>
      <div class="empty"></div>
      <button class="touch-btn" data-key="KeyA">◀</button>
      <button class="touch-btn" data-key="KeyS">▼</button>
      <button class="touch-btn" data-key="KeyD">▶</button>
    </div>

    <div class="right-actions">
      <div class="action-cluster">
        <button class="touch-btn" data-key="KeyQ" title="İHA Alçal">⬇️</button>
        <button class="touch-btn" data-key="KeyE" title="İHA Yüksel">⬆️</button>
        <button id="btn-action-photo" class="mobile-act-btn">📸 GÖRÜNTÜ (G)</button>
        <button id="btn-action-search" class="mobile-act-btn">🔍 KNP/GBT (K)</button>
        <button id="btn-action-lock" class="mobile-act-btn">📍 KİLİT (F)</button>
        <button id="btn-action-bomb" class="mobile-act-btn">💣 AT (B)</button>
        <button id="btn-action-engage" class="mobile-act-btn">⚔️ ÇATIŞ (R)</button>
      </div>
      <div class="help-hint">
        WASD/Oklar: Hareket • Q/E: İrtifa • TAB: İHA/Asayiş • V: FPS Silah • K: KNP/GBT • G: Görüntü • Z: Zoom • T: Termal • H: Hava • F: Kilit • B: Bomba • R: Çatış • P: Telemetri • M: Ses
      </div>
    </div>
  </div>

  <div id="day-report-modal">
    <div class="report-card">
      <h3 id="report-title">GÜN 1 RAPORU</h3>
      <div class="report-sub" id="report-subtitle">Vardiya tamamlandı. Yeni günün olay örgüsü hazırlanıyor.</div>
      <div class="report-list" id="report-body"></div>
      <div class="report-actions">
        <button id="btn-next-day" class="active">▶️ SONRAKİ GÜNE GEÇ</button>
      </div>
    </div>
  </div>

  <script type="importmap">
    {
      "imports": {
        "three": "https://unpkg.com/three@0.169.0/build/three.module.js",
        "three/addons/": "https://unpkg.com/three@0.169.0/examples/jsm/"
      }
    }
  </script>

  <script type="module">
    import * as THREE from 'three';

    const SAVE_KEY = 'anadolu_vice_iha_entegre_v1';
    const WORLD_SIZE = 2200;
    const TERRAIN_SEG = 260;
    const DAY_DURATION = 90;
    const TARGET_INSTANCE_COUNT = 450000;

    const soundEngine = {
      enabled: true,
      ctx: null,
      ensureCtx() {
        if (!this.enabled) return null;
        if (!this.ctx) {
          const AC = window.AudioContext || window.webkitAudioContext;
          if (AC) this.ctx = new AC();
        }
        if (this.ctx && this.ctx.state === 'suspended') {
          this.ctx.resume().catch(() => {});
        }
        return this.ctx;
      },
      tone(freq, duration = 0.12, type = 'sine', gainVal = 0.08, slideFreq = null) {
        const ctx = this.ensureCtx();
        if (!ctx) return;
        const now = ctx.currentTime;
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, now);
        if (slideFreq) osc.frequency.exponentialRampToValueAtTime(Math.max(30, slideFreq), now + duration);
        gain.gain.setValueAtTime(0.0001, now);
        gain.gain.linearRampToValueAtTime(gainVal, now + 0.015);
        gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start(now);
        osc.stop(now + duration + 0.02);
      },
      shutter() {
        this.tone(1450, 0.05, 'square', 0.05, 520);
        setTimeout(() => this.tone(920, 0.06, 'triangle', 0.04, 340), 55);
      },
      lockBeep() { this.tone(1180, 0.08, 'sine', 0.06, 1520); },
      gbtAlert(urgent = false) {
        if (urgent) {
          this.tone(740, 0.11, 'sawtooth', 0.06, 540);
          setTimeout(() => this.tone(880, 0.12, 'sawtooth', 0.06, 620), 130);
        } else {
          this.tone(660, 0.09, 'triangle', 0.05, 820);
        }
      },
      shot() { this.tone(220, 0.08, 'sawtooth', 0.08, 55); },
      explosion() {
        this.tone(125, 0.42, 'sawtooth', 0.12, 34);
        this.tone(75, 0.48, 'triangle', 0.1, 28);
      },
      missionComplete() {
        this.tone(587.33, 0.11, 'triangle', 0.07);
        setTimeout(() => this.tone(783.99, 0.12, 'triangle', 0.07), 110);
        setTimeout(() => this.tone(1046.5, 0.22, 'triangle', 0.08), 230);
      }
    };

    const RANKS = [
      { minScore: 0, title: 'Çavuş', maxBombs: 5, detectBonus: 0 },
      { minScore: 220, title: 'Uzman Çavuş', maxBombs: 6, detectBonus: 8 },
      { minScore: 450, title: 'Başçavuş', maxBombs: 7, detectBonus: 14 },
      { minScore: 720, title: 'Astsubay', maxBombs: 8, detectBonus: 20 }
    ];

    const GFX_PRESETS = [
      { label: 'ULTRA HD', exposure: 1.16, vignette: 'rgba(3, 7, 14, 0.40)' },
      { label: 'YÜKSEK KONTRAST', exposure: 1.26, vignette: 'rgba(2, 6, 12, 0.56)' },
      { label: 'SİNEMATİK', exposure: 1.1, vignette: 'rgba(1, 4, 10, 0.62)' }
    ];
    let gfxIdx = 0;

    const ZOOM_LEVELS = [
      { label: '1x', factor: 1.0, fov: 55 },
      { label: '2x', factor: 2.0, fov: 30 },
      { label: '4x', factor: 4.0, fov: 16 }
    ];
    let zoomIdx = 0;

    const WEATHER_MODES = [
      { name: 'AÇIK', fogDensity: 0.00042, detectRange: 68, lightFactor: 1.06 },
      { name: 'VADİ SİSİ', fogDensity: 0.0014, detectRange: 46, lightFactor: 0.86 },
      { name: 'YOĞUN SİS', fogDensity: 0.0026, detectRange: 32, lightFactor: 0.7 }
    ];

    const roadPolylines = [
      [
        new THREE.Vector2(240, 220), new THREE.Vector2(140, 120), new THREE.Vector2(45, 30),
        new THREE.Vector2(-55, -75), new THREE.Vector2(-145, -230), new THREE.Vector2(-95, -430),
        new THREE.Vector2(35, -640), new THREE.Vector2(-90, -840)
      ],
      [
        new THREE.Vector2(-55, -75), new THREE.Vector2(-210, 35), new THREE.Vector2(-395, 175),
        new THREE.Vector2(-580, 345), new THREE.Vector2(-780, 520)
      ],
      [
        new THREE.Vector2(240, 220), new THREE.Vector2(420, 140), new THREE.Vector2(610, -25),
        new THREE.Vector2(560, -270), new THREE.Vector2(340, -490), new THREE.Vector2(35, -640)
      ],
      [
        new THREE.Vector2(-395, 175), new THREE.Vector2(-260, 440), new THREE.Vector2(60, 620),
        new THREE.Vector2(420, 540), new THREE.Vector2(610, -25)
      ]
    ];

    const villages = [
      { name: 'Vadi Köyü', x: -165, z: -245, houses: 10, hasMinaret: true },
      { name: 'Keban Kıyı Köyü', x: -535, z: 310, houses: 9, hasMinaret: false },
      { name: 'Sırt Mezrası', x: 575, z: -210, houses: 8, hasMinaret: false },
      { name: 'Geçit Köyü', x: 25, z: -710, houses: 9, hasMinaret: true },
      { name: 'Kuzey Yayla Köyü', x: -710, z: 470, houses: 8, hasMinaret: false },
      { name: 'Güney Vadi Köyü', x: -75, z: -890, houses: 8, hasMinaret: false },
      { name: 'Doğu Yayla Köyü', x: 690, z: 360, houses: 9, hasMinaret: false },
      { name: 'Batı Baraj Köyü', x: -640, z: -420, houses: 9, hasMinaret: true }
    ];

    const knpCheckpoints = [
      { name: 'KNP-1 Vadi Girişi', x: 45, z: 30 },
      { name: 'KNP-2 Keban Sapağı', x: -210, z: 35 },
      { name: 'KNP-3 Doğu Geçidi', x: 420, z: 140 },
      { name: 'KNP-4 Güney Geçidi', x: 35, z: -640 },
      { name: 'KNP-5 Kuzey Çevre', x: 60, z: 620 },
      { name: 'KNP-6 Doğu Yayla', x: 420, z: 540 }
    ];

    const photoSpots = [
      { id: 1, name: 'Vadi Köyü Sırtı', x: -165, z: -245 },
      { id: 2, name: 'Keban Kıyı Hattı', x: -535, z: 310 },
      { id: 3, name: 'Sırt Mezrası Tepesi', x: 575, z: -210 },
      { id: 4, name: 'Geçit Boğazı', x: 25, z: -710 },
      { id: 5, name: 'Kuzey Yayla Hattı', x: -710, z: 470 },
      { id: 6, name: 'Güney Vadi Sınırı', x: -75, z: -890 },
      { id: 7, name: 'Doğu Yayla Gözetleme', x: 690, z: 360 },
      { id: 8, name: 'Batı Baraj Sırtı', x: -640, z: -420 }
    ];

    const MISSIONS_20 = [
      { type: 'PHOTO', badge: 'GÖRÜNTÜ', title: 'Vadi Köyü Görüntü Keşfi', desc: 'İHA-1 ile Vadi Köyü bölgesine gidip GÖRÜNTÜ AL (G) ile keşif fotoğrafı çekin.', spotIdx: 0, targetCount: 1 },
      { type: 'SEARCH_KNP', badge: 'KNP ARA', title: 'KNP-1 Şüpheli Araç & GBT Araması', desc: 'Asayiş-01 ile KNP-1 Vadi Girişi noktasına intikal edip KNP/GBT (K) ile şüpheli araçları sorgulayın.', knpIdx: 0, targetCount: 2 },
      { type: 'ELIMINATE', badge: 'OPERASYON', title: 'Vadi Hattı Terör Unsuru Temizliği', desc: 'Vadi hattındaki terör unsurlarını İHA bombası veya Asayiş-01 çatışmasıyla etkisiz hale getirin.', threatCount: 3, zoneName: 'Vadi Köyü', anchorIdx: 0, raidFire: false },
      { type: 'FIRE_RAID', badge: 'BASKIN', title: 'Vadi Köyü Yangın Baskını', desc: 'Vadi Köyü yangın baskınında tehditleri baskılayın ve yangını söndürün.', threatCount: 3, zoneName: 'Vadi Köyü', anchorIdx: 0, raidFire: true },
      { type: 'PHOTO', badge: 'GÖRÜNTÜ', title: 'Keban Kıyı Hattı Görüntü Alımı', desc: 'İHA-1 ile Keban Kıyı Köyü üzerinde görüntü alın.', spotIdx: 1, targetCount: 1 },
      { type: 'SEARCH_KNP', badge: 'KNP ARA', title: 'KNP-2 Keban Sapağı Araç Kontrolü', desc: 'KNP-2 Keban Sapağı noktasında şüpheli araç/GBT araması yapın.', knpIdx: 1, targetCount: 2 },
      { type: 'ELIMINATE', badge: 'OPERASYON', title: 'Keban Kıyısı Sızma Operasyonu', desc: 'Keban kıyısına sızan terör unsurlarını etkisiz hale getirin.', threatCount: 4, zoneName: 'Keban Kıyı Köyü', anchorIdx: 1, raidFire: false },
      { type: 'PHOTO', badge: 'GÖRÜNTÜ', title: 'Sırt Mezrası Havadan Görüntü', desc: 'İHA-1 ile Sırt Mezrası bölgesinden keşif görüntüsü alın.', spotIdx: 2, targetCount: 1 },
      { type: 'FIRE_RAID', badge: 'BASKIN', title: 'Sırt Mezrası Yangın & Baskın', desc: 'Sırt Mezrası yangınını söndürün ve çevredeki terör unsurlarını temizleyin.', threatCount: 4, zoneName: 'Sırt Mezrası', anchorIdx: 2, raidFire: true },
      { type: 'SEARCH_KNP', badge: 'KNP ARA', title: 'KNP-3 Doğu Geçidi Arama Noktası', desc: 'KNP-3 Doğu Geçidi noktasında şüpheli araç/GBT araması tamamlayın.', knpIdx: 2, targetCount: 2 },
      { type: 'ELIMINATE', badge: 'OPERASYON', title: 'Doğu Sırtı Müşterek Operasyon', desc: 'Doğu sırtındaki terör unsurlarını etkisiz hale getirin; Destek-02 destek verir.', threatCount: 4, zoneName: 'Sırt Mezrası', anchorIdx: 2, raidFire: false },
      { type: 'PHOTO', badge: 'GÖRÜNTÜ', title: 'Geçit Boğazı Keşif Görüntüsü', desc: 'İHA-1 ile Geçit Köyü boğazından görüntü alın.', spotIdx: 3, targetCount: 1 },
      { type: 'SEARCH_KNP', badge: 'KNP ARA', title: 'KNP-4 Güney Geçidi Araç Araması', desc: 'KNP-4 Güney Geçidi noktasında araç/GBT arama kontrolünü yapın.', knpIdx: 3, targetCount: 2 },
      { type: 'FIRE_RAID', badge: 'BASKIN', title: 'Geçit Köyü Yangın Baskını', desc: 'Geçit Köyü yangın baskınına müdahale edin ve yangını söndürün.', threatCount: 4, zoneName: 'Geçit Köyü', anchorIdx: 3, raidFire: true },
      { type: 'ELIMINATE', badge: 'OPERASYON', title: 'Doğu Yayla Sızma İmhası', desc: 'Doğu Yayla Köyü çevresindeki terör unsurlarını etkisiz hale getirin.', threatCount: 5, zoneName: 'Doğu Yayla Köyü', anchorIdx: 6, raidFire: false },
      { type: 'PHOTO', badge: 'GÖRÜNTÜ', title: 'Batı Baraj Sırtı Görüntüsü', desc: 'İHA-1 ile Batı Baraj Köyü sırtından görüntü alın.', spotIdx: 7, targetCount: 1 },
      { type: 'SEARCH_KNP', badge: 'KNP ARA', title: 'KNP-5 Kuzey Çevre Kontrolü', desc: 'KNP-5 Kuzey Çevre noktasında araç/GBT aramasını tamamlayın.', knpIdx: 4, targetCount: 2 },
      { type: 'PHOTO', badge: 'GÖRÜNTÜ', title: 'Güney Vadi Son Keşif Görüntüsü', desc: 'İHA-1 ile Güney Vadi Köyü üzerinde görüntü alın.', spotIdx: 5, targetCount: 1 },
      { type: 'FIRE_RAID', badge: 'BASKIN', title: 'Güney Vadi Büyük Baskın & Yangın', desc: 'Güney Vadi yangınını söndürün ve sızan unsurları bertaraf edin.', threatCount: 5, zoneName: 'Güney Vadi Köyü', anchorIdx: 5, raidFire: true },
      { type: 'ELIMINATE', badge: 'OPERASYON', title: '2200m Bölge Final Temizlik Harekatı', desc: 'Son kalan terör unsurlarını etkisiz hale getirerek 20 görevlik harekatı tamamlayın.', threatCount: 6, zoneName: 'Batı Baraj Köyü', anchorIdx: 7, raidFire: false }
    ];

    function loadSaveData() {
      try {
        const raw = localStorage.getItem(SAVE_KEY);
        if (!raw) return { missionIdx: 0, day: 1, bestScore: 100, totalEliminated: 0, money: 50000, population: 2450, completedMissions: [] };
        const parsed = JSON.parse(raw);
        return {
          missionIdx: Math.min(MISSIONS_20.length - 1, Math.max(0, Number(parsed.missionIdx) || 0)),
          day: Math.max(1, Number(parsed.day) || 1),
          bestScore: Math.max(100, Number(parsed.bestScore) || 100),
          totalEliminated: Math.max(0, Number(parsed.totalEliminated) || 0),
          money: Math.max(0, Number(parsed.money) || 50000),
          population: Math.max(1000, Number(parsed.population) || 2450),
          completedMissions: Array.isArray(parsed.completedMissions) ? parsed.completedMissions : []
        };
      } catch {
        return { missionIdx: 0, day: 1, bestScore: 100, totalEliminated: 0, money: 50000, population: 2450, completedMissions: [] };
      }
    }

    function writeSaveData() {
      try {
        localStorage.setItem(SAVE_KEY, JSON.stringify({
          missionIdx: state.missionIdx,
          day: state.day,
          bestScore: Math.max(state.bestScore, state.score),
          totalEliminated: state.totalEliminated,
          money: state.money,
          population: state.population,
          completedMissions: Array.from(completedSet)
        }));
      } catch {}
    }

    const saved = loadSaveData();
    const completedSet = new Set(saved.completedMissions);

    const state = {
      missionIdx: saved.missionIdx,
      missionFilter: 'ALL',
      missionProgress: 0,
      missionTarget: 1,
      day: saved.day,
      dayTimer: DAY_DURATION,
      dayPaused: false,
      dayEliminated: 0,
      totalEliminated: saved.totalEliminated,
      bestScore: saved.bestScore,
      money: saved.money,
      population: saved.population,
      fireDamageAccum: 0,
      morale: 100,
      mode: 'UAV',
      fpsWeapon: false,
      aiming: false,
      ammoClip: 30,
      ammoReserve: 120,
      thermal: false,
      night: false,
      weatherIdx: 0,
      weatherTimer: 32,
      camMode: 0,
      score: 100,
      armor: 100,
      bombs: 5,
      lockedPos: null,
      totalObjects: TARGET_INSTANCE_COUNT,
      fps: 60,
      lastTime: performance.now(),
      elapsed: 0,
      activePlaySeconds: 0,
      interactions: 0,
      combatTimer: 0
    };

    function getCurrentRank() {
      let current = RANKS[0];
      for (const r of RANKS) {
        if (state.score >= r.minScore) current = r;
      }
      return current;
    }

    const fireState = {
      active: false, x: 0, z: 0, villageName: '', intensity: 0, extinguishProgress: 0
    };

    function setXTicker(msg) {
      const el = document.getElementById('x-ticker-text');
      if (el) el.textContent = msg;
    }

    function setToast(msg) {
      document.getElementById('event-toast').textContent = msg;
      setXTicker(`@AnadoluAsayis: ${msg}`);
    }

    function recordInteraction(label = '') {
      state.interactions += 1;
      if (label) renderTelemetryPanel();
    }

    const keys = {};
    window.addEventListener('keydown', (e) => {
      keys[e.code] = true;
      if (state.dayPaused) return;
      if (e.code === 'Tab') { e.preventDefault(); toggleMode(); }
      if (e.code === 'KeyV') toggleFpsWeapon();
      if (e.code === 'KeyT') toggleThermal();
      if (e.code === 'KeyH') cycleWeather(true);
      if (e.code === 'KeyF') lockAtAimOrNearest();
      if (e.code === 'KeyB') dropBombFromUAV();
      if (e.code === 'KeyC') cycleCamera();
      if (e.code === 'KeyR') engageOrSecure();
      if (e.code === 'KeyG') captureUAVPhoto();
      if (e.code === 'KeyK') searchAtKNP();
      if (e.code === 'KeyZ') cycleZoom();
      if (e.code === 'KeyM') toggleSound();
      if (e.code === 'KeyX' && state.fpsWeapon) fireFpsWeapon();
      if (e.code === 'ShiftLeft' || e.code === 'ShiftRight') {
        if (state.fpsWeapon) {
          state.aiming = true;
          document.getElementById('crosshair').classList.add('aiming');
          camera.fov = 36;
          camera.updateProjectionMatrix();
        }
      }
      if (e.code === 'KeyP') {
        const panel = document.getElementById('telemetry-panel');
        panel.classList.toggle('open');
        renderTelemetryPanel();
      }
      if (document.getElementById('knp-panel').classList.contains('open')) {
        handleKnpActionKey(e.key);
      }
    });

    window.addEventListener('keyup', (e) => {
      keys[e.code] = false;
      if ((e.code === 'ShiftLeft' || e.code === 'ShiftRight') && state.aiming) {
        state.aiming = false;
        document.getElementById('crosshair').classList.remove('aiming');
        camera.fov = ZOOM_LEVELS[zoomIdx].fov;
        camera.updateProjectionMatrix();
      }
    });

    document.querySelectorAll('.touch-btn').forEach(btn => {
      const code = btn.dataset.key;
      if (!code) return;
      const down = (ev) => { ev.preventDefault(); keys[code] = true; };
      const up = (ev) => { ev.preventDefault(); keys[code] = false; };
      btn.addEventListener('pointerdown', down);
      btn.addEventListener('pointerup', up);
      btn.addEventListener('pointercancel', up);
      btn.addEventListener('pointerleave', up);
    });

    const container = document.getElementById('canvas-wrap');
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x6497c7);
    scene.fog = new THREE.FogExp2(0x78a3cc, WEATHER_MODES[0].fogDensity);

    const camera = new THREE.PerspectiveCamera(ZOOM_LEVELS[0].fov, window.innerWidth / window.innerHeight, 0.5, 4800);
    const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2.5));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.toneMappingExposure = GFX_PRESETS[0].exposure;
    container.appendChild(renderer.domElement);

    const hemiLight = new THREE.HemisphereLight(0xe0f2fe, 0x3b3529, 1.08);
    scene.add(hemiLight);

    const dirLight = new THREE.DirectionalLight(0xfffbeb, 2.2);
    dirLight.position.set(320, 420, 240);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 2048;
    dirLight.shadow.mapSize.height = 2048;
    dirLight.shadow.bias = -0.0005;
    const dShadow = 380;
    dirLight.shadow.camera.left = -dShadow;
    dirLight.shadow.camera.right = dShadow;
    dirLight.shadow.camera.top = dShadow;
    dirLight.shadow.camera.bottom = -dShadow;
    dirLight.shadow.camera.near = 20;
    dirLight.shadow.camera.far = 1150;
    scene.add(dirLight);

    function hash2(x, z) {
      const s = Math.sin(x * 127.1 + z * 311.7) * 43758.5453123;
      return s - Math.floor(s);
    }
    function noise2(x, z) {
      const ix = Math.floor(x), iz = Math.floor(z);
      const fx = x - ix, fz = z - iz;
      const ux = fx * fx * (3 - 2 * fx);
      const uz = fz * fz * (3 - 2 * fz);
      const a = hash2(ix, iz), b = hash2(ix + 1, iz), c = hash2(ix, iz + 1), d = hash2(ix + 1, iz + 1);
      return a + (b - a) * ux + (c - a) * uz + (a - b - c + d) * ux * uz;
    }
    function fbm(x, z, octaves = 5) {
      let val = 0, amp = 0.5, freq = 1;
      for (let i = 0; i < octaves; i++) {
        val += amp * noise2(x * freq, z * freq);
        freq *= 2.05; amp *= 0.48;
      }
      return val;
    }
    function ridgeNoise(x, z) { return 1.0 - Math.abs(noise2(x, z) * 2.0 - 1.0); }

    function distToAnyRoad(px, pz) {
      let minDist = Infinity;
      for (const poly of roadPolylines) {
        for (let i = 0; i < poly.length - 1; i++) {
          const a = poly[i], b = poly[i + 1];
          const abx = b.x - a.x, abz = b.y - a.y;
          const t = THREE.MathUtils.clamp(((px - a.x) * abx + (pz - a.y) * abz) / (abx * abx + abz * abz), 0, 1);
          minDist = Math.min(minDist, Math.hypot(px - (a.x + abx * t), pz - (a.y + abz * t)));
        }
      }
      return minDist;
    }

    function distToAnyVillage(px, pz) {
      let minD = Infinity;
      for (const v of villages) minD = Math.min(minD, Math.hypot(px - v.x, pz - v.z));
      return minD;
    }

    function getTerrainHeightRawNoFlat(x, z) {
      const n1 = fbm(x * 0.0032 + 11.3, z * 0.0032 - 4.7, 5);
      const r1 = Math.pow(ridgeNoise(x * 0.0056 - 3.1, z * 0.0056 + 8.4), 1.8);
      const valleyCenterX = Math.sin(z * 0.0048) * 220 - 65;
      const valleyFactor = THREE.MathUtils.smoothstep(Math.abs(x - valleyCenterX), 34, 320);
      return (n1 * 38 + r1 * 62) * (0.25 + 0.85 * valleyFactor);
    }

    function getCarvedRoadBase(x, z) {
      const base = getTerrainHeightRawNoFlat(x, z);
      const dRoad = distToAnyRoad(x, z);
      if (dRoad < 20) {
        const cut = 1.0 - THREE.MathUtils.smoothstep(dRoad, 5, 20);
        return Math.min(base, 25) * cut + base * (1 - cut);
      }
      return base;
    }

    function getTerrainHeight(x, z) {
      const n1 = fbm(x * 0.0032 + 11.3, z * 0.0032 - 4.7, 5);
      const r1 = Math.pow(ridgeNoise(x * 0.0056 - 3.1, z * 0.0056 + 8.4), 1.8);
      const r2 = Math.pow(ridgeNoise(x * 0.013 + 19.2, z * 0.013 + 2.5), 2.2);
      const valleyCenterX = Math.sin(z * 0.0048) * 220 - 65;
      const distValley = Math.abs(x - valleyCenterX);
      const valleyFactor = THREE.MathUtils.smoothstep(distValley, 34, 320);

      let h = (n1 * 38 + r1 * 62 + r2 * 20) * (0.25 + 0.85 * valleyFactor);
      if (distValley < 66) h -= (1.0 - THREE.MathUtils.smoothstep(distValley, 16, 66)) * 16;

      const edgeDist = Math.max(Math.abs(x), Math.abs(z)) / (WORLD_SIZE * 0.5);
      if (edgeDist > 0.78) h += Math.pow((edgeDist - 0.78) / 0.22, 1.5) * 56;

      const distOutpost = Math.hypot(x - 240, z - 220);
      const flatOutpost = 1.0 - THREE.MathUtils.smoothstep(distOutpost, 22, 54);
      h = THREE.MathUtils.lerp(h, getTerrainHeightRawNoFlat(240, 220), flatOutpost * 0.85);

      const dVil = distToAnyVillage(x, z);
      if (dVil < 50) {
        const vilBlend = 1.0 - THREE.MathUtils.smoothstep(dVil, 16, 50);
        const vilSmooth = (getTerrainHeightRawNoFlat(x + 4, z) + getTerrainHeightRawNoFlat(x - 4, z) + getTerrainHeightRawNoFlat(x, z + 4) + getTerrainHeightRawNoFlat(x, z - 4)) * 0.25;
        h = THREE.MathUtils.lerp(h, vilSmooth, vilBlend * 0.78);
      }

      const dRoad = distToAnyRoad(x, z);
      if (dRoad < 18) {
        const roadBlend = 1.0 - THREE.MathUtils.smoothstep(dRoad, 4, 18);
        const carved = (getCarvedRoadBase(x + 3, z) + getCarvedRoadBase(x - 3, z) + getCarvedRoadBase(x, z + 3) + getCarvedRoadBase(x, z - 3)) * 0.25;
        h = THREE.MathUtils.lerp(h, carved, roadBlend * 0.85);
      }
      return h;
    }

    function getRoadSurfaceY(x, z) { return Math.max(getTerrainHeight(x, z) + 0.42, 5.6); }

    function createTerrainTexture() {
      const c = document.createElement('canvas'); c.width = 1024; c.height = 1024;
      const ctx = c.getContext('2d');
      ctx.fillStyle = '#5c584a'; ctx.fillRect(0, 0, 1024, 1024);
      for (let i = 0; i < 16000; i++) {
        const x = Math.random() * 1024, y = Math.random() * 1024, r = 1 + Math.random() * 6.0;
        const shade = 54 + Math.floor(Math.random() * 72);
        ctx.fillStyle = `rgba(${shade + 12}, ${shade + 8}, ${shade - 4}, 0.28)`;
        ctx.beginPath(); ctx.arc(x, y, r, 0, Math.PI * 2); ctx.fill();
      }
      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = tex.wrapT = THREE.RepeatWrapping; tex.repeat.set(64, 64);
      tex.anisotropy = renderer.capabilities.getMaxAnisotropy();
      return tex;
    }

    function createAsphaltTexture() {
      const c = document.createElement('canvas'); c.width = 512; c.height = 512;
      const ctx = c.getContext('2d');
      ctx.fillStyle = '#20262e'; ctx.fillRect(0, 0, 512, 512);
      for (let i = 0; i < 8000; i++) {
        const x = Math.random() * 512, y = Math.random() * 512;
        const v = 24 + Math.floor(Math.random() * 28);
        ctx.fillStyle = `rgba(${v}, ${v + 2}, ${v + 5}, 0.48)`;
        ctx.fillRect(x, y, 2.5, 2.5);
      }
      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = tex.wrapT = THREE.RepeatWrapping; tex.repeat.set(1, 24);
      tex.anisotropy = renderer.capabilities.getMaxAnisotropy();
      return tex;
    }

    const terrainGeo = new THREE.PlaneGeometry(WORLD_SIZE, WORLD_SIZE, TERRAIN_SEG, TERRAIN_SEG);
    terrainGeo.rotateX(-Math.PI / 2);
    const posAttr = terrainGeo.attributes.position;
    const colors = new Float32Array(posAttr.count * 3);
    const colLow = new THREE.Color(0x4b5338), colMid = new THREE.Color(0x6b6250), colHigh = new THREE.Color(0x8e887e), colPeak = new THREE.Color(0xd1d8e0), tempCol = new THREE.Color();

    for (let i = 0; i < posAttr.count; i++) {
      const vx = posAttr.getX(i), vz = posAttr.getZ(i), vy = getTerrainHeight(vx, vz);
      posAttr.setY(i, vy);
      if (vy < 16) tempCol.lerpColors(colLow, colMid, THREE.MathUtils.clamp((vy + 8) / 24, 0, 1));
      else if (vy < 58) tempCol.lerpColors(colMid, colHigh, THREE.MathUtils.clamp((vy - 16) / 42, 0, 1));
      else tempCol.lerpColors(colHigh, colPeak, THREE.MathUtils.clamp((vy - 58) / 34, 0, 1));
      colors[i * 3] = tempCol.r; colors[i * 3 + 1] = tempCol.g; colors[i * 3 + 2] = tempCol.b;
    }
    terrainGeo.setAttribute('color', new THREE.BufferAttribute(colors, 3));
    terrainGeo.computeVertexNormals();

    const terrainMat = new THREE.MeshStandardMaterial({ map: createTerrainTexture(), vertexColors: true, roughness: 0.84, metalness: 0.08 });
    const terrainMesh = new THREE.Mesh(terrainGeo, terrainMat);
    terrainMesh.receiveShadow = true;
    scene.add(terrainMesh);

    const waterMesh = new THREE.Mesh(
      new THREE.PlaneGeometry(WORLD_SIZE * 0.92, WORLD_SIZE * 0.92),
      new THREE.MeshStandardMaterial({ color: 0x1d4ed8, roughness: 0.16, metalness: 0.72, transparent: true, opacity: 0.82 })
    );
    waterMesh.rotation.x = -Math.PI / 2; waterMesh.position.y = 3.2;
    scene.add(waterMesh);

    const roadGroup = new THREE.Group();
    const roadMat = new THREE.MeshStandardMaterial({ map: createAsphaltTexture(), color: 0x2b323b, roughness: 0.7, metalness: 0.16 });
    const curbMat = new THREE.MeshStandardMaterial({ color: 0x94a3b8, roughness: 0.8 });
    const retainingMat = new THREE.MeshStandardMaterial({ color: 0x64748b, roughness: 0.9 });
    const bridgeDeckMat = new THREE.MeshStandardMaterial({ color: 0x475569, roughness: 0.68, metalness: 0.36 });
    const tunnelRockMat = new THREE.MeshStandardMaterial({ color: 0x3f3c37, roughness: 0.92 });
    const edgeLineMat = new THREE.MeshBasicMaterial({ color: 0xf8fafc });
    const centerLineMat = new THREE.MeshBasicMaterial({ color: 0xfacc15 });
    const postMat = new THREE.MeshStandardMaterial({ color: 0x475569, metalness: 0.5, roughness: 0.4 });
    const reflectorMat = new THREE.MeshBasicMaterial({ color: 0xfb923c });

    for (const poly of roadPolylines) {
      for (let i = 0; i < poly.length - 1; i++) {
        const a = poly[i], b = poly[i + 1], steps = 42;
        for (let s = 0; s < steps; s++) {
          const t0 = s / steps, t1 = (s + 1) / steps;
          const x0 = THREE.MathUtils.lerp(a.x, b.x, t0), z0 = THREE.MathUtils.lerp(a.y, b.y, t0);
          const x1 = THREE.MathUtils.lerp(a.x, b.x, t1), z1 = THREE.MathUtils.lerp(a.y, b.y, t1);
          const thMid = getTerrainHeight((x0 + x1) * 0.5, (z0 + z1) * 0.5);
          const y0 = getRoadSurfaceY(x0, z0), y1 = getRoadSurfaceY(x1, z1), yMid = (y0 + y1) * 0.5;
          const isBridge = (yMid - thMid) > 1.85;
          const isTunnelPass = (thMid > 30) && (s === 10 || s === 30);
          const p0 = new THREE.Vector3(x0, y0, z0), p1 = new THREE.Vector3(x1, y1, z1);
          const len = p0.distanceTo(p1) + 0.55, mid = p0.clone().add(p1).multiplyScalar(0.5);

          const segMesh = new THREE.Mesh(new THREE.BoxGeometry(8.6, isBridge ? 0.55 : 0.7, len), isBridge ? bridgeDeckMat : roadMat);
          segMesh.position.set(mid.x, mid.y - 0.18, mid.z); segMesh.lookAt(p1.x, p1.y - 0.18, p1.z);
          segMesh.receiveShadow = true; segMesh.castShadow = isBridge;
          roadGroup.add(segMesh);

          if (isBridge) {
            const pierH = Math.max(2.5, yMid - thMid + 0.4);
            const pier = new THREE.Mesh(new THREE.BoxGeometry(1.8, pierH, 1.8), retainingMat);
            pier.position.set(mid.x, thMid + pierH * 0.5 - 0.4, mid.z); pier.castShadow = true;
            roadGroup.add(pier);
          } else {
            const subWall = new THREE.Mesh(new THREE.BoxGeometry(8.2, 1.5, len * 0.96), retainingMat);
            subWall.position.set(mid.x, mid.y - 0.95, mid.z); subWall.lookAt(p1.x, p1.y - 0.95, p1.z);
            roadGroup.add(subWall);
          }

          if (isTunnelPass) {
            const portal = new THREE.Group();
            portal.position.set(mid.x, mid.y, mid.z); portal.lookAt(p1.x, p1.y, p1.z);
            const lp = new THREE.Mesh(new THREE.BoxGeometry(1.5, 5.2, 3.2), tunnelRockMat); lp.position.set(-4.8, 2.5, 0);
            const rp = new THREE.Mesh(new THREE.BoxGeometry(1.5, 5.2, 3.2), tunnelRockMat); rp.position.set(4.8, 2.5, 0);
            const cr = new THREE.Mesh(new THREE.BoxGeometry(11.4, 2.2, 3.6), tunnelRockMat); cr.position.set(0, 5.4, 0);
            portal.add(lp, rp, cr); roadGroup.add(portal);
          }

          const dirXZ = new THREE.Vector2(x1 - x0, z1 - z0).normalize();
          const perpX = -dirXZ.y, perpZ = dirXZ.x;
          for (const side of [-1, 1]) {
            const curb = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.42, len), curbMat);
            curb.position.set(mid.x + perpX * 4.35 * side, mid.y + 0.12, mid.z + perpZ * 4.35 * side);
            curb.lookAt(p1.x + perpX * 4.35 * side, p1.y + 0.12, p1.z + perpZ * 4.35 * side);
            roadGroup.add(curb);

            const edgeLine = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.12, len), edgeLineMat);
            edgeLine.position.set(mid.x + perpX * 3.7 * side, mid.y + 0.2, mid.z + perpZ * 3.7 * side);
            edgeLine.lookAt(p1.x + perpX * 3.7 * side, p1.y + 0.2, p1.z + perpZ * 3.7 * side);
            roadGroup.add(edgeLine);
          }
          if (s % 2 === 0) {
            const dash = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.14, len * 0.52), centerLineMat);
            dash.position.set(mid.x, mid.y + 0.21, mid.z); dash.lookAt(p1);
            roadGroup.add(dash);
          }
          if (s % 4 === 0) {
            const side = (s % 8 === 0) ? 1 : -1;
            const px = x0 + perpX * 4.85 * side, pz = z0 + perpZ * 4.85 * side, py = getRoadSurfaceY(px, pz) - 0.2;
            const post = new THREE.Mesh(new THREE.BoxGeometry(0.18, 1.5, 0.18), postMat); post.position.set(px, py + 0.75, pz);
            const refl = new THREE.Mesh(new THREE.BoxGeometry(0.22, 0.28, 0.22), reflectorMat); refl.position.set(px, py + 1.35, pz);
            roadGroup.add(post, refl);
          }
        }
      }
    }
    scene.add(roadGroup);

    const towerGroup = new THREE.Group();
    scene.add(towerGroup);
    const towerColMat = new THREE.MeshStandardMaterial({ color: 0x475569, roughness: 0.72, metalness: 0.35 });
    const towerDeckMat = new THREE.MeshStandardMaterial({ color: 0x334155, roughness: 0.65, metalness: 0.4 });
    const towerCabinMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.45, metalness: 0.5 });
    const projHousingMat = new THREE.MeshStandardMaterial({ color: 0x0f172a, roughness: 0.35, metalness: 0.7 });
    const projLensMat = new THREE.MeshBasicMaterial({ color: 0xfef08a });
    const searchBeams = [], searchLights = [];

    function addWatchtowerWithProjection(x, y, z, scale = 1.0, sweepPhase = 0, sweepAmp = 0.75) {
      const root = new THREE.Group();
      root.position.set(x, y, z); root.scale.setScalar(scale);
      const legH = 11.5, legGeo = new THREE.BoxGeometry(0.65, legH, 0.65);
      for (const lx of [-1.8, 1.8]) for (const lz of [-1.8, 1.8]) {
        const leg = new THREE.Mesh(legGeo, towerColMat); leg.position.set(lx, legH * 0.5, lz);
        leg.castShadow = true; leg.receiveShadow = true; root.add(leg);
      }
      const deck = new THREE.Mesh(new THREE.BoxGeometry(5.2, 0.5, 5.2), towerDeckMat); deck.position.y = legH; root.add(deck);
      const cabin = new THREE.Mesh(new THREE.BoxGeometry(3.8, 2.4, 3.8), towerCabinMat); cabin.position.y = legH + 1.45; root.add(cabin);
      const roof = new THREE.Mesh(new THREE.ConeGeometry(3.1, 1.25, 4), towerDeckMat); roof.position.y = legH + 3.25; roof.rotation.y = Math.PI * 0.25; root.add(roof);

      const turret = new THREE.Group(); turret.position.set(0, legH + 2.85, 0); root.add(turret);
      const housing = new THREE.Mesh(new THREE.BoxGeometry(1.1, 0.75, 1.35), projHousingMat); housing.position.set(0, 0.35, 0.3); turret.add(housing);
      const lens = new THREE.Mesh(new THREE.CircleGeometry(0.32, 12), projLensMat); lens.position.set(0, 0.35, 0.99); turret.add(lens);

      const beamLen = 46, beamGeo = new THREE.ConeGeometry(9.5, beamLen, 18, 1, true);
      beamGeo.translate(0, -beamLen * 0.5, 0); beamGeo.rotateX(Math.PI * 0.34);
      const beamMesh = new THREE.Mesh(beamGeo, new THREE.MeshBasicMaterial({ color: 0xfef08a, transparent: true, opacity: 0.16, side: THREE.DoubleSide, depthWrite: false }));
      beamMesh.position.set(0, 0.35, 0.95); beamMesh.visible = false; turret.add(beamMesh);

      const pLight = new THREE.PointLight(0xfef08a, 0.0, 62); pLight.position.set(0, 0.6, 1.5); turret.add(pLight);
      towerGroup.add(root);
      searchBeams.push({ turret, beamMesh, baseYaw: sweepPhase, sweepPhase, sweepAmp });
      searchLights.push(pLight);
    }

    const knpGroup = new THREE.Group();
    const knpBoothMat = new THREE.MeshStandardMaterial({ color: 0x334155, roughness: 0.65 });
    const knpBarrierMat = new THREE.MeshStandardMaterial({ color: 0xf59e0b, roughness: 0.7 });
    const supplyRingMat = new THREE.MeshBasicMaterial({ color: 0x22c55e, side: THREE.DoubleSide, transparent: true, opacity: 0.45 });
    const suspectCars = [];
    const platePool = ['47 AS 402', '73 J 189', '23 DY 814', '56 AR 309', '21 KL 671', '34 TR 925'];
    const driverPool = ['M. Kaya', 'S. Demir', 'A. Yıldız', 'H. Aksoy', 'K. Çelik', 'B. Arslan'];

    knpCheckpoints.forEach((k, kIdx) => {
      const ky = getRoadSurfaceY(k.x, k.z);
      const g = new THREE.Group(); g.position.set(k.x, ky, k.z);
      const booth = new THREE.Mesh(new THREE.BoxGeometry(3.2, 2.8, 2.6), knpBoothMat); booth.position.set(5.4, 1.4, 0); booth.castShadow = true;
      const bar1 = new THREE.Mesh(new THREE.BoxGeometry(3.4, 0.75, 0.8), knpBarrierMat); bar1.position.set(-2.2, 0.38, 1.2);
      const bar2 = new THREE.Mesh(new THREE.BoxGeometry(3.4, 0.75, 0.8), knpBarrierMat); bar2.position.set(2.2, 0.38, -1.2);
      const supplyRing = new THREE.Mesh(new THREE.RingGeometry(15.5, 17.2, 32), supplyRingMat);
      supplyRing.rotation.x = -Math.PI / 2; supplyRing.position.y = 0.25;
      g.add(booth, bar1, bar2, supplyRing); knpGroup.add(g);

      addWatchtowerWithProjection(k.x + (kIdx % 2 === 0 ? 11.5 : -11.5), getTerrainHeight(k.x + (kIdx % 2 === 0 ? 11.5 : -11.5), k.z - 8.5), k.z - 8.5, 0.92, kIdx * 1.1, 0.82);

      const sCar = new THREE.Group();
      const sBody = new THREE.Mesh(new THREE.BoxGeometry(2.0, 1.1, 4.1), new THREE.MeshStandardMaterial({ color: 0x475569, roughness: 0.5, metalness: 0.3 }));
      sBody.position.y = 0.9; sBody.castShadow = true;
      const beacon = new THREE.Mesh(new THREE.SphereGeometry(0.32, 8, 8), new THREE.MeshBasicMaterial({ color: 0xf59e0b }));
      beacon.position.set(0, 1.65, 0); sCar.add(sBody, beacon);
      const sx = k.x + (kIdx % 2 === 0 ? 10 : -10), sz = k.z + 8;
      sCar.position.set(sx, getRoadSurfaceY(sx, sz), sz);
      scene.add(sCar);

      suspectCars.push({
        mesh: sCar, knpIdx: kIdx, beacon,
        plate: platePool[kIdx % platePool.length], driver: driverPool[kIdx % driverPool.length],
        gbtStatus: (kIdx % 3 === 0) ? 'ARANMA VAR' : ((kIdx % 3 === 1) ? 'ŞÜPHELİ KARGO' : 'TEMİZ'),
        fleeing: false, fleeTimer: 0, heading: 0, arrested: false
      });
    });
    scene.add(knpGroup);

    const villageGroup = new THREE.Group();
    const villagePointLights = [];
    const wallMatA = new THREE.MeshStandardMaterial({ color: 0xc8b99e, roughness: 0.88 });
    const wallMatB = new THREE.MeshStandardMaterial({ color: 0xa39582, roughness: 0.9 });
    const roofMat = new THREE.MeshStandardMaterial({ color: 0x7c2d12, roughness: 0.75 });
    const flatRoofMat = new THREE.MeshStandardMaterial({ color: 0x57534e, roughness: 0.85 });
    const fenceMat = new THREE.MeshStandardMaterial({ color: 0x78716c, roughness: 0.9 });
    const minaretMat = new THREE.MeshStandardMaterial({ color: 0xe2e8f0, roughness: 0.65 });
    const fieldMatA = new THREE.MeshStandardMaterial({ color: 0x84743b, roughness: 0.92 });
    const fieldMatB = new THREE.MeshStandardMaterial({ color: 0x5d6e36, roughness: 0.9 });
    const hayMat = new THREE.MeshStandardMaterial({ color: 0xd9a441, roughness: 0.85 });
    const lampBulbMat = new THREE.MeshBasicMaterial({ color: 0xffd166 });

    villages.forEach((v, vIdx) => {
      const vy = getTerrainHeight(v.x, v.z);
      const vRoot = new THREE.Group(); vRoot.position.set(v.x, vy, v.z);
      const plaza = new THREE.Mesh(new THREE.CylinderGeometry(24, 26, 0.4, 12), new THREE.MeshStandardMaterial({ color: 0x78716c, roughness: 0.92 }));
      plaza.position.y = 0.1; plaza.receiveShadow = true; vRoot.add(plaza);

      for (let f = 0; f < 3; f++) {
        const fAng = vIdx * 1.1 + f * 2.1, fDist = 34 + f * 4;
        const fx = Math.cos(fAng) * fDist, fz = Math.sin(fAng) * fDist, fy = getTerrainHeight(v.x + fx, v.z + fz) - vy;
        const fieldMesh = new THREE.Mesh(new THREE.BoxGeometry(15, 0.35, 10), f % 2 === 0 ? fieldMatA : fieldMatB);
        fieldMesh.position.set(fx, fy + 0.15, fz); fieldMesh.rotation.y = fAng; vRoot.add(fieldMesh);
        for (let b = -1; b <= 1; b++) {
          const bale = new THREE.Mesh(new THREE.BoxGeometry(1.5, 1.0, 2.2), hayMat);
          bale.position.set(fx + Math.cos(fAng + Math.PI * 0.5) * b * 3.2, fy + 0.75, fz + Math.sin(fAng + Math.PI * 0.5) * b * 3.2);
          bale.rotation.y = fAng; vRoot.add(bale);
        }
      }

      for (let h = 0; h < v.houses; h++) {
        const ang = (h / v.houses) * Math.PI * 2 + vIdx * 0.5, rad = 10 + (h % 3) * 6.5;
        const hx = Math.cos(ang) * rad, hz = Math.sin(ang) * rad, hy = getTerrainHeight(v.x + hx, v.z + hz) - vy;
        const w = 4.6 + hash2(h, vIdx * 13) * 2.4, d = 4.2 + hash2(vIdx * 17, h) * 2.2, wallH = 2.6 + hash2(h * 3, vIdx) * 0.9;
        const house = new THREE.Group(); house.position.set(hx, hy, hz); house.rotation.y = -ang + Math.PI * 0.5;
        const body = new THREE.Mesh(new THREE.BoxGeometry(w, wallH, d), h % 2 === 0 ? wallMatA : wallMatB);
        body.position.y = wallH * 0.5; body.castShadow = true; body.receiveShadow = true; house.add(body);
        if (h % 3 === 0) {
          const flatR = new THREE.Mesh(new THREE.BoxGeometry(w + 0.4, 0.3, d + 0.4), flatRoofMat);
          flatR.position.y = wallH + 0.15; house.add(flatR);
        } else {
          const pitchedR = new THREE.Mesh(new THREE.ConeGeometry(Math.max(w, d) * 0.78, 1.5, 4), roofMat);
          pitchedR.position.y = wallH + 0.72; pitchedR.rotation.y = Math.PI * 0.25; house.add(pitchedR);
        }
        const yardWall = new THREE.Mesh(new THREE.BoxGeometry(w + 1.4, 1.1, 0.35), fenceMat);
        yardWall.position.set(0, 0.55, d * 0.5 + 1.2); house.add(yardWall);
        if (h % 2 === 0) {
          const pole = new THREE.Mesh(new THREE.BoxGeometry(0.16, 4.2, 0.16), postMat); pole.position.set(w * 0.5 + 1.2, 2.1, d * 0.5 + 1.2);
          const bulb = new THREE.Mesh(new THREE.SphereGeometry(0.32, 8, 8), lampBulbMat); bulb.position.set(w * 0.5 + 1.2, 4.3, d * 0.5 + 1.2);
          house.add(pole, bulb);
        }
        vRoot.add(house);
      }

      const vLight = new THREE.PointLight(0xffb74d, 1.5, 50); vLight.position.set(0, 5.5, 0);
      vRoot.add(vLight); villagePointLights.push(vLight);

      if (v.hasMinaret) {
        const mosqueBody = new THREE.Mesh(new THREE.BoxGeometry(6.5, 3.8, 6.5), minaretMat); mosqueBody.position.set(0, 1.9, 0);
        const dome = new THREE.Mesh(new THREE.SphereGeometry(2.4, 12, 10), minaretMat); dome.position.set(0, 3.8, 0); dome.scale.set(1, 0.65, 1);
        const minaret = new THREE.Mesh(new THREE.CylinderGeometry(0.55, 0.75, 11, 10), minaretMat); minaret.position.set(3.6, 5.5, -2.5);
        vRoot.add(mosqueBody, dome, minaret);
      }
      villageGroup.add(vRoot);
    });
    scene.add(villageGroup);

    const photoMarker = new THREE.Group();
    const photoRing = new THREE.Mesh(new THREE.RingGeometry(8.5, 10.5, 32), new THREE.MeshBasicMaterial({ color: 0x38bdf8, side: THREE.DoubleSide }));
    photoRing.rotation.x = -Math.PI / 2; photoRing.position.y = 0.7; photoMarker.add(photoRing);
    scene.add(photoMarker);

    const fireGroup = new THREE.Group(); fireGroup.visible = false;
    const fireFlames = [], smokePuffs = [];
    for (let f = 0; f < 6; f++) {
      const cone = new THREE.Mesh(new THREE.ConeGeometry(1.4 + (f % 2) * 0.5, 4.2 + f * 0.5, 7), new THREE.MeshBasicMaterial({ color: f % 2 === 0 ? 0xff5500 : 0xfacc15, transparent: true, opacity: 0.9 }));
      const ang = (f / 6) * Math.PI * 2, rad = 4.5 + (f % 3) * 2.5;
      cone.position.set(Math.cos(ang) * rad, 2.2, Math.sin(ang) * rad); fireGroup.add(cone);
      fireFlames.push({ mesh: cone, baseRad: rad, ang, phase: f * 1.1 });
    }
    for (let sm = 0; sm < 5; sm++) {
      const puff = new THREE.Mesh(new THREE.DodecahedronGeometry(1.4 + sm * 0.35, 0), new THREE.MeshBasicMaterial({ color: 0x334155, transparent: true, opacity: 0.45 }));
      puff.position.set((sm - 2) * 1.6, 5.5 + sm * 1.8, (sm % 2) * 1.4); fireGroup.add(puff);
      smokePuffs.push({ mesh: puff, offset: sm * 1.3 });
    }
    const fireLight = new THREE.PointLight(0xff5500, 3.8, 58); fireLight.position.set(0, 6.0, 0); fireGroup.add(fireLight);
    scene.add(fireGroup);

    const instancedGroup = new THREE.Group();
    scene.add(instancedGroup);

    function build450kRockInstances() {
      instancedGroup.clear();
      const dummy = new THREE.Object3D(), cInst = new THREE.Color();
      const rockCount = 210000, boulderCount = 145000, stoneBlockCount = 95000;

      const rockInst = new THREE.InstancedMesh(new THREE.DodecahedronGeometry(1.15, 0), new THREE.MeshStandardMaterial({ roughness: 0.88, metalness: 0.12 }), rockCount);
      rockInst.receiveShadow = true;
      for (let i = 0; i < rockCount; i++) {
        const rx = (hash2(i * 1.13, 3.7) - 0.5) * WORLD_SIZE * 0.96, rz = (hash2(7.9, i * 1.41) - 0.5) * WORLD_SIZE * 0.96;
        const ry = getTerrainHeight(rx, rz);
        const blocked = distToAnyRoad(rx, rz) < 11.5 || distToAnyVillage(rx, rz) < 42;
        const hBias = THREE.MathUtils.clamp((ry - 8) / 56, 0.25, 1.55);
        const sx = blocked ? 0.001 : (1.0 + hash2(i, 11.2) * 3.5) * hBias;
        const sy = blocked ? 0.001 : (1.1 + hash2(i, 17.8) * 5.4) * hBias;
        const sz = blocked ? 0.001 : (1.0 + hash2(i, 23.4) * 3.5) * hBias;
        dummy.position.set(rx, ry + sy * 0.25, rz);
        dummy.rotation.set((hash2(i, 31) - 0.5) * 0.85, hash2(i, 37) * Math.PI * 2, (hash2(i, 41) - 0.5) * 0.85);
        dummy.scale.set(sx, sy, sz); dummy.updateMatrix(); rockInst.setMatrixAt(i, dummy.matrix);
        const tone = 0.35 + hash2(i, 53) * 0.25 + hBias * 0.15;
        cInst.setRGB(tone * 1.06, tone * 1.0, tone * 0.92); rockInst.setColorAt(i, cInst);
      }
      rockInst.instanceMatrix.needsUpdate = true;
      if (rockInst.instanceColor) rockInst.instanceColor.needsUpdate = true;
      instancedGroup.add(rockInst);

      const boulderInst = new THREE.InstancedMesh(new THREE.IcosahedronGeometry(0.75, 0), new THREE.MeshStandardMaterial({ roughness: 0.9, metalness: 0.08 }), boulderCount);
      boulderInst.receiveShadow = true;
      for (let i = 0; i < boulderCount; i++) {
        const bx = (hash2(i * 2.3, 81.1) - 0.5) * WORLD_SIZE * 0.96, bz = (hash2(91.4, i * 2.7) - 0.5) * WORLD_SIZE * 0.96;
        const by = getTerrainHeight(bx, bz);
        const blocked = distToAnyRoad(bx, bz) < 9.5 || distToAnyVillage(bx, bz) < 42;
        const s = blocked ? 0.001 : (0.68 + hash2(i, 99.3) * 2.1);
        dummy.position.set(bx, by + s * 0.15, bz);
        dummy.rotation.set(hash2(i, 101) * 3, hash2(i, 107) * 3, hash2(i, 113) * 3);
        dummy.scale.set(s * 1.25, s * 0.78, s); dummy.updateMatrix(); boulderInst.setMatrixAt(i, dummy.matrix);
        const g = 0.32 + hash2(i, 127) * 0.25;
        cInst.setRGB(g * 1.03, g * 0.98, g * 0.92); boulderInst.setColorAt(i, cInst);
      }
      boulderInst.instanceMatrix.needsUpdate = true;
      if (boulderInst.instanceColor) boulderInst.instanceColor.needsUpdate = true;
      instancedGroup.add(boulderInst);

      const stoneBlockInst = new THREE.InstancedMesh(new THREE.BoxGeometry(0.95, 0.65, 0.85), new THREE.MeshStandardMaterial({ roughness: 0.86, metalness: 0.1 }), stoneBlockCount);
      stoneBlockInst.receiveShadow = true;
      for (let i = 0; i < stoneBlockCount; i++) {
        const sxPos = (hash2(i * 3.7, 401.3) - 0.5) * WORLD_SIZE * 0.96, szPos = (hash2(409.7, i * 3.9) - 0.5) * WORLD_SIZE * 0.96;
        const syPos = getTerrainHeight(sxPos, szPos);
        const blocked = distToAnyRoad(sxPos, szPos) < 9.0 || distToAnyVillage(sxPos, szPos) < 40;
        const sc = blocked ? 0.001 : (0.62 + hash2(i, 419.1) * 1.75);
        dummy.position.set(sxPos, syPos + sc * 0.18, szPos);
        dummy.rotation.set((hash2(i, 431) - 0.5) * 0.4, hash2(i, 433) * Math.PI * 2, (hash2(i, 439) - 0.5) * 0.4);
        dummy.scale.set(sc * 1.2, sc * 0.85, sc); dummy.updateMatrix(); stoneBlockInst.setMatrixAt(i, dummy.matrix);
        const t = 0.36 + hash2(i, 449) * 0.22;
        cInst.setRGB(t * 1.05, t * 1.01, t * 0.95); stoneBlockInst.setColorAt(i, cInst);
      }
      stoneBlockInst.instanceMatrix.needsUpdate = true;
      if (stoneBlockInst.instanceColor) stoneBlockInst.instanceColor.needsUpdate = true;
      instancedGroup.add(stoneBlockInst);

      state.totalObjects = rockCount + boulderCount + stoneBlockCount;
      document.getElementById('hud-objs').textContent = state.totalObjects.toLocaleString('tr-TR');
    }
    build450kRockInstances();

    const outpostGroup = new THREE.Group();
    const ox = 240, oz = 220, oy = getTerrainHeight(240, 220);
    outpostGroup.position.set(ox, oy, oz);
    const basePad = new THREE.Mesh(new THREE.CylinderGeometry(20, 22, 1.5, 8), new THREE.MeshStandardMaterial({ color: 0x475569, roughness: 0.85 }));
    basePad.position.y = 0.5; basePad.receiveShadow = true; outpostGroup.add(basePad);
    const outpostRing = new THREE.Mesh(new THREE.RingGeometry(24, 26.2, 36), supplyRingMat);
    outpostRing.rotation.x = -Math.PI / 2; outpostRing.position.y = 0.4; outpostGroup.add(outpostRing);
    const tower = new THREE.Mesh(new THREE.BoxGeometry(5, 10, 5), new THREE.MeshStandardMaterial({ color: 0x64748b, roughness: 0.7 }));
    tower.position.set(-6, 5.5, -4); tower.castShadow = true; outpostGroup.add(tower);
    const hangar = new THREE.Mesh(new THREE.BoxGeometry(10, 4.5, 6.5), new THREE.MeshStandardMaterial({ color: 0x334155, roughness: 0.75 }));
    hangar.position.set(5, 2.6, 3); hangar.castShadow = true; outpostGroup.add(hangar);
    scene.add(outpostGroup);
    addWatchtowerWithProjection(ox + 12.5, oy, oz - 11.5, 1.25, 0.4, 1.15);

    const civilCars = [];
    const carPalette = [0xd97706, 0x2563eb, 0xdc2626, 0xe2e8f0, 0x10b981, 0xf59e0b];
    carPalette.forEach((colHex, idx) => {
      const car = new THREE.Group();
      const body = new THREE.Mesh(new THREE.BoxGeometry(1.9, 0.85, 3.6), new THREE.MeshStandardMaterial({ color: colHex, roughness: 0.4, metalness: 0.3 }));
      body.position.y = 0.85; body.castShadow = true;
      const top = new THREE.Mesh(new THREE.BoxGeometry(1.65, 0.65, 1.8), new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.25, metalness: 0.6 }));
      top.position.set(0, 1.55, -0.15); car.add(body, top); scene.add(car);
      civilCars.push({ mesh: car, polyIdx: idx % roadPolylines.length, t: 0.12 + (idx % 4) * 0.2, dir: idx % 2 === 0 ? 1 : -1, speed: 0.035 + (idx % 3) * 0.007 });
    });

    function createHeadlightBeam() {
      const beamGeo = new THREE.ConeGeometry(3.2, 16, 12, 1, true);
      beamGeo.rotateX(Math.PI / 2); beamGeo.translate(0, 0, 8);
      const beam = new THREE.Mesh(beamGeo, new THREE.MeshBasicMaterial({ color: 0xfef08a, transparent: true, opacity: 0.18, side: THREE.DoubleSide, depthWrite: false }));
      beam.position.set(0, 1.2, 2.0); beam.visible = false;
      return beam;
    }

    const patrolRoot = new THREE.Group();
    const patrolBody = new THREE.Group();
    patrolRoot.add(patrolBody);
    const chassisMesh = new THREE.Mesh(new THREE.BoxGeometry(2.3, 1.05, 4.4), new THREE.MeshStandardMaterial({ color: 0x1e3a8a, roughness: 0.35, metalness: 0.5 }));
    chassisMesh.position.y = 1.15; chassisMesh.castShadow = true; patrolBody.add(chassisMesh);
    const stripeMesh = new THREE.Mesh(new THREE.BoxGeometry(2.36, 0.24, 4.3), new THREE.MeshStandardMaterial({ color: 0xf8fafc, roughness: 0.4 }));
    stripeMesh.position.y = 1.18; patrolBody.add(stripeMesh);
    const cabinMesh = new THREE.Mesh(new THREE.BoxGeometry(2.05, 0.82, 2.1), new THREE.MeshStandardMaterial({ color: 0x334155, roughness: 0.28, metalness: 0.55 }));
    cabinMesh.position.set(0, 1.95, 0.25); cabinMesh.castShadow = true; patrolBody.add(cabinMesh);
    const sirenBlue = new THREE.Mesh(new THREE.BoxGeometry(0.55, 0.25, 0.35), new THREE.MeshBasicMaterial({ color: 0x38bdf8 }));
    sirenBlue.position.set(-0.35, 2.48, 0.25);
    const sirenRed = new THREE.Mesh(new THREE.BoxGeometry(0.55, 0.25, 0.35), new THREE.MeshBasicMaterial({ color: 0xef4444 }));
    sirenRed.position.set(0.35, 2.48, 0.25);
    patrolBody.add(sirenBlue, sirenRed);
    const patrolBeam = createHeadlightBeam(); patrolBody.add(patrolBeam);

    const wheels = [];
    const wheelGeo = new THREE.CylinderGeometry(0.62, 0.62, 0.48, 14); wheelGeo.rotateZ(Math.PI / 2);
    const wheelMat = new THREE.MeshStandardMaterial({ color: 0x0f172a, roughness: 0.85 });
    [[-1.22, 0.62, 1.45], [1.22, 0.62, 1.45], [-1.22, 0.62, -1.45], [1.22, 0.62, -1.45]].forEach(([wx, wy, wz]) => {
      const w = new THREE.Mesh(wheelGeo, wheelMat); w.position.set(wx, wy, wz); w.castShadow = true;
      patrolRoot.add(w); wheels.push(w);
    });
    patrolRoot.position.set(230, getTerrainHeight(230, 210), 210);
    scene.add(patrolRoot);
    const patrolPhys = { speed: 0, heading: -2.35, roll: 0, pitch: 0, wheelSpin: 0 };

    const supportRoot = new THREE.Group();
    const supHull = new THREE.Mesh(new THREE.BoxGeometry(2.4, 1.15, 4.6), new THREE.MeshStandardMaterial({ color: 0x273549, roughness: 0.38, metalness: 0.5 }));
    supHull.position.y = 1.2; supHull.castShadow = true; supportRoot.add(supHull);
    const supCabin = new THREE.Mesh(new THREE.BoxGeometry(2.1, 0.85, 2.2), new THREE.MeshStandardMaterial({ color: 0x3b4d66, roughness: 0.3, metalness: 0.55 }));
    supCabin.position.set(0, 2.05, 0.2); supCabin.castShadow = true; supportRoot.add(supCabin);
    const supSirenL = new THREE.Mesh(new THREE.BoxGeometry(0.55, 0.26, 0.35), new THREE.MeshBasicMaterial({ color: 0x38bdf8 }));
    supSirenL.position.set(-0.35, 2.58, 0.2);
    const supSirenR = new THREE.Mesh(new THREE.BoxGeometry(0.55, 0.26, 0.35), new THREE.MeshBasicMaterial({ color: 0xf97316 }));
    supSirenR.position.set(0.35, 2.58, 0.2);
    supportRoot.add(supSirenL, supSirenR);
    const supportBeam = createHeadlightBeam(); supportRoot.add(supportBeam);
    const supWheels = [];
    [[-1.25, 0.62, 1.48], [1.25, 0.62, 1.48], [-1.25, 0.62, -1.48], [1.25, 0.62, -1.48]].forEach(([wx, wy, wz]) => {
      const w = new THREE.Mesh(wheelGeo, wheelMat); w.position.set(wx, wy, wz); w.castShadow = true;
      supportRoot.add(w); supWheels.push(w);
    });
    const supHomeX = 420, supHomeZ = 140;
    supportRoot.position.set(supHomeX, getRoadSurfaceY(supHomeX, supHomeZ) - 0.15, supHomeZ);
    scene.add(supportRoot);

    const supportState = {
      status: 'HAZIR', originName: 'KNP-3 Doğu Geçidi', homeX: supHomeX, homeZ: supHomeZ,
      x: supHomeX, z: supHomeZ, targetX: supHomeX, targetZ: supHomeZ, heading: 0, fireCooldown: 0
    };

    function dispatchBackupTo(tx, tz, reasonText) {
      let bestOrigin = { name: 'KNP-3 Doğu Geçidi', x: supHomeX, z: supHomeZ };
      let bestDist = Math.hypot(supHomeX - tx, supHomeZ - tz);
      for (const k of knpCheckpoints) {
        const d = Math.hypot(k.x - tx, k.z - tz);
        if (d < bestDist) { bestDist = d; bestOrigin = { name: k.name, x: k.x, z: k.z }; }
      }
      if (supportState.status === 'HAZIR') {
        supportState.homeX = bestOrigin.x; supportState.homeZ = bestOrigin.z;
        supportState.x = bestOrigin.x; supportState.z = bestOrigin.z;
        supportState.originName = bestOrigin.name;
      }
      supportState.targetX = tx; supportState.targetZ = tz;
      supportState.status = 'İNTİKALDE';
      document.getElementById('hud-support').textContent = `İNTİKAL (${bestOrigin.name.split(' ')[0]})`;
      setToast(`${reasonText} Destek-02 ${bestOrigin.name} noktasından sevk edildi.`);
    }

    const uavRoot = new THREE.Group();
    const uavFuselage = new THREE.Mesh(new THREE.ConeGeometry(0.7, 3.6, 8), new THREE.MeshStandardMaterial({ color: 0xe2e8f0, roughness: 0.35, metalness: 0.35 }));
    uavFuselage.rotation.x = Math.PI / 2; uavFuselage.castShadow = true; uavRoot.add(uavFuselage);
    const uavWing = new THREE.Mesh(new THREE.BoxGeometry(7.8, 0.14, 1.2), new THREE.MeshStandardMaterial({ color: 0xcbd5e1, roughness: 0.4 }));
    uavWing.position.set(0, 0.08, 0.2); uavWing.castShadow = true; uavRoot.add(uavWing);
    const uavTail = new THREE.Mesh(new THREE.BoxGeometry(2.4, 0.12, 0.65), new THREE.MeshStandardMaterial({ color: 0x0284c7, roughness: 0.4 }));
    uavTail.position.set(0, 0.25, -1.55); uavRoot.add(uavTail);
    const propMesh = new THREE.Mesh(new THREE.BoxGeometry(1.8, 0.05, 0.14), new THREE.MeshBasicMaterial({ color: 0x0f172a }));
    propMesh.position.set(0, 0, 1.88); uavRoot.add(propMesh);

    const scanRing = new THREE.Mesh(new THREE.RingGeometry(13.5, 14.8, 36), new THREE.MeshBasicMaterial({ color: 0x38bdf8, side: THREE.DoubleSide, transparent: true, opacity: 0.55 }));
    scanRing.rotation.x = -Math.PI / 2; scene.add(scanRing);

    const uavState = { x: 160, z: 150, alt: 64, heading: -2.4, speed: 0, bank: 0, pitch: 0 };
    uavRoot.position.set(uavState.x, getTerrainHeight(uavState.x, uavState.z) + uavState.alt, uavState.z);
    scene.add(uavRoot);

    // FPS silah modeli (Asayiş-01 / yaya çatışma modu için)
    const fpsGunGroup = new THREE.Group();
    const gunRec = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.12, 0.42), new THREE.MeshStandardMaterial({ color: 0x1e293b, metalness: 0.85, roughness: 0.25 }));
    gunRec.position.set(0, 0, -0.14);
    const gunMuzzleFlash = new THREE.Mesh(new THREE.SphereGeometry(0.08, 6, 6), new THREE.MeshBasicMaterial({ color: 0xfde047 }));
    gunMuzzleFlash.position.set(0, 0.02, -0.4); gunMuzzleFlash.visible = false;
    fpsGunGroup.add(gunRec, gunMuzzleFlash);
    fpsGunGroup.visible = false;
    scene.add(fpsGunGroup);
    let gunRecoil = 0, flashFrames = 0;

    const lockGroup = new THREE.Group(); lockGroup.visible = false;
    const lockRing = new THREE.Mesh(new THREE.RingGeometry(3.5, 4.6, 28), new THREE.MeshBasicMaterial({ color: 0xef4444, side: THREE.DoubleSide }));
    lockRing.rotation.x = -Math.PI / 2; lockRing.position.y = 0.6;
    const lockBeam = new THREE.Mesh(new THREE.CylinderGeometry(0.2, 0.2, 42, 8), new THREE.MeshBasicMaterial({ color: 0xef4444, transparent: true, opacity: 0.45 }));
    lockBeam.position.y = 21; lockGroup.add(lockRing, lockBeam); scene.add(lockGroup);

    const laserBeamMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.11, 1, 8), new THREE.MeshBasicMaterial({ color: 0xff2a2a, transparent: true, opacity: 0.85 }));
    laserBeamMesh.visible = false; scene.add(laserBeamMesh);

    function updateLaserBeam() {
      if (!state.lockedPos) { laserBeamMesh.visible = false; return; }
      const start = uavRoot.position.clone();
      const end = new THREE.Vector3(state.lockedPos.x, state.lockedPos.y + 0.5, state.lockedPos.z);
      const dist = start.distanceTo(end);
      if (dist < 0.5) { laserBeamMesh.visible = false; return; }
      laserBeamMesh.visible = true;
      laserBeamMesh.position.copy(start).add(end).multiplyScalar(0.5);
      laserBeamMesh.scale.set(1, dist, 1);
      laserBeamMesh.quaternion.setFromUnitVectors(new THREE.Vector3(0, 1, 0), end.clone().sub(start).normalize());
      laserBeamMesh.material.opacity = 0.68 + Math.sin(state.elapsed * 18) * 0.22;
    }

    function createHumanSilhouette(material, heatMat) {
      const person = new THREE.Group();
      const torso = new THREE.Mesh(new THREE.BoxGeometry(0.76, 1.05, 0.44), material); torso.position.y = 1.25; torso.castShadow = true; person.add(torso);
      const head = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.44, 0.42), material); head.position.y = 2.02; head.castShadow = true; person.add(head);
      const legGeo = new THREE.BoxGeometry(0.28, 0.78, 0.32);
      const leftLeg = new THREE.Mesh(legGeo, material); leftLeg.position.set(-0.2, 0.39, 0); leftLeg.castShadow = true;
      const rightLeg = new THREE.Mesh(legGeo, material); rightLeg.position.set(0.2, 0.39, 0); rightLeg.castShadow = true;
      person.add(leftLeg, rightLeg);
      const heatCore = new THREE.Mesh(new THREE.BoxGeometry(1.15, 2.25, 1.15), heatMat); heatCore.position.y = 1.2; person.add(heatCore);
      return { person, leftLeg, rightLeg };
    }

    const threats = [];
    const baseThreatPool = [
      { name: 'Terör Unsuru-1', zone: 'Vadi Köyü' }, { name: 'Terör Unsuru-2', zone: 'Keban Kıyı Köyü' },
      { name: 'Terör Unsuru-3', zone: 'Sırt Mezrası' }, { name: 'Terör Unsuru-4', zone: 'Geçit Köyü' },
      { name: 'Terör Unsuru-5', zone: 'Doğu Yayla Köyü' }, { name: 'Terör Unsuru-6', zone: 'Batı Baraj Köyü' }
    ];

    function clearThreats() {
      for (const t of threats) scene.remove(t.group);
      threats.length = 0;
    }

    function spawnMissionThreats(count, focusVillage, zoneName) {
      clearThreats();
      for (let i = 0; i < count; i++) {
        const tpl = baseThreatPool[i % baseThreatPool.length];
        const spreadAng = i * 1.45 + state.missionIdx * 0.5, spreadRad = 18 + (i % 4) * 12;
        const tx = THREE.MathUtils.clamp(focusVillage.x + Math.cos(spreadAng) * spreadRad, -WORLD_SIZE * 0.44, WORLD_SIZE * 0.44);
        const tz = THREE.MathUtils.clamp(focusVillage.z + Math.sin(spreadAng) * spreadRad, -WORLD_SIZE * 0.44, WORLD_SIZE * 0.44);
        const bodyMat = new THREE.MeshStandardMaterial({ color: 0x3f4a22, roughness: 0.88, transparent: true, opacity: 0.9 });
        const heatMat = new THREE.MeshBasicMaterial({ color: 0xff5a00, transparent: true, opacity: 0.0, depthWrite: false });
        const { person, leftLeg, rightLeg } = createHumanSilhouette(bodyMat, heatMat);
        const ty = getTerrainHeight(tx, tz);
        person.position.set(tx, ty, tz); scene.add(person);
        threats.push({
          id: i + 1, name: `${tpl.name} #${i + 1}`, zone: zoneName, x: tx, z: tz, y: ty,
          group: person, leftLeg, rightLeg, bodyMat, heatMat,
          state: 'MOVE', stateTimer: 2.2 + Math.random() * 3.0, heading: spreadAng,
          walkPhase: Math.random() * Math.PI * 2, detected: false, eliminated: false
        });
      }
    }

    function startVillageFire(v) {
      fireState.active = true; fireState.x = v.x; fireState.z = v.z; fireState.villageName = v.name;
      fireState.intensity = 100; fireState.extinguishProgress = 0;
      fireGroup.position.set(v.x, getTerrainHeight(v.x, v.z), v.z);
      fireGroup.scale.setScalar(1); fireGroup.visible = true;
      document.getElementById('hud-fire').textContent = `${v.name} (100%)`;
    }

    function extinguishFireStep(amount) {
      if (!fireState.active) return;
      fireState.extinguishProgress += amount;
      fireState.intensity = Math.max(0, Math.round(100 - fireState.extinguishProgress));
      document.getElementById('hud-fire').textContent = fireState.intensity > 0 ? `${fireState.villageName} (${fireState.intensity}%)` : 'SÖNDÜRÜLDÜ';
      fireGroup.scale.setScalar(Math.max(0.15, fireState.intensity / 100));
      if (fireState.intensity <= 0) {
        fireState.active = false; fireGroup.visible = false; fireGroup.scale.setScalar(1);
        state.score += 30; state.money += 2500; state.morale = Math.min(100, state.morale + 5);
        document.getElementById('hud-fire').textContent = 'YOK';
        setToast(`${fireState.villageName} yangını söndürüldü! (+30 Asayiş, +2.500 TL)`);
        if (MISSIONS_20[state.missionIdx].type === 'FIRE_RAID') {
          state.missionProgress = Math.max(state.missionProgress, 1);
          checkMissionCompletion();
        }
        writeSaveData(); updateMissionUI();
      }
    }

    const pickerPopover = document.getElementById('mission-picker-popover');
    const pickerList = document.getElementById('mission-picker-list');

    function renderMissionPicker() {
      pickerList.innerHTML = '';
      MISSIONS_20.forEach((m, idx) => {
        if (state.missionFilter !== 'ALL' && m.type !== state.missionFilter) return;
        const isDone = completedSet.has(idx);
        const btn = document.createElement('button');
        btn.className = `mission-item-btn ${idx === state.missionIdx ? 'current' : ''} ${isDone ? 'done' : ''}`;
        btn.innerHTML = `<div class="mission-item-top"><span>GÖREV ${idx + 1} ${isDone ? '✓' : ''}</span><span class="mission-item-badge">${m.badge}</span></div><div class="mission-item-title">${m.title}</div>`;
        btn.addEventListener('click', () => {
          applyMission(idx); pickerPopover.classList.remove('open');
          soundEngine.lockBeep(); setToast(`Görev ${idx + 1}/20 seçildi: ${m.title}`);
        });
        pickerList.appendChild(btn);
      });
    }

    document.querySelectorAll('.filter-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active'); state.missionFilter = btn.dataset.filter; renderMissionPicker();
      });
    });
    document.getElementById('btn-mission-picker').addEventListener('click', () => { renderMissionPicker(); pickerPopover.classList.toggle('open'); });
    document.getElementById('btn-close-picker').addEventListener('click', () => pickerPopover.classList.remove('open'));

    function focusUnitsToward(tx, tz) {
      if (state.mode === 'UAV') {
        if (Math.hypot(tx - uavState.x, tz - uavState.z) > 12) uavState.heading = Math.atan2(tx - uavState.x, tz - uavState.z);
      } else {
        if (Math.hypot(tx - patrolRoot.position.x, tz - patrolRoot.position.z) > 10) patrolPhys.heading = Math.atan2(tx - patrolRoot.position.x, tz - patrolRoot.position.z);
      }
    }

    function applyMission(idx) {
      state.missionIdx = ((idx % MISSIONS_20.length) + MISSIONS_20.length) % MISSIONS_20.length;
      const m = MISSIONS_20[state.missionIdx];
      state.missionProgress = 0; state.missionTarget = m.targetCount || 1;
      clearThreats(); fireState.active = false; fireGroup.visible = false;
      document.getElementById('hud-fire').textContent = 'YOK';

      if (m.type === 'PHOTO') {
        const sp = photoSpots[m.spotIdx % photoSpots.length];
        photoMarker.position.set(sp.x, getTerrainHeight(sp.x, sp.z), sp.z); photoMarker.visible = true;
        setLockPoint(sp.x, sp.z, sp.name, true); focusUnitsToward(sp.x, sp.z);
      } else photoMarker.visible = false;

      if (m.type === 'SEARCH_KNP') {
        const k = knpCheckpoints[m.knpIdx % knpCheckpoints.length];
        setLockPoint(k.x, k.z, k.name, true); focusUnitsToward(k.x, k.z);
      }

      if (m.type === 'ELIMINATE' || m.type === 'FIRE_RAID') {
        const v = villages[m.anchorIdx % villages.length];
        state.missionTarget = m.threatCount;
        spawnMissionThreats(m.threatCount, v, m.zoneName);
        if (m.raidFire) startVillageFire(v);
        setLockPoint(v.x, v.z, v.name, true); focusUnitsToward(v.x, v.z);
      }
      writeSaveData(); renderMissionPicker(); updateMissionUI();
    }

    function checkMissionCompletion() {
      const m = MISSIONS_20[state.missionIdx];
      let done = false;
      if (m.type === 'PHOTO' || m.type === 'SEARCH_KNP') done = state.missionProgress >= state.missionTarget;
      else if (m.type === 'ELIMINATE') {
        state.missionProgress = m.threatCount - threats.filter(t => !t.eliminated).length;
        done = threats.filter(t => !t.eliminated).length === 0;
      } else if (m.type === 'FIRE_RAID') {
        const eliminatedCount = m.threatCount - threats.filter(t => !t.eliminated).length;
        state.missionProgress = eliminatedCount + (fireState.active ? 0 : 1);
        state.missionTarget = m.threatCount + 1;
        done = threats.filter(t => !t.eliminated).length === 0 && !fireState.active;
      }

      if (done) {
        completedSet.add(state.missionIdx);
        soundEngine.missionComplete();
        state.score += 50; state.money += 5000; state.population += 45; state.morale = Math.min(100, state.morale + 6);
        const completedNum = state.missionIdx + 1;
        const nextIdx = (state.missionIdx + 1) % MISSIONS_20.length;
        if (completedNum === MISSIONS_20.length) {
          state.day += 1;
          setToast(`20. görev tamamlandı! Yeni gün (${state.day}) başladı (+50 Asayiş, +5.000 TL).`);
        } else {
          setToast(`Görev ${completedNum}/20 tamamlandı (+50 Asayiş, +5.000 TL)! Sıradaki göreve geçildi.`);
        }
        writeSaveData(); applyMission(nextIdx);
      }
    }

    function captureUAVPhoto() {
      recordInteraction('photo');
      const m = MISSIONS_20[state.missionIdx];
      const sp = m.type === 'PHOTO' ? photoSpots[m.spotIdx % photoSpots.length] : photoSpots[state.missionIdx % photoSpots.length];
      const dist = Math.hypot(uavState.x - sp.x, uavState.z - sp.z);
      if (dist > 115) {
        setToast(`Görüntü noktasına uzak (${Math.round(dist)}m). ${sp.name} üzerine uçun.`);
        return;
      }
      soundEngine.shutter();
      const flash = document.getElementById('photo-flash');
      flash.classList.add('active'); setTimeout(() => flash.classList.remove('active'), 140);
      state.score += 20; state.money += 1500;
      if (m.type === 'PHOTO') {
        state.missionProgress += 1;
        setToast(`${sp.name} görüntüsü alındı! (+20 Asayiş, +1.500 TL)`);
        checkMissionCompletion();
      } else {
        setToast(`${sp.name} bölgesi görüntülendi (+20 Asayiş).`);
      }
      writeSaveData(); updateMissionUI();
    }

    let activeSuspectIdx = 0;
    function openKnpPanel(idx) {
      activeSuspectIdx = idx;
      const sc = suspectCars[idx];
      const k = knpCheckpoints[idx];
      document.getElementById('knp-panel').classList.add('open');
      document.getElementById('knp-details').innerHTML =
        `<div><b>Nokta:</b> ${k.name} • <b>Plaka:</b> ${sc.plate}</div>` +
        `<div><b>Sürücü:</b> ${sc.driver} • <b>GBT:</b> <span style="color:${sc.gbtStatus === 'TEMİZ' ? '#4ade80' : '#f87171'};font-weight:700;">${sc.gbtStatus}</span></div>`;
      document.getElementById('knp-dialogue').textContent = `${sc.driver} (${sc.plate}): "Buyurun memurum, kontrol için hazırım."`;
    }

    function handleKnpActionKey(key) {
      const sc = suspectCars[activeSuspectIdx];
      if (!sc) return;
      if (key === '1') {
        document.getElementById('knp-dialogue').textContent = `${sc.driver}: "Teşekkür ederim memurum, geçiş izni verildi."`;
        soundEngine.tone(620, 0.08, 'sine', 0.06);
      } else if (key === '2') {
        document.getElementById('knp-dialogue').textContent = sc.gbtStatus !== 'TEMİZ'
          ? `Bagaj/Kargo Kontrolü: ${sc.plate} aracında kayıt/şüpheli bulgu mevcut! [4] ile tutuklayabilirsiniz.`
          : `Bagaj/Kargo Kontrolü: ${sc.plate} aracında şüpheli yük yok.`;
      } else if (key === '3') {
        document.getElementById('knp-dialogue').textContent = `${sc.driver}: "Tamam memurum, aracı emniyet şeridine çektim."`;
      } else if (key === '4') {
        sc.arrested = true; sc.fleeing = false;
        state.money += 5000; state.score += 30;
        recordInteraction('arrest');
        document.getElementById('knp-dialogue').textContent = `${sc.driver} (${sc.plate}) tutuklandı! Merkez ekibine sevk edildi (+5.000 TL).`;
        setToast(`${sc.plate} plakalı şüpheli tutuklandı (+5.000 TL, +30 Asayiş).`);
        writeSaveData(); updateMissionUI();
      } else if (key === '5') {
        document.getElementById('knp-dialogue').textContent = `Telsiz Teyidi: ${sc.plate} / ${sc.driver} -> ${sc.gbtStatus}.`;
      } else if (key === '6') {
        document.getElementById('knp-dialogue').textContent = sc.gbtStatus !== 'TEMİZ'
          ? `K9 Birimi: ${sc.plate} çevresinde tepki verdi! [4] ile tutuklama yapın.`
          : `K9 Birimi: ${sc.plate} için negatif.`;
      }
    }

    function searchAtKNP() {
      recordInteraction('knp');
      const px = patrolRoot.position.x, pz = patrolRoot.position.z;
      const m = MISSIONS_20[state.missionIdx];
      let nearKnpIdx = -1;
      for (let i = 0; i < knpCheckpoints.length; i++) {
        if (Math.hypot(px - knpCheckpoints[i].x, pz - knpCheckpoints[i].z) < 48) { nearKnpIdx = i; break; }
      }
      if (nearKnpIdx === -1) {
        setToast('KNP kontrol noktasına yaklaşın (KNP-1..KNP-6).');
        return;
      }
      const nearKnp = knpCheckpoints[nearKnpIdx], sc = suspectCars[nearKnpIdx];
      soundEngine.gbtAlert(sc.gbtStatus !== 'TEMİZ');
      openKnpPanel(nearKnpIdx);

      if (sc.gbtStatus === 'ARANMA VAR') {
        sc.fleeing = true; sc.fleeTimer = 5.0; sc.heading = Math.random() * Math.PI * 2;
        state.score += 30;
      } else if (sc.gbtStatus === 'ŞÜPHELİ KARGO') {
        state.score += 25;
      } else {
        state.score += 15;
      }

      if (m.type === 'SEARCH_KNP') {
        state.missionProgress += 1;
        setToast(`${nearKnp.name} GBT/araç araması yapıldı (${state.missionProgress}/${state.missionTarget}).`);
        checkMissionCompletion();
      } else {
        setToast(`${nearKnp.name} noktasında ${sc.plate} plakalı araç GBT sorgulandı.`);
      }
      writeSaveData(); updateMissionUI();
    }

    const activeBombs = [], explosions = [], tracers = [];
    const bombGeo = new THREE.CylinderGeometry(0.3, 0.38, 1.3, 10);
    const bombMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, metalness: 0.6, roughness: 0.35 });

    function dropBombFromUAV() {
      recordInteraction('bomb');
      if (state.bombs <= 0) { setToast('İHA-1 mühimmatı tükendi! Karakol üzerinde ikmal yapın.'); return; }
      state.bombs -= 1; document.getElementById('hud-bombs').textContent = state.bombs;
      soundEngine.lockBeep();
      const mesh = new THREE.Mesh(bombGeo, bombMat); mesh.position.copy(uavRoot.position); mesh.castShadow = true; scene.add(mesh);
      activeBombs.push({
        mesh, vx: Math.sin(uavState.heading) * (uavState.speed * 0.45), vy: -5, vz: Math.cos(uavState.heading) * (uavState.speed * 0.45)
      });
      setToast(`Bomba bırakıldı! Kalan mühimmat: ${state.bombs}`);
    }

    function spawnExplosion(x, y, z) {
      soundEngine.explosion();
      const ring = new THREE.Mesh(new THREE.SphereGeometry(1.3, 14, 14), new THREE.MeshBasicMaterial({ color: 0xff7b00, transparent: true, opacity: 0.9 }));
      ring.position.set(x, y + 1.3, z); scene.add(ring);
      explosions.push({ mesh: ring, age: 0, maxAge: 0.65 });

      let hitCount = 0;
      for (const t of threats) {
        if (t.eliminated) continue;
        if (Math.hypot(t.x - x, t.z - z) < 28) {
          t.eliminated = true; t.state = 'ELIMINATED'; t.group.visible = false;
          state.score += 20; state.money += 2000; state.dayEliminated += 1; state.totalEliminated += 1; hitCount++;
        }
      }
      setToast(hitCount > 0 ? `İHA vuruşu! ${hitCount} terör unsuru etkisiz hale getirildi (+${hitCount * 20} Asayiş).` : 'Mühimmat bölgede infilak etti.');
      checkMissionCompletion(); writeSaveData(); updateMissionUI();
    }

    function spawnTracer(fromPos, toPos, colorHex = 0xfacc15) {
      soundEngine.shot();
      const dir = new THREE.Vector3().subVectors(toPos, fromPos), len = Math.max(1, dir.length());
      const mesh = new THREE.Mesh(new THREE.BoxGeometry(0.14, 0.14, Math.min(len, 7)), new THREE.MeshBasicMaterial({ color: colorHex }));
      mesh.position.copy(fromPos); mesh.lookAt(toPos); scene.add(mesh);
      tracers.push({ mesh, vel: dir.normalize().multiplyScalar(115), age: 0, maxAge: Math.min(0.45, len / 115) });
    }

    function toggleFpsWeapon() {
      if (state.mode === 'UAV') toggleMode();
      state.fpsWeapon = !state.fpsWeapon;
      fpsGunGroup.visible = state.fpsWeapon;
      document.getElementById('crosshair').classList.toggle('active', state.fpsWeapon);
      document.getElementById('btn-fps').classList.toggle('active', state.fpsWeapon);
      setToast(state.fpsWeapon ? 'FPS Silah Modu aktif (Ateş: X / Sol Tık, Nişan: Shift).' : 'FPS Silah Modu kapatıldı.');
    }

    function fireFpsWeapon() {
      recordInteraction('fire');
      if (state.ammoClip <= 0) {
        if (state.ammoReserve > 0) {
          const load = Math.min(30, state.ammoReserve);
          state.ammoClip = load; state.ammoReserve -= load;
          setToast('Şarjör yenilendi.');
        } else {
          setToast('Mermi bitti!');
          return;
        }
      } else {
        state.ammoClip -= 1;
      }
      document.getElementById('hud-ammo').textContent = `${state.ammoClip}/${state.ammoReserve}`;
      gunRecoil = 0.08; flashFrames = 2; gunMuzzleFlash.visible = true;

      const origin = camera.position.clone();
      const dir = new THREE.Vector3(0, 0, -1).applyQuaternion(camera.quaternion).normalize();
      const end = origin.clone().addScaledVector(dir, 55);
      spawnTracer(origin.clone().addScaledVector(dir, 1.2), end, 0xfde047);

      for (const t of threats) {
        if (t.eliminated) continue;
        const tCenter = new THREE.Vector3(t.x, t.y + 1.3, t.z);
        const proj = tCenter.clone().sub(origin).dot(dir);
        if (proj > 0 && proj < 65) {
          const closest = origin.clone().addScaledVector(dir, proj);
          if (closest.distanceTo(tCenter) < 4.5) {
            t.eliminated = true; t.state = 'ELIMINATED'; t.group.visible = false;
            state.score += 25; state.money += 2500; state.dayEliminated += 1; state.totalEliminated += 1;
            setToast(`FPS atışıyla ${t.name} etkisiz hale getirildi (+25 Asayiş)!`);
            checkMissionCompletion(); writeSaveData(); updateMissionUI();
            break;
          }
        }
      }
    }

    let lookYaw = 0, lookPitch = 0.28, isDragging = false, dragMoved = false, prevPointer = { x: 0, y: 0 };
    const raycaster = new THREE.Raycaster(), pointerNDC = new THREE.Vector2();

    renderer.domElement.addEventListener('pointerdown', (e) => {
      isDragging = true; dragMoved = false; prevPointer = { x: e.clientX, y: e.clientY };
      if (state.fpsWeapon && e.button === 0) fireFpsWeapon();
    });

    window.addEventListener('pointermove', (e) => {
      if (!isDragging) return;
      const dx = e.clientX - prevPointer.x, dy = e.clientY - prevPointer.y;
      if (Math.hypot(dx, dy) > 4) dragMoved = true;
      prevPointer = { x: e.clientX, y: e.clientY };
      lookYaw -= dx * 0.0055;
      lookPitch = THREE.MathUtils.clamp(lookPitch + dy * 0.0045, -0.35, 1.15);
    });

    window.addEventListener('pointerup', (e) => {
      if (!isDragging) return;
      isDragging = false;
      if (!dragMoved && !state.fpsWeapon && e.target === renderer.domElement) {
        pointerNDC.x = (e.clientX / window.innerWidth) * 2 - 1;
        pointerNDC.y = -(e.clientY / window.innerHeight) * 2 + 1;
        raycaster.setFromCamera(pointerNDC, camera);
        const hits = raycaster.intersectObject(terrainMesh, false);
        if (hits.length > 0) setLockPoint(hits[0].point.x, hits[0].point.z, 'Lazer Hedefi');
      }
    });

    function openDayReport() {
      state.dayPaused = true;
      const bonus = state.dayEliminated * 10 + (fireState.active ? -15 : 20);
      state.score = Math.max(0, state.score + bonus); state.bestScore = Math.max(state.bestScore, state.score);
      writeSaveData();
      const rank = getCurrentRank();
      document.getElementById('report-title').textContent = `GÜN ${state.day} SONU RAPORU`;
      document.getElementById('report-subtitle').textContent = `Görev: ${state.missionIdx + 1}/20 • Rütbe: ${rank.title} • Rekor Asayiş: ${state.bestScore}`;
      document.getElementById('report-body').innerHTML = `
        <div>• <strong>Gün İçi Bertaraf:</strong> ${state.dayEliminated} unsur</div>
        <div>• <strong>Bölge Morali:</strong> %${Math.round(state.morale)}</div>
        <div>• <strong>Kasa:</strong> ${state.money.toLocaleString('tr-TR')} TL • <strong>Nüfus:</strong> ${state.population.toLocaleString('tr-TR')}</div>
        <div>• <strong>Vardiya Puan Etkisi:</strong> ${bonus >= 0 ? `+${bonus}` : bonus} Asayiş</div>
      `;
      document.getElementById('day-report-modal').classList.add('open');
    }

    document.getElementById('btn-next-day').addEventListener('click', () => {
      document.getElementById('day-report-modal').classList.remove('open');
      state.day += 1; state.dayTimer = DAY_DURATION; state.dayPaused = false; state.dayEliminated = 0;
      document.getElementById('hud-day').textContent = state.day; applyMission(state.missionIdx);
      setToast(`Gün ${state.day} başladı.`);
    });

    document.getElementById('btn-reset-save').addEventListener('click', () => {
      localStorage.removeItem(SAVE_KEY); completedSet.clear();
      state.totalEliminated = 0; state.bestScore = 100; state.score = 100; state.armor = 100;
      state.morale = 100; state.bombs = 5; state.money = 50000; state.population = 2450;
      state.day = 1; state.dayTimer = DAY_DURATION; state.dayPaused = false;
      document.getElementById('day-report-modal').classList.remove('open');
      document.getElementById('hud-day').textContent = '1'; applyMission(0);
      setToast('İlerleme sıfırlandı; Görev 1/20 ile yeniden başladı.');
    });

    function cycleZoom() {
      zoomIdx = (zoomIdx + 1) % ZOOM_LEVELS.length;
      const z = ZOOM_LEVELS[zoomIdx];
      camera.fov = z.fov; camera.updateProjectionMatrix();
      document.getElementById('btn-zoom').textContent = `🔍 ZOOM: ${z.label} (Z)`;
      document.getElementById('hud-zoom').textContent = `${z.factor.toFixed(1)}x`;
      document.getElementById('uav-zoom-tag').textContent = `İHA-1 OPTİK • ${z.factor.toFixed(1)}x`;
      soundEngine.lockBeep(); setToast(`İHA-1 optik yakınlaştırma: ${z.label}`);
    }

    function toggleSound() {
      soundEngine.enabled = !soundEngine.enabled;
      const btn = document.getElementById('btn-sound');
      btn.classList.toggle('active', soundEngine.enabled);
      btn.textContent = soundEngine.enabled ? '🔊 SES: AÇIK (M)' : '🔇 SES: KAPALI (M)';
      if (soundEngine.enabled) soundEngine.lockBeep();
    }

    function applyWeatherVisuals() {
      const w = WEATHER_MODES[state.weatherIdx];
      document.getElementById('hud-weather').textContent = w.name;
      scene.fog.density = w.fogDensity;
      if (!state.thermal) {
        if (state.night) {
          scene.background.setHex(state.weatherIdx === 0 ? 0x0b1324 : 0x152238);
          scene.fog.color.setHex(0x16243b);
          hemiLight.intensity = 0.72 * w.lightFactor; dirLight.intensity = 0.85 * w.lightFactor;
        } else {
          scene.background.setHex(state.weatherIdx === 0 ? 0x6497c7 : (state.weatherIdx === 1 ? 0x8ea9c1 : 0xa5b4c2));
          scene.fog.color.setHex(state.weatherIdx === 0 ? 0x78a3cc : (state.weatherIdx === 1 ? 0x9bb2c7 : 0xb2bec9));
          hemiLight.intensity = 1.08 * w.lightFactor; dirLight.intensity = 2.2 * w.lightFactor;
        }
      }
      const showBeams = state.night || state.weatherIdx > 0;
      patrolBeam.visible = showBeams; supportBeam.visible = showBeams;
      for (const b of searchBeams) b.beamMesh.visible = showBeams;
      for (const pl of searchLights) pl.intensity = showBeams ? 2.4 : 0.0;
    }

    function cycleWeather(manual = false) {
      state.weatherIdx = (state.weatherIdx + 1) % WEATHER_MODES.length;
      state.weatherTimer = 32; applyWeatherVisuals();
      setToast(`${manual ? 'Hava durumu değiştirildi' : 'Hava değişimi'}: ${WEATHER_MODES[state.weatherIdx].name}.`);
    }

    function updateMissionUI() {
      const rank = getCurrentRank(), m = MISSIONS_20[state.missionIdx], remaining = threats.filter(t => !t.eliminated).length;
      document.getElementById('hud-task').textContent = `${state.missionIdx + 1}/20`;
      document.getElementById('hud-rank').textContent = rank.title;
      document.getElementById('hud-money').textContent = `${state.money.toLocaleString('tr-TR')} TL`;
      document.getElementById('hud-pop').textContent = state.population.toLocaleString('tr-TR');
      document.getElementById('hud-morale').textContent = `${Math.round(state.morale)}%`;
      document.getElementById('hud-threats').textContent = remaining;
      document.getElementById('hud-score').textContent = state.score;
      document.getElementById('hud-armor').textContent = `${Math.max(0, Math.round(state.armor))}%`;
      document.getElementById('hud-ammo').textContent = `${state.ammoClip}/${state.ammoReserve}`;
      document.getElementById('mission-title').textContent = `GÖREV ${state.missionIdx + 1}/20: ${m.title.toUpperCase()}`;
      document.getElementById('mission-desc').textContent = `${m.desc} (${state.missionProgress}/${state.missionTarget})`;
      document.getElementById('mission-prog-bar').style.width = `${THREE.MathUtils.clamp((state.missionProgress / Math.max(1, state.missionTarget)) * 100, 0, 100)}%`;
    }

    function toggleMode() {
      state.mode = state.mode === 'UAV' ? 'PATROL' : 'UAV';
      document.body.classList.toggle('uav-hud-on', state.mode === 'UAV');
      if (state.mode !== 'UAV') {
        zoomIdx = 0; camera.fov = ZOOM_LEVELS[0].fov; camera.updateProjectionMatrix();
        document.getElementById('btn-zoom').textContent = '🔍 ZOOM: 1x (Z)';
        document.getElementById('hud-zoom').textContent = '1.0x';
      } else if (state.fpsWeapon) {
        state.fpsWeapon = false; fpsGunGroup.visible = false;
        document.getElementById('crosshair').classList.remove('active');
        document.getElementById('btn-fps').classList.remove('active');
      }
      document.getElementById('hud-mode').textContent = state.mode === 'UAV' ? 'İHA-1 KEŞİF' : 'ASAYİŞ-01 DEVRİYE';
      setToast(state.mode === 'UAV' ? 'İHA-1 Keşif moduna geçildi.' : 'Asayiş-01 Devriye moduna geçildi.');
    }

    function toggleThermal() {
      state.thermal = !state.thermal;
      document.body.classList.toggle('thermal-active', state.thermal);
      document.getElementById('btn-thermal').classList.toggle('active', state.thermal);
      if (state.thermal) {
        scene.background.setHex(0x091a26); scene.fog.color.setHex(0x0c2436); terrainMat.color.setHex(0x38bdf8);
        hemiLight.color.setHex(0x38bdf8); hemiLight.groundColor.setHex(0x082f49); hemiLight.intensity = 1.25;
        villagePointLights.forEach(l => { l.intensity = 2.4; });
        setToast('Termal Kamera AKTİF.');
      } else {
        applyLightingMode(); setToast('Görünür kamera moduna dönüldü.');
      }
    }

    function applyLightingMode() {
      if (state.thermal) return;
      if (state.night) {
        scene.background.setHex(0x0b1324); scene.fog.color.setHex(0x0f1b33); terrainMat.color.setHex(0x7c8ca3);
        hemiLight.color.setHex(0x60a5fa); hemiLight.groundColor.setHex(0x1e293b); dirLight.color.setHex(0x93c5fd);
        villagePointLights.forEach(l => { l.intensity = 3.2; });
      } else {
        scene.background.setHex(0x6497c7); scene.fog.color.setHex(0x78a3cc); terrainMat.color.setHex(0xffffff);
        hemiLight.color.setHex(0xe0f2fe); hemiLight.groundColor.setHex(0x3b3529); dirLight.color.setHex(0xfffbeb);
        villagePointLights.forEach(l => { l.intensity = 1.5; });
      }
      applyWeatherVisuals();
    }

    function cycleCamera() {
      state.camMode = (state.camMode + 1) % 3;
      const labels = ['TAKİP', 'KULE', 'TAKTİK ÜST'];
      document.getElementById('btn-cam').textContent = `📷 KAMERA: ${labels[state.camMode]}`;
    }

    function setLockPoint(x, z, label = 'Hedef', silent = false) {
      const y = getTerrainHeight(x, z);
      state.lockedPos = new THREE.Vector3(x, y, z);
      lockGroup.position.set(x, y, z); lockGroup.visible = true;
      document.getElementById('btn-lock').classList.add('active');
      if (!silent) { soundEngine.lockBeep(); setToast(`Lazer işaretlendi (${label}): X ${Math.round(x)}, Z ${Math.round(z)}.`); }
    }

    function lockAtAimOrNearest() {
      recordInteraction('lock');
      const rank = getCurrentRank(), maxRange = WEATHER_MODES[state.weatherIdx].detectRange + 24 + rank.detectBonus;
      let best = null, bestDist = maxRange;
      for (const t of threats) {
        if (t.eliminated) continue;
        const d = Math.hypot(t.x - uavState.x, t.z - uavState.z);
        if (d < bestDist) { bestDist = d; best = t; }
      }
      if (best) { best.detected = true; setLockPoint(best.x, best.z, best.name); }
      else if (fireState.active && Math.hypot(fireState.x - uavState.x, fireState.z - uavState.z) < maxRange + 28) setLockPoint(fireState.x, fireState.z, `${fireState.villageName} Yangını`);
      else setLockPoint(uavState.x, uavState.z, 'İHA Keşif Noktası');
    }

    function engageOrSecure() {
      recordInteraction('engage');
      const px = patrolRoot.position.x, pz = patrolRoot.position.z;
      let engaged = false;
      for (const t of threats) {
        if (t.eliminated) continue;
        const d = Math.hypot(t.x - px, t.z - pz);
        if (d < 56) {
          engaged = true; t.state = 'COMBAT'; state.combatTimer = 3.2;
          spawnTracer(new THREE.Vector3(px, getTerrainHeight(px, pz) + 2.0, pz), new THREE.Vector3(t.x, getTerrainHeight(t.x, t.z) + 1.4, t.z), 0x38bdf8);
          dispatchBackupTo(t.x, t.z, `${t.name} ile çatışma başladı!`);
          if (d < 32) {
            t.eliminated = true; t.state = 'ELIMINATED'; t.group.visible = false;
            state.score += 25; state.money += 2500; state.dayEliminated += 1; state.totalEliminated += 1;
            state.armor = Math.max(15, state.armor - 4);
            setToast(`Çatışma başarılı! ${t.name} etkisiz hale getirildi (+25 Asayiş, +2.500 TL).`);
            checkMissionCompletion(); writeSaveData();
          } else {
            setToast(`${t.name} ile çatışma başladı! Yaklaşıp teması kesin; Destek-02 yolda.`);
          }
        }
      }
      if (fireState.active && Math.hypot(fireState.x - px, fireState.z - pz) < 44) {
        engaged = true; extinguishFireStep(42);
        dispatchBackupTo(fireState.x, fireState.z, `${fireState.villageName} yangınına müdahale!`);
      }
      if (!engaged) setToast('Yakında tehdit veya yangın noktası yok.');
      updateMissionUI();
    }

    document.getElementById('btn-switch').addEventListener('click', toggleMode);
    document.getElementById('btn-fps').addEventListener('click', toggleFpsWeapon);
    document.getElementById('btn-knp-ui').addEventListener('click', () => {
      document.getElementById('knp-panel').classList.toggle('open');
    });
    document.getElementById('knp-close-hint').addEventListener('click', () => {
      document.getElementById('knp-panel').classList.remove('open');
    });
    document.getElementById('btn-zoom').addEventListener('click', cycleZoom);
    document.getElementById('btn-thermal').addEventListener('click', toggleThermal);
    document.getElementById('btn-weather').addEventListener('click', () => cycleWeather(true));
    document.getElementById('btn-lock').addEventListener('click', lockAtAimOrNearest);
    document.getElementById('btn-bomb').addEventListener('click', dropBombFromUAV);
    document.getElementById('btn-sound').addEventListener('click', toggleSound);
    document.getElementById('btn-action-photo').addEventListener('click', captureUAVPhoto);
    document.getElementById('btn-action-search').addEventListener('click', searchAtKNP);
    document.getElementById('btn-action-lock').addEventListener('click', lockAtAimOrNearest);
    document.getElementById('btn-action-bomb').addEventListener('click', dropBombFromUAV);
    document.getElementById('btn-action-engage').addEventListener('click', engageOrSecure);
    document.getElementById('btn-cam').addEventListener('click', cycleCamera);
    document.getElementById('btn-light').addEventListener('click', () => { state.night = !state.night; applyLightingMode(); });
    document.getElementById('btn-gfx').addEventListener('click', () => {
      gfxIdx = (gfxIdx + 1) % GFX_PRESETS.length;
      const g = GFX_PRESETS[gfxIdx];
      renderer.toneMappingExposure = g.exposure; gfxPlus.preset(gfxIdx);
      document.getElementById('gfx-vignette').style.background = `radial-gradient(circle at center, transparent 56%, ${g.vignette} 100%)`;
      document.getElementById('btn-gfx').textContent = `✨ GRAFİK: ${g.label}`;
      setToast(`Grafik paketi: ${g.label}.`);
    });

    function renderTelemetryPanel() {
      const mins = (state.activePlaySeconds / 60).toFixed(2);
      document.getElementById('tel-session').textContent = `GÜN ${state.day}`;
      document.getElementById('tel-body').innerHTML =
        `<div><b>Aktif Süre:</b> ${mins} dk (${Math.round(state.activePlaySeconds)} sn)</div>` +
        `<div><b>Etkileşim Sayısı:</b> ${state.interactions}</div>` +
        `<div><b>Toplam Bertaraf:</b> ${state.totalEliminated}</div>` +
        `<div><b>Kasa / Nüfus:</b> ${state.money.toLocaleString('tr-TR')} TL / ${state.population.toLocaleString('tr-TR')}</div>`;
    }

    function getZoneName(x, z) {
      if (Math.hypot(x - ox, z - oz) < 60) return 'İleri Karakol';
      for (const k of knpCheckpoints) if (Math.hypot(x - k.x, z - k.z) < 36) return k.name;
      for (const v of villages) if (Math.hypot(x - v.x, z - v.z) < 58) return v.name;
      if (z > 60 && x < -110) return 'Keban Baraj Kıyısı';
      if (z < -420) return 'Sarp Kayalık Sırt';
      if (x > 260 && z < 160) return 'Doğu Sırt Geçidi';
      return 'Güçlükonak Vadi Hattı';
    }

    function updateWatchtowers(dt) {
      for (const b of searchBeams) b.turret.rotation.y = b.baseYaw + Math.sin(state.elapsed * 0.85 + b.sweepPhase) * b.sweepAmp;
    }

    function updateDayTimer(dt) {
      if (state.dayPaused) return;
      state.activePlaySeconds += dt;
      state.dayTimer = Math.max(0, state.dayTimer - dt);
      document.getElementById('hud-day-timer').textContent = `${Math.ceil(state.dayTimer)}s`;
      if (state.dayTimer <= 0) openDayReport();
    }

    function updateFireEffects(dt) {
      if (!fireState.active) return;
      for (const f of fireFlames) {
        f.phase += dt * 9;
        const flick = 0.82 + Math.sin(f.phase) * 0.25;
        f.mesh.scale.set(flick, flick * (0.9 + Math.cos(f.phase * 1.3) * 0.2), flick);
        f.mesh.position.y = 2.0 + Math.sin(f.phase) * 0.35;
      }
      for (const sm of smokePuffs) {
        const cycle = (state.elapsed * 0.55 + sm.offset) % 4.0;
        sm.mesh.position.y = 4.5 + cycle * 2.4; sm.mesh.scale.setScalar(0.8 + cycle * 0.45);
        sm.mesh.material.opacity = Math.max(0, 0.42 * (1 - cycle / 4.0));
      }
      fireLight.intensity = 3.0 + Math.sin(state.elapsed * 15) * 1.2;
      if (Math.random() < dt * 0.35) {
        state.score = Math.max(0, state.score - 1);
        state.morale = Math.max(25, state.morale - dt * 0.5);
      }
      if (Math.hypot(patrolRoot.position.x - fireState.x, patrolRoot.position.z - fireState.z) < 38 || Math.hypot(supportState.x - fireState.x, supportState.z - fireState.z) < 38) {
        extinguishFireStep(dt * 26);
      }
    }

    function updateWeatherCycle(dt) {
      if (state.dayPaused) return;
      state.weatherTimer -= dt;
      if (state.weatherTimer <= 0) cycleWeather(false);
    }

    function updateSupportUnit(dt) {
      supportState.fireCooldown = Math.max(0, supportState.fireCooldown - dt);
      const blink = Math.sin(state.elapsed * 16) > 0;
      supSirenL.visible = supportState.status !== 'HAZIR' ? blink : false;
      supSirenR.visible = supportState.status !== 'HAZIR' ? !blink : false;

      if (supportState.status === 'HAZIR') {
        supportRoot.position.set(supportState.x, getRoadSurfaceY(supportState.x, supportState.z) - 0.15, supportState.z);
        document.getElementById('hud-support').textContent = 'HAZIR';
        return;
      }

      const anyActiveThreat = threats.some(t => !t.eliminated && Math.hypot(t.x - supportState.x, t.z - supportState.z) < 62);
      if (!anyActiveThreat && !fireState.active && state.combatTimer <= 0 && supportState.status !== 'DÖNÜŞTE') {
        supportState.status = 'DÖNÜŞTE'; supportState.targetX = supportState.homeX; supportState.targetZ = supportState.homeZ;
      }

      const dx = supportState.targetX - supportState.x, dz = supportState.targetZ - supportState.z, dist = Math.hypot(dx, dz);
      if (dist > 14) {
        let diff = Math.atan2(dx, dz) - supportState.heading;
        while (diff > Math.PI) diff -= Math.PI * 2; while (diff < -Math.PI) diff += Math.PI * 2;
        supportState.heading += diff * Math.min(1, dt * 4.4);
        supportState.x += Math.sin(supportState.heading) * 56 * dt;
        supportState.z += Math.cos(supportState.heading) * 56 * dt;
        supWheels.forEach(w => { w.rotation.x += 56 * dt * 1.5; });
        document.getElementById('hud-support').textContent = supportState.status === 'DÖNÜŞTE' ? 'KNP DÖNÜŞ' : 'İNTİKALDE';
      } else if (supportState.status === 'DÖNÜŞTE') {
        supportState.x = supportState.homeX; supportState.z = supportState.homeZ; supportState.status = 'HAZIR';
        document.getElementById('hud-support').textContent = 'HAZIR';
      } else {
        supportState.status = 'ÇATIŞMADA'; document.getElementById('hud-support').textContent = 'ÇATIŞMADA';
        if (supportState.fireCooldown <= 0) {
          for (const t of threats) {
            if (t.eliminated) continue;
            if (Math.hypot(t.x - supportState.x, t.z - supportState.z) < 52) {
              supportState.fireCooldown = 1.0;
              spawnTracer(new THREE.Vector3(supportState.x, getTerrainHeight(supportState.x, supportState.z) + 2.2, supportState.z), new THREE.Vector3(t.x, t.y + 1.4, t.z), 0xf97316);
              if (Math.random() < 0.62) {
                t.eliminated = true; t.state = 'ELIMINATED'; t.group.visible = false;
                state.score += 20; state.money += 2000; state.dayEliminated += 1; state.totalEliminated += 1;
                checkMissionCompletion(); writeSaveData(); updateMissionUI();
              }
              break;
            }
          }
        }
      }
      supportRoot.position.set(supportState.x, supportState.status === 'HAZIR' ? getRoadSurfaceY(supportState.x, supportState.z) - 0.15 : getTerrainHeight(supportState.x, supportState.z), supportState.z);
      supportRoot.rotation.y = supportState.heading;
    }

    function updateCivilCars(dt) {
      for (const c of civilCars) {
        c.t += c.dir * c.speed * dt;
        if (c.t > 0.96) { c.t = 0.96; c.dir = -1; }
        if (c.t < 0.04) { c.t = 0.04; c.dir = 1; }
        const poly = roadPolylines[c.polyIdx], segCount = poly.length - 1, scaled = c.t * segCount, idx = Math.min(segCount - 1, Math.floor(scaled)), localT = scaled - idx;
        const x = THREE.MathUtils.lerp(poly[idx].x, poly[idx + 1].x, localT), z = THREE.MathUtils.lerp(poly[idx].y, poly[idx + 1].y, localT);
        c.mesh.position.set(x, getRoadSurfaceY(x, z), z);
        const lx = c.dir > 0 ? poly[idx + 1].x : poly[idx].x, lz = c.dir > 0 ? poly[idx + 1].y : poly[idx].y;
        c.mesh.lookAt(lx, getRoadSurfaceY(lx, lz), lz);
      }
      for (const sc of suspectCars) {
        sc.beacon.rotation.y += dt * 4;
        if (sc.fleeing && sc.fleeTimer > 0) {
          sc.fleeTimer -= dt;
          const nx = THREE.MathUtils.clamp(sc.mesh.position.x + Math.sin(sc.heading) * 26 * dt, -WORLD_SIZE * 0.45, WORLD_SIZE * 0.45);
          const nz = THREE.MathUtils.clamp(sc.mesh.position.z + Math.cos(sc.heading) * 26 * dt, -WORLD_SIZE * 0.45, WORLD_SIZE * 0.45);
          sc.mesh.position.set(nx, getTerrainHeight(nx, nz) + 0.2, nz); sc.mesh.rotation.y = sc.heading;
          if (sc.fleeTimer <= 0) {
            sc.fleeing = false;
            const homeK = knpCheckpoints[sc.knpIdx], hx = homeK.x + (sc.knpIdx % 2 === 0 ? 10 : -10), hz = homeK.z + 8;
            sc.mesh.position.set(hx, getRoadSurfaceY(hx, hz), hz);
          }
        }
      }
    }

    function updateThreats(dt) {
      const rank = getCurrentRank(), effectiveDetectRange = (WEATHER_MODES[state.weatherIdx].detectRange + rank.detectBonus) * (state.thermal ? 1.55 : 1.0);
      for (const t of threats) {
        if (t.eliminated) continue;
        const distPatrol = Math.hypot(t.x - patrolRoot.position.x, t.z - patrolRoot.position.z);
        if (distPatrol < 64 && t.state !== 'COMBAT' && t.state !== 'EVADE') {
          t.state = 'EVADE'; t.stateTimer = 2.8; t.heading = Math.atan2(t.x - patrolRoot.position.x, t.z - patrolRoot.position.z) + 0.55;
        }
        t.stateTimer -= dt;
        if (t.state !== 'COMBAT' && t.stateTimer <= 0) {
          if (t.state === 'MOVE' || t.state === 'EVADE') { t.state = 'HIDE'; t.stateTimer = 2.4 + Math.random() * 2.8; }
          else { t.state = 'MOVE'; t.stateTimer = 3.0 + Math.random() * 3.8; t.heading += (Math.random() - 0.5) * 2.2; }
        }
        if (t.state === 'MOVE' || t.state === 'EVADE') {
          const speed = t.state === 'EVADE' ? 9.5 : 7.0, half = WORLD_SIZE * 0.45;
          let nx = t.x + Math.sin(t.heading) * speed * dt, nz = t.z + Math.cos(t.heading) * speed * dt;
          if (Math.abs(nx) > half || Math.abs(nz) > half) { t.heading += Math.PI * 0.75; nx = THREE.MathUtils.clamp(nx, -half, half); nz = THREE.MathUtils.clamp(nz, -half, half); }
          t.x = nx; t.z = nz; t.walkPhase += dt * (t.state === 'EVADE' ? 14 : 11);
          t.leftLeg.rotation.x = Math.sin(t.walkPhase) * 0.55; t.rightLeg.rotation.x = -Math.sin(t.walkPhase) * 0.55;
        } else {
          t.leftLeg.rotation.x = THREE.MathUtils.lerp(t.leftLeg.rotation.x, 0, dt * 8);
          t.rightLeg.rotation.x = THREE.MathUtils.lerp(t.rightLeg.rotation.x, 0, dt * 8);
        }
        t.y = getTerrainHeight(t.x, t.z); t.group.position.set(t.x, t.y, t.z); t.group.rotation.y = t.heading;
        if (Math.hypot(t.x - uavState.x, t.z - uavState.z) < effectiveDetectRange && !t.detected) {
          t.detected = true; soundEngine.lockBeep(); state.score += 15;
          setToast(`İHA-1 tespit etti: ${t.name} (${t.zone})`); updateMissionUI();
        }
        if (distPatrol < 30 && Math.random() < dt * 2.5) {
          t.state = 'COMBAT'; state.combatTimer = 2.4;
          dispatchBackupTo(t.x, t.z, `${t.name} ile temas sağlandı!`);
          spawnTracer(new THREE.Vector3(patrolRoot.position.x, patrolRoot.position.y + 2.0, patrolRoot.position.z), new THREE.Vector3(t.x, t.y + 1.4, t.z), 0x38bdf8);
          if (distPatrol < 18) {
            t.eliminated = true; t.state = 'ELIMINATED'; t.group.visible = false;
            state.score += 25; state.money += 2500; state.dayEliminated += 1; state.totalEliminated += 1; state.armor = Math.max(15, state.armor - 4);
            checkMissionCompletion(); writeSaveData(); updateMissionUI();
          }
        }
        if (state.thermal) {
          t.bodyMat.opacity = 0.95; t.bodyMat.color.setHex(0xffedd5); t.heatMat.opacity = 0.45 + Math.sin(state.elapsed * 8 + t.id) * 0.14;
        } else {
          t.heatMat.opacity = 0.0;
          t.bodyMat.color.setHex(t.state === 'COMBAT' ? 0xdc2626 : (t.state === 'EVADE' ? 0xf59e0b : 0x3f4a22));
          t.bodyMat.opacity = t.state === 'HIDE' ? 0.25 : 0.9;
        }
      }
      if (state.combatTimer > 0) { state.combatTimer = Math.max(0, state.combatTimer - dt); updateMissionUI(); }
    }

    function updateBombsAndEffects(dt) {
      for (let i = activeBombs.length - 1; i >= 0; i--) {
        const b = activeBombs[i]; b.vy -= 28 * dt;
        b.mesh.position.x += b.vx * dt; b.mesh.position.y += b.vy * dt; b.mesh.position.z += b.vz * dt;
        b.mesh.rotation.x = Math.atan2(b.vy, Math.hypot(b.vx, b.vz));
        const gy = getTerrainHeight(b.mesh.position.x, b.mesh.position.z);
        if (b.mesh.position.y <= gy + 0.4) { spawnExplosion(b.mesh.position.x, gy, b.mesh.position.z); scene.remove(b.mesh); activeBombs.splice(i, 1); }
      }
      for (let i = explosions.length - 1; i >= 0; i--) {
        const ex = explosions[i]; ex.age += dt; const p = ex.age / ex.maxAge;
        ex.mesh.scale.setScalar(1 + p * 13); ex.mesh.material.opacity = Math.max(0, 0.9 * (1 - p));
        if (ex.age >= ex.maxAge) { scene.remove(ex.mesh); explosions.splice(i, 1); }
      }
      for (let i = tracers.length - 1; i >= 0; i--) {
        const tr = tracers[i]; tr.age += dt; tr.mesh.position.addScaledVector(tr.vel, dt);
        if (tr.age >= tr.maxAge) { scene.remove(tr.mesh); tracers.splice(i, 1); }
      }
      if (flashFrames > 0) { flashFrames--; if (flashFrames === 0) gunMuzzleFlash.visible = false; }
    }

    function updateUAV(dt) {
      const rank = getCurrentRank();
      const moveForward = (keys['KeyW'] || keys['ArrowUp'] ? 1 : 0) - (keys['KeyS'] || keys['ArrowDown'] ? 1 : 0);
      const turnInput = (keys['KeyA'] || keys['ArrowLeft'] ? 1 : 0) - (keys['KeyD'] || keys['ArrowRight'] ? 1 : 0);
      const altInput = (keys['KeyE'] ? 1 : 0) - (keys['KeyQ'] ? 1 : 0);

      if (state.mode === 'UAV') {
        uavState.speed = THREE.MathUtils.lerp(uavState.speed, moveForward * 92, dt * 3.0);
        uavState.heading += turnInput * 1.65 * dt;
        uavState.alt = THREE.MathUtils.clamp(uavState.alt + altInput * 42 * dt, 24, 210);
        uavState.bank = THREE.MathUtils.lerp(uavState.bank, -turnInput * 0.42, dt * 6);
        uavState.pitch = THREE.MathUtils.lerp(uavState.pitch, moveForward * 0.16, dt * 6);
      } else {
        const dx = patrolRoot.position.x - uavState.x, dz = patrolRoot.position.z - uavState.z;
        uavState.heading = Math.atan2(dx, dz); uavState.speed = Math.min(48, Math.hypot(dx, dz) * 1.5);
        uavState.bank = 0.12; uavState.pitch = 0.05;
      }

      uavState.x = THREE.MathUtils.clamp(uavState.x + Math.sin(uavState.heading) * uavState.speed * dt, -WORLD_SIZE * 0.47, WORLD_SIZE * 0.47);
      uavState.z = THREE.MathUtils.clamp(uavState.z + Math.cos(uavState.heading) * uavState.speed * dt, -WORLD_SIZE * 0.47, WORLD_SIZE * 0.47);
      const groundY = getTerrainHeight(uavState.x, uavState.z);
      uavRoot.position.set(uavState.x, groundY + uavState.alt, uavState.z);
      uavRoot.rotation.set(uavState.pitch, uavState.heading, uavState.bank);
      propMesh.rotation.z += dt * 45;
      scanRing.position.set(uavState.x, groundY + 0.8, uavState.z);
      scanRing.scale.setScalar(1 / Math.sqrt(ZOOM_LEVELS[zoomIdx].factor));

      if (Math.hypot(uavState.x - ox, uavState.z - oz) < 34 && state.bombs < rank.maxBombs) {
        state.bombs = rank.maxBombs; document.getElementById('hud-bombs').textContent = state.bombs;
        setToast(`Karakol İHA ikmali tamamlandı: ${rank.maxBombs} bomba hazır.`);
      }
    }

    function updatePatrol(dt) {
      const throttle = (keys['KeyW'] || keys['ArrowUp'] ? 1 : 0) - (keys['KeyS'] || keys['ArrowDown'] ? 1 : 0);
      const steer = (keys['KeyA'] || keys['ArrowLeft'] ? 1 : 0) - (keys['KeyD'] || keys['ArrowRight'] ? 1 : 0);
      const onAsphalt = distToAnyRoad(patrolRoot.position.x, patrolRoot.position.z) < 6.2;
      const maxSpeed = onAsphalt ? 62 : 40;

      if (state.mode === 'PATROL') {
        if (throttle !== 0) patrolPhys.speed = THREE.MathUtils.clamp(patrolPhys.speed + throttle * (onAsphalt ? 48 : 30) * dt, -18, maxSpeed);
        else patrolPhys.speed = THREE.MathUtils.lerp(patrolPhys.speed, 0, dt * 3.2);
        if (Math.abs(patrolPhys.speed) > 0.3) patrolPhys.heading += steer * 2.0 * (patrolPhys.speed >= 0 ? 1 : -1) * dt;
      } else {
        patrolPhys.speed = THREE.MathUtils.lerp(patrolPhys.speed, 0, dt * 4);
      }

      const half = WORLD_SIZE * 0.46;
      let nx = patrolRoot.position.x + Math.sin(patrolPhys.heading) * patrolPhys.speed * dt;
      let nz = patrolRoot.position.z + Math.cos(patrolPhys.heading) * patrolPhys.speed * dt;
      if (Math.abs(nx) > half || Math.abs(nz) > half) { patrolPhys.speed *= -0.35; nx = THREE.MathUtils.clamp(nx, -half, half); nz = THREE.MathUtils.clamp(nz, -half, half); }

      const ny = onAsphalt ? getRoadSurfaceY(nx, nz) - 0.15 : getTerrainHeight(nx, nz);
      const slopePitch = -Math.atan2(ny - patrolRoot.position.y, Math.max(0.25, Math.abs(patrolPhys.speed) * dt)) * 0.45;
      if (Math.abs(slopePitch) > 0.68) patrolPhys.speed *= -0.4;

      patrolRoot.position.set(nx, ny, nz); patrolRoot.rotation.y = patrolPhys.heading;
      patrolPhys.roll = THREE.MathUtils.lerp(patrolPhys.roll, -steer * (Math.abs(patrolPhys.speed) / maxSpeed) * 0.14, dt * 7);
      patrolPhys.pitch = THREE.MathUtils.lerp(patrolPhys.pitch, slopePitch, dt * 7);
      patrolBody.rotation.set(patrolPhys.pitch, 0, patrolPhys.roll);

      patrolPhys.wheelSpin += patrolPhys.speed * dt * 1.6;
      wheels.forEach((w, idx) => { w.rotation.x = patrolPhys.wheelSpin; if (idx < 2) w.rotation.y = steer * 0.35; });

      const blink = Math.sin(state.elapsed * 14) > 0;
      sirenBlue.visible = blink; sirenRed.visible = !blink;

      if ((Math.hypot(nx - ox, nz - oz) < 32 || knpCheckpoints.some(k => Math.hypot(nx - k.x, nz - k.z) < 24)) && state.armor < 100) {
        state.armor = Math.min(100, state.armor + dt * 22);
        document.getElementById('hud-armor').textContent = `${Math.round(state.armor)}%`;
      }

      const activeX = state.mode === 'UAV' ? uavState.x : nx;
      const activeZ = state.mode === 'UAV' ? uavState.z : nz;
      document.getElementById('hud-zone').textContent = getZoneName(activeX, activeZ);
    }

    function updateCamera(dt) {
      let focusPos, baseYaw;
      if (state.mode === 'UAV') {
        focusPos = uavRoot.position; baseYaw = uavState.heading;
      } else {
        focusPos = new THREE.Vector3(patrolRoot.position.x, patrolRoot.position.y + 2.2, patrolRoot.position.z);
        baseYaw = patrolPhys.heading;
      }
      const yaw = baseYaw + lookYaw;
      const desiredPos = new THREE.Vector3();

      if (state.fpsWeapon && state.mode === 'PATROL') {
        camera.position.set(patrolRoot.position.x, patrolRoot.position.y + 2.45, patrolRoot.position.z);
        camera.lookAt(
          camera.position.x + Math.sin(yaw) * 30,
          camera.position.y - lookPitch * 16,
          camera.position.z + Math.cos(yaw) * 30
        );
        gunRecoil *= Math.pow(0.75, dt * 60);
        const fwd = new THREE.Vector3(0, 0, -1).applyQuaternion(camera.quaternion);
        const right = new THREE.Vector3(1, 0, 0).applyQuaternion(camera.quaternion);
        const up = new THREE.Vector3(0, 1, 0).applyQuaternion(camera.quaternion);
        fpsGunGroup.position.copy(camera.position).addScaledVector(fwd, 0.55 - gunRecoil).addScaledVector(right, state.aiming ? 0 : 0.24).addScaledVector(up, -0.18);
        fpsGunGroup.quaternion.copy(camera.quaternion);
        return;
      }

      if (state.camMode === 0) {
        const dist = state.mode === 'UAV' ? 32 : 16;
        const height = state.mode === 'UAV' ? 13 + lookPitch * 14 : 6.5 + lookPitch * 8;
        desiredPos.set(focusPos.x - Math.sin(yaw) * dist, focusPos.y + height, focusPos.z - Math.cos(yaw) * dist);
      } else if (state.camMode === 1) {
        desiredPos.set(focusPos.x + 56, focusPos.y + 52, focusPos.z + 56);
      } else {
        desiredPos.set(focusPos.x, focusPos.y + 118, focusPos.z + 28);
      }

      const minCamY = getTerrainHeight(desiredPos.x, desiredPos.z) + 3.0;
      if (desiredPos.y < minCamY) desiredPos.y = minCamY;
      camera.position.lerp(desiredPos, 1 - Math.exp(-dt * 8.5));
      camera.lookAt(focusPos.x, focusPos.y - (state.mode === 'UAV' ? 4 : 0), focusPos.z);
      dirLight.position.set(focusPos.x + 210, focusPos.y + 290, focusPos.z + 150);
      dirLight.target.position.copy(focusPos); dirLight.target.updateMatrixWorld();
    }

    const mmCanvas = document.getElementById('minimap'), mmCtx = mmCanvas.getContext('2d');
    mmCanvas.addEventListener('click', (e) => {
      const rect = mmCanvas.getBoundingClientRect();
      const wx = (((e.clientX - rect.left) / rect.width) - 0.5) * WORLD_SIZE;
      const wz = (((e.clientY - rect.top) / rect.height) - 0.5) * WORLD_SIZE;
      setLockPoint(wx, wz, 'Harita Hedefi');
    });

    function drawMinimap() {
      const w = mmCanvas.width, h = mmCanvas.height;
      mmCtx.clearRect(0, 0, w, h); mmCtx.fillStyle = state.thermal ? '#071c2b' : '#0f1c2e'; mmCtx.fillRect(0, 0, w, h);
      const toMapX = (wx) => ((wx / WORLD_SIZE) + 0.5) * w, toMapZ = (wz) => ((wz / WORLD_SIZE) + 0.5) * h;

      mmCtx.strokeStyle = '#94a3b8'; mmCtx.lineWidth = 2.0;
      for (const poly of roadPolylines) {
        mmCtx.beginPath();
        poly.forEach((pt, idx) => { if (idx === 0) mmCtx.moveTo(toMapX(pt.x), toMapZ(pt.y)); else mmCtx.lineTo(toMapX(pt.x), toMapZ(pt.y)); });
        mmCtx.stroke();
      }
      mmCtx.fillStyle = '#38bdf8';
      for (const k of knpCheckpoints) mmCtx.fillRect(toMapX(k.x) - 2.2, toMapZ(k.z) - 2.2, 4.4, 4.4);
      for (const v of villages) {
        mmCtx.fillStyle = (fireState.active && fireState.villageName === v.name) ? '#ef4444' : '#fbbf24';
        mmCtx.fillRect(toMapX(v.x) - 2.5, toMapZ(v.z) - 2.5, 5, 5);
      }
      if (photoMarker.visible) {
        mmCtx.strokeStyle = '#38bdf8'; mmCtx.lineWidth = 1.5;
        mmCtx.beginPath(); mmCtx.arc(toMapX(photoMarker.position.x), toMapZ(photoMarker.position.z), 5, 0, Math.PI * 2); mmCtx.stroke();
      }
      mmCtx.fillStyle = '#38bdf8'; mmCtx.beginPath(); mmCtx.arc(toMapX(ox), toMapZ(oz), 4.2, 0, Math.PI * 2); mmCtx.fill();

      for (const t of threats) {
        if (t.eliminated) continue;
        if (t.detected || state.thermal) {
          mmCtx.fillStyle = '#ef4444'; mmCtx.beginPath(); mmCtx.arc(toMapX(t.x), toMapZ(t.z), 3.2, 0, Math.PI * 2); mmCtx.fill();
        }
      }
      if (state.lockedPos) {
        mmCtx.strokeStyle = '#f87171'; mmCtx.lineWidth = 1.5;
        mmCtx.strokeRect(toMapX(state.lockedPos.x) - 4, toMapZ(state.lockedPos.z) - 4, 8, 8);
      }
      mmCtx.fillStyle = supportState.status === 'HAZIR' ? '#38bdf8' : '#f97316';
      mmCtx.beginPath(); mmCtx.arc(toMapX(supportState.x), toMapZ(supportState.z), 3.5, 0, Math.PI * 2); mmCtx.fill();
      mmCtx.fillStyle = '#22c55e'; mmCtx.beginPath(); mmCtx.arc(toMapX(patrolRoot.position.x), toMapZ(patrolRoot.position.z), 3.6, 0, Math.PI * 2); mmCtx.fill();
      mmCtx.strokeStyle = '#e2e8f0'; mmCtx.lineWidth = 1.5; mmCtx.beginPath(); mmCtx.arc(toMapX(uavState.x), toMapZ(uavState.z), 4.2, 0, Math.PI * 2); mmCtx.stroke();
    }

    const gfxPlus = (() => {
      const api = { ready: false, bloomOn: true, composer: null, bloom: null, presetMul: 1, pr: Math.min(window.devicePixelRatio || 1, 1.5), last: 0, avg: 16, frames: 0, cooldown: 0, steps: 0, mode: '' };
      try {
        const sm = renderer.capabilities.maxTextureSize >= 8192 ? 4096 : 2048;
        dirLight.shadow.mapSize.set(sm, sm); dirLight.shadow.bias = -0.0003; dirLight.shadow.normalBias = 0.35;
      } catch (e) {}

      const skyU = {
        uHorizon: { value: new THREE.Color(0x78a3cc) }, uZenith: { value: new THREE.Color(0x2f6fb8) },
        uSunDir: { value: new THREE.Vector3(0.5, 0.6, 0.4) }, uSunCol: { value: new THREE.Color(0xfff1d0) },
        uCloudCol: { value: new THREE.Color(0xf5f8ff) }, uDay: { value: 1 }, uNight: { value: 0 },
        uCloud: { value: 0.45 }, uTime: { value: 0 }
      };
      const skyMat = new THREE.ShaderMaterial({
        uniforms: skyU, side: THREE.BackSide, depthWrite: false, depthTest: false, fog: false,
        vertexShader: `varying vec3 vDir; void main() { vDir = normalize(position); gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0); }`,
        fragmentShader: `
          precision highp float; varying vec3 vDir;
          uniform vec3 uHorizon, uZenith, uSunDir, uSunCol, uCloudCol;
          uniform float uDay, uNight, uCloud, uTime;
          float h3(vec3 p) { return fract(sin(dot(p, vec3(12.9898, 78.233, 37.719))) * 43758.5453); }
          float h2(vec2 p) { return fract(sin(dot(p, vec2(127.1, 311.7))) * 43758.5453); }
          float vn(vec2 p) {
            vec2 i = floor(p), f = fract(p); f = f * f * (3.0 - 2.0 * f);
            return mix(mix(h2(i), h2(i + vec2(1.0, 0.0)), f.x), mix(h2(i + vec2(0.0, 1.0)), h2(i + vec2(1.0, 1.0)), f.x), f.y);
          }
          float fbm(vec2 p) { float v = 0.0, a = 0.5; for (int i = 0; i < 4; i++) { v += a * vn(p); p = p * 2.03 + 17.1; a *= 0.5; } return v; }
          void main() {
            vec3 d = normalize(vDir); float h = clamp(d.y, 0.0, 1.0);
            vec3 col = mix(uHorizon, uZenith, pow(h, 0.5));
            float sd = max(dot(d, normalize(uSunDir)), 0.0);
            col += uSunCol * (pow(sd, 48.0) * 0.9 + pow(sd, 6.0) * 0.18 + smoothstep(0.9993, 0.9998, sd) * 6.0) * mix(0.35, 1.0, uDay) * step(-0.05, d.y);
            if (uNight > 0.01 && d.y > 0.02) {
              vec3 c = floor(d * 260.0);
              col += vec3(0.9, 0.95, 1.0) * step(0.9965, h3(c)) * uNight * smoothstep(0.02, 0.25, d.y);
            }
            if (uCloud > 0.001 && d.y > 0.01) {
              vec2 uv = d.xz / (d.y + 0.12) * 1.3 + vec2(uTime * 0.006, uTime * 0.002);
              float n = fbm(uv), c = smoothstep(1.0 - uCloud, 1.0 - uCloud + 0.28, n) * smoothstep(0.01, 0.18, d.y);
              col = mix(col, uCloudCol * clamp(0.55 + (n - fbm(uv + uSunDir.xz * 0.08)) * 3.0, 0.55, 1.1), c * 0.92);
            }
            gl_FragColor = vec4(col, 1.0);
            #include <tonemapping_fragment>
            #include <colorspace_fragment>
          }`
      });
      const skyDome = new THREE.Mesh(new THREE.SphereGeometry(4000, 32, 16), skyMat);
      skyDome.frustumCulled = false; skyDome.renderOrder = -1000; scene.add(skyDome);

      const DAY_HZ = [0x78a3cc, 0x9bb2c7, 0xb2bec9], OVERCAST = [0.0, 0.55, 0.85], CLOUD_COV = [0.45, 0.72, 0.95], CLOUD_COL = [0xf5f8ff, 0xcfd6de, 0xaab3bd];
      const _tmpC = new THREE.Color();

      function applySky(mode, w, t, hz) {
        skyU.uTime.value = t;
        if (mode === 'thermal') {
          skyU.uHorizon.value.copy(hz || scene.fog.color); skyU.uZenith.value.copy(scene.background).multiplyScalar(0.55);
          skyU.uDay.value = 0; skyU.uNight.value = 0; skyU.uCloud.value = 0; skyU.uSunCol.value.setHex(0x38bdf8);
        } else if (mode === 'night') {
          skyU.uHorizon.value.copy(hz || _tmpC.setHex(0x16243b)); skyU.uZenith.value.setHex(0x02050c).lerp(skyU.uHorizon.value, 0.12);
          skyU.uDay.value = 0; skyU.uNight.value = w === 0 ? 1 : 0.35; skyU.uCloud.value = 0.5; skyU.uSunCol.value.setHex(0xbcd2ff); skyU.uCloudCol.value.setHex(0x0a1220);
        } else {
          skyU.uHorizon.value.copy(hz || _tmpC.setHex(DAY_HZ[w])); skyU.uZenith.value.setHex(0x2f6fb8).lerp(skyU.uHorizon.value, OVERCAST[w]);
          skyU.uDay.value = 1; skyU.uNight.value = 0; skyU.uCloud.value = CLOUD_COV[w]; skyU.uSunCol.value.setHex(0xfff1d0); skyU.uCloudCol.value.setHex(CLOUD_COL[w]);
        }
      }

      let envDay = null, envNight = null;
      try {
        const pmrem = new THREE.PMREMGenerator(renderer), envScene = new THREE.Scene();
        envScene.add(new THREE.Mesh(new THREE.SphereGeometry(50, 32, 16), skyMat));
        applySky('day', 0, 0, null); envDay = pmrem.fromScene(envScene, 0.03).texture;
        applySky('night', 0, 0, null); envNight = pmrem.fromScene(envScene, 0.03).texture;
        pmrem.dispose();
      } catch (e) {}

      (async () => {
        try {
          const [ec, rp, ub, op] = await Promise.all([
            import('three/addons/postprocessing/EffectComposer.js'), import('three/addons/postprocessing/RenderPass.js'),
            import('three/addons/postprocessing/UnrealBloomPass.js'), import('three/addons/postprocessing/OutputPass.js')
          ]);
          const w = window.innerWidth, h = window.innerHeight;
          const rt = new THREE.WebGLRenderTarget(w, h, { type: THREE.HalfFloatType, samples: 4 });
          const composer = new ec.EffectComposer(renderer, rt);
          composer.setPixelRatio(api.pr); composer.setSize(w, h); composer.addPass(new rp.RenderPass(scene, camera));
          const bloom = new ub.UnrealBloomPass(new THREE.Vector2(w, h), 0.14, 0.5, 1.5);
          composer.addPass(bloom); composer.addPass(new op.OutputPass());
          api.composer = composer; api.bloom = bloom; api.ready = true;
        } catch (e) {}
      })();

      api.update = (t) => {
        const mode = state.thermal ? 'thermal' : (state.night ? 'night' : 'day');
        const w = Math.min(Math.max(state.weatherIdx | 0, 0), 2);
        applySky(mode, w, t, scene.fog.color);
        skyU.uSunDir.value.copy(dirLight.position).sub(dirLight.target.position).normalize();
        skyDome.position.copy(camera.position);
        if (mode !== api.mode) { api.mode = mode; if (envDay && envNight) scene.environment = mode === 'night' ? envNight : envDay; }
        if (scene.environment) scene.environmentIntensity = mode === 'thermal' ? 0 : (mode === 'night' ? 0.08 : [0.22, 0.16, 0.12][w]);
        if (api.bloom) {
          const dark = mode !== 'day';
          api.bloom.threshold = dark ? 0.8 : 1.5; api.bloom.strength = (dark ? 0.5 : 0.14) * api.presetMul;
        }
      };

      api.render = (now) => {
        try { api.update(now / 1000); } catch (e) {}
        if (api.last) { const ft = now - api.last; if (ft < 250) api.avg = api.avg * 0.95 + ft * 0.05; }
        api.last = now; api.frames++;
        if (api.cooldown > 0) api.cooldown--;
        if (api.frames > 150 && api.cooldown === 0 && api.steps < 2 && api.avg > 40) {
          api.steps++; api.cooldown = 240;
          if (api.steps === 1 && api.composer) { api.pr = 1; api.composer.setPixelRatio(1); api.composer.setSize(window.innerWidth, window.innerHeight); }
          else { api.bloomOn = false; renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.25)); renderer.setSize(window.innerWidth, window.innerHeight); }
        }
        if (api.ready && api.bloomOn && api.composer) {
          try { api.composer.render(); return; } catch (e) { api.ready = false; }
        }
        renderer.render(scene, camera);
      };

      api.resize = () => { if (api.composer) { api.composer.setPixelRatio(api.pr); api.composer.setSize(window.innerWidth, window.innerHeight); } };
      api.preset = (i) => { api.presetMul = [1, 0.6, 1.4][i] || 1; };
      return api;
    })();

    let frameCount = 0, fpsAccum = 0, telAccum = 0;
    function animate(now) {
      requestAnimationFrame(animate);
      const dt = Math.min((now - state.lastTime) / 1000, 0.05);
      state.lastTime = now; state.elapsed += dt;

      frameCount++; fpsAccum += dt; telAccum += dt;
      if (fpsAccum >= 0.4) {
        state.fps = Math.round(frameCount / fpsAccum);
        document.getElementById('hud-fps').textContent = state.fps;
        frameCount = 0; fpsAccum = 0;
      }
      if (telAccum >= 1.0) {
        telAccum = 0;
        if (document.getElementById('telemetry-panel').classList.contains('open')) renderTelemetryPanel();
      }

      if (lockGroup.visible) lockRing.rotation.z += dt * 2.5;
      if (photoMarker.visible) photoRing.rotation.z -= dt * 1.6;

      updateWatchtowers(dt); updateDayTimer(dt); updateFireEffects(dt); updateWeatherCycle(dt);
      updateCivilCars(dt); updateThreats(dt); updateSupportUnit(dt); updateBombsAndEffects(dt);
      updateUAV(dt); updatePatrol(dt); updateLaserBeam(); updateCamera(dt); drawMinimap();
      gfxPlus.render(now);
    }

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
      gfxPlus.resize();
    });

    document.getElementById('hud-day').textContent = state.day;
    applyMission(state.missionIdx);
    updateMissionUI();
    requestAnimationFrame(animate);
  </script>
</body>
</html>
