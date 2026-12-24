
<script>
  let { eyebrow, title, description, children } = $props();
</script>

<div class="auth-layout">
  <aside class="visual-panel">
    <a href="/" class="brand">
      <span class="brand-icon">D.</span>
      documind<span class="registered">®</span>
    </a>

    <div class="visual-content">
      <span class="eyebrow">THE ART OF UNDERSTANDING</span>

      <h1>
        Make room<br />
        for <em>clarity.</em>
      </h1>

      <p>
        Your documents have stories to tell.
        Give yourself a better way to discover them.
      </p>

      <div class="quote">
        <span>“</span>
        Information becomes valuable when it becomes understood.
      </div>
    </div>

    <div class="visual-footer">
      <span>DOCUMIND INTELLIGENCE STUDIO</span>
      <span>EST. 2026</span>
    </div>
  </aside>

  <main class="form-panel">
    <a href="/" class="mobile-brand">D. documind</a>

    <div class="form-content">
      <span class="form-eyebrow">{eyebrow}</span>
      <h2>{title}</h2>
      <p class="description">{description}</p>

      {@render children()}
    </div>

    <footer>© 2026 DocuMind AI. Thoughtfully designed.</footer>
  </main>
</div>

<style>
  .auth-layout {
    min-height: 100vh;
    display: grid;
    grid-template-columns: 1fr 1fr;
    background: var(--white);
  }

  .visual-panel {
    background: var(--green-dark);
    color: white;
    padding: 45px 9%;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    min-height: 100vh;
  }

  .brand {
    display: flex;
    align-items: center;
    gap: 11px;
    font-weight: 700;
    font-size: 20px;
  }

  .brand-icon {
    width: 38px;
    height: 38px;
    display: grid;
    place-items: center;
    background: #ffffff18;
    font-family: 'Playfair Display', serif;
    font-size: 23px;
  }

  .registered {
    color: #e3ad87;
    font-size: 9px;
    align-self: flex-start;
  }

  .visual-content {
    max-width: 460px;
  }

  .eyebrow, .form-eyebrow {
    font-size: 9px;
    letter-spacing: 2px;
    color: #c9a17e;
    font-weight: 700;
  }

  .visual-content h1 {
    color: white;
    font-family: 'Playfair Display', serif;
    font-size: clamp(52px, 6vw, 79px);
    font-weight: 500;
    line-height: 1.1;
    letter-spacing: -3px;
    margin: 28px 0;
  }

  .visual-content h1 em {
    color: #c5d1b7;
  }

  .visual-content > p {
    color: #c0cdbf;
    font-size: 13px;
    line-height: 2;
    max-width: 350px;
  }

  .quote {
    border-top: 1px solid #ffffff25;
    margin-top: 65px;
    padding-top: 20px;
    color: #d4dfd1;
    font-family: 'Playfair Display', serif;
    font-size: 16px;
    line-height: 1.7;
  }

  .quote span {
    display: block;
    color: #d6a47f;
    font-size: 35px;
  }

  .visual-footer {
    display: flex;
    justify-content: space-between;
    color: #9cad9b;
    font-size: 8px;
    letter-spacing: 1px;
  }

  .form-panel {
    padding: 55px 11%;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  .form-content {
    width: 100%;
    max-width: 410px;
    margin: auto;
  }

  .form-content h2 {
    font-family: 'Playfair Display', serif;
    font-size: 43px;
    font-weight: 500;
    letter-spacing: -1.5px;
    margin: 18px 0 8px;
    color: var(--ink);
  }

  .description {
    color: var(--muted);
    font-size: 12px;
    line-height: 1.8;
    margin-bottom: 34px;
  }

  .form-panel footer {
    text-align: center;
    font-size: 9px;
    color: #999b91;
    margin-top: 45px;
  }

  .mobile-brand {
    display: none;
  }

  @media(max-width: 800px) {
    .auth-layout {
      grid-template-columns: 1fr;
    }

    .visual-panel {
      display: none;
    }

    .form-panel {
      padding: 30px 24px;
      min-height: 100vh;
    }

    .mobile-brand {
      display: block;
      font-weight: 700;
      margin-bottom: 55px;
      color: var(--green);
    }

    .form-content h2 {
      font-size: 36px;
    }
  }
</style>
