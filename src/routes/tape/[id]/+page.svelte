<script lang="ts">
  import type { PageData } from './$types'
  import cassette from '$lib/assets/Casette-empty.png'
  import { fly } from 'svelte/transition'
  import { cubicIn } from 'svelte/easing'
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
  let copied = $state(false)
  let copyError = $state('')
  const tape = $derived(tapeFromDb(data.tape, data.tracks))

  function showPlayer() {
    intro = false
  }

  async function copyLink() {
    copyError = ''
    copied = false
    try {
      await navigator.clipboard.writeText(`${window.location.origin}/tape/${data.tape.id}`)
      copied = true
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
        <TapeButton href="/create?edit={data.tape.id}" background="#d7d4ce" color="#000000" style="padding: 10px 20px; font-size: 13px;">
          Back to edit
        </TapeButton>
        <TapeButton onclick={copyLink} background="#d7d4ce" color="#000000" style="position: relative; padding: 10px 30px 10px 20px; font-size: 13px;">
          {copied ? 'Link copied ✓' : 'Copy link'}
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
            style="position: absolute; top: 5px; right: 6px;"
          >
            <path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"/>
            <path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"/>
          </svg>
        </TapeButton>
        <TapeButton onclick={save} background="#d7d4ce" color="#000000" style="padding: 10px 20px; font-size: 13px;">
          {saving ? 'Exporting…' : 'Export .flip'}
        </TapeButton>
        <TapeButton onclick={showPlayer} background="#d93628" color="#ffffff" style="padding: 10px 24px; font-size: 13px;">
          Listen →
        </TapeButton>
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
    background: #F7F3EF;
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
