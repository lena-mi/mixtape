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
  import esc from '$lib/assets/icons/esc.svg'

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

  let coverDialogOpen = $state(false)
  let coverDialog: HTMLDialogElement
  let coverCloseAngle = $state(0)
  let coverCloseAnimating = false
  let draftCoverUrl = $state('')
  let draftCoverPosX = $state(50)
  let draftCoverPosY = $state(50)
  let coverSaving = $state(false)
  let coverError = $state('')
  let coverDrag = $state<{ startX: number; startY: number; posX: number; posY: number } | null>(null)

  $effect(() => {
    if (!coverDialog) return
    if (coverDialogOpen && !coverDialog.open) coverDialog.showModal()
    else if (!coverDialogOpen && coverDialog.open) coverDialog.close()
  })

  $effect(() => {
    if (!coverDialogOpen) return

    const root = document.documentElement
    const previousRootOverflow = root.style.overflow
    const previousBodyOverflow = document.body.style.overflow
    root.style.overflow = 'hidden'
    document.body.style.overflow = 'hidden'

    return () => {
      root.style.overflow = previousRootOverflow
      document.body.style.overflow = previousBodyOverflow
    }
  })

  function openCoverDialog() {
    draftCoverUrl = coverUrl
    draftCoverPosX = coverPosX
    draftCoverPosY = coverPosY
    coverError = ''
    coverDialogOpen = true
  }

  function closeCoverDialog() {
    coverDrag = null
    coverDialogOpen = false
  }

  function spinCoverClose() {
    if (coverCloseAnimating) return
    coverCloseAnimating = true
    const start = coverCloseAngle
    const end = start + 90
    const duration = 380
    const startedAt = performance.now()
    function tick(now: number) {
      const progress = Math.min((now - startedAt) / duration, 1)
      const eased = 1 - Math.pow(1 - progress, 3)
      coverCloseAngle = start + eased * 90
      if (progress < 1) requestAnimationFrame(tick)
      else {
        coverCloseAngle = end
        coverCloseAnimating = false
      }
    }
    requestAnimationFrame(tick)
  }

  function onCoverPointerDown(e: PointerEvent) {
    if (!draftCoverUrl) return
    e.preventDefault()
    ;(e.currentTarget as HTMLElement).setPointerCapture(e.pointerId)
    coverDrag = { startX: e.clientX, startY: e.clientY, posX: draftCoverPosX, posY: draftCoverPosY }
  }

  function onCoverPointerMove(e: PointerEvent) {
    if (!coverDrag) return
    const el = e.currentTarget as HTMLElement
    const dx = e.clientX - coverDrag.startX
    const dy = e.clientY - coverDrag.startY
    draftCoverPosX = Math.max(0, Math.min(100, coverDrag.posX - (dx / el.offsetWidth) * 100))
    draftCoverPosY = Math.max(0, Math.min(100, coverDrag.posY - (dy / el.offsetHeight) * 100))
  }

  function onCoverPointerUp() {
    coverDrag = null
  }

  async function saveCover() {
    if (coverSaving || !draftCoverUrl.trim()) return
    coverSaving = true
    coverError = ''
    const formData = new FormData()
    formData.append('tape_id', data.tape.id)
    formData.append('cover_url', draftCoverUrl.trim())
    formData.append('cover_position', `${draftCoverPosX}% ${draftCoverPosY}%`)
    try {
      const response = await fetch('?/updateCover', { method: 'POST', body: formData })
      if (!response.ok) throw new Error('Could not save the J-card image. Please try again.')
      coverUrl = draftCoverUrl.trim()
      coverPosX = draftCoverPosX
      coverPosY = draftCoverPosY
      closeCoverDialog()
    } catch (e) {
      coverError = e instanceof Error ? e.message : 'Could not save the J-card image. Please try again.'
    } finally {
      coverSaving = false
    }
  }

  async function deleteCover() {
    if (coverSaving || !coverUrl) return
    coverSaving = true
    coverError = ''
    const formData = new FormData()
    formData.append('tape_id', data.tape.id)
    formData.append('cover_url', '')
    formData.append('cover_position', '')
    try {
      const response = await fetch('?/updateCover', { method: 'POST', body: formData })
      if (!response.ok) throw new Error('Could not delete the J-card image. Please try again.')
      coverUrl = ''
      coverPosX = 50
      coverPosY = 50
      closeCoverDialog()
    } catch (e) {
      coverError = e instanceof Error ? e.message : 'Could not delete the J-card image. Please try again.'
    } finally {
      coverSaving = false
    }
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
  const canShare = $derived(
    tapeTitle.trim().length > 0 && [...slotsA, ...slotsB].some(slot => Boolean(slot.trackId))
  )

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

  async function handleCommit(
    slotKey: number,
    url: string,
    side: Side,
    hint?: CommitHint
  ): Promise<{ title: string }> {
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
    <div class="cassette-frame">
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
      <button
        class="cover-open-area"
        type="button"
        onclick={openCoverDialog}
        aria-label={coverUrl ? 'Edit J-card image' : 'Add J-card image'}
      ></button>
      <button
        class="cover-edit-btn"
        type="button"
        onclick={openCoverDialog}
        aria-label={coverUrl ? 'Edit J-card image' : 'Add J-card image'}
        title={coverUrl ? 'Edit J-card image' : 'Add J-card image'}
      >
        {#if coverUrl}
          <span>edit</span>
        {:else}
          <span>+img</span>
        {/if}
      </button>
    </div>
  </div>

  <!-- svelte-ignore a11y_click_events_have_key_events a11y_no_noninteractive_element_interactions -->
  <dialog
    class="cover-dialog"
    bind:this={coverDialog}
    onclose={() => (coverDialogOpen = false)}
    onclick={(e) => { if (e.target === coverDialog) closeCoverDialog() }}
  >
    <button
      class="cover-dialog-close"
      type="button"
      onclick={closeCoverDialog}
      onmouseenter={spinCoverClose}
      aria-label="Close J-card editor"
    ><img src={esc} alt="" style="transform: rotate({coverCloseAngle}deg)" /></button>
    <div class="cover-dialog-content">
      <!-- svelte-ignore a11y_no_static_element_interactions -->
      <div
        class="cover-dialog-preview"
        class:cover-draggable={!!draftCoverUrl}
        class:cover-dragging={!!coverDrag}
        onpointerdown={onCoverPointerDown}
        onpointermove={onCoverPointerMove}
        onpointerup={onCoverPointerUp}
        onpointercancel={onCoverPointerUp}
        aria-label="Drag to position the J-card image"
      >
        <img src={cassette} alt="" class="cassette-img" />
        {#if draftCoverUrl}
          <img
            src={draftCoverUrl}
            alt="J-card crop preview"
            class="cover-img"
            style="object-position: {draftCoverPosX}% {draftCoverPosY}%"
            draggable="false"
          />
        {/if}
      </div>
      <label class="cover-dialog-label" for="cover-url">J-card picture</label>
      <input
        id="cover-url"
        class="input cover-url-input"
        type="url"
        placeholder="Paste a link to any image"
        bind:value={draftCoverUrl}
        oninput={() => (coverError = '')}
      />
      {#if coverError}
        <p class="cover-error" role="alert">{coverError}</p>
      {/if}
      <div class="cover-dialog-actions">
        <button class="btn btn-secondary" type="button" onclick={deleteCover} disabled={!coverUrl || coverSaving}>
          Delete
        </button>
        <button class="btn btn-primary" type="button" onclick={saveCover} disabled={!draftCoverUrl.trim() || coverSaving}>
          {coverSaving ? 'Saving…' : 'Save'}
        </button>
      </div>
    </div>
  </dialog>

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
          <button class="btn btn-secondary add-btn" onclick={() => addSlot(side)}>+ Track</button>
        </div>
      </div>
    {/each}
  </div>

  <footer class="page-footer">
    <form method="POST" action="?/share">
      <input type="hidden" name="tape_id" value={data.tape.id} />
      <input type="hidden" name="title" value={tapeTitle} />
      <button type="submit" class="share-btn" disabled={!canShare}>
        <span>Share this tape</span>
        <span aria-hidden="true">→</span>
      </button>
    </form>
  </footer>
</main>

<style>
  .page {
    max-width: calc(500px + 2 * var(--space-6));
    margin: 0 auto;
    padding: var(--space-8) var(--space-6) calc(7rem + env(safe-area-inset-bottom));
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

  .cassette-img {
    width: 100%;
    height: auto;
    display: block;
    filter: drop-shadow(10px 14px 14px rgba(73, 68, 61, 0.3));
    filter: drop-shadow(2px 4px 6px rgba(73, 68, 61, 0.3));
  }

  .cover-edit-btn {
    position: absolute;
    right: 0.75rem;
    bottom: 1rem;
    z-index: 2;
    display: flex;
    align-items: flex-end;
    justify-content: flex-end;
    font-family: var(--font-mono);
    font-size: 1rem;
    width: 5rem;
    height: 5rem;
    padding: 0.8rem;
    border: 0;
    border-radius: 0.2rem;
    background:  #c0a3e0;
    color: var(--color-black);
    clip-path: polygon(100% 0, 100% 100%, 0 100%);
    cursor: pointer;
    transition: background-color 0.15s;
  }

  .cover-open-area {
    position: absolute;
    inset: 0;
    z-index: 1;
    width: 100%;
    height: 100%;
    border: 0;
    background: transparent;
    cursor: pointer;
  }

  .cassette-frame:hover .cover-edit-btn {
    background: rgb(163, 123, 207);
  }

  .cover-edit-btn span{
    rotate: -45deg;
  }

  .cover-edit-btn:hover {
    background: rgb(163, 123, 207);
  }

  .cover-edit-btn:focus-visible {
    outline: 2px solid var(--color-white);
    outline-offset: -4px;
  }

  .cover-img {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 94%;
    height: 90%;
    object-fit: cover;
    mix-blend-mode: multiply;
  }

  .cover-dialog {
    position: fixed;
    inset: 1.5rem 0;
    width: min(57.5rem, 100vw);
    height: calc(100dvh - 3rem);
    max-width: 100vw;
    max-height: none;
    margin: 0 auto;
    padding: 0;
    border: none;
    background: transparent;
    color: var(--color-white);
    overflow-y: auto;
    overflow-x: hidden;
  }

  .cover-dialog::backdrop {
    background: rgb(0 0 0 / 0.4);
    backdrop-filter: blur(8px);
    -webkit-backdrop-filter: blur(8px);
  }

  .cover-dialog-close {
    position: fixed;
    top: 1.5rem;
    right: 2.25rem;
    z-index: 10;
    background: none;
    border: none;
    cursor: pointer;
    opacity: 0.7;
    padding: 0.25rem 0.5rem;
    transition: opacity 0.15s;
  }

  .cover-dialog-close img {
    display: block;
    filter: invert(1) sepia(1) saturate(0) brightness(10);
    opacity: 0.7;
    transition: opacity 0.15s;
  }

  .cover-dialog-close:hover img {
    opacity: 1;
  }

  .cover-dialog-content {
    display: flex;
    flex-direction: column;
    gap: var(--space-3);
    width: min(100%, 31.25rem);
    margin: 3.5rem auto 1.5rem;
  }

  .cover-dialog-preview {
    position: relative;
    width: 100%;
    margin-bottom: var(--space-4);
    touch-action: none;
    user-select: none;
  }

  .cover-dialog-preview.cover-draggable { cursor: grab; }
  .cover-dialog-preview.cover-dragging { cursor: grabbing; }

  .cover-dialog-preview .cassette-img {
    pointer-events: none;
  }

  .cover-dialog-preview .cover-img {
    pointer-events: none;
  }

  .cover-dialog-label {
    font-family: var(--font-mono);
    font-size: var(--text-xs);
    letter-spacing: var(--tracking-xs);
    text-transform: uppercase;
    color: var(--color-white);
  }

  .cover-dialog-actions {
    display: flex;
    justify-content: space-between;
    gap: var(--space-3);
    margin-top: var(--space-2);
  }

  .cover-error {
    color: #ffb4b4;
    font-size: var(--text-sm);
  }

  @media (max-width: 600px) {
    .cover-dialog-close {
      top: 0.75rem;
      right: 0.75rem;
    }

    .cover-dialog-content {
      margin-top: 3rem;
    }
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
    right: var(--space-8);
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
    /* background: rgb(255 255 255 / 0.72); */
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
    right: calc(-1 * (var(--space-3) + var(--space-4)));
    top: 50%;
    transform: translateY(-50%);
    background: #3C3B3918;
    border: none;
    border-radius: var(--radius-md);
    cursor: pointer;
    font-size: var(--text-base);
    color: #3C3B3955;
    width: var(--space-6);
    height: var(--space-6);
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
    position: fixed;
    right: 0;
    bottom: 0;
    z-index: 20;
  }

  .share-btn {
    position: relative;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: var(--space-3);
    min-height: 3.5rem;
    padding: 1rem  1rem;
    border: 0;
    background: #3C3B39;
    color: var(--color-white);
    font-family: var(--font-mono);
    text-transform: uppercase;
    font-size: var(--text-sm);
    letter-spacing: var(--tracking-sm);
    cursor: pointer;
    transition: transform 0.12s ease, box-shadow 0.12s ease, filter 0.2s ease;
  }

  .share-btn:hover {
    filter: brightness(1.2);
  }

  .share-btn:disabled {
    filter: none;
    opacity: 0.4;
    cursor: not-allowed;
  }

  .share-btn:active:not(:disabled) {
    transform: translateY(0.25rem);
  }

  .share-btn:focus-visible {
    outline: 2px solid var(--color-black);
    outline-offset: 4px;
  }

  @media (max-width: 480px) {
    .share-btn {
      min-height: 3.25rem;
      padding-inline: 1.25rem;
    }
  }
</style>
