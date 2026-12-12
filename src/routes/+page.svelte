<script lang="ts">
  import bgLoopVideo from '$lib/assets/bg_loop_web.mp4';
  import MetallicButton from '$lib/components/MetallicButton.svelte';
  import TapeButton from '$lib/components/TapeButton.svelte';
  import { onMount } from 'svelte';

  let tapeName = $state('');
  let visualsReady = $state(false);

  onMount(() => {
    const fallback = window.setTimeout(() => {
      visualsReady = true;
    }, 1800);

    return () => window.clearTimeout(fallback);
  });

  function revealLanding() {
    visualsReady = true;
  }
</script>

<svelte:head>
  <title>Flip+Spin — Make someone a tape</title>
</svelte:head>

<div class="landing" class:visuals-ready={visualsReady}>
  <div class="video-container">
    <div class="video-frame">
      <!-- svelte-ignore a11y_media_has_caption -->
      <video autoplay muted loop playsinline class="video-bg" oncanplay={revealLanding} onerror={revealLanding}>
        <source src={bgLoopVideo} type="video/mp4" />
      </video>
    </div>
  </div>

  <div class="video-scrim"></div>

  <div class="loading-indicator" class:loading-complete={visualsReady} role="status" aria-label="Loading">
    <span>REC</span><span class="rec-indicator" aria-hidden="true"></span>
  </div>

  <div class="hero-content">
    <p class="tagline">Where has <span>sincere </span><br class="mobile-break"><span> listening</span> gone?<br> Set the mood<br class="mobile-break"> and pass it along.</p>
    <div class="rec-line">
      <label for="new-tape-name">name your tape:</label>
      <div>
        <span class="input-wrap">
          <input 
            type="text"
            id="new-tape-name"
            name="new-tape-name"
            bind:value={tapeName}
          />
        </span>
        <a href={tapeName.trim() ? `/create?title=${encodeURIComponent(tapeName.trim())}` : '/create'}>
          <MetallicButton>REC ●</MetallicButton>
        </a>
      </div>
    </div>
  </div>
</div>

<style>
  .landing {
    position: relative;
    width: 100%;
    height: 100vh;
    margin-top: calc(-1 * var(--header-h));
    background: #1E1E1E;
    overflow: hidden;
    touch-action: none;
    overscroll-behavior: none;
  }

  .landing::after {
    content: '';
    position: absolute;
    inset: 0;
    pointer-events: none;
    z-index: 100;
    opacity: 0.3;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='250' height='250'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='250' height='250' filter='url(%23n)'/%3E%3C/svg%3E");
    background-repeat: repeat;
    background-size: 200px 200px;
  }

  .video-container {
    position: absolute;
    inset: 0;
  }

  .video-frame {
    width: 100%;
    height: 100%;
    position: relative;
    overflow: hidden;
  }

  .video-bg {
    position: absolute;
    top: 50%;
    left: 50%;
    width: 100vw;
    height: 100vh !important;
    transform: translate(-50%, -50%);
    object-fit: cover;
    opacity: 0;
    transition: opacity 1.2s ease;
  }

  .visuals-ready .video-bg {
    opacity: 1;
  }

  .video-scrim {
    position: absolute;
    inset: 0;
    pointer-events: none;
    background: rgba(0, 0, 0, 0.4);
    mix-blend-mode: multiply;
    opacity: 0;
    transition: opacity 1s ease;
  }

  .visuals-ready .video-scrim {
    opacity: 1;
  }

  .loading-indicator {
    position: absolute;
    top: 50%;
    left: 50%;
    display: flex;
    align-items: center;
    gap: 0.5rem;
    transform: translate(-50%, -50%);
    color: #f7f4ec;
    font-family: var(--font-mono);
    font-size: var(--text-sm);
    letter-spacing: var(--tracking-sm);
    font-weight: 500;
    text-transform: uppercase;
    opacity: 1;
    transition: opacity 0.3s ease;
    pointer-events: none;
  }

  .loading-complete {
    opacity: 0;
  }

  .rec-indicator {
    width: 0.6rem;
    height: 0.6rem;
    border-radius: 50%;
    background: #e3352b;
    box-shadow: 0 0 10px #e3352b80;
    animation: rec-blink 1s ease-in-out infinite;
  }

  @keyframes rec-blink {
    50% { opacity: 0.25; }
  }

  .hero-content {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: min(88vw, 98vw);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: clamp(24px, 5vw, 40px);
    opacity: 0;
    transition: opacity 900ms ease 120ms;
  }

  .visuals-ready .hero-content {
    opacity: 1;
  }

  @media (prefers-reduced-motion: reduce) {
    .video-bg,
    .video-scrim,
    .loading-indicator,
    .hero-content {
      transition-duration: 0.01ms;
      transition-delay: 0ms;
    }

    .rec-indicator {
      animation: none;
    }
  }

  .tagline {
    margin: 0;
    text-align: center;
    font-family: var(--font-serif);
    font-weight: 500;
    font-size: clamp(2.5rem, 8vw, 4rem);
    line-height: 1.2;
    color: #f7f4ec;
    letter-spacing: -0.03em;
  }

  .tagline span {
    font-family: var(--font-handwritten);
    margin-left: 1rem;
  }

  .mobile-break {
    display: none;
  }

  .rec-line {
    width: 100%;
    max-width: 45rem;
  }

  .rec-line > div:first-of-type {
    display: flex;
    align-items: center;
    gap: 1rem;
  }

  .rec-line label {
    display: block;
    margin-bottom: 0.4rem;
    font-family: var(--font-mono);
    color: #EDEBE3;
    transition: color 0.2s ease;
  }

  /* Highlights the label right above it when focused */
  .rec-line:focus-within label {
    color: #ffffff;
    text-decoration: underline;
    text-underline-offset: 4px;
  }

  .input-wrap {
    position: relative;
    flex: 1;
    min-width: 0;
    aspect-ratio: 1253 / 140;
    background-image: url("$lib/assets/img/paper-input.webp");
    background-size: 100% 100%;
    background-repeat: no-repeat;
    cursor: text;

    /* Paper + text rotate together */
    transform: rotate(-1.3deg);
    transition: filter 0.25s ease, transform 0.25s ease;
  }

  .input-wrap:hover {
    filter: brightness(1.03);
    transform: rotate(-0.3deg);
  }

  .input-wrap:has(input:focus-visible) {
    filter: brightness(1.07);
    transform: rotate(0deg);
  }

  .input-wrap input {
    width: 100%;
    height: 100%;
    background-color: transparent;
    border: none;
    box-sizing: border-box;
    font-family: var(--font-handwritten);
    font-size: clamp(1rem, 2.5vw, 1.5rem);
    color: #1f1c18;
    padding: 0 3.5%;
    caret-color: #000;
  }

  .input-wrap input::placeholder {
    color: rgba(31, 28, 24, 0.45);
    font-style: italic;
  }

  .input-wrap input:focus-visible {
    outline: none;
  }

  .input-wrap input:not(:focus):hover {
    cursor: pointer;
  }

  @media (forced-colors: active) {
    .input-wrap input:focus-visible {
      outline: 2px solid Highlight;
    }
  }

  .rec-line a {
    flex-shrink: 0;
  }

  @media (max-width: 949px) {
    .mobile-break {
      display: inline;
    }
  }
</style>
