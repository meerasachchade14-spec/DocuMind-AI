
<script>
  import AuthShell from '$lib/components/AuthShell.svelte';
  import AuthInput from '$lib/components/AuthInput.svelte';

  let remember = $state(true);

  function handleSubmit(event) {
    event.preventDefault();
    alert('Authentication will be connected to FastAPI next.');
  }
</script>

<svelte:head>
  <title>Sign In — DocuMind AI</title>
</svelte:head>

<AuthShell
  eyebrow="WELCOME BACK"
  title="Your space awaits."
  description="Sign in to continue exploring your documents and discoveries."
>
  {#snippet children()}
    <form onsubmit={handleSubmit}>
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
        placeholder="Enter your password"
        autocomplete="current-password"
      />

      <div class="form-options">
        <label class="remember">
          <input type="checkbox" bind:checked={remember} />
          Remember me
        </label>

        <a href="/forgot-password">Forgot password?</a>
      </div>

      <button type="submit" class="submit-button">
        Sign in to DocuMind <span>↗</span>
      </button>

      <p class="signup">
        New to DocuMind?
        <a href="/register">Create an account</a>
      </p>
    </form>
  {/snippet}
</AuthShell>

<style>
  .form-options {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin: 4px 0 27px;
    gap: 10px;
  }

  .remember {
    display: flex;
    gap: 7px;
    align-items: center;
    color: #777d73;
    font-size: 10px;
  }

  .remember input {
    accent-color: var(--green);
  }

  .form-options a, .signup a {
    color: var(--green);
    font-size: 10px;
    font-weight: 700;
  }

  .submit-button {
    width: 100%;
    padding: 16px;
    border: none;
    background: var(--green);
    color: white;
    font-size: 11px;
    font-weight: 600;
    transition: background .2s;
  }

  .submit-button:hover {
    background: var(--green-dark);
  }

  .submit-button span {
    margin-left: 12px;
  }

  .signup {
    text-align: center;
    color: #81867d;
    font-size: 10px;
    margin-top: 26px;
  }

  .signup a {
    margin-left: 4px;
  }
</style>
