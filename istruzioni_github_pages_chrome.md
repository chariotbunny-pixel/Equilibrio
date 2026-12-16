# Equilibrio — SafeZone

Web App mobile-first (PWA installabile da Google Chrome) progettata per il supporto psicofisico, la gestione dei turni e la prevenzione del burnout.

## Struttura della Repository (Cartella Principale)

Carica questi 4 file **direttamente nella cartella principale (`root`)** della tua repository GitHub, senza creare sottocartelle:

- `index.html` — Applicazione completa (interfaccia, logica, audio d'acqua e animazioni).
- `icon.svg` — Icona vettoriale dell'app posizionata nella stessa cartella di `index.html`.
- `manifest.json` — Configurazione PWA per Chrome, Android e iOS.
- `sw.js` — Service Worker per il funzionamento offline.

## Pubblicazione su GitHub Pages

1. Carica i file nella cartella principale del tuo repository su GitHub.
2. Vai su **Settings** → **Pages**.
3. Sotto **Build and deployment**, imposta **Source** su `Deploy from a branch`, seleziona il branch `main` e la cartella `/ (root)`, poi clicca su **Save**.
4. Dopo circa 1 minuto l'app sarà online all'indirizzo `https://<tuo-utente>.github.io/<nome-repo>/`.

## Scaricare / Installare l'App da Google Chrome

- **Su Smartphone (Android / Chrome):** Apri il link di GitHub Pages in Chrome e tocca **Installa app** nel banner in alto oppure dal menu `⋮` → **Installa app** (o **Aggiungi a schermata Home**).
- **Su Computer (Windows / macOS / Linux):** Apri il link in Chrome e clicca sull'icona di installazione nella barra degli indirizzi a destra oppure sul pulsante **Installa** presente nell'app.