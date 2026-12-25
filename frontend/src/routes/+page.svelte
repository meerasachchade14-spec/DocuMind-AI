
<script>
  import Topbar from '#lib/components/Topbar.svelte';
  import DocumentPreview from '#lib/components/DocumentPreview.svelte';
</script>

<svelte:head>
  <title>DocuMind AI — The Art of Understanding</title>
  <meta
    name="description"
    content="A thoughtful AI-powered space to explore, understand and connect your documents."
  />
</svelte:head>

<Topbar />

<main>
  <section class="hero">
    <div class="hero-heading">
      <div class="hero-kicker">
        An intelligent space for curious minds
      </div>

      <h1>
        THE ART OF
        <span class="second-line">
          <em>understanding</em>
        </span>
      </h1>

      <p class="hero-description">
        Every document has a story waiting to be discovered.
        Explore ideas, uncover connections and find meaning
        beyond the pages.
      </p>
    </div>

    <DocumentPreview />
  </section>

  <section class="about-section" id="about">
    <div class="about-label">
      01 — The philosophy
    </div>

    <div class="about-copy">
      <h2>
        Not just reading.
        A more <em>thoughtful</em> way of knowing.
      </h2>

      <p>
        DocuMind AI transforms the way you interact with information.
        Bring your documents into one intelligent space, ask questions
        naturally and explore the ideas hidden within your files.
      </p>
    </div>
  </section>

  <section class="collection-section" id="collection">
    <div class="collection-header">
      <div>
        <div class="collection-label">02 — The collection</div>
        <h2>Made to explore.</h2>
      </div>

      <div class="collection-count">Four ways to think differently</div>
    </div>

    <div class="collection-list">
      <article class="collection-row">
        <span class="collection-number">01</span>
        <h3>Conversations</h3>
        <p>Ask your documents questions and receive contextual answers.</p>
        <span class="collection-arrow">↗</span>
      </article>

      <article class="collection-row">
        <span class="collection-number">02</span>
        <h3>Understanding</h3>
        <p>Find the essential ideas and information within lengthy files.</p>
        <span class="collection-arrow">↗</span>
      </article>

      <article class="collection-row">
        <span class="collection-number">03</span>
        <h3>Connections</h3>
        <p>Discover relationships and context across your documents.</p>
        <span class="collection-arrow">↗</span>
      </article>

      <article class="collection-row">
        <span class="collection-number">04</span>
        <h3>Knowledge</h3>
        <p>Return to your saved documents and conversations whenever you need them.</p>
        <span class="collection-arrow">↗</span>
      </article>
    </div>
  </section>

  <footer class="site-footer">
    <div class="footer-top">
      <div>
        <div class="collection-label">03 — Begin your exploration</div>

        <h2 class="footer-title">
          A world of ideas.<br />
          One thoughtful space.
        </h2>

        <p class="footer-description">
          Your documents deserve to be understood.
        </p>
      </div>

      <a href="/register" class="footer-link">
        Enter DocuMind AI ↗
      </a>
    </div>

    <div class="footer-bottom">
      <span>© 2026 DocuMind AI</span>
      <span>Read · Understand · Discover</span>
      <a href="/">Back to beginning ↑</a>
    </div>
  </footer>
</main>
