# Trip Relay final video — English narrator brief

For the entrant who records the final English demo (screen + voice). The narrator must be
listed on the Devpost team **before** their voice is used in the submission.
Do not use a synthetic voice.

Status: the product is frozen and the final story copy is ready. The only
remaining artifact is the final video.

## Goal

Record a **60–90 second** screen demo with **the entrant's own English
narration**. The video must show a real browser, the consent boundary, the
receipt, and the `⚠ MOCK LLM` badge. No AI voice, no slides-only video, no fake
live model call.

The video is for the **Open Agentic Web Challenge**. The rules require:

- under 2 minutes;
- browser footage of the working project;
- the entrant explaining the project in their own voice;
- public on YouTube, with the link on the Devpost submission.

## What is already prepared

- Click-by-click recording guide: ask the team for the private recording guide;
  it is not in this public repo.
- Seven-segment teleprompter: [`video-kit/teleprompter.html`](video-kit/teleprompter.html).
  Press **L** for English narration, **Space** for the segment timer.
- English subtitles: [`final-video-90s-en.srt`](final-video-90s-en.srt).
- Optional Vietnamese subtitles: [`final-video-90s-vi.srt`](final-video-90s-vi.srt).
- Thumbnail: [`youtube-thumbnail.png`](youtube-thumbnail.png) (1280×720).
- Hosted pair:
  - Airline: <https://pham-canh.github.io/trip-relay/>
  - Hotel: <https://pham-canh.github.io./> — **keep the trailing dot**.

## Before recording

- Use a clean Chrome profile at **1600×900** or **1920×1080**, 30 fps.
- Browser zoom **100%**; hide the bookmarks bar, extensions, and notifications.
- Close personal tabs, mail, chat, password managers, and anything with a key.
- Test the mic for 10 seconds: no clipping, no fan noise, quiet room.
- Open the airline and the hotel. Put the teleprompter on a phone or second
  screen; do not show it in the recording.
- Record the browser window only, not the full desktop.
- Use the **keyless demo**: **Ask Skyline → Try the scripted demo (no key)**.
- Keep the **⚠ MOCK LLM — no real model** badge visible. Do not hide it.
- Never type an API key on camera. Never show a real email or account.
- Use the fictional passenger **Alex Nguyen / alex@example.com**.

## Click path

1. Airline hero. Scroll slowly to **Available flights**. No clicks.
2. Pick a flight, keep the demo passenger, press **Book trip (demo)**. Show the
   `SKY-…` reference.
3. Open **Ask Skyline**. Ask: *“Ask Harbor Hotel which rooms are free this
   weekend.”*
4. The consent card appears. Point at the **origin**, the **purpose**, and the
   **exact request**. Do **not** press Allow yet. Hold two seconds.
5. Press **Decline**. Open **Receipt** and show that there is **no
   `Peer loaded`** row. Hold two seconds for the `0 hotel requests` overlay.
6. Ask again. Press **Allow**. Let the hotel answer appear.
7. In **Receipt**, press **Verify chain**. Show the boundary events. Download
   the JSON, reload the page, and verify again.
8. Cut to the hotel page for 4–5 seconds, then the closing card.

Do not record a real booking, payment, or a live provider call.

## English narration and timing

The same lines are in the teleprompter (press **L**). Speak clearly at a
normal demo pace; the picture has small pauses. Target **85–88 seconds**. If
you run long, trim the optional phrases listed below before cutting picture.

| Time | Picture | English narration |
|---|---|---|
| 0:00–0:13 | Airline hero, slow scroll to **Available flights** | “Booking a flight and a hotel means two websites. The airline sells the flight; the hotel describes the room. Neither can answer my real question, and the handoff is invisible.” |
| 0:13–0:24 | Pick a flight, show **Your trip**, press **Book trip (demo)**, point to `SKY-…` | “This is Skyline Air. I'll pick a flight, use the demo passenger, and book it. The SKY reference is the confirmation.” |
| 0:24–0:39 | **Ask Skyline**, ask about Harbor Hotel; consent card shows origin and request | “Now I'll ask Harbor Hotel about a room. Before anything leaves this page, the consent card shows the exact origin, purpose, and request. Until I press Allow, the hotel receives zero requests.” |
| 0:39–0:51 | **Decline**, receipt with no peer fetch; ask again, **Allow**, hotel answer | “Decline, and the hotel is never contacted. The receipt records the refusal, with no peer fetch. Ask again and Allow: the browser fetches only the hotel's public network and runs it locally.” |
| 0:51–1:05 | **Receipt**: verify, events, download, reload, verify again | “The badge says MOCK LLM. This is a scripted demo. Every boundary event goes into the Privacy receipt. I can verify the chain, inspect consent and the fetch, download the JSON, and reload without losing it.” |
| 1:05–1:18 | Hotel page, or receipt plus a diagram | “The hotel publishes data, not an agent server. The caller's browser enforces consent and keeps the key local: one question across two businesses, with a visible boundary, a receipt, and a data-loss check.” |
| 1:18–1:28 | Closing card: URLs, repo, MIT | “Try the keyless demo at pham-canh.github.io/trip-relay. The hotel is at pham-canh.github.io. Source is on GitHub. MIT licensed.” |

