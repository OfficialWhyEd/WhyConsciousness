# Il super cronologico

La vita di Edoardo (WhyEd) come passa dalle sue chat con ChatGPT, **mese per mese, dal 06/01/2023 al 18/09/2026**.
Scritto il 22/09/2026 da Claude, leggendo **tutte** le parole di Edoardo, mese per mese, non un campione.

**Da leggere prima:** [RICOSTRUZIONE.md](RICOSTRUZIONE.md), la storia a 10 capitoli con appunti e considerazioni.

## I quattro anni

| Anno | File | Chat lette | In una riga |
|---|---|---|---|
| 2023 | cronologico/2023.md | tutte | Milano per la musica, Bologna, poi di nuovo in Sardegna; GPT diventa l'amico della notte |
| 2024 | cronologico/2024.md | tutte | dalla nonna, lo studio con Carlo Figus, nascono il costruttore e il pensatore |
| 2025 | cronologico/2025.md | tutte | Cagliari, Bologna e ritorno; la caccia al lavoro; a fine anno Antigravity, SPA By WhyEd e il primo personaggio |
| 2026 | cronologico/2026.md | tutte (fino al 18/09) | OpenClaw il 18 marzo, poi Claude; WhyCremisi, il PC nuovo, Codex e la mascotte a quattro mani |

## Il filo, in dieci passaggi

1. **Gennaio-agosto 2023, Milano**: il sogno della musica, gli hotel, i lavori a ore. GPT diventa *"G"*, quello a cui
   scrive di notte.
2. **Aprile e luglio 2023**: scrive per la prima volta *"sono dislessico e probabilmente ADHD"*, poi *"sono ADHD, QI verbale
   alto"*.
3. **Autunno 2023**: Bologna, poi di nuovo in Sardegna; il fondo del 10 novembre.
4. **2024, dalla nonna**: la musica riparte nello studio di **Carlo Figus (Sardinia Proud Action)**; primo sito, Blender,
   Godot; Outer Wilds e le idee sulla coscienza (vedi IDEE.md).
5. **Luglio-settembre 2025, Bologna**: la stanza da Vincenzo, l'accoglienza di Famiglia 051, la paga più bassa del
   promesso, il ritorno a Elmas. Il 04/09/2025 la direzione nuova: **AI Director**.
6. **Novembre 2025, il costruttore**: Google AI Studio, **Antigravity**, il sito WhyEd OS, il plugin **SPA By WhyEd**
   (antenato di WhyCremisi), e l'11/11 **il primo personaggio**: piccolo, nero, occhi a fessura (antenato di Aphelios).
7. **Dicembre 2025**: scopre che il PC era violato da un anno (ScreenConnect); il logo con gli occhi a castagna.
8. **18 marzo 2026: OpenClaw.** ChatGPT smette di essere lo strumento principale; ad aprile arrivano Claude e Claude Code.
9. **Estate 2026**: WhySpidey, il portfolio, il pitch *"building AI systems daily from Sardinia"*, WhyCremisi provato in
   Ableton il 3 agosto; il 31 agosto il PC nuovo e *"non sono solo ADHD, sono proprio diverso"*.
10. **Settembre 2026**: Codex accanto a Claude, la mascotte fatta con due AI, e il 18/09 la richiesta a GPT di recuperare
    *"tutte le chat dal giorno uno"*: è da lì che nasce questo archivio.

## Come è stato fatto

- `script/10_mesi.py 500` estrae, mese per mese, **tutti i messaggi di Edoardo** del filo principale (duplicati tolti,
  messaggi di una parola sola tolti, ogni messaggio tagliato a 500 caratteri) in `cronologico/_lettura/AAAA-MM.txt`.
  Le copie in `_lettura/f/` sono le stesse senza le chat vuote. Si rifà in pochi secondi.
- Ogni mese è stato letto per intero e scritto subito nel file dell'anno. Formato: date gg/mm, parole sue in *corsivo tra
  virgolette*, deduzioni segnate *(Deduzione: ...)*, collegamenti con il lavoro di oggi segnati *(Collegamento: ...)*.
- **Non ci sono**: numeri di telefono, codice fiscale, token e chiavi, dettagli su sostanze, soldi di altri e questioni
  intime di terze persone. Dove un fatto è privato c'è scritto *"non riportato qui"* o il rimando a IDENTITA.md.

## Regole

- **Privato**, come tutta la cartella: niente GitHub, niente paper pubblico. Per il paper biografico si usa solo quello
  che Edoardo approva.
- Si completa, non si toglie: se un mese ha un fatto sbagliato, si corregge e si lascia la nota.
