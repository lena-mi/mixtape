<script lang="ts">
  import { isYoutubeUrl, rewriteAudioUrl, probeAudio, formatDuration, extractFilename, extractGoogleDriveId, unsupportedHostMessage } from '$lib/utils/audioUrl'
  import type { AudioSourceType, CommitHint } from '$lib/utils/audioUrl'
  import { looksLikeLink, searchYoutube, classifyResult, RESULT_KIND_LABELS } from '$lib/utils/youtubeSearch'
  import type { SearchResult, ResultKind } from '$lib/utils/youtubeSearch'

  type TrackState = 'idle' | 'processing' | 'probing' | 'searching' | 'choosing' | 'naming' | 'filled' | 'renaming' | 'error'

  let {
    index,
    side,
    oncommit,
    onrename,
    initialState = 'idle',
    initialTitle = '',
    initialUrl = '',
    sideRemaining = Infinity,
  }: {
    index: number
    side: 'a' | 'b'
    oncommit?: (url: string, hint?: CommitHint) => Promise<{ title: string }>
    onrename?: (newTitle: string) => Promise<void>
    initialState?: TrackState
    initialTitle?: string
    initialUrl?: string
    sideRemaining?: number
  } = $props()

  let trackState: TrackState = $state(initialState)
  let url = $state(initialUrl)
  let title = $state(initialTitle)
  let renameValue = $state('')
  let nameValue = $state('')
  let probedDuration = $state(0)
  let probedResolvedUrl = $state('')
  let probedSourceType: AudioSourceType = $state('unknown')
  let errorMessage = $state('')
  let searchResults: SearchResult[] = $state([])
  let searchQuery = $state('')
  let nextPageToken: string | null = $state(null)
  let loadingMore = $state(false)
  let kindFilter: Exclude<ResultKind, 'other'> | 'all' = $state('all')
  let activeIndex = $state(-1)
  let previewId: string | null = $state(null)
  let resultsEl: HTMLUListElement | null = $state(null)

  const classifiedResults = $derived(searchResults.map(r => ({ result: r, kind: classifyResult(r) })))
  const availableKinds = $derived(
    (Object.keys(RESULT_KIND_LABELS) as (keyof typeof RESULT_KIND_LABELS)[])
      .filter(k => classifiedResults.some(c => c.kind === k))
  )
  const visibleResults = $derived(
    kindFilter === 'all'
      ? searchResults
      : classifiedResults.filter(c => c.kind === kindFilter).map(c => c.result)
  )
  let nameInputEl: HTMLInputElement | null = $state(null)

  const SIDE_LIMIT = 2700

  const displayText = $derived(title)

  $effect(() => {
    if (trackState === 'naming' && nameInputEl) nameInputEl.focus()
  })

  async function confirm() {
    if (!url.trim() || !oncommit) return
    if (trackState === 'processing' || trackState === 'probing' || trackState === 'searching') return

    const rawUrl = url.trim()

    if (!looksLikeLink(rawUrl)) {
      await search(rawUrl)
      return
    }

    if (isYoutubeUrl(rawUrl)) {
      trackState = 'processing'
      try {
        const result = await oncommit(rawUrl)
        title = result.title
        trackState = 'filled'
      } catch (e) {
        errorMessage = e instanceof Error ? e.message : 'Could not load this track'
        trackState = 'error'
      }
    } else {
      const unsupported = unsupportedHostMessage(rawUrl)
      if (unsupported) {
        errorMessage = unsupported
        trackState = 'error'
        return
      }

      trackState = 'probing'
      errorMessage = ''
      const { resolvedUrl, sourceType } = rewriteAudioUrl(rawUrl)

      if (sourceType === 'google_drive') {
        const gdId = extractGoogleDriveId(rawUrl) ?? ''
        const [metaResult, probeResult] = await Promise.allSettled([
          gdId ? fetch(`/api/gdrive-meta?id=${gdId}`).then(r => r.json()) : Promise.resolve({ filename: '', duration: 0 }),
          probeAudio(resolvedUrl, 20000),
        ])
        const meta = metaResult.status === 'fulfilled' ? metaResult.value : { filename: '', duration: 0 }
        const duration = (meta.duration > 0)
          ? meta.duration
          : (probeResult.status === 'fulfilled' ? probeResult.value.duration : 0)
        if (duration <= 0) {
          errorMessage = "Couldn't load this Google Drive file. Make sure sharing is set to “Anyone with the link”."
          trackState = 'error'
          return
        }
        if (duration > SIDE_LIMIT) {
          errorMessage = `This track is ${formatDuration(duration)} — longer than 45 minutes`
          trackState = 'error'
          return
        }
        try {
          const result = await oncommit(rawUrl, {
            title: meta.filename || 'Google Drive track',
            resolvedUrl,
            sourceType: 'google_drive',
            duration,
          })
          title = result.title
          trackState = 'filled'
        } catch (e) {
          errorMessage = e instanceof Error ? e.message : 'Could not save this track'
          trackState = 'error'
        }
        return
      }

      try {
        const { duration } = await probeAudio(resolvedUrl)
        if (duration > SIDE_LIMIT) {
          errorMessage = `This track is ${formatDuration(duration)} — longer than 45 minutes`
          trackState = 'error'
          return
        }
        probedResolvedUrl = resolvedUrl
        probedSourceType = sourceType
        probedDuration = duration
        nameValue = extractFilename(resolvedUrl) || extractFilename(rawUrl)
        trackState = 'naming'
      } catch (e) {
        if (e instanceof Error && e.message !== 'invalid_duration' && e.message !== 'load_error' && e.message !== 'timeout') {
          errorMessage = e.message
          trackState = 'error'
        } else {
          errorMessage = "Couldn't load this file. It may be private, or the host may block external playback."
          trackState = 'error'
        }
      }
    }
  }

  function clearSearch() {
    searchResults = []
    nextPageToken = null
    kindFilter = 'all'
    activeIndex = -1
    previewId = null
  }

  async function search(query: string) {
    trackState = 'searching'
    errorMessage = ''
    clearSearch()
    try {
      const page = await searchYoutube(query)
      if (page.results.length === 0) {
        errorMessage = 'No matches found. Try different words, or paste a link.'
        trackState = 'error'
        return
      }
      searchQuery = query
      searchResults = page.results
      nextPageToken = page.nextPageToken
      trackState = 'choosing'
    } catch (e) {
      errorMessage = e instanceof Error ? e.message : 'Search failed. Try again, or paste a link.'
      trackState = 'error'
    }
  }

  async function loadMore() {
    if (!nextPageToken || loadingMore) return
    loadingMore = true
    try {
      const page = await searchYoutube(searchQuery, nextPageToken)
      const seen = new Set(searchResults.map(r => r.videoId))
      searchResults = [...searchResults, ...page.results.filter(r => !seen.has(r.videoId))]
      nextPageToken = page.nextPageToken
    } catch (e) {
      errorMessage = e instanceof Error ? e.message : 'Search failed. Try again, or paste a link.'
      nextPageToken = null
    } finally {
      loadingMore = false
    }
  }

  function setKindFilter(kind: Exclude<ResultKind, 'other'> | 'all') {
    kindFilter = kind
    activeIndex = -1
  }

  function fits(result: SearchResult): boolean {
    return result.duration <= sideRemaining
  }

  function togglePreview(videoId: string) {
    previewId = previewId === videoId ? null : videoId
  }

  // Skip into the song a little so the preview isn't all intro
  function previewStart(result: SearchResult): number {
    return Math.floor(Math.min(30, result.duration * 0.25))
  }

  function moveActive(step: 1 | -1) {
    let i = activeIndex
    do {
      i += step
    } while (i >= 0 && i < visibleResults.length && !fits(visibleResults[i]))
    if (i < -1 || i >= visibleResults.length) return
    activeIndex = i
    resultsEl?.querySelectorAll('.result-row')[i]?.scrollIntoView({ block: 'nearest' })
  }

  async function pickResult(result: SearchResult) {
    if (!oncommit || !fits(result)) return
    clearSearch()
    trackState = 'processing'
    try {
      const committed = await oncommit(`https://www.youtube.com/watch?v=${result.videoId}`)
      title = committed.title
      trackState = 'filled'
    } catch (e) {
      errorMessage = e instanceof Error ? e.message : 'Could not load this track'
      trackState = 'error'
    }
  }

  // Links commit on blur as before; searches only run on Enter so stray blurs don't spend quota
  function handleUrlBlur() {
    if (looksLikeLink(url)) confirm()
  }

  async function confirmNaming() {
    if (!nameValue.trim() || !oncommit) return

    trackState = 'processing'
    try {
      const result = await oncommit(url.trim(), {
        title: nameValue.trim(),
        resolvedUrl: probedResolvedUrl,
        sourceType: probedSourceType,
        duration: probedDuration,
      })
      title = result.title
      trackState = 'filled'
    } catch (e) {
      errorMessage = e instanceof Error ? e.message : 'Could not save this track'
      trackState = 'error'
    }
  }

  function handleUrlKeydown(e: KeyboardEvent) {
    if (trackState === 'choosing' && (e.key === 'ArrowDown' || e.key === 'ArrowUp')) {
      e.preventDefault()
      moveActive(e.key === 'ArrowDown' ? 1 : -1)
      return
    }
    if (e.key === 'Enter') {
      const active = trackState === 'choosing' ? visibleResults[activeIndex] : undefined
      if (active) pickResult(active)
      else confirm()
    }
    if (e.key === 'Escape') {
      if (trackState === 'choosing') {
        clearSearch()
        trackState = 'idle'
      } else {
        resetToIdle()
      }
    }
  }

  function handleNamingKeydown(e: KeyboardEvent) {
    if (e.key === 'Enter') confirmNaming()
    if (e.key === 'Escape') resetToIdle()
  }

  function resetToIdle() {
    url = initialUrl
    title = ''
    nameValue = ''
    probedDuration = 0
    probedResolvedUrl = ''
    errorMessage = ''
    clearSearch()
    trackState = 'idle'
  }

  function startRenaming() {
    renameValue = displayText
    trackState = 'renaming'
  }

  function saveRename() {
    if (!renameValue.trim()) return
    title = renameValue.trim()
    trackState = 'filled'
    onrename?.(title)
  }

  function handleRenameKeydown(e: KeyboardEvent) {
    if (e.key === 'Enter') saveRename()
    if (e.key === 'Escape') trackState = 'filled'
  }
