# GIF Studio

GIF Studio is a browser-based editor for turning videos and GIFs into polished, optimized animated files. It runs entirely in the browser: selected media is processed locally and is never uploaded.

The project is a single-file web app (`index.html`) with no build step or package installation.

## Features

- Open MP4, M4V, MOV, WebM, MKV, and GIF files
- Edit multiple clips in a timeline
- Drag and resize the preview crop; include free-form, original, and common social aspect ratios
- Split, duplicate, reorder, delete, trim, and merge clips
- Adjust playback preview speed and reverse playback
- Add text, shapes, emojis, cover areas, and custom image stickers
- Style text and overlays with fonts, colors, outlines, shadows, glow, backgrounds, and rotation
- Add entrance, looping, and exit animations
- Pin text or overlays to moving objects in the video
- Adjust brightness, contrast, saturation, warmth, tint, hue, blur, grain, and exposure
- Export as GIF, animated WebP, or H.264 MP4
- Choose dimensions, frame rate, playback direction, speed, looping, quality, and file-size targets
- Use smart compression and preview estimated output quality and size
- Export in eco mode using fewer CPU cores
- Save directly with Chrome or Edge's Save As picker

## Supported Outputs

| Format | Good for | Notes |
| --- | --- | --- |
| GIF | Broad compatibility | Uses the built-in encoder or high-quality gifski encoding |
| Animated WebP | Smaller, smoother animations | Requires a browser that supports WebP encoding |
| MP4 | Smaller files and longer clips | Requires WebCodecs/H.264 support; sound is optional |

## Run Locally

Because the app uses browser APIs and Web Workers, serve it over HTTP instead of opening `index.html` through `file://`.

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

There is no build or server-side application. Any static file server can host `index.html`.

## Browser Support

Recent versions of Chrome or Edge provide the widest feature support, including GIF editing, WebP export, MP4/H.264 export, WebCodecs, and direct Save As.

Firefox can use many editing and export features, but GIF editing support depends on `ImageDecoder`, and MP4 export depends on WebCodecs support.

Video codec support is browser-dependent. H.264 MP4 or WebM input is recommended when a source cannot be opened.

## Editing Basics

1. Drop a file onto the editor or choose **Open file**.
2. Trim or split the clip using the timeline and transport controls.
3. Use the Crop, Color, Text, Shapes, and Output panels to make changes.
4. Review the result in the preview.
5. Choose an output format and export.

## Timeline Shortcuts

| Shortcut | Action |
| --- | --- |
| `Space` | Play or pause |
| `J` | Reverse or decrease preview speed |
| `K` | Pause |
| `L` | Forward or increase preview speed |
| `S` | Split at the playhead |
| `I` | Trim before the playhead |
| `O` | Trim after the playhead |
| `Left` / `Right` | Step by frame |
| `Delete` / `Backspace` | Delete a selected text or shape |

## Privacy

GIF Studio does not upload or transmit source media. Video decoding, editing, compression, and export happen locally in the browser.
