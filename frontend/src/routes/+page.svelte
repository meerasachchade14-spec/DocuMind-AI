
<script>
  import { onMount } from 'svelte';
  import Topbar from '#lib/components/Topbar.svelte';
  import DocumentPreview from '#lib/components/DocumentPreview.svelte';

  let readingProgress = $state(0);

  onMount(() => {
    const updateProgress = () => {
      const scrollableHeight =
        document.documentElement.scrollHeight - window.innerHeight;

      readingProgress = scrollableHeight > 0
        ? Math.min(100, Math.max(0, (window.scrollY / scrollableHeight) * 100))
        : 0;
    };

    updateProgress();

    window.addEventListener('scroll', updateProgress, { passive: true });
    window.addEventListener('resize', updateProgress);

    return () => {
      window.removeEventListener('scroll', updateProgress);
      window.removeEventListener('resize', updateProgress);
    };
  });
</script>

<svelte:head>
  <title>DocuMind AI — Think. Read. Discover.</title>
  <meta
    name="description"
    content="Explore, understand and interact with your documents through DocuMind AI, an intelligent document workspace."
  />
  <meta name="theme-color" content="#f2f0e9" />
</svelte:head>

<div
  class="reading-progress"
  role="progressbar"
  aria-label="Page reading progress"
  aria-valuemin="0"
  aria-valuemax="100"
  aria-valuenow={Math.round(readingProgress)}
>
  <div
    class="reading-progress-fill"
    style={`--reading-progress: ${readingProgress}%`}
  ></div>
</div>

<Topbar />

