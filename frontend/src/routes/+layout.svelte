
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

{#if showSplash}
  <div class="fold-splash">
    <div class="fold-stage">
      <div class="fold-paper">
        <div class="fold-panel panel-back"></div>
        <div class="fold-panel panel-left"></div>
        <div class="fold-panel panel-right"></div>

        <div class="fold-panel panel-front">
          <div class="fold-letter">D.</div>
        </div>

        <div class="fold-brand">
          <span class="fold-brand-name">DocuMind AI</span>
          <span class="fold-brand-sub">A new way to read</span>
        </div>
      </div>
    </div>
  </div>
{/if}

{@render children()}
