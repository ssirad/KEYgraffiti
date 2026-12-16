# KEYgraffiti sul Google Play Store

Tutto quello che serve per pubblicare KEYgraffiti, nell'ordine in cui lo chiede la
[Google Play Console](https://play.google.com/console). I testi tra virgolette sono pronti da copiare.
Le parti in **[QUADRE]** sono da completare con i tuoi dati.

---

## 0. Prima di iniziare

- [ ] **Account sviluppatore**: 25 $ una volta sola, più la verifica dell'identità con un documento (1–3 giorni).
  Scegli l'account **personale**, a meno che tu non abbia una partita IVA o un'azienda.
- [ ] **Chiave di firma** caricata su Codemagic come `keygraffiti_upload` (vedi il README, sezione
  *Version for the Google Play Store*). Salva il file `.jks` e le password in un posto sicuro.
- [ ] **File `.aab`** creato dal workflow **KEYgraffiti Android (Google Play AAB)** su Codemagic.
- [ ] **Privacy policy online**, a un indirizzo pubblico (il testo è nella sezione 6).
- [ ] **12 tester** con un indirizzo Gmail per il test chiuso obbligatorio (sezione 9). Cercali subito:
  il test dura 14 giorni e non si può accorciare.

---

## 1. Crea l'app

**Play Console → Crea app**

| Campo | Cosa mettere |
|---|---|
| Nome dell'app | `KEYgraffiti` |
| Lingua predefinita | Italiano – it-IT |
| App o gioco | App |
| Gratuita o a pagamento | Gratuita (dopo non si può più rendere a pagamento) |
| Dichiarazioni | Spunta le norme per gli sviluppatori e le leggi sull'esportazione dagli Stati Uniti |

Il nome del pacchetto è `com.keygraffiti.app`: lo decide il file `.aab` al primo caricamento e
**non si può più cambiare**.

---

## 2. Scheda dello Store

**Crescita → Presenza nello Store → Scheda dello Store principale**

### Testi in italiano

**Nome dell'app** (max 30 caratteri)
> KEYgraffiti

**Descrizione breve** (max 80 caratteri)
> Dipingi graffiti sui muri veri con le mani, in realtà aumentata.

**Descrizione completa** (max 4000 caratteri)
> Prendi la bomboletta… senza bomboletta. KEYgraffiti usa la fotocamera del telefono per riconoscere le tue mani:
> unisci pollice e indice e spruzzi vernice sul muro che hai davanti, chiudi il pugno e cancelli.
>
> **Dipingi sul muro vero**
> Inquadra un muro: l'app lo divide in parti (intonaco, mattoni, porta, finestra, pavimento). Scegli le parti che vuoi
> e lo spray resta lì dentro, come con il nastro da carrozziere. La tua mano passa davanti alla vernice, come se i
> colori fossero davvero sul muro.
>
> **Con il visore o senza**
> Metti il telefono in un visore per smartphone e dipingi a mani libere, con lo schermo diviso. Oppure tieni il
> telefono in mano e dipingi col dito.
>
> **Come un vero writer**
> • 15 colori più il cerchio dei colori per trovare qualsiasi tinta
> • Cap diversi: Skinny, Medio, Fat e, in modalità Esperto, Ago, Soft e Calligrafia
> • Pressione, colature e gomma
> • Tecniche da writer: fade, outline, ombra, effetto 3D, brillantini e spolvero
> • Due mani, ognuna con i suoi colori e i suoi strumenti
>
> **Salva e condividi**
> Fai una foto o registra un video del tuo pezzo e condividilo dove vuoi. Il tuo ultimo pezzo resta salvato sul
> telefono.
>
> **Facile da imparare**
> Un tutorial ti insegna i gesti passo per passo. Il profilo resta solo sul tuo telefono: niente account, niente
> password, niente email.
>
> La fotocamera serve solo per vedere il muro e le mani: le immagini restano sul telefono e non vengono mai inviate.

### Testi in inglese (aggiungili in *Gestisci traduzioni → Aggiungi le tue traduzioni → English (United States) – en-US*)

**Short description**
> Paint graffiti on real walls with your hands, in augmented reality.

**Full description**
> Grab a spray can… without a spray can. KEYgraffiti uses your phone's camera to track your hands:
> pinch your thumb and index finger to spray paint on the wall in front of you, close your fist to erase.
>
> **Paint on the real wall**
> Point at a wall: the app splits it into parts (plaster, bricks, door, window, floor). Pick the parts you want and
> the spray stays inside them, like masking tape. Your hand passes in front of the paint, as if the colors were
> really on the wall.
>
> **With a headset or without**
> Put your phone in a smartphone VR headset and paint hands-free with split screen. Or hold your phone and paint
> with your finger.
>
> **Like a real writer**
> • 15 colors plus a color wheel to find any shade
> • Different caps: Skinny, Medium, Fat and, in Expert mode, Needle, Soft and Calligraphy
> • Pressure, drips and eraser
> • Writer techniques: fade, outline, shadow, 3D effect, glints and dusting
> • Two hands, each with its own colors and tools
>
> **Save and share**
> Take a photo or record a video of your piece and share it anywhere. Your last piece stays saved on your phone.
>
> **Easy to learn**
> A tutorial teaches you the gestures step by step. Your profile stays on your phone only: no account, no password,
> no email.
>
> The camera is used only to see the wall and your hands: images stay on your phone and are never sent anywhere.

> ⚠️ **Spotify**: finché Spotify non è configurato e approvato per tutti (vedi la sezione 10), non citarlo nella
> descrizione, negli screenshot o nel nome. Google rifiuta le app che promettono funzioni che non funzionano. Evita
> anche nomi di marchi come "Cardboard" o "Meta Quest": scrivi "visore per smartphone".

### Grafica

| Elemento | Misure | Note |
|---|---|---|
| Icona | 512×512 PNG, max 1 MB | Usa `icons/icon-512.png` |
| Immagine in evidenza | 1024×500 JPG o PNG **senza trasparenza** | Logo KEYgraffiti + un muro dipinto. Niente testo piccolo |
| Screenshot del telefono | da 2 a 8, JPG o PNG, lato corto almeno 1080 px, proporzioni 16:9 o 9:16 | Fanne **almeno 4**: senza 4 screenshot da 1080 px l'app non compare tra i suggerimenti di Google Play |
| Screenshot del tablet | facoltativi | Se l'app funziona bene su tablet, aggiungine 2 |
| Video | facoltativo, link YouTube | Un video di 30 secondi mentre dipingi con le mani convince più di tutto |

Screenshot consigliati:
1. Un pezzo finito su un muro vero, con la mano davanti alla vernice
2. La schermata "Parti del muro" con le parti colorate
3. La scheda della mano con colori e cerchio colori
4. La modalità visore con lo schermo diviso
5. Il tutorial

### Categoria e contatti

**Crescita → Presenza nello Store → Impostazioni dello Store**

| Campo | Cosa mettere |
|---|---|
| Tipo di app | App |
| Categoria | **Arte e design** |
| Tag | Disegno, Realtà aumentata (scegline fino a 5 tra quelli proposti) |
| Email | **[LA TUA EMAIL DI CONTATTO]**: obbligatoria e visibile a tutti. Meglio un indirizzo creato apposta |
| Sito web | facoltativo: l'indirizzo della versione web, se ce l'hai |
| Telefono | facoltativo, lascia vuoto |

---

## 3. Contenuti dell'app

**Monitoraggio e qualità → Norme → Contenuti dell'app** (le voci possono stare anche in *Dashboard → Configura l'app*)

