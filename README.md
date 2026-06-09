[svendsen-bilpleje-udendoers-rens (1).html](https://github.com/user-attachments/files/28748993/svendsen-bilpleje-udendoers-rens.1.html)
<!DOCTYPE html>
<html lang="da">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Svendsen Bilpleje i Børkop. Professionel indvendig bilpleje, basis rens og dybderens til skarpe priser.">
  <title>Svendsen Bilpleje | Bilpleje i Børkop</title>
  <style>
    :root {
      --bg: #050607;
      --surface: #0e1012;
      --surface-2: #171a1e;
      --text: #f7f7f4;
      --muted: #c7c7c0;
      --line: rgba(255, 255, 255, 0.18);
      --gold: #e8e5db;
      --gold-strong: #ffffff;
      --green: #6fd29a;
      --shine: #b8c0c7;
      --shadow: 0 26px 80px rgba(0, 0, 0, 0.62);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      min-height: 100vh;
      background: var(--bg);
      color: var(--text);
      font-family: Inter, "Segoe UI", Arial, sans-serif;
      line-height: 1.6;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    img {
      max-width: 100%;
      display: block;
    }

    .container {
      width: min(1120px, calc(100% - 32px));
      margin: 0 auto;
    }

    .topbar {
      position: sticky;
      top: 0;
      z-index: 20;
      background: rgba(5, 6, 7, 0.9);
      border-bottom: 1px solid var(--line);
      backdrop-filter: blur(16px);
    }

    .nav {
      min-height: 72px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 22px;
    }

    .brand {
      display: grid;
      gap: 2px;
      font-weight: 800;
      letter-spacing: 0.08em;
      text-transform: uppercase;
    }

    .brand span {
      color: var(--gold);
      font-size: 0.78rem;
      letter-spacing: 0.18em;
    }

    .nav-links {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 22px;
      list-style: none;
      color: var(--muted);
      font-weight: 650;
      font-size: 0.95rem;
    }

    .nav-links a:hover {
      color: var(--text);
    }

    .nav-actions {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .icon-btn,
    .btn {
      min-height: 44px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 9px;
      border-radius: 6px;
      border: 1px solid transparent;
      font-weight: 800;
      cursor: pointer;
      transition: transform 0.18s ease, border-color 0.18s ease, background 0.18s ease;
    }

    .btn {
      padding: 12px 18px;
    }

    .btn:hover,
    .icon-btn:hover {
      transform: translateY(-1px);
    }

    .btn-primary {
      background: linear-gradient(180deg, #ffffff 0%, #d7d7d0 52%, #9da5ad 100%);
      color: #08090a;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.85), 0 14px 38px rgba(255, 255, 255, 0.12);
    }

    .btn-primary:hover {
      background: linear-gradient(180deg, #ffffff 0%, #efeee9 100%);
    }

    .btn-ghost {
      border-color: var(--line);
      color: var(--text);
      background: rgba(255, 255, 255, 0.04);
    }

    .icon-btn {
      width: 44px;
      background: rgba(255, 255, 255, 0.04);
      border-color: var(--line);
      color: var(--text);
    }

    .menu-toggle {
      display: none;
    }

    .hero {
      min-height: calc(100vh - 72px);
      display: grid;
      align-items: end;
      position: relative;
      overflow: hidden;
      isolation: isolate;
      background:
        radial-gradient(circle at 72% 22%, rgba(255, 255, 255, 0.22), transparent 18%),
        linear-gradient(115deg, rgba(5, 6, 7, 1) 0%, rgba(8, 10, 12, 0.96) 52%, rgba(22, 25, 29, 0.82) 100%);
    }

    .hero-inner {
      padding: 96px 0 58px;
      display: grid;
      grid-template-columns: 1fr;
      align-items: center;
      gap: 34px;
    }

    .hero-copy {
      max-width: 720px;
    }

    .eyebrow {
      color: var(--gold);
      font-weight: 850;
      text-transform: uppercase;
      letter-spacing: 0.16em;
      font-size: 0.78rem;
      margin-bottom: 14px;
    }

    h1 {
      font-size: clamp(2.6rem, 7vw, 5.9rem);
      line-height: 0.96;
      letter-spacing: 0;
      max-width: 780px;
    }

    .hero-copy p {
      max-width: 620px;
      margin-top: 22px;
      color: var(--muted);
      font-size: clamp(1.02rem, 2vw, 1.22rem);
    }

    .hero-actions {
      margin-top: 30px;
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
    }

    .simple-link {
      display: inline-block;
      margin-top: 16px;
      color: var(--gold);
      font-weight: 800;
      text-decoration: underline;
      text-underline-offset: 4px;
    }

    .simple-link:hover {
      color: var(--gold-strong);
    }

    .trust-row {
      grid-column: 1 / -1;
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      border: 1px solid var(--line);
      background: rgba(23, 26, 29, 0.78);
      box-shadow: var(--shadow);
      backdrop-filter: blur(14px);
    }

    .trust-item {
      padding: 18px;
      border-right: 1px solid var(--line);
    }

    .trust-item:last-child {
      border-right: 0;
    }

    .trust-item strong {
      display: block;
      color: var(--text);
      font-size: 1rem;
    }

    .trust-item span {
      color: var(--muted);
      font-size: 0.92rem;
    }

    section {
      padding: 86px 0;
    }

    .section-head {
      display: flex;
      align-items: end;
      justify-content: space-between;
      gap: 28px;
      margin-bottom: 34px;
    }

    .section-head h2 {
      font-size: clamp(2rem, 4vw, 3.2rem);
      line-height: 1.06;
      max-width: 650px;
    }

    .section-head p {
      color: var(--muted);
      max-width: 430px;
    }

    .services {
      background:
        linear-gradient(180deg, #070809 0%, #101316 100%);
    }

    .price-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 18px;
    }

    .price-card {
      min-height: 100%;
      display: flex;
      flex-direction: column;
      background: var(--surface);
      border: 1px solid var(--line);
      border-radius: 8px;
      padding: 28px;
      position: relative;
      overflow: hidden;
    }

    .price-card::before {
      content: "";
      position: absolute;
      inset: 0;
      pointer-events: none;
      background: linear-gradient(135deg, rgba(255, 255, 255, 0.13), transparent 32%);
    }

    .price-card.featured {
      border-color: rgba(255, 255, 255, 0.46);
      box-shadow: 0 0 0 1px rgba(255, 255, 255, 0.16), var(--shadow);
    }

    .card-top {
      display: flex;
      align-items: start;
      justify-content: space-between;
      gap: 18px;
      margin-bottom: 18px;
    }

    .card-top h3 {
      font-size: 1.35rem;
      letter-spacing: 0.04em;
      text-transform: uppercase;
    }

    .badge {
      flex: 0 0 auto;
      border: 1px solid rgba(255, 255, 255, 0.55);
      color: var(--gold);
      border-radius: 999px;
      padding: 5px 10px;
      font-size: 0.76rem;
      font-weight: 850;
    }

    .price {
      color: var(--text);
      font-size: 3rem;
      line-height: 1;
      font-weight: 900;
      margin-bottom: 18px;
      text-shadow: 0 0 20px rgba(255, 255, 255, 0.18);
    }

    .price small {
      color: var(--muted);
      font-size: 0.95rem;
      font-weight: 700;
    }

    .feature-list {
      list-style: none;
      display: grid;
      gap: 12px;
      margin-bottom: 24px;
      color: var(--muted);
      flex: 1;
    }

    .feature-list li {
      display: grid;
      grid-template-columns: 22px 1fr;
      gap: 8px;
    }

    .feature-list li::before {
      content: "✓";
      color: var(--green);
      font-weight: 900;
    }

    .addons {
      margin-top: 18px;
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 12px;
    }

    .addon {
      background: var(--surface-2);
      border: 1px solid var(--line);
      border-radius: 8px;
      padding: 18px;
      display: flex;
      justify-content: space-between;
      gap: 16px;
    }

    .addon span {
      color: var(--muted);
    }

    .addon strong {
      color: var(--gold);
      white-space: nowrap;
    }

    .process-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 14px;
    }

    .step {
      border-top: 1px solid var(--line);
      padding-top: 18px;
    }

    .step strong {
      color: var(--gold);
      font-size: 0.9rem;
    }

    .step h3 {
      margin: 8px 0;
      font-size: 1.08rem;
    }

    .step p {
      color: var(--muted);
      font-size: 0.95rem;
    }

    .booking {
      background:
        radial-gradient(circle at 80% 10%, rgba(255, 255, 255, 0.2), transparent 18%),
        linear-gradient(rgba(5, 6, 7, 0.88), rgba(5, 6, 7, 0.96)),
        url("svendsen-price-theme.jpg") center / cover;
    }

    .booking-layout {
      display: grid;
      grid-template-columns: 0.82fr 1.18fr;
      gap: 30px;
      align-items: start;
    }

    .contact-panel,
    .booking-form {
      background: rgba(23, 26, 29, 0.94);
      border: 1px solid var(--line);
      border-radius: 8px;
      padding: 28px;
      box-shadow: var(--shadow);
    }

    .contact-panel h2 {
      font-size: clamp(1.8rem, 4vw, 2.7rem);
      line-height: 1.08;
      margin-bottom: 14px;
    }

    .contact-panel p {
      color: var(--muted);
    }

    .contact-list {
      display: grid;
      gap: 14px;
      margin-top: 24px;
    }

    .contact-list a,
    .contact-list div {
      display: grid;
      gap: 2px;
      padding-top: 14px;
      border-top: 1px solid var(--line);
    }

    .contact-list strong {
      color: var(--gold);
    }

    .contact-list span {
      color: var(--text);
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 16px;
    }

    .field {
      display: grid;
      gap: 7px;
    }

    .field.full {
      grid-column: 1 / -1;
    }

    label {
      color: var(--text);
      font-weight: 760;
      font-size: 0.94rem;
    }

    input,
    select,
    textarea {
      width: 100%;
      min-height: 46px;
      border: 1px solid var(--line);
      border-radius: 6px;
      background: #0f1214;
      color: var(--text);
      padding: 12px;
      font: inherit;
    }

    textarea {
      min-height: 112px;
      resize: vertical;
    }

    .addon-options {
      display: grid;
      gap: 10px;
    }

    .addon-option {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      min-height: 48px;
      border: 1px solid var(--line);
      border-radius: 6px;
      background: #0f1214;
      padding: 12px;
      color: var(--text);
      cursor: pointer;
    }

    .addon-option span {
      color: var(--muted);
      font-weight: 800;
    }

    .addon-option input {
      width: 18px;
      min-height: 18px;
      accent-color: var(--green);
    }

    input:focus,
    select:focus,
    textarea:focus {
      outline: 2px solid rgba(216, 183, 91, 0.34);
      border-color: var(--gold);
    }

    .form-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 12px;
      margin-top: 18px;
    }

    .form-note {
      color: var(--muted);
      font-size: 0.92rem;
    }

    footer {
      padding: 30px 0;
      border-top: 1px solid var(--line);
      color: var(--muted);
      font-size: 0.92rem;
    }

    .footer-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 18px;
    }


    .about-owner {
      background: #0b0d0f;
      border-top: 1px solid var(--line);
    }

    .about-owner-inner {
      max-width: 860px;
    }

    .about-owner h2 {
      margin-top: 8px;
      font-size: clamp(2rem, 4vw, 3rem);
      line-height: 1.08;
    }

    .about-text {
      margin-top: 22px;
      display: grid;
      gap: 16px;
      color: var(--muted);
      font-size: 1.02rem;
    }
    @media (max-width: 860px) {
      .menu-toggle {
        display: inline-flex;
      }

      .nav {
        flex-wrap: wrap;
      }

      .nav-links {
        order: 3;
        width: 100%;
        display: none;
        flex-direction: column;
        align-items: stretch;
        gap: 0;
        padding-bottom: 14px;
      }

      .nav-links.is-open {
        display: flex;
      }

      .nav-links a {
        display: block;
        padding: 13px 0;
        border-top: 1px solid var(--line);
      }

      .hero {
        min-height: auto;
      }

      .hero-inner {
        padding-top: 76px;
        grid-template-columns: 1fr;
      }

      .trust-row,
      .price-grid,
      .addons,
      .process-grid,
      .booking-layout {
        grid-template-columns: 1fr;
      }

      .trust-item {
        border-right: 0;
        border-bottom: 1px solid var(--line);
      }

      .trust-item:last-child {
        border-bottom: 0;
      }

      .section-head,
      .footer-inner {
        display: grid;
      }

      .form-grid {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 520px) {
      .container {
        width: min(100% - 24px, 1120px);
      }

      .nav-actions .btn {
        display: none;
      }

      .hero-actions,
      .form-actions {
        display: grid;
      }

      .btn {
        width: 100%;
      }

      section {
        padding: 64px 0;
      }

      .price-card,
      .contact-panel,
      .booking-form {
        padding: 22px;
      }
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="container nav">
      <a class="brand" href="#top" aria-label="Svendsen Bilpleje forside">
        <span>Svendsen Bilpleje</span>
      </a>

      <button class="icon-btn menu-toggle" type="button" aria-label="Åbn menu" aria-expanded="false">☰</button>

      <ul class="nav-links" id="navLinks">
        <li><a href="#ydelser">Ydelser</a></li>
        <li><a href="#proces">Proces</a></li>
        <li><a href="#booking">Booking</a></li>
        <li><a href="#kontakt">Kontakt</a></li>
      </ul>

      <div class="nav-actions">
        <a class="btn btn-ghost" href="tel:+4522902435">22 90 24 35</a>
        <a class="btn btn-primary" href="#booking">Book tid</a>
      </div>
    </div>
  </header>

  <main id="top">
    <section class="hero">
      <div class="container hero-inner">
        <div class="hero-copy">
          <p class="eyebrow">Bilpleje i Børkop</p>
          <h1>Eksklusiv bilpleje med ren finish.</h1>
          <p>Professionel bilpleje med indvendig rens, udendørs rens og detaljeret finish. Klare priser, nem booking og personlig service.</p>
          <div class="hero-actions">
            <a class="btn btn-primary" href="#booking">Book din tid</a>
            <a class="btn btn-ghost" href="#ydelser">Se priser</a>
          </div>
          <a class="simple-link" href="#kontakt">Gå til kontakt</a>
        </div>

        <div class="trust-row" aria-label="Fordele">
          <div class="trust-item">
            <strong>Fra 300 kr</strong>
            <span>Indvendig rens til hverdagsbilen</span>
          </div>
          <div class="trust-item">
            <strong>Dybderens 500 kr</strong>
            <span>Grundig indvendig dybderens</span>
          </div>
          <div class="trust-item">
            <strong>Syrenvej 1C</strong>
            <span>Lokalt i 7080 Børkop</span>
          </div>
        </div>
      </div>
    </section>

    <section class="services" id="ydelser">
      <div class="container">
        <div class="section-head">
          <h2>Vælg den rens, der passer til bilen.</h2>
          <p>Vælg mellem indvendig rens, dybderens, udendørs rens eller en premium pakke med begge dele.</p>
        </div>

        <div class="price-grid">
          <article class="price-card">
            <div class="card-top">
              <h3>Basis rens</h3>
            </div>
            <div class="price">300 kr</div>
            <ul class="feature-list">
              <li>Grundig støvsugning af hele kabinen inkl. bagagerum</li>
              <li>Støvsugning af ét sæt måtter</li>
              <li>Aftørring af plastikflader og paneler</li>
              <li>Pudsning af ruder indvendigt</li>
              <li>Fjernelse af let snavs</li>
            </ul>
            <a class="btn btn-ghost" href="#booking" data-service-link="Basis rens">Book basis rens</a>
          </article>

          <article class="price-card featured">
            <div class="card-top">
              <h3>Dybderens</h3>
              <span class="badge">Mest valgt</span>
            </div>
            <div class="price">500 kr</div>
            <ul class="feature-list">
              <li>Alt fra Basis rens</li>
              <li>Sæderens i stof eller læder</li>
              <li>Rens af måtter og tæpper</li>
              <li>Detaljeret rens af kroge og sprækker</li>
              <li>Vinylpleje og gummipleje</li>
            </ul>
            <a class="btn btn-primary" href="#booking" data-service-link="Dybderens">Book dybderens</a>
          </article>
          <article class="price-card">
            <div class="card-top">
              <h3>Udendørs rens</h3>
            </div>
            <div class="price">300 kr</div>
            <ul class="feature-list">
              <li>Forvask</li>
              <li>Insektrens</li>
              <li>Fælgrens</li>
              <li>Autosampoo</li>
              <li>Voks og poleringsshampoo eller keramisk shampoo</li>
            </ul>
            <a class="btn btn-ghost" href="#booking" data-service-link="Udendørs rens">Book udendørs rens</a>
          </article>

          <article class="price-card featured">
            <div class="card-top">
              <h3>Premium pakke</h3>
              <span class="badge">Begge dele</span>
            </div>
            <div class="price">800 kr</div>
            <ul class="feature-list">
              <li>Alt fra Dybderens</li>
              <li>Forvask og insektrens</li>
              <li>Fælgrens</li>
              <li>Autosampoo</li>
              <li>Voks og poleringsshampoo eller keramisk shampoo</li>
            </ul>
            <a class="btn btn-primary" href="#booking" data-service-link="Premium pakke">Book premium pakke</a>
          </article>
        </div>

        <div class="addons" aria-label="Tillægsydelser">
          <div class="addon">
            <span>Meget beskidt bil</span>
            <strong>+100 kr</strong>
          </div>
          <div class="addon">
            <span>Fjernelse af hundehår</span>
            <strong>+250 kr</strong>
          </div>
          <div class="addon">
            <span>Imprægnering af sæder</span>
            <strong>+250 kr</strong>
          </div>
        </div>
      </div>
    </section>

    <section id="proces">
      <div class="container">
        <div class="section-head">
          <h2>Sådan foregår det.</h2>
          <p>En enkel proces, så du ved præcis hvad der sker fra booking til afhentning.</p>
        </div>
        <div class="process-grid">
          <div class="step">
            <strong>01</strong>
            <h3>Vælg ydelse</h3>
            <p>Vælg Basis rens, Dybderens, Udendørs rens eller Premium pakke ud fra bilens stand og behov.</p>
          </div>
          <div class="step">
            <strong>02</strong>
            <h3>Send booking</h3>
            <p>Udfyld formularen, så åbner den en besked klar til afsendelse.</p>
          </div>
          <div class="step">
            <strong>03</strong>
            <h3>Få bekræftelse</h3>
            <p>Du bliver kontaktet på telefon eller sms for at aftale tidspunkt.</p>
          </div>
          <div class="step">
            <strong>04</strong>
            <h3>Aflever bilen</h3>
            <p>Kom forbi på Syrenvej 1C i Børkop, og hent bilen ren og frisk.</p>
          </div>
        </div>
      </div>
    </section>

    <section class="booking" id="booking">
      <div class="container booking-layout">
        <aside class="contact-panel" id="kontakt">
          <p class="eyebrow">Kontakt</p>
          <h2>Klar til en renere bil?</h2>
          <p>Send en bookingforespørgsel, ring direkte, eller kig forbi efter aftale.</p>
          <div class="contact-list">
            <a href="tel:+4522902435">
              <strong>Telefon</strong>
              <span>22 90 24 35</span>
            </a>
            <div>
              <strong>Adresse</strong>
              <span>Syrenvej 1C, 7080 Børkop</span>
            </div>
            <div>
              <strong>Speciale</strong>
              <span>Indvendig og udendørs bilpleje</span>
            </div>
          </div>
        </aside>

        <form class="booking-form" id="bookingForm">
          <div class="form-grid">
            <div class="field full">
              <label for="service">Ydelse</label>
              <select id="service" name="service" required>
                <option value="Basis rens - 300 kr">Basis rens - 300 kr</option>
                <option value="Dybderens - 500 kr" selected>Dybderens - 500 kr</option>
                <option value="Udendørs rens - 300 kr">Udendørs rens - 300 kr</option>
                <option value="Premium pakke - 800 kr">Premium pakke - 800 kr</option>
              </select>
            </div>

            <div class="field">
              <label for="name">Navn</label>
              <input id="name" name="name" type="text" autocomplete="name" placeholder="Dit navn" required>
            </div>

            <div class="field">
              <label for="phone">Telefon</label>
              <input id="phone" name="phone" type="tel" autocomplete="tel" placeholder="Dit telefonnummer" required>
            </div>

            <div class="field">
              <label for="car">Bilmodel</label>
              <input id="car" name="car" type="text" placeholder="F.eks. VW Golf 7">
            </div>

            <div class="field">
              <label for="date">Ønsket dag</label>
              <select id="date" name="date" required>
                <option value="" selected disabled>Vælg dag</option>
                <option value="Mandag 15.30-20">Mandag 15.30-20</option>
                <option value="Tirsdag 14-20">Tirsdag 14-20</option>
                <option value="Onsdag 14-20">Onsdag 14-20</option>
                <option value="Torsdag 14-20">Torsdag 14-20</option>
                <option value="Fredag 14-20">Fredag 14-20</option>
                <option value="Lørdag 09-20">Lørdag 09-20</option>
                <option value="Søndag 09-19">Søndag 09-19</option>
              </select>
            </div>

            <div class="field full">
              <label>Vælg tillæg</label>
              <div class="addon-options">
                <label class="addon-option">
                  <input type="checkbox" name="addons" value="Meget beskidt bil +100 kr">
                  <strong>Meget beskidt bil</strong>
                  <span>+100 kr</span>
                </label>
                <label class="addon-option">
                  <input type="checkbox" name="addons" value="Fjernelse af hundehår +250 kr">
                  <strong>Fjernelse af hundehår</strong>
                  <span>+250 kr</span>
                </label>
                <label class="addon-option">
                  <input type="checkbox" name="addons" value="Imprægnering af sæder +250 kr">
                  <strong>Imprægnering af sæder</strong>
                  <span>+250 kr</span>
                </label>
              </div>
            </div>

            <div class="field full">
              <label for="addonsText">Bemærkninger</label>
              <textarea id="addonsText" name="addonsText" placeholder="Skriv evt. særlige ønsker eller spørgsmål"></textarea>
            </div>
          </div>

          <div class="form-actions">
            <button class="btn btn-primary" type="submit">Send booking på SMS</button>
            <a class="btn btn-ghost" href="tel:+4522902435">Ring i stedet</a>
          </div>
          <p class="form-note">Formularen sender ikke data til en server. Den åbner en SMS med dine oplysninger, så du selv kan sende den.</p>
        </form>
      </div>
    </section>

    <section class="about-owner" id="hvem-er-jeg">
      <div class="container about-owner-inner">
        <p class="eyebrow">Hvem er jeg?</p>
        <h2>Hej, jeg hedder Alexander.</h2>
        <div class="about-text">
          <p>Jeg er 14 år og bor i Børkop. Siden jeg var helt lille, har jeg haft en kæmpe passion for biler. For mig er en bil ikke bare noget, der skal køre fra A til B. Det er noget, der skal passes på, plejes og skinne.</p>
          <p>Jeg har startet Svendsen Bilpleje, fordi jeg elsker synet af en fuldstændig ren bil, og fordi jeg gerne vil hjælpe bilejere i Børkop og omegn med at spare tid i en travl hverdag.</p>
          <p>Selvom jeg er ung, går jeg ekstremt meget op i detaljerne. Jeg bruger de rigtige metoder og skånsomt udstyr, som for eksempel professionel kemi, så din bil bliver behandlet ordentligt og med respekt.</p>
          <p>Når du vælger Svendsen Bilpleje, støtter du en lokal, ung iværksætter, og du får en bil, du kan blive glad for og stolt af at køre i.</p>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container footer-inner">
      <p>© 2026 Svendsen Bilpleje</p>
      <p>Professionel bilpleje i Børkop</p>
    </div>
  </footer>

  <script>
    const menuToggle = document.querySelector(".menu-toggle");
    const navLinks = document.querySelector("#navLinks");
    const serviceSelect = document.querySelector("#service");

    menuToggle.addEventListener("click", () => {
      const isOpen = navLinks.classList.toggle("is-open");
      menuToggle.setAttribute("aria-expanded", String(isOpen));
    });

    document.querySelectorAll(".nav-links a").forEach((link) => {
      link.addEventListener("click", () => {
        navLinks.classList.remove("is-open");
        menuToggle.setAttribute("aria-expanded", "false");
      });
    });

    document.querySelectorAll("[data-service-link]").forEach((link) => {
      link.addEventListener("click", () => {
        const service = link.dataset.serviceLink;
        const option = [...serviceSelect.options].find((item) => {
          return item.textContent.includes(service) || item.value.includes(service);
        });
        if (option) serviceSelect.value = option.value;
      });
    });

    document.querySelector("#bookingForm").addEventListener("submit", (event) => {
      event.preventDefault();
      const data = new FormData(event.currentTarget);
      const selectedAddons = data.getAll("addons");
      const lines = [
        "Hej Svendsen Bilpleje",
        "",
        "Jeg vil gerne booke tid.",
        `Ydelse: ${data.get("service")}`,
        `Navn: ${data.get("name")}`,
        `Telefon: ${data.get("phone")}`,
        `Bilmodel: ${data.get("car") || "Ikke angivet"}`,
        `Ønsket dag: ${data.get("date") || "Ikke angivet"}`,
        `Tillæg: ${selectedAddons.length ? selectedAddons.join(", ") : "Ingen"}`,
        `Bemærkninger: ${data.get("addonsText") || "Ingen"}`
      ];

      window.location.href = `sms:+4522902435?body=${encodeURIComponent(lines.join("\n"))}`;
    });
  </script>
</body>
</html>
















