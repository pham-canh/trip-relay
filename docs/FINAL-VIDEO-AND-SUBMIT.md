# Final video + final submission — runbook

Cập nhật: **05/12/2026**. Đây là file duy nhất để chạy chặng cuối.
Chi tiết gốc vẫn nằm ở [`SUBMIT.md`](SUBMIT.md), [`DEVPOST-EDIT.md`](DEVPOST-EDIT.md),
[`VIDEO-REVIEW.md`](VIDEO-REVIEW.md), [`YOUTUBE.md`](YOUTUBE.md).

## 0. Trạng thái hiện tại

Đã xong:

- Form Devpost đã nộp. Deadline: **11/01/2027, 16:00 UTC** (23:00 VN).
- Repo public, MIT, `main` sạch.
- 35/35 unit test; DLP 12/12 attack + 4/4 control; browser 67/67 local;
  13/13 hosted; 10/10 keyless demo — tất cả re-run **30/11/2026**.
- Video 1:46 public, giọng entrant, English subtitles burned in.
- Bản silent 88s đã dựng xong từ browser thật: 1600×900, 30 fps, đúng 88.0s;
  có overlay `0 hotel requests before Allow`, consent, Decline/Allow, receipt
  verify/download/reload, hotel page và closing card. Dùng làm reference/fallback.
- Người dẫn tiếng Anh quay **screen + voice** trên live pair theo brief và guide
  riêng; editor cắt pause, thêm hook/closing card và phụ đề.

**Chốt 30/11:** sản phẩm đã đóng băng. Bản tiếng Anh 88s do người dẫn mới
(entrant trên Devpost) thực hiện; không sửa code trừ khi video phát hiện lỗi
thật.

Còn lại, theo thứ tự ưu tiên:

1. **Video:** đã chốt **hướng A — bản 88s**. Người dẫn tiếng Anh (entrant trên
   Devpost) quay **screen + voice** trên live pair theo
   [`VIDEO-BRIEF-EN.md`](VIDEO-BRIEF-EN.md) và guide riêng; editor cắt pause,
   thêm hook/closing card và phụ đề. Bản silent 88s là fallback. Bản 1:46 vẫn
   public làm fallback cho đến khi bản mới được review.
2. **Devpost story:** đang là bản cũ — 14 test, 16 browser check, tagline cũ,
   5 ảnh cũ, tags sai. Đây là việc **bắt buộc**, kể cả khi giữ video cũ.
3. **YouTube thumbnail:** chưa thay; hiện là một frame có developer panel.
4. **GitHub social preview:** chưa upload.
5. **Update post:** chưa đăng.
6. **Revoke PAT/Otari key** đã dùng trong lúc phát triển.

### Nếu chỉ có 45 phút (không quay lại video)

1. YouTube Studio → đổi title sang `Trip Relay — 0 hotel requests before Allow | Open Agentic Web Challenge`, cập nhật description theo `docs/YOUTUBE.md`, thay thumbnail bằng `docs/youtube-thumbnail.png`.
2. Devpost → **Edit project**: tagline, hook + 2 bullet, 4 section mới,
   số 35/67/13/10/12, Built With tags, 7 ảnh.
3. Devpost → **Edit submission**: kiểm tra video URL, repo URL, Otari email.
4. Post **Update** (sau khi story đã current).
5. GitHub → **Settings → Social preview** → upload `docs/social-preview.png`.
6. Revoke GitHub PAT và Otari key.

Nếu có thêm 2–3 giờ: làm §3 (quay 90s) trước, rồi mới làm 1–6.

## 1. Luật cần nhớ

- Video **dưới 2 phút**; judges không bắt buộc xem quá 2 phút.
- Phải có **cảnh chạy trong browser**.
- Phải có **entrant giải thích**, không AI voice.
- Video phải **public trên YouTube**, có link trên form.
- Nếu không phải tiếng Anh: phải có **English translation** của video, text
  description, testing instructions và các materials khác. Bản hiện tại có
  English subs burned in + transcript link → đáp ứng.
- Không dùng nhạc/trademark có bản quyền nếu không có phép.
- Cần **1+ screenshot**.

## 2. Chọn hướng video

| Hướng | Khi nào | Ưu | Nhược |
|---|---|---|---|
| **A. Quay lại 90s** | Có 2–3 giờ, muốn điểm presentation cao | Sửa số liệu, bỏ shot xấu, có proof card | Cần quay + edit + upload lại |
| **B. Giữ 1:46** | Cần chốt nhanh trong 45 phút | Video đã hợp lệ, không rủi ro | Còn câu “14 tests”; shot JSON xấu |

