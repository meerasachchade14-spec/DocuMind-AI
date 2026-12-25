
<script>
  import Topbar from '#lib/components/Topbar.svelte';
  import DocumentPreview from '#lib/components/DocumentPreview.svelte';
</script>

<svelte:head>
  <title>DocuMind AI — Think. Read. Discover.</title>
  <meta
    name="description"
    content="A new way to explore, understand and interact with your documents using AI."
  />
</svelte:head>

<Topbar />

<main>
  <section class="container hero" id="discover">
    <div class="hero-copy">
      <div class="hero-meta">
        <span class="meta-dot"></span>
        <span>Document intelligence / Reimagined</span>
      </div>

      <h1>
        Think.<br />
        <span class="second-line">Read.</span>
        <em>Discover.</em>
      </h1>

      <p class="hero-description">
        Your documents contain more than information.
        Unlock their meaning, uncover hidden connections
        and explore knowledge through a more intelligent experience.
      </p>

      <div class="hero-actions">
        <a href="/register" class="primary-btn">
          Enter the workspace <span>↗</span>
        </a>

        <a href="#approach" class="secondary-link">
          Explore the idea ↓
        </a>
      </div>

      <div class="hero-footnote">
        A DIFFERENT WAY TO INTERACT WITH WHAT YOU KNOW.
      </div>
    </div>

    <DocumentPreview />
  </section>

  <section class="intro-section" id="approach">
    <div class="container">
      <div class="section-kicker">
        <span>01 — THE IDEA</span>
        <span>BEYOND THE DOCUMENT</span>
      </div>

      <h2 class="intro-title">
        Don't just store<br />
        information.<br />
        <span>Make something of it.</span>
      </h2>

      <div class="intro-bottom">
        <p>
          DocuMind AI transforms the way you work with information.
          Bring documents into one intelligent space, ask questions
          and discover insights without getting lost in pages.
        </p>
      </div>
    </div>
  </section>

  <section class="features-section" id="features">
    <div class="container">
      <div class="eyebrow blue">02 — CAPABILITIES</div>

      <div class="features-heading">
        <h2>
          Less searching.<br />
          More understanding.
        </h2>

        <p>
          Three ways to turn your documents into
          a more useful source of knowledge.
        </p>
      </div>

      <div class="feature-grid">
        <article class="feature-card">
          <div class="number">01 / ANALYSE</div>
          <h3>See the bigger picture.</h3>
          <p>
            Explore document content through summaries
            and structured key information.
          </p>
        </article>

        <article class="feature-card">
          <div class="number">02 / INTERACT</div>
          <h3>Ask. Explore. Understand.</h3>
          <p>
            Ask questions about your documents
            and find relevant answers.
          </p>
        </article>

        <article class="feature-card">
          <div class="number">03 / CONNECT</div>
          <h3>Keep knowledge connected.</h3>
          <p>
            Revisit your documents and build
            a more organised knowledge workspace.
          </p>
        </article>
      </div>
    </div>
  </section>
</main>

<footer class="footer">
  <div class="container footer-inner">
    <div class="footer-brand">
      DOCUMIND<span class="blue">.</span>
    </div>

    <span>Designed for curious minds.</span>
    <span>© 2026 DocuMind AI</span>
  </div>
</footer>
