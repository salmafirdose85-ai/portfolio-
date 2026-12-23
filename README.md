<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Salma Firdose — Model Portfolio</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400&family=Inter:wght@300;400;500&display=swap"
    rel="stylesheet"
  />
  <style>
    :root {
      --bg: #faf8f5;
      --surface: #f2eee8;
      --ink: #1a1917;
      --muted: #6b665e;
      --accent: #9c7c5c;
      --border: #e5dfd6;
      --serif: "Cormorant Garamond", Georgia, serif;
      --sans: "Inter", -apple-system, BlinkMacSystemFont, sans-serif;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background: var(--bg);
      color: var(--ink);
      font-family: var(--sans);
      font-weight: 300;
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    img {
      display: block;
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    /* Navigation */
    header {
      position: sticky;
      top: 0;
      z-index: 50;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 1.25rem 5%;
      background: rgba(250, 248, 245, 0.9);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border);
    }

    .brand {
      font-family: var(--serif);
      font-size: 1.5rem;
      font-weight: 500;
      letter-spacing: 0.08em;
      text-transform: uppercase;
    }

    nav {
      display: flex;
      gap: 2rem;
      font-size: 0.8rem;
      letter-spacing: 0.14em;
      text-transform: uppercase;
    }

    nav a {
      position: relative;
      padding-bottom: 2px;
      color: var(--muted);
      transition: color 0.25s ease;
    }

    nav a:hover {
      color: var(--ink);
    }

    /* Hero */
    .hero {
      display: grid;
      grid-template-columns: 1.1fr 0.9fr;
      min-height: calc(100vh - 72px);
      max-width: 1440px;
      margin: 0 auto;
    }

    .hero-text {
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 4rem 8% 4rem 6%;
    }

    .eyebrow {
      font-size: 0.75rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 1.25rem;
    }

    .hero h1 {
      font-family: var(--serif);
      font-size: clamp(3rem, 6vw, 5.25rem);
      font-weight: 400;
      line-height: 1.05;
      margin-bottom: 1.5rem;
    }

    .hero h1 em {
      font-style: italic;
      color: var(--accent);
    }

    .hero p {
      max-width: 440px;
      color: var(--muted);
      font-size: 0.98rem;
      margin-bottom: 2.5rem;
    }

    .hero-actions {
      display: flex;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .btn {
      display: inline-block;
      padding: 0.9rem 2rem;
      font-size: 0.75rem;
      letter-spacing: 0.16em;
      text-transform: uppercase;
      border: 1px solid var(--ink);
      cursor: pointer;
      transition: all 0.25s ease;
    }

    .btn-primary {
      background: var(--ink);
      color: var(--bg);
    }

    .btn-primary:hover {
      background: transparent;
      color: var(--ink);
    }

    .btn-outline {
      background: transparent;
      color: var(--ink);
    }

    .btn-outline:hover {
      background: var(--ink);
      color: var(--bg);
    }

    .hero-media {
      position: relative;
      overflow: hidden;
      background: var(--surface);
    }

    .hero-media img {
      object-position: center top;
    }

    /* Sections */
    section {
      max-width: 1280px;
      margin: 0 auto;
      padding: 5.5rem 5%;
    }

    .section-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      flex-wrap: wrap;
      gap: 1.5rem;
      margin-bottom: 3rem;
      padding-bottom: 1.25rem;
      border-bottom: 1px solid var(--border);
    }

    .section-title {
      font-family: var(--serif);
      font-size: clamp(2rem, 4vw, 3rem);
      font-weight: 400;
    }

    /* Filter buttons */
    .filters {
      display: flex;
      gap: 1.25rem;
      flex-wrap: wrap;
    }

    .filter-btn {
      background: none;
      border: none;
      font-family: var(--sans);
      font-size: 0.75rem;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--muted);
      cursor: pointer;
      padding-bottom: 4px;
      border-bottom: 1px solid transparent;
      transition: all 0.2s ease;
    }

    .filter-btn.active,
    .filter-btn:hover {
      color: var(--ink);
      border-bottom-color: var(--ink);
    }

    /* Portfolio Grid */
    .gallery {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 1.5rem;
    }

    .gallery-item {
      position: relative;
      aspect-ratio: 3 / 4;
      overflow: hidden;
      background: var(--surface);
      cursor: pointer;
    }

    .gallery-item.hidden {
      display: none;
    }

    .gallery-item img {
      transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
    }

    .gallery-item:hover img {
      transform: scale(1.04);
    }

    .gallery-caption {
      position: absolute;
      inset: auto 0 0 0;
      padding: 1.25rem;
      background: linear-gradient(transparent, rgba(26, 25, 23, 0.72));
      color: #fff;
      opacity: 0;
      transition: opacity 0.3s ease;
    }

    .gallery-item:hover .gallery-caption {
      opacity: 1;
    }

    .gallery-caption span {
      display: block;
      font-size: 0.68rem;
      letter-spacing: 0.16em;
      text-transform: uppercase;
      opacity: 0.85;
    }

    .gallery-caption strong {
      font-family: var(--serif);
      font-size: 1.2rem;
      font-weight: 400;
    }

    /* Stats / Comp Card */
    .stats-section {
      background: var(--surface);
      max-width: 100%;
    }

    .stats-inner {
      max-width: 1280px;
      margin: 0 auto;
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 2.5rem 2rem;
      margin-top: 2rem;
    }

    .stat-item {
      border-top: 1px solid var(--border);
      padding-top: 1rem;
    }

    .stat-label {
      font-size: 0.72rem;
      letter-spacing: 0.16em;
      text-transform: uppercase;
      color: var(--muted);
      margin-bottom: 0.35rem;
    }

    .stat-value {
      font-family: var(--serif);
      font-size: 1.65rem;
      font-weight: 500;
    }

    /* About */
    .about-grid {
      display: grid;
      grid-template-columns: 0.85fr 1.15fr;
      gap: 4rem;
      align-items: center;
    }

    .about-photo {
      aspect-ratio: 4 / 5;
      background: var(--surface);
      overflow: hidden;
    }

    .about-copy p {
      color: var(--muted);
      margin-bottom: 1.25rem;
      font-size: 0.98rem;
    }

    .highlights {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 1.5rem;
      margin-top: 2rem;
      padding-top: 1.5rem;
      border-top: 1px solid var(--border);
    }

    .highlights h4 {
      font-family: var(--serif);
      font-size: 1.25rem;
      font-weight: 500;
      margin-bottom: 0.25rem;
    }

    .highlights p {
      font-size: 0.85rem;
      margin: 0;
    }

    /* Contact */
    .contact-grid {
      display: grid;
      grid-template-columns: 1fr 1.2fr;
      gap: 4rem;
    }

    .contact-info p {
      color: var(--muted);
      margin-bottom: 1.75rem;
    }

    .contact-details {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 1rem;
      font-size: 0.95rem;
    }

    .contact-details span {
      display: block;
      font-size: 0.7rem;
      letter-spacing: 0.16em;
      text-transform: uppercase;
      color: var(--muted);
    }

    form {
      display: grid;
      gap: 1.25rem;
    }

    .form-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1.25rem;
    }

    input,
    select,
    textarea {
      width: 100%;
      padding: 0.9rem 1rem;
      background: transparent;
      border: 1px solid var(--border);
      font-family: var(--sans);
      font-size: 0.9rem;
      color: var(--ink);
      outline: none;
      transition: border-color 0.2s ease;
    }

    input:focus,
    select:focus,
    textarea:focus {
      border-color: var(--ink);
    }

    textarea {
      min-height: 130px;
      resize: vertical;
    }

    .form-status {
      font-size: 0.88rem;
      color: var(--accent);
      display: none;
    }

    /* Footer */
    footer {
      border-top: 1px solid var(--border);
      padding: 2rem 5%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
      font-size: 0.78rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--muted);
    }

    /* Lightbox */
    .lightbox {
      position: fixed;
      inset: 0;
      z-index: 100;
      background: rgba(18, 17, 15, 0.94);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 2rem;
    }

    .lightbox.open {
      display: flex;
    }

    .lightbox img {
      max-width: 90vw;
      max-height: 85vh;
      width: auto;
      height: auto;
      object-fit: contain;
    }

    .lightbox-close {
      position: absolute;
      top: 1.5rem;
      right: 2rem;
      background: none;
      border: none;
      color: #fff;
      font-size: 2rem;
      cursor: pointer;
    }

    /* Responsive */
    @media (max-width: 960px) {
      .hero {
        grid-template-columns: 1fr;
        min-height: auto;
      }
      .hero-media {
        height: 60vh;
      }
      .gallery {
        grid-template-columns: repeat(2, 1fr);
      }
      .stats-grid {
        grid-template-columns: repeat(2, 1fr);
      }
      .about-grid,
      .contact-grid {
        grid-template-columns: 1fr;
        gap: 2.5rem;
      }
    }

    @media (max-width: 600px) {
      nav {
        gap: 1rem;
        font-size: 0.7rem;
      }
      .gallery {
        grid-template-columns: 1fr;
      }
      .form-row {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>

  <!-- Navigation -->
  <header>
    <a href="#" class="brand">Salma Firdose</a>
    <nav>
      <a href="#portfolio">Portfolio</a>
      <a href="#stats">Comp Card</a>
      <a href="#about">About</a>
      <a href="#contact">Book</a>
    </nav>
  </header>

  <!-- Hero -->
  <div class="hero">
    <div class="hero-text">
      <div class="eyebrow">Fashion · Commercial · Editorial · Bengaluru</div>
      <h1>Salma <em>Firdose</em></h1>
      <p>
        Available for editorial features, commercial campaigns, lookbooks, bridal &amp; ethnic wear shoots, and brand collaborations across India and internationally.
      </p>
      <div class="hero-actions">
        <a href="#portfolio" class="btn btn-primary">View Portfolio</a>
        <a href="#contact" class="btn btn-outline">Booking Inquiries</a>
      </div>
    </div>
    <div class="hero-media">
      <!-- Replace src with your main hero portrait -->
      <img
        src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=1000&q=85"
        alt="Salma Firdose editorial portrait"
      />
    </div>
  </div>

  <!-- Portfolio Gallery -->
  <section id="portfolio">
    <div class="section-header">
      <h2 class="section-title">Selected Work</h2>
      <div class="filters">
        <button class="filter-btn active" data-filter="all">All</button>
        <button class="filter-btn" data-filter="editorial">Editorial</button>
        <button class="filter-btn" data-filter="commercial">Commercial</button>
        <button class="filter-btn" data-filter="ethnic">Ethnic &amp; Bridal</button>
        <button class="filter-btn" data-filter="beauty">Beauty</button>
      </div>
    </div>

    <div class="gallery">
      <!-- Replace each src with your own photos -->
      <div class="gallery-item" data-category="editorial">
        <img src="https://images.unsplash.com/photo-1529139574466-a303027c1d8b?auto=format&fit=crop&w=800&q=80" alt="Editorial Look 1" />
        <div class="gallery-caption">
          <span>Editorial</span>
          <strong>Studio Monograph</strong>
        </div>
      </div>

      <div class="gallery-item" data-category="commercial">
        <img src="https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?auto=format&fit=crop&w=800&q=80" alt="Commercial Look 1" />
        <div class="gallery-caption">
          <span>Commercial</span>
          <strong>Autumn Streetwear Campaign</strong>
        </div>
      </div>

      <div class="gallery-item" data-category="beauty">
        <img src="https://images.unsplash.com/photo-1509967419530-da38b4704bc6?auto=format&fit=crop&w=800&q=80" alt="Beauty Look 1" />
        <div class="gallery-caption">
          <span>Beauty</span>
          <strong>Natural Glow Series</strong>
        </div>
      </div>

      <div class="gallery-item" data-category="ethnic">
        <img src="https://images.unsplash.com/photo-1610030469983-98e550d6193c?auto=format&fit=crop&w=800&q=80" alt="Ethnic Look 1" />
        <div class="gallery-caption">
          <span>Ethnic &amp; Bridal</span>
          <strong>Heritage Silk Collection</strong>
        </div>
      </div>

      <div class="gallery-item" data-category="editorial">
        <img src="https://images.unsplash.com/photo-1485230895905-ec40ba36b9bc?auto=format&fit=crop&w=800&q=80" alt="Editorial Look 2" />
        <div class="gallery-caption">
          <span>Editorial</span>
          <strong>Minimalist Tailoring</strong>
        </div>
      </div>

      <div class="gallery-item" data-category="commercial">
        <img src="https://images.unsplash.com/photo-1496747611176-843222e1e57c?auto=format&fit=crop&w=800&q=80" alt="Commercial Look 2" />
        <div class="gallery-caption">
          <span>Commercial</span>
          <strong>Resort Lookbook</strong>
        </div>
      </div>
    </div>
  </section>

  <!-- Comp Card / Measurements -->
  <section id="stats" class="stats-section">
    <div class="stats-inner">
      <div class="section-header">
        <h2 class="section-title">Measurements &amp; Comp Card</h2>
        <span class="eyebrow" style="margin:0;">Update with your exact figures</span>
      </div>

      <div class="stats-grid">
        <div class="stat-item">
          <div class="stat-label">Height</div>
          <div class="stat-value">5' 6" / 168 cm</div>
        </div>
        <div class="stat-item">
          <div class="stat-label">Bust</div>
          <div class="stat-value">34" / 86 cm</div>
        </div>
        <div class="stat-item">
          <div class="stat-label">Waist</div>
          <div class="stat-value">27" / 68 cm</div>
        </div>
        <div class="stat-item">
          <div class="stat-label">Hips</div>
          <div class="stat-value">36" / 91 cm</div>
        </div>
        <div class="stat-item">
          <div class="stat-label">Dress Size</div>
          <div class="stat-value">S / UK 8–10</div>
        </div>
        <div class="stat-item">
          <div class="stat-label">Shoe Size</div>
          <div class="stat-value">UK 6 / EU 39</div>
        </div>
        <div class="stat-item">
          <div class="stat-label">Hair</div>
          <div class="stat-value">Dark Brown</div>
        </div>
        <div class="stat-item">
          <div class="stat-label">Eyes</div>
          <div class="stat-value">Dark Brown</div>
        </div>
      </div>
    </div>
  </section>

  <!-- About -->
  <section id="about">
    <div class="about-grid">
      <div class="about-photo">
        <img
          src="https://images.unsplash.com/photo-1524504388940-b1c1722653e1?auto=format&fit=crop&w=800&q=80"
          alt="About Salma Firdose"
        />
      </div>
      <div class="about-copy">
        <div class="eyebrow">About</div>
        <h2 class="section-title" style="margin-bottom: 1.5rem;">Poise, Versatility &amp; Presence</h2>
        <p>
          Based in Bengaluru, I bring expressive versatility and a calm, collaborative work ethic to every set—whether shooting high-fashion editorials, commercial e-commerce lookbooks, jewellery &amp; beauty close-ups, or traditional Indian wear campaigns.
        </p>
        <p>
          Open to freelance bookings, agency representation, test shoots with established photographers, and travel assignments.
        </p>

        <div class="highlights">
          <div>
            <h4>Editorial &amp; Print</h4>
            <p>Studio portraits, magazine spreads &amp; concept shoots</p>
          </div>
          <div>
            <h4>Commercial &amp; E-Comm</h4>
            <p>Catalogues, digital ads &amp; brand lookbooks</p>
          </div>
          <div>
            <h4>Ethnic &amp; Bridal</h4>
            <p>Sarees, lehengas, festive &amp; jewellery campaigns</p>
          </div>
          <div>
            <h4>Runway &amp; Events</h4>
            <p>Designer showcases &amp; live brand presentations</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Contact / Bookings -->
  <section id="contact" style="border-top: 1px solid var(--border);">
    <div class="contact-grid">
      <div class="contact-info">
        <div class="eyebrow">Bookings</div>
        <h2 class="section-title" style="margin-bottom: 1rem;">Let’s Work Together</h2>
        <p>
          For rates, availability, comp card PDF requests, or collaboration inquiries, reach out directly or use the booking form.
        </p>
        <ul class="contact-details">
          <li>
            <span>Location</span>
            Bengaluru, Karnataka, India
          </li>
          <li>
            <span>Email</span>
            <a href="mailto:bookings@salmafirdose.com">bookings@salmafirdose.com</a>
          </li>
          <li>
            <span>Instagram</span>
            <a href="https://instagram.com" target="_blank" rel="noopener">@salmafirdose</a>
          </li>
        </ul>
      </div>

      <form id="bookingForm">
        <div class="form-row">
          <input type="text" placeholder="Your Name / Brand" required />
          <input type="email" placeholder="Email Address" required />
        </div>
        <div class="form-row">
          <select required>
            <option value="" disabled selected>Project Type</option>
            <option>Editorial / Magazine</option>
            <option>Commercial / E-Commerce</option>
            <option>Ethnic / Bridal / Jewellery</option>
            <option>Beauty / Skincare</option>
            <option>Runway / Event</option>
            <option>Collaboration / Test Shoot</option>
          </select>
          <input type="text" placeholder="Shoot Date & City" />
        </div>
        <textarea placeholder="Tell me about the concept, deliverables, and usage rights..." required></textarea>
        <button type="submit" class="btn btn-primary" style="justify-self: start;">Send Inquiry</button>
        <p class="form-status" id="formStatus">
          Thank you! Your inquiry has been noted. (Connect a service like Formspree to receive submissions in your email.)
        </p>
      </form>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <span>© 2026 Salma Firdose</span>
    <span>Bengaluru · Available Worldwide</span>
  </footer>

  <!-- Lightbox Modal -->
  <div class="lightbox" id="lightbox">
    <button class="lightbox-close" id="lightboxClose" aria-label="Close">&times;</button>
    <img src="" alt="Expanded portfolio look" id="lightboxImg" />
  </div>

  <script>
    // Portfolio Category Filtering
    const filterButtons = document.querySelectorAll(".filter-btn");
    const galleryItems = document.querySelectorAll(".gallery-item");

    filterButtons.forEach((btn) => {
      btn.addEventListener("click", () => {
        filterButtons.forEach((b) => b.classList.remove("active"));
        btn.classList.add("active");

        const filter = btn.dataset.filter;
        galleryItems.forEach((item) => {
          if (filter === "all" || item.dataset.category === filter) {
            item.classList.remove("hidden");
          } else {
            item.classList.add("hidden");
          }
        });
      });
    });

    // Lightbox Viewer
    const lightbox = document.getElementById("lightbox");
    const lightboxImg = document.getElementById("lightboxImg");
    const lightboxClose = document.getElementById("lightboxClose");

    galleryItems.forEach((item) => {
      item.addEventListener("click", () => {
        const img = item.querySelector("img");
        lightboxImg.src = img.src;
        lightbox.classList.add("open");
      });
    });

    const closeLightbox = () => lightbox.classList.remove("open");
    lightboxClose.addEventListener("click", closeLightbox);
    lightbox.addEventListener("click", (e) => {
      if (e.target === lightbox) closeLightbox();
    });

    // Booking Form Handler
    const form = document.getElementById("bookingForm");
    const status = document.getElementById("formStatus");
    form.addEventListener("submit", (e) => {
      e.preventDefault();
      status.style.display = "block";
      form.reset();
    });
  </script>
</body>
</html>