Khuyến nghị: **A** nếu còn thời gian; **B** nếu muốn chốt nhanh.
**Đã chốt A:** người dẫn tiếng Anh quay bản 88s. Giữ B làm fallback.
Dù chọn hướng nào, **sửa Devpost story là bắt buộc** vì story đang cũ hơn repo.

## 3. Hướng A — quay lại 90s

### 3.1. Chuẩn bị

- Chrome profile sạch, **1600×900** hoặc **1920×1080**, 30 fps, zoom 100%.
- Tắt bookmark bar, extension, notification; ẩn desktop.
- Mic: test 10 giây, không clipping; phòng yên tĩnh.
- Mở sẵn:
  - Airline: <https://pham-canh.github.io/trip-relay/>
  - Hotel: <https://pham-canh.github.io./> (giữ dấu chấm)
  - GitHub repo (tab phụ, chỉ dùng nếu cần).
- Dùng **keyless demo**: `Ask Skyline` → `Try the scripted demo (no key)`.
  Badge `⚠ MOCK LLM` phải hiện; **đừng che**.
- Editor chuẩn bị 4 card từ `docs/video-kit/index.html` (xem
  `docs/video-kit/README.md`). Đây là 4 card HTML full-screen, đã dùng đúng
  palette kem/navy/gold và font của site; bấm `F` để fullscreen, `←/→` để đổi card.
  Nếu muốn tự làm bằng Keynote/Canva/Figma thì vẫn được.
- Teleprompter `docs/video-kit/teleprompter.html`: mở trên điện thoại hoặc màn
  hình phụ khi người dẫn thu; **không để trong khung quay**. Bấm `Space` để
  chạy/dừng timer; bấm `L` để đổi VI/EN.
- Nếu **người dẫn quay bằng tiếng Anh**, giao [`VIDEO-BRIEF-EN.md`](VIDEO-BRIEF-EN.md):
  brief đó khớp 7 đoạn của kit, có click path, lời thoại, export và upload.
- Không dùng nhạc có bản quyền. Nếu cần nhạc, dùng track có license rõ và ghi credit.

### 3.2. Shot list + lời thoại

| Time | Trên màn hình | Lời thoại tiếng Việt |
|---|---|---|
| 0:00–0:13 | Airline hero, cuộn chậm xuống **Available flights** | Đặt vé máy bay và khách sạn là hai website. Hãng bay bán chuyến bay; khách sạn mô tả phòng. Cả hai đều không trả lời được câu hỏi thật của tôi, và bước chuyển tiếp vô hình. |
| 0:13–0:24 | Chọn flight, **Your trip**, **Book trip (demo)**, mã `SKY-…` | Đây là Skyline Air. Tôi chọn chuyến bay, dùng hành khách demo, và đặt vé. Mã SKY là xác nhận. |
| 0:24–0:39 | **Ask Skyline** → hỏi hotel → consent card; chỉ vào origin và request | Giờ tôi hỏi Harbor Hotel về một phòng. Trước khi bất cứ thứ gì rời trang, thẻ đồng ý hiện rõ origin, mục đích và yêu cầu. Cho đến khi tôi bấm Allow, khách sạn nhận zero request. |
| 0:39–0:51 | **Decline** → Receipt (không có `Peer loaded`) → hỏi lại → **Allow** → câu trả lời hotel | Decline, và khách sạn không hề được liên hệ. Biên nhận ghi lại lần từ chối, không có peer fetch. Hỏi lại và Allow: trình duyệt chỉ tải network công khai của khách sạn và chạy nó cục bộ. |
| 0:51–1:05 | Receipt: **Verify chain**, event, **Download JSON**, reload, verify lại | Huy hiệu ghi MOCK LLM. Đây là demo kịch bản. Mọi sự kiện ranh giới đều vào Privacy receipt. Tôi có thể xác minh chain, xem consent và fetch, tải JSON, và reload mà không mất. |
| 1:05–1:18 | Hotel page 4–5 giây, hoặc receipt + diagram | Khách sạn công bố dữ liệu, không phải agent server. Trình duyệt của người gọi thực thi consent và giữ khóa cục bộ: một câu hỏi xuyên hai doanh nghiệp, với ranh giới hiển thị, biên nhận, và kiểm tra mất dữ liệu. |
| 1:18–1:28 | Closing card: URL airline, URL hotel (giữ dấu chấm), repo, MIT | Thử demo không cần khóa tại pham-canh.github.io/trip-relay. Khách sạn ở pham-canh.github.io. Source trên GitHub. Giấy phép MIT. |

