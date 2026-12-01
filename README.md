<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CENDERME | Oyun Portalı</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;900&family=Inter:wght@400;600;700&display=swap');

        :root {
            --bg-dark: #090b10;
            --card-bg: #131722;
            --accent: #00f0ff;
            --accent-2: #ff2a5f;
            --text-main: #ffffff;
            --text-muted: #8b949e;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text-main);
            font-family: 'Inter', sans-serif;
            min-height: 100vh;
            overflow-x: hidden;
            background-image: 
                radial-gradient(circle at 15% 20%, rgba(0, 240, 255, 0.08) 0%, transparent 40%),
                radial-gradient(circle at 85% 80%, rgba(255, 42, 95, 0.08) 0%, transparent 40%);
        }

        /* Üst Menü (Navbar) */
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 5%;
            background: rgba(9, 11, 16, 0.8);
            backdrop-filter: blur(12px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.08);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .brand {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.6rem;
            font-weight: 900;
            letter-spacing: 2px;
            color: var(--text-main);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .brand span {
            color: var(--accent);
            text-shadow: 0 0 12px rgba(0, 240, 255, 0.6);
        }

        .user-badge {
            background: rgba(0, 240, 255, 0.1);
            border: 1px solid var(--accent);
            color: var(--accent);
            padding: 6px 14px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            letter-spacing: 1px;
        }

        /* Kapak Bölümü (Hero) */
        .hero {
            position: relative;
            margin: 30px 5% 50px;
            padding: 70px 40px;
            border-radius: 24px;
            background: linear-gradient(135deg, #121826 0%, #0a0d14 100%);
            border: 1px solid rgba(255, 255, 255, 0.1);
            overflow: hidden;
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6);
            display: flex;
            flex-direction: column;
            align-items: flex-start;
            justify-content: center;
        }

        /* Kapak Arka Plan Efekti */
        .hero::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -10%;
            width: 500px;
            height: 500px;
            background: radial-gradient(circle, rgba(0, 240, 255, 0.18) 0%, transparent 70%);
            filter: blur(40px);
            z-index: 0;
        }

        .hero-content {
            position: relative;
            z-index: 1;
            max-width: 650px;
        }

        .hero-tag {
            display: inline-block;
            background: var(--accent-2);
            color: #fff;
            font-size: 0.75rem;
            font-weight: 700;
            text-transform: uppercase;
            padding: 5px 12px;
            border-radius: 6px;
            letter-spacing: 1.5px;
            margin-bottom: 16px;
        }

        .hero h1 {
            font-family: 'Orbitron', sans-serif;
            font-size: clamp(2rem, 5vw, 3.5rem);
            font-weight: 900;
            line-height: 1.1;
            margin-bottom: 16px;
            background: linear-gradient(to right, #ffffff, #a5b4fc);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero p {
            color: var(--text-muted);
            font-size: 1.05rem;
            line-height: 1.6;
            margin-bottom: 28px;
        }

        .hero-btn {
            display: inline-block;
            background: var(--accent);
            color: #000;
            font-family: 'Orbitron', sans-serif;
            font-weight: 700;
            font-size: 0.95rem;
            padding: 14px 28px;
            border-radius: 10px;
            text-decoration: none;
            transition: transform 0.2s, box-shadow 0.2s;
            box-shadow: 0 0 20px rgba(0, 240, 255, 0.4);
        }

        .hero-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 0 30px rgba(0, 240, 255, 0.7);
        }

        /* Oyunlar Başlığı */
        .section-header {
            padding: 0 5%;
            margin-bottom: 25px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .section-header h2 {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.5rem;
            letter-spacing: 1px;
            border-left: 4px solid var(--accent);
            padding-left: 12px;
        }

        /* Oyun Kartları Izgarası */
        .games-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(290px, 1fr));
            gap: 24px;
            padding: 0 5% 60px;
        }

        .game-card {
            background: var(--card-bg);
            border: 1px solid rgba(255, 255, 255, 0.08);
            border-radius: 16px;
            overflow: hidden;
            transition: transform 0.3s ease, border-color 0.3s ease, box-shadow 0.3s ease;
            display: flex;
            flex-direction: column;
        }

        .game-card:hover {
            transform: translateY(-6px);
            border-color: var(--accent);
            box-shadow: 0 12px 30px rgba(0, 240, 255, 0.15);
        }

        .game-cover {
            height: 170px;
            background: linear-gradient(45deg, #1b2234, #283149);
            position: relative;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
        }

        .game-cover img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .game-cover-placeholder {
            font-family: 'Orbitron', sans-serif;
            font-size: 2.5rem;
            color: rgba(255, 255, 255, 0.15);
            font-weight: 900;
        }

        .game-info {
            padding: 20px;
            display: flex;
            flex-direction: column;
            flex-grow: 1;
        }

        .game-title {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.15rem;
            font-weight: 700;
            margin-bottom: 8px;
            color: var(--text-main);
        }

        .game-desc {
            color: var(--text-muted);
            font-size: 0.9rem;
            line-height: 1.5;
            margin-bottom: 20px;
            flex-grow: 1;
        }

        .play-btn {
            display: block;
            text-align: center;
            background: rgba(255, 255, 255, 0.06);
            color: var(--text-main);
            text-decoration: none;
            padding: 12px;
            border-radius: 10px;
            font-weight: 600;
            font-size: 0.95rem;
            border: 1px solid rgba(255, 255, 255, 0.1);
            transition: background 0.2s, color 0.2s, border-color 0.2s;
        }

        .game-card:hover .play-btn {
            background: var(--accent);
            color: #000;
            border-color: var(--accent);
        }

        /* Alt Bilgi (Footer) */
        footer {
            text-align: center;
            padding: 30px 5%;
            border-top: 1px solid rgba(255, 255, 255, 0.06);
            color: var(--text-muted);
            font-size: 0.85rem;
        }

        @media (max-width: 600px) {
            .hero {
                padding: 40px 24px;
            }
            .brand {
                font-size: 1.25rem;
            }
        }
    </style>
</head>
<body>

    <header>
        <div class="brand">CENDERME<span>.HUB</span></div>
        <div class="user-badge">@cenderme</div>
    </header>

    <section class="hero">
        <div class="hero-content">
            <span class="hero-tag">Resmi Oyun Arşivi</span>
            <h1>CENDERME OYUN MERKEZİ</h1>
            <p>Özel geliştirilen web oyunları, simülasyonlar ve aksiyon dolu görevler tek bir adreste. İstediğin oyunu seç ve hemen tarayıcı üzerinden oynamaya başla.</p>
            <a href="#oyunlar" class="hero-btn">OYUNLARI KEŞFET</a>
        </div>
    </section>

    <div class="section-header" id="oyunlar">
        <h2>OYUNLARIM</h2>
    </div>

    <main class="games-grid">
        
        <!-- 1. OYUN KARTI (href kısmına kendi oyun dosyanın adını yaz) -->
        <article class="game-card">
            <div class="game-cover">
                <!-- Kapak resmi eklemek istersen alttaki img etiketini kullanabilirsin -->
                <!-- <img src="kapak1.jpg" alt="Oyun 1"> -->
                <div class="game-cover-placeholder">01</div>
            </div>
            <div class="game-info">
                <h3 class="game-title">Oyun Adı 1</h3>
                <p class="game-desc">Oyunun kısa açıklaması buraya gelecek. Türü, görevi veya öne çıkan özelliği.</p>
                <a href="oyun1.html" class="play-btn">OYNA</a>
            </div>
        </article>

        <!-- 2. OYUN KARTI -->
        <article class="game-card">
            <div class="game-cover">
                <div class="game-cover-placeholder">02</div>
            </div>
            <div class="game-info">
                <h3 class="game-title">Oyun Adı 2</h3>
                <p class="game-desc">Oyunun kısa açıklaması buraya gelecek. Türü, görevi veya öne çıkan özelliği.</p>
                <a href="oyun2.html" class="play-btn">OYNA</a>
            </div>
        </article>

        <!-- 3. OYUN KARTI (Yeni oyun eklemek için bu article bloğunu kopyalayıp yapıştırabilirsin) -->
        <article class="game-card">
            <div class="game-cover">
                <div class="game-cover-placeholder">03</div>
            </div>
            <div class="game-info">
                <h3 class="game-title">Oyun Adı 3</h3>
                <p class="game-desc">Oyunun kısa açıklaması buraya gelecek. Türü, görevi veya öne çıkan özelliği.</p>
                <a href="oyun3.html" class="play-btn">OYNA</a>
            </div>
        </article>

    </main>

    <footer>
        &copy; 2026 CENDERME | Tüm Hakları Saklıdır.
    </footer>

</body>
</html>
