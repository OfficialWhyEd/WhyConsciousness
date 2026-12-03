---
name: login-[utente]-google
description: "Regola di Edo (2026-07-10): su qualunque sito che chiede accesso/registrazione durante candidature o automazioni browser, entrare SEMPRE con «Accedi con Google» come [EMAIL-OSCURATA] — mai creare account nuovi con altre email o password"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 1ca5bdfe-195b-4aac-8c87-6a00c26b865b
---

Quando si entra in un sito dal browser (candidature, ATS tipo Ashby/Greenhouse/Lever, job board, qualunque servizio) e serve un accesso o una registrazione: **sempre «Accedi con Google» con [EMAIL-OSCURATA]**, mai account con email diverse o password nuove.

**Why:** Edo vuole un'identità sola e tracciabile per tutte le candidature — account sparsi con email a caso significano risposte perse e recuperi password infiniti. Il suo Chrome (profilo "Default") è già loggato su quell'account, quindi il Google sign-in è a un click.

**How to apply:** aprire i link sempre nel Chrome personale (in [[project-whymail]] c'è `POST /api/browser/open` che seleziona il profilo giusto dal Local State); nei prompt per l'estensione Claude o nelle sessioni di browser automation, istruire: login via «Continue with Google» con [EMAIL-OSCURATA]; se il sito non offre Google sign-in, fermarsi e chiedere a Edo, mai inventare credenziali. La regola è codificata anche nel prompt di WhyMail (`buildBrowserPrompt`, punto 5, commit `04b4671`).
