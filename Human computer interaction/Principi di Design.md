>[!note]
>- Modelli teorici: quadri di riferimento che spiegano il perché dell'interazione.
>- Principi: regole di medio livello che indicano il cosa progettare o valutare.
>- Linee guida: suggerimenti concreti che indicano il come in specifici paradigmi.

### Modelli teorici
>[!note]
>I modelli possono essere descrittivi, se spiegano l'interazione, o predittivi, se confrontano alternative con metriche di prestazione. Studiano anche le capacità umane: motorie, percettive e cognitive.
>
>L'action theory di Norman descrive l'azione in sette fasi: obiettivo, intenzione, sequenza di azioni, esecuzione, percezione, interpretazione e valutazione. Il golfo dell'esecuzione separa intenzione e azione; il golfo della valutazione separa percezione e obiettivo.

La legge di Fitts predice il tempo per raggiungere un bersaglio:
$$T = a + b \log_2\left(\frac{2D}{W} + 1\right)$$
dove $D$ è la distanza e $W$ la larghezza del bersaglio. I bersagli grandi e vicini sono più facili da selezionare. La legge si estende a 3D, XR, eye-tracking e puntamento non visivo, con vincoli aggiuntivi di profondità, precisione e feedback.

La legge di Hick-Hyman collega il tempo di decisione al numero di alternative:
$$T = a + b \log_2(n)$$
Più opzioni aumentano il tempo di scelta: nelle interfacce vocali conviene limitare le alternative a poche opzioni chiare.

Nel dialogo umano i turni hanno pause di circa 200–400 ms. Superata questa soglia, cioè la soglia di Doherty, l'utente percepisce attrito. Per questo servono feedback immediato, streaming dell'output e segnali di stato come LED, suoni e vibrazioni.

Il modello GOMS descrive goals, obiettivi, operators, azioni elementari, methods, procedure, e selection rules, criteri di scelta tra metodi. Nel Keystroke-Level Model gli operatori sono $K$ (tasto), $P$ (puntamento), $H$ (passaggio mano), $D$ (disegno), $M$ (preparazione mentale) e $R$ (attesa del sistema).

### Principi di design
>[!note]
>Le otto regole d'oro di Shneiderman sono:
>1. Coerenza.
>2. Usabilità universale.
>3. Feedback informativo.
>4. Chiusura dei dialoghi.
>5. Prevenzione degli errori.
>6. Reversibilità delle azioni.
>7. Controllo dell'utente.
>8. Riduzione del carico di memoria.
>
>I principi di Norman sono affordance, signifiers, mapping, feedback, conceptual models e constraints.

L'affordance indica proprietà che suggeriscono l'uso. I signifiers sono segnali percepibili che indicano dove agire. Il mapping è la relazione logica tra comandi ed effetti. Il feedback è la comunicazione continua sullo stato. I conceptual models sono modello semplificato del funzionamento. I constraints sono vincoli che impediscono azioni errate.

### Gestione dell'errore
>[!note]
>Un lapsus è un errore di esecuzione, prevenibile con vincoli e feedback. Un mistake è un errore di pianificazione, dovuto a un modello mentale errato.
>
>La gestione dell'errore comprende rilevazione, diagnosi, spiegazione e correzione, con backward recovery, per tornare allo stato iniziale, o forward recovery, per raggiungere l'obiettivo nonostante l'errore.

Le strategie di prevenzione sono error-tolerant design, forcing functions, input vincolati, conferme per azioni irreversibili e default innocui. Una forcing function vincola le azioni in modo che la mancata esecuzione di un passaggio impedisca il successivo. Un esempio è l'eliminazione di un repository che richiede di digitare il nome esatto del progetto.

Nelle interfacce basate su AI l'errore può nascere dall'utente, dal riconoscimento, dall'interpretazione, dal contesto o dall'azione autonoma dell'agente. Per gestire l'incertezza si usano conferma implicita per azioni reversibili, disambiguazione, conferma esplicita per azioni critiche, cambio di modalità e riparazione mirata che conserva le informazioni già comprese.

### Multimodalità, agenti AI e linee guida
>[!note]
>Un sistema multimodale dovrebbe garantire equivalenza, complementarità, coerenza, sincronizzazione e continuità.
>
>Un agente AI percepisce il contesto, pianifica, mantiene memoria e usa strumenti per raggiungere obiettivi. Con l'aumentare dell'autonomia crescono le conseguenze: il sistema deve mostrare ragioni e alternative, fornire anteprime e conferme, consentire interruzione e annullamento e registrare la cronologia.

Le linee guida e i design system, come WCAG, HIG, Material, Fluent e HAX, forniscono soluzioni riutilizzabili e un linguaggio comune. I dark pattern sono design ingannevoli che manipolano l'utente: autoplay, infinite scrolling, disiscrizione difficile, confirm-shaming, falsa antropomorfizzazione, sycophancy e nudging occulto.
