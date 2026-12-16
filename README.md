# Target scelto

Come target principale abbiamo scelto dei giovani adolescenti, sia perché pensiamo che sia più importante che siano loro ad apprendere l'importanza dell'anonimato online, ma anche perché, essendo nostri coetanei, abbiamo deciso di favorirli. 


# Messaggio chiave

Il nostro messaggio chiave è "Da grandi poteri derivano grandi responsabilità". Una frase che chiunque ha sentito almeno una volta nella vita, al cinema, su TikTok, da un amico particolarmente ispirato, ma che pensiamo che si possa adattare alla perfezione a questo contesto. La frase non sta supportando l'anonimato, ma sta ci sta ammonendo delle resposabilità che tutti noi abbiamo con esso.


# Scelte comunicative

Il linguaggio scelto, in quanto rivolto ad adolescenti, è appositamente semplice e in alcuni tratti ironico, e cerca di catturare l'attenzione dell'utente con la simpatia prima che con i fatti.



# Pipeline
La pipeline parte a ogni push sul branch "main" e pubblica il su Pages

### Controllo aggiunto:
- **Cosa controlla:** controlla se c'è la parola TODO e lorem ipsum nei file HTML
- **Cosa funziona:** grep cerca la parola, poi if decide cosa fare e exit 1 blocca
- **Perché l'ho scelto:** per non pubblicare un sito incompleto
- **Come l'ho testato:** ho scritto la parola TODO nel file html, mi è uscito rosso, ma il sito funziona comunque in quanto la pipeline pubblica la versione precedente, ancora funzionante. Successivamente, dopo aver verificato che non funziona, ho tolto la riga del TODO e la spunta nel file html è ritornata verde.



### Strumenti di IA usati da Oumayra
- Claude Sonnet 5.5

Prompt:
1. Ho chiesto come creare una pipeline GitHub Actions che pubblica
    su GitHub Pages.
2. Ho chiesto di spiegarmi il controllo con grep, if ed exit 1.



### Strumenti di IA usati da Pietro
- ChatGPT-6

**Prompt:**
Regole e trucchi per un prompt efficacie

- Gemini 4 Hydrogen

**Prompt:**
Devo creare un sito internet per un compito di educazione civica. la consegna è l'identità digitale e l'anonimato online, e io devo esprimere la mia opinione in merito. Il mio pensiero è l'allegato. Il sito deve essere visivo, adatto a un pubblico di giovani adolescenti che non sanno come approcciarsi al mondo dei social network. Usa battute, ironia, cattura l'attenzione dell'utente. Mostra i pro e i contro, e spiega, come ho fatto io nel file .md, perché i pro dell'anonimato online hanno la priorità rispetto ai contro. Usa animazioni. se utilizzi dati o statistiche, dammi i link delle fonti, in modo che io possa verificarle. restituiscimi il codice sorgente completo.