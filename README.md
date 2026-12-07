# Command Centre

My personal weekly planner. I built it because I'm juggling a master's, work and everything else, and every planner I tried either wanted me to type in every little thing or made me feel like I'd failed the whole week the moment I missed one study session.

So I made my own. You tell it what's going on, by typing, talking or dropping in a file, and it works out what matters most, finds time for it, and moves things around when life gets in the way.

It runs as a web app installed on my iPhone's home screen, so there was no Mac, no App Store and no developer fee involved.

## What it does

**Plans for you, not just with you**
- Just say it: *"essay due Friday, shift Saturday 9 to 5, gym Monday, Wednesday and Friday at 7"* and it all lands in the right place.
- Every task gets an importance rating (Critical, High, Normal or Low) with a short reason, and the rating goes up as a deadline gets closer.
- For anything with a deadline it estimates the effort and books work blocks into my free time. Important work goes earlier and finishes a day early.
- If I miss a session, it moves it to the next free slot instead of letting it rot. Critical work can bump less important work out of the way.

**Reads my files**
- Upload an Excel timetable, a Word plan, a PDF, a CSV or even a photo of a timetable, and it pulls out every date and time.
- Tables and headings are read exactly as written, including all the "what to do" details and tick-box checklists.
- I review everything before it's added, and it warns me if a document's days and dates don't match.

**Shows me the task at hand**
- Today is a full timeline from 7:00 to 23:00 with a live "now" line. I tap an empty time to add something there, or drag a block to move it.
- Tapping any block shows the full instructions, not just a title.
- The top card always shows what's on now or next, with the details right there.

**Keeps me on track**
- Real phone notifications through [ntfy](https://ntfy.sh), even when the app is closed, and they escalate with importance. A low-priority task gets one nudge. A critical one gets a heads-up the night before, reminders as it gets close, and follow-ups if I haven't started.
- An optional 8:00 morning plan.
- A daily brief that tells me the one thing that matters most today, and can read it out loud.
- Progress rings, streaks and an 8-week history. Rescheduled-and-still-done counts as a win.

**Feels like a real app**
- iOS-style design that follows light and dark mode.
- Swipe right to finish, swipe left for later, drag blocks on the timeline.
- Spring animations, confetti for big wins, and it works offline.

## How it's built

No framework and no backend: one HTML file, plain JavaScript, and the phone does the rest.

| Part | What I used |
| --- | --- |
| App shell | HTML, CSS and vanilla JavaScript, installed as a PWA (manifest + service worker) |
| Hosting | GitHub Pages |
| Storage | `localStorage` on the device. My data never leaves my phone except to reach the AI |
| AI brain | Google Gemini API (free tier) or the Claude API, called straight from the browser, turning plain English into structured actions |
| Voice | Records a WAV clip in the browser and sends it to Gemini, which hears it directly |
| File reading | [SheetJS](https://sheetjs.com) for spreadsheets, [mammoth.js](https://github.com/mwilliamson/mammoth.js) for Word, and the AI for PDFs and photos |
| Animation | [GSAP](https://gsap.com) and [canvas-confetti](https://github.com/catdad/canvas-confetti) |
| Notifications | [ntfy](https://ntfy.sh) scheduled messages, which can be updated or cancelled when plans change |
| Font | Plus Jakarta Sans |

The scheduler is my own: it finds free slots around fixed commitments, splits big tasks into chunks, spreads work towards the deadline, and replans when something is missed or a more important task needs the time.

## Running it yourself

1. Fork this repo and turn on **Settings → Pages → Deploy from a branch → main / root**.
2. Open your `https://<username>.github.io/<repo>/` link in Safari on your iPhone, tap **Share → Add to Home Screen**.
3. In the app, go to **Progress → AI brain**, choose Gemini, and paste a free key from [Google AI Studio](https://aistudio.google.com/apikey). Your key stays on your device and never touches this repo.
4. Optional: **Progress → Phone reminders** to hook up notifications through the ntfy app.

It works without an AI key too. It just falls back to simpler rule-based understanding.

## A note on privacy

Everything is stored locally on the device. Nothing goes to a server of mine, because there isn't one. What you type or say is sent to Google or Anthropic for the AI to understand it, and on Gemini's free tier Google may use that to improve its products. Reminder text goes through ntfy under a random private channel name.

## What's next

- Syncing between my phone and laptop
- Smarter weekly reviews
- Pulling in my university timetable automatically

Built by me, for me. If it helps you too, go for it.
