# golden ear

can you actually hear the difference between audio qualities, or are you lying to yourself?

an audiophile hearing test. listen to two versions of the same track at different bitrates and pick which one sounds better. rounds get progressively harder.

## setup

drop your lossless audio files into `static/audio/` and encode them at different bitrates:

```sh
ffmpeg -i source.flac -b:a 128k static/audio/track1-128.mp3
ffmpeg -i source.flac -b:a 320k static/audio/track1-320.mp3
```

then configure the rounds in `src/routes/+page.svelte`.

## dev

```sh
bun install
bun dev
```

## stack

sveltekit, tailwind v4, overused grotesk + instrument serif, canvas for share images
