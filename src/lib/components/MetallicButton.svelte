<script lang="ts">
  import type { Snippet } from 'svelte'

  let {
    onclick,
    disabled = false,
    'aria-label': ariaLabel = '',
    class: cls = '',
    children,
  }: {
    onclick?: () => void
    disabled?: boolean
    'aria-label'?: string
    class?: string
    children?: Snippet
  } = $props()

  let pressed = $state(false)

  function down() { if (!disabled) pressed = true }
  function up() { pressed = false }
</script>

<button
  class="metallic-btn {cls}"
  class:is-pressed={pressed}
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
  <span class="m-label">{#if children}{@render children()}{/if}</span>
</button>

<style>
  .metallic-btn {
    position: relative;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    bottom: 0rem;
    height: 3rem;
    padding: 0rem 1.25rem 0.5rem 1.25rem;
    border: none;
    background: none;
    cursor: pointer;
    -webkit-tap-highlight-color: transparent;
    touch-action: manipulation;
  }

  /* ── Depth edge (20.5rem, 0.5rem visible below outer) ── */
  .m-height {
    position: absolute;
    left: 0; right: 0; bottom: 0rem;
    height: 1.75rem;
    border-radius: 0 0 0.25rem 0.25rem;
    background: linear-gradient(180deg, #9A9F9D 19.23%, #2E3537 74.52%, #C1C2C3 100%);
  }

  /* ── Outer face (1.75rem) ── */
  .m-face {
    position: absolute;
    left: 0; right: 0;
    top: 0; height: 2.5rem;
    border-radius: 0.25rem;
    background: linear-gradient(180deg, #393B3A 0%, #656362 19.48%, #E8E6E4 28.82%, #E3E2E0 55.71%, #9BA0A1 69.42%, #797E80 85.18%, #9CA19E 100%);
    transition: transform 0.08s ease;
  }

  .m-face::after {
    content: '';
    position: absolute;
    inset: 0;
    border-radius: inherit;
    background: linear-gradient(180deg, #393B3A 0%, #656362 18.27%, #E8E6E4 42.31%, #E3E2E0 62.98%, #9BA0A1 76.44%, #797E80 90.38%, #9CA19E 100%);
    opacity: 0;
    pointer-events: none;
    transition: opacity 400ms ease;
  }

  /* ── Inner surface (0.25rem inset top and bottom within 1.75rem face) ── */
  .m-inner {
    position: absolute;
    left: 0.25rem; right: 0.25rem;
    top: 0.25rem; bottom: 0.25rem;
    z-index: 1;
    border-radius: 0.25rem;
    background: linear-gradient(0deg, #E2E1DF 29.02%, #9CA19E 100%);
    box-shadow:
      inset 0 -0.25rem 0.25rem #4A4E51,
      inset 0 -0.25rem 0.75rem rgba(16, 18, 22, 0.2),
      inset 0 0.25rem 0.25rem #575B5F;
  }

  .m-inner::after {
    content: '';
    position: absolute;
    inset: 0;
    border-radius: inherit;
    background: linear-gradient(0deg, #E2E1DF 60%, #9CA19E 100%);
    box-shadow:
      inset 0 -0.25rem 0.25rem #4A4E51,
      inset 0 -0.25rem 0.75rem rgba(16, 18, 22, 0.2),
      inset 0 0.25rem 0.25rem #575B5F;
    opacity: 0;
    pointer-events: none;
    transition: opacity 400ms ease;
  }

  /* ── Label ── */
  .m-label {
    position: relative;
    z-index: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 0 0.5rem;
    font-family: var(--font-mono);
    font-size: var(--font-xs);
    font-weight: 400;
    color: #4D4D4C;
    line-height: 1;
    user-select: none;
    transition: transform 0.08s ease;
  }

  /* ── Press ── */
  .is-pressed .m-face   { transform: translateY(0.5rem); }
  .is-pressed .m-height { height: 1.25rem; }
  .is-pressed .m-label  { transform: translateY(0.5rem); }

  /* ── Hover ── */
  .metallic-btn:not(:disabled):not(.is-pressed):hover .m-face::after {
    opacity: 1;
  }
  .metallic-btn:not(:disabled):not(.is-pressed):hover .m-inner::after {
    opacity: 1;
  }

  /* ── Disabled ── */
  .metallic-btn:disabled { cursor: default; }
  .metallic-btn:disabled .m-label { opacity: 0.25; }

  /* ══ Per-button corner radii ══ */

  /* stop — 0.25rem all corners (default, no overrides needed) */

  /* prev — left-pill, right-flat */
  .metallic-btn.prev-btn .m-face   { border-radius: 1.75rem 0.5rem 0.5rem 1.75rem; }
  .metallic-btn.prev-btn .m-inner  { border-radius: 2.25rem 0.25rem 0.25rem 2.25rem; }
  .metallic-btn.prev-btn .m-height { border-radius: 0 0 0.25rem 1.5rem; }

  /* next — left-flat, right-pill */
  .metallic-btn.next-btn .m-face   { border-radius: 0.5rem 1.75rem 1.75rem 0.5rem; }
  .metallic-btn.next-btn .m-inner  { border-radius: 0.25rem 2.25rem 2.25rem 0.25rem; }
  .metallic-btn.next-btn .m-height { border-radius: 0 0 1.5rem 0.25rem; }

  /* switch — full pill */
  .metallic-btn.switch-btn .m-face   { border-radius: 1.75rem; }
  .metallic-btn.switch-btn .m-inner  { border-radius: 2.25rem; }
  .metallic-btn.switch-btn .m-height { border-radius: 0 0 1.5rem 1.5rem; }
  .metallic-btn.switch-btn .m-label  { padding-left: 1.5rem; padding-right: 1.5rem; }
</style>
