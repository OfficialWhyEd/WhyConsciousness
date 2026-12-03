---
data: 2026-05-09
tipo: guida tecnica
fonte: esperienza diretta
tags: [remotion, macos, ffmpeg, video, fix, render]
---

# 🎬 Remotion su macOS 12 — Fix render completo

> **Problema:** Remotion 4.0.459+ non renderizza su macOS 12 Monterey.  
> **Causa:** il bundled ffmpeg/ffprobe usa simboli AVFoundation aggiunti in macOS 13+.  
> **Soluzione:** patchare `libavdevice.dylib` con una dylib wrapper.

---

## 🔍 Cosa succede senza fix

Quando esegui `npm run render`, il processo si avvia e poi crasha con:

```
dyld: Symbol not found: (_AVCaptureDeviceTypeContinuityCamera)
  Referenced from: '.../compositor-darwin-x64/libavdevice.dylib'
  Expected in: '/System/Library/Frameworks/AVFoundation.framework/...'
```

Remotion usa ffmpeg compilato con supporto alla Continuity Camera (iPhone come webcam, macOS 13). Su macOS 12 quei simboli non esistono → crash SIGABRT prima ancora di iniziare.

---

## 🛠️ Fix — Da fare una volta per progetto

### Step 1 — Crea `avcompat_full.dylib`

Nella root del progetto Remotion, esegui:

```bash
cat > /tmp/avcompat_full.m << 'EOF'
#import <Foundation/Foundation.h>

// Stub simboli AVFoundation mancanti su macOS 12
NSString * const AVCaptureDeviceTypeContinuityCamera = @"AVCaptureDeviceTypeContinuityCamera";
NSString * const AVCaptureDeviceTypeDeskViewCamera   = @"AVCaptureDeviceTypeDeskViewCamera";
NSString * const AVCaptureDeviceTypeExternal         = @"AVCaptureDeviceTypeExternal";
NSString * const AVCaptureDeviceTypeMicrophone       = @"AVCaptureDeviceTypeMicrophone";
NSString * const AVCaptureDeviceTypeOverheadCamera   = @"AVCaptureDeviceTypeOverheadCamera";
EOF

STUB_PATH="$(pwd)/avcompat_full.dylib"

clang -dynamiclib -fobjc-arc \
  -install_name "$STUB_PATH" \
  -Wl,-reexport_framework,AVFoundation \
  -framework Foundation \
  -o "$STUB_PATH" \
  /tmp/avcompat_full.m

echo "✅ avcompat_full.dylib creata in $(pwd)"
```

**Come funziona:** la dylib fornisce i 5 simboli mancanti come NSString valide, e con `-reexport_framework AVFoundation` ri-esporta tutti gli altri simboli dalla vera AVFoundation. Nessuna funzionalità viene rotta.

---

### Step 2 — Patcha `libavdevice.dylib`

```bash
install_name_tool -change \
  /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation \
  "$(pwd)/avcompat_full.dylib" \
  node_modules/@remotion/compositor-darwin-x64/libavdevice.dylib

echo "✅ libavdevice.dylib patchata"
```

Verifica che la patch sia applicata:

```bash
otool -L node_modules/@remotion/compositor-darwin-x64/libavdevice.dylib | grep -E "avcompat|AVFoundation"
# Deve mostrare avcompat_full.dylib, NON AVFoundation
```

---

### Step 3 — Configura `remotion.config.ts`

```ts
import { Config } from "@remotion/cli/config";
import { enableTailwind } from '@remotion/tailwind-v4';

Config.setVideoImageFormat("jpeg");
Config.setOverwriteOutput(true);
Config.overrideWebpackConfig(enableTailwind);

// macOS 12: usa Chrome installato (Chromium bundled richiede macOS 13+)
Config.setBrowserExecutable("/Applications/Google Chrome.app/Contents/MacOS/Google Chrome");
```

---

### Step 4 — Script render in `package.json`

```json
"render": "remotion render MioVideo out/video.mp4 --concurrency=1 --browser-executable=\"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome\""
```

> `--concurrency=1` è necessario: con 4 tab Chrome simultanei su macOS 12 c'è una race condition che fa crashare il render a metà.

---

## ✅ Checklist per un nuovo progetto

- [ ] `avcompat_full.dylib` creata nella root del progetto
- [ ] `libavdevice.dylib` patchata (verifica con `otool -L`)
- [ ] `remotion.config.ts` con `setBrowserExecutable` per Chrome
- [ ] `package.json` render script con `--concurrency=1`
- [ ] Test rapido: `npm run render` → deve arrivare a "Rendered 1/X"

---

## ⚠️ Attenzione: dopo `npm install` / `npm upgrade`

La patch a `libavdevice.dylib` viene **sovrascritta** da npm quando reinstalla i pacchetti. Basta riapplicare lo **Step 2** (la `avcompat_full.dylib` rimane intatta).

Puoi anche copiare la dylib già compilata da `01-intro-edoardo/avcompat_full.dylib` invece di ricompilarla da zero.

---

## 🧠 Perché funziona (spiegazione tecnica)

```
Prima (crash):
  libavdevice.dylib  →  carica  →  AVFoundation (macOS 12)
                                   ❌ _AVCaptureDeviceTypeContinuityCamera mancante → SIGABRT

Dopo (fix):
  libavdevice.dylib  →  carica  →  avcompat_full.dylib
                                   ✅ 5 simboli stub NSString
                                   ✅ re-export → vera AVFoundation (tutto il resto)
```

Il problema non è che ffmpeg usi la Continuity Camera durante il render (non la usa mai). È che la registra come device disponibile all'avvio, e questa registrazione referenzia staticamente quei simboli → crash al loading della dylib.

---

## 🔗 Vedi anche

- [[🎬 Pipeline Script → Video Remotion]] — workflow completo dalla voce al video
- GitHub issue Remotion: https://github.com/remotion-dev/remotion/issues/7027
- Progetto template: `~/Remotion/01-intro-edoardo` (già patchato)