<main>
  <!-- 01 / HERO -->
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

        <a href="#experience" class="secondary-link">
          Explore the experience ↓
        </a>
      </div>

      <div class="hero-footnote">
        A DIFFERENT WAY TO INTERACT WITH WHAT YOU KNOW.
      </div>
    </div>

    <DocumentPreview />
  </section>

  <!-- 02 / EXPERIENCE GALLERY -->
  <section class="gallery-section" id="experience">
    <div class="gallery-heading">
      <div>
        <div class="eyebrow blue">A NEW PERSPECTIVE</div>
        <h2>Knowledge, in a new light.</h2>
      </div>
      <p>EXPLORE / UNDERSTAND / CONNECT</p>
    </div>

    <div class="gallery-track">
      <article class="gallery-item">
        <img
          src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=800"
          alt="Open landscape representing exploration"
          loading="lazy"
        />
        <div class="gallery-caption">
          <span>Explore</span>
          <span>01</span>
        </div>
      </article>

      <article class="gallery-item gallery-wide gallery-tall">
        <img
          src="https://images.unsplash.com/photo-1455390582262-044cdead277a?w=900"
          alt="Writing and research"
          loading="lazy"
        />
        <div class="gallery-caption">
          <span>Understand</span>
          <span>02</span>
        </div>
      </article>

      <article class="gallery-item">
        <img
          src="https://images.unsplash.com/photo-1516979187457-637abb4f9353?w=800"
          alt="Books and reading"
          loading="lazy"
        />
        <div class="gallery-caption">
          <span>Discover</span>
          <span>03</span>
        </div>
      </article>

      <article class="gallery-item gallery-wide">
        <img
          src="https://images.unsplash.com/photo-1497366754035-f200968a6e72?w=900"
          alt="Creative workspace"
          loading="lazy"
        />
        <div class="gallery-caption">
          <span>Create connections</span>
          <span>04</span>
        </div>
      </article>

      <article class="gallery-item">
        <img
          src="https://images.unsplash.com/photo-1519682337058-a94d519337bc?w=800"
          alt="Books and knowledge"
          loading="lazy"
        />
        <div class="gallery-caption">
          <span>Keep learning</span>
          <span>05</span>
        </div>
      </article>
    </div>
  </section>

  <!-- 03 / PHILOSOPHY -->
  <section class="philosophy-section reveal-section" id="approach">
    <div class="container">
      <div class="section-kicker">
        <span>01 — THE PHILOSOPHY</span>
        <span>BEYOND THE DOCUMENT</span>
      </div>

      <h2 class="philosophy-title">
        Don't just store<br />
        information.<br />
        <em>Make something of it.</em>
      </h2>

      <div class="philosophy-bottom">
        <p>
          DocuMind AI transforms the way you work with information.
          Bring documents into one intelligent space, explore their
          content and discover insights without getting lost in pages.
        </p>
      </div>
    </div>
  </section>

  <!-- 04 / HOW IT WORKS -->
  <section class="section workflow-section reveal-section" id="how-it-works">
    <div class="container">
      <div class="section-kicker">
        <span>02 — THE PROCESS</span>
        <span>FROM FILE TO UNDERSTANDING</span>
      </div>

      <div class="workflow-intro">
        <h2 class="section-heading">
          Four steps.<br />
          A clearer picture.
        </h2>

        <p>
          A straightforward journey from uploading a document
          to finding the information that matters.
        </p>
      </div>

      <div class="workflow-grid">
        <article class="workflow-step">
          <div class="step-number">01 / UPLOAD</div>
          <div class="step-symbol">＋</div>
          <h3>Bring it in.</h3>
          <p>
            Upload your PDF or DOCX documents into your workspace.
          </p>
        </article>

        <article class="workflow-step">
          <div class="step-number">02 / PROCESS</div>
          <div class="step-symbol">⌘</div>
          <h3>Let AI explore.</h3>
          <p>
            Document content is extracted and prepared for intelligent retrieval.
          </p>
        </article>

        <article class="workflow-step">
          <div class="step-number">03 / INTERACT</div>
          <div class="step-symbol">✳</div>
          <h3>Ask naturally.</h3>
          <p>
            Explore your document by asking questions about its content.
          </p>
        </article>

        <article class="workflow-step">
          <div class="step-number">04 / DISCOVER</div>
          <div class="step-symbol">↗</div>
          <h3>Find meaning.</h3>
          <p>
            Get useful answers and make complex information easier to understand.
          </p>
        </article>
      </div>
    </div>
  </section>

  <!-- 05 / CAPABILITIES -->
  <section class="capabilities-section reveal-section" id="capabilities">
    <div class="container">
      <div class="eyebrow blue">03 — CAPABILITIES</div>

      <div class="capabilities-heading">
        <h2>
          More than<br />
          reading.
        </h2>

        <p>
          Designed to make your documents more accessible,
          understandable and useful.
        </p>
      </div>

      <div class="capability-list">
        <article class="capability-row">
          <span class="capability-index">01</span>
          <h3>Document understanding</h3>
          <p>Extract and interpret meaningful information from your documents.</p>
          <span class="capability-arrow">↗</span>
        </article>

        <article class="capability-row">
          <span class="capability-index">02</span>
          <h3>Intelligent conversations</h3>
          <p>Ask questions and explore document content through natural language.</p>
          <span class="capability-arrow">↗</span>
        </article>

        <article class="capability-row">
          <span class="capability-index">03</span>
          <h3>Contextual answers</h3>
          <p>Find answers based on the information available in your documents.</p>
          <span class="capability-arrow">↗</span>
        </article>

        <article class="capability-row">
          <span class="capability-index">04</span>
          <h3>Structured insights</h3>
          <p>Make lengthy information easier to review and understand.</p>
          <span class="capability-arrow">↗</span>
        </article>

        <article class="capability-row">
          <span class="capability-index">05</span>
          <h3>Knowledge workspace</h3>
          <p>Keep your document-related work organised in one place.</p>
          <span class="capability-arrow">↗</span>
        </article>
      </div>
    </div>
  </section>

  <!-- 06 / DOCUMENT TRANSFORMATION -->
  <section class="section transformation-section reveal-section" id="transformation">
    <div class="container">
      <div class="section-kicker">
        <span>04 — THE TRANSFORMATION</span>
        <span>FROM COMPLEXITY TO CLARITY</span>
      </div>

      <div class="transformation-heading">
        <h2 class="section-heading">
          Less noise.<br />
          More meaning.
        </h2>

        <p>
          A visual look at how dense document content can become
          more approachable through structured insights.
        </p>
      </div>

      <div class="transformation-board">
        <article class="transform-panel">
          <div class="transform-label">
            <span>BEFORE</span>
            <span>01 / RAW DOCUMENT</span>
          </div>

          <h3 class="transform-document-title">
            Research report:<br />A lengthy introduction
          </h3>

          <p class="transform-paragraph">
            This document contains multiple paragraphs of detailed
            information, background, explanations and supporting context.
            Important points may be distributed across several pages...
          </p>

          <div class="transform-line"></div>
          <div class="transform-line"></div>
          <div class="transform-line"></div>
          <div class="transform-line"></div>
          <div class="transform-line"></div>
          <div class="transform-line"></div>
          <div class="transform-line"></div>

          <p class="transform-paragraph">
            Further discussion, observations, references and additional
            details continue throughout the document...
          </p>
        </article>

        <div class="transform-arrow" aria-label="Transforms into">
          →
        </div>

        <article class="transform-panel after">
          <div class="transform-label">
            <span>AFTER</span>
            <span>02 / STRUCTURED INSIGHTS</span>
          </div>

          <h3 class="transform-document-title">
            The essential ideas.
          </h3>

          <div>
            <span class="insight-tag">KEY INFORMATION</span>
            <span class="insight-tag">MAIN TOPICS</span>
            <span class="insight-tag">CONTEXT</span>
          </div>

          <div class="insight-summary">
            <span>STRUCTURED OVERVIEW</span>
            <p>
              Important information, organised into a clearer
              and more approachable format.
            </p>
          </div>

          <div class="sheet-rule"></div>

          <div class="transform-line"></div>
          <div class="transform-line"></div>
          <div class="transform-line"></div>

          <p class="transform-paragraph">
            Focus on the ideas that matter, without losing sight
            of the original document.
          </p>
        </article>
      </div>

      <p class="transformation-note">
        *Illustrative before-and-after concept. The visual is not a live document-processing demonstration.
      </p>
    </div>
  </section>

  <!-- 07 / WHO IT IS FOR -->
  <section class="section audience-section reveal-section" id="audience">
    <div class="container">
      <div class="section-kicker">
        <span>05 — MADE FOR CURIOUS MINDS</span>
        <span>KNOWLEDGE HAS NO BOUNDARIES</span>
      </div>

      <div class="audience-heading">
        <h2 class="section-heading">
          For every<br />kind of thinker.
        </h2>
        <p class="section-description">
          Whether you are learning something new, researching an idea
          or working with complex information, DocuMind brings clarity
          closer to you.
        </p>
      </div>

      <div class="audience-grid">
        <article class="audience-card">
          <div class="audience-symbol">01</div>
          <div>
            <h3>Students</h3>
            <p>
              Explore study materials, notes and academic documents
              with a clearer perspective.
            </p>
          </div>
          <span class="audience-index">LEARN / EXPLORE</span>
        </article>

        <article class="audience-card">
          <div class="audience-symbol">02</div>
          <div>
            <h3>Researchers</h3>
            <p>
              Navigate research papers, reports and information
              with more focused document exploration.
            </p>
          </div>
          <span class="audience-index">RESEARCH / ANALYSE</span>
        </article>

        <article class="audience-card">
          <div class="audience-symbol">03</div>
          <div>
            <h3>Professionals</h3>
            <p>
              Work through reports, business documents and
              information more efficiently.
            </p>
          </div>
          <span class="audience-index">WORK / UNDERSTAND</span>
        </article>

        <article class="audience-card">
          <div class="audience-symbol">04</div>
          <div>
            <h3>Readers</h3>
            <p>
              Discover new ideas and make complex reading
              experiences easier to navigate.
            </p>
          </div>
          <span class="audience-index">READ / DISCOVER</span>
        </article>
      </div>
    </div>
  </section>

  <!-- 08 / TECHNOLOGY -->
  <section class="section technology-section reveal-section" id="technology">
    <div class="container">
      <div class="technology-layout">
        <div class="technology-copy">
          <div class="eyebrow blue">06 — BEHIND THE INTELLIGENCE</div>

          <h2>
            Thoughtful design.<br />
            Intelligent engineering.
          </h2>

          <p>
            DocuMind AI brings together document processing,
            language models, semantic understanding and modern
            web technologies to create an intelligent document experience.
          </p>

          <p>
            From the interface to the retrieval pipeline, every
            layer contributes to making information easier to explore.
          </p>

          <a href="/register" class="primary-btn">
            Explore DocuMind <span>↗</span>
          </a>
        </div>

        <div>
          <div class="tech-stack">
            <article class="tech-item">
              <span>01 / BACKEND</span>
              <h3>Python</h3>
            </article>

            <article class="tech-item">
              <span>02 / API</span>
              <h3>FastAPI</h3>
            </article>

            <article class="tech-item">
              <span>03 / DATABASE</span>
              <h3>MongoDB</h3>
            </article>

            <article class="tech-item">
              <span>04 / AI</span>
              <h3>Gemini API</h3>
            </article>

            <article class="tech-item">
              <span>05 / RETRIEVAL</span>
              <h3>Embeddings</h3>
            </article>

            <article class="tech-item">
              <span>06 / FRONTEND</span>
              <h3>SvelteKit</h3>
            </article>
          </div>

          <p class="technology-footnote">
            Technologies used in the DocuMind AI project.
            The retrieval layer uses embeddings and vector-based search.
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- 09 / FAQ -->
  <section class="section faq-section reveal-section" id="faq">
    <div class="container">
      <div class="faq-layout">
        <div class="faq-intro">
          <div class="eyebrow blue">07 — GOOD TO KNOW</div>

          <h2>
            A few things<br />
            you might ask.
          </h2>

          <p>
            Some useful details about DocuMind AI and
            working with your documents.
          </p>
        </div>

        <div class="faq-list">
          <details>
            <summary>What is DocuMind AI?</summary>
            <div class="faq-answer">
              DocuMind AI is an AI-powered document workspace that helps
              users explore, understand and interact with their documents
              through intelligent document processing and natural-language questions.
            </div>
          </details>

          <details>
            <summary>Which document formats are supported?</summary>
            <div class="faq-answer">
              The current document workflow is designed for PDF and DOCX files.
            </div>
          </details>

          <details>
            <summary>Can I ask questions about my documents?</summary>
            <div class="faq-answer">
              Yes. The document conversation workflow is designed to let
              users ask questions and retrieve relevant information from
              their uploaded document content.
            </div>
          </details>

          <details>
            <summary>How does the AI understand documents?</summary>
            <div class="faq-answer">
              Documents are processed to extract their content. The system
              uses language-model and semantic retrieval techniques to help
              find relevant context for document-related questions.
            </div>
          </details>

          <details>
            <summary>Who can use DocuMind AI?</summary>
            <div class="faq-answer">
              Students, researchers, professionals and anyone who regularly
              works with digital documents can benefit from an organised
              document-understanding workflow.
            </div>
          </details>

          <details>
            <summary>How do I get started?</summary>
            <div class="faq-answer">
              Create an account using the Get Started button, sign in to
              your workspace and follow the document upload workflow.
            </div>
          </details>
        </div>
      </div>
    </div>
  </section>
