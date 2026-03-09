# Remotion Setup & Guide

Remotion is now installed and ready to use. It's a framework for creating videos (and images) programmatically using React and JavaScript.

## What is Remotion?

- 🎥 **Create videos programmatically** using React components
- 🖼️ **Generate images** by rendering single frames
- 🎨 **Full control** over animations, timing, and composition
- ⚡ **Fast rendering** with built-in optimization

## Installation Status

✅ **Remotion v4.0.427** is installed in your workspace
✅ **ffmpeg** is available for encoding

## Quick Start

### 1. Create a Remotion Project Structure

```
workspace/
├── remotion/
│   ├── compositions/
│   │   └── HelloWorld.tsx
│   └── index.ts
└── renders/
    └── (output videos/images go here)
```

### 2. Create Your First Composition

**`remotion/compositions/HelloWorld.tsx`:**

```typescript
import React from 'react';
import { AbsoluteFill, useCurrentFrame, useVideoConfig } from 'remotion';

export const HelloWorld: React.FC = () => {
  const frame = useCurrentFrame();
  const { durationInFrames, fps } = useVideoConfig();

  return (
    <AbsoluteFill
      style={{
        backgroundColor: 'lightblue',
        justifyContent: 'center',
        alignItems: 'center',
        fontSize: 100,
        fontWeight: 'bold',
      }}
    >
      <div>Frame: {frame}</div>
    </AbsoluteFill>
  );
};

export const durationInFrames = 30;
export const fps = 30;
```

### 3. Render to Image (Single Frame)

**`render-image.mjs`:**

```javascript
import { renderStill } from 'remotion';
import { HelloWorld } from './remotion/compositions/HelloWorld.js';

const result = await renderStill({
  composition: HelloWorld,
  seriesData: [],
  durationInFrames: 30,
  fps: 30,
  imageFormat: 'png',
  output: 'renders/output.png',
});

console.log('Image saved to:', result);
```

Run it:

```bash
node render-image.mjs
```

### 4. Render to Video

**`render-video.mjs`:**

```javascript
import { renderMedia } from 'remotion';
import { HelloWorld } from './remotion/compositions/HelloWorld.js';

const { outputPath } = await renderMedia({
  composition: HelloWorld,
  seriesData: [],
  durationInFrames: 30,
  fps: 30,
  codec: 'h264',
  output: 'renders/output.mp4',
});

console.log('Video saved to:', outputPath);
```

## Key Concepts

### Compositions
A composition is a React component that renders to video/image. Each composition has:
- **Duration** (in frames)
- **FPS** (frames per second)
- **Width/Height** (resolution)

### Frame-Based Animation
Remotion is frame-based. Use `useCurrentFrame()` to get the current frame number and animate based on it:

```typescript
const frame = useCurrentFrame();
const scale = 1 + (frame / 30) * 0.5; // Scale over 30 frames

<div style={{ transform: `scale(${scale})` }}>Content</div>
```

### useVideoConfig
Get video settings (duration, fps, width, height):

```typescript
const { durationInFrames, fps, width, height } = useVideoConfig();
```

## Common Use Cases

### 1. Create an Image
Render a single frame as PNG/JPEG

### 2. Create a GIF
Render multiple frames and convert to GIF with ffmpeg

### 3. Create a Video
Render all frames with audio, effects, animations

### 4. Batch Processing
Render multiple compositions/variations in a loop

## API Methods

### `renderStill()`
Render a single frame to PNG/JPEG

```typescript
const result = await renderStill({
  composition: MyComposition,
  durationInFrames: 30,
  fps: 30,
  imageFormat: 'png', // or 'jpeg'
  output: 'output.png',
});
```

### `renderMedia()`
Render a full video with audio

```typescript
const { outputPath } = await renderMedia({
  composition: MyComposition,
  durationInFrames: 30,
  fps: 30,
  codec: 'h264', // or 'vp8', 'vp9', 'prores'
  output: 'output.mp4',
});
```

### `renderFrames()`
Render individual frames for custom processing

```typescript
const frames = await renderFrames({
  composition: MyComposition,
  durationInFrames: 30,
  fps: 30,
  imageFormat: 'png',
  outputDir: 'frames/',
});
```

## Examples

### Animated Text

```typescript
import React from 'react';
import { AbsoluteFill, interpolate, Easing } from 'remotion';

export const AnimatedText: React.FC = () => {
  const frame = useCurrentFrame();
  
  const opacity = interpolate(
    frame,
    [0, 30],
    [0, 1],
    { extrapolateLeft: 'clamp', extrapolateRight: 'clamp' }
  );

  return (
    <AbsoluteFill style={{ backgroundColor: 'black', opacity }}>
      <div style={{ color: 'white', fontSize: 60 }}>Hello Remotion!</div>
    </AbsoluteFill>
  );
};
```

### Color Transition

```typescript
import { interpolate } from 'remotion';

const r = interpolate(frame, [0, 30], [255, 0]);
const g = interpolate(frame, [0, 30], [0, 255]);
const b = 128;

const backgroundColor = `rgb(${r}, ${g}, ${b})`;
```

## Documentation & Resources

- **Official Docs:** https://www.remotion.dev/docs
- **GitHub:** https://github.com/remotion-dev/remotion
- **Examples:** https://github.com/remotion-dev/remotion/tree/main/packages/example
- **Discord Community:** https://remotion.dev/discord

## Useful Commands

```bash
# Install latest Remotion
npm install remotion@latest

# Check version
npm list remotion

# View Remotion docs locally
npm run remotion -- help
```

## Tips

1. **Start small** — Create simple compositions before complex ones
2. **Use interpolate()** — For smooth animations between frames
3. **Test rendering** — Always test `renderStill()` before full video
4. **Optimize** — Use `memoization` to avoid re-renders
5. **TypeScript** — Use `.tsx` for better type safety
6. **Audio** — Add audio tracks in compositions with `<Audio />`

---

**Next Steps:**
1. Create `remotion/` directory
2. Build your first composition
3. Test with `renderStill()` to generate an image
4. Expand to video rendering when ready
