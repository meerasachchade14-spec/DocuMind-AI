
<script>
  import Topbar from '#lib/components/Topbar.svelte';
  import DocumentPreview from '#lib/components/DocumentPreview.svelte';
</script>

<svelte:head>
  <title>DocuMind AI — Read Between the Lines</title>
  <meta
    name="description"
    content="An intelligent document workspace. Upload, understand, explore and discover more from your documents."
  />
</svelte:head>

<Topbar />

<main>
  <section class="hero container" id="philosophy">

    <div class="hero-copy">

      <div class="hero-index">
        <span class="index-line"></span>
        <span>YOUR PERSONAL KNOWLEDGE STUDIO</span>
        <span class="index-number">01 / 04</span>
      </div>

      <h1>
        Documents<br />
        hold more.<br />
        <span>Discover it.</span>
      </h1>

      <p class="hero-description">
        Not just another document reader. A thoughtful space
        where your files become knowledge, your questions
        find answers, and complex information becomes clear.
      </p>

      <div class="hero-actions">
        <a href="/register" class="primary-button">
          Explore your workspace <span>↗</span>
        </a>

        <a href="#how-it-works" class="secondary-button">
          Discover how it works <span>↓</span>
        </a>
      </div>

      <div class="hero-note">
        <span class="note-symbol">✳</span>
        <span>READ LESS. UNDERSTAND MORE.</span>
      </div>

    </div>

    <div class="hero-visual">
      <DocumentPreview />
    </div>

  </section>

  <section class="manifesto container" id="how-it-works">

    <div class="manifesto-label">
      <span>01 — THE IDEA</span>
      <span class="manifesto-line"></span>
    </div>

    <div class="manifesto-content">
      <p>
        A better way to interact with information.
        <span>
          Upload your documents, ask meaningful questions,
          and let intelligence do the heavy reading.
        </span>
      </p>
    </div>

  </section>

  <section class="capabilities" id="features">

    <div class="container">

      <div class="section-heading">
        <div>
          <span class="eyebrow">02 — WHAT YOU CAN DO</span>
          <h2>Knowledge, <em>without the clutter.</em></h2>
        </div>

        <p>
          Everything you need to move from pages of information
          to moments of understanding.
        </p>
      </div>

      <div class="feature-grid">

        <article class="feature-card">
          <span class="feature-number">01 / INGEST</span>
          <div class="feature-icon">↥</div>
          <h3>Bring your documents.</h3>
          <p>
            Upload PDFs and Word documents. Keep your
            research and important information in one place.
          </p>
          <span class="feature-arrow">↗</span>
        </article>

        <article class="feature-card">
          <span class="feature-number">02 / UNDERSTAND</span>
          <div class="feature-icon">✳</div>
          <h3>Ask beyond the pages.</h3>
          <p>
            Ask questions in natural language and receive
            answers grounded in your document content.
          </p>
          <span class="feature-arrow">↗</span>
        </article>

        <article class="feature-card">
          <span class="feature-number">03 / DISCOVER</span>
          <div class="feature-icon">⌕</div>
          <h3>Find the important parts.</h3>
          <p>
            Explore meaningful insights, discover connections
            and generate concise document summaries.
          </p>
          <span class="feature-arrow">↗</span>
        </article>

      </div>
    </div>

  </section>

  <footer class="footer container">
    <a href="/" class="footer-brand">documind<span>®</span></a>
    <p>Give every document a second thought.</p>
    <span>© 2026 DOCUMIND AI</span>
  </footer>

</main>