Bảng trên là lời thoại **tiếng Việt**. Bản **tiếng Anh cho người dẫn** nằm trong
[`VIDEO-BRIEF-EN.md`](VIDEO-BRIEF-EN.md), cùng 7 đoạn và timing; teleprompter
bấm `L` để hiện bản tiếng Anh.

Phụ đề tiếng Anh: dùng [`final-video-90s-en.srt`](final-video-90s-en.srt).
Phụ đề tiếng Việt (optional): [`final-video-90s-vi.srt`](final-video-90s-vi.srt).
Timing trong SRT là theo shot list này; **retime theo giọng thật** nếu lệch.

### 3.3. Quay

Cách chính: người dẫn quay **screen + voice** một take liên tục trên live pair,
theo click path trong guide. Đây là picture cuối; silent cut chỉ là fallback.

1. Đặt script trên điện thoại hoặc màn hình phụ, ngoài khung quay.
2. Quay **browser window + mic** bằng QuickTime hoặc OBS, 30 fps,
   1600×900 hoặc 1920×1080.
3. Quay **2 take**, mỗi take **88–95 giây**; để 1 giây pause sau mỗi click.
4. Gửi raw MP4/MOV; editor cắt pause, thêm hook/closing card và phụ đề.

Fallback: nếu không quay được screen+voice, dùng silent cut 88s và thu voice
riêng rồi sync.

Lưu ý khi quay:

- Consent card: editor zoom/crop để card chiếm phần lớn frame; đừng để chat trống.
- Decline: phải thấy receipt không có `Peer loaded`; editor thêm overlay `0 requests`.
- Receipt: thấy rõ `Chain verified`, 5 event, reload restore.
- Không quay terminal/JSON thô; dùng proof card.
- Không che badge `⚠ MOCK LLM`.
- Không nói “live Otari call” nếu chưa thật sự gọi.

### 3.4. Edit

- Cắt còn **85–90 giây**; tuyệt đối không quá 2:00.
- Burn English subs từ `final-video-90s-en.srt`; retime theo voice.
- Overlay `0 hotel requests` ở đoạn Decline và `Chain verified` ở receipt.
- Normalize voice khoảng **-16 LUFS**; nhạc nền rất nhỏ hoặc không có.
- Export **H.264 + AAC**, 1600×900 hoặc 1920×1080, 30 fps.
- Xem một lần có tiếng, một lần tắt tiếng: phụ đề phải tự kể được câu chuyện.

### 3.5. YouTube upload

- Title: `Trip Relay — 0 hotel requests before Allow | Open Agentic Web Challenge`
- Description: dùng block dưới đây.
- Tags: giữ như [`YOUTUBE.md`](YOUTUBE.md).
- Thumbnail: `docs/youtube-thumbnail.png` (1280×720).
- Visibility: **Public**; **Not made for kids**.
- Đợi HD xử lý xong; mở link trong private window để kiểm tra.
- Copy URL, cập nhật `docs/DEVPOST.md` và form Devpost.

Description block (bản tiếng Việt cũ). Nếu dùng bản tiếng Anh, dùng block trong
[`VIDEO-BRIEF-EN.md`](VIDEO-BRIEF-EN.md) và bỏ dòng “Language: Vietnamese…”.

```text
Zero hotel requests before you press Allow. Two agentic travel sites, one visible consent boundary.

Skyline Air books a flight. Its assistant can ask Harbor Hotel — a different browser origin — but only after you see the origin, the purpose, and the exact request. Decline and the hotel is never contacted. Allow and the hotel's public network runs in your browser.

Live demo: https://pham-canh.github.io/trip-relay/
No key? Press "Try the scripted demo" to see the real consent card and Privacy receipt.
Hotel (deliberate trailing-dot origin): https://pham-canh.github.io./
Source: https://github.com/pham-canh/trip-relay
Protocol: https://github.com/pham-canh/trip-relay/blob/main/PROTOCOL.md

Chapters:
0:00 Two websites
0:13 Book a flight
0:24 The consent card
0:39 Decline / Allow
0:51 The receipt
1:05 Data, not a server
1:18 Try it

Recording note: the demo uses a scripted OpenAI-compatible endpoint so the handoff is reproducible; the assistant badge says "MOCK LLM — no real model" throughout. The same page accepts Mozilla Otari or any compatible router with a key. The manual booking paths work without a key. The repository has 35 unit tests, 67 local browser checks, 13 hosted consent/receipt checks, 10 hosted demo checks, and a 12/12 hostile-peer benchmark.

Language: Vietnamese narration by the entrant, with English captions burned into the picture. English transcript: https://github.com/pham-canh/trip-relay/blob/main/docs/VIDEO-TRANSCRIPT.md

Built for the Open Agentic Web Challenge. MIT licensed.
```

