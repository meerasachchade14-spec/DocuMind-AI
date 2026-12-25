
<script>
  import { onMount } from 'svelte';

  let activeSection = $state('discover');

  const links = [
    { label: 'Discover', id: 'discover' },
    { label: 'Experience', id: 'experience' },
    { label: 'How it works', id: 'how-it-works' },
    { label: 'Features', id: 'capabilities' },
    { label: 'FAQ', id: 'faq' },
    { label: 'Contact', id: 'contact' }
  ];

  onMount(() => {
    const sections = links
      .map(({ id }) => document.getElementById(id))
      .filter(Boolean);

    const observer = new IntersectionObserver(
      (entries) => {
        const visible = entries
          .filter((entry) => entry.isIntersecting)
          .sort((a, b) => b.intersectionRatio - a.intersectionRatio);

        if (visible.length) {
          activeSection = visible[0].target.id;
        }
      },
      {
        rootMargin: '-25% 0px -55% 0px',
        threshold: [0, 0.15, 0.3, 0.5]
      }
    );

    sections.forEach((section) => observer.observe(section));

    return () => observer.disconnect();
  });
</script>

<header class="site-header">
  <div class="container topbar">
    <a href="/" class="brand" aria-label="DocuMind home">
      <span class="brand-mark">D</span>
      <span class="brand-name">DOCUMIND<span>.</span></span>
    </a>

    <nav class="nav-links" aria-label="Main navigation">
      {#each links as link}
        <a
          href={`#${link.id}`}
          class:active={activeSection === link.id}
          aria-current={activeSection === link.id ? 'location' : undefined}
        >
          {link.label}
        </a>
      {/each}
    </nav>

    <div class="nav-actions">
      <a href="/login" class="sign-in-link">Sign in</a>
      <a href="/register" class="nav-cta">
        Get started <span>↗</span>
      </a>
    </div>
  </div>
</header>
