
<script>
  import Topbar from '#lib/components/Topbar.svelte';
  import DocumentPreview from '#lib/components/DocumentPreview.svelte';
</script>

<svelte:head>
  <title>DocuMind AI — Find meaning in every document</title>
  <meta
    name="description"
    content="An intelligent workspace to understand, explore and interact with your documents."
  />
</svelte:head>

<Topbar />

<main>
  <section class="container hero" id="discover">
    <div class="hero-copy">
      <div class="eyebrow">A more thoughtful way to work with information</div>

      <h1>
        Read less.<br />
        Understand<br />
        <em>more.</em>
      </h1>

      <p class="hero-description">
        Your documents hold more than words. Discover insights,
        ask meaningful questions and find clarity with DocuMind AI.
      </p>

      <div class="hero-actions">
        <a href="/register" class="primary-btn">Explore DocuMind ↗</a>
        <a href="#features" class="text-btn">Discover more ↓</a>
      </div>

      <div class="hero-note">
        YOUR KNOWLEDGE, REIMAGINED — ONE DOCUMENT AT A TIME.
      </div>
    </div>

    <DocumentPreview />
  </section>

  <section class="section" id="about">
    <div class="container">
      <div class="eyebrow">Beyond the pages</div>

      <h2 class="section-heading">
        Information is everywhere.<br />
        <span style="color: #b9785c">Understanding is everything.</span>
      </h2>

      <p class="section-description">
        DocuMind AI brings your documents into one intelligent space.
        Explore content, uncover key information and interact with
        your knowledge in a more natural way.
      </p>
    </div>
  </section>

  <section class="section" id="features">
    <div class="container">
      <div class="eyebrow">A new way to explore</div>
      <h2 class="section-heading">Made for curious minds.</h2>

      <div class="feature-grid">
        <article class="feature">
          <div class="feature-number">01 / UNDERSTAND</div>
          <h3>Read between the lines.</h3>
          <p>Turn lengthy documents into clear summaries and useful insights.</p>
        </article>

        <article class="feature">
          <div class="feature-number">02 / DISCOVER</div>
          <h3>Ask better questions.</h3>
          <p>Explore document content through an intelligent conversational experience.</p>
        </article>

        <article class="feature">
          <div class="feature-number">03 / REMEMBER</div>
          <h3>Keep knowledge close.</h3>
          <p>Build a more organised way to revisit and explore your documents.</p>
        </article>
      </div>
    </div>
  </section>
</main>

<footer class="footer">
  <div class="container">
    <span class="brand">documind<span>.</span></span>
    <p>Thoughtful technology. Meaningful understanding.</p>
    <p>© 2026 DocuMind AI</p>
  </div>
</footer>
