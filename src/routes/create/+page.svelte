<script lang="ts">
  import type { PageData } from './$types'
  import { untrack } from 'svelte'
  import { deserialize } from '$app/forms'
  import TrackInput from '$lib/components/TrackInput.svelte'
  import type { CommitHint } from '$lib/utils/audioUrl'
  import { extractVideoId, formatDuration } from '$lib/utils/audioUrl'
  import cassette from '$lib/assets/Casette-empty.png'
  import sideAImage from '$lib/assets/img/side-a.webp'
  import sideBImage from '$lib/assets/img/side-b.webp'

  const SIDE_LIMIT = 2700

  let { data }: { data: PageData } = $props()

  let coverUrl = $state(untrack(() => data.tape.cover_url ?? ''))

  function parseCoverPosition(pos: string | null | undefined): [number, number] {
    if (!pos) return [50, 50]
    const parts = pos.split(' ').map(v => parseFloat(v))
    const x = isFinite(parts[0]) ? parts[0] : 50
    const y = isFinite(parts[1]) ? parts[1] : 50
    return [x, y]
  }
  const [initX, initY] = untrack(() => parseCoverPosition((data.tape as any).cover_position))
  let coverPosX = $state(initX)
  let coverPosY = $state(initY)

  let coverDrag = $state<{ startX: number; startY: number; posX: number; posY: number } | null>(null)

  function onCoverPointerDown(e: PointerEvent) {
    if (!coverUrl) return
    e.preventDefault()
    ;(e.currentTarget as HTMLElement).setPointerCapture(e.pointerId)
    coverDrag = { startX: e.clientX, startY: e.clientY, posX: coverPosX, posY: coverPosY }
  }

  function onCoverPointerMove(e: PointerEvent) {
    if (!coverDrag) return
    const el = e.currentTarget as HTMLElement
    const dx = e.clientX - coverDrag.startX
    const dy = e.clientY - coverDrag.startY
    coverPosX = Math.max(0, Math.min(100, coverDrag.posX - (dx / el.offsetWidth) * 100))
    coverPosY = Math.max(0, Math.min(100, coverDrag.posY - (dy / el.offsetHeight) * 100))
  }

  function onCoverPointerUp() {
    if (!coverDrag) return
    coverDrag = null
    saveCover()
  }

  async function saveCover() {
    const formData = new FormData()
    formData.append('tape_id', data.tape.id)
    formData.append('cover_url', coverUrl)
    formData.append('cover_position', `${coverPosX}% ${coverPosY}%`)
    await fetch('?/updateCover', { method: 'POST', body: formData })
  }

  type Side = 'a' | 'b'
  type Slot = {
    key: number
    trackId?: string
    savedTitle?: string
    savedDuration?: number
    savedUrl?: string
  }

  let tapeTitle = $state(untrack(() => data.tape.title ?? ''))
  let tapeDedication = $state(untrack(() => data.tape.dedication ?? ''))

  async function saveTape() {
    const formData = new FormData()
    formData.append('tape_id', data.tape.id)
    formData.append('title', tapeTitle)
    formData.append('dedication', tapeDedication)
    await fetch('?/updateTape', { method: 'POST', body: formData })
  }

  let keySeq = 1

  function makeSlots(tracks: typeof data.tracks): Slot[] {
    if (tracks.length === 0) return [{ key: keySeq++ }]
    return tracks.map((t) => ({
      key: keySeq++,
      trackId: t.id,
      savedTitle: t.title,
      savedDuration: (t as any).duration_seconds ?? 0,
      savedUrl: (t as any).source_url ?? '',
    }))
  }

  const allTracks = untrack(() => data.tracks)
  const tracksA = allTracks.filter(t => !t.side || t.side === 'a')
  const tracksB = allTracks.filter(t => t.side === 'b')

  let slotsA = $state<Slot[]>(makeSlots(tracksA))
  let slotsB = $state<Slot[]>(makeSlots(tracksB))

  const sideASeconds = $derived(slotsA.reduce((s, slot) => s + (slot.savedDuration ?? 0), 0))
  const sideBSeconds = $derived(slotsB.reduce((s, slot) => s + (slot.savedDuration ?? 0), 0))

  function probeYtDuration(videoId: string): Promise<number> {
    return new Promise((resolve, reject) => {
      let settled = false
      let ytPlayer: any = null

      const container = document.createElement('div')
      document.body.appendChild(container)

      const done = (fn: () => void) => {
        if (settled) return
        settled = true
        fn()
        setTimeout(() => { ytPlayer?.destroy(); container.remove() }, 0)
      }

      const timer = setTimeout(
        () => done(() => reject(new Error('Could not load this video'))),
        10_000
      )

      const probe = () => {
        ytPlayer = new (window as any).YT.Player(container, {
          height: '1',
          width: '1',
          videoId,
          playerVars: { autoplay: 0, controls: 0, disablekb: 1, fs: 0, playsinline: 1 },
          events: {
            onReady: () => {
              const dur: number = ytPlayer.getDuration()
              if (isFinite(dur) && dur > 0) { clearTimeout(timer); done(() => resolve(dur)) }
            },
            onStateChange: (e: any) => {
              if (e.data === 5) { // cued — getDuration() is reliable here
                const dur: number = ytPlayer.getDuration()
                if (isFinite(dur) && dur > 0) { clearTimeout(timer); done(() => resolve(dur)) }
              }
            },
            onError: () => {
              clearTimeout(timer)
              done(() => reject(new Error('This video is unavailable or private')))
            },
          },
        })
      }

      if ((window as any).YT?.Player) {
        probe()
      } else {
        const prev = (window as any).onYouTubeIframeAPIReady
        ;(window as any).onYouTubeIframeAPIReady = () => { if (prev) prev(); probe() }
        if (!document.querySelector('script[src*="youtube.com/iframe_api"]')) {
          const tag = document.createElement('script')
          tag.src = 'https://www.youtube.com/iframe_api'
          document.head.appendChild(tag)
        }
      }
    })
  }

  async function handleCommit(slotKey: number, url: string, side: Side, hint?: CommitHint): Promise<{ title: string }> {
    let title = ''
    let storagePath = ''
    let sourceUrl = url
    let sourceType: 'youtube' | 'web_url' | 'google_drive' = 'youtube'
    let duration = 0

    if (hint) {
      title = hint.title
      storagePath = hint.resolvedUrl
      sourceUrl = url
      sourceType = hint.sourceType === 'google_drive' ? 'google_drive' : 'web_url'
      duration = hint.duration
    } else {
      const videoId = extractVideoId(url)
      if (!videoId) throw new Error('Invalid YouTube URL')

      const [durationResult, oembedResult] = await Promise.allSettled([
        probeYtDuration(videoId),
        fetch(`https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=${videoId}&format=json`)
          .then(r => r.ok ? r.json() : null)
          .catch(() => null),
      ])

      if (durationResult.status === 'rejected') {
        throw durationResult.reason instanceof Error ? durationResult.reason : new Error('Could not load this video')
      }
      duration = durationResult.value

      const oembed = oembedResult.status === 'fulfilled' ? oembedResult.value : null
      if (oembed?.title) {
        title = oembed.title as string
      }

      if (!title) title = videoId
      storagePath = videoId
      sourceUrl = `https://www.youtube.com/watch?v=${videoId}`
    }

    if (duration > SIDE_LIMIT) {
      throw new Error(`This track is ${formatDuration(duration)} — longer than 45 minutes`)
    }

    const slots = side === 'a' ? slotsA : slotsB
    const existingTotal = slots.reduce((s, slot) => s + (slot.savedDuration ?? 0), 0)
    if (existingTotal + duration > SIDE_LIMIT) {
      throw new Error(`Side ${side.toUpperCase()} only has ${formatDuration(SIDE_LIMIT - existingTotal)} left`)
    }

    const formData = new FormData()
    formData.append('tape_id', data.tape.id)
    formData.append('title', title)
    formData.append('storage_path', storagePath)
    formData.append('source_url', sourceUrl)
    formData.append('source_type', sourceType)
    formData.append('duration_seconds', String(Math.round(duration)))
    formData.append('side', side)

    const response = await fetch('?/addTrack', { method: 'POST', body: formData })
    const result = deserialize(await response.text())

    if (result.type === 'failure' || result.type === 'error') {
      const msg = result.type === 'failure'
        ? ((result.data as any)?.error ?? 'Failed to save track')
        : (result.error?.message ?? 'Failed to save track')
      throw new Error(msg)
    }

    const slot = slots.find(s => s.key === slotKey)
    if (slot) {
      slot.savedDuration = Math.round(duration)
      slot.savedUrl = sourceUrl
      if (result.type === 'success') slot.trackId = (result.data as any)?.id
    }

    return { title }
  }

  async function handleDelete(slotKey: number, side: Side) {
    const slots = side === 'a' ? slotsA : slotsB
    const slot = slots.find(s => s.key === slotKey)
    if (slot?.trackId) {
      const formData = new FormData()
      formData.append('id', slot.trackId)
      await fetch('?/deleteTrack', { method: 'POST', body: formData })
    }
    const idx = slots.findIndex(s => s.key === slotKey)
    if (idx === -1) return
    if (slots.length === 1) {
      slots[idx] = { key: keySeq++ }
    } else {
      slots.splice(idx, 1)
    }
  }

  async function handleRename(slotKey: number, side: Side, newTitle: string) {
    const slots = side === 'a' ? slotsA : slotsB
    const slot = slots.find(s => s.key === slotKey)
    if (!slot?.trackId) return
    const formData = new FormData()
    formData.append('id', slot.trackId)
    formData.append('title', newTitle)
    await fetch('?/renameTrack', { method: 'POST', body: formData })
  }

  function addSlot(side: Side) {
    const slots = side === 'a' ? slotsA : slotsB
    slots.push({ key: keySeq++ })
  }

  // ── Drag-to-reorder ──────────────────────────────────────────────────────

  let dragging = $state(false)
  let dragKey = $state<number | null>(null)
  let dragSide = $state<Side | null>(null)
  let dropIndex = $state<number | null>(null)
  let longPressTimer: ReturnType<typeof setTimeout> | null = null

  function onHandlePointerDown(e: PointerEvent, slotKey: number, side: Side) {
    e.preventDefault()
    const activate = () => {
      dragging = true
      dragKey = slotKey
      dragSide = side
      document.documentElement.style.overflow = 'hidden'
      document.documentElement.style.touchAction = 'none'
    }
    if (e.pointerType === 'touch') {
      longPressTimer = setTimeout(activate, 300)
    } else {
      activate()
    }
  }

  function onDocPointerMove(e: PointerEvent) {
    if (!dragging || dragSide === null) return
    const container = document.querySelector<HTMLElement>(`[data-side-container="${dragSide}"]`)
    if (!container) return
    const rows = Array.from(container.querySelectorAll<HTMLElement>('.slot-row'))
    let idx = rows.length
    for (let i = 0; i < rows.length; i++) {
      const rect = rows[i].getBoundingClientRect()
      if (e.clientY < rect.top + rect.height / 2) { idx = i; break }
    }
    dropIndex = idx
  }

  function onDocPointerUp() {
    if (longPressTimer) { clearTimeout(longPressTimer); longPressTimer = null }
    if (dragging && dragKey !== null && dragSide !== null && dropIndex !== null) {
      doReorder(dragSide, dragKey, dropIndex)
    }
    dragging = false
    dragKey = null
    dragSide = null
    dropIndex = null
    document.documentElement.style.overflow = ''
    document.documentElement.style.touchAction = ''
  }

  async function doReorder(side: Side, fromKey: number, toIndex: number) {
    const slots = side === 'a' ? slotsA : slotsB
    const from = slots.findIndex(s => s.key === fromKey)
    if (from === -1 || from === toIndex || from === toIndex - 1) return
    const [moved] = slots.splice(from, 1)
    slots.splice(from < toIndex ? toIndex - 1 : toIndex, 0, moved)
    await Promise.all(
      slots
        .filter(s => s.trackId)
        .map((s, i) => {
          const fd = new FormData()
          fd.append('id', s.trackId!)
          fd.append('position', String(i))
          return fetch('?/reorderTrack', { method: 'POST', body: fd })
        })
    )
  }