</main>

<!-- CONTACT + FOOTER -->
<footer class="contact-section reveal-section" id="contact">
  <div class="container">
    <div class="eyebrow blue">08 — CONTACT / CONNECT</div>

    <h2 class="contact-heading">
      Have an idea?<br />
      <em>Let's connect.</em>
    </h2>

    <p class="contact-description">
      DocuMind AI is a project built around making document
      intelligence more approachable. For questions, collaboration
      or simply connecting, find me here.
    </p>

    <div class="contact-grid">
      <div class="contact-item">
        <span>EMAIL</span>
        <a href="mailto:meerasachchade14@gmail.com">
          meerasachchade14@gmail.com ↗
        </a>
      </div>

      <div class="contact-item">
        <span>GITHUB</span>
        <a
          href="https://github.com/meerasachchade14-spec"
          target="_blank"
          rel="noopener noreferrer"
        >
          GitHub Profile ↗
        </a>
      </div>

      <div class="contact-item">
        <span>LINKEDIN</span>
        <a
          href="https://www.linkedin.com/in/meera-sachchade/"
          target="_blank"
          rel="noopener noreferrer"
        >
          LinkedIn Profile ↗
        </a>
      </div>

      <div class="contact-item">
        <span>PROJECT</span>
        <a
          href="https://github.com/meerasachchade14-spec/DocuMind-AI"
          target="_blank"
          rel="noopener noreferrer"
        >
          DocuMind AI Repo ↗
        </a>
      </div>
    </div>

    <div class="footer-bottom">
      <a href="/" class="footer-brand">
        DOCUMIND<span>.</span>
      </a>

      <span>Designed for curious minds.</span>

      <span>© 2026 DOCUMIND AI</span>

      <a href="#discover">Back to top ↑</a>
    </div>
  </div>
</footer>
