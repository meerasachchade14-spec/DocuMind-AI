
<script>
  let menuOpen = $state(false);
</script>

<header class="topbar">
  <div class="nav-inner container">

    <a href="/" class="brand">
      <span class="brand-mark">D.</span>
      <span class="brand-name">documind<span>®</span></span>
    </a>

    <nav class:open={menuOpen}>
      <a href="#philosophy" onclick={() => menuOpen = false}>Philosophy</a>
      <a href="#how-it-works" onclick={() => menuOpen = false}>How it works</a>
      <a href="#features" onclick={() => menuOpen = false}>Capabilities</a>
    </nav>

    <div class="nav-actions">
      <a href="/login" class="login-link">Sign in</a>
      <a href="/register" class="nav-cta">
        Get started <span>↗</span>
      </a>
    </div>

    <button
      class="menu-toggle"
      aria-label="Toggle navigation"
      aria-expanded={menuOpen}
      onclick={() => menuOpen = !menuOpen}
    >
      {menuOpen ? '✕' : '☰'}
    </button>

  </div>
</header>

<style>
  .topbar {
    height: 84px;
    border-bottom: 1px solid var(--line);
    display: flex;
    align-items: center;
    position: relative;
    z-index: 10;
    background: var(--paper);
  }

  .nav-inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .brand {
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .brand-mark {
    width: 38px;
    height: 38px;
    display: grid;
    place-items: center;
    background: var(--green);
    color: white;
    font-family: 'Playfair Display', serif;
    font-size: 23px;
    border-radius: 4px;
  }

  .brand-name {
    font-size: 19px;
    font-weight: 700;
    letter-spacing: -1px;
  }

  .brand-name span {
    color: var(--orange);
    font-size: 9px;
    vertical-align: top;
  }

  nav {
    display: flex;
    gap: 37px;
    align-items: center;
  }

  nav a, .login-link {
    color: #686e65;
    font-size: 12px;
    transition: color .2s;
  }

  nav a:hover, .login-link:hover {
    color: var(--orange);
  }

  .nav-actions {
    display: flex;
    align-items: center;
    gap: 27px;
  }

  .nav-cta {
    background: var(--green);
    color: white;
    padding: 13px 19px;
    border-radius: 3px;
    font-size: 11px;
    font-weight: 600;
    transition: background .2s;
  }

  .nav-cta:hover {
    background: var(--green-dark);
  }

  .nav-cta span {
    margin-left: 8px;
  }

  .menu-toggle {
    display: none;
    border: 0;
    background: none;
    font-size: 22px;
    color: var(--ink);
  }

  @media (max-width: 760px) {
    .topbar { height: 72px; }

    nav {
      display: none;
      position: absolute;
      top: 71px;
      left: 0;
      right: 0;
      padding: 24px;
      background: var(--paper);
      border-bottom: 1px solid var(--line);
      flex-direction: column;
      align-items: flex-start;
      gap: 23px;
    }

    nav.open { display: flex; }
    .nav-actions { margin-left: auto; margin-right: 18px; }
    .login-link { display: none; }
    .nav-cta { padding: 11px 13px; }
    .menu-toggle { display: block; }
  }
</style>
