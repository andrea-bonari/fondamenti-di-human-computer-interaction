>[!note]
>L'interazione conversazionale è un paradigma in cui l'utente interagisce con la macchina tramite linguaggio naturale, attraverso testo o voce.
>
>Gli agenti conversazionali possono simulare personalità e atteggiamenti credibili, dialogo in linguaggio naturale ed empatia. Devono comprendere l'utente, generare risposte coerenti e mantenere il contesto.

Le tecnologie che permettono alla macchina di comprendere e rispondere costituiscono la conversational AI. Nell'architettura classica il Natural Language Understanding interpreta la richiesta identificando intenti ed entità, mentre il conversation manager mantiene lo stato della conversazione e i dati raccolti.

I chatbot sono applicazioni basate sull'interazione in linguaggio naturale, spesso sul canale testuale. Si classificano per modalità, testo o voce, dominio, aperto o chiuso, obiettivo, task-oriented o non task-oriented, e design, rule-based, retrieval-based o generativo. I rule-based chatbot usano regole create manualmente, logica se-allora o pattern matching tra richieste e risposte predefinite. Possono includere componenti grafici come bottoni, immagini o documenti.

I chatbot basati su Large Language Models sono generativi, variabili e poco spiegabili: per lo stesso input possono produrre output diversi e il processo è una black box. Questo rende difficile delimitare capacità e comportamenti.

### Interfacce vocali e agenti incarnati
>[!note]
>La Voice User Interface (VUI) è un'interfaccia conversazionale basata sulla voce. Il Personal Virtual Assistant è una VUI con forte aspetto sociale.
>
>Gli embodied agents sono agenti personificati: avatar virtuali, assistenti o agenti basati su AI e social robot.

I rischi funzionali comprendono rappresentazione errata delle capacità, difficoltà nel scoprire funzionalità, stato dell'attività errato, esecuzione errata e divulgazione di dati privati. I rischi sociali comprendono discriminazione per dataset sbilanciati, moderazione dei contenuti e relazioni parasociali. Esiste inoltre un costo nascosto legato a pratiche poco etiche nella raccolta dati e nella moderazione dei contenuti.

Le Guidelines for Human-AI Interaction organizzano 18 linee guida in quattro momenti:
- inizialmente: chiarire cosa il sistema sa fare e quanto bene.
- durante l'interazione: contestualizzare, mostrare informazioni pertinenti, rispettare norme sociali e ridurre i bias.
- in caso di errore: supportare invocazione, archiviazione, correzione, limitazione del servizio e spiegazione.
- nel tempo: ricordare, apprendere, adattarsi con cautela, favorire feedback granulare, comunicare conseguenze, offrire controlli globali e notificare cambiamenti.

### Progettazione conversazionale
>[!note]
>La progettazione conversazionale definisce quando usare la conversazione, l'agent persona e la user journey.
>
>Prima di usare la conversazione si verifica che i dialoghi siano brevi, che l'utente non possa usare lo schermo o abbia mani e vista occupate e che si senta a proprio agio a parlare.

I vantaggi della conversazione sono intuibilità, risparmio di tempo, multitasking ed espressione libera. La voce è più adatta in contesti privati.

L'agent persona definisce personalità, ruolo e tono dell'agente. La user journey descrive il flusso dell'interazione, con inizio, percorso ottimale, gestione degli errori e conclusione.

Le linee guida conversazionali richiedono task mirati, personalizzazione, trasparenza, riduzione del carico cognitivo, feedback chiari, privacy, rispetto delle norme dialogiche, coerenza, prevenzione e recupero dagli errori e controllo dell'utente. Le massime di Grice sono qualità, quantità, relazione e modalità: rispettivamente verità, né ridondanza né omissioni, pertinenza, chiarezza e non ambiguità.

Il prompt è l'insieme di istruzioni che guida il comportamento del modello:
1. istruzione: compito da eseguire.
2. contesto: informazioni o dati di supporto.
3. input: domanda o richiesta dell'utente.
4. indicatore di output: formato o tipo di risposta desiderato.

La conversazione va iterata e provata, come un copione, soprattutto per le interfacce vocali.
