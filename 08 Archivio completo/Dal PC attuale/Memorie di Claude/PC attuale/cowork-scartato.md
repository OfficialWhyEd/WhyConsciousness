---
name: cowork-scartato
description: NON RIPROPORRE COWORK - scartato da Whyed il 28/08/2026, la VM non regge su 8 GB e 2 core
metadata:
  type: project
---

Whyed ha provato a configurare Cowork il 28/08/2026 e lo ha scartato. Non riproporglielo.

**Perche' non regge su questo PC:**
- Su Windows Cowork gira dentro una macchina virtuale, verificato nelle stringhe di `app-1.37937.3/resources/en-US.json` ("Cowork requires hardware virtualization", "Cowork requires Windows 10 build 2004 or later").
- La virtualizzazione e' **spenta nel BIOS** dell'HP p6-2300el: `Virtualizzazione abilitata nel firmware: No`, e `VirtualMachinePlatform` / `HypervisorPlatform` / `Subsystem-Linux` sono tutti Disabled. Solo lui puo' abilitarla, F10 all'avvio.
- Windows 10 Home non ha Hyper-V, ma non serve: bastano VirtualMachinePlatform + WSL2.
- Il blocco vero non e' il BIOS ma la RAM: 8 GB totali, ~3,4 liberi. La VM ne chiede 2-3. Vedi [[pc-hardware-whyed]] e [[pc-prestazioni-valorant]].

**Why:** Cowork gli darebbe una interfaccia grafica al posto del terminale, ma le stesse cose le fa gia' Claude Code senza VM di mezzo. Costo alto, guadagno quasi zero. E sarebbe il cantiere numero 21 su 20 gia' fermi, vedi [[ultimo-metro-conversione]].

**How to apply:** Se torna il discorso Cowork, la risposta e' no finche' non cambia PC o RAM. Ho cambiato posizione io stesso davanti ai numeri, dopo avergli detto di si' troppo in fretta: con lui l'onesta' sui numeri funziona meglio dell'entusiasmo.

**Cosa resta di buono:** `E:\Cowork` con dentro `CLAUDE.md` (regole di scrittura, come lavorare, le 3 cartelle `1-Lavoro` / `2-File` / `3-Fatto`). Funziona gia' con Claude Code, senza BIOS e senza VM. Non cancellarla.

**Nota utile sulla app desktop:** si aggiorna da sola ma la vecchia versione resta in esecuzione e sembra rotta. Se dice cose senza senso, chiudere tutti i processi `claude.exe` sotto `AppData\Local\AnthropicClaude` e riavviare dallo stub `claude.exe` nella radice.
