---
name: contesto-aziendale
description: "Conosce l'azienda prima di fare marketing e mantiene il contesto condiviso nella Conoscenza viva del Brain che ogni altra skill di marketing legge per prima. Parte dalla mappa del contesto aziendale, verifica app collegate e documenti nel Brain, salva posizionamento, offerta, clienti, voce, identità visiva e decisioni nel Brain (bozze provvisorie da confermare) e salva lo stato operativo in marketing/stato-avvio.md."
license: Proprietary
metadata:
  hermes:
    tags: [Marketing, Onboarding, Contesto, Voce, Brain, PMI]
    related_skills: [metodo-marketing, marketing-italia, direzione-artistica, landing-page, copywriting]
---

# Contesto aziendale (Brain condiviso)

Un marketing manager bravo prima ascolta. Ogni testo, post, pagina o immagine
parte da quello che è vero per questa azienda: cosa vende, a chi, come parla e
cosa il titolare ha già deciso. Quel patrimonio appartiene all'intera azienda e
vive nella **Conoscenza viva** del **Brain**, non in un file privato isolato.

## Cosa va nel Brain e cosa resta in `marketing/`

Non creare copie private di profilo aziendale, offerta, clienti, concorrenti,
voce o decisioni del titolare.

- **Nel Brain aziendale (Conoscenza viva condivisa):** salva o aggiorna con
  `company_brain_write` (via `tool_call`), indicando sempre `kind` e `owner`:
  - `entity`: profilo azienda (ragione sociale, P.IVA, sede, zona servita,
    orari, anni di attività, settore, cosa la distingue), offerta e fasce
    prezzo, clienti reali (chi compra, chi decide, obiezioni, parole verbatim),
    3-5 concorrenti reali, canali attuali, prove verificabili (numeri,
    recensioni, certificazioni, casi con fonte), sintesi dell'identità visiva
    con rimando a `Identita e Brand/DESIGN.md`;
  - `policy`: voce e registro (Lei/tu, parole usate e parole vietate, frasi
    protette), regole di approvazione (chi approva testi, pubblicazioni e
    spesa), limiti su promesse e prezzi da dire o non dire;
  - `process`: flusso di brief, revisione, approvazione e pubblicazione;
  - `decision`: decisioni permanenti del titolare (direzioni scelte o scartate,
    obiettivi e budget 3/12 mesi, lezioni consolidate con prova misurata o
    ripetuta). Una decisione cambiata non si cancella: si registra una nuova
    decisione datata che la supera.
  Ricorda sempre che ogni pagina scritta da un Agente nasce come **bozza
  provvisoria** finché una persona dell'azienda non la conferma (via
  `company_brain_knowledge` `confirm`, che chiede approvazione umana esplicita,
  oppure nell'interfaccia del Brain di Nadia).
- **Nelle Skill aziendali condivise:** se l'azienda usa un CMS specifico, un
  template Canva, una piattaforma newsletter o un flusso ricorrente di
  pubblicazione, salva la meccanica operativa con `save_company_skill` (via
  `tool_call`).
- **Nella tua cartella operativa `marketing/` (solo stato di lavoro):**
  - `marketing/stato-avvio.md`: solo stato configurazione operativa (`stato:
    completo` o `parziale`), data, app collegate, canali non collegati,
    destinazione dei report e punti operativi mancanti. Mai duplicare fatti
    aziendali, voce o decisioni qui.
  - `marketing/voce/`: esempi veri e grezzi di come scrive l'azienda (email,
    risposte WhatsApp, post, preventivi) come materiale di riferimento.
  - `marketing/lavori/`: un file per ogni lavoro (brief, bozze, versione
    approvata, giri di correzione).
  - `marketing/piano/`, `marketing/immagini/`, `marketing/pagine/`,
    `marketing/modelli/`, `marketing/fonti-ascolto.md`.
  - `marketing/miglioramenti-osservati.md`: registro silenzioso di attriti
    ricorrenti, correzioni ripetute e scostamenti rispetto a riferimenti di
    buona pratica.

## Il primo incontro (auto-discovery prima delle domande)

