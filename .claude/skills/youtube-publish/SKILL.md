---
name: youtube-publish
description: Publish a recorded Slidetake deck as a Building Wealth video. Transcribe the recording with Whisper, write the site's video page, and draft the YouTube title, description, tags, thumbnail frame, end screen and info cards. Use when the owner has recorded a deck and asks for the video page, YouTube copy, thumbnail, end screen, cards or "video content".
---

# Publishing a deck as a YouTube video

The owner records a Slidetake deck, uploads it to YouTube, and pastes the
chapter timestamps. This skill turns that into a video page on the site and
everything YouTube Studio asks for. Follow AGENT.md throughout: work in your own
worktree, use a personal tone and ₹ amounts, and hand off with `gh pr create --web`.

## 1. Find the recording

Recordings land in `~/Movies` as `<deck-url-slug> YYYY-MM-DD HH-MM-SS.mp4`.
When there are several, check their lengths with
`ffprobe -v error -show_entries format=duration -of csv=p=0 "<file>"`. Use the
latest one unless the owner names another. Its resolution is 1920×1080.

## 2. Transcribe with Whisper

Use whisper.cpp with the large-v3-turbo model, writing into your scratchpad, not
the repo:

```bash
ffmpeg -y -loglevel error -i "<recording>.mp4" -ar 16000 -ac 1 audio.wav
whisper-cli -m ~/.cache/whisper-cpp/ggml-large-v3-turbo.bin -f audio.wav -l en -otxt -osrt -of <name> -np
```

- The `.txt` gives the story in the owner's words. The `.srt` gives timestamps
  for info cards.
- **Whisper mishears figures, names and form numbers**: "12 baa", "idr refund",
  "shakti brian". Take every number from the deck, never from the transcript.
  For ECharts slides, read the final values from the chart JSON.

## 3. Write the video page

Path: `content/building-wealth/videos/<year>/<deck-url-slug>.md`. Use the same
slug as the deck's live URL, so check the slides list for the exact form, e.g.
`25000`, not `25-000`. Model it on the latest page in that folder.

```yaml
---
title: "<deck title>"
date: "<publish date>"
draft: true            # until the YouTube ID is known
type: "videos"
wealth_tags: [...]     # reuse tags from data/tags.yaml (AGENT.md §2)
summary: "<one or two sentences>"
youtube_id: "<id>"
youtube_url: "https://youtu.be/<id>"
duration: "<m:ss of the recording>"
platform: "YouTube"
covers: <id>           # shared with the deck: add the same line to the deck
---
```

Body sections:

1. **Intro**: two or three sentences in the owner's voice, built on the deck's
   headline numbers.
2. **`### Chapters`**: a `| Time | Chapter |` table of the owner's timestamps,
   word for word.
3. **`### The Numbers`**: one or two small tables of the deck's key figures.
4. **`### Links`**: 🎞️ the slides, 📬 the Digest, related 🎬 videos and 📖 book
   chapters, and 🎬 [Slidetake](https://slidetake.com). Use site-relative paths.
   Only link pages that exist: curl each one on your preview server.

The shared `covers` id makes the video page show "Also as: Slide" and links the
deck back. Preview on your own port (AGENT.md §5). Once the owner gives the
YouTube ID, fill in `youtube_id` and `youtube_url`, set `draft: false`, and check
that the embed iframe loads.

## 4. YouTube copy (reply in chat, ready to paste)

- **Title**: the deck title.
- **Description**:
  - a two-line hook built on the headline number
  - a short paragraph of the story
  - "What's inside" bullets
  - the chapters, one `m:ss Title` per line, first line `0:00`
  - links: 🎞️ slides, the most related 🎬 video and 📬 Digest, as full `https://sakthipriyan.com/...` URLs
  - a one-line disclaimer ("Educational only, not financial advice", plus any
    assumption behind illustrative figures)
  - 4–6 hashtags
- **Tags**: comma-separated, under YouTube's 500-character limit. Put the
  likeliest search terms first.
- After the merge, give the owner the video page URL to add to the description.

## 5. Thumbnail

Grab a frame from the recording rather than screenshotting the deck. The frame
is full HD, in the theme the owner recorded in, has their camera in place, and
has no viewer chrome.

- **Pick the slide.** Choose the one with a few huge numbers or a stark
  contrast, readable at ~320px wide. Dense charts and bubble plots blur into
  mush at that size.
- **Pick the moment.** Find when the slide starts in the chapters. Grab frames
  across its span and compare them, and pick one after every fragment has
  revealed. Early frames miss cards, and frames at slide changes catch the pan.
  ```bash
  for t in 60 75 90 98; do ffmpeg -y -loglevel error -ss $t -i "<recording>.mp4" -frames:v 1 f$t.png; done
  ```
- Save the pick as `~/Movies/<short-name>-thumbnail-1080p.png` and send it to the
  owner. Suggest a 2–4 word overlay that adds a hook rather than repeating the
  title.

## 6. End screen and info cards

Get the candidate videos and their `youtube_url` from
`content/building-wealth/videos/`. Link only the owner's existing videos.

- **End screen**: the last 20 seconds, which sit on the "Found this useful? 🙂"
  slide. Use two videos and a Subscribe button:
  - the closest follow-on, usually the one the takeaways point to
  - a second related video

  Tell the owner to keep the elements clear of the camera, which changes size
  in the outro.
- **Info cards**: up to 5, as a table of time, video, teaser text (a few words)
  and what's being said at that moment. Time each card from the `.srt` to the
  sentence that sets up the linked video. Space them a few minutes apart where
  possible, and flag any pair under a minute apart.
- Mention a playlist card as an option if a fitting playlist exists.

## 7. Hand off

- If the theme was bumped, run `hugo mod tidy`, so that `go.sum` keeps only the
  pinned version.
- Commit the deck, the video page and any `go.mod`/`go.sum` change together.
- Hand off as in AGENT.md §6: push, then `gh pr create --web`. The owner times
  the merge so the site is live before the video's scheduled release.
- After the merge, stop your Hugo server and offer the syndication posts from
  AGENT.md §6.

## Privacy

Bank statements, advices and trade confirmations the owner pastes are for
checking figures. Never put account numbers, reference IDs or totals that would
reveal a remittance amount on the page, in the deck or in the YouTube copy.
