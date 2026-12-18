# Free Browser Tools for Music Channel Creators

Four small, free tools that run entirely in your browser. The web page is only the
interface — all processing happens on your own computer. Your files are never uploaded
to any server. No account, no watermark.

- [Image Upscaler](image-upscaler.html) — make a small image bigger (1K / 2K / 4K).
- [Video Upscaler](video-upscaler.html) — upscale a video to 1080p / 1440p / 2160p.
- [Video Frame Extractor](video-frame-extractor.html) — pull still images out of a video.
- [Video Crop Converter](video-crop-converter.html) — turn long videos into Shorts
  (crop 16:9 to 9:16 vertical or 1:1 square).

Landing page: [index.html](index.html). More music channel packs:
https://tsfanatic.gumroad.com

## Privacy

Nothing leaves your device. There is no server, no upload, and no analytics in these
pages. The video upscaler downloads its processing engine (ffmpeg.wasm, about 30 MB)
from the jsDelivr CDN the first time you use it, and the frame extractor loads the
JSZip library from the same CDN. Those are code downloads only — your files are not
sent anywhere.

## 1. Image Upscaler

**What it does:** upscales a PNG, JPG, or WebP image to a larger size using
high-quality interpolation (`imageSmoothingQuality = 'high'`) plus an optional
unsharp-mask sharpening step.

**How to use:**
1. Drop an image onto the page or click to choose one.
2. Pick a target size: 1K (long edge 1024 px), 2K (2048 px), 4K (4096 px), or a
   custom width (max 4096 px).
3. Pick a sharpening level: Off, Low, Medium, or High.
4. Compare the original and the upscaled preview, then download as PNG or JPG.

**Limits (read before you use it):**
- This is **not AI super-resolution**. It cannot invent detail that is not in the
  source image. A sharp source upscales well; a blurry or very small source stays
  soft, just bigger.
- Input is capped at 50 megapixels. Output long edge is capped at 4096 px.
- Very large outputs (4K) can take a few seconds and use noticeable memory.
- Output quality depends on the source image.

## 2. Video Upscaler

**What it does:** upscales a video to 1080p, 1440p (2K), or 2160p (4K) with the
lanczos scaling filter, using ffmpeg.wasm in your browser. Output is an MP4
(H.264 video, original audio copied without re-encoding).

**How to use:**
1. Click "Load video engine" and wait until it says "Engine ready" (one-time
   download of about 30 MB from the CDN; needs an internet connection).
2. Choose an MP4, WebM, or MOV video.
3. Pick the target resolution (1080p / 1440p / 2160p).
4. Click "Upscale video" and watch the progress bar, then download the MP4.

**Limits (read before you use it):**
- Processing runs entirely in your browser. Best for short clips; large or long
  videos can take a long time and use a lot of memory.
- Upscaling cannot add detail that is not in the source video. A low-quality
  source stays low-quality, just at a higher resolution.
- The engine is single-threaded (GitHub Pages cannot provide the headers needed
  for multi-threading), so it is slower than desktop software.
- If the engine fails to load, check your internet connection and reload the page.

## 3. Video Frame Extractor

**What it does:** extracts still images from an MP4, WebM, or MOV video and lets
you download the frames you pick — one by one, or all together as one ZIP file
(`video-frames.zip`).

**How to use:**
1. Choose a video.
2. Pick a mode: First frame, Last frame, First + Last, Every X seconds,
   Every Nth frame, or All frames.
3. Pick PNG (lossless) or JPG (with a quality slider).
4. Click "Extract frames", check the thumbnails you want, then download as a ZIP
   or one by one.

**Limits (read before you use it):**
- Frames are captured at the nearest seekable position the browser provides;
  exact frame accuracy is not guaranteed.
- "Every Nth frame" and "All frames" play the video through in real time, so a
  long video takes a long time. Extraction is capped at 300 frames per run.
- For long videos, "Every X seconds" is the practical choice.

## 4. Video Crop Converter

**What it does:** turns long videos into Shorts — crops 16:9 video to 9:16 vertical
or 1:1 square, ready for YouTube Shorts, Reels, and TikTok. Two modes:

- **Manual:** you drag the crop box to a position. The box stays exactly where you
  place it for the whole video. It does not move. If you need the crop to follow a
  moving subject, use Auto-follow mode.
- **Auto-follow:** the crop box follows the subject automatically, using on-device
  object detection (MediaPipe) in your browser. Tracking priority: people first; if
  no person is found it follows animals, then other clearly moving objects; if
  nothing is found it uses a center crop.

**How to use:**
1. Choose an MP4, WebM, or MOV video.
2. Pick the target shape (9:16 vertical or 1:1 square) and the output size
   (1080 wide — 1080x1920 vertical, 1080x1080 square — or the original crop
   size with no scaling).
3. Manual mode: drag the blue box left or right. Scrubbing the timeline keeps the
   box where you put it. Auto-follow mode: click "Load auto-follow engine", then
   "Analyze video for auto-follow", and check the per-segment summary of what was
   tracked (scrub the video to see the box move).
4. Click "Export cropped video". Export plays the video through in real time and
   records the cropped result; audio is kept. Download the result when it finishes.

**Limits (read before you use it):**
- Best for short clips — export plays through your video in real time, so a long
  video takes a long time.
- The crop is taken from the source resolution; scaling up to 1080 cannot add
  detail that is not in the source.
- Auto-follow is a best-effort on-device tracker. It works best with a clearly
  visible, moving subject and may miss small, fast, or partly hidden subjects. It
  does not promise to find or keep a subject; when it finds nothing to follow it
  uses a center crop, and the page says so.
- The exported file format depends on what your browser can record (usually WebM;
  the page tells you the exact format after export).

## Planned features

- Text/caption overlays on video (advanced option only, separate from the basic
  controls): position setting plus start/end seconds, like subtitle settings. Not
  built yet — no date promised. When it is built, fonts follow a closed allowlist:
  only verified free commercially-usable fonts (OFL/Apache, e.g. Noto Sans, Roboto,
  Open Sans, Montserrat — each license confirmed at build time) may ever be used to
  render text. Each font is declared with `@font-face` using
  `src: local("Font Name"), url("...CDN woff2...")` so the browser uses the
  system-installed copy when present and fetches the same verified font from the
  CDN otherwise. Before rendering, the tool verifies with `document.fonts.load`
  that the chosen font actually loaded; if it fails, it fails loudly with a clear
  error and never silently substitutes an unverified font. Preview and export must
  use the same font. Font names and licenses will be recorded in this README so
  the allowlist is auditable.

## Hosting

These are plain static HTML pages. They can be hosted on any static host, for
example GitHub Pages. No build step and no server code are needed. The only
network requests are the ffmpeg.wasm engine and the JSZip library, both loaded
from the jsDelivr CDN.
