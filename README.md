# Demo pratica PRISMA: pulizie di un villaggio turistico

Questa è la demo pratica per chi si candida come sviluppatore in PRISMA. Il caso viene da un progetto che abbiamo già consegnato. Cliente, numeri e dati sono inventati.

Leggi tutto il brief prima di iniziare. Se qualcosa non è chiaro, decidi tu e scrivi la scelta nel README del tuo repository: è parte del lavoro.

## Il cliente

Villaggio Le Dune è un villaggio turistico sul mare, con circa 450 alloggi: bungalow, case mobili, villette e qualche suite. Nei giorni di punta arrivano 130 ospiti, a volte 150.

Oggi la reception e la referente delle pulizie si parlano a voce e al telefono. La reception non sa quali alloggi sono pronti, e gli ospiti aspettano allo sportello senza una risposta.

## Cosa costruire

Una web app con due utenti:

- **Reception**: carica il file Excel degli arrivi del giorno e vede lo stato di tutti gli alloggi.
- **Pulizie** (la referente, da tablet o telefono): vede cosa pulire, in che ordine, e cambia lo stato di ogni alloggio.

### 1. Carico l'Excel degli arrivi

- La reception carica il file (formato in `dati/`, vedi sotto).
- Ogni riga diventa un alloggio da pulire, con tipologia, codice, persone, arrivo, partenza e note.
- Le righe che non si leggono non bloccano il caricamento: la reception vede quali sono e perché.
- Un file nuovo sostituisce la giornata precedente. Gli alloggi non si sommano.

### 2. Vedo la lista delle pulizie con le priorità

Ordine della lista:

1. prima gli alloggi non ancora pronti;
2. poi la priorità: **disabili** (la tipologia contiene "DISABILI"), poi **urgenza** (le note contengono una di queste parole: baby, neonato, neonata, lettino baby, anziano, anziana, patologia, disabile, carrozzina), poi **standard**;
3. poi la data di arrivo;
4. poi il codice dell'alloggio.

La priorità e il motivo devono essere chiari a colpo d'occhio. Le note della reception si leggono sulla scheda dell'alloggio.

### 3. Segno lo stato dal telefono

- Stati: **da pulire**, **in pulizia**, **pronta**.
- La referente cambia lo stato con un tocco, da telefono o tablet.
- La reception vede lo stato aggiornato senza ricaricare la pagina a mano (va bene anche un aggiornamento ogni pochi secondi).
- La reception può correggere uno stato sbagliato (per esempio la referente ha segnato il numero sbagliato).
- In alto: quanti alloggi sono pronti su quanti, anche in percentuale.

### 4. Login e messa online

- Login con due utenti di prova (reception e pulizie). Scrivi le credenziali di prova nelle note di consegna.
- Ognuno vede e fa solo quello che gli serve.
- L'app è online a un indirizzo `https://` che si apre da telefono.

### Fuori da questa demo

Non servono: archivio dei giorni passati, report orari, reset automatico per categoria, notifiche, registro delle modifiche, gestione degli utenti, agente vocale. Nel progetto vero c'erano. Se ti avanza tempo, meglio test e cura del dettaglio che funzioni in più.

## I dati

In `dati/` trovi due file di arrivi finti, nello stesso formato del cliente:

- `arrivi-giorno-1.xlsx`: una giornata normale.
- `arrivi-giorno-2.xlsx`: la giornata dopo, con qualche riga sporca come succede nella realtà.

Formato del file:

- riga 1: la data del file; riga 2: vuota; riga 3: intestazione;
- colonne: `tipologia`, prefisso del codice (senza titolo), numero (`alloggio`), `pax`, `arrivo`, `partenza`, `NOTE`;
- il codice dell'alloggio è prefisso + numero (per esempio `V` e `748` fanno `V748`);
- le date sono date di Excel.

Le call con il cliente sono in `call/`: una trascrizione riscritta e il riassunto delle decisioni. Servono a capire cosa conta davvero per chi userà l'app.

## Stack

Scegli tu. Noi lavoriamo con Next.js, Postgres o Supabase, e server Linux. Usa l'AI come lavori di solito: ci interessa anche come la usi.

## Cosa consegnare

Dal link personale che ti abbiamo mandato per mail:

- **Repository GitHub**. Il README dice come avviarlo in locale, le scelte che hai fatto e cosa non hai fatto in tempo. Se è privato, scrivi nelle note come darci accesso.
- **Sito online**, dove preferisci: una tua VPS, Render, Railway o simili. Deve restare online finché non ti rispondiamo.
- **Video** di massimo 5 minuti in cui mostri l'app e spieghi le scelte, **oppure una call** con noi (di pomeriggio).
- **Note**: credenziali dei due utenti di prova e quello che vuoi dirci.

Tempo: 7 giorni dalla mail. Secondo noi bastano 15-20 ore se non molto meno per chi è abituato a questi workflow. È una nostra stima, non un obbligo: dicci nelle note quanto ci hai messo.

## Come valutiamo

Cinque voci, ognuna da 1 a 5:

| Voce | Cosa guardiamo |
|---|---|
| Funziona | Fa quello che chiede questo brief, con i due file di prova |
| Codice | Ordinato, con test sulla logica (lettura del file, priorità, ordine) |
| Sicurezza | Niente chiavi o password nel repository, ogni utente fa solo quello che può |
| Online | Il sito si apre, anche da telefono, ed è stabile |
| Spiegazione | README e video o call chiari, anche per chi non è tecnico |

La demo è superata con una media di 4 o più e nessun voto a 2 o meno. Guardiamo anche se hai consegnato entro la scadenza.
