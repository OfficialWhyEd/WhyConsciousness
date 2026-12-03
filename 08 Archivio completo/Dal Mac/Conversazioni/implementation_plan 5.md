# Video Synchronization and Dynamic Enhancement Plan

The user noticed a ~5-second desync where the text appears before the audio and motion graphics. Specifically, the word "momentum" in the text must coincide with the "MOMENTUM" label in the graphics.

## User Review Required

> [!IMPORTANT]
> I will apply a **+5.0s offset** to all text segments and B-Roll scenes. This will align the visual cues with the audio track.
> I will also make the "Momentum" scene more impactive and ensure the label and the word appear exactly at the same time.

## Proposed Changes

### MioVideo.tsx
- Add `OFFSET = 5.0` to the segment logic.
- Update `DURATION_SEC` to include the offset (~187.5s).
- Enhance `AnimatedWord` with more "punchy" entry springs and better active word breathing.
- Increase the font size for more impact.

### BRoll.tsx
- Shift all scene timings (`fi` function calls) by `+5.0s`.
- Synchronize `SceneCervello` specifically so the "MOMENTUM" label matches the shifted text (approx. 141.8s).
- Add more sinuous movement to the background blobs.

## Verification Plan

### Automated Tests
- `npx tsc --noEmit` to ensure type safety.

### Manual Verification
- Check the "Momentum" transition in Remotion Studio to confirm perfect alignment between the text "momentum" and the graphical label.
