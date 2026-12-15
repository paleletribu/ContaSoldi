# Conta Soldi

Web app per smartphone per contare monete e banconote, dividerle in gruppi da una cifra fissa (multipla di 25 €), vedere il resto e stampare il riepilogo su una stampante termica Bluetooth (MX06 e simili).

Pagina online: https://paleletribu.github.io/ContaSoldi/

## Il codice sorgente

Tutta l'app è in un solo file: **`index.html`** (HTML, CSS e JavaScript, senza librerie esterne). Non c'è nulla da compilare: si apre nel browser.

Dentro `index.html`, in ordine:

- **Stile**: colori e temi chiaro/scuro in cima.
- **Aggiornamento online**: piccolo script all'inizio, con la versione (`window.__MKB`) e l'indirizzo da cui scarica gli aggiornamenti.
- **Schede**: Conta, Totale, Gruppi, Resto, Stampa.
- **Calcolo dei gruppi**: `sheetGroups` (come nel foglio Google) e `suggest` (se la prima non torna).
- **Stampa Bluetooth**: protocollo "gatto" (MX06) ed ESC/POS, via Web Bluetooth o plugin nativo dell'APK.

I conteggi sono salvati solo nel telefono (`localStorage`, chiave `contasoldi-v1`): niente account, niente server.

## Come si aggiorna

- **Dal telefono**: in fondo alla pagina il tasto **Aggiorna ora** scarica l'ultima versione da GitHub e la avvia. Con la pagina aperta e internet, dopo pochi secondi compare anche l'avviso "Nuova versione pronta · Aggiorna".
- **Se una versione non parte**: al riavvio successivo l'app torna da sola a quella che aveva prima.
- **Dal codice**: modifica `index.html`, alza il numero Mk (vedi sotto) e fai commit su `main`. GitHub Pages pubblica da solo in circa un minuto.

### Alzare il numero Mk

Il numero compare in 4 punti di `index.html` (cerca `Mk 35` e `35`):

1. `window.__MKB="Mk N"` (inizio file)
2. `+m[1]<=N` (inizio file, stesso numero)
3. `var MKN=N` (nello script principale)
4. il piè di pagina `CxAdGeM_Fp · Mk N`

## Fare l'APK

1. Prendi `index.html` da questo repository.
2. Aprilo con webapp2app e crea l'APK Android.
3. Installalo. Da lì in poi l'app si aggiorna da sola con il tasto **Aggiorna ora**, senza rifare l'APK. L'APK va rifatto solo se cambia la parte nativa (per esempio il Bluetooth).