</script>

<div class="track-wrap">
  <div class="track-row">
    <div
      class="track-field"
      class:is-idle={trackState === 'idle' || trackState === 'choosing'}
      class:is-error={trackState === 'error'}
      class:is-processing={trackState === 'processing' || trackState === 'probing' || trackState === 'searching'}
    >
      <span class="track-label">{index}{side}:</span>

      {#if trackState === 'idle' || trackState === 'error' || trackState === 'choosing'}
        <input
          class="url-input"
          type="text"
          bind:value={url}
          onkeydown={handleUrlKeydown}
          onblur={handleUrlBlur}
          placeholder="Search a song or paste a link"
          aria-label="Search for a song or paste a link for track {index}{side}"
          aria-invalid={trackState === 'error'}
        />
        {#if url.trim() && !looksLikeLink(url) && trackState !== 'choosing'}
          <button
            class="search-hint"
            type="button"
            aria-label="Start search"
            onpointerdown={(event) => event.preventDefault()}
            onclick={confirm}
          >↵ Enter</button>
        {/if}

      {:else if trackState === 'processing' || trackState === 'probing' || trackState === 'searching'}
        <div class="processing-fill" aria-label="Loading…" aria-busy="true"></div>

      {:else if trackState === 'naming'}
        <div class="naming-wrap">
          <span class="duration-badge">{formatDuration(probedDuration)}</span>
          <input
            bind:this={nameInputEl}
            class="name-input"
            type="text"
            bind:value={nameValue}
            onkeydown={handleNamingKeydown}
            onblur={confirmNaming}
            placeholder="Track name"
            aria-label="Name for track {index}"
          />
          <button
            class="check-btn"
            onclick={confirmNaming}
            disabled={!nameValue.trim()}
            aria-label="Confirm track name"
          ><svg width="12" height="14" viewBox="0 0 12 14" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true"><path d="M10.1722 0.370117C10.6294 0.370135 11 0.748804 11 1.21591C11 1.68302 10.6294 2.06169 10.1722 2.06171C9.93989 2.06171 9.79425 2.07424 9.70004 2.09392C9.65975 2.10235 9.63805 2.1107 9.6289 2.11457C9.14198 2.53158 8.85848 2.80023 8.489 3.39483C8.08935 4.03807 7.5949 5.05565 6.74683 6.98699C6.02426 8.6325 5.5567 10.1455 5.06124 11.3878C4.83998 11.9425 4.58648 12.5091 4.27787 12.8712C4.12237 13.0537 3.85136 13.3069 3.45326 13.3602C3.00867 13.4196 2.66228 13.2019 2.44515 12.9803C2.05144 12.5783 1.47772 11.7392 1.02796 11.04C0.793418 10.6754 0.575688 10.322 0.409506 10.0406C0.326688 9.90037 0.253927 9.77387 0.197697 9.67058C0.156009 9.594 0.0846837 9.46177 0.0457109 9.3468C-0.103788 8.90545 0.125483 8.4234 0.55745 8.27055C0.989427 8.11781 1.46124 8.35206 1.61084 8.79339C1.59373 8.74292 1.58712 8.74195 1.64479 8.84791C1.68813 8.92751 1.75026 9.03594 1.8275 9.16673C1.98139 9.42733 2.18702 9.76232 2.41119 10.1108C2.70988 10.5752 3.01757 11.0217 3.2649 11.3523C3.33973 11.1966 3.42847 10.9987 3.52764 10.7501C3.93807 9.72111 4.52126 7.92405 5.23667 6.29482C6.08011 4.37405 6.6185 3.24868 7.09122 2.48791C7.59173 1.68244 8.01892 1.28515 8.5747 0.809535C9.05082 0.402085 9.68077 0.370117 10.1722 0.370117Z" fill="currentColor"/></svg></button>
        </div>

      {:else if trackState === 'filled'}
        <span class="filled-text">{displayText}</span>
        <div class="track-actions">
          <button class="action-btn" onclick={startRenaming}>rename</button>
          <button class="action-btn" onclick={resetToIdle}>change link</button>
        </div>

      {:else if trackState === 'renaming'}
        <div class="rename-wrap">
          <input
            class="rename-input"
            type="text"
            bind:value={renameValue}
            onkeydown={handleRenameKeydown}
            aria-label="Rename track {index}"
          />
          <button
            class="check-btn"
            onclick={saveRename}
            disabled={!renameValue.trim()}
            aria-label="Confirm rename"
          ><svg width="12" height="14" viewBox="0 0 12 14" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true"><path d="M10.1722 0.370117C10.6294 0.370135 11 0.748804 11 1.21591C11 1.68302 10.6294 2.06169 10.1722 2.06171C9.93989 2.06171 9.79425 2.07424 9.70004 2.09392C9.65975 2.10235 9.63805 2.1107 9.6289 2.11457C9.14198 2.53158 8.85848 2.80023 8.489 3.39483C8.08935 4.03807 7.5949 5.05565 6.74683 6.98699C6.02426 8.6325 5.5567 10.1455 5.06124 11.3878C4.83998 11.9425 4.58648 12.5091 4.27787 12.8712C4.12237 13.0537 3.85136 13.3069 3.45326 13.3602C3.00867 13.4196 2.66228 13.2019 2.44515 12.9803C2.05144 12.5783 1.47772 11.7392 1.02796 11.04C0.793418 10.6754 0.575688 10.322 0.409506 10.0406C0.326688 9.90037 0.253927 9.77387 0.197697 9.67058C0.156009 9.594 0.0846837 9.46177 0.0457109 9.3468C-0.103788 8.90545 0.125483 8.4234 0.55745 8.27055C0.989427 8.11781 1.46124 8.35206 1.61084 8.79339C1.59373 8.74292 1.58712 8.74195 1.64479 8.84791C1.68813 8.92751 1.75026 9.03594 1.8275 9.16673C1.98139 9.42733 2.18702 9.76232 2.41119 10.1108C2.70988 10.5752 3.01757 11.0217 3.2649 11.3523C3.33973 11.1966 3.42847 10.9987 3.52764 10.7501C3.93807 9.72111 4.52126 7.92405 5.23667 6.29482C6.08011 4.37405 6.6185 3.24868 7.09122 2.48791C7.59173 1.68244 8.01892 1.28515 8.5747 0.809535C9.05082 0.402085 9.68077 0.370117 10.1722 0.370117Z" fill="currentColor"/></svg></button>
        </div>
      {/if}
    </div>
  </div>

  {#if trackState === 'choosing'}
    <div class="search-panel">
      {#if availableKinds.length > 1}
        <div class="kind-chips" role="group" aria-label="Filter results by version">
          <button class="chip" class:is-active={kindFilter === 'all'} aria-pressed={kindFilter === 'all'} onclick={() => setKindFilter('all')}>All</button>
          {#each availableKinds as kind (kind)}
            <button class="chip" class:is-active={kindFilter === kind} aria-pressed={kindFilter === kind} onclick={() => setKindFilter(kind)}>{RESULT_KIND_LABELS[kind]}</button>
          {/each}
        </div>
      {/if}

      <ul class="search-results" bind:this={resultsEl} aria-label="Search results for track {index}">
        {#each visibleResults as result, i (result.videoId)}
          {@const resultFits = fits(result)}
          <li class="result-row" class:is-active={i === activeIndex} class:is-unfit={!resultFits}>
            <div class="result-main">
              <button
                class="preview-btn"
                onclick={() => togglePreview(result.videoId)}
                aria-label="{previewId === result.videoId ? 'Stop preview of' : 'Preview'} {result.title}"
                aria-pressed={previewId === result.videoId}
              >
                {#if result.thumbnail}
                  <img class="result-thumb" src={result.thumbnail} alt="" />
                {/if}
                <span class="preview-icon" aria-hidden="true">{previewId === result.videoId ? '■' : '▶'}</span>
              </button>
              <button class="search-result" disabled={!resultFits} onclick={() => pickResult(result)}>
                <span class="result-text">
                  <span class="result-title">{result.title}</span>
                  <span class="result-channel">{result.channel}</span>
                </span>
                <span class="result-meta">
                  <span class="duration-badge">{formatDuration(result.duration)}</span>
                  {#if !resultFits}
                    <span class="fit-note">doesn't fit</span>
                  {/if}
                </span>
              </button>
            </div>
            {#if previewId === result.videoId}
              <iframe
                class="preview-player"
                src="https://www.youtube-nocookie.com/embed/{result.videoId}?autoplay=1&start={previewStart(result)}&rel=0"
                title="Preview: {result.title}"
                allow="autoplay; encrypted-media"
              ></iframe>
            {/if}
          </li>
        {:else}
          <li class="results-empty">No {kindFilter === 'all' ? '' : RESULT_KIND_LABELS[kindFilter].toLowerCase() + ' '}versions in these results.</li>
        {/each}
        {#if nextPageToken}
          <li>
            <button class="load-more" onclick={loadMore} disabled={loadingMore}>
              {loadingMore ? 'Loading…' : 'More results'}
            </button>
          </li>
        {/if}
      </ul>

      {#if sideRemaining < Infinity}
        <p class="side-left">{formatDuration(sideRemaining)} left on this side</p>
      {/if}
    </div>
  {/if}

  {#if trackState === 'error' && errorMessage}
    <p class="error-hint">{errorMessage}</p>
  {/if}
</div>

<style>
  .track-wrap {
    display: flex;
    flex-direction: column;
    flex: 1;
  }

  .track-row {
    display: flex;
    align-items: center;
    gap: var(--space-4);
  }

  .track-field {
    flex: 1;
    display: flex;
    align-items: center;
    gap: var(--space-2);
    padding: var(--space-4) var(--space-2) var(--space-2) 0;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 300 8' preserveAspectRatio='none'%3E%3Cpath d='M1 5.2 C 65 3.1, 140 6.4, 215 4.2 C 255 3.1, 282 5.4, 299 4.5' stroke='%232e2a25' stroke-width='1.6' fill='none' stroke-linecap='round'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: left bottom;
    background-size: 100% 6px;

    transition: border-bottom-color 0.15s;
    min-width: 0;
  }
  .track-field:focus{
    outline: none;
    /* Slightly darker, double-stroked or thicker ink on focus */
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 300 8' preserveAspectRatio='none'%3E%3Cpath d='M1 5.2 C 65 3.1, 140 6.4, 215 4.2 C 255 3.1, 282 5.4, 299 4.5 M4 6.5 C 90 5.5, 190 3.8, 296 5.8' stroke='%231f1c18' stroke-width='1.5' fill='none' stroke-linecap='round'/%3E%3C/svg%3E");
  }

  .track-field.is-idle,
  .track-field.is-error {
    border-bottom-color: var(--color-black);
  }

  .track-field.is-idle:hover {
    border-bottom-color: var(--color-gray-secondary);
  }

  .track-field.is-idle:focus-within {
    border-bottom-color: var(--color-black);
  }

  .track-field.is-error {
    border-bottom-color: #c00;
  }

  .error-hint {
    font-size: var(--text-xs);
    letter-spacing: var(--tracking-xs);
    color: #c00;
    padding: var(--space-1) var(--space-4) 0 var(--space-6);
  }

  /* ── Choosing: scrollable search results under the field ── */

  .search-panel {
    background: var(--color-white);
    border: 1px solid var(--color-gray-border);
    border-top: none;
  }

  .kind-chips {
    display: flex;
    flex-wrap: wrap;
    gap: var(--space-2);
    padding: var(--space-3) var(--space-4) var(--space-2) var(--space-6);
  }

  .chip {
    background: none;
    border: 1px solid var(--color-gray-border);
    border-radius: 999px;
    padding: var(--space-1) var(--space-3);
    cursor: pointer;
    font-family: inherit;
    font-size: var(--text-xs);
    letter-spacing: var(--tracking-xs);
    color: var(--color-gray-secondary);
    transition: border-color 0.15s, color 0.15s, background 0.15s;
  }

  .chip:hover {
    border-color: var(--color-black);
    color: var(--color-black);
  }

  .chip.is-active {
    background: var(--color-black);
    border-color: var(--color-black);
    color: var(--color-white);
  }

  .search-results {
    list-style: none;
    margin: 0;
    padding: 0;
    max-height: min(60vh, 420px);
    overflow-y: auto;
    overscroll-behavior: contain;
  }

  .result-row {
    transition: background 0.15s;
  }

  .result-row:hover:not(.is-unfit),
  .result-row.is-active {
    background: var(--color-page-bg);
  }

  .result-main {
    display: flex;
    align-items: center;
    gap: var(--space-3);
    padding: var(--space-2) var(--space-4) var(--space-2) var(--space-6);
  }

  .preview-btn {
    position: relative;
    flex-shrink: 0;
    width: 64px;
    height: 36px;
    padding: 0;
    border: none;
    border-radius: var(--radius-sm);
    background: var(--color-gray-surface);
    overflow: hidden;
    cursor: pointer;
  }

  .result-thumb {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }

  .preview-icon {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: var(--text-xs);
    color: var(--color-white);
    background: rgb(0 0 0 / 0.35);
    opacity: 0;
    transition: opacity 0.15s;
  }

  .preview-btn:hover .preview-icon,
  .preview-btn:focus-visible .preview-icon,
  .preview-btn[aria-pressed='true'] .preview-icon {
    opacity: 1;
  }

  .search-result {
    flex: 1;
    display: flex;
    align-items: center;
    gap: var(--space-3);
    min-width: 0;
    padding: 0;
    background: none;
    border: none;
    cursor: pointer;
    font-family: inherit;
    text-align: left;
    color: var(--color-black);
  }

  .search-result:disabled {
    cursor: not-allowed;
  }

  .is-unfit .search-result,
  .is-unfit .result-thumb {
    opacity: 0.45;
  }

  .result-text {
    flex: 1;
    display: flex;
    flex-direction: column;
    min-width: 0;
  }

  .result-title,
  .result-channel {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .result-title {
    font-size: var(--text-sm);
    letter-spacing: var(--tracking-sm);
  }

  .result-channel {
    font-size: var(--text-xs);
    letter-spacing: var(--tracking-xs);
    color: var(--color-gray-secondary);
  }

  .result-meta {
    flex-shrink: 0;
    display: flex;
    flex-direction: column;
    align-items: flex-end;
  }

  .fit-note {
    font-size: var(--text-xs);
    letter-spacing: var(--tracking-xs);
    color: #c00;
  }

  /* YouTube requires embedded players to be at least 200×200 */
  .preview-player {
    display: block;
    width: calc(100% - var(--space-6) - var(--space-4));
    max-width: 400px;
    aspect-ratio: 16 / 9;
    min-height: 200px;
    margin: 0 var(--space-4) var(--space-3) var(--space-6);
    border: none;
  }

  .results-empty {
    padding: var(--space-3) var(--space-4) var(--space-3) var(--space-6);
    font-size: var(--text-sm);
    color: var(--color-gray-secondary);
  }

  .load-more {
    width: 100%;
    padding: var(--space-3);
    background: none;
    border: none;
    border-top: 1px solid var(--color-gray-border);
    cursor: pointer;
    font-family: inherit;
    font-size: var(--text-xs);
    letter-spacing: var(--tracking-xs);
    color: var(--color-black);
    text-decoration: underline;
    text-underline-offset: 2px;
  }

  .load-more:disabled {
    cursor: default;
    color: var(--color-gray-muted);
  }

  .side-left {
    padding: var(--space-2) var(--space-4) var(--space-2) var(--space-6);
    border-top: 1px solid var(--color-gray-border);
    font-family: var(--font-mono);
    font-size: var(--text-xs);
    letter-spacing: var(--tracking-xs);
    color: var(--color-gray-muted);
  }

  .track-label {
    font-size: var(--text-base);
    font-weight: 700;
    letter-spacing: var(--tracking-base);
    white-space: nowrap;
    user-select: none;
    flex-shrink: 0;
  }

  /* ── Idle: input fills remaining space ── */

  .url-input {
    flex: 1;
    border: none;
    background: transparent;
    padding: 0;
    font-family: inherit;
    font-size: var(--text-base);
    letter-spacing: var(--tracking-base);
    color: var(--color-black);
    outline: none;
    min-width: 0;
  }

  .search-hint {
    flex-shrink: 0;
    padding: var(--space-1) var(--space-2);
    border: 1px solid var(--color-gray-border);
    border-radius: var(--radius-md);
    background: var(--color-white);
    color: var(--color-gray-secondary);
    font: inherit;
    font-size: var(--text-xs);
    letter-spacing: var(--tracking-xs);
    white-space: nowrap;
    cursor: pointer;
    transition: color 0.15s, border-color 0.15s;
  }

  .search-hint:hover,
  .search-hint:focus-visible {
    border-color: var(--color-black);
    color: var(--color-black);
  }

  /* ── Processing/probing: shimmer ── */

  @keyframes shimmer {
    0%   { background-position: -200% center; }
    100% { background-position:  200% center; }
  }

  .processing-fill {
    flex: 1;
    height: 1.5px;
    background: linear-gradient(
      90deg,
      var(--color-black) 0%,
      var(--color-gray-border) 50%,
      var(--color-black) 100%
    );
    background-size: 200% 100%;
    animation: shimmer 1.4s ease-in-out infinite;
  }

  /* ── Naming: duration badge + name input ── */

  .naming-wrap {
    flex: 1;
    display: flex;
    align-items: center;
    gap: var(--space-2);
    min-width: 0;
  }

  .duration-badge {
    flex-shrink: 0;
    font-family: var(--font-mono);
    font-size: var(--text-xs);
    letter-spacing: var(--tracking-xs);
    color: var(--color-gray-muted);
  }

  .name-input {
    flex: 1;
    border: none;
    background: transparent;
    padding: 0;
    font-family: inherit;
    font-size: var(--text-base);
    letter-spacing: var(--tracking-base);
    color: var(--color-black);
    outline: none;
    min-width: 0;
  }

  /* ── Filled: track display + action buttons ── */

  .filled-text {
    font-family: var(--font-handwritten);
    font-size: 18px;
    font-weight: 400;
    letter-spacing: 0;
    color: var(--color-black);
    line-height: var(--leading-snug);
    flex: 1;
    min-width: 0;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .track-actions {
    display: flex;
    align-items: center;
    gap: var(--space-3);
    flex-shrink: 0;
  }

  .action-btn {
    background: none;
    border: none;
    cursor: pointer;
    font-family: inherit;
    font-size: var(--text-xs);
    letter-spacing: var(--tracking-xs);
    color: var(--color-black);
    padding: 0;
    text-decoration: underline;
    text-underline-offset: 2px;
    white-space: nowrap;
    transition: color 0.15s;
  }

  .action-btn:hover {
    color: var(--color-gray-secondary);
  }

  /* ── Renaming: inline input with confirm ── */

  .rename-wrap {
    flex: 1;
    display: flex;
    align-items: center;
    gap: var(--space-1);
    padding: var(--space-2) var(--space-3);
    margin: calc(-1 * var(--space-2) - 1px) 0;
    border: 1px solid var(--color-gray-border);
    border-radius: var(--radius-md);
    background: var(--color-white);
    transition: border-color 0.15s;
    min-width: 0;
  }

  .rename-wrap:focus-within {
    border-color: var(--color-black);
  }

  .rename-input {
    flex: 1;
    border: none;
    background: transparent;
    padding: 0;
    font-family: inherit;
    font-size: var(--text-base);
    letter-spacing: var(--tracking-base);
    color: var(--color-black);
    outline: none;
    min-width: 0;
  }

  .check-btn {
    flex-shrink: 0;
    background: none;
    border: none;
    cursor: pointer;
    font-size: var(--text-base);
    color: var(--color-gray-muted);
    padding: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: color 0.15s;
  }

  .check-btn:hover:not(:disabled) {
    color: var(--color-black);
  }

  .check-btn:disabled {
    opacity: 0.3;
    cursor: not-allowed;
  }
</style>
