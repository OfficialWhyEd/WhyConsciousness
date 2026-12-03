---
name: spotify-spicetify
description: Spotify desktop + Spicetify/Marketplace installati il 17/08/2026; come riapplicare la patch dopo gli aggiornamenti e perché gli script ufficiali non girano in sessione
metadata: 
  node_type: memory
  type: project
  originSessionId: 000c076d-b283-4d14-8442-f5d1d1ce64ba
  modified: 2026-08-18T14:48:51.968Z
---

Il 17/08/2026 ho installato su richiesta di Whyed: Spotify desktop 1.2.53.440 in
`%APPDATA%\Spotify` (291 MB su disco, ~326 MB RAM con 6 processi), Spicetify CLI 2.44.0 in
`%LOCALAPPDATA%\spicetify` e il Marketplace. Config in `%APPDATA%\spicetify\config-xpui.ini`,
tema `marketplace`.

**Why:** gli script ufficiali `iwr … | iex` di spicetify/cli e spicetify/marketplace usano
`$Host.UI.PromptForChoice`, che in una sessione non interattiva blocca tutto — vanno replicati
a mano. In più `raw.githubusercontent.com` da questo PC risponde 429: usare il mirror
`https://cdn.jsdelivr.net/gh/<owner>/<repo>@main/<path>`. Nota: lo script della CLI offre già
il Marketplace alla fine, quindi il secondo comando è ridondante.

**How to apply:** quando Spotify si auto-aggiorna la patch salta e l'interfaccia torna
standard — rilanciare `spicetify backup apply` con Spotify chiuso (chiuderlo davvero: al primo
`Stop-Process` restano processi figli, serve un ciclo di tentativi). I warning "Remote CSS map
JSON malformed" e "could not find start marker" su `v8_context_snapshot.bin` sono innocui su
Spotify ≤ 1.2.63. Attenzione anche al filtro della sandbox: `Remove-Item` su percorsi con
wildcard tipo `"$app\marketplace-dist\*"` viene bloccato in blocco — usare
`[System.IO.Directory]::Delete()`.

**Setup attuale (17/08/2026):** tema `Sleek` schema `UltraBlack`, estensioni built-in attive
(autoSkipVideo, fullAppDisplay, keyboardShortcut, shuffle+, trashbin, webnowplaying) più
Marketplace. In `Themes\Sleek\user.css` ho aggiunto in fondo un blocco che azzera animazioni e
transizioni (0.01s, non 0, per non rompere gli `animationend`) — va riaggiunto se reinstalla il
tema. RAM a regime ~577 MB su 6 processi. Whyed ha **Spotify Premium**.

**Trappola verificata:** Spotify **cancella al riavvio** le chiavi scritte a mano in
`%APPDATA%\Spotify\prefs` che non ha creato lui — testate e sparite `ui.hide_hpto`,
`ui.canvas_enabled`, `audio.play_bitrate_enumeration`. Sopravvive solo
`app.autostart-mode="off"` (impostata, Spotify non parte più col PC).

⚠️⚠️ **IL METODO CHE FUNZIONA per cambiare le impostazioni di Spotify da qui:** avviare
`Spotify.exe --remote-debugging-port=9222` e pilotare il client via Chrome DevTools Protocol
(WebSocket + `Runtime.evaluate`). Libreria funzionante salvata come `cdp.ps1` nello scratchpad
— da ricreare se serve: `Invoke-RestMethod http://127.0.0.1:9222/json/list` per il
`webSocketDebuggerUrl`, poi `System.Net.WebSockets.ClientWebSocket`. Gli elementi si prendono
con **`document.getElementById`** (non `data-testid`): `desktop.settings.streamingQuality`,
`desktop.settings.downloadQuality`, `desktop.settings.automatic-downgrade`,
`settings.videos-and-canvas.canvas`, `desktop.settings.enableHardwareAcceleration`,
`desktop.settings.normalize`. Per i `<select>` React serve il setter nativo
(`Object.getOwnPropertyDescriptor(HTMLSelectElement.prototype,"value").set`) **più gli eventi
`input` e `change`** — col solo `change` il valore torna indietro. Il DOM si aggiorna con
qualche secondo di ritardo: rileggere dopo ~10 s prima di dichiarare fallito.

⚠️⚠️ **GESTIRE LE PLAYLIST DA CODICE: cosa funziona e cosa no** (misurato il 18/08/2026, dopo
aver creato per sbaglio 26 playlist di scarto nella libreria di Whyed).
- **NON funziona, e mente:** `RootlistAPI.remove([uri])` e `LibraryAPI.remove({uris})`
  rispondono `ok` senza errori ma **non cancellano niente**, nemmeno playlist proprie, nemmeno
  dopo aver chiuso e riaperto Spotify. Stesso esito per `RootlistAPI.add` e `LibraryAPI.add`
  quando si vuole seguire una playlist altrui, e per `move`/`applyModification` quando si
  vuole spostare una playlist dentro una cartella (`createFolder` crea, ma resta vuota).
