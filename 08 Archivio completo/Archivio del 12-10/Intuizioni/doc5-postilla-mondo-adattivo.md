# POSTILLA — Il Mondo Che Si Adatta
## Documento 5 · complemento a BRIEF v3.0 e Documento 4

**Copre:** l'AI che modella il mondo attorno al giocatore · la casa come ancora · generosità basata sul bisogno · l'incastro con NPC vivi e con gli altri giocatori.

## I — Il principio
Ribaltamento: il mondo non è **dato** e attraversato, è **conseguenza** di chi lo abita. Il giocatore non trova un posto: **un posto diventa suo, e nel diventarlo cambia.** È la conclusione naturale di mondo stocastico + NPC con memoria + thread narrativi (v3, doc4).

**Attrito da dire subito:** "non ci sono limiti" è vero e magnifico in singleplayer. In multiplayer un mondo senza limiti di adattamento **cessa di essere condiviso** — e sparisce la cosa che lo rende incredibile (che un altro veda ciò che hai costruito). Soluzione: **non ridurre l'ambizione, stratificarla.** Pochi vincoli nel punto giusto rendono infinito tutto il resto.

## II — Il modello a tre strati
```
CANONICO   — geografia, fisica, regole, economia, tempo. Uguale per tutti. L'LLM NON lo tocca. È il terreno della condivisione.
SOCIALE    — costruzioni, NPC+memoria, thread narrativi, mercato, tracce, oggetti creati. Modificabile da chiunque, visibile a TUTTI. Autoritativo server-side. Qui vive il gioco.
PERSONALE  — missioni offerte, tesori destinati, ganci, tono NPC verso di te, densità eventi, dettagli estetici del tuo spazio, musica. Diverso per ciascuno, non contraddice mai gli altri.
```
**Regola che tiene tutto:** *lo strato personale può aggiungere e colorare, mai contraddire.* Un forziere può apparire *per te* in un anfratto inesplorato (non contraddice); NON può apparire in una stanza dove un altro guarda e non lo vede (crepa fatale).

**Test pratico universale:** *"Se due giocatori si raccontassero cosa è successo, le versioni si contraddirebbero?"* Sì → strato sociale o non si fa. No → strato personale, libertà totale.

## III — La casa come ancora
Costruire casa = l'atto più forte ("questo posto è mio") → **evento di prima classe del mondo**, non piazzare un oggetto. Entra nello strato **sociale** (la vedono tutti) ma diventa il **centro di gravità** dello strato personale del proprietario.
- **Immediato (sociale):** la zona prende un nome generato dall'LLM; si formano sentieri dove si cammina; gli NPC vicini registrano un abitante; compare sulle mappe altrui come luogo.
- **Progressivo (settimane):** la zona si specializza secondo l'attività (crei oggetti→mercanti; combatti→sfidanti/creature; enigmi→studiosi); flora/luce/palette si spostano; gli eventi cambiano natura.
- **Risultato:** dopo un mese, **guardando una zona si capisce chi ci vive senza incontrarlo.**
**Vincolo:** identità **derivata**, non improvvisata. Il mondo tiene contatori (creazioni, combattimenti, enigmi, tempo, visite); l'LLM li **veste** di nome/atmosfera. **Codice accumula, LLM racconta.**

## IV — Generosità basata sul bisogno
Richiesta: "se è povero, tesori più ricchi" = adattamento dinamico difficoltà (Left 4 Dead director, RE4 rank nascosto). Si fa, funziona, ben documentato. **Ma due trappole:**
1. **Diventa strategia:** se la povertà premia, impoverirsi è ottimale (gli amici lo scoprono in un pomeriggio). Correttivi: misurare la **traiettoria** non lo stato ("stai peggiorando nonostante ci provi?"); includere lo **sforzo** (tentativi, tempo, sconfitte); tetto rigido + rendimenti decrescenti; **aiutare con opportunità, non con oro** (enigma con buona ricompensa, NPC che offre lavoro, accesso a zona nuova → non gonfia l'economia).
2. **Se si vede, uccide il significato:** se il giocatore capisce di aver vinto per pietà, non ha vinto. ⚠️ In multiplayer la scoperta è **inevitabile** ("a te il boss ha fatto meno danni?"). Sfumatura: alcuni sistemi funzionano meglio se **espliciti** — probabilmente la strada giusta qui.
**Sintesi:** *nascondi il quanto, rendi onesto il che.* Il mondo può **dichiarare** di essere attento a te (un NPC che ti offre lavoro perché ti vede giù = splendido, non imbroglio). **Trasforma la compensazione statistica in relazione sociale.**

## V — Incastro con gli NPC
La casa entra nel **worldContext** degli NPC vicini → il GOAP genera obiettivi nuovi (mercante si avvicina, vicino diffidente si esprime, ladro pianifica) → gli NPC **agiscono** e cambiano di nuovo il mondo → l'LLM veste di dialogo. **Nulla di scritto:** emerge da obiettivi+stato. Il Director **non ordina agli NPC**: modifica il mondo che osservano (risorsa scarseggia, arriva una voce) e loro reagiscono. **Il Director muove il palcoscenico, non gli attori.**

## VI — Incastro con gli altri giocatori
Due giocatori, bisogni opposti: lo strato sociale è unico/uguale; il personale differisce solo in ciò che **non è verificabile incrociando le testimonianze** (quali ganci ricevi, opportunità, come ti trattano gli NPC, che musica senti). Il boss ha la stessa salute per tutti; può essere *te* che l'NPC avvisa del punto debole perché ne hai bisogno. **La differenza è nell'informazione e nell'attenzione, non nei numeri.**
Risultato: il mondo si **regionalizza da solo** (zona-mercato, zona-pericolo, zona-studio) e **i giocatori si visitano perché le zone altrui offrono ciò che le loro non hanno.** Il commercio nasce dalla geografia. *Non progetti l'interazione sociale: progetti l'adattamento del mondo, e l'interazione viene da sola.*
**Regola finale:** ogni giocatore ha un mondo che gli somiglia; nessuno ha un mondo che smentisce quello degli altri.

## VII — Rischi
| Rischio | Gravità | Mitigazione |
|---|---|---|
| Personalizzazione che contraddice il mondo condiviso | Critica | 3 strati + test delle testimonianze |
| Aiuto scoperto svuota le conquiste | Critica | Aiuto come relazione sociale, non drop |
| Impoverirsi = strategia ottimale | Alta | Traiettoria e sforzo, non stato; tetto |
| Tesori compensativi gonfiano l'economia | Alta | Opportunità, non oro (doc4) |
| Zone con identità instabile | Media | Contatori deterministici; LLM veste |
| Costo LLM esplode con adattamento continuo | Alta | Adattamento in background per zona, non per frame |
| NPC ridotti a marionette del Director | Media | Il Director muove il mondo, non gli attori |

## VIII — Come testarlo
**Costruisci una casa. Gioca una settimana. Fai entrare un amico nella tua zona senza dirgli niente.** Se capisce qualcosa di te guardando il posto → funziona. Se vede solo una casa nel nulla → l'accumulo è troppo lento/timido, va tarato.
Ordine: 1) la casa entra nel worldContext degli NPC vicini (basta questo per "il mondo mi ha notato"); 2) contatori + nome generato; 3) reazioni NPC via GOAP; 4) ganci personali dal Director sopra lo strato sociale invariato; 5) generosità basata sul bisogno **per ultima**, espressa da NPC mai da forzieri dal cielo.

*La regola dei tre strati vale retroattivamente su tutto ciò che è stato deciso finora.*
