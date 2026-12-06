# Angle Pan · 오티비 앵글판

**Pick a camera angle on a 3D stage. Get the shot name, a shot list, and an English prompt for AI video.**

Directors think in shots — "bust shot, low angle, three-quarter view, 50mm".
AI video and image models want text prompts. Angle Pan sits in between: you move a camera around
simple mannequins, and it tells you (and your AI assistant) exactly what shot that is.

![Angle Pan screenshot](docs/screenshot.png)

**Try it:** https://otbcompany.github.io/angle-pan/ — or download `index.html` and open it in a browser.

## What it does

- **3D stage** — one or two mannequins, standing or sitting, face-to-face or side by side.
  Drag to orbit, scroll (or pinch) to move in and out.
- **Pick by name** — 9 shot sizes (extreme close-up → extreme long shot), 9 camera heights
  (eye level, high, low, bird's-eye, worm's-eye, top-down, hip, knee, ground), 5 directions
  (front → back), lens 14–200 mm, camera roll, aspect 16:9 / 9:16 / 1:1.
  The camera finds the closest position where the shot actually fits.
- **Reads it back** — move the camera freely and the label updates to the shot you are actually framing.
- **Two-person shots** — over-the-shoulder and two-shot presets.
- **Camera moves** — 10 moves (dolly in/out, truck, arc, crane up/down, pan, tilt, zoom) previewed live.
- **Top view and side view** — floor plans you can drag to move the camera and the people.
- **Outputs**
  - Korean shot label + short code, e.g. `BS · LOW · Q·L · 50mm`
  - English prompt for AI video/image models, e.g. *a young Korean woman, medium close-up, framed from the chest up, low-angle shot looking up, three-quarter view, subject turned 45 degrees, shot on a 50mm lens, 16:9 frame*
    (swap the subject words for your own character)
  - PNG with the floor plans and prompt under the frame
  - A cut list (shot list) with memos, copyable as text
  - A share code (`AP1.…`) that restores the exact shot

## For AI assistants

The page exposes `window.ANGLE`, so an assistant that can run JavaScript in the page
(e.g. Claude driving a browser) can read what the director picked and set shots itself:

```js
ANGLE.get()                         // current shot: label, code, English prompt, camera
ANGLE.set({shot:"BS", angle:"LOW", dir:"Q", side:"L", focal:50})
ANGLE.set("AP1.…")                  // load a share code
ANGLE.cuts()                        // the director's cut list
ANGLE.addCut("memo")  ANGLE.loadCut(3)
ANGLE.image({maps:false})           // JPEG data URL of the frame
ANGLE.measure()                     // shot read from the picture itself, not the buttons
```

## How it is built

- One HTML file. No build step, no server, no account.
- [three.js](https://threejs.org/) r149 (MIT) from jsDelivr, Noto Sans KR (OFL) from Google Fonts.
- Your shots and cut list stay in your browser (`localStorage`). Nothing is uploaded.
- The interface is in Korean; shot names also show in English.

## About

Made by **OTB Company (오티비컴퍼니)**, a video production studio in Korea — https://otb1004.com
We built it so our director and our AI assistant could agree on a shot in seconds instead of describing it in paragraphs.

Issues and pull requests are welcome.

## License

[MIT](LICENSE)

---

### 한국어

3D 무대에서 카메라를 돌리면 **샷 이름(바스트샷·로우앵글·3/4 측면·50mm)**과 **AI 영상용 영어 주문**이 바로 나오는 무료 도구예요.
컷을 담아 **컷 목록(샷리스트)**을 만들고, 그림(탑뷰·사이드뷰 도면 포함)으로 저장할 수 있어요.
파일 하나짜리라 설치 없이 브라우저에서 열면 돼요. 고른 컷은 내 브라우저에만 저장돼요.
