## Inspiration

My cousin is eleven and reads two years behind. Homework arrives as a wall of text, and the browser's "read aloud" is buried three menus deep, reads at one speed, never shows where it is, and cannot be pointed at the paragraph he actually needs.

The barrier is not the reading itself. It is that every tool that could help assumes the reader already knows where to find it, how to set it up, and how to keep up.

## What it does

Aloud is one page that does three things well. Paste text or send a selection from any page with a bookmarklet. It reads the text out with the browser's own voice. While it reads, it tints the current sentence and marks the current word, so the eye has somewhere to land.

Everything that makes reading easier is on the same screen: text size, line spacing, warm paper or night or high-contrast page, speed from 0.6× to 1.6×, and a voice picker that defaults to the page's language.

No account. Nothing is uploaded. The bookmarklet sends the selected text and nothing else.

## How we built it

One HTML file and the Web Speech API. The browser's synthesiser does the speaking; the page splits the text into sentences so it can follow along with `onboundary` events and sequence the sentences one at a time (a single long utterance gets cut off on several systems).

The page state that matters is local: the reader's text size and colour theme survive a reload. The reading itself starts from the top of the current sentence rather than the top of the document, so pausing and resuming is cheap.

## Challenges we ran into

Long text is the enemy. `speechSynthesis` drops a long utterance after a few seconds on some systems. Speaking sentence by sentence fixed both the cut-off and the highlighting: one sentence, one utterance, one boundary stream.

The second problem was the voice list. It loads asynchronously, comes back in an arbitrary order, and starts with whatever the system likes (on this machine that was a Chinese voice reading English). The picker now defaults to the browser's language and keeps the reader's choice.

## Accomplishments that we're proud of

A complete reading aid in a single file, working offline, keyboard-first, with the settings and the follow-along view on one screen. The bookmarklet gets text from any page without an extension.

## What we learned

The settings matter as much as the speech. A reader who needs larger text or wider spacing will not use a tool that makes them set it every time. Small defaults (sentence highlighting on, the page remembering the text size) decide whether it gets used twice.

## What's next for Aloud

- Remember the last text and position between sessions.
- Word-level click: click a word to hear it, then continue from there.
- A dyslexic-friendly font option and a reading ruler.
- Offline voice check: count local voices and explain when a voice needs a download.
- Share a read-only link to a passage; currently the bookmarklet sends text one way.

## Try it out

- Live: https://shiyuzhifei.github.io/aloud/
- Code: https://github.com/shiyuzhifei/aloud
