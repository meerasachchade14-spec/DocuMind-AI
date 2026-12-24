
<script>
  let {
    label,
    type = 'text',
    placeholder = '',
    name,
    required = true,
    autocomplete = 'off'
  } = $props();

  let visible = $state(false);
</script>

<label class="field">
  <span class="field-label">{label}</span>

  <div class="input-wrap">
    <input
      {name}
      type={type === 'password' && visible ? 'text' : type}
      {placeholder}
      {required}
      {autocomplete}
    />

    {#if type === 'password'}
      <button
        type="button"
        class="toggle"
        onclick={() => visible = !visible}
      >
        {visible ? 'HIDE' : 'SHOW'}
      </button>
    {/if}
  </div>
</label>

<style>
  .field {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-bottom: 21px;
  }

  .field-label {
    font-size: 10px;
    font-weight: 700;
    color: #414c42;
  }

  .input-wrap {
    display: flex;
    align-items: center;
    border: 1px solid #e5e3d9;
    background: #fbfaf6;
    transition: border-color .2s;
  }

  .input-wrap:focus-within {
    border-color: var(--green);
  }

  input {
    width: 100%;
    min-width: 0;
    padding: 15px;
    border: none;
    outline: none;
    background: transparent;
    font-size: 11px;
    color: var(--ink);
  }

  input::placeholder {
    color: #a5a69b;
  }

  .toggle {
    border: 0;
    background: transparent;
    color: var(--green);
    font-size: 8px;
    font-weight: 700;
    padding: 12px;
  }
</style>