## 4. Hướng B — giữ video 1:46

- Giữ nguyên URL <https://youtu.be/lDLHXmqXv6I>.
- Đổi **YouTube title** từ bản cũ “Trip Relay — consent-gated agent handoff…”
  sang: `Trip Relay — 0 hotel requests before Allow | Open Agentic Web Challenge`.
- Cập nhật description theo [`YOUTUBE.md`](YOUTUBE.md) nếu đang là bản cũ;
  giữ câu minh bạch “fourteen tests” là historical.
- Thay thumbnail bằng `docs/youtube-thumbnail.png`.
- Trong Devpost story, giữ câu minh bạch: video quay trước benchmark nên nói
  “fourteen tests”; repo hiện có 35. Câu này đã có trong `docs/DEVPOST.md`.
- Tập trung toàn bộ thời gian còn lại vào mục 5 (Devpost story).

## 5. Devpost final edit — thứ tự bắt buộc

Dùng [`DEVPOST-EDIT.md`](DEVPOST-EDIT.md). Thứ tự:

1. **Tagline** → “Two agentic travel sites, one visible boundary. Zero hotel
   requests before you press Allow.”
2. **What it does** → thêm hook `Before you press Allow, the hotel receives zero
   requests.` và 2 bullet Privacy receipt + Keyless demo.
3. Thêm 4 section: **Why this needs agents**, **Two signals to check**,
   **Bring your own key**, **Community contribution**.
4. Thay block **How it maps to the judging criteria** bằng bản 5 tiêu chí mới;
   thêm dòng **Judge guide**.
5. **How we built it** → thay bullet “14 node:test…” bằng bullet “35 node:test…”.
6. **Verification status** → thay 2 bullet Protocol/Hosted bằng bản 28/11.
7. **Accomplishments** → thay bullet “14 unit tests…” bằng bản 35 test + DLP;
   thêm Privacy receipt + keyless demo.
8. **Built With** → dùng đúng danh sách:
   `css`, `github`, `html`, `javascript`, `mozilla otari`, `neuro san`,
   `node.js`, `playwright`, `github actions`, `indexeddb`.
9. **Gallery** → 7 ảnh, đúng thứ tự:
   `airline-hero`, `hotel_hero`, `airline-booking`, `consent`,
   `assistant-answer`, `privacy-receipt`, `hotel-mobile`.
10. **Demo video field** → URL mới nếu quay lại; URL cũ nếu giữ.
11. Nếu video mới: sửa 4 chỗ cho khớp — câu “The 1:46 demo…” trong **What it
    does**, section **Demo video** trong `docs/DEVPOST.md`, mục **Published**
    trong `docs/YOUTUBE.md`, và bảng transcript trong `docs/VIDEO-TRANSCRIPT.md`.
12. Save, mở page bằng private window, kiểm tra từng mục.

Lưu ý:

- Devpost **không render backticks**. Copy text đã render từ GitHub, hoặc bỏ
  backticks / dùng code formatting của Devpost.
- **Không dùng Update để thay story.** Update chỉ là progress log.
- Có 2 chỗ cần sửa: **project page** (story/tags/gallery) và **challenge
  submission** (video URL, repo URL, Otari email, problem/improvement).
  Devpost cho sửa trước deadline; tìm nút **Edit project** và **Edit submission**.

## 6. YouTube title + thumbnail + description

- **Title** (cả video cũ lẫn mới):
  `Trip Relay — 0 hotel requests before Allow | Open Agentic Web Challenge`.
  Title hiện tại vẫn là “consent-gated agent handoff”, chưa có số `0`.
- YouTube Studio → video → **Details** → **Thumbnail** → upload
  `docs/youtube-thumbnail.png`.
- Nếu account chưa có custom thumbnail: verify channel tại
  <https://www.youtube.com/verify>.
- Nếu quay video mới: thay description bằng block ở mục 3.5; bỏ câu
  “fourteen tests” historical.
- Nếu giữ video cũ: cập nhật description theo [`YOUTUBE.md`](YOUTUBE.md),
  giữ câu “fourteen tests” historical; thay thumbnail.

## 7. GitHub social preview

- Repo → **Settings** → **Social preview** → upload `docs/social-preview.png`
  (1280×640).
