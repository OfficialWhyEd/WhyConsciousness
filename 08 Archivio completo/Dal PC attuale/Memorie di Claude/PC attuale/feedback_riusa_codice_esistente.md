---
name: feedback-riusa-codice-esistente
description: "Prima di costruire UI/effetti da zero, cercare e adattare codice open source esistente (21st.dev, GitHub, WebSearch/WebFetch)"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 8a82b838-78c6-4501-a417-53807ea8be1f
  modified: 2026-07-19T04:11:02.495Z
---

Quando devo costruire un effetto/componente UI (es. liquid glass, animazioni, loader), NON partire da zero reinventando: prima cercare implementazioni già pronte su **21st.dev**, **GitHub** (tantissime repo open source), via WebSearch/WebFetch. Adattarle e MIGLIORARLE, non copiarle uguali.

Se Edo manda un codice o una repo specifica, **usare quel codice esattamente come l'ha mandato**: se lo manda è perché è sicuro che sia quello giusto. Adattarlo al progetto, non sostituirlo con una propria versione.

**Why:** rifare da zero spreca un sacco di token e tempo, e spesso produce qualcosa di peggiore di soluzioni collaudate già esistenti. "È inutile riscrivere la Divina Commedia quando esiste già — semmai vai OLTRE." Il valore aggiunto è prendere il meglio che esiste e renderlo ancora migliore/più assurdo, non ricostruire la base.

**How to apply:** all'inizio di un task di design/effetti, fai una ricerca (21st.dev inspiration/refiner, WebSearch "X react github", WebFetch della repo) PRIMA di scrivere codice. Mantieni il contesto di cosa è già stato costruito e amato (es. il liquid glass della text bar) e non smontarlo per inseguire un singolo artefatto: risolvi il problema mantenendo l'effetto.

Collegato a [[feedback-ricerca-proporzioni-vivo]] e [[project-whychat]]. La text bar del composer è la cosa più importante in assoluto di WhyChat.

## DOTTRINA DEL SEME (rinforzo forte — Edo, 2026-07-17, su bikegreen)
Edo l'ha ribadito come REGOLA FERREA, con un'immagine precisa: **cercare un asset/repo/modello che esiste già e farlo crescere è come piantare un SEME; costruire da zero è come creare persino il seme — più difficile e peggiore.** Internet è "sommerso" di roba gratis e fatta bene, letteralmente a portata di mano.

**Prima di fare QUALSIASI cosa da zero — icone animate, animazioni, componenti, modelli 3D, asset — CERCA sempre:** GitHub (repo interessanti), Hugging Face, Sketchfab/Poly Haven (3D GLTF/GLB), 21st.dev/magic MCP, librerie di icone animate (Lottie, Lucide, ecc.), WebSearch. Prendi ciò che serve come seme e fallo crescere/migliorare.

Esempio concreto del perché: la bici 3D procedurale aveva la RUOTA che gira FUORI ASSE con proporzioni sbagliate — un modello vero (GLB) l'avrebbe risolto in un colpo, invece di aggiustare box a mano. Aggiustare a mano = costruire il seme.

**Non incaponirsi/girare intorno ai piccoli dettagli fatti a mano.** L'importante è sempre cercare asset di tutto (repo, HF, modelli, icone). Strumenti disponibili anche: webkimi/kimi-webbridge per navigare e trovare roba. Collega: [[feedback_taste_no_strada_facile]], [[feedback_21stdev_primo]].

## Vale anche per le MIE operazioni, non solo per il codice (Edo, 2026-07-19)
Prima di fare un'operazione a mano con tanti passaggi/token (download da siti, scraping, automazioni browser, conversioni), **cerca prima una skill già installata o un tool/CLI open-source che la fa in pochi token e in modo intelligente**. Esempi: kimi-webbridge (usa il browser reale con le sessioni di Edo), CLI dedicate (gh, wrangler, sketchfab-dl e simili via npx/pipx), skill del catalogo. Il riflesso giusto: "esiste già uno strumento per questo?" PRIMA di iniziare, non dopo aver sbattuto contro il metodo manuale. Stesso principio del seme, applicato al mio stesso lavoro.
