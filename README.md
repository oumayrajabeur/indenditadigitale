# Pipeline
La pipeline parte a ogni push sul branch "main" e pubblica il su Pages

### Controllo aggiunto:
- **Cosa controlla:** controlla se c'è la parola TODO e lorem ipsum nei file HTML
- **Cosa funziona:** allora, grep cerca la parola, poi if decide cosa fare e exit 1 blocca
- **Perché l'ho scleto:** per non pubblicare un sito incopleto
- **Come l'ho testato:** ho scritto la parola TODO nel file html, mi è uscito rosso, ma il sito funziona comunque grazie al update precedente. poi, dopo aver verificato che non funziona, ho tolto la riga del TODO e la spunta verde nel file html è ritornata verde.

### Strumenti di IA usati
-Claude
-Prompt:
1. Ho chiesto come creare una pipeline GitHub Actions che pubblica
    su GitHub Pages.
2. Ho chiesto di spiegarmi il controllo con grep, if ed exit 1.