Target **85–88 seconds** after edit; 201 words. Never exceed **90 seconds**.

## Cards

Open `docs/video-kit/index.html` in Chrome.

| Key | Action |
|---|---|
| `F` | Fullscreen |
| `→` / `Space` | Next card |
| `←` | Previous card |
| `1`–`4` | Jump to hook / proof / diagram / closing |

Record each card for 2–8 seconds. Keep the cards off the consent card and the
receipt; those must be the real product.

## Recording and edit

- Record the **browser window only**, not the whole desktop.
- QuickTime: **File → New Screen Recording**. OBS: 30 fps, browser window source.
- Record narration separately if possible; clap once for sync, or use the
  teleprompter timer as a guide.
- Cut to **85–90 seconds**. Burn the English subtitles only if the audio is hard
  to follow; English narration already satisfies the language rule.
- Normalize voice around **−16 LUFS**. No copyrighted music. A very low bed is
  optional; silence is fine.
- Export **H.264 + AAC**, 1600×900 or 1920×1080, 30 fps.
- Watch once with sound and once muted. The story must still read.

## Deliver

- File: `trip-relay-final-88s-en.mp4`.
- Also keep the separate audio and the editor project.
- Upload the MP4 to Drive/Dropbox and send the link to Phạm Cảnh.
- **Do not commit the video to the repo.** The repo is for source, not media.
- Do not publish until Phạm Cảnh has watched it once.

## YouTube upload

- Visibility: **Unlisted** first for review, then **Public**.
- Audience: **Not made for kids**.
- Title:

```text
Trip Relay — 0 hotel requests before Allow | Open Agentic Web Challenge
```

- Description:

```text
Zero hotel requests before you press Allow. Two agentic travel sites, one visible consent boundary.

Skyline Air books a flight. Its assistant can ask Harbor Hotel — a different browser origin — but only after you see the origin, the purpose, and the exact request. Decline and the hotel is never contacted. Allow and the hotel's public network runs in your browser.

Live demo: https://pham-canh.github.io/trip-relay/
No key? Press "Try the scripted demo" to see the real consent card and Privacy receipt.
Hotel (deliberate trailing-dot origin): https://pham-canh.github.io./
Source: https://github.com/pham-canh/trip-relay
Protocol: https://github.com/pham-canh/trip-relay/blob/main/PROTOCOL.md

Recording note: this demo uses a scripted OpenAI-compatible endpoint so the handoff is reproducible; the assistant badge says "MOCK LLM — no real model" throughout. The same page accepts Mozilla Otari or any compatible router with a key. The manual booking paths work without a key. The repository has 35 unit tests, 67 local browser checks, 13 hosted consent/receipt checks, 10 hosted demo checks, and a 12/12 hostile-peer benchmark.

Built for the Open Agentic Web Challenge. MIT licensed.
```

- Tags:

```text
agentic web, AI agents, consent, Mozilla Otari, Neuro SAN, cross-origin, privacy, travel demo, open agentic web challenge, JavaScript
```

- Thumbnail: `docs/youtube-thumbnail.png`.
- Send the public watch link to Phạm Cảnh.

## Final check

- [ ] 60–90 seconds, under 2:00.
- [ ] Real browser footage of both sites.
- [ ] The narrator's own English voice, no AI voice; narrator is on the Devpost team.
- [ ] `0 hotel requests` before **Allow** is visible.
- [ ] `⚠ MOCK LLM` badge is visible.
- [ ] Receipt shows `Chain verified` and the consent/fetch events.
- [ ] No key, real email, or personal tab on screen.
- [ ] YouTube title, description, thumbnail, and **Public** visibility.
- [ ] Link sent to Phạm Cảnh and pasted into the Devpost video field.

## Do not

- Use an AI voice or read a synthetic track.
- Claim a live Otari call when using the keyless demo.
- Show an API key, a real email, or personal information.
- Record a real booking or payment.
- Exceed 2 minutes.
- Use copyrighted music or trademarks without permission.

## Deadline

- Voice sample: **8 December 2026**
- Draft for review: **12 December 2026**
- Final public cut: **15 December 2026**
- Devpost deadline: **11 January 2027, 16:00 UTC**
