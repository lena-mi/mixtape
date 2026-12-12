<script lang="ts">
  let {
    onclick,
    disabled = false,
    isPlaying = false,
    'aria-label': ariaLabel = 'Play',
  }: {
    onclick?: () => void
    disabled?: boolean
    isPlaying?: boolean
    'aria-label'?: string
  } = $props()

  import playSvg from '$lib/assets/icons/play.svg?raw'

  let pressed = $state(false)

  function down() { if (!disabled) pressed = true }
  function up() { pressed = false }
</script>

<button
  class="red-btn"
  class:is-pressed={pressed}
  class:is-playing={isPlaying}
  {onclick}
  {disabled}
  aria-label={ariaLabel}
  onpointerdown={down}
  onpointerup={up}
  onpointerleave={up}
  onpointercancel={up}
>
  <span class="m-height" aria-hidden="true"></span>
  <span class="m-face" aria-hidden="true">
    <span class="m-inner" aria-hidden="true"></span>
  </span>
  <span class="m-icon" aria-hidden="true">{@html playSvg}</span>
</button>

<style>
  .red-btn {
    position: relative;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    height: 3rem;
    padding: 0rem 1.25rem 0.5rem 1.25rem;
    border: none;
    background: none;
    cursor: pointer;
    -webkit-tap-highlight-color: transparent;
    touch-action: manipulation;
  }

  .red-btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  /* ── Depth edge ── */
  .m-height {
    position: absolute;
    left: 0; right: 0; bottom: 0;
    height: 1.75rem;
    border-radius: 0 0 1.35rem 1.35rem;
    background: linear-gradient(180deg, #D72E10 19.23%, #5B0505 74.52%, #610303 100%);
  }

  /* ── Outer face ── */
  .m-face {
    position: absolute;
    left: 0; right: 0;
    top: 0; height: 2.5rem;
    border-radius: 1.75rem;
    background: linear-gradient(180deg, #880000 0%, #E92A0B 19.48%, #FF5A5A 28.82%, #FF7E7E 55.71%, #FF5D4D 69.42%, #DB3030 85.18%, #A50808 100%);
    transition: transform 0.08s ease;
  }

  .m-face::after {
    content: '';
    position: absolute;
    inset: 0;
    border-radius: inherit;
    background: linear-gradient(180deg, #5b0808 0%, #ff5d44 19.48%, #FF7A7A 28.82%, #FF9E9E 55.71%, #ffc8bf 69.42%, #ff7171 85.18%, #C01010 100%);
    opacity: 0;
    pointer-events: none;
    transition: opacity 400ms ease;
  }

  /* ── Inner surface ── */
  .m-inner {
    position: absolute;
    left: 0.25rem; right: 0.25rem;
    top: 0.25rem; bottom: 0.25rem;
    z-index: 1;
    border-radius: 2.25rem;
    background: linear-gradient(0deg, #FF4713 29.02%, #FF210D 100%);
    box-shadow:
      inset 0 -0.25rem 0.25rem #870000,
      inset 0 -0.25rem 0.75rem rgba(141, 0, 0, 0.2),
      inset 0 0.25rem 0.25rem #910000;
  }

  /* ── Play icon ── */
  .m-icon {
    position: relative;
    z-index: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    pointer-events: none;
    transition: transform 0.08s ease;
  }

  /* ── Press ── */
  .is-pressed .m-face   { transform: translateY(0.5rem); }
  .is-pressed .m-height { height: 1.25rem; }
  .is-pressed .m-icon   { transform: translateY(0.5rem); }

  /* ── Playing state — locked in pressed position, no color change ── */
  .is-playing {
    pointer-events: none;
  }
  .is-playing .m-face   { transform: translateY(0.5rem); }
  .is-playing .m-height { height: 1.25rem; }
  .is-playing .m-icon   { transform: translateY(0.5rem); }

  /* ── Hover ── */
  .red-btn:not(:disabled):not(.is-pressed):not(.is-playing):hover .m-face {
    transition: transform 0.08s ease;
  }
  .red-btn:not(:disabled):not(.is-pressed):not(.is-playing):hover .m-face::after {
    opacity: 1;
  }
</style>