</script>

<svelte:document
  onpointermove={onDocPointerMove}
  onpointerup={onDocPointerUp}
/>

<main class="page">
  <header class="page-header">
    <input
      class="tape-title"
      type="text"
      bind:value={tapeTitle}
      onblur={saveTape}
      placeholder="A tape titled..."
      aria-label="Tape title"
    />
    <input
      class="tape-dedication"
      type="text"
      bind:value={tapeDedication}
      onblur={saveTape}
      placeholder="...add a note... "
      aria-label="Dedication"
    />
  </header>

  <div class="cassette-preview">
    <!-- svelte-ignore a11y_no_static_element_interactions -->
    <div
      class="cassette-frame"
      class:cover-draggable={!!coverUrl}
      class:cover-dragging={!!coverDrag}
      onpointerdown={onCoverPointerDown}
      onpointermove={onCoverPointerMove}
      onpointerup={onCoverPointerUp}
      onpointercancel={onCoverPointerUp}
    >
      <img src={cassette} alt="Cassette tape" class="cassette-img" />
      {#if coverUrl}
        <img
          src={coverUrl}
          alt="Cover"
          class="cover-img"
          style="object-position: {coverPosX}% {coverPosY}%"
          draggable="false"
        />
      {/if}
    </div>
    <label class="cover-label">
      J-card picture
      <input
        class="input cover-url-input"
        type="url"
        placeholder="Paste a link to any image"
        bind:value={coverUrl}
        onblur={saveCover}
        onkeydown={(e) => e.key === 'Enter' && saveCover()}
      />
    </label>
  </div>

  <div class="sides">
    {#each (['a', 'b'] as Side[]) as side (side)}
      {@const slots = side === 'a' ? slotsA : slotsB}
      {@const sideSeconds = side === 'a' ? sideASeconds : sideBSeconds}
      {@const remaining = SIDE_LIMIT - sideSeconds}
      <div class="side-group">
        <div class="side-header">
          <img
            class="side-label-image"
            src={side === 'a' ? sideAImage : sideBImage}
            alt="Side {side.toUpperCase()}"
          />
          <span class="side-time" class:near-full={remaining < 120}>
            {#if remaining < 120}
              <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path stroke="none" d="M0 0h24v24H0z" fill="none"/>
                <path d="M10.363 3.591l-8.106 13.534a1.914 1.914 0 0 0 1.636 2.871h16.214a1.914 1.914 0 0 0 1.636 -2.871l-8.106 -13.534a1.914 1.914 0 0 0 -3.274 0z"/>
                <path d="M12 9v4"/>
                <path d="M12 16h.01"/>
              </svg>
            {/if}
            {formatDuration(sideSeconds)} / 45:00
          </span>
        </div>
        <div class="side-content">
          <div class="slots-container" data-side-container={side}>
            {#each slots as slot, i (slot.key)}
              {#if dragging && dragSide === side}
                <div class="drop-zone" class:active={dropIndex === i}></div>
              {/if}
              <div class="slot-row" class:is-dragging={dragKey === slot.key}>
                {#if slot.trackId}
                  <button
                    class="drag-handle"
                    aria-label="Drag to reorder"
                    onpointerdown={(e) => onHandlePointerDown(e, slot.key, side)}
                  ><svg width="8" height="12" viewBox="0 0 8 12" fill="currentColor" aria-hidden="true"><circle cx="1.5" cy="1.5" r="1.2"/><circle cx="6.5" cy="1.5" r="1.2"/><circle cx="1.5" cy="6" r="1.2"/><circle cx="6.5" cy="6" r="1.2"/><circle cx="1.5" cy="10.5" r="1.2"/><circle cx="6.5" cy="10.5" r="1.2"/></svg></button>
                {/if}
                <div class="slot-input">
                  <TrackInput
                    index={i + 1}
                    {side}
                    initialState={slot.savedTitle ? 'filled' : 'idle'}
                    initialTitle={slot.savedTitle ?? ''}
                    initialUrl={slot.savedUrl ?? ''}
                    sideRemaining={remaining}
                    oncommit={(url, hint) => handleCommit(slot.key, url, side, hint)}
                    onrename={(newTitle) => handleRename(slot.key, side, newTitle)}
                  />
                </div>
                {#if slot.trackId || slots.length > 1}
                  <button
                    class="slot-delete"
                    onclick={() => handleDelete(slot.key, side)}
                    aria-label="Remove track {i + 1} from Side {side.toUpperCase()}"
                  >×</button>
                {/if}
              </div>
            {/each}
            {#if dragging && dragSide === side}
              <div class="drop-zone" class:active={dropIndex === slots.length}></div>
            {/if}
          </div>
          <button class="btn btn-outline add-btn" onclick={() => addSlot(side)}>+ Track</button>
        </div>
      </div>
    {/each}
  </div>

  <footer class="page-footer">
    <form method="POST" action="?/share">
      <input type="hidden" name="tape_id" value={data.tape.id} />
      <button type="submit" class="btn btn-primary">Share this tape →</button>
    </form>
  </footer>
</main>

<style>
  .page {
    max-width: calc(500px + 2 * var(--space-6));
    margin: 0 auto;
    padding: var(--space-8) var(--space-6);
    display: flex;
    flex-direction: column;
    gap: var(--space-8);
  }

  .page-header {
    display: flex;
    flex-direction: column;
    gap: var(--space-1);
  }

  .tape-title,
  .tape-dedication {
    width: 100%;
    border: none;
    background-color: transparent;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 300 8' preserveAspectRatio='none'%3E%3Cpath d='M1 5.2 C 65 3.1, 140 6.4, 215 4.2 C 255 3.1, 282 5.4, 299 4.5' stroke='%232e2a25' stroke-width='1.6' fill='none' stroke-linecap='round'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: left bottom;
    background-size: 100% 6px;
    outline: none;
    padding: var(--space-4) var(--space-2) var(--space-2) 0;
  }

  .tape-title:focus,
  .tape-dedication:focus {
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 300 8' preserveAspectRatio='none'%3E%3Cpath d='M1 5.2 C 65 3.1, 140 6.4, 215 4.2 C 255 3.1, 282 5.4, 299 4.5 M4 6.5 C 90 5.5, 190 3.8, 296 5.8' stroke='%231f1c18' stroke-width='1.5' fill='none' stroke-linecap='round'/%3E%3C/svg%3E");
  }

  .tape-title:hover,
  .tape-dedication:hover {
    background-color: rgb(0 0 0 / 0.02);
  }

  .tape-title {
    font-size: var(--text-3xl);
    font-weight: 700;
    letter-spacing: var(--tracking-3xl);
    line-height: var(--leading-tight);
    font-family: var(--font-handwritten);
    color: var(--color-black);
  }

  .tape-title::placeholder {
    color: #362F2333;
  }

  .tape-dedication {
    font-size: var(--text-base);
    letter-spacing: var(--tracking-base);
    color: var(--color-black);
    font-family: inherit;
  }

  .tape-dedication::placeholder {
    color: #362F2355;
  }

  .cassette-preview {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: var(--space-4);
  }

  .cassette-frame {
    position: relative;
    display: inline-block;
    max-width: 500px;
    width: 100%;
  }

  .cassette-frame.cover-draggable { cursor: grab; }
  .cassette-frame.cover-dragging  { cursor: grabbing; }

  .cassette-img {
    width: 100%;
    height: auto;
    display: block;
    filter: drop-shadow(10px 14px 14px rgba(73, 68, 61, 0.3));
    filter: drop-shadow(2px 4px 6px rgba(73, 68, 61, 0.3));
  }

  .cover-img {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 470px;
    height: 286px;
    object-fit: cover;
    mix-blend-mode: multiply;
  }

  .cover-label {
    width: 100%;
    max-width: 500px;
    display: flex;
    flex-direction: column;
    gap: var(--space-1);
    font-size: var(--text-xs);
    font-weight: 700;
    letter-spacing: var(--tracking-xs);
    text-transform: uppercase;
    color: var(--color-gray-muted);
  }


  .sides {
    display: flex;
    flex-direction: column;
    gap: var(--space-16);
  }

  .side-group {
    display: flex;
    flex-direction: column;
    gap: var(--space-4);
  }

  .side-header {
    position: relative;
    width: 100%;
  }

  .side-label-image {
    display: block;
    width: 100%;
    height: auto;
  }

  .side-time {
    position: absolute;
    top: 50%;
    right: var(--space-2);
    transform: translateY(-50%);
    font-family: var(--font-mono);
    font-size: var(--text-xs);
    letter-spacing: var(--tracking-xs);
    color: var(--color-black);
    display: flex;
    align-items: center;
    gap: 4px;
    padding: var(--space-1) var(--space-2);
    border-radius: var(--radius-md);
    background: rgb(255 255 255 / 0.72);
  }

  .side-time.near-full {
    background: rgb(255 255 255 / 0.88);
    color: var(--color-gray-secondary);
  }

  .side-content {
    display: flex;
    flex-direction: column;
    gap: var(--space-4);
  }

  .slots-container {
    display: flex;
    flex-direction: column;
  }

  .slot-row {
    position: relative;
  }

  .slot-row.is-dragging {
    opacity: 0.35;
  }

  .drag-handle {
    position: absolute;
    left: calc(-1 * (var(--space-3) + 24px));
    top: 50%;
    transform: translateY(-50%);
    width: 24px;
    background: none;
    border: none;
    cursor: grab;
    color: var(--color-gray-muted);
    font-size: 12px;
    letter-spacing: 2px;
    padding: 4px 2px;
    line-height: 1;
    touch-action: none;
    user-select: none;
    transition: color 0.15s;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .drag-handle:hover {
    color: var(--color-black);
  }

  .drag-handle:active {
    cursor: grabbing;
  }

  .drop-zone {
    height: 2px;
    margin: 1px 0;
    border-radius: 1px;
    background: transparent;
    transition: background 0.1s;
  }

  .drop-zone.active {
    background: var(--color-black);
  }

  .slot-input {
    display: flex;
    flex-direction: column;
  }

  .slot-delete {
    position: absolute;
    right: calc(-1 * (var(--space-3) + var(--space-8)));
    top: 50%;
    transform: translateY(-50%);
    background: none;
    border: 1px solid var(--color-gray-border);
    border-radius: var(--radius-md);
    cursor: pointer;
    font-size: var(--text-base);
    color: var(--color-gray-muted);
    width: var(--space-8);
    height: var(--space-8);
    display: flex;
    align-items: center;
    justify-content: center;
    transition: border-color 0.15s, color 0.15s;
  }

  .slot-delete:hover {
    border-color: var(--color-black);
    color: var(--color-black);
  }

  .add-btn {
    width: 100%;
  }

  .page-footer {
    display: flex;
  }
</style>
