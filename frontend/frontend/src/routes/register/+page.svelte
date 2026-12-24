
<script>
  import AuthShell from '$lib/components/AuthShell.svelte';
  import AuthInput from '$lib/components/AuthInput.svelte';

  let accepted = $state(false);

  function handleSubmit(event) {
    event.preventDefault();

    const data = new FormData(event.currentTarget);
    const password = data.get('password');
    const confirm = data.get('confirmPassword');

    if (password !== confirm) {
      alert('Passwords do not match.');
      return;
    }

    if (!accepted) {
      alert('Please accept the terms to continue.');
      return;
    }

    alert('Registration will be connected to FastAPI next.');
  }
</script>

<svelte:head>
  <title>Create Account — DocuMind AI</title>
</svelte:head>

<AuthShell
  eyebrow="A NEW WAY TO THINK"
  title="Start with clarity."
  description="Create your account and give your documents a smarter workspace."
>
  {#snippet children()}
    <form onsubmit={handleSubmit}>
      <AuthInput
        label="FULL NAME"
        name="name"
        placeholder="Your full name"
        autocomplete="name"
      />

      <AuthInput
        label="EMAIL ADDRESS"
        name="email"
        type="email"
        placeholder="you@example.com"
        autocomplete="email"
      />

      <AuthInput
        label="PASSWORD"
        name="password"
        type="password"
        placeholder="Create a password"
        autocomplete="new-password"
      />

      <AuthInput
        label="CONFIRM PASSWORD"
        name="confirmPassword"
        type="password"
        placeholder="Re-enter your password"
        autocomplete="new-password"
      />

      <label class="terms">
        <input type="checkbox" bind:checked={accepted} />
        <span>
          I agree to the terms of service and privacy policy.
        </span>
      </label>

      <button type="submit" class="submit-button">
        Create my account <span>↗</span>
      </button>

      <p class="login">
        Already have an account?
        <a href="/login">Sign in</a>
      </p>
    </form>
  {/snippet}
</AuthShell>

<style>
  .terms {
    display: flex;
    gap: 9px;
    align-items: flex-start;
    color: #777d73;
    font-size: 10px;
    line-height: 1.6;
    margin: 23px 0;
  }

  .terms input {
    accent-color: var(--green);
    margin-top: 2px;
  }

  .submit-button {
    width: 100%;
    padding: 16px;
    border: none;
    background: var(--green);
    color: white;
    font-size: 11px;
    font-weight: 600;
  }

  .submit-button:hover {
    background: var(--green-dark);
  }

  .submit-button span {
    margin-left: 12px;
  }

  .login {
    text-align: center;
    font-size: 10px;
    color: #81867d;
    margin-top: 25px;
  }

  .login a {
    color: var(--green);
    font-weight: 700;
    margin-left: 4px;
  }
</style>
