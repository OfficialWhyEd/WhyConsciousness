---
name: feedback-prompt-browser-selfcontained
description: "Ogni prompt per agente-nel-browser (Sonnet su form/candidature) deve pre-riempire OGNI campo con un solo STOP esplicito, altrimenti l'agente si ferma e chiede"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 6f085378-2ead-494d-b9e3-191d39333c71
---

Quando preparo un prompt per un agente che compila form/siti nel browser
(es. Sonnet-in-Chrome su una candidatura Airtable/Greenhouse), il prompt deve
essere **self-contained**: ogni campo ha già la risposta dentro, e c'è **un
solo STOP esplicito** per ciò che è davvero impossibile pre-riempire.

**Why:** il 2026-07-12, sul form Anthropic Fellows, Sonnet si è fermato con 9
domande perché il KIT non copriva quei campi. Round-trip sprecato, Edo confuso
dalle mie contro-domande. Edo: «il prompt deve già avere tutte le informazioni
se no Sonnet si incarta — questo è un buonissimo esempio [di cosa NON fare]».

**How to apply:**
- Pre-compila TUTTO: Yes/No, checkbox, testi liberi per esteso, numeri con
  spiegazione, logistica. Niente «poi te lo mostro» se posso deciderlo con
  default onesti.
- Marca UN solo STOP, netto, per l'unica cosa non pre-riempibile (es. referenze
  con email reali) + istruzione «lascia vuoto, non inventare, non inviare».
- Consegna a Edo un **blocco copia-incolla** nell'ordine esatto delle domande
  dell'agente, non domande astratte. Se devo chiedere a Edo, chiedo cose
  concrete e poche, non meta.
- Le **referenze** sono un blocco RICORRENTE nelle candidature: Edo non ha
  email di referenze pronte. Tenere una lista referenze (nome+email+contesto)
  è un cantiere aperto da risolvere una volta per tutte. Vedi
  [[project_anthropic_fellows_application]] e [[project_whymail]].
- Stesso principio vale per le **email di candidatura**: oneste, personalizzate
  al 100% sull'annuncio, mai frasi fotocopia (vedi [[project_whymail]]).

**REGOLA STANDING di Edo (2026-07-12):** ogni volta che Edo porta domande o
richieste da compilare (da Sonnet, da un form), la mia risposta è DIRETTAMENTE
il prompt/blocco pronto da incollare a Sonnet — e me lo salvo (file progetto +
memoria). Niente domande astratte, niente giri: prompt pronto + salvato, subito.
Contesto: Edo è frustrato perché finisce a usare me invece del bottone WhyMail;
il generatore va tenuto abbastanza buono da bastare da solo.