<style>
  .hero {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 70px;
    align-items: center;
    padding-top: 76px;
    padding-bottom: 85px;
  }

  .hero-copy {
    padding: 15px 0 10px;
  }

  .hero-index {
    display: flex;
    align-items: center;
    gap: 11px;
    color: #777d73;
    font-size: 9px;
    font-weight: 700;
    letter-spacing: 1.5px;
  }

  .index-line {
    width: 25px;
    height: 1px;
    background: var(--orange);
  }

  .index-number {
    margin-left: auto;
    color: #a5a69b;
    font-size: 9px;
  }

  h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(56px, 6.3vw, 83px);
    font-weight: 500;
    line-height: 1.05;
    letter-spacing: -4px;
    margin: 36px 0 25px;
    color: var(--ink);
  }

  h1 span {
    color: var(--green);
    font-style: italic;
  }

  .hero-description {
    max-width: 425px;
    color: var(--muted);
    font-size: 13px;
    line-height: 2;
  }

  .hero-actions {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 25px;
    margin-top: 35px;
  }

  .primary-button {
    display: inline-flex;
    align-items: center;
    gap: 20px;
    padding: 17px 20px;
    background: var(--green);
    color: white;
    font-size: 11px;
    font-weight: 600;
    transition: background .2s, transform .2s;
  }

  .primary-button:hover {
    background: var(--green-dark);
    transform: translateY(-2px);
  }

  .secondary-button {
    color: #646d63;
    font-size: 11px;
    transition: color .2s;
  }

  .secondary-button:hover {
    color: var(--orange);
  }

  .secondary-button span {
    padding-left: 7px;
  }

  .hero-note {
    display: flex;
    align-items: center;
    gap: 9px;
    margin-top: 57px;
    color: #92958a;
    font-size: 8px;
    font-weight: 700;
    letter-spacing: 1.5px;
  }

  .note-symbol {
    color: var(--orange);
    font-size: 17px;
  }

  .hero-visual {
    min-width: 0;
  }

  .manifesto {
    display: grid;
    grid-template-columns: 190px 1fr;
    gap: 55px;
    padding-top: 65px;
    padding-bottom: 75px;
    border-top: 1px solid var(--line);
  }

  .manifesto-label {
    display: flex;
    flex-direction: column;
    gap: 17px;
    color: var(--orange);
    font-size: 9px;
    font-weight: 700;
    letter-spacing: 1.5px;
  }

  .manifesto-line {
    height: 1px;
    width: 55px;
    background: #d6a38b;
  }

  .manifesto-content p {
    max-width: 780px;
    margin: 0;
    font-family: 'Playfair Display', serif;
    font-size: clamp(27px, 3.2vw, 39px);
    line-height: 1.45;
    color: var(--green);
  }

  .manifesto-content p span {
    color: #999d91;
  }

  .capabilities {
    padding: 85px 0 100px;
    background: #ebeae1;
  }

  .section-heading {
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    gap: 30px;
    margin-bottom: 45px;
  }

  .section-heading h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(31px, 4vw, 47px);
    font-weight: 500;
    letter-spacing: -1.5px;
    margin: 16px 0 0;
  }

  .section-heading h2 em {
    color: var(--green);
    font-weight: 500;
  }

  .section-heading > p {
    max-width: 300px;
    font-size: 11px;
    color: var(--muted);
    line-height: 1.9;
    margin: 0 0 5px;
  }

  .feature-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 15px;
  }

  .feature-card {
    position: relative;
    min-height: 265px;
    padding: 25px;
    background: #f8f7f1;
    border: 1px solid #e3e2d8;
    transition: transform .25s, box-shadow .25s;
  }

  .feature-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 15px 30px #243d2b0d;
  }

  .feature-number {
    color: #999c91;
    font-size: 8px;
    letter-spacing: 1.3px;
    font-weight: 700;
  }

  .feature-icon {
    display: grid;
    place-items: center;
    width: 42px;
    height: 42px;
    background: #e8eee3;
    color: var(--green);
    font-size: 21px;
    margin-top: 32px;
  }

  .feature-card h3 {
    font-family: 'Playfair Display', serif;
    font-size: 21px;
    font-weight: 500;
    margin: 20px 0 10px;
  }

  .feature-card p {
    max-width: 260px;
    font-size: 10px;
    color: #777d73;
    line-height: 1.9;
  }

  .feature-arrow {
    position: absolute;
    right: 24px;
    top: 23px;
    color: var(--orange);
    font-size: 15px;
  }

  .footer {
    min-height: 100px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
  }

  .footer-brand {
    font-weight: 700;
    font-size: 16px;
    letter-spacing: -1px;
  }

  .footer-brand span {
    color: var(--orange);
    font-size: 8px;
    vertical-align: top;
  }

  .footer p, .footer > span {
    color: #898d83;
    font-size: 9px;
  }

  @media (max-width: 900px) {
    .hero {
      gap: 35px;
    }

    h1 {
      font-size: 60px;
    }
  }

  @media (max-width: 700px) {
    .hero {
      grid-template-columns: 1fr;
      padding-top: 55px;
      gap: 35px;
    }

    h1 {
      font-size: clamp(55px, 13vw, 75px);
      letter-spacing: -3px;
    }

    .hero-note {
      margin-top: 35px;
    }

    .manifesto {
      grid-template-columns: 1fr;
      gap: 25px;
      padding-top: 45px;
      padding-bottom: 50px;
    }

    .section-heading {
      align-items: flex-start;
      flex-direction: column;
    }

    .feature-grid {
      grid-template-columns: 1fr;
    }

    .feature-card {
      min-height: 240px;
    }

    .capabilities {
      padding: 60px 0;
    }

    .footer {
      flex-wrap: wrap;
      padding-top: 25px;
      padding-bottom: 25px;
    }
  }
</style>
