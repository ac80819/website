
:root {
  --bg: #f6f0e6;
  --paper: #fffdf9;
  --forest: #18241f;
  --forest-soft: #22352c;
  --sage: #596c58;
  --gold: #d5b26a;
  --text: #1f2723;
  --muted: #617067;
  --line: rgba(24, 36, 31, 0.12);
  --white-line: rgba(255, 255, 255, 0.12);
  --shadow: 0 24px 80px rgba(17, 22, 18, 0.14);
  --radius-lg: 32px;
  --radius-md: 22px;
}

* { box-sizing: border-box; }

html { scroll-behavior: smooth; }

body {
  margin: 0;
  font-family: "Inter", sans-serif;
  color: var(--text);
  background: var(--bg);
  line-height: 1.6;
}

img {
  display: block;
  width: 100%;
  height: auto;
}

a {
  color: inherit;
  text-decoration: none;
}

.container {
  width: min(1180px, calc(100% - 40px));
  margin: 0 auto;
}

.site-header {
  position: sticky;
  top: 0;
  z-index: 30;
  backdrop-filter: blur(14px);
  background: rgba(24, 36, 31, 0.84);
  border-bottom: 1px solid var(--white-line);
}

.nav-wrap {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  min-height: 76px;
}

.brand {
  display: flex;
  flex-direction: column;
}

.brand-kicker {
  color: rgba(255,255,255,0.6);
  font-size: 0.75rem;
  letter-spacing: 0.16em;
  text-transform: uppercase;
}

.brand-title {
  color: white;
  font-size: 1.08rem;
  font-weight: 700;
  letter-spacing: -0.02em;
}

.main-nav {
  display: flex;
  gap: 22px;
  color: rgba(255,255,255,0.82);
  font-size: 0.95rem;
}

.main-nav a:hover { color: white; }

.hero {
  position: relative;
  min-height: 92vh;
  display: flex;
  align-items: center;
  overflow: hidden;
  border-bottom: 1px solid var(--white-line);
  background: var(--forest);
}

.hero-bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  opacity: 0.34;
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background:
    linear-gradient(180deg, rgba(24,36,31,0.42) 0%, rgba(24,36,31,0.58) 48%, rgba(24,36,31,0.95) 100%);
}

.hero-grid {
  position: relative;
  z-index: 2;
  display: grid;
  grid-template-columns: 1.15fr 0.85fr;
  gap: 42px;
  align-items: end;
  padding: 90px 0 72px;
}

.eyebrow {
  margin: 0 0 14px;
  color: rgba(255,255,255,0.76);
  text-transform: uppercase;
  letter-spacing: 0.22em;
  font-size: 0.78rem;
  font-weight: 700;
}

.eyebrow.dark {
  color: var(--sage);
}

.hero-copy h1,
.section-heading h2,
.feature-copy h2,
.intro h2,
.callout h2 {
  margin: 0;
  line-height: 0.98;
  letter-spacing: -0.045em;
}

.hero-copy h1 {
  color: white;
  font-size: clamp(3rem, 7vw, 5.9rem);
  max-width: 760px;
}

.hero-text {
  margin: 22px 0 0;
  color: rgba(255,255,255,0.86);
  font-size: 1.15rem;
  max-width: 720px;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  margin-top: 28px;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 52px;
  padding: 0 22px;
  border-radius: 999px;
  font-weight: 700;
  transition: transform 0.18s ease, background 0.18s ease, border-color 0.18s ease;
}

.btn:hover { transform: translateY(-1px); }

.btn-primary {
  background: white;
  color: var(--forest);
}

.btn-secondary {
  border: 1px solid rgba(255,255,255,0.2);
  color: white;
  background: rgba(255,255,255,0.06);
}

.dark-outline {
  background: transparent;
  border-color: rgba(24,36,31,0.22);
  color: var(--forest);
}

