
<script>
  import { onMount } from 'svelte';
  import '../app.css';

  let showSplash = $state(true);
  let { children } = $props();

  onMount(() => {
    const timer = setTimeout(() => {
      showSplash = false;
    }, 4500);

    return () => clearTimeout(timer);
  });
</script>

<svelte:head>
  <meta name="theme-color" content="#f2f0e9" />
</svelte:head>

{#if showSplash}
  <div class="fold-splash" aria-label="DocuMind introduction">
    <div class="fold-top">
      <span>DOCUMIND / DIGITAL KNOWLEDGE</span>
      <span>AN EXPERIMENT IN UNDERSTANDING</span>
    </div>

    <div class="fold-stage">
      <div class="fold-paper">
        <div class="fold-panel panel-back"></div>
        <div class="fold-panel panel-left"></div>
        <div class="fold-panel panel-right"></div>

        <div class="fold-panel panel-front">
          <span class="fold-letter">D</span>
        </div>
      </div>
    </div>

    <div class="fold-brand">
      <div class="fold-brand-name">documind<span>®</span></div>
      <div class="fold-brand-sub">
        A new perspective on knowledge
      </div>
    </div>

    <div class="fold-bottom">
      <span>READ / EXPLORE / DISCOVER</span>
      <span>01 — 04</span>
    </div>
  </div>
{/if}

{@render children()}
