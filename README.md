<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VΞWL | Fuel for the Vibe</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;700;900&display=swap" rel="stylesheet">
    <style>
        :root {
            --matte-black: #121212;
            --snow-white: #f5f5f7;
            --accent-gold: #d4af37;
            --glass: rgba(255, 255, 255, 0.1);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--matte-black);
            color: var(--snow-white);
            line-height: 1.6;
        }

        /* Navigation */
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 5%;
            position: fixed;
            width: 100%;
            top: 0;
            background: rgba(18, 18, 18, 0.8);
            backdrop-filter: blur(10px);
            z-index: 1000;
        }

        .logo { font-weight: 900; font-size: 1.5rem; letter-spacing: 3px; }

        /* Hero Section */
        header {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('your-van-image.jpg') no-repeat center center/cover;
            padding: 0 20px;
        }

        h1 { font-size: clamp(3rem, 10vw, 6rem); margin-bottom: 10px; font-weight: 900; }
        p.tagline { font-size: 1.2rem; text-transform: uppercase; letter-spacing: 5px; color: var(--accent-gold); }

        .btn {
            margin-top: 30px;
            padding: 15px 40px;
            border: 2px solid var(--snow-white);
            background: transparent;
            color: var(--snow-white);
            text-decoration: none;
            text-transform: uppercase;
            font-weight: bold;
            transition: 0.3s;
        }

        .btn:hover { background: var(--snow-white); color: var(--matte-black); }

        /* Location Section */
        .locations { padding: 100px 10%; text-align: center; }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 50px;
        }

        .card {
            background: var(--glass);
            padding: 40px;
            border-radius: 15px;
            border: 1px solid rgba(255,255,255,0.05);
        }

        .card h3 { color: var(--accent-gold); margin-bottom: 10px; }

        /* Menu Section */
        .menu-preview { padding: 80px 10%; background: #0a0a0a; text-align: center; }
        
        footer { padding: 50px; text-align: center; border-top: 1px solid var(--glass); opacity: 0.7; }

        @media (max-width: 768px) {
            h1 { font-size: 3rem; }
        }
    </style>
</head>
<body>

    <nav>
        <div class="logo">VΞWL</div>
        <div>FUEL FOR THE VIBE.</div>
    </nav>

    <header>
        <h1>VΞWL</h1>
        <p class="tagline">Alpine Artisanal Coffee</p>
        <a href="#location" class="btn">Find the Van</a>
    </header>

    <section id="location" class="locations">
        <h2>THE VIBE TRACKER</h2>
        <p>Catch us across the valley this week.</p>
        <div class="grid">
            <div class="card">
                <h3>GULMARG</h3>
                <p>Near Gondola Phase 1</p>
                <small>Mon - Tue</small>
            </div>
            <div class="card">
                <h3>SRINAGAR</h3>
                <p>Dal Lake Foreshore</p>
                <small>Wed - Fri</small>
            </div>
            <div class="card">
                <h3>PAHALGAM</h3>
                <p>Betaab Valley Road</p>
                <small>Sat - Sun</small>
            </div>
        </div>
    </section>

    <section class="menu-preview">
        <h2>ON THE SHELF</h2>
        <div class="grid">
            <div>
                <h4>Peak Espresso</h4>
                <p>Dark roasted, high altitude fuel.</p>
            </div>
            <div>
                <h4>Fruit Parfaits</h4>
                <p>Fresh local berries & honey yogurt.</p>
            </div>
            <div>
                <h4>Saffron Latte</h4>
                <p>Infused with Grade A Kashmiri Saffron.</p>
            </div>
        </div>
    </section>

    <footer>
        <p>&copy; 2026 VΞWL Mobile Café. Crafted in Jammu & Kashmir.</p>
    </footer>

</body>
</html>
