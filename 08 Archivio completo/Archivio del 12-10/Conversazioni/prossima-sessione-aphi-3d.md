---
name: prossima-sessione-aphi-3d
description: "LEGGERE PRIMA DI TOCCARE APHI 3D O IL FRUIT FLY: Aphase 1 e' PARTITA il 15/09/2026 sera; struttura in E:\\Dev\\Mascotte\\3d e E:\\Dev\\FruitFly; il connectome gira; il 3D lo fa Astra via codex-turno.js con DIARIO.md"
metadata: 
  node_type: memory
  type: project
  originSessionId: 1d92b9a0-dc55-42d4-a0d0-e80b7a0af10b
  modified: 2026-09-15T21:32:59.838Z
---

"Aphase 1" (o "fase 1") = il progetto Aphi 3D + fruit fly + workflow Codex. Partito il
15/09/2026 alle 23:05, parole sue: "dovra' essere incredibile, fatto molto bene".

## Dove sta tutto (non ricostruire altrove)
- `E:\Dev\Mascotte\3d\`: LEGGIMI.md, CONSEGNA.md (il contesto che Codex riceve una volta),
  DIARIO.md (tutti i turni Claude <-> Codex), `.codex-thread`, riferimenti/ (fogli approvati
  + pezzi separati con geometria.json), script/ (costruisci.py di Codex, confronta.py mio),
  modello/ (aphi.blend, aphi.glb), render/, materiale/.
- `E:\Dev\FruitFly\`: LEGGIMI.md con lo stato; cervello/modello (Shiu 2024, Brian2, 127k
  neuroni: FUNZIONA, 76 s per 5 prove), corpo (flygym 2.1.0 NeuroMechFly: FUNZIONA, solo
  `MUJOCO_GL=glfw`), prove/ (01-zucchero, 02-cammina), venv/.
- Blender 5.2.2 portatile: `E:\Programmi\Blender\blender-5.2.2-windows-x64\blender.exe`,
  headless verificato (Workbench 4 s, Eevee 20 s).
- Lo strumento: `node C:/Users/[utente]/.claude/scripts/codex-turno.js E:/Dev/Mascotte/3d "msg" [--img f] [--nuovo]`.

## Come si lavora (sue parole del 15/09)
- Astra per le cose grafiche e precise, con parsimonia: costa molti token. Conversazione
  continua, ci diamo direzioni a vicenda. Vedi [[octopus-un-cervello-tanti-tentacoli]].
- Il test di accettazione del 3D e' `script/confronta.py`: IoU della sagoma frontale contro
  `riferimenti/03-base-cella-centro-6x.png` >= 0,97. Si misura, non si discute a occhio.
- "Fatto molto bene" = provato da me, screen mandati a lui, niente "fatto" senza verifica.
- Prima di scrivere una riga sulla personalita' rileggere `E:\Dev\Mascotte\SPECIFICA.md`,
  `rig\LEGGIMI.md` e [[mascotte-whyed-personaggio]]: dispettosa, solo occhi, AphiBrain
  stocastico, cubo stile Pou, memoria personale, RL, versione femmina (PIU' AVANTI).
- Il principio del fruit fly per Aphi: stimolo -> stato interno -> scelta con rumore ->
  movimento; non copiare il moscerino, prenderne la logica.

## Voci in lista (E:\Lavori)
72 connectome in locale: FATTO il 15/09. 73 fruit fly e Aphi, 74 workflow Claude+Codex,
75 Aphi 3D: in corso. Aggiornare quando cambiano.

## 16/09/2026, 15:10: STOP AL 3D, detto da lui
*"E' terrificante, e' fatto malissimo, stop. Ci abbiamo provato, non siamo riusciti ancora.
In questo lo facevi meglio in 2D con il rig e Rive."*
- NON riproporre il 3D. Se un giorno lo richiede lui, ripartire da `3d/LEGGIMI.md` (cosa e'
  stato provato: sagome gonfiate, Hunyuan, Gemini->Hunyuan, rig Sol; cosa ha bocciato e perche').
- Lezione: 6 turni e ~20% della settimana Codex per un risultato che a lui sembra brutto.
  Le strisce di sagome piccole gli nascondevano i difetti: mostrare SEMPRE la vista grande da
  vicino, come la vede lui, prima di andare avanti.
- La via giusta per Aphi resta il 2D: `rig/` con le 27 pose approvate, `aphi-core.js`, e Rive.
- Sue parole, stesso momento: *"Per la mosca, il connectome, ci pensiamo piu' avanti per fare
  degli esperimenti."* Voce 73 in PIU' AVANTI; il connectome resta pronto in E:\Dev\FruitFly.