.hero-cards {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.hero-card,
.hero-card-large {
  overflow: hidden;
  border-radius: 28px;
  border: 1px solid rgba(255,255,255,0.12);
  background: rgba(255,255,255,0.05);
  box-shadow: var(--shadow);
}

.hero-card-large {
  grid-column: 1 / -1;
}

.hero-card-large img {
  height: 300px;
  object-fit: cover;
}

.hero-card img {
  height: 210px;
  object-fit: cover;
}

.section {
  padding: 88px 0;
}

.intro-grid,
.callout-grid {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 34px;
  align-items: start;
}

.intro h2,
.callout h2,
.section-heading h2,
.feature-copy h2 {
  font-size: clamp(2rem, 4vw, 3.4rem);
}

.intro p,
.feature-copy p,
.callout p,
.section-heading p {
  color: var(--muted);
  font-size: 1.05rem;
}

.intro-panel,
.callout-panel {
  background: var(--paper);
  border: 1px solid var(--line);
  border-radius: var(--radius-lg);
  padding: 28px;
  box-shadow: var(--shadow);
}

.intro-panel h3,
.callout-panel h3 {
  margin-top: 0;
  margin-bottom: 16px;
  font-size: 1.35rem;
}

.intro-panel ul,
.callout-panel ul,
.feature-list {
  margin: 0;
  padding-left: 18px;
}

.intro-panel li,
.callout-panel li,
.feature-list li {
  margin-bottom: 10px;
}

.section-dark {
  background: var(--forest);
  color: white;
}

.section-dark .section-heading h2,
.section-dark .info-card h3 {
  color: white;
}

.section-dark .section-heading p {
  color: rgba(255,255,255,0.72);
}

.card-grid {
  margin-top: 36px;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 18px;
}

.info-card {
  background: rgba(255,255,255,0.04);
  border: 1px solid var(--white-line);
  border-radius: 26px;
  padding: 28px;
}

.card-number {
  color: var(--gold);
  display: inline-block;
  font-size: 0.8rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  font-weight: 700;
  margin-bottom: 16px;
}

.info-card p {
  color: rgba(255,255,255,0.74);
}

.feature-section {
  background: var(--bg);
}

.feature-section.alt {
  background: #efe7da;
}

.feature-grid {
  display: grid;
  grid-template-columns: 0.95fr 1.05fr;
  gap: 34px;
  align-items: center;
}

.alt .feature-grid {
  grid-template-columns: 1.05fr 0.95fr;
}

.feature-image {
  overflow: hidden;
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow);
  border: 1px solid var(--line);
}

.feature-image img {
  height: 100%;
  min-height: 420px;
  object-fit: cover;
}

.feature-copy {
  padding: 8px 0;
}

.gallery-grid {
  margin-top: 34px;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 18px;
}

.gallery-item {
  overflow: hidden;
  border-radius: 28px;
  background: var(--paper);
  border: 1px solid var(--line);
  box-shadow: var(--shadow);
}

.gallery-item.wide {
  grid-column: span 2;
}

.gallery-item img {
  height: 330px;
  object-fit: cover;
}

.gallery-item figcaption {
  padding: 16px 18px 18px;
  color: var(--muted);
  font-size: 0.95rem;
}

.callout {
  background: linear-gradient(180deg, #f1eadf 0%, #ebe1d0 100%);
}

.site-footer {
  background: var(--forest);
  color: rgba(255,255,255,0.76);
  padding: 34px 0 46px;
  border-top: 1px solid var(--white-line);
}

.footer-grid {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 30px;
  align-items: start;
}

.site-footer h3 {
  margin: 0 0 8px;
  color: white;
}

.footer-label {
  color: rgba(255,255,255,0.6);
  text-transform: uppercase;
  letter-spacing: 0.16em;
  font-size: 0.76rem;
  font-weight: 700;
}

.site-footer a {
  color: white;
  font-weight: 600;
}

@media (max-width: 1100px) {
  .hero-grid,
  .intro-grid,
  .callout-grid,
  .feature-grid,
  .alt .feature-grid {
    grid-template-columns: 1fr;
  }

  .card-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .hero-cards {
    max-width: 760px;
  }
}

@media (max-width: 760px) {
  .main-nav {
    display: none;
  }

  .container {
    width: min(100% - 24px, 1180px);
  }

  .hero-grid {
    padding: 76px 0 52px;
  }

  .hero-card-large img {
    height: 240px;
  }

  .hero-card img,
  .feature-image img,
  .gallery-item img {
    height: auto;
    min-height: 0;
  }

  .card-grid,
  .gallery-grid {
    grid-template-columns: 1fr;
  }

  .gallery-item.wide {
    grid-column: auto;
  }

  .section {
    padding: 70px 0;
  }

  .intro-panel,
  .callout-panel,
  .info-card {
    padding: 22px;
  }

  .footer-grid {
    grid-template-columns: 1fr;
  }
}
