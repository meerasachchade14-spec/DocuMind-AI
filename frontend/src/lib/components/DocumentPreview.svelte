
<div class="preview-stage">

  <div class="floating-label">
    <span class="live-dot"></span>
    DOCUMENT INTELLIGENCE
  </div>

  <div class="document-sheet">

    <div class="document-top">
      <span>RESEARCH PAPER / 024</span>
      <span>2026 — VOL. 08</span>
    </div>

    <div class="document-content">
      <span class="paper-category">URBAN DEVELOPMENT & TECHNOLOGY</span>

      <h3>
        The Future of<br />
        Intelligent Cities
      </h3>

      <p class="paper-subtitle">
        Exploring the relationship between digital infrastructure,
        sustainable systems and human-centered urban planning.
      </p>

      <div class="paper-line"></div>

      <span class="paper-heading">01 — ABSTRACT</span>

      <p class="paper-text">
        Modern urban environments are evolving through the integration
        of intelligent technologies and sustainable infrastructure.
        These systems create opportunities for more responsive,
        efficient and adaptive cities.
      </p>

      <p class="paper-text">
        <mark>
          Data-driven infrastructure can significantly improve
          resource allocation and urban decision-making.
        </mark>
      </p>

      <div class="paper-footer">
        <span>DOCUMIND READING ENGINE</span>
        <span>PAGE 01 / 18</span>
      </div>
    </div>
  </div>

  <div class="insight-card">
    <div class="insight-header">
      <div class="insight-icon">✳</div>
      <div>
        <span class="insight-label">AI INSIGHT</span>
        <span class="insight-status">Context identified</span>
      </div>
      <span class="insight-dots">•••</span>
    </div>

    <p class="insight-title">
      What matters here?
    </p>

    <p class="insight-description">
      The document suggests that smart infrastructure
      and data-driven decisions are key drivers
      of sustainable urban development.
    </p>

    <div class="insight-bottom">
      <span>✦ SEMANTIC UNDERSTANDING</span>
      <span>01 / 03</span>
    </div>
  </div>

  <div class="page-number">01 <span>—</span> 04</div>

</div>

<style>
  .preview-stage {
    position: relative;
    width: 100%;
    min-height: 520px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: #e9e8dd;
    overflow: hidden;
    border-radius: 5px;
  }

  .preview-stage::before {
    content: '';
    position: absolute;
    width: 390px;
    height: 390px;
    border: 1px solid #d5d6c8;
    border-radius: 50%;
    top: 65px;
    left: 50%;
    transform: translateX(-50%);
  }

  .floating-label {
    position: absolute;
    top: 27px;
    left: 28px;
    font-size: 9px;
    letter-spacing: 1.5px;
    font-weight: 700;
    color: #687568;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .live-dot {
    width: 7px;
    height: 7px;
    background: #70956e;
    border-radius: 50%;
    box-shadow: 0 0 0 4px #70956e22;
  }

  .document-sheet {
    width: 285px;
    min-height: 365px;
    background: #fffefa;
    padding: 19px 22px;
    box-shadow: 0 18px 50px #243d2b20;
    transform: translate(-17px, -8px) rotate(-3deg);
    z-index: 1;
  }

  .document-top {
    display: flex;
    justify-content: space-between;
    font-size: 6px;
    color: #99998e;
    letter-spacing: 1px;
    border-bottom: 1px solid #e9e7df;
    padding-bottom: 10px;
  }

  .document-content {
    padding-top: 20px;
  }

  .paper-category {
    font-size: 7px;
    letter-spacing: 1px;
    color: #bd704d;
    font-weight: 700;
  }

  .document-content h3 {
    font-family: 'Playfair Display', serif;
    font-size: 30px;
    line-height: 1.13;
    letter-spacing: -1px;
    margin: 12px 0;
    color: #263d2e;
    font-weight: 600;
  }

  .paper-subtitle {
    color: #777b70;
    font-size: 8px;
    line-height: 1.7;
  }

  .paper-line {
    height: 1px;
    background: #e9e7df;
    margin: 17px 0;
  }

  .paper-heading {
    color: #bd704d;
    font-size: 7px;
    letter-spacing: 1px;
    font-weight: 700;
  }

  .paper-text {
    color: #686c63;
    font-size: 8px;
    line-height: 1.9;
    margin: 10px 0;
  }

  mark {
    background: #e5edcf;
    color: #344b35;
    padding: 1px 2px;
  }

  .paper-footer {
    display: flex;
    justify-content: space-between;
    border-top: 1px solid #e9e7df;
    padding-top: 10px;
    margin-top: 20px;
    color: #99998e;
    font-size: 6px;
    letter-spacing: .6px;
  }

  .insight-card {
    position: absolute;
    z-index: 2;
    width: 220px;
    right: 18px;
    bottom: 77px;
    background: #284d3b;
    color: white;
    padding: 18px;
    border-radius: 4px;
    box-shadow: 0 15px 35px #1d35272e;
  }

  .insight-header {
    display: flex;
    align-items: center;
    gap: 9px;
  }

  .insight-icon {
    width: 29px;
    height: 29px;
    background: #ffffff19;
    display: grid;
    place-items: center;
    border-radius: 3px;
    color: #e5c29b;
  }

  .insight-header > div:nth-child(2) {
    display: flex;
    flex-direction: column;
    gap: 3px;
  }

  .insight-label {
    font-size: 8px;
    letter-spacing: 1.1px;
    font-weight: 700;
  }

  .insight-status {
    font-size: 8px;
    color: #bdcbbb;
  }

  .insight-dots {
    margin-left: auto;
    color: #b9cbbd;
    font-size: 10px;
  }

  .insight-title {
    font-family: 'Playfair Display', serif;
    font-size: 20px;
    margin: 20px 0 8px;
  }

  .insight-description {
    color: #d2ddd2;
    font-size: 10px;
    line-height: 1.8;
  }

  .insight-bottom {
    display: flex;
    justify-content: space-between;
    border-top: 1px solid #ffffff24;
    padding-top: 12px;
    margin-top: 19px;
    color: #c4d0c2;
    font-size: 6px;
    letter-spacing: .5px;
  }

  .page-number {
    position: absolute;
    bottom: 26px;
    left: 28px;
    font-size: 10px;
    font-weight: 700;
    color: #647266;
    letter-spacing: 1px;
  }

  .page-number span {
    color: #bd704d;
    padding: 0 5px;
  }

  @media (max-width: 500px) {
    .preview-stage {
      min-height: 465px;
    }

    .document-sheet {
      width: 245px;
      min-height: 345px;
      transform: translate(-12px, -8px) rotate(-3deg);
    }

    .insight-card {
      width: 190px;
      right: 8px;
      bottom: 65px;
    }
  }
</style>
