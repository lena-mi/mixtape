<script lang="ts">
  import type { PageData } from './$types'
  import cassette from '$lib/assets/Casette-empty.png'
  import { fly } from 'svelte/transition'
  import { cubicIn, cubicOut } from 'svelte/easing'
  import { onMount } from 'svelte'
  import TapeButton from '$lib/components/TapeButton.svelte'
  import TapePlayer from '$lib/components/TapePlayer.svelte'
  import { tapeFromDb } from '$lib/tape'
  import { saveFlip } from '$lib/flip'
  import { page } from '$app/state'
  let { data }: { data: PageData } = $props()

  const shared = page.url.searchParams.get('shared') === 'true'
  let intro = $state(shared || page.url.searchParams.get('skip_intro') !== 'true')
  let saving = $state(false)
  let saveError = $state('')
  let confirmation = $state('')
  let confirmationTimeout: ReturnType<typeof setTimeout>
  let prefersReducedMotion = $state(false)
  let copyError = $state('')
  const tape = $derived(tapeFromDb(data.tape, data.tracks))

  onMount(() => {
    const motionPreference = window.matchMedia('(prefers-reduced-motion: reduce)')
    const updateMotionPreference = () => {
      prefersReducedMotion = motionPreference.matches
    }

    updateMotionPreference()
    motionPreference.addEventListener('change', updateMotionPreference)
    return () => motionPreference.removeEventListener('change', updateMotionPreference)
  })

  function showPlayer() {
    intro = false
  }

  function showConfirmation(message: string) {
    confirmation = message
    clearTimeout(confirmationTimeout)
    confirmationTimeout = setTimeout(() => {
      confirmation = ''
    }, 2000)
  }

  async function copyLink() {
    copyError = ''
    try {
      await navigator.clipboard.writeText(`${window.location.origin}/tape/${data.tape.id}`)
      showConfirmation('Link copied')
    } catch (e) {
      console.error('[tape] could not copy link', e)
      copyError = 'Couldn’t copy the link. Please copy it from your browser’s address bar.'
    }
  }

  async function save() {
    if (saving) return
    saving = true
    saveError = ''
    try {
      await saveFlip(tape)
    } catch (e) {
      console.error('[tape] could not save', e)
      saveError = 'Couldn’t save the tape. Please try again.'
    } finally {
      saving = false
    }
  }
</script>

