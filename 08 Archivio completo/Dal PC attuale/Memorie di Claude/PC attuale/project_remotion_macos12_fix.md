---
name: Fix macOS 12 Remotion render — metodo avcompat_full.dylib
description: Come rendere Remotion 4.0.459 su macOS 12 Monterey — patch permanente libavdevice.dylib
type: project
originSessionId: fa8b4d70-c260-4399-8e39-6103586f6a44
---
Remotion 4.0.459 (e versioni recenti) NON funziona su macOS 12 Monterey out-of-the-box. Il bundled ffmpeg/ffprobe/compositor nel package `@remotion/compositor-darwin-x64` richiede simboli AVFoundation aggiunti in macOS 13+ (`AVCaptureDeviceTypeContinuityCamera` etc.). Il processo crasha con SIGABRT prima ancora di iniziare.

**La soluzione applicata in 01-intro-edoardo:**

1. **Creare `avcompat_full.dylib`** nella root del progetto:
   ```bash
   cat > /tmp/avcompat_full.m << 'EOF'
   #import <Foundation/Foundation.h>
   NSString * const AVCaptureDeviceTypeContinuityCamera = @"AVCaptureDeviceTypeContinuityCamera";
   NSString * const AVCaptureDeviceTypeDeskViewCamera   = @"AVCaptureDeviceTypeDeskViewCamera";
   NSString * const AVCaptureDeviceTypeExternal         = @"AVCaptureDeviceTypeExternal";
   NSString * const AVCaptureDeviceTypeMicrophone       = @"AVCaptureDeviceTypeMicrophone";
   NSString * const AVCaptureDeviceTypeOverheadCamera   = @"AVCaptureDeviceTypeOverheadCamera";
   EOF
   
   STUB_PATH="/path/al/progetto/avcompat_full.dylib"
   clang -dynamiclib -fobjc-arc \
     -install_name "$STUB_PATH" \
     -Wl,-reexport_framework,AVFoundation \
     -framework Foundation \
     -o "$STUB_PATH" \
     /tmp/avcompat_full.m
   ```
   Questa dylib: fornisce i 5 simboli mancanti E fa re-export di tutta la vera AVFoundation.

2. **Patchare `libavdevice.dylib`** nel compositor:
   ```bash
   install_name_tool -change \
     /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation \
     /path/al/progetto/avcompat_full.dylib \
     node_modules/@remotion/compositor-darwin-x64/libavdevice.dylib
   ```
   Così quando il compositor carica libavdevice, trova la nostra dylib invece di AVFoundation rotta.

3. **Aggiungere `--concurrency=1`** al render script — 4 tab Chrome su macOS 12 causano race condition.

4. **`remotion.config.ts`** deve avere:
   ```ts
   Config.setBrowserExecutable("/Applications/Google Chrome.app/Contents/MacOS/Google Chrome");
   ```
   (il Chromium bundled richiede macOS 13+)

**IMPORTANTE:** Dopo `npm install` o `npm upgrade`, la patch a `libavdevice.dylib` viene sovrascritta e va riapplicata.

**Why:** macOS 12 manca di 5 costanti NSString aggiunte in macOS 13/14 per la Continuity Camera. Remotion le referenzia staticamente nel suo ffmpeg bundled anche se non viene mai usata la camera durante il render.

**How to apply:** In ogni nuovo progetto Remotion su macOS 12, eseguire gli stessi 3 passi. Copiare `avcompat_full.dylib` dalla root di 01-intro-edoardo è più veloce che ricompilare.
