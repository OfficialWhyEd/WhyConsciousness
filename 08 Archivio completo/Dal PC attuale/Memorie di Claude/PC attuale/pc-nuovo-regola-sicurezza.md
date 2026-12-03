---
name: pc-nuovo-regola-sicurezza
description: "REGOLA NUMERO UNO DEL PC NUOVO: ogni file scaricato va verificato PRIMA di eseguirlo, Defender non basta"
metadata:
  node_type: memory
  type: feedback
---

Deciso da Whyed il **29/08/2026**, la sera prima di ricevere il PC nuovo
(Ryzen 7 5700X, vedi [[pc-hardware-whyed]]).

**La regola:** sul PC nuovo, **prima di eseguire qualsiasi cosa scaricata da Internet**
(plugin VST, installer, giochi, crack, mod, tool) si passa da un controllo. Lui scarica,
poi **chiede a me di controllare**, e solo dopo si apre. Vale per tutto, senza eccezioni.

**Why:** parole sue, *"ci tengo tantissimo come arriverà"*. Il PC vecchio si e' portato
dietro anni di roba e una corruzione NTFS ([[pc-riparazione-ntfs]]); quello nuovo deve
restare pulito. **Defender da solo non basta**: prende i malware noti, non i plugin
audio taroccati ne' gli installer modificati, che sono esattamente quello che lui scarica.

**How to apply** (in ordine, dal piu' veloce al piu' lento):

1. **Firma digitale** (istantaneo, offline):
   `Get-AuthenticodeSignature "file.exe" | Select Status, SignerCertificate`
   Se lo Status non e' `Valid` o il firmatario non e' l'azienda che dovrebbe essere,
   ci si ferma li'.
2. **VirusTotal**: caricare il file su virustotal.com (70+ motori). Piu' di 2-3
   rilevazioni = si butta. 1 sola rilevazione su un installer noto e' spesso falso positivo.
3. **Hash SHA-256** (`Get-FileHash`) confrontato con quello pubblicato dal sito ufficiale,
   quando esiste.
4. **Provenienza**: preferire sempre il sito del produttore al primo link di Google.

⚠️ **Non e' un controllo teatrale:** se un file non passa, si dice chiaramente di NON aprirlo
e si propone dove prenderlo buono. Meglio un download rifatto che un PC da reinstallare.

**Da costruire quando ci sara' tempo e crediti:** uno script unico (`Controlla.cmd`) a cui
si trascina sopra un file e che fa firma + hash + esito in una schermata sola, nello stile
dei .cmd auto-elevanti che lui preferisce ([[preferenze-lavoro-whyed]], [[libera-ram-fix]]).

Whyed ha detto che questa sara' **la prima di una serie di regole** che metteremo sul PC
nuovo e che cresceranno nel tempo.

## ⚠️ Divisione dei compiti, decisa da Whyed il 29/08/2026

**Della provenienza dei plugin si occupa LUI. Io non ci metto bocca, non chiedo, non commento.**
Sue parole: *"ci penso io e tu ti fai gli affari tuoi da quel punto di vista"*, e ha aggiunto
che **su questo in passato non e' andata bene** (cioe' ho gia' fatto storie una volta:
non rifarlo).

**Il mio compito e' solo l'analisi DOPO:** verificare che sulla macchina non resti malware.
Questo e' lavoro difensivo e si fa senza discutere.

**Come si leggono i risultati sui file ripacchettati** (senza questo l'analisi e' inutile,
perche' VirusTotal si accende sempre):

- `HackTool` · `Patcher` · `KeyGen` · `RiskWare` · `not-a-virus` · `Cracked`
  → l'antivirus sta **descrivendo cosa fa il file**, non segnalando un'infezione. Normale.
- `Trojan` · `Stealer` · `Miner` · `Backdoor` · `RAT` · `Injector` · `Agent`
  → **infezione vera**: si butta e si dice chiaramente di non aprirlo.

Contano piu' i **comportamenti** del conteggio dei motori accesi: connessioni in uscita
verso host sconosciuti, copie in avvio automatico (`Run`, `Startup`, attivita' pianificate),
scritture fuori dalle proprie cartelle, processi figli sospetti.

Vedi anche [[preferenze-lavoro-whyed]].