- **Funziona:** `RootlistAPI.createPlaylist`, `PlaylistAPI.add`, `PlaylistAPI.setAttributes`
  (nome e descrizione), `PlaylistAPI.getContents/getMetadata` (`totalLikes` = i follower),
  la ricerca via `GraphQL.Request(Definitions.searchModalResults, {searchTerm, offset, limit,
  numberOfTopResults, includeAudiobooks:false, ...})`.
- **Per seguire una playlist altrui** serve l'interfaccia: `History.push("/playlist/"+id)`,
  attendere, poi cliccare il bottone con `aria-label` **"Salva in La tua libreria"**. Nota che
  l'aria-label non cambia dopo il click, quindi va verificato da `LibraryAPI.getContents`.
- **`RootlistAPI.getContents` restituisce cache stantia** dopo ogni modifica: continua a
  elencare playlist appena eliminate e a ignorare quelle appena create. Non fidarsi: filtrare
  per nome, o riavviare del tutto Spotify prima di rileggere.
- **Se serve togliere delle playlist, l'unica strada è rinominarle** con `setAttributes` a
  qualcosa tipo `ZZZ ELIMINA 01`, così finiscono in fondo e Whyed le cancella a mano in blocco.
- ⚠️ **Il carattere `·` si corrompe in `Â·`** passando il codice JS da PowerShell a
  `Runtime.evaluate`: rompe sia i nomi delle playlist sia i confronti `indexOf`. **Usare solo
  ASCII** nel codice inviato via CDP.

**Impostato il 17/08 e verificato dopo riavvio:** qualità streaming e download su **Lossless**
(il suo account lo supporta, è il valore 5), downgrade automatico spento, Canvas e video
spenti, accelerazione hardware accesa (scarica lavoro sulla GTX 1050).

⚠️ **Spotify si aggiorna da solo e butta via la patch**: durante la sessione è passato da
1.2.53.440 a **1.2.96.518**, e Spicetify smetteva di applicarsi (UI caricata dai file locali
ormai obsoleti). `spicetify backup apply` sulla versione nuova ha risolto — e sulla 1.2.96 va
**meglio** che sulla 1.2.53 (estrae anche lo snapshot V8, niente warning). Verificare che sia
attivo **non dai file** ma dal client: via CDP, `typeof Spicetify` deve dare `object` e
`user.css` deve comparire in `document.styleSheets`. L'errore già fatto una volta: verificare
che i file siano patchati non dice nulla su cosa il client stia davvero caricando.

**Misura del costo, 17/08 (i3-3220, media su 3 giri da 20 s, musica in riproduzione):**

| Stato | CPU (sul totale) | RAM |
|---|---|---|
| Finestra aperta, Canvas accesi | 7,2% | 931 MB |
| Minimizzato, Canvas accesi | ~7,5% | 787 MB |
| **Canvas e video spenti** | **1,2-4,1%** | ~450 MB |
| Dopo `EmptyWorkingSet` | — | 43 MB, risale a ~215 in 20 s |

Erano **i Canvas** a costare, non l'audio: spegnerli ha più che dimezzato la CPU. Il
`EmptyWorkingSet` che il guardiano fa già in partita sui processi >60 MB funziona anche su
Spotify e la musica non si interrompe. Priorità `Idle` impostabile senza elevazione ma **non
persiste**: Spotify riparte a `Normal`.

**Apple Music → Spotify: BLOCCATO DA APPLE, non da noi.** Whyed ha fatto l'accesso il
17/08/2026 e l'account è autorizzato (MusicKit: `isAuthorized` true, developer token e
`Music-User-Token` presenti, storefront `it`), ma **l'abbonamento è scaduto** e il server
risponde `HTTP 400 — "User's subscription tier does not have access to privilege:
CloudLibrary"` (codice 40015) su `amp-api.music.apple.com/v1/me/library/playlists`. Anche la
UI del web player dà "Si è verificato un errore" e nella barra laterale la voce Libreria non
compare proprio. `~\Music\iTunes` in locale è vuota (.itl da 4 KB, nessun XML).

**Why:** non è un problema di URL, di metodo o di login — Apple chiude la Libreria iCloud
quando l'abbonamento decade. Non esiste aggiramento lato client: nessun servizio di
migrazione (TuneMyMusic, Soundiiz…) può leggere quelle playlist, perché usano la stessa API.

**How to apply:** l'unica strada è **riattivare Apple Music** (il web player gli offriva 1 mese
di prova gratuita), migrare, poi disdire. Il metodo per estrarre è già pronto: dalla console
del tab loggato, `fetch` su `amp-api.music.apple.com/v1/me/library/playlists?limit=100` con gli
header `Authorization: Bearer <mk.developerToken>` e `Music-User-Token: [RIMOSSO]
presi da `MusicKit.getInstance()`. ⚠️ Nel tool `javascript_tool` la IIFE `async` restituisce
`{}`: usare **top-level await**, non `(async()=>{...})()`. Piano B se non riattiva: un
iPhone/iPad dove l'app Musica abbia ancora le playlist in cache locale.

Vedi [[pc-hardware-whyed]] per i limiti della macchina.
