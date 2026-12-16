# Pipeline
La pipeline parte a ogni push sul branch "main" e pubblica il su Pages

### Controllo aggiunto:
- **Cosa controlla:** controlla se c'è la parola TODO e lorem ipsum nei file HTML
- **Cosa funziona:** grep cerca la parola, poi if decide cosa fare e exit 1 blocca
- **Perché l'ho scelto:** per non pubblicare un sito incompleto
- **Come l'ho testato:** ho scritto la parola TODO nel file html, mi è uscito rosso, ma il sito funziona comunque in quanto la pipeline pubblica la versione precedente, ancora funzionante. Successivamente, dopo aver verificato che non funziona, ho tolto la riga del TODO e la spunta nel file html è ritornata verde.

### Strumenti di IA usati
-Claude
-Prompt:
1. Ho chiesto come creare una pipeline GitHub Actions che pubblica
    su GitHub Pages.
2. Ho chiesto di spiegarmi il controllo con grep, if ed exit 1.