# Video kit — cards for the final cut

Four full-screen cards and a teleprompter for the 88-second cut. They use the
site's own fonts and palette, so the video and the product look like one artifact.

## Open

```bash
open docs/video-kit/index.html
open docs/video-kit/teleprompter.html
```

Or drag the files into Chrome.

- `index.html` — the four cards (hook, proof, diagram, closing).
- `teleprompter.html` — Vietnamese or English narration with timecodes, the
  other language as a subtitle, and a per-segment timer. Press `L` to switch.

## Keys

| Key | Action |
|---|---|
| `→` / `Space` | Next card |
| `←` | Previous card |
| `1`–`4` | Jump to a card |
| `L` | Teleprompter: switch English/Vietnamese narration |
| `F` | Fullscreen |
| `H` | Show/hide the hint |

The hint fades out by itself after 1.8 seconds, so a clean recording does not
need any extra clicks. The thin gold bar at the bottom is the progress bar; it
is part of the design.

## Cards

1. **Hook** — `0 hotel requests before Allow`
2. **Proof** — `12/12`, `0`, `35`, `67`, `13/13`, `10/10`
3. **Diagram** — publish → check → run locally
4. **Closing** — keyless demo URL and MIT

## Record

- Chrome window at 1600×900 or 1920×1080, 30 fps.
- Press `F`, then record the window with QuickTime or OBS.
- Record each card for 2–8 seconds; cut in the editor.
- Keep the product footage separate; do not put the cards over the consent
  card or the receipt.
- The narration and exact timing are in
  [`../FINAL-VIDEO-AND-SUBMIT.md`](../FINAL-VIDEO-AND-SUBMIT.md) §3.2.

## Notes

- The cards load fonts from `../../site/fonts/`; keep the `docs/video-kit/`
  folder inside the repo.
- No network is needed. No external images, no tracking, no QR service.
- If a font fails to load, the fallback is the system sans/serif; the layout
  still holds.
- Do not add a fake QR code. The URL is readable and the link is in the
  description.