### Norme sulla privacy
> **[URL DELLA PRIVACY POLICY]** (vedi la sezione 6)

### Annunci
> No, la mia app non contiene annunci.

### Accesso all'app
> Tutte le funzionalità sono disponibili senza accessi speciali.

Il profilo si crea sul telefono senza password, e c'è anche "Continua come ospite". Nelle istruzioni per i
revisori, se le chiede, scrivi:
> "Tap 'Continua come ospite', then 'Dipingi senza visore'. Allow camera access. Pinch thumb and index finger in
> front of the back camera to paint, or paint with your finger on the screen."

### Classificazione dei contenuti (questionario IARC)

| Domanda | Risposta |
|---|---|
| Email | **[LA TUA EMAIL]** |
| Categoria | **Tutti gli altri tipi di app** (non gioco, non social, non comunicazione) |
| Violenza, sangue, paura | No |
| Sesso, nudità | No |
| Linguaggio volgare | No |
| Droghe, alcol, tabacco | No |
| Gioco d'azzardo | No |
| Gli utenti possono interagire o scambiarsi contenuti tra loro? | **No**: foto e video si condividono solo con il menu Condividi del telefono, fuori dall'app |
| Condivide la posizione dell'utente? | No |
| Acquisti digitali | No |
| Contenuti generati da altri utenti | No |

