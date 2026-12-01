<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cenderme Oyun — Resmi Oyun Portalı</title>
  <style>
    :root {
      --bg: #090d16;
      --panel: #111827;
      --panel-2: #182234;
      --border: rgba(251, 191, 36, 0.24);
      --gold: #fbbf24;
      --gold-2: #f59e0b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --ok: #34d399;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      background: radial-gradient(circle at top, #172033 0%, var(--bg) 58%);
      color: var(--text);
      min-height: 100vh;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 30;
      background: rgba(9, 13, 22, 0.92);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
      padding: 14px 24px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-badge {
      width: 42px;
      height: 42px;
      border-radius: 10px;
      background: linear-gradient(135deg, var(--gold), #ea580c);
      color: #090d16;
      font-weight: 900;
      display: grid;
      place-items: center;
      font-size: 16px;
      letter-spacing: 0.5px;
    }

    .brand-title { font-size: 18px; font-weight: 900; letter-spacing: 0.6px; color: var(--gold); }
    .brand-sub { font-size: 12px; color: var(--muted); }

    nav { display: flex; flex-wrap: wrap; gap: 8px; }

    .nav-btn {
      background: var(--panel);
      color: var(--text);
      border: 1px solid rgba(148, 163, 184, 0.25);
      padding: 8px 16px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
      transition: 0.18s ease;
    }

    .nav-btn:hover, .nav-btn.active {
      background: linear-gradient(90deg, var(--gold), var(--gold-2));
      color: #090d16;
      border-color: transparent;
    }

    .container { max-width: 1220px; margin: 0 auto; padding: 28px 20px 64px; }

    .hero {
      background: linear-gradient(135deg, rgba(251, 191, 36, 0.12), rgba(56, 189, 248, 0.08));
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 28px;
      margin-bottom: 26px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
    }

    .hero h1 { font-size: 28px; font-weight: 900; margin-bottom: 8px; }
    .hero p { color: #cbd5e1; max-width: 720px; line-height: 1.6; font-size: 14px; }

    .filter-bar { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 20px; }
    .filter-chip {
      background: var(--panel);
      color: #cbd5e1;
      border: 1px solid rgba(148, 163, 184, 0.22);
      padding: 6px 14px;
      border-radius: 8px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
    }
    .filter-chip.active { border-color: var(--gold); color: var(--gold); background: rgba(251, 191, 36, 0.1); }

    .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(310px, 1fr)); gap: 18px; }

    .card {
      background: linear-gradient(180deg, var(--panel-2), var(--panel));
      border: 1px solid rgba(148, 163, 184, 0.2);
      border-radius: 16px;
      padding: 20px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 16px;
      transition: transform 0.18s ease, border-color 0.18s ease;
    }

    .card:hover { transform: translateY(-3px); border-color: var(--gold); }

    .card-top { display: flex; justify-content: space-between; align-items: center; gap: 8px; }
    .tag {
      font-size: 11px;
      font-weight: 800;
      padding: 4px 10px;
      border-radius: 999px;
      background: rgba(251, 191, 36, 0.14);
      color: var(--gold);
      border: 1px solid rgba(251, 191, 36, 0.35);
    }
    .tag.blue { background: rgba(56, 189, 248, 0.14); color: var(--accent); border-color: rgba(56, 189, 248, 0.35); }

    .card h3 { font-size: 18px; font-weight: 800; margin-top: 10px; margin-bottom: 6px; }
    .card p { font-size: 13px; color: #cbd5e1; line-height: 1.55; }

    .meta-list {
      margin-top: 10px;
      font-size: 12px;
      color: var(--muted);
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .card-actions { display: flex; gap: 10px; flex-wrap: wrap; }

    .btn-primary {
      flex: 1;
      background: linear-gradient(90deg, var(--gold), var(--gold-2));
      color: #090d16;
      border: none;
      padding: 10px 14px;
      border-radius: 10px;
      font-weight: 800;
      font-size: 13px;
      cursor: pointer;
      text-decoration: none;
      text-align: center;
    }

    .btn-secondary {
      background: rgba(15, 23, 42, 0.8);
      color: var(--text);
      border: 1px solid rgba(148, 163, 184, 0.35);
      padding: 10px 14px;
      border-radius: 10px;
      font-weight: 700;
      font-size: 13px;
      cursor: pointer;
      text-decoration: none;
    }

    .tab-panel { display: none; }
    .tab-panel.active { display: block; }

    /* Oyun Oynatıcı Modal */
    #player-modal {
      position: fixed;
      inset: 0;
      z-index: 60;
      background: rgba(5, 8, 15, 0.96);
      display: none;
      flex-direction: column;
    }
    #player-modal.open { display: flex; }

    .player-bar {
      height: 54px;
      background: #0f172a;
      border-bottom: 1px solid var(--border);
      padding: 0 18px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .player-title { font-weight: 800; font-size: 14px; color: var(--gold); }
    .player-controls { display: flex; gap: 8px; }
    #player-frame { flex: 1; width: 100%; border: none; background: #090d16; }

    .info-box {
      background: var(--panel);
      border: 1px solid rgba(148, 163, 184, 0.22);
      border-radius: 16px;
      padding: 22px;
      line-height: 1.65;
      color: #cbd5e1;
      font-size: 14px;
    }
    .info-box h2 { color: var(--gold); font-size: 20px; margin-bottom: 10px; }
    .info-box ul { padding-left: 20px; margin-top: 8px; }
    .info-box li { margin-bottom: 6px; }
    code { background: #090d16; color: var(--gold); padding: 2px 6px; border-radius: 5px; font-size: 12px; }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <div class="brand-badge">CO</div>
      <div>
        <div class="brand-title">CENDERME OYUN</div>
        <div class="brand-sub">3D Simülasyon &amp; Web Oyun Portalı</div>
      </div>
    </div>
    <nav>
      <button class="nav-btn active" data-tab="oyunlar">Oyunlar</button>
      <button class="nav-btn" data-tab="kurulum">Dosya &amp; Yayın</button>
      <button class="nav-btn" data-tab="hakkimda">Hakkında</button>
    </nav>
  </header>

  <main class="container">
    <section id="tab-oyunlar" class="tab-panel active">
      <div class="hero">
        <div>
          <h1>Cenderme Oyun Merkezi</h1>
          <p>
            Anadolu temalı 3D simülasyonlar ve tarayıcı oyunları tek noktada toplandı.
            <strong>ANADOLU VİCE</strong> ve <strong>İHA-1 &amp; Asayiş Devriye</strong> oyunlarını
            site içindeki tam ekran pencereden veya ayrı sekmede başlatabilirsin.
          </p>
        </div>
      </div>

      <div class="filter-bar">
        <button class="filter-chip active" data-filter="all">Tümü (2)</button>
        <button class="filter-chip" data-filter="sim">3D Simülasyon</button>
        <button class="filter-chip" data-filter="operasyon">Keşif &amp; Devriye</button>
      </div>

      <div class="grid">
        <!-- 1. ANADOLU VİCE -->
        <article class="card" data-cat="sim">
          <div>
            <div class="card-top">
              <span class="tag">3D İLÇE SİMÜLASYONU</span>
              <span style="font-size:11px;color:var(--ok);font-weight:700;">● Hazır</span>
            </div>
            <h3>ANADOLU VİCE</h3>
            <p>
              Anadolu bozkırında devriye, kimlik &amp; GBT sorgusu, kaçan araç takibi,
              112 ambulans sevki, 110 itfaiye müdahalesi ve FPS silah modlu 3D ilçe simülasyonu.
            </p>
            <div class="meta-list">
              <span>• Dosya: <code>./anadolu-vice.html</code></span>
              <span>• Kontroller: <code>WASD</code> • <code>E</code> İn/Bin • <code>K</code> Sorgu • <code>V</code> FPS</span>
            </div>
          </div>
          <div class="card-actions">
            <button class="btn-primary" onclick="openGame('./anadolu-vice.html', 'ANADOLU VİCE — Anadolu İlçe Simülasyonu 3D')">
              Site İçinde Aç
            </button>
            <a class="btn-secondary" href="./anadolu-vice.html" target="_blank" rel="noopener">Yeni Sekme</a>
          </div>
        </article>

        <!-- 2. İHA-1 & ASAYİŞ DEVRİYE -->
        <article class="card" data-cat="operasyon">
          <div>
            <div class="card-top">
              <span class="tag blue">İHA &amp; ASAYİŞ 3D</span>
              <span style="font-size:11px;color:var(--ok);font-weight:700;">● Hazır</span>
            </div>
            <h3>İHA-1 &amp; Asayiş Devriye</h3>
            <p>
              Vadi, köprü, tünel ve KNP hatlarında İHA-1 keşif uçuşu, termal kamera,
              lazer hedef kilitleme ve Asayiş-01 kara devriyesi görevlerini içeren 3D simülasyon.
            </p>
            <div class="meta-list">
              <span>• Dosya: <code>./iha-1.html</code></span>
              <span>• Kontroller: <code>TAB</code> Mod • <code>WASD</code> + <code>Q/E</code> • <code>T</code> Termal • <code>F/B</code></span>
            </div>
          </div>
          <div class="card-actions">
            <button class="btn-primary" onclick="openGame('./iha-1.html', 'İHA-1 & Asayiş Devriye — 3D Simülasyon')">
              Site İçinde Aç
            </button>
            <a class="btn-secondary" href="./iha-1.html" target="_blank" rel="noopener">Yeni Sekme</a>
          </div>
        </article>
      </div>
    </section>

    <section id="tab-kurulum" class="tab-panel">
      <div class="info-box">
        <h2>Klasör Düzeni ve Yayın Adımları</h2>
        <p>
          Portalın ve iki 3D oyunun hatasız çalışması için ana dizinde aşağıdaki dosyaların bulunması gerekir:
        </p>
        <ul>
          <li><code>index.html</code> — Bu Cenderme Oyun ana portal sayfası.</li>
          <li><code>anadolu-vice.html</code> — <code>src</code> içindeki ANADOLU VİCE HTML kodu (CSS başındaki <code>-</code> karakterini <code>*</code> yapmayı unutma).</li>
          <li><code>iha-1.html</code> — İHA-1 &amp; Asayiş Devriye oyununun <code>&lt;!DOCTYPE html&gt;...&lt;/html&gt;</code> içeriği.</li>
        </ul>
      </div>
    </section>

    <section id="tab-hakkimda" class="tab-panel">
      <div class="info-box">
        <h2>Cenderme Oyun Hakkında</h2>
        <p>
          Cenderme Oyun, tek dosyalı tarayıcı oyunları ve 3D simülasyon projelerini düzenli bir arayüzde
          sunmak için oluşturulmuş kişisel oyun vitrinidir.
        </p>
      </div>
    </section>
  </main>

  <div id="player-modal" role="dialog" aria-modal="true">
    <div class="player-bar">
      <div class="player-title" id="player-title">Oyun Yükleniyor...</div>
      <div class="player-controls">
        <a id="player-external" class="btn-secondary" href="#" target="_blank" rel="noopener">Yeni Sekmede Aç</a>
        <button class="btn-secondary" onclick="closeGame()">Kapat [ESC]</button>
      </div>
    </div>
    <iframe id="player-frame" title="Oyun Penceresi" allow="autoplay; fullscreen; pointer-lock"></iframe>
  </div>

  <script>
    const navButtons = document.querySelectorAll('.nav-btn');
    const panels = document.querySelectorAll('.tab-panel');
    navButtons.forEach((btn) => {
      btn.addEventListener('click', () => {
        navButtons.forEach((b) => b.classList.remove('active'));
        panels.forEach((p) => p.classList.remove('active'));
        btn.classList.add('active');
        document.getElementById('tab-' + btn.dataset.tab).classList.add('active');
      });
    });

    const chips = document.querySelectorAll('.filter-chip');
    const cards = document.querySelectorAll('.card');
    chips.forEach((chip) => {
      chip.addEventListener('click', () => {
        chips.forEach((c) => c.classList.remove('active'));
        chip.classList.add('active');
        const f = chip.dataset.filter;
        cards.forEach((card) => {
          card.style.display = (f === 'all' || card.dataset.cat === f) ? 'flex' : 'none';
        });
      });
    });

    const modal = document.getElementById('player-modal');
    const frame = document.getElementById('player-frame');
    const titleEl = document.getElementById('player-title');
    const extLink = document.getElementById('player-external');

    function openGame(url, title) {
      titleEl.textContent = title;
      extLink.href = url;
      frame.src = url;
      modal.classList.add('open');
    }

    function closeGame() {
      modal.classList.remove('open');
      frame.src = '';
    }

    window.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && modal.classList.contains('open')) {
        closeGame();
      }
    });
  </script>
</body>
</html>
