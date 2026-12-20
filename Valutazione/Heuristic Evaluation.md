>[!note]
>La valutazione euristica è un metodo di ispezione sviluppato da Jacob Nielsen: un piccolo gruppo di esperti, in genere 3–5, analizza il progetto alla ricerca di problemi di usabilità, guidato da un insieme di euristiche.
>
>Un'euristica è una regola empirica che guida una decisione di progettazione o la valutazione di una decisione già presa.

È nota anche come discount usability: è veloce, economica e applicabile a qualsiasi fase della progettazione.

Jacob Nielsen propone 10 euristiche:
1. Visibility of system status: il sistema informa l'utente su ciò che accade.
2. Match between system and the real world: linguaggio e concetti familiari.
3. User control and freedom: possibilità di uscire e annullare.
4. Consistency and standards: coerenza con convenzioni e piattaforma.
5. Error prevention: prevenire gli errori.
6. Recognition rather than recall: ridurre il carico di memoria.
7. Flexibility and efficiency of use: supportare novizi ed esperti.
8. Aesthetic and minimalist design: eliminare informazioni irrilevanti.
9. Help users recognize, diagnose, and recover from errors: messaggi chiari e costruttivi.
10. Help and documentation: aiuto facile da cercare e focalizzato sul task.

Nessun valutatore trova tutti i problemi: anche il migliore individua solo il 35–50% dei problemi, e valutatori diversi trovano problemi diversi. Il numero di problemi individuati da $i$ valutatori indipendenti è:
$$PF(i) = N\left(1 - (1-l)^i\right)$$
dove $N$ è il numero di problemi esistenti e $l$ è la probabilità che un valutatore individui un problema. Circa 5 valutatori individuano il 75% dei problemi.

La valutazione si svolge in quattro fasi:
1. Preparazione: fornire al valutatore dominio, scenari e informazioni sul prototipo.
2. Valutazione individuale: analizzare i task con ciascuna euristica.
3. Confronto: condividere i risultati e definire il severity rating.
4. Debriefing: discutere con il team di progettazione e scrivere il report.

Per ogni problema il report indica dove si trova, il problema, il principio violato, la possibile soluzione e la severità. È utile allegare screenshot e descrivere ogni problema separatamente.

La gravità dipende da frequenza, impatto e persistenza:
- 0: nessun problema.
- 1: problema cosmetico.
- 2: problema minore.
- 3: problema grave.
- 4: catastrofe dell'usabilità, da risolvere prima del rilascio.

I rating individuali sono poco affidabili: si usa una classifica consensuale o la media.

### Cognitive walkthrough
>[!note]
>Il cognitive walkthrough analizza passo dopo passo una sequenza di azioni per valutare quanto il sistema sia facile da imparare.
>
>Per ogni passo si risponde a quattro domande:
>- D1: l'azione corrisponde all'obiettivo dell'utente?
>- D2: l'utente vede che l'azione è disponibile?
>- D3: capisce che è l'azione giusta?
>- D4: capisce il feedback dopo l'azione?

### Euristiche per l'AI
>[!note]
>Per i sistemi basati su AI si considerano anche modelli mentali, fiducia e verifica, loop di articolazione, scopribilità, adattamento task-interfaccia, traiettorie d'uso, varietà degli utenti e metodologia di valutazione.
