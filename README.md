# TrackBlastr

**A promotion baseline for musicians and indie labels, run by your own AI agent.**

TrackBlastr is a [Muse skill](SKILL.md) that turns an AI agent into a small, honest street team for your music. It keeps your released tracks in circulation — the right link, in the right place, at a sane pace, with you approving the work.

Think of it like a street team hanging flyers, or a small engine that keeps things moving a little bit and keeps raising awareness while you get back to making music.

## What it does

1. **The Library** — your whole catalog in one structured file: every track, every working link. Include whichever platforms you want to promote — YouTube and Spotify are the easiest to start with, then Apple Music, Deezer, SoundCloud, Bandcamp, all of them. Different audiences live in different places; a full link set lets your agent match the link to the room, and lets you find out where your audience actually is. You share from it whenever you want; your agent always has the right link for the right moment.
2. **Credentials, taught safely** — a built-in sub-skill that teaches you how to give your agent access to *your own* accounts the right way. Secrets live in your secure storage only. Nothing secret ever goes in a repo — this one included.
3. **The Schedule** — a per-platform posting rhythm designed to stay inside each platform's rules. V1 covers **X, Bluesky, Tumblr, and LinkedIn**. No API connection yet — your agent prepares the work and assists you; you approve queues before anything posts. The rails stay the same when connectors arrive.
4. **Recommendations** — on a schedule you set, your agent watches for people publicly *asking* for music and answers with one track of yours that genuinely fits the ask. Invited, fitted, capped, logged — the opposite of spam.
5. **Reporting** — everything gets logged, and you get a plain weekly report of what your street team actually did and what people actually responded to.

## What it is not

Not a cure-all. Not a spam cannon. Not a promise of fame, charts, or playlisting. It's a baseline: steady, honest promotion that keeps working while you're in the studio, on stage, or at your day job.

## Getting started

1. Give your agent this repo and ask it to walk you through the TrackBlastr setup. It will:
   - build your track library with you (links harvested from your distributor and platform pages, every one verified — agents using this skill are instructed to never invent a link),
   - teach you the credential safety basics,
   - configure your platforms and cadence,
   - agree an approval rule and a reporting cadence with you.
2. Look in `examples/` to see a finished library: the complete **Edged Out Records** catalog — 291 tracks, real links — ships as the worked example.
3. Templates live in `templates/`. The full operating instructions your agent follows live in `SKILL.md`, with deeper references in `references/`.

## Why it's free

Independent artists are about to split into two groups: the ones whose marketing quietly runs around the clock, and the ones still doing everything by hand at 1 a.m. The people using AI to make the music itself will figure out agent-run promotion soon enough. The people making music the slow, human way should have it too. That's the whole idea.

If TrackBlastr genuinely earns its keep for you — saves you real hours, lands you listeners you can point to — it's free and MIT licensed, and tips are how it stays maintained:

**Tip the creator: CashApp $mattske1**

## License & credit

MIT — see [LICENSE](LICENSE). Use it, fork it, build on it.

Copyright 2026 Edged Out Records • Liberty Rose Studios LLC • Koryuai • Written by Mattske & Franz.
