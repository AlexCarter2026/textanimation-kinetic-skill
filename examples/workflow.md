# TextAnimation Production Example

## Local Verification Command
```bash
# Overlay a transparent WebM kinetic title from TextAnimation onto a 1080p video clip
ffmpeg -i base-clip.mp4 -c:v libvpx-vp9 -i title-overlay.webm \
  -filter_complex "[0:v][1:v]overlay=(W-w)/2:(H-h)/2:shortest=1" -c:v libx264 -crf 18 titled-output.mp4
```

## Recommended Scenarios
1. Documentary-style highlighted paper match-cut hooks for YouTube & TikTok intros
2. Custom vintage newspaper headline spin transitions for storytelling videos
3. Smooth animated handwriting overlays exported as MP4 or transparent GIF

Reference: [TextAnimation (textanimation.org)](https://textanimation.org)