{#if intro}
  <div class="intro-screen" out:fly={{ y: -60, duration: 380, easing: cubicIn }}>
    {#if shared}
      <p class="intro-heading">Your tape is ready</p>
      <p class="ready-subtitle">A little something, ready to send.</p>
      <div class="intro-cassette-wrap">
        <img src={cassette} alt="Cassette tape" class="intro-cassette-img" />
        {#if data.tape.cover_url}
          <img
            src={data.tape.cover_url}
            alt="Cover"
            class="intro-cover-img"
            style="object-position: {(data.tape as any).cover_position ?? '50% 50%'}"
            draggable="false"
          />
        {/if}
        <div class="intro-label-card">
          <span class="ready-tape-title">{data.tape.title}</span>
          {#if data.tape.dedication}
            <span class="intro-label-desc">{data.tape.dedication}</span>
          {/if}
        </div>
      </div>
      <div class="ready-actions">
        <a class="ready-action" href="/create?edit={data.tape.id}">&lt;&lt; back to edit</a>
        <button class="ready-action" type="button" onclick={copyLink}>
          <svg
            width="14"
            height="14"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="1.8"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
            class="copy-link-icon"
          >
            <path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"/>
            <path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"/>
          </svg>
          Copy link
        </button>
        <button class="ready-action" type="button" onclick={save} disabled={saving}>
          {saving ? 'Exporting…' : 'Export .flip'}
        </button>
        <button class="ready-action" type="button" onclick={showPlayer}>Listen</button>
      </div>
      {#if copyError}
        <p class="save-error" role="alert">{copyError}</p>
      {/if}
      {#if saveError}
        <p class="save-error" role="alert">{saveError}</p>
      {/if}
    {:else}
      <p class="intro-heading">You've received the tape!</p>
      <div class="intro-cassette-wrap">
        <img src={cassette} alt="Cassette tape" class="intro-cassette-img" />
        {#if data.tape.cover_url}
          <img
            src={data.tape.cover_url}
            alt="Cover"
            class="intro-cover-img"
            style="object-position: {(data.tape as any).cover_position ?? '50% 50%'}"
            draggable="false"
          />
        {/if}
        <div class="intro-label-card">
          {#if data.tape.dedication}
            <span class="intro-label-desc">{data.tape.dedication}</span>
          {/if}
          <TapeButton
            onclick={showPlayer}
            background="#f7f4ec"
            color="#000000"
            style="padding: 8px 18px; font-size: 13px;"
          >
            Put on the tape →
          </TapeButton>
        </div>
      </div>
    {/if}
  </div>
{/if}

<main class="tape-page" class:hidden={intro}>
  <TapePlayer {tape} />

  <div class="save-tape">
    <TapeButton onclick={save} style="padding: 8px 18px; font-size: 13px;">
      {saving ? 'Saving…' : 'Save tape'}
    </TapeButton>
    {#if saveError}
      <p class="save-error" role="alert">{saveError}</p>
    {/if}
    <p class="save-hint">Keep it as a .flip file and play it anytime at <a href="/play">/play</a></p>
  </div>
</main>

{#if confirmation}
  <div
    class="copy-confirmation"
    role="status"
    aria-live="polite"
    in:fly={{ y: prefersReducedMotion ? 0 : 20, duration: prefersReducedMotion ? 0 : 240, easing: cubicOut }}
    out:fly={{ y: prefersReducedMotion ? 0 : 12, duration: prefersReducedMotion ? 0 : 180, easing: cubicIn }}
  ><span aria-hidden="true">✓</span> {confirmation}</div>
{/if}

<style>
  /* Intro */

  .intro-screen {
    position: fixed;
    inset: 0;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 20px;
    background: #CFCBCA;
    z-index: 1001;
    animation: intro-enter 0.55s cubic-bezier(0.22, 1, 0.36, 1) both;
  }

  @keyframes intro-enter {
    from { opacity: 0; transform: translateY(32px); }
    to   { opacity: 1; transform: translateY(0); }
  }
  .intro-heading {
    font-family: var(--font-handwritten);
    font-weight: 400;
    font-size: 50px;
    line-height: 63px;
    letter-spacing: -1px;
    color: #000000;
    margin: 0;
  }

  .ready-subtitle {
    margin: -14px 0 0;
    color: var(--color-gray-secondary);
    font-size: var(--text-sm);
  }

  .ready-tape-title {
    width: 100%;
    overflow: hidden;
    color: #000;
    font-family: var(--font-handwritten);
    font-size: 1.4rem;
    line-height: 1.1;
    text-align: center;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .ready-actions {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: var(--space-3);
    margin-top: 0.5rem;
  }

  .ready-action {
    appearance: none;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: var(--space-1);
    flex-shrink: 0;
    padding: var(--space-1);
    border: 0;
    border-radius: var(--radius-md);
    background: #3c3b3918;
    color: #3c3b39cc;
    font-family: var(--font-mono);
    font-size: var(--text-xs);
    letter-spacing: var(--tracking-xs);
    text-decoration: none;
    line-height: 1;
    text-transform: uppercase;
    white-space: nowrap;
    cursor: pointer;
    transition: color 0.15s, background-color 0.15s;
  }

  .ready-action:hover:not(:disabled),
  .ready-action:focus-visible {
    background: #3c3b3930;
    color: var(--color-black);
  }

  .ready-action:disabled {
    opacity: 0.5;
    cursor: wait;
  }

  .copy-link-icon {
    flex-shrink: 0;
  }

  .copy-confirmation {
    position: fixed;
    left: 50%;
    bottom: calc(var(--space-6) + env(safe-area-inset-bottom));
    z-index: 1100;
    transform: translateX(-50%);
    padding: var(--space-2) var(--space-4);
    border-radius: 999px;
    background: var(--color-black);
    color: var(--color-white);
    font: 500 var(--text-sm) / var(--leading-tight) var(--font-sans);
    white-space: nowrap;
    pointer-events: none;
    box-shadow: 0 4px 16px #0003;
  }

  .intro-cassette-wrap {
    position: relative;
    width: min(439px, calc(100vw - 3rem));
    aspect-ratio: 877 / 564;
    flex-shrink: 0;
  }

  .intro-cassette-img {
    width: 100%;
    height: auto;
    display: block;
  }

  .intro-cover-img {
    position: absolute;
    left: 3.64%;
    top: 5.32%;
    width: 93.62%;
    height: 88.65%;
    object-fit: cover;
    mix-blend-mode: multiply;
    border-radius: 1px;
  }

  .intro-label-card {
    position: absolute;
    left: 50%;
    top: 50%;
    transform: translate(-50%, -50%);
    width: min(262px, 70%);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 10px;
    gap: 6px;
    box-sizing: border-box;
  }

  .intro-label-desc {
    font-family: 'Chivo Mono', monospace;
    font-weight: 400;
    font-size: 13px;
    line-height: 15px;
    text-align: center;
    color: #000000;
    width: 100%;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .tape-page {
    min-height: 100vh;
    padding: var(--space-6);
    animation: fade-in 0.5s ease;
  }

  .tape-page.hidden {
    display: none;
  }

  @keyframes fade-in {
    from { opacity: 0; transform: translateY(48px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .save-tape {
    max-width: 500px;
    margin: var(--space-8) auto 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: var(--space-2);
  }

  .save-hint {
    margin: 0;
    font-size: var(--text-xs);
    color: var(--color-gray-muted);
    text-align: center;
  }

  .save-error {
    margin: 0;
    font-size: var(--text-sm);
    color: #b3261e;
    text-align: center;
  }

  .save-hint a {
    color: inherit;
  }

  @media (max-width: 520px) {
    .intro-screen {
      padding: var(--space-4);
    }

    .intro-heading {
      font-size: clamp(2rem, 9vw, 3.125rem);
      line-height: 1.15;
      text-align: center;
    }

    .ready-subtitle {
      margin-top: -0.5rem;
      text-align: center;
    }

    .ready-actions {
      gap: var(--space-2);
    }
  }
</style>
