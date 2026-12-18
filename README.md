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

### 4. Più persone sulle pulizie

Richiesta arrivata per mail dopo le call: oltre alla referente, usano l'app anche due capisquadra, ognuno con il suo tablet.

- Chi mette un alloggio "in pulizia" lo prende in carico: tutti vedono chi ci sta lavorando.
- Se due persone toccano lo stesso alloggio quasi nello stesso momento, vince la prima. L'altra vede un messaggio chiaro, e lo stato non si rompe.
- La referente può togliere un alloggio a un caposquadra e riportarlo "da pulire".

### 5. Archivio e caricamento in anticipo

Nelle call la reception chiede di tenere i file vecchi e di caricare in anticipo quello del sabato.

- Ogni file vale per la sua data (riga 1 del file). Un file con una data già caricata sostituisce quella giornata, dopo una conferma.
- La reception sceglie qual è la giornata in corso. Le pulizie vedono solo quella.
- Caricare il file di un giorno futuro non tocca la giornata in corso.
- Le giornate passate si aprono in sola lettura, e il file originale si può scaricare.

### 6. Registro e situazione alle 12, 14 e 16

- Ogni cambio di stato resta scritto: chi, quando, da quale stato a quale. Si legge sulla scheda dell'alloggio. Le correzioni della reception si riconoscono.
- Per ogni giornata: quanti alloggi erano pronti, in pulizia e da pulire alle 12, alle 14 e alle 16. Si deve poter guardare anche il giorno dopo, quindi si calcola dal registro e non da un contatore.
- Tempo medio di pulizia per tipologia, da "in pulizia" a "pronta".

### 7. Login e messa online

- Utenti di prova: uno della reception, la referente e due capisquadra. Scrivi le credenziali di prova nelle note di consegna.
- Ognuno vede e fa solo quello che gli serve.
- L'app è online a un indirizzo `https://` che si apre da telefono.
- Una pipeline (per esempio GitHub Actions) lancia i test a ogni push.

### Fuori da questa demo

Non servono: reset automatico degli stati per categoria, notifiche agli ospiti, schermo per gli ospiti, gestione degli utenti dall'app, agente vocale. Nel progetto vero c'erano. Se ti avanza tempo, meglio test e cura del dettaglio che funzioni in più.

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
- **Note**: credenziali degli utenti di prova e quello che vuoi dirci.

La scadenza è nella mail. Con l'AI il codice si scrive in poche ore. Il resto del tempo serve per provarlo, metterlo online e spiegarlo. Dicci nelle note quanto ci hai messo.

## Come valutiamo

Cinque voci, ognuna da 1 a 5:

| Voce | Cosa guardiamo |
|---|---|
| Funziona | Fa quello che chiede questo brief, con i due file di prova |
| Codice | Ordinato, con test sulla logica (lettura del file, priorità, ordine, conflitti, situazione alle 12-14-16) e una pipeline che li lancia |
| Sicurezza | Niente chiavi o password nel repository, ogni utente fa solo quello che può |
| Online | Il sito si apre, anche da telefono, ed è stabile |
| Spiegazione | README e video o call chiari, anche per chi non è tecnico |

La demo è superata con una media di 4 o più e nessun voto a 2 o meno. Guardiamo anche se hai consegnato entro la scadenza.
