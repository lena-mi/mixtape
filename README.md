# 📼 Flip + Spin

A tool for making real mixtapes — the kind with a beginning, an end, a recipient, and an expiry date. No algorithm, no account, no monthly fee.

[Live demo](https://flipandspin.vercel.app/create) · [Why we built this](#why-we-built-this) · [Roadmap](#roadmap)

---

## Why we built this

Today, music is being monopolized by big streaming companies that trick us into paying them monthly for math-modeling our tastes, in exchange for global access to any kind of tune or piece of information we might want. But how much of it do we actually need? How much of it, in fact, keeps us from experiencing music in an enjoyable, caring way?

This project is a small, deliberate refusal.

It's a tool for making mixtapes — acting like real ones, with a beginning and an end, given to a specific person, that expires. It's not a source for the algorithm to understand you. It's a space to share care, enjoy music intentionally, and rebuild your connection with it.

We believe the peer-to-peer model is the only way to overthrow monopolies. And if you think closely, that's how we used to shape our music tastes a little earlier than just a decade ago — when a limitation of knowledge made the space for curiosity and exploration to form. That's why we integrated support for your own files, as soon as they're stored anywhere online.

That's why neither Spotify nor Apple Music are integrated in this service. This is not a companion for streaming, or a pretty wrapper for playlists.

## What it is

Flip + Spin lets you build a small, finite collection of tracks — from your own files, the ones available on internet for free or YouTube videos — wrapped as a cassette inside a skeuomorphic cassette player, write a dedication and put the j-card, and send it to one person as a link. 

- No account needed to receive a tape
- No Spotify or Apple Music integration — by design
- No tracking your taste across tapes
- Just a tape, a person, and a deadline

## Features

- **Bring your own files** — paste a link to audio stored on Google Drive, Dropbox, OneDrive, or any direct `.mp3` / `.wav` / `.ogg` / `.flac` / `.m4a` URL
- **YouTube search and links** — search for a song right in the track field, filter by version (official audio, live, cover, remix…), preview it, or paste a YouTube link
- **Two 45-minute sides** — side A and side B, with the time left shown as you build
- **Cassette UI** — a skeuomorphic cassette player experience
- **J-card cover** — use any image link as the cover and drag it into position
- **Drag-to-reorder tracklist** — rearrange tracks within a side
- **Dedication note** — a few words printed on the insert, for the one person it's for
- **Share by link** — a single UUID link, readable with no login — resurrecting peer-to-peer vibes
- **Save as a .flip file** — keep a tape as a file and play it anytime in the standalone player at `/play`; dead links are marked as unavailable

## Tech stack

| Layer | Tool |
|---|---|
| Frontend & routing | [SvelteKit](https://kit.svelte.dev/) |
| Database | [Supabase](https://supabase.com/) |
| Song search | [YouTube Data API](https://developers.google.com/youtube/v3) |
| Hosting & CDN | [Vercel](https://vercel.com/) |

## How it works

1. **Create** — search for songs or paste links to YouTube videos or your own audio files
2. **Design** — add a cover image, write a title and a dedication
3. **Share** — get a unique link (`/tape/[id]`) and send it however you like
4. **Listen** — the recipient opens the link, no account required, and can save the tape as a `.flip` file to play later at `/play`

## [Roadmap](https://github.com/users/lena-mi/projects/5)

- [x] Core stack (SvelteKit + Supabase + Vercel)
- [x] Playback of your own audio files from cloud links
- [x] YouTube search
- [x] Cassette player UI
- [x] Cover support (j-card from an image link)
- [x] Drag-to-reorder tracklist
- [x] Dedication note on j-card
- [x] Shareable read-only tape links
- [x] `.flip` tape files and standalone player
- [ ] Auto-expiry sweep

## Contributing

Issues and pull requests are welcome. This is a small project built for a specific feeling — keep that in mind when proposing features. If it starts feeling like a streaming companion, it's probably the wrong direction for this repo.

## License

MIT — see [LICENSE](LICENSE) for details.

---

*No Spotify. No Apple Music. No algorithm. Just a tape, for someone, until it's gone.*
