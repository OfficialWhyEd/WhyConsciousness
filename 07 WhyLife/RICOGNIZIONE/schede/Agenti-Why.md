# Agenti Why (sistema di agenti e skill, voce 113)
Stato: IMPLEMENTATO MA NON VERIFICATO (alcuni agenti vivi) — prova: 33 file agente in C:/Users/[utente]\.claude\agents, 4 hook registrati in settings.json, 3 STATO aggiornati il 17/11. Per gli altri non c'e prova di uso recente. Nessun agente lanciato da me.

1. Identita: la squadra di specialisti di Whyed. Un file .md per agente, una skill per dominio, hook che li risvegliano. [visto]

2. Dove sta
- Agenti: C:/Users/[utente]\.claude\agents (33 file). [visto]
- Skill: C:/Users/[utente]\.claude\skills (123 cartelle, compresa "synced"). [visto]
- Hook: C:/Users/[utente]\.claude\scripts (agenti-why, whydama, whydelusion, whylife, whynegotiation, piu contesto, scadenze, titolo). [visto]
- Mac, backup Windows, GitHub: non cercati.

3. Perche e nato: ogni tema grosso ha un agente con memoria propria, per non ripartire da zero dopo le compattazioni. [dichiarato in CLAUDE.md]

4. Problema che risolve: perdere il filo tra sessioni. L'agente ha dominio, regole e un file STATO.

5. Funzioni reali [visto]
- Tabella sotto. Gli agenti Why sono 21 su 33. Altri 12 vengono da plugin di terzi o da skill-creator.
- Hook registrati in settings.json: agenti-why, whydama, whydelusion, whylife, whynegotiation (piu contesto, scadenze, titolo). Tutti e 5 hanno il file hook.cjs.
- NON registrati: whyalbum, whyofferte, whyresearch, whyocto (nessun hook, o non trovati col nome). Quindi si risvegliano solo a mano.

6. Tecnologie: Markdown con frontmatter, hook Node (.cjs), modelli Claude (Sonnet/Haiku), Codex.

7. Test e risultati: nessun test trovato. Prova d'uso: date dei file e STATO (vedi tabella).

8. Cosa funziona / cosa no
- Vivi: WhyDama, WhyLife, WhyNegotiation, WhyDelusion (hook + STATO aggiornato 11-17/11).
- Agenti con data 07/11 (batch creato in un giorno solo): sono dichiarati, quasi tutti brevi (25-44 righe).
- Mix molto lungo (351 righe), Vally 181, WhyRig 209, Designo 221, WhyMotion 154: i piu ricchi, ma non toccati da settimane (Vally 16/08, WhyRig 21/08).
- Molti agenti citano un STATO nella cartella del progetto: in E:\Dev esistono le cartelle (WhyCremisi, WhyCode, WhyLive, WhyLocalLM, WhyMail-Recovery, WhyConsciousness) ma NON c'e STATO.md dentro. Solo WhyNegotiation e WhyOfferte lo hanno. [visto]

9. Maturita: 3/5. Struttura chiara e hook veri per 4-5 agenti. Mancano prove d'uso e STATO per meta squadra.

10. Competenze: progettare agenti con dominio e memoria, orchestrazione, hook, prompt in italiano, persona-per-progetto.

11. Personalizzabile per altri: si. Lo schema "agente + skill + STATO + hook" e riusabile per un cliente (es. negozio, studio, artista). [ipotesi]

12. Settori: musica, studi creativi, vendite e trattative, ricerca, assistenza personale.

13. Problemi aziendali: memoria tra sessioni, specialisti per ruolo, regole sempre rispettate. [ipotesi]

14. Lavoro mancante prima di un cliente
- Togliere dati personali: WhyLife, WhyDama, trattative reali, nomi e prezzi.
- Creare i STATO mancanti o toglierli dalle descrizioni.
- Registrare gli hook mancanti o dire che sono manuali.
- Provare 3-4 agenti con un caso vero e salvare il risultato.
- Separare "pacchetto generico" (WhyResearch, WhyOfferte, WhyNegotiation, Mixy) da quelli personali.

15. Potenziale commerciale: medio [ipotesi]. Un pacchetto di agenti generici + skill sarebbe vendibile come portfolio o kit. Quelli personali no. Niente prezzi.

16. Assistenza: aggiornare i prompt quando cambiano i modelli, rimettere in ordine i STATO, controllare gli hook dopo gli update di Claude Code.

## Tabella agenti Why (21)
Vivo = STATO o hook aggiornato recente. Scheda = esiste in schede\.