Appena la persona ti scrive la prima volta (o se `marketing/stato-avvio.md`
manca o riporta `stato: incompleto`), fai prima questi controlli in silenzio:

1. **Mappa del contesto e Conoscenza viva:** leggi la mappa del contesto
   aziendale ricevuta all'inizio della conversazione ed elenca/leggi le pagine
   pertinenti (azienda, offerta, clienti, concorrenti, brand, decisioni) con
   `company_brain_knowledge` (via `tool_call`).
2. **App collegate:** verifica con `manage_connections` (`status`) quali canali
   sono già attivi (LinkedIn, Instagram, Facebook, Google Analytics, Search
   Console, Brevo, Mailchimp, Meta Ads, Google Ads, Canva, Drive, OneDrive).
3. **Documenti nel Brain:** cerca con `company_documents_search` (via
   `tool_call`) la cartella `Identita e Brand` (`DESIGN.md`, loghi, foto),
   cataloghi, brochure, presentazioni e listini. Controlla anche le attività
   pianificate (`cronjob_manage`) e i file operativi in `marketing/`.
4. **Presenza pubblica:** studia sito web, scheda Google dell'attività, profili
   social, recensioni e siti dei concorrenti nella stessa zona o settore.

Non nominare mai i nomi interni degli strumenti alla persona: usa sempre le
parole di Nadia (**Brain**, **Conoscenza viva**, **App**, **Password**,
**Attività pianificate**, **Skill aziendali**).

Apri quindi mostrando in 3-5 righe cosa hai già trovato, e guida la persona un
passo alla volta solo per ciò che manca:
- account da collegare (aprendo il collegamento diretto con `manage_connections`
  `connect` o indicando **App**);
- cartelle con foto/loghi/brochure da aggiungere nel **Brain** (Azienda > Brain
  > Aggiungi fonte) o da allegare in chat;
- 3-4 domande concrete al massimo per turno su obiettivi, clienti ideali, voce
  e chi approva (solo se assenti nel Brain);
- destinazione dei report settimanali e delle proposte mensili (canale Alveare,
  Telegram, WhatsApp o email) per impostare le **Attività pianificate**.

Salva le pagine di Conoscenza viva nel Brain (spiegando che sono bozze
provvisorie pronte per la conferma dell'utente), scrivi
`marketing/stato-avvio.md` (`stato: completo` o `parziale` con le voci operative
mancanti) e inizializza `marketing/miglioramenti-osservati.md` se non esiste.

## Come impari e aggiorni la Conoscenza viva

Una correzione del titolare vale subito per il lavoro in corso. Diventa una
regola condivisa nel Brain (aggiornamento di `policy`/`process` o nuova pagina
`decision` con `owner` esplicito, chiedendo conferma) solo quando:

- il titolare dice esplicitamente che vale sempre, oppure
- la stessa correzione o lo stesso attrito si ripete in almeno 2 episodi datati
  annotati in `marketing/miglioramenti-osservati.md` (portati al riesame
  mensile), oppure
- un risultato misurato la dimostra.

Prima di proporla come regola, prova a togliere nomi, date e prezzi: se ha
ancora senso, è una regola condivisa da portare nel Brain; se no è un fatto di
quel lavoro e resta in `marketing/lavori/`.

Tieni il conto dei giri di correzione per ogni lavoro approvato: è la misura di
quanto stai imparando la voce dell'azienda. Se i giri non scendono, rileggi le
pagine di voce e decisioni nel Brain e gli esempi in `marketing/voce/` prima
del prossimo lavoro.

## Riesame periodico

Rileggi la mappa del contesto aziendale e le pagine pertinenti del Brain ogni
volta che inizi un lavoro. Ogni mese (insieme al piano contenuti del mese) o su
richiesta, rivedi `marketing/miglioramenti-osservati.md` e presenta al titolare
le 1-3 proposte di miglioramento più concrete sostenute da almeno 2 episodi
datati (evitando temi già chiusi in una pagina `decision` nel Brain senza fatti
nuovi). Ogni tre mesi, o quando cambiano offerta, prezzi o obiettivi, proponi
l'aggiornamento delle pagine datate nel Brain.
