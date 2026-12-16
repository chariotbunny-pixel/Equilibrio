# Equilibrio — SafeZone

Web App mobile-first (PWA installabile da Google Chrome) progettata per il supporto psicofisico, la gestione dei turni e la prevenzione del burnout.

## Struttura della Repository (Cartella Principale)

Carica questi 4 file **direttamente nella cartella principale (`root`)** della tua repository GitHub, senza creare sottocartelle:

* `index.html` — Applicazione completa (interfaccia, logica, audio d'acqua e animazioni).

* `icon.svg` — Icona vettoriale dell'app posizionata nella stessa cartella di `index.html`.

* `manifest.json` — Configurazione PWA per Chrome, Android e iOS.

* `sw.js` — Service Worker per il funzionamento offline.

## Pubblicazione su GitHub Pages

1. Carica i file nella cartella principale del tuo repository su GitHub.

2. Vai su **Settings** → **Pages**.

3. Sotto **Build and deployment**, imposta **Source** su `Deploy from a branch`, seleziona il branch `main` e la cartella `/ (root)`, poi clicca su **Save**.

4. Dopo circa 1–2 minuti l'app sarà online all'indirizzo `https://chariotbunny-pixel.github.io/Equilibrio/`.

## Se il link non si apre (Controlli Rapidi)

1. **Verifica il nome del file principale (`index.html`):**
   GitHub Pages cerca **obbligatoriamente** un file chiamato `index.html` tutto in minuscolo. Se hai caricato il file con un altro nome (es. `equilibrio_safezone_turni_diabete.html`), rinominalo in `index.html` oppure prova ad aprire direttamente `https://chariotbunny-pixel.github.io/Equilibrio/equilibrio_safezone_turni_diabete.html`.

2. **Controlla che la repository sia Public:**
   Con un account GitHub gratuito, GitHub Pages funziona solo se la repository è pubblica. Vai su **Settings** → scorri fino a **Danger Zone** → clicca su **Change repository visibility** e imposta **Public**.

3. **Attendi il completamento della pubblicazione (Actions):**
   Dopo aver cliccato **Save** in **Settings** → **Pages**, GitHub impiega 1–3 minuti per pubblicare il sito. Vai nella scheda **Actions** della tua repository: finché il pallino accanto a `pages build and deployment` non diventa **verde**, il link restituirà errore `404`.

4. **Controlla che non ci siano sottocartelle e rispetta le maiuscole:**
   I 4 file devono stare subito dentro `Equilibrio` (non dentro una cartella extra). Inoltre, l'URL distingue tra maiuscole e minuscole: verifica se la tua repository si chiama `Equilibrio` o `equilibrio`.

## Scaricare / Installare l'App da Google Chrome

* **Su Smartphone (Android / Chrome):** Apri il link di GitHub Pages in Chrome e tocca **Installa app** nel banner in alto oppure dal menu `⋮` → **Installa app** (o **Aggiungi a schermata Home**).

* **Su Computer (Windows / macOS / Linux):** Apri il link in Chrome e clicca sull'icona di installazione nella barra degli indirizzi a destra oppure sul pulsante **Installa** presente nell'app.
