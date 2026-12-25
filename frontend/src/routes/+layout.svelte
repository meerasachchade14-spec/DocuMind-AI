
<script>
  import { onMount } from 'svelte';
  import '../app.css';

  let showSplash = $state(true);
  let { children } = $props();

  onMount(() => {
    const timer = setTimeout(() => {
      showSplash = false;
    }, 4000);

    return () => clearTimeout(timer);
  });
</script>

<svelte:head>
  <meta name="theme-color" content="#171717" />
</svelte:head>

{#if showSplash}
  <div class="splash" aria-label="DocuMind introduction">
    <div class="splash-top">
      <span>Independent intelligence</span>
      <span>Est. 2026 / Digital studio</span>
    </div>

    <div class="splash-center">
      <div class="kinetic-line">
        <span class="index">01</span>
        <span>THINK.</span>
      </div>

      <div class="kinetic-line">
        <span class="index">02</span>
        <span>READ<span class="accent">.</span></span>
      </div>

      <div class="kinetic-line">
        <span class="index">03</span>
        <span class="accent">DISCOVER.</span>
      </div>
    </div>

    <div class="splash-bottom">
      <span>DOCUMIND AI</span>
      <span>A new perspective on knowledge ↗</span>
    </div>

    <div class="splash-progress"></div>
  </div>
{/if}

{@render children()}
