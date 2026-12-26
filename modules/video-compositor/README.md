# Multi-Layer Video Compositor

Studio feature: Stack multiple videos on top of each other (inspired by The Witcher VFX compositing).

## Capabilities (via FFmpeg)
- Overlay video on video (picture-in-picture)
- Multi-layer with alpha / masks
- Timed overlays (enable between timestamps)
- Blend modes
- Scale, position, opacity controls
- Chain multiple overlays in one pass

## Example FFmpeg
```bash
ffmpeg -i base.mp4 -i layer1.mp4 -i layer2.mp4 \
  -filter_complex "[0:v][1:v]overlay=10:10[tmp];[tmp][2:v]overlay=W-w-10:H-h-10" \
  output.mp4
```

## UI Plan
- Timeline with tracks
- Drag layers
- Preview
- Export for brutal History/Horror/Fantasy scenes
