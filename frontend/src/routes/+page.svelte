
<script>
  import Topbar from '#lib/components/Topbar.svelte';
  import DocumentPreview from '#lib/components/DocumentPreview.svelte';
</script>

<svelte:head>
  <title>DocuMind AI — Read Beyond the Pages</title>
  <meta
    name="description"
    content="An intelligent workspace to understand, explore and interact with your documents."
  />
</svelte:head>

<Topbar />

<main>
  <section class="hero">
    <div class="hero-copy">
      <div class="eyebrow">Intelligence, thoughtfully designed</div>

      <h1>
        Read beyond<br />
        the <em>pages.</em>
      </h1>

      <p class="hero-description">
        Documents hold more than words. Discover the ideas,
        connections and answers hidden inside them with an
        intelligent document companion.
      </p>

      <div class="hero-actions">
        <a href="/register" class="primary-button">
          Start exploring <span>↗</span>
        </a>

        <a href="#features" class="text-link">
          Discover more ↓
        </a>
      </div>
    </div>

    <DocumentPreview />

    <span class="hero-index">01 / A NEW READING EXPERIENCE</span>
  </section>

  <section class="intro-strip" id="about">
    <span>More than a document reader</span>
    <strong>Understand. Connect. Discover.</strong>
    <span>Designed for curious minds ↗</span>
  </section>

  <section class="features-section" id="features">
    <div class="section-topline">
      <span>The experience</span>
      <span>02 — What you can do</span>
    </div>

    <h2 class="features-heading">
      Less searching.<br />
      More <em>understanding.</em>
    </h2>

    <div class="feature-list">
      <article class="feature-item">
        <span class="feature-number">01</span>
        <h3>Ask your documents</h3>
        <p>Have a conversation with your files and get answers grounded in their content.</p>
        <span class="feature-arrow">↗</span>
      </article>

      <article class="feature-item">
        <span class="feature-number">02</span>
        <h3>Find the meaning</h3>
        <p>Explore important ideas, key information and meaningful insights without reading every page.</p>
        <span class="feature-arrow">↗</span>
      </article>

      <article class="feature-item">
        <span class="feature-number">03</span>
        <h3>Connect the dots</h3>
        <p>Make connections across your documents and uncover information that matters.</p>
        <span class="feature-arrow">↗</span>
      </article>

      <article class="feature-item">
        <span class="feature-number">04</span>
        <h3>Keep your knowledge</h3>
        <p>Return to your documents and conversations whenever you need them.</p>
        <span class="feature-arrow">↗</span>
      </article>
    </div>
  </section>

  <footer class="site-footer">
    <div class="footer-main">
      <div>
        <div class="eyebrow">Your next discovery starts here</div>
        <h2 class="footer-title">
          Give your documents<br />
          a little more meaning.
        </h2>
        <p class="footer-note">
          An intelligent space for reading, thinking and discovering.
        </p>
      </div>

      <a href="/register" class="primary-button">
        Get started <span>↗</span>
      </a>
    </div>

    <div class="footer-bottom">
      <span>© 2026 DocuMind AI</span>
      <span>Designed for deeper understanding.</span>
      <a href="#top">Back to top ↑</a>
    </div>
  </footer>
</main>
