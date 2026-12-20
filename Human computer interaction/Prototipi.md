>[!note]
>Secondo la norma ISO 9241-210, un prototipo è una rappresentazione, anche limitata, di un prodotto o sistema utilizzabile a scopo di valutazione.
>
>I prototipi si classificano per:
>- fedeltà: bassa o alta.
>- scopo: analisi esperta, confronto con linee guida, test con utenti.
>- durabilità: usa-e-getta o evolutivo.
>- completezza: numero di funzionalità implementate.

Prototipare rende esplicite le decisioni di progetto, consente di esplorare concept diversi, ottenere feedback precoce e migliorare le specifiche.

### Tipi di prototipi
>[!note]
>Un prototipo su carta è un mockup disegnato a mano, con più fogli che rappresentano schermate e menu. Una persona simula il computer.
>
>I wireframe sono schermate statiche in bianco e nero che rappresentano il flusso di un compito.
>
>I prototipi high-fidelity hanno layout, colori e grafica vicini al prodotto finale.
>
>Nella tecnica Wizard-of-Oz, un operatore umano simula il comportamento del sistema mentre l'utente interagisce con un mockup.

Il prototipo su carta è veloce, economico e facile da modificare. Permette di testare modello concettuale, funzionalità, navigazione, terminologia e contenuti, ma non layout, tempi di risposta o esplorazione. I mockup interattivi del tipo clicca e non interagisci sono utili per testare la comprensione dell'interfaccia e del flusso, ma non il comportamento reale dei widget.

I prototipi high-fidelity servono a valutare visual design, feedback, efficacia ed efficienza, ma sono più costosi e possono comunicare uno stato di design già consolidato.

La tecnica Wizard-of-Oz è utile per simulare tecnologie non ancora disponibili. Richiede mockup, regole di comportamento del mago e almeno due ricercatori; rischia di essere troppo ottimista.

Esistono anche prototipi fisici e di physical computing, realizzati con Arduino o BBC micro:bit, e strumenti di rapid prototyping per agenti conversazionali, come Voiceflow e Dialogflow.

### Nodi di interazione
>[!note]
>Un nodo di interazione è uno stato riconoscibile dell'interfaccia, come una schermata, una finestra modale o una scheda, in cui l'utente osserva informazioni e compie azioni.
>
>Non bisogna mappare ogni sotto-task in una schermata separata: si creerebbe frammentazione, aumenterebbe il carico cognitivo e si confonderebbe il dominio del problema con la soluzione tecnologica.

L'HTA descrive il dominio del problema; i nodi traducono i task in schermate, stati e raggruppamenti. Il passaggio si articola in quattro fasi.

Il filtro dei task classifica le foglie HTA:
- cognitivi: non generano schermate, ma supporti informativi come tabelle, filtri e badge.
- fisici o esterni: diventano vincoli o requisiti di tempo.
- interattivi: candidati a diventare nodi o controlli UI.

Il chunking raggruppa i task in nodi coerenti:
- per obiettivo: task dello stesso sotto-obiettivo stanno nello stesso nodo.
- per prossimità temporale e dati condivisi: azioni ravvicinate sugli stessi dati restano nello stesso nodo.
- punti di rottura: nuovo nodo solo se cambia il contesto, serve elaborazione complessa o c'è un'azione irreversibile.

I piani HTA diventano flussi di navigazione:
- sequenza fissa: wizard o stepper.
- scelta esclusiva: bivio o tab.
- esecuzione libera: hub, dashboard o menu.
- condizione o ripetizione: ciclo con stato.

I controlli UI si ricavano analizzando i task grammaticalmente:
- sostantivi: oggetti e contenitori UI, come card, liste, tabelle, campi e badge.
- verbi: azioni, trigger e controlli, come pulsanti, checkbox, slider, toggle e link.

Ogni schermata, transizione e controllo del prototipo deve poter essere giustificato da un task reale dell'utente.
