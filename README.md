# Aloud

Read any text at your own pace: paste it, or send a selection from another page with a bookmarklet.

**Live:** https://shiyuzhifei.github.io/aloud/

## Why

Reading support should not be buried in settings. A learner who needs larger text, slower speech or a highlighted line should get all of it on one screen, without an account.

## What it does

- Reads pasted text aloud with the browser's own speech synthesis.
- Follows along: current sentence tinted, current word marked, page scrolls with it.
- One-screen reading controls: text size, letter spacing, warm paper / night / high contrast, speed 0.6× to 1.6×, voice picker that defaults to the page language.
- A bookmarklet that sends selected text from any page into the reader.
- Keyboard first: Space to read or pause, Escape to stop.

## How it works

Single HTML file, no dependencies. Text is split into sentences, each spoken as its own utterance; `onboundary` events drive the word highlight, and `onend` on each sentence chains the next. Speaking one sentence at a time avoids the long-utterance cut-off several engines have, and makes pause/resume resume from the current sentence.

## Files

```
index.html   the whole app
STORY.md     the submitted story
```

## Limits

- Voice availability depends on browser and OS; some voices are downloaded on first use.
- Scanned pages need OCR first.
- The bookmarklet sends only the selection to the reader's URL fragment; nothing else from the page.

## Disclosure

Built 17-18 December 2026 for AccessED Hacks, with an AI coding agent as pair programmer. No template, no starter repository.
