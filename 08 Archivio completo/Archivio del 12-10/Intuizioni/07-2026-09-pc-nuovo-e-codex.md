# Settembre 2026: PC nuovo, una lista sola, e Codex in parallelo

*Settembre 2026, fino al 23*

## In breve

- Il 1° settembre il lavoro passa su un PC nuovo.
- Il 4 settembre la regola madre: la persona pensa a *cosa* fare, l'agente a tutto il resto.
- Nasce la lista unica `segna.js` e poi la "protesi mentale", che la tiene aggiornata da sola.
- Nasce Aphelios, la mascotte, prima in 2D poi con un rig vero in Godot.
- Dal 15 settembre Codex lavora in parallelo a Claude Code.
- In due settimane: WhyFruitFly, l'archivio completo delle chat di ChatGPT, e una slot machine online multiplayer.

## Cosa ha costruito

Il **1° settembre** il sistema passa sul PC nuovo. Primo giorno: Secure Boot, le luci RGB che non rispondono, e
**WhyOcchio**, un servizio che dà la webcam all'agente per vedere il mondo fisico. Il giorno dopo le luci
funzionano: bastava aggiornare il firmware del controller. Il 3 settembre la memoria del Mac passa sul PC via
Wi-Fi in 26 secondi.

Il **4 settembre** arriva la regola madre: *"io devo pensare principalmente a cosa c'è da fare, e tu il resto"*.
Nasce una lista sola, sempre nello stesso posto, toccata solo da `segna.js` con backup e annulla. Nasce il primo
**WhyWidget**, il pannello sul bordo dello schermo.

Il 9 settembre un mouse fermo a 125 Hz viene misurato (**WhyMouse**) e il telefono diventa una tastiera per il
PC con un ponte per gli appunti. Dal 10 settembre nasce **Aphelios**: un frammento di buco nero che si comporta
come una goccia d'inchiostro. Le pose si generano con Gemini, una chat nuova per ogni tentativo. Il 12 settembre
ha un nome, un rig e un cervello stocastico.

Dal **15 settembre** Codex lavora in parallelo a Claude Code fino al 14 ottobre. Codex costruisce le prime due
fasi di **WhyFruitFly**: il cervello completo del moscerino (FlyWire, circa 127 mila neuroni) e il corpo in
fisica girano sul PC, con un server in rete locale e un'interfaccia 3D apribile dal telefono.

Dal 16 settembre il sistema diventa più autonomo:

- **protesi mentale** (17/09): ogni messaggio viene registrato, un guardiano AI ogni 10 minuti estrae le cose da
  fare e toglie i doppioni, una rianalisi ogni mattina recupera quello che è sfuggito;
- **iWhy**: un agente che impara come vengono date le istruzioni, per proporre il passo successivo;
- **rig di Aphelios in Godot** (17/09): mesh unica con pesi fusi, niente più pezzi tagliati;
- **monitoraggio delle quote** di Claude e Codex nella statusline;
- **WhyCervello** (22/09): l'export completo di ChatGPT ricostruito, 3.004 chat verificate 10 su 10;
- **quadro a ottagono** (22/09): le 8 aree del lavoro in tempo reale;
- **Beats and Talk Slot** (23/09): una slot machine online, multiplayer, con database, classifica, chat globale
  e bot con memoria;
- **WhyBeatCut** (23/09): una canzone in una cartella diventa un video montato a tempo.

| Progetto | Obiettivo | Strumenti | Stato |
|---|---|---|---|
| WhyOcchio | Dare gli occhi all'agente | Python, webcam | Funzionante |
| Lista + WhyProtesi | Una lista che si tiene da sola | Node, SQLite, Groq, Gemini | In uso |
| WhyWidget | Il pannello sul desktop | C#, PowerShell | In uso |
| Aphelios | La mascotte e il suo rig | Gemini, Godot | Rig in corso |
| WhyFruitFly | Cervello e corpo del moscerino | Python, MuJoCo, React | Fasi 1-2 |
| WhyCervello | Archivio delle chat di ChatGPT | Python, SQLite | Completo |
| Beats and Talk Slot | Slot online per un podcast | Vercel, database, bot | Online |

## Come è cambiato il metodo

Settembre porta il metodo a un nuovo livello: **l'agente tiene la penna**. La persona non aggiorna liste,
non controlla il lavoro, non trova macerie. Ogni modifica ha un backup e una riga di storico.

Con Codex nasce il lavoro a due agenti. Le regole per non pestarsi i piedi:

- ogni agente ha la sua cartella o il suo worktree;
- non si toccano i file dell'altro;
- i compiti passano con un brief scritto (`COMPITO-CODEX.md`) e tornano con un report;
- le quote di tutti e due si guardano prima di assegnare un lavoro.

Il principio di Octopus: **un cervello, tanti tentacoli**. Modelli veloci per i compiti deterministici, modelli
forti per quelli difficili, e nessun agente fermo quando un altro ha finito la quota.

## Cosa si è rotto e cosa ha insegnato

L'8 settembre si scopre che gli aggiornamenti di Windows erano bloccati da uno script di controllo scritto ad
agosto, e che non c'era nessun backup. Il sistema viene alleggerito: da 180 a 96 skill, da 41 a 17 agenti.
Troppi strumenti rendono l'agente meno affidabile, non di più.

Il 12 settembre lo sfogo *"non fai quello che serve"*: il lavoro sembrava fatto ma non lo era, provato come lo
usa davvero la persona. La regola: **prima di dire "fatto" si prova e si guarda il risultato**.

Il 17 settembre un riordino del disco con collegamenti fatti male rompe delle clip di gioco. La regola:
un solo modo sicuro di creare collegamenti, e verificarli uno per uno.

Il costo per messaggio cresce e le quote finiscono prima. Il monitoraggio delle quote diventa parte del sistema,
non un controllo occasionale.

## Strumenti del mese

**Claude Code, Codex CLI, Godot, Gemini, Groq, Node, Python, SQLite, MuJoCo, FlyWire, React, Vercel, GitHub.**
