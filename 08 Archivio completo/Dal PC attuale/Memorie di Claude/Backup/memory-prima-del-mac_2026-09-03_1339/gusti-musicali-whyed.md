---
name: gusti-musicali-whyed
description: "LEGGERE PRIMA DI CONSIGLIARE MUSICA — cosa ascolta e mixa davvero Whyed, ricavato dalla cartella dei suoi set, non dai dati Spotify"
metadata: 
  node_type: memory
  type: user
  originSessionId: 68e524be-7561-4e5c-bc1f-f192bec3fa71
  modified: 2026-08-18T09:30:34.329Z
---

**La fonte giusta dei suoi gusti è il disco, non Spotify.** La cartella dei brani che usa
quando mixa è `E:\Download\1 BASS HOUSE SERATE` — 360 file audio, divisi per serata/genere:
`Niteharts 2K25` (70), `NIGHT BASS` (50), `NEW BASS HOUSE` (36), `LIMITE HOUSE EMMERGENZA
RAGAZZE` (32), `SERATA DONEGAL` (26), `ALTRO` (17), `Bass House Bombs` (16), `SKRILLY FOJA
casual entrata` (16), `ALIEN BASS` (13), `EXTASY RADIO` (10).

**Cosa ascolta davvero:**
- **Night Bass / bass house UK:** AC Slater, Habstrakt, SQWAD, Badjokes, Hans Glader,
  Cloverdale, VOLAC, Qlank, Wax Motif, Taiki Nulight, MPH, Nautik, NuBass, Flava D, Redlight
- **Bass house / big room:** Julian Jordan, Marten Hørger, Matroda, Bleu Clair, Tchami,
  San Pacho, John Summit, HUGEL, TV Noise, WILL K, Blinders
- **Skrillex e giro:** Skrillex, Fred again.., Dog Blood, JOYRYDE, Eptic, Ray Volpe, Hamdi,
  Four Tet/KH, What So Not
- **Hardwave / "Nitehearts":** ISOxo, Knock2, pluko, RL Grime, Syzy, Starjunk 95, 2hollis,
  ericdoa, nate sib, dashstar\_
Segue su Spotify: Run The Trap., LOUD, BOYS NOIZE : CORE, Niteharts 2026, ALBV, The Artists
Union, Deep House Hits.

⚠️ **NON usare l'account Spotify per dedurre i gusti.** I "Brani che ti piacciono" contengono
solo 4 tracce (6Grammi, S2S, The Kid LAROI, BLVZE) e **Whyed ha detto esplicitamente che non
le ha mai ascoltate** — non sono sue. `me/top/artists`, `me/top/tracks`, `recently-played` e
`me/following` tornano **tutti vuoti**. Costruire una selezione su quei dati porta fuori
strada: la prima volta ho proposto phonk, hardstyle, hard techno, DnB e jersey club, tutta
roba che non c'entra niente.

**Why:** mixa per delle serate vere, quindi la sua selezione sta nei file, organizzata per
evento. I generi delle cartelle non sono tutti "suoi": `SERATA DONEGAL` (hip-hop, afrobeat,
reggaeton) e `LIMITE HOUSE EMMERGENZA RAGAZZE` (house latino, mashup commerciali) sono
materiale di servizio per il pubblico, non gusto personale. Ha detto lui: le deep/techno raw
"servivano per altro".

**How to apply:** per una selezione musicale, leggere i tag ID3 con `Shell.Application`
(`GetDetailsOf` indici 13=artista, 21=titolo, 14=album) — solo ~90 file su 360 hanno i tag,
per gli altri vale il nome del file. Poi cercare su Spotify con la GraphQL del client (vedi
[[spotify-spicetify]]): tasso di successo 189/200, e gli unici buchi sono mashup, bootleg e
VIP edit che su Spotify non esistono davvero.

**Playlist create il 18/08/2026** da quella cartella: `NITEHARTS 2K25 - set` (69 brani) e
`SERATE - Bass House` (120 brani).