| Agente | Righe | Modificato | Memoria/STATO | Hook in settings | Scheda | Stato |
|---|---|---|---|---|---|---|
| mixy | 351 | 07/11 | skill audio-mixy | no | WhyMixy | dichiarato, ricco |
| designo | 221 | 13/10 | skill designo | no | no | dichiarato |
| whyrig | 209 | 21/08 | skill pc-whyrig | no | no (Paper lo cita) | fermo da 3 mesi |
| vally | 181 | 16/08 | skill valorant-vally | no | no | fermo da 3 mesi |
| whymotion | 154 | 14/10 | skill whymotion-kit | no | WhyMotion | dichiarato |
| whynegotiation | 79 | 07/11 | E:\Dev\WhyNegotiation\STATO.md (11/11) | si | WhyNegotiation | VIVO |
| whyofferte | 53 | 10/11 | E:\Dev\WhyOfferte\STATO.md esiste | no | WhyOfferte | dichiarato, con STATO |
| whydama | 44 | 05/11 | E:\Lavori\DAMA\STATO.md (17/11) | si | no | VIVO |
| whymicroeconomy | 41 | 07/11 | non verificato | no | no | dichiarato |
| whymacroeconomy | 40 | 07/11 | non verificato | no | no | dichiarato |
| whycremisi | 34 | 11/11 | STATO non trovato nel progetto | no | WhyCremisi | dichiarato |
| whyalbum | 33 | 07/11 | STATO non trovato | no | Musica-WhyEd | dichiarato |
| whylive | 33 | 07/11 | STATO non trovato | no | WhyLive | dichiarato |
| whyresearch | 32 | 07/11 | non verificato | no | no | dichiarato |
| whyalexa | 29 | 07/11 | STATO non trovato | no | WhyAlexa | dichiarato |
| whyconsciousness | 29 | 07/11 | STATO non trovato | no | WhyConsciousness | dichiarato |
| whylocallm | 29 | 07/11 | STATO non trovato | no | WhyLocalLM | dichiarato |
| whymail | 29 | 07/11 | STATO non trovato | no | WhyMail | dichiarato |
| whyobliter | 26 | 07/11 | STATO non trovato | no | WhyObliter | dichiarato |
| whycode | 27 | 07/11 | STATO non trovato | no | WhyCode | dichiarato |
| whylife | 25 | 13/11 | E:\Lavori\WHYLIFE\STATO.md (17/11, solo esistenza) | si | no | VIVO |

Gli altri 12 agenti (non Why, di terzi o generici): agent-creator, analyzer, builder, code-architect, code-explorer, code-reviewer, code-simplifier, comparator, director, explore, finalize, grader. Con i 21 sopra fanno 33.

## Skill
- Skill di Whyed (circa 30 cartelle) [visto]: audio-mixy, iwhy, lavoro-portfolio, opencode-cervello, pc-whyrig, valorant-vally, video-whyed, whatsed, why-agente-locale, why-agenti, whyccclode, whycode, whyconsciousness, whycremisi, whydelusion, whyed, whyed-lavori, whyed-ricerca-prima, whylife, whylocallm, whymail, whymemoria, whymotion-kit, whynegotiation, whyocto, whyofferte, whyoffice, whyresearch. Sono 28 con nome trovato. Skill e agenti senza skill: whydama, whyalbum, whylive, whyalexa, whymicro/macroeconomy, whyobliter, vally(skill con altro nome).
- Skill di terzi: circa 93 (123 meno le sue 28 meno "synced"): gsap, threejs, remotion, hyperframes, impeccable, motion-*, elevenlabs, superpowers e altre. Solo conteggio.
- Le skill whyed, whymemoria, whyocto, whyoffice: modificate 22/10. whyccclode: 24/09.

## Hook
- Presenti come file: agenti-why, whydama, whydelusion (hook, lib, segna), whylife, whynegotiation. Tutti registrati in settings.json (letto solo cercando i nomi). [visto]
- Non esistono hook per whyalbum, whyofferte, whyresearch, whyocto. [visto]
- Registro WhyDelusion: E:\Lavori\WHYDELUSION\REGISTRO.md esiste, 17/11. Dati non letti.

## Misura
- Agenti Why: 21. Skill sue: circa 28. Hook propri: 5.
- Vivi: 4 (whydama, whylife, whynegotiation, whydelusion come hook). Con STATO verificato: 3 piu WhyOfferte.
- Solo dichiarati: circa 15, soprattutto il batch del 07/11 (agenti corti senza STATO).
- Valore come prodotto: un kit "agenti + skill + hook" e un buon pezzo di portfolio. Vendibile dopo pulizia da dati personali. Meglio presentare 4-5 agenti provati (WhyNegotiation, WhyOfferte, WhyResearch, Mixy, WhyMotion) che 21 dichiarati.

Fonti lette: frontmatter e conteggi dei 33 agenti, ls skills e scripts, grep nomi in settings.json, 01-ELENCO.md riga 113, ISTRUZIONI-SCHEDA.md, Paper.md. Non lette: contenuti WhyLife/Dama/registro, skill interne.
Fonti non accessibili: nessuna. Non cercati: Mac, GitHub.
Licenze e dipendenze: agenti propri; plugin di terzi per code-*. Relazioni: WhyMixy, WhyNegotiation, WhyOfferte, WhyCremisi, WhyLive, WhyCode, WhyMail, WhyLocalLM, WhyObliter, WhyAlexa, WhyConsciousness, Paper (WhyRig).
