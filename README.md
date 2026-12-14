<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Aigerim Tosorbekova — Portfolio & Resume</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500&family=Plus+Jakarta+Sans:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #FAF9F6;
      --surface: #FFFFFF;
      --text-primary: #18181B;
      --text-secondary: #52525B;
      --accent: #1E3A5F;
      --accent-soft: #EEF2F6;
      --border: #E4E4E7;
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
      background-color: var(--bg);
      color: var(--text-primary);
      font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
      line-height: 1.65;
      -webkit-font-smoothing: antialiased;
    }

    .container {
      max-width: 880px;
      margin: 0 auto;
      padding: 0 24px;
    }

    /* Navigation */
    header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(250, 249, 246, 0.9);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
    }

    .nav-inner {
      display: flex;
      justify-content: space-between;
      align-items: center;
      height: 68px;
    }

    .brand {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-size: 1.45rem;
      font-weight: 700;
      color: var(--text-primary);
      text-decoration: none;
      letter-spacing: -0.01em;
    }

    .nav-links {
      display: flex;
      gap: 24px;
      align-items: center;
    }

    .nav-links a {
      text-decoration: none;
      color: var(--text-secondary);
      font-size: 0.9rem;
      font-weight: 500;
      transition: color 0.2s ease;
    }

    .nav-links a:hover {
      color: var(--accent);
    }

    /* Hero Section */
    .hero {
      padding: 72px 0 56px;
      border-bottom: 1px solid var(--border);
    }

    .badge {
      display: inline-block;
      background-color: var(--accent-soft);
      color: var(--accent);
      font-size: 0.8rem;
      font-weight: 600;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      padding: 6px 14px;
      border-radius: 999px;
      margin-bottom: 20px;
    }

    h1 {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-size: clamp(2.6rem, 6vw, 4rem);
      font-weight: 700;
      line-height: 1.1;
      letter-spacing: -0.02em;
      color: var(--text-primary);
      margin-bottom: 20px;
    }

    .lead {
      font-size: 1.1rem;
      color: var(--text-secondary);
      max-width: 680px;
      margin-bottom: 32px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 11px 20px;
      border-radius: 8px;
      font-size: 0.92rem;
      font-weight: 600;
      text-decoration: none;
      cursor: pointer;
      border: 1px solid transparent;
      transition: all 0.2s ease;
    }

    .btn-primary {
      background-color: var(--accent);
      color: #FFFFFF;
    }

    .btn-primary:hover {
      background-color: #162C49;
    }

    .btn-secondary {
      background-color: var(--surface);
      color: var(--text-primary);
      border-color: var(--border);
    }

    .btn-secondary:hover {
      border-color: var(--accent);
      color: var(--accent);
    }

    /* Sections */
    section {
      padding: 56px 0;
      border-bottom: 1px solid var(--border);
    }

    section:last-of-type {
      border-bottom: none;
    }

    .section-header {
      margin-bottom: 28px;
    }

    .section-eyebrow {
      font-size: 0.78rem;
      font-weight: 600;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 6px;
    }

    h2 {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-size: 2.1rem;
      font-weight: 700;
      color: var(--text-primary);
      line-height: 1.2;
    }

    /* Cards & Grids */
    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 20px;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 20px;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 24px;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .card:hover {
      transform: translateY(-2px);
      box-shadow: 0 10px 25px -10px rgba(0, 0, 0, 0.08);
    }

    .card-tag {
      display: inline-block;
      font-size: 0.75rem;
      font-weight: 600;
      color: var(--accent);
      background: var(--accent-soft);
      padding: 4px 10px;
      border-radius: 6px;
      margin-bottom: 12px;
    }

    .card h3 {
      font-size: 1.12rem;
      font-weight: 600;
      margin-bottom: 8px;
      color: var(--text-primary);
    }

    .card p, .card li {
      font-size: 0.94rem;
      color: var(--text-secondary);
    }

    .card ul {
      padding-left: 18px;
      margin-top: 10px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    /* Education Block */
    .edu-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-left: 4px solid var(--accent);
      border-radius: 12px;
      padding: 26px 28px;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      flex-wrap: wrap;
      gap: 16px;
    }

    .edu-box h3 {
      font-size: 1.25rem;
      font-weight: 600;
      margin-bottom: 4px;
    }

    .edu-meta {
      font-size: 0.9rem;
      font-weight: 600;
      color: var(--accent);
      background: var(--accent-soft);
      padding: 6px 12px;
      border-radius: 8px;
    }

    /* Languages */
    .lang-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
      gap: 16px;
    }

    .lang-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 18px 20px;
      text-align: center;
    }

    .lang-card strong {
      display: block;
      font-size: 1.05rem;
      color: var(--text-primary);
    }

    /* Contact Section */
    .contact-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 16px;
    }

    .contact-item {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 20px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 12px;
    }

    .contact-label {
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--text-secondary);
      font-weight: 600;
    }

    .contact-value {
      font-size: 1rem;
      font-weight: 600;
      color: var(--text-primary);
      text-decoration: none;
      word-break: break-all;
    }

    .contact-value:hover {
      color: var(--accent);
    }

    .copy-btn {
      align-self: flex-start;
      background: var(--accent-soft);
      color: var(--accent);
      border: none;
      border-radius: 6px;
      padding: 6px 12px;
      font-size: 0.8rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s ease;
    }

    .copy-btn:hover {
      background: #DCE4EE;
    }

    footer {
      padding: 36px 0 48px;
      text-align: center;
      color: var(--text-secondary);
      font-size: 0.88rem;
      border-top: 1px solid var(--border);
    }

    @media (max-width: 640px) {
      .nav-links {
        display: none;
      }
      .hero {
        padding: 48px 0 40px;
      }
    }

    @media print {
      header, .hero-actions, .copy-btn {
        display: none !important;
      }
      body {
        background: #FFFFFF;
      }
      section, .hero {
        padding: 24px 0;
      }
      .card, .edu-box, .contact-item, .lang-card {
        box-shadow: none;
        break-inside: avoid;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="container nav-inner">
      <a href="#" class="brand">Aigerim Tosorbekova</a>
      <nav class="nav-links">
        <a href="#education">Education</a>
        <a href="#honors">Honors</a>
        <a href="#leadership">Leadership</a>
        <a href="#languages">Languages</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <!-- Hero -->
    <section class="hero">
      <div class="badge">11th Grade Student &bull; Light Academy</div>
      <h1>Aigerim Tosorbekova</h1>
      <p class="lead">
        Motivated 11th-grade lyceum student with proven student government leadership, international olympiad recognition in mathematics and languages, and active involvement in school life. Multilingual communicator fluent in English, Turkish, Russian, and Kyrgyz.
      </p>
      <div class="hero-actions">
        <a href="#contact" class="btn btn-primary">Get in Touch</a>
        <button onclick="window.print()" class="btn btn-secondary">Print / Save as PDF</button>
      </div>
    </section>

    <!-- Education -->
    <section id="education">
      <div class="section-header">
        <div class="section-eyebrow">Academic Background</div>
        <h2>Education</h2>
      </div>
      <div class="edu-box">
        <div>
          <h3>Light Academy</h3>
          <p style="color: var(--text-secondary); font-size: 0.96rem;">
            Lyceum Program &mdash; Strong academic foundation alongside student governance and competitive olympiad participation.
          </p>
        </div>
        <div class="edu-meta">Grade 11</div>
      </div>
    </section>

    <!-- Honors & Olympiads -->
    <section id="honors">
      <div class="section-header">
        <div class="section-eyebrow">Competitive Achievements</div>
        <h2>Honors &amp; Olympiads</h2>
      </div>
      <div class="grid-3">
        <article class="card">
          <span class="card-tag">2nd Place</span>
          <h3>IFLC</h3>
          <p>International Festival of Language and Culture &mdash; recognized with 2nd place for language proficiency and cultural presentation.</p>
        </article>
        <article class="card">
          <span class="card-tag">Semi-Finalist</span>
          <h3>IMO</h3>
          <p>International Mathematical Olympiad &mdash; advanced to the semi-final stage through competitive analytical problem-solving.</p>
        </article>
        <article class="card">
          <span class="card-tag">Semi-Finalist</span>
          <h3>HIPPO English Olympiad</h3>
          <p>International English Language Olympiad &mdash; reached the semi-finals demonstrating strong reading, listening, and comprehension skills.</p>
        </article>
      </div>
    </section>

    <!-- Leadership & Activities -->
    <section id="leadership">
      <div class="section-header">
        <div class="section-eyebrow">Extracurricular Involvement</div>
        <h2>Leadership &amp; Activities</h2>
      </div>
      <div class="grid-2">
        <article class="card">
          <span class="card-tag">Student Government</span>
          <h3>Prime Minister &mdash; Light Academy</h3>
          <ul>
            <li>Represented the student body in school-wide governance and served as a liaison between students and lyceum administration.</li>
            <li>Coordinated student initiatives, assemblies, and school events while supporting student council operations.</li>
          </ul>
        </article>
        <article class="card">
          <span class="card-tag">School Club</span>
          <h3>Dancing Club &mdash; Light Academy</h3>
          <ul>
            <li>Participated actively in the lyceum Dancing Club, contributing to group rehearsals, choreography preparation, and school performances.</li>
            <li>Collaborated with peers to build teamwork, discipline, and stage confidence.</li>
          </ul>
        </article>
      </div>
    </section>

    <!-- Languages -->
    <section id="languages">
      <div class="section-header">
        <div class="section-eyebrow">Communication</div>
        <h2>Languages</h2>
      </div>
      <div class="lang-grid">
        <div class="lang-card"><strong>English</strong></div>
        <div class="lang-card"><strong>Turkish</strong></div>
        <div class="lang-card"><strong>Russian</strong></div>
        <div class="lang-card"><strong>Kyrgyz</strong></div>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact">
      <div class="section-header">
        <div class="section-eyebrow">Direct Reach</div>
        <h2>Contact</h2>
      </div>
      <div class="contact-grid">
        <div class="contact-item">
          <div>
            <div class="contact-label">Phone</div>
            <a href="tel:+996504664464" class="contact-value">+996 504 664 464</a>
          </div>
          <button class="copy-btn" onclick="copyText('0504664464', this)">Copy number</button>
        </div>
        <div class="contact-item">
          <div>
            <div class="contact-label">Email</div>
            <a href="mailto:t.aigerim199@gmail.com" class="contact-value">t.aigerim199@gmail.com</a>
          </div>
          <button class="copy-btn" onclick="copyText('t.aigerim199@gmail.com', this)">Copy email</button>
        </div>
        <div class="contact-item">
          <div>
            <div class="contact-label">Instagram</div>
            <a href="https://instagram.com/mizonniii" target="_blank" rel="noopener noreferrer" class="contact-value">@mizonniii</a>
          </div>
          <button class="copy-btn" onclick="copyText('@mizonniii', this)">Copy handle</button>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      &copy; <span id="year"></span> Aigerim Tosorbekova. All rights reserved.
    </div>
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();

    function copyText(text, btn) {
      navigator.clipboard.writeText(text).then(() => {
        const original = btn.textContent;
        btn.textContent = 'Copied!';
        setTimeout(() => {
          btn.textContent = original;
        }, 1600);
      });
    }
  </script>
</body>
</html>
