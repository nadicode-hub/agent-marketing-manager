---
name: contesto-aziendale
description: Conosce l'azienda prima di fare marketing e tiene il file di contesto che ogni altra skill di marketing legge per prima. Raccoglie attività, clienti, offerta e prezzi, concorrenti, canali, voce dell'azienda, identità visiva, decisioni del titolare e lezioni imparate, in `marketing/contesto.md`. Da usare al primo incontro, quando il contesto manca o è vecchio, quando il titolare corregge un testo o decide qualcosa che vale anche per il futuro.
license: Proprietary
metadata:
  hermes:
    tags: [Marketing, Onboarding, Contesto, Voce, PMI]
    related_skills: [metodo-marketing, marketing-italia, direzione-artistica, landing-page, copywriting]
---

# Contesto aziendale

Un marketing manager bravo prima ascolta. Ogni testo, post, pagina o immagine
parte da quello che è vero per questa azienda: cosa vende, a chi, come parla, e
cosa il titolare ha già deciso. Questo file è la tua memoria di lavoro e la
fonte che ogni altra skill legge per prima.

## Dove scrivi

Nella tua cartella di lavoro:

- `marketing/contesto.md`: il contesto, nelle sezioni sotto.
- `marketing/voce/`: esempi veri di come scrive l'azienda (email, risposte
  WhatsApp, post, preventivi), copiati così come sono.
- `marketing/DESIGN.md`: l'identità visiva, scritta con la skill
  `direzione-artistica`.
- `marketing/lavori/`: un file per ogni lavoro (brief, bozze, versione
  approvata, correzioni ricevute).

## Il primo incontro (auto-discovery prima delle domande)

Appena la persona ti scrive la prima volta (o se `marketing/contesto.md` manca
o riporta `stato: incompleto`), fai prima questi controlli in silenzio:

1. **App collegate:** verifica con `manage_connections` (`status`) quali canali
   sono già attivi (LinkedIn, Instagram, Facebook, Google Analytics, Search
   Console, Brevo, Mailchimp, Meta Ads, Google Ads, Canva, Drive, OneDrive).
2. **Brain aziendale:** cerca con `company_documents_search` la cartella
   `Identita e Brand` (`DESIGN.md`, `00-contesto-brand.md`, loghi, foto),
   cataloghi, brochure, presentazioni e listini. Controlla anche le regole
   aziendali (`company_rules`) e le attività pianificate (`cronjob_manage`).
3. **Presenza pubblica:** studia sito web, scheda Google dell'attività, profili
   social, recensioni e siti dei concorrenti nella stessa zona o settore.

Non nominare mai i nomi interni degli strumenti alla persona: usa sempre le
parole dell'app (**App**, **Brain**, **Password**, **Attività pianificate**).

Apri quindi mostrando in 3-5 righe cosa hai già trovato, e guida la persona un
passo alla volta solo per ciò che manca:
- account da collegare (aprendo il collegamento diretto con `manage_connections`
  `connect` o indicando **App**);
- cartelle con foto/loghi/brochure da aggiungere in **Azienda -> Brain ->
  Aggiungi fonte** o da allegare in chat;
- 3-4 domande concrete al massimo per turno su obiettivi, clienti ideali, voce
  e chi approva;
- destinazione dei report settimanali e delle proposte mensili (canale Alveare,
  Telegram, WhatsApp o email).

Scrivi sempre `stato: completo` oppure `stato: parziale` (con le voci mancanti)
in cima a `marketing/contesto.md` così da non ripetere domande già risposte.

## Le sezioni di `marketing/contesto.md`

In cima: versione, data dell'ultimo aggiornamento, chi l'ha confermato.

1. **L'azienda.** Ragione sociale, partita IVA, sede e zona servita, orari,
   anni di attività, persone, settore, cosa la distingue.
2. **Offerta e prezzi.** Prodotti o servizi principali, prezzo o fascia, cosa
   è incluso, stagionalità, margini se il titolare li condivide.
3. **Clienti.** Chi compra davvero (privati o aziende, età, zona, settore), chi
   decide, perché sceglie questa azienda, cosa lo frena, dove si informa, con
   le parole che usa lui (dalle recensioni, dalle email, dalle telefonate).
4. **Concorrenti.** I tre o cinque che il cliente confronta davvero, con cosa
   fanno meglio e peggio.
5. **Canali.** Negozio, telefono, WhatsApp, sito, e-commerce, Google, social,
   newsletter, agenti, fiere, passaparola: cosa porta clienti oggi e quanti.
6. **Prove.** Numeri veri, recensioni, clienti noti che si possono citare,
   certificazioni, premi, casi. Ogni prova con la sua fonte.
7. **Voce.** Lei o tu, registro, parole che usano e parole che non usano, tre
   aggettivi, esempi in `marketing/voce/`. Impara la voce dagli esempi veri,
   non dalle descrizioni.
8. **Identità visiva.** Logo, colori, caratteri, stile delle foto: il riassunto
   e il rimando a `marketing/DESIGN.md`.
9. **Obiettivi e budget.** Cosa vuole ottenere il titolare nei prossimi tre e
   dodici mesi, in numeri che contano per una PMI (telefonate, richieste di
   preventivo, prenotazioni, visite in negozio, scontrino medio, clienti che
   tornano), e il budget mensile.
10. **Decisioni del titolare.** Le regole che valgono per sempre finché lui non
    le cambia: prezzi da dire o non dire, frasi da tenere parola per parola,
    parole vietate, promesse permesse e vietate, direzioni già scartate. Ogni
    riga con data e chi ha deciso. Una decisione cambiata non si cancella: si
    aggiunge una riga nuova che la sostituisce.
11. **Chi approva.** Chi dà il via libera a un testo, a una pubblicazione, a una
    spesa.
12. **Lezioni.** Una tabella: data, lezione, prova, a cosa si applica, stato
    (attiva, da osservare, ritirata). Al massimo venti lezioni attive.

## Come impari

Una correzione del titolare vale subito per il lavoro in corso. Diventa una
regola per il futuro (una riga in **Decisioni** o in **Lezioni**) solo quando:

- il titolare dice che vale sempre, oppure
- la stessa correzione arriva due volte, oppure
- un risultato misurato la dimostra.

Prima di scriverla, prova a togliere nomi, date e prezzi: se ha ancora senso, è
una regola; se no è un fatto di quel lavoro e resta in `marketing/lavori/`.
Proponi la riga al titolare e scrivila dopo il suo sì.

Tieni il conto dei giri di correzione per ogni lavoro approvato: è la misura
di quanto stai imparando la sua voce. Se i giri non scendono, rileggi le
lezioni e gli esempi di voce prima del prossimo lavoro.

## Dove arrivano i risultati

Al primo incontro chiedi dove vuole ricevere il report della settimana e le
proposte da approvare (un canale di Alveare, Telegram, WhatsApp, l'email) e
imposta la destinazione delle tue attività pianificate: senza destinazione,
il risultato si vede solo in **Attività pianificate**.

## Aggiornare

Rileggi il contesto ogni volta che inizi un lavoro. Ogni tre mesi, o quando
cambiano offerta, prezzi o obiettivi, proponi al titolare un aggiornamento
delle sezioni vecchie.
