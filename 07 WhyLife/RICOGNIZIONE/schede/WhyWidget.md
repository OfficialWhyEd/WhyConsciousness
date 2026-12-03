# WhyWidget
Stato: IMPLEMENTATO MA NON VERIFICATO (codice C# e exe presenti, nessun test, non l'ho fatto girare) — prova: letti README, sorgenti in parte, git, gh; exe e compilazione non lanciati [visto].

ATTENZIONE: in E:\Dev ci sono TRE versioni diverse. Quella che Whyed usa davvero, secondo la memoria, e in E:\Lavori\widget.

1. Identita: widget per il desktop Windows con tessere stile Centro di Controllo iPhone. Sta sotto le finestre. Tasto per riprendere l'ultima sessione di Claude Code, ultime 3 sessioni, agenti, lista lavori, ponte per mandare appunti dall'iPhone.

2. Dove sta
- E:\Dev\WhyWidget: 43 file, 782 KB, ultima modifica 03/11/2026. Git con 2 commit: a553b62 del 04/09 (versione pubblica) e cc98c13 del 20/10 "WIP salvataggio 20/10 (non pubblicato)", su branch wip-2026-10-20. Nessun remote. Tre file modificati non salvati (Icone.cs, Programma.cs, Tessere.cs, circa 65 righe) [visto].
- E:\Lavori\widget: copia VIVA secondo la memoria widget-vero-dove-sta (17/09) [dichiarato]. Io ho visto: WhyWidget.exe 147 KB del 03/11, sorgenti C# 2245 righe in programma\, icona .ico, nessun git. Non confrontata riga per riga.
- Backup vecchio: E:\05 BACKUP\BACKUP WHYED da C\Dev\WhyWidget: 6 file, 1 commit a553b62 del 04/09, un solo WhyWidget.ps1 da 15,8 KB. E la versione v2 in bianco e nero, quella del primo giorno. Diversa da E:\Dev (che ha il ps1 da 16 KB come lo ha la v2 ma in piu exe, C# e parti).
- GitHub OfficialWhyEd/WhyWidget: PUBBLICA, branch main, ultimo push 24/09/2026. Contiene CLAUDE.md, CONSEGNA.md, CLAUDE-QUALITA.md, REGOLE-QUALITA.md, programma, parti, WhyWidget.ico, vetro.png [visto con gh]. Linguaggi: C# 98 KB, PowerShell 59 KB. Descrizione GitHub: widget "built like iPhone widgets: tiles of different sizes, data that expires". Mac: non cercato.
- Locale e GitHub NON coincidono: GitHub ha commit del 24/09 (README riscritto, consegna per sessione cloud) che il locale non ha (nessun remote, ultimo commit 20/10 mai pubblicato). Il README locale e ancora quello inglese del 04/09 (solo script ps1). Il locale ha anche WhyWidget.exe e file .bak nel git.

3. Perche e nato: idea di Whyed del 02/09/2026 notte, pannello "come Centro di Controllo iPhone" per riprendere sessioni, lanciare agenti, promemoria [dichiarato, memoria whypanel-widget].

4. Problema che risolve: tornare subito dove si era rimasti con Claude Code senza cercare la sessione. Per Whyed (dislessia e ADHD) un punto solo da cui ripartire.

5. Funzioni reali [visto nel README e nei sorgenti, non provate]
- Ora, RIPRENDI (claude --continue), ultime 3 sessioni col primo messaggio come titolo, agenti, DA FARE (legge http://localhost:4180/dati), collegati, tessera iPhone, lavori.
- WS_EX_TOOLWINDOW e HWND_BOTTOM: sta sul desktop, non in Alt+Tab.
- Ponte iPhone: Ponte.cs apre un TcpListener sulla porta 8787; dall'iPhone un comando rapido manda gli appunti al PC con una chiave nell'indirizzo [visto nel codice e nella guida].
- Icona nella barra, avvio con Windows nel registro, istanza unica (mutex) [visto in Programma.cs].
- Cinque tessere e stile "vetro liquido" della versione di E:\Lavori [dichiarato].

6. Componenti: PowerShell+WPF (versione script), C# WPF + WinForms compilato con csc di Windows via COMPILA.cmd, zero installazioni. HTTP locale. Nessun modello AI.

7. Test e risultati: nessun test. Non ho compilato ne avviato l'exe. Il CONSEGNA.md su GitHub chiede una build con GitHub Actions: workflow non visto, non so se esiste.

8. Cosa funziona / cosa no
- Funziona [dichiarato]: la versione di E:\Lavori e il widget che Whyed usa. Non verificato da me.
- Problemi [visto]: versioni sparse in tre posti, nessuna e la fonte unica; la WIP del 20/10 non e su GitHub; il README locale non descrive exe e ponte.
- Sicurezza: presente chiave e indirizzo di rete locale in "IPHONE - COSA DEVI FARE TU.md" (E:\Dev e E:\Lavori), file tracciato dal git locale. Su GitHub quel file non risulta nella lista, ma la cronologia locale va controllata prima di pubblicare altro.

9. Maturita: 3 su 5. Un prodotto personale usato, con exe e icona; manca la prova, la versione unica, il test e la build pulita.

10. Competenze: WPF e Win32 (finestre sul fondo), C# senza SDK, UI stile iOS, ponte iPhone-PC, design sistema di tessere, pubblicazione open source MIT.

11. Personalizzabile per altri: si, README dice posizione, colori, agenti, intervallo. Con C# serve ricompilare. Oggi molto legato a Claude Code e ai percorsi di Whyed.

12. Settori: sviluppatori con Claude Code su Windows, utenti ADHD che vogliono un punto di ripartenza, ufficio personale.

13. Problemi aziendali: nessuno diretto. Piccolo valore come strumento di produttivita per sviluppatori [ipotesi].

14. Lavoro mancante prima di un cliente
- Scegliere UNA cartella viva e riunire (E:\Lavori\widget contro E:\Dev), poi pubblicare la WIP.
- Compilare e provare l'exe, aggiungere test minimi e screenshot veri.
- Build con GitHub Actions, release firmata.
- Ripulire dai file .bak e dalla chiave nel file iPhone.
- Documentazione in inglese.

15. Potenziale commerciale: basso [ipotesi]. Utile come pezzo da portfolio e come base del pannello WhyOffice. Esistono molti widget quota per Claude Code (README stesso lo dice).

16. Assistenza e manutenzione: cambia il formato delle sessioni di Claude Code (.jsonl) e rompe il titolo; firewall per la porta 8787; aggiornamento di Windows.

Fonti lette: ISTRUZIONI-SCHEDA, schede WhyTFT, README e guida iPhone di E:\Dev (primi 30 righe), Programma.cs (40 righe), COMPILA.cmd, git log e status, file in E:\Lavori\widget (solo elenco e righe), memorie whypanel-widget, widget-vero-dove-sta, ponte-iphone-appunti (grep), gh repo view e contents, CONSEGNA.md su GitHub.
Fonti non accessibili o non aperte: Mac, workflow GitHub Actions, .cs di E:\Lavori\widget riga per riga, i file .ps1 di parti, memoria design-e-come-si-usa (solo grep). Exe non lanciato.
Licenze e dipendenze: MIT (LICENSE), nessuna dipendenza esterna. .NET Framework di Windows.
Relazioni: base della visione WhyOffice, legge E:\Lavori (segna.js) e le sessioni di Claude Code. Ponte iPhone collegato a ponte-iphone-appunti.
