
<script>
  import AuthShell from '$lib/components/AuthShell.svelte';
  import AuthInput from '$lib/components/AuthInput.svelte';

  let submitted = $state(false);

  function handleSubmit(event) {
    event.preventDefault();
    submitted = true;
  }
</script>

<svelte:head>
  <title>Reset Password — DocuMind AI</title>
</svelte:head>

<AuthShell
  eyebrow="ACCOUNT RECOVERY"
  title="Let's find your way back."
  description="Enter your registered email address to begin the password recovery process."
>
  {#snippet children()}
    {#if !submitted}
      <form onsubmit={handleSubmit}>
        <AuthInput
          label="REGISTERED EMAIL ADDRESS"
          name="email"
          type="email"
          placeholder="you@example.com"
          autocomplete="email"
        />

        <button type="submit" class="submit-button">
          Continue <span>↗</span>
        </button>
      </form>
    {:else}
      <div class="success">
        <span class="success-icon">✓</span>
        <h3>Request received.</h3>
        <p>
          Your password recovery flow will be connected
          to the backend in a later development step.
        </p>
        <button onclick={() => submitted = false}>
          Try another email
        </button>
      </div>
    {/if}

    <a href="/login" class="back-link">← Back to sign in</a>
  {/snippet}
</AuthShell>

<style>
  .submit-button {
    width: 100%;
    padding: 16px;
    border: none;
    background: var(--green);
    color: white;
    font-size: 11px;
    font-weight: 600;
    margin-top: 10px;
  }

  .submit-button:hover {
    background: var(--green-dark);
  }

  .submit-button span {
    margin-left: 12px;
  }

  .back-link {
    display: block;
    text-align: center;
    color: var(--green);
    font-size: 10px;
    font-weight: 700;
    margin-top: 26px;
  }

  .success {
    padding: 25px;
    background: #edf1e8;
    text-align: center;
  }

  .success-icon {
    display: grid;
    place-items: center;
    width: 42px;
    height: 42px;
    margin: auto;
    background: var(--green);
    color: white;
    border-radius: 50%;
  }

  .success h3 {
    font-family: 'Playfair Display', serif;
    font-size: 23px;
    font-weight: 500;
  }

  .success p {
    font-size: 11px;
    line-height: 1.8;
    color: var(--muted);
  }

  .success button {
    border: 0;
    background: transparent;
    color: var(--green);
    font-weight: 700;
    font-size: 10px;
    margin-top: 12px;
  }
</style>
