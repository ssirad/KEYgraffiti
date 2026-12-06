# KEYgraffiti

Dipingi graffiti sul muro vero con le mani, in realtà aumentata.

## Cosa c'è nel progetto

| File | A cosa serve |
|---|---|
| `index.html` | l'app |
| `manifest.webmanifest` | nome, icona e colori dell'app |
| `sw.js` | fa aprire l'app più velocemente e anche con poca rete |
| `icons/` | icone dell'app |
| `fonts/` | i font street (Sedgwick Ave Display e Permanent Marker, licenze libere) |
| `codemagic.yaml` | le istruzioni per Codemagic, che trasforma l'app in un APK Android |

## Creare l'app Android con Codemagic

Il progetto Android non sta nel repository: Codemagic lo crea da zero a ogni build con Capacitor,
partendo dai file qui sopra.

1. Vai su [codemagic.io](https://codemagic.io) ed entra con il tuo account GitHub.
2. Premi **Add application**, scegli il repository **KEYgraffiti** e come tipo di progetto **Other**.
3. Codemagic trova da solo il file `codemagic.yaml` e il workflow **KEYgraffiti Android (APK di prova)**.
4. Premi **Start new build**. Dopo qualche minuto, nella pagina della build, scarichi il file `.apk`.

Ogni volta che carichi modifiche sul ramo `main` di GitHub, Codemagic rifà l'APK da solo.

## Installare l'APK sul telefono

1. Copia il file `.apk` sul telefono Android (o scaricalo direttamente dal telefono dalla pagina di Codemagic).
2. Aprilo: il telefono chiede di permettere l'installazione da questa fonte, conferma.
3. La prima volta che apri KEYgraffiti concedi l'accesso alla fotocamera e ai sensori di movimento.

## Aggiornare l'app

Modifica i file, fai commit e push su `main`: Codemagic crea il nuovo APK, che installi sopra quello vecchio.

## Ancora da fare

- **Icona:** per ora l'app installata ha l'icona standard di Capacitor, non la bomboletta.
- **Play Store:** l'APK attuale è di prova. Per pubblicare serve una versione firmata (file `.aab`)
  e un account sviluppatore Google (25 dollari una volta sola). Per gli account personali nuovi
  Google chiede anche un periodo di test con altre persone prima della pubblicazione.
