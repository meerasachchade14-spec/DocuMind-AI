
<script>
  import Topbar from '#lib/components/Topbar.svelte';
  import DocumentPreview from '#lib/components/DocumentPreview.svelte';
</script>

<svelte:head>
  <title>DocuMind AI — Think. Read. Discover.</title>
  <meta
    name="description"
    content="Explore, understand and interact with your documents through DocuMind AI."
  />
</svelte:head>

<Topbar />

<main>
  <!-- HERO -->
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

  <!-- EXPERIENCE GALLERY -->
  <section class="gallery-section" id="experience">
    <div class="container">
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
            alt="Open landscape"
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
    </div>
  </section>

  <!-- PHILOSOPHY -->
  <section class="philosophy-section" id="approach">
    <div class="container">
      <div class="section-kicker">
        <span>THE IDEA</span>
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

  <!-- HOW IT WORKS -->
  <section class="section workflow-section" id="how-it-works">
    <div class="container">

      <div class="workflow-topline">
        <span>HOW IT WORKS</span>
        <span>FROM FILE TO UNDERSTANDING</span>
      </div>

      <div class="workflow-intro">
        <div>
          <div class="eyebrow blue">A SIMPLE PROCESS</div>
          <h2 class="section-heading">
            Four simple steps.<br />
            <em>A clearer picture.</em>
          </h2>
        </div>

        <p class="workflow-description">
          From the first upload to the final insight,
          discover a more thoughtful way to work with information.
          No complicated process. Just a clearer path to knowledge.
        </p>
      </div>

      <div class="workflow-visual">

        <div class="workflow-rail">
          <span>YOUR DOCUMENT JOURNEY</span>
          <span>01 — 04</span>
        </div>

        <div class="workflow-steps">

          <article class="workflow-step">
            <div class="workflow-number">01</div>

            <div class="workflow-icon upload-icon">
              <span>＋</span>
            </div>

            <div class="workflow-step-content">
              <span class="workflow-step-caption">THE BEGINNING</span>
              <h3>Bring it in.</h3>
              <p>
                Upload your PDF or DOCX documents
                and bring your information into one workspace.
              </p>
            </div>

            <div class="workflow-step-foot">
              <span>UPLOAD</span>
              <span>↗</span>
            </div>
          </article>

          <article class="workflow-step">
            <div class="workflow-number">02</div>

            <div class="workflow-icon process-icon">
              <span>⌘</span>
            </div>

            <div class="workflow-step-content">
              <span class="workflow-step-caption">BEHIND THE SCENES</span>
              <h3>Let AI explore.</h3>
              <p>
                Document content is extracted, processed
                and prepared for intelligent retrieval.
              </p>
            </div>

            <div class="workflow-step-foot">
              <span>PROCESS</span>
              <span>↗</span>
            </div>
          </article>

          <article class="workflow-step">
            <div class="workflow-number">03</div>

            <div class="workflow-icon interact-icon">
              <span>✳</span>
            </div>

            <div class="workflow-step-content">
              <span class="workflow-step-caption">YOUR CURIOSITY</span>
              <h3>Ask naturally.</h3>
              <p>
                Start a conversation with your document.
                Ask questions and explore its information.
              </p>
            </div>

            <div class="workflow-step-foot">
              <span>INTERACT</span>
              <span>↗</span>
            </div>
          </article>

          <article class="workflow-step">
            <div class="workflow-number">04</div>

            <div class="workflow-icon discover-icon">
              <span>↗</span>
            </div>

            <div class="workflow-step-content">
              <span class="workflow-step-caption">THE OUTCOME</span>
              <h3>Find meaning.</h3>
              <p>
                Get relevant answers, uncover useful insights
                and make complex information easier to understand.
              </p>
            </div>

            <div class="workflow-step-foot">
              <span>DISCOVER</span>
              <span>↗</span>
            </div>
          </article>

        </div>
      </div>

      <div class="workflow-endnote">
        <span class="workflow-endnote-mark">✳</span>
        <p>
          From scattered information to a more connected understanding.
        </p>
        <span class="workflow-endnote-label">THINK / READ / DISCOVER</span>
      </div>

    </div>
  </section>

  <!-- CAPABILITIES -->
  <section class="capabilities-section" id="capabilities">
    <div class="container">
      <div class="eyebrow blue">WHAT YOU CAN DO</div>

      <div class="capabilities-heading">
        <h2>More than<br />reading.</h2>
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
          <p>Find answers based on information available in your documents.</p>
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

  <!-- DOCUMENT TRANSFORMATION -->
  <section class="section transformation-section" id="transformation">
    <div class="container">
      <div class="section-kicker">
        <span>FROM COMPLEXITY TO CLARITY</span>
        <span>THE DOCUMENT TRANSFORMATION</span>
      </div>

      <div class="transformation-heading">
        <h2 class="section-heading">
          Less noise.<br />
          More meaning.
        </h2>

        <p>
          See how dense document content can become more approachable
          through structured insights.
        </p>
      </div>

      <div class="transformation-board">
        <article class="transform-panel">
          <div class="transform-label">
            <span>BEFORE</span>
            <span>RAW DOCUMENT</span>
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

        <div class="transform-arrow" aria-label="Transforms into">→</div>

        <article class="transform-panel after">
          <div class="transform-label">
            <span>AFTER</span>
            <span>STRUCTURED INSIGHTS</span>
          </div>

          <h3 class="transform-document-title">The essential ideas.</h3>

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
        Illustrative before-and-after concept, not a live processing demonstration.
      </p>
    </div>
  </section>

  <!-- WHO IT IS FOR -->
  <section class="section audience-section" id="audience">
    <div class="container">
      <div class="section-kicker">
        <span>MADE FOR CURIOUS MINDS</span>
        <span>KNOWLEDGE HAS NO BOUNDARIES</span>
      </div>

      <div class="audience-heading">
        <h2 class="section-heading">For every<br />kind of thinker.</h2>
        <p class="section-description">
          Whether you are learning something new, researching an idea
          or working with complex information, DocuMind brings clarity
          closer to you.
        </p>
      </div>

      <div class="audience-grid">
        <article class="audience-card">
          <div class="audience-symbol">✳</div>
          <div>
            <h3>Students</h3>
            <p>Explore study materials, notes and academic documents with a clearer perspective.</p>
          </div>
          <span class="audience-index">LEARN / EXPLORE</span>
        </article>

        <article class="audience-card">
          <div class="audience-symbol">⌕</div>
          <div>
            <h3>Researchers</h3>
            <p>Navigate research papers, reports and information with focused document exploration.</p>
          </div>
          <span class="audience-index">RESEARCH / ANALYSE</span>
        </article>

        <article class="audience-card">
          <div class="audience-symbol">↗</div>
          <div>
            <h3>Professionals</h3>
            <p>Work through reports, business documents and information more efficiently.</p>
          </div>
          <span class="audience-index">WORK / UNDERSTAND</span>
        </article>

        <article class="audience-card">
          <div class="audience-symbol">◎</div>
          <div>
            <h3>Readers</h3>
            <p>Discover new ideas and make complex reading experiences easier to navigate.</p>
          </div>
          <span class="audience-index">READ / DISCOVER</span>
        </article>
      </div>
    </div>
  </section>

  <!-- FAQ -->
  <section class="section faq-section" id="faq">
    <div class="container">
      <div class="faq-layout">
        <div class="faq-intro">
          <div class="eyebrow blue">GOOD TO KNOW</div>
          <h2>A few things<br />you might ask.</h2>
          <p>Some useful details about DocuMind AI and working with your documents.</p>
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
              Yes. The document conversation workflow lets users ask questions
              and retrieve relevant information from their uploaded document content.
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

<!-- CONTACT / FOOTER -->
<footer class="contact-section" id="contact">
  <div class="container">
    <div class="eyebrow">LET'S CONNECT</div>

    <h2 class="contact-heading">
      Have an idea?<br />
      <em>Let's connect.</em>
    </h2>

    <p class="contact-description">
      For questions, collaboration or simply connecting,
      feel free to reach out.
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
          DocuMind AI Repository ↗
        </a>
      </div>
    </div>

    <div class="footer-bottom">
      <a href="/" class="footer-brand">DOCUMIND<span>.</span></a>
      <span>Designed for curious minds.</span>
      <span>© 2026 DOCUMIND AI</span>
      <a href="#discover">Back to top ↑</a>
    </div>
  </div>
</footer>