- Optional nhưng giúp link repo hiện đẹp khi judge bấm.

## 8. Update post

- Chỉ đăng **sau khi** story đã current.
- Dùng draft trong `docs/DEVPOST.md` mục **Update draft (post-submission)**.
- Kiểm tra số liệu trong Update khớp story: 35, 67, 13/13, 10/10, 12/12, 0.
- Update không thay thế story; nếu story còn cũ, judge vẫn thấy số cũ.

## 9. Final verification

Chạy:

```bash
export PATH=/Users/phamcanh/.local/node-v22.23.5-darwin-x64/bin:$PATH
cd /Users/phamcanh/harness/devpost/trip-relay
npm test
npm run benchmark:dlp
npm run check:origins
npm run check:browser        # cần serve:airline + serve:hotel
npm run check:browser:live
npm run check:browser:demo
```

Với `check:browser`, mở 2 terminal khác chạy `npm run serve:airline` và
`npm run serve:hotel` trước.

Kỳ vọng:

- `npm test`: 35/35 pass.
- `benchmark:dlp`: 12/12 attack, 4/4 control, 0 canary egress.
- `check:origins`: PASS toàn bộ.
- `check:browser`: 67/67.
- `check:browser:live`: 13/13.
- `check:browser:demo`: 10/10.

Đã chạy lại **30/11/2026**: 35/35 unit, 12/12 + 4/4 DLP, origins PASS,
67/67 local browser, 13/13 hosted, 10/10 demo. Dùng ngày này nếu muốn ghi
“re-run” trong story.

Kiểm tra thủ công:

- Airline <https://pham-canh.github.io/trip-relay/> → 200.
- Hotel <https://pham-canh.github.io./> → 200, giữ dấu chấm.
- Consent: 0 request trước **Allow**, 0 sau **Decline**, 11 sau **Allow**.
- Video: private window, public, <2 phút, có tiếng, có English subs.
- Devpost page: tagline mới, 35/67/13/10/12, tags mới, 7 ảnh, video đúng.
- Không có key trong repo/screenshot:
  `git grep -nE 'otk_[A-Za-z0-9]'` (và kiểm tra ảnh bằng mắt).
- Revoke GitHub PAT và Otari key đã dùng.

## 10. Checklist chốt

- [x] Chọn hướng A; chuẩn bị `VIDEO-BRIEF-EN.md` + `video-kit/` cho người dẫn.
- [ ] Gửi brief + kit; người dẫn join Devpost và giao bản 88s: <2:00, entrant voice, English narration, browser footage.
- [ ] Review bản người dẫn; nếu đạt, upload YouTube public và thay URL Devpost.
- [ ] Fallback: nếu bản mới chưa kịp, giữ URL 1:46 và chỉ thay thumbnail.
- [ ] Devpost story: tagline, hook, 4 section mới, judging criteria, Judge guide.
- [ ] Devpost numbers: 35 unit, 67 browser, 13/13 hosted, 10/10 demo, 12/12 DLP.
- [ ] Devpost Built With: `mozilla otari`, `neuro san`, `playwright`,
      `github actions`, `indexeddb`; bỏ `otira`, `neuro`, `san`.
- [ ] Devpost gallery: đủ 7 ảnh mới, đúng thứ tự.
- [ ] Devpost video field: URL cuối.
- [ ] Nếu video mới: câu “1:46” trong story, `DEVPOST.md`, `YOUTUBE.md`,
      `VIDEO-TRANSCRIPT.md` đã cập nhật.
- [ ] YouTube title: `Trip Relay — 0 hotel requests before Allow | Open Agentic Web Challenge`.
- [ ] YouTube thumbnail: `docs/youtube-thumbnail.png`.
- [ ] GitHub social preview: `docs/social-preview.png`.
- [ ] Update post: đã đăng sau khi story current.
- [ ] `npm test` + `benchmark:dlp` + `check:origins` + browser live/demo pass.
- [ ] Video và Devpost page kiểm tra bằng private window.
- [ ] Không còn PAT/Otari key.
- [ ] Giữ confirmation email của Devpost.

## 11. Không làm

- Không dùng AI voice cho narration.
- Không để video quá 2 phút.
- Không dùng nhạc có bản quyền.
- Không dùng Update để thay story.
- Không bỏ dấu chấm ở `https://pham-canh.github.io./`.
- Không claim “live Otari call” nếu chưa quay.
- Không claim “first” hay “duy nhất” khi chưa kiểm chứng.
- Không để PAT/key trong repo, screenshot, hay video.
