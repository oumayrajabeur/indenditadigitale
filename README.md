# Target scelto

Come target principale abbiamo scelto dei giovani adolescenti, sia perché pensiamo che sia più importante che siano loro ad apprendere l'importanza dell'anonimato online, ma anche perché, essendo nostri coetanei, abbiamo deciso di favorirli. 


# Messaggio chiave

Il nostro messaggio chiave è "Da grandi poteri derivano grandi responsabilità". Una frase che chiunque ha sentito almeno una volta nella vita, al cinema, su TikTok, da un amico particolarmente ispirato, ma che pensiamo che si possa adattare alla perfezione a questo contesto. La frase non sta supportando l'anonimato, ma sta ci sta ammonendo delle resposabilità che tutti noi abbiamo con esso.


# Scelte comunicative

Il linguaggio scelto, in quanto rivolto ad adolescenti, è appositamente semplice e in alcuni tratti ironico, e cerca di catturare l'attenzione dell'utente con la simpatia prima che con i fatti.



# Pipeline
La pipeline parte a ogni push sul branch "main" e pubblica il su Pages

### I controlli

1. **Segnaposto**: con `grep` cerca "TODO" e "Lorem ipsum" nei file HTML.

   Se li trova, `exit 1` blocca la pubblicazione. Serve a non mettere online

   un sito con parti incomplete.

2. **Validazione HTML** (`html-validate`): controlla che l'HTML sia scritto

   bene (tag non chiusi, attributi mancanti). Ho lasciato spenta solo la

   regola sugli stili inline, perché non rompe il sito e spostarli nel CSS

   all'ultimo avrebbe rischiato di rovinare la grafica.

3. **Bilanciamento pro e contro** (Python): conta le voci nella card dei pro

   e in quella dei contro e blocca la pubblicazione se i numeri sono diversi.

   L'ho scelto perché la consegna chiede che il sito informi senza fare

   propaganda, quindi i due lati devono avere lo stesso peso.

4. **Controllo del README**: verifica che il README esista e che parli dei

   prompt usati, così non si dimentica la parte sull'intelligenza artificiale.

### Come ho testato i controlli

Per ognuno ho fatto fallire la pipeline di proposito e poi l'ho sistemata:

- TODO scritto in `index.html`: pipeline rossa, il sito è rimasto alla

  versione vecchia. Tolto il TODO: verde.

- Un `<img>` senza `alt` (e prima 7 errori reali trovati nel sito): rosso

  nello step di validazione. Corretto: verde.

- Una voce in più nella card dei pro: rosso, con "Pro: 4 Contro: 3" nel log.

  Tolta: verde.

- Parola "prompt" tolta dal README: rosso. Rimessa: verde.

Nella prima versione c'erano anche altri controlli (link rotti, accessibilità,

data nel footer). Li abbiamo tolti per tenere solo quelli che sappiamo

spiegare e far fallire a comando.
 


### Strumenti di IA usati da Oumayra
- Claude Sonnet 5.5

Prompt:
1. "Ti ho allegato le cose per fare il progetto TPS, quando capisci
  tu, spiegami."
2. "Dimmi tutto, quello che devo fare."
3. "Ma i comandi hanno sempre grep? Voglio qualcosa di originale."



### Strumenti di IA usati da Pietro
- ChatGPT-6

**Prompt:**
Regole e trucchi per un prompt efficacie

- Gemini 4 Hydrogen

**Prompt:**
Devo creare un sito internet per un compito di educazione civica. la consegna è l'identità digitale e l'anonimato online, e io devo esprimere la mia opinione in merito. Il mio pensiero è l'allegato. Il sito deve essere visivo, adatto a un pubblico di giovani adolescenti che non sanno come approcciarsi al mondo dei social network. Usa battute, ironia, cattura l'attenzione dell'utente. Mostra i pro e i contro, e spiega, come ho fatto io nel file .md, perché i pro dell'anonimato online hanno la priorità rispetto ai contro. Usa animazioni. se utilizzi dati o statistiche, dammi i link delle fonti, in modo che io possa verificarle. restituiscimi il codice sorgente completo.
