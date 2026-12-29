# AI Screen Recorder

A browser app that records a computer screen as a vertical 9:16 video. The frame follows the activity on screen, and Gemini writes a social media caption from a short description.

In the interface the app is called CineStream.

## Stack

- React 19, TypeScript, Vite
- Browser APIs: `getDisplayMedia`, Canvas 2D, `MediaRecorder`
- Google Gemini API (`@google/genai`, model `gemini-3-flash-preview`)
- Tailwind CSS (loaded from its CDN), lucide-react icons

## What it does

- Captures a screen, window or tab chosen by the user.
- Crops it to 9:16 and draws it on a 720x1280 canvas with a live preview.
- Smart Follow mode moves the crop towards the movement on screen.
- Manual Pan mode lets the user drag the crop on a minimap.
- Records the canvas and offers the result as a `.webm` download.
- Generates an Instagram-style caption that can be copied.

## How it works

A web page cannot read the mouse position outside its own window. The app looks for movement in the video instead:

1. Each frame is copied to a small canvas, 320 pixels wide.
2. One pixel out of four is compared with the previous frame.
3. The average position of the changed pixels becomes the target point.
4. If more than 15% of the sampled pixels changed, the frame is ignored. It is probably a scroll or a window switch.
5. The crop moves only when the target leaves a safe zone, and it moves smoothly.

## Technical highlights

- Motion tracking is written by hand with frame differencing, with no vision library.
- Safe zone, minimum distance and linear interpolation keep the video from shaking.
- Fast-changing values are kept in React refs, so the drawing loop can read them at once.
- Recording uses `canvas.captureStream(60)`, so the saved video matches the preview.

## Project structure

```
App.tsx                       capture, tracking, recording and main screen
components/Minimap.tsx        full-screen view with the draggable crop box
components/GeminiCaption.tsx  caption form
services/geminiService.ts     prompt and Gemini call
utils/math.ts                 interpolation, clamp and time format
```

## Run it

You need Node.js and a desktop browser that can record VP9, such as Chrome.

1. Run `npm install`.
2. Create `.env.local` and set `GEMINI_API_KEY`. It is only needed for captions.
3. Run `npm run dev` and open `http://localhost:3000`.

## Limits

- It tracks movement, not the cursor itself. A video or animation on screen can also attract the frame.
- On a landscape screen the crop uses the full height, so it only moves left and right.
- There is no audio, and the output is WebM only.
- The app tab must stay visible. Browsers slow down or pause the drawing loop in hidden tabs.
- Gemini reads the text description, not the video.
- The Gemini key is included in the browser code. Keep the app local, or move the call to a server before publishing it.
- There are no automated tests. The project started from a Google AI Studio template.
