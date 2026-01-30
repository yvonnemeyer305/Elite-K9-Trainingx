# Elite-K9-Trainingx
<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <title>STSK9 Style Website</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Oswald:wght@400;600;700&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">

    <style>
        :root {
            --black: #0b0b0b;
            --dark: #1a1a1a;
            --gold: #c9a24d;
            --white: #f5f5f5;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: var(--black);
            color: var(--white);
            line-height: 1.6;
        }

        h1, h2, h3 {
            font-family: 'Oswald', sans-serif;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        header {
            height: 100vh;
            background: linear-gradient(
                rgba(0,0,0,0.75),
                rgba(0,0,0,0.85)
            ),
            url('https://images.unsplash.com/photo-1601758064224-83c7a6b39c0c') center/cover no-repeat;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
        }

        header h1 {
            font-size: 4rem;
            color: var(--gold);
        }

        header p {
            max-width: 600px;
            margin: 20px auto;
            font-size: 1.1rem;
        }

        .btn {
            display: inline-block;
            margin-top: 30px;
            padding: 14px 40px;
            border: 2px solid var(--gold);
            color: var(--gold);
            text-decoration: none;
            font-weight: 600;
            transition: 0.3s;
        }

        .btn:hover {
            background: var(--gold);
            color: var(--black);
        }

        section {
            padding: 80px 10%;
        }

        .services {
            background: var(--dark);
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
        }

        .service-box {
            border: 1px solid rgba(201,162,77,0.3);
            padding: 30px;
            text-align: center;
        }

        .service-box h3 {
            color: var(--gold);
            margin-bottom: 15px;
        }

        .about {
            text-align: center;
        }

        .about h2 {
            color: var(--gold);
            margin-bottom: 20px;
        }

        .cta {
            background: linear-gradient(90deg, var(--black), var(--dark));
            text-align: center;
        }

        footer {
            padding: 30px;
            text-align: center;
            font-size: 0.9rem;
            background: #050505;
            color: #777;
        }
    </style>
</head>
<body>

<header>
    <div>
        <h1>Elite K9 Unit</h1>
        <p>Disziplin. Kontrolle. Loyalität.  
        Professionelles Training & Schutz auf höchstem Niveau.</p>
        <a href="#kontakt" class="btn">Kontakt aufnehmen</a>
    </div>
</header>

<section class="services">
    <div class="service-box">
        <h3>Schutzhund</h3>
        <p>Professionelle Ausbildung für maximale Kontrolle und Sicherheit.</p>
    </div>
    <div class="service-box">
        <h3>Gehorsam</h3>
        <p>Absolute Disziplin – auf Kommando, in jeder Situation.</p>
    </div>
    <div class="service-box">
        <h3>Security K9</h3>
        <p>Hunde für Objektschutz, Personenschutz & Spezialaufgaben.</p>
    </div>
</section>

<section class="about">
    <h2>Über Uns</h2>
    <p>
        Unsere Philosophie basiert auf Vertrauen, Struktur und Konsequenz.  
        Kein Spiel – sondern Präzision.
    </p>
</section>

<section class="cta" id="kontakt">
    <h2>Bereit für das nächste Level?</h2>
    <p>Kontaktiere uns für ein individuelles Training.</p>
    <a href="#" class="btn">Jetzt anfragen</a>
</section>

<footer>
    © 2026 Elite K9 – Gold / Black Concept
</footer>

</body>
</html>