Il risultato atteso è **PEGI 3 / Per tutti**.

### Pubblico di destinazione

| Domanda | Risposta |
|---|---|
| Fasce d'età | **13–15, 16–17, 18+** |
| L'app potrebbe attirare i bambini? | No |

Non scegliere le fasce sotto i 13 anni: Google applicherebbe le norme per le famiglie, molto più severe
(la fotocamera e Spotify diventerebbero un problema).

### Sicurezza dei dati

| Domanda | Risposta |
|---|---|
| L'app raccoglie o condivide dati utente dei tipi richiesti? | **No** |
| Tutti i dati sono criptati durante il trasferimento? | Sì (tutti i collegamenti sono https) |
| Gli utenti possono chiedere di eliminare i dati? | Non serve rispondere se non raccogli dati |

Perché **No** è la risposta giusta:
- Le immagini della fotocamera vengono analizzate **solo sul telefono** (il riconoscimento delle mani è
  incluso nell'app) e non escono mai dal telefono.
- Profilo, impostazioni e disegno restano sul telefono e non vengono inviati a nessuno.
- Foto e video li condivide l'utente, quando lo sceglie, con il menu Condividi di Android: per Google è
  un'azione dell'utente, non una raccolta di dati.
- Non ci sono statistiche, pubblicità o servizi di crash report.

> ⚠️ Se in futuro aggiungi statistiche (per esempio Firebase Analytics), pubblicità o Spotify attivo per tutti,
> questo modulo va aggiornato **prima** di pubblicare la nuova versione.

### Altre dichiarazioni

| Voce | Risposta |
|---|---|
| ID pubblicità | **No**, l'app non usa l'ID pubblicità |
| App governativa | No |
| Funzionalità finanziarie | La mia app non offre funzionalità finanziarie |
| App per la salute | Nessuna funzionalità per la salute |
| App di notizie | No |

### Autorizzazioni

L'app chiede solo **fotocamera** e **internet**. Nessuna delle due richiede moduli speciali. Se Play Console
segnala altre autorizzazioni (per esempio foto/video o posizione), qualche plugin le ha aggiunte: dimmelo e le togliamo.

---

## 4. Paesi

**Test e rilascio → Produzione → Paesi/regioni**: scegli dove pubblicarla. Per iniziare vanno bene Italia, poi
tutti i paesi dopo aver verificato che funziona.

---

## 5. Note di rilascio (prima versione)

**it-IT**
> Prima versione di KEYgraffiti: dipingi graffiti sui muri veri con le mani, con o senza visore.

**en-US**
> First release of KEYgraffiti: paint graffiti on real walls with your hands, with or without a headset.

---

## 6. Privacy policy

Va pubblicata a un indirizzo pubblico che non richieda login, per esempio una pagina di Google Sites,
GitHub Pages o della versione web dell'app (`privacy.html`). Testo pronto:

> **Privacy policy di KEYgraffiti**
> Ultimo aggiornamento: **[DATA]**
>
> KEYgraffiti è un'app per dipingere graffiti in realtà aumentata, sviluppata da **[IL TUO NOME O NOME DA SVILUPPATORE]**.
>
> **Fotocamera.** L'app usa la fotocamera per vedere il muro e riconoscere le mani. Le immagini vengono analizzate
> solo sul telefono, non vengono salvate (a meno che tu non scatti una foto o registri un video) e non vengono mai
> inviate a nessuno.
>
> **Profilo e disegni.** Il nome da writer, la crew, il colore, le impostazioni e il tuo ultimo disegno sono salvati
> solo sul telefono. Puoi cancellarli in qualsiasi momento con "Esci dal profilo" o disinstallando l'app.
>
> **Foto e video.** Le foto e i video che crei vengono condivisi solo quando lo scegli tu, con il menu Condividi del
> telefono.
>
> **Spotify (facoltativo).** Se colleghi il tuo account Spotify, l'app comunica direttamente con Spotify per mostrare
> le tue playlist e comandare la musica. L'accesso resta salvato solo sul telefono e si cancella con "Scollega" o
> "Esci dal profilo". Per come Spotify tratta i tuoi dati vale la privacy policy di Spotify.
>
> **Dati raccolti.** Non raccogliamo dati personali, non usiamo pubblicità, statistiche o tracciamento e non vendiamo
> né condividiamo dati con nessuno.
>
> **Minori.** L'app non è pensata per bambini sotto i 13 anni.
>
> **Contatti.** Per domande: **[LA TUA EMAIL DI CONTATTO]**

---

## 7. Carica il file `.aab`

1. Su Codemagic avvia **KEYgraffiti Android (Google Play AAB)** e scarica il file `.aab`.
2. Play Console → **Test e rilascio → Test → Test chiuso → Crea traccia** (o usa la traccia "Alpha").
3. **Crea nuova release** → la prima volta accetta **Firma dell'app di Google Play** (Google tiene la chiave
   finale, tu tieni solo la chiave di caricamento) → carica il `.aab`.
