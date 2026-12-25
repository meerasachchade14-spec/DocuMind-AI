
<script>
  import { onMount } from 'svelte';
  import '../app.css';

  let showSplash = $state(true);
  let { children } = $props();

  onMount(() => {
    const timer = setTimeout(() => {
      showSplash = false;
    }, 2600);

    return () => clearTimeout(timer);
  });
</script>

{#if showSplash}
  <div class="splash">
    <div class="splash-content">
      <div class="splash-mark">D</div>
      <div class="splash-name">DocuMind<span> AI</span></div>
      <div class="splash-caption">A new perspective on knowledge</div>
      <div class="splash-line"></div>
    </div>
  </div>
{/if}

{@render children()}