4. Nome della release: va bene quello proposto (es. `42 (1.0.42)`). Aggiungi le note di rilascio (sezione 5).
5. **Salva → Rivedi release → Avvia l'implementazione**.

Il primo `.aab` va caricato a mano. Dopo puoi attivare il caricamento automatico alla fine di `codemagic.yaml`.

---

## 8. Controlli prima di inviare

- [ ] Tutte le voci della Dashboard hanno la spunta verde
- [ ] La privacy policy si apre dal telefono senza login
- [ ] L'app punta ad Android 16 (API 36): Codemagic con Capacitor 8 lo fa già
- [ ] Provata su almeno un telefono vero: fotocamera, mani, foto, video, uscita e rientro nell'app
- [ ] Nessuna menzione di Spotify nella scheda finché non funziona per tutti
- [ ] Gli screenshot mostrano l'app vera, non montaggi

---

## 9. Test chiuso obbligatorio (account personali nuovi)

1. **Test chiuso → Tester**: crea una lista email con **almeno 12 indirizzi Gmail**.
2. Copia il **link di partecipazione** e mandalo ai tester: devono aprirlo, accettare e installare l'app dal Play Store.
3. I 12 tester devono restare iscritti per **14 giorni di fila**. Chiedi di aprire l'app ogni tanto e di mandarti
   commenti: Google li guarda.
4. Dopo 14 giorni: **Dashboard → Richiedi l'accesso alla produzione**. Rispondi alle domande sul test
   (chi ha provato, cosa hai sistemato grazie ai commenti). La risposta arriva in circa 7 giorni.
5. Approvata la produzione: **Produzione → Crea nuova release**, riusa lo stesso `.aab` (o uno nuovo) e invia.
   La revisione dell'app richiede da qualche ora a qualche giorno.

---

## 10. Spotify per tutti gli utenti

Finché l'app Spotify è in **modalità sviluppo**, il pannello Musica funziona solo per gli account aggiunti a mano
nella dashboard di Spotify. Per aprirlo a tutti serve l'approvazione di Spotify (*extended quota*), che oggi viene
concessa quasi solo ad aziende con molti utenti.

Per la prima versione sullo Store:
- lascia `SPOTIFY_CLIENT_ID` vuoto in `index.html`: il pulsante Musica non compare;
- oppure compilalo, ma non citare Spotify nella scheda dello Store e considera la funzione "solo per te".

---

## 11. Tempi

| Fase | Tempo |
|---|---|
| Account e verifica identità | 1–3 giorni |
| Scheda, grafica, moduli, privacy policy | 1 giorno |
| Test chiuso | **14 giorni** |
| Approvazione della produzione | fino a 7 giorni |
| Revisione dell'app | da qualche ora a qualche giorno |
| **Totale** | **circa 3–4 settimane** |

## 12. Aggiornamenti futuri

1. Modifica i file, fai commit e push.
2. Su Codemagic avvia di nuovo **KEYgraffiti Android (Google Play AAB)**: il numero di versione sale da solo.
3. Carica il nuovo `.aab` in **Produzione → Crea nuova release** (oppure in automatico, se lo hai attivato).
4. Se l'aggiornamento cambia i dati raccolti o le autorizzazioni, aggiorna prima **Sicurezza dei dati**.
