# Sandalia – Costituzione Enti del Terzo Settore

Web app di **Sandalia Srls** (Porto Torres) per la costituzione di qualsiasi ente del Terzo settore e sportivo dilettantistico: dalla scelta della tipologia fino all'iscrizione nei registri, con documenti pronti per la firma e moduli ufficiali dell'Agenzia delle Entrate compilati in automatico.

L'app è un unico file `index.html`: si apre con un doppio clic nel browser, senza installazioni. Per compilare i PDF ufficiali serve la connessione internet (la libreria pdf-lib viene caricata da cdnjs).

## Tipologie gestite

Associazione ETS · Fondazione ETS · ODV · APS · ASD · ACSD (anche ASD-APS, ASD-ETS, ASD-ODV) · Ente filantropico · Impresa sociale (S.r.l., associazione, fondazione, cooperativa sociale) · Società di mutuo soccorso · Rete associativa. La ONLUS è indicata come non più costituibile dal 1° gennaio 2026.

## Documenti generati

| Documento | Formato |
|---|---|
| Atto costitutivo (o bozza per il notaio) | Word, stampa/PDF |
| Statuto per commi numerati, sul modello degli statuti vagliati | Word, anche in formato **uso bollo** (Courier, 25 righe) |
| Verbale del primo consiglio | Word |
| Domanda di ammissione degli associati | Word |
| **Modello AA5/6** ufficiale compilato (codice fiscale) | PDF ufficiale AdE |
| **Modello AA7/10** ufficiale compilato (codice fiscale + partita IVA) | PDF ufficiale AdE |
| **Modello 69** ufficiale compilato (registrazione), con fogli aggiuntivi del Quadro B se servono | PDF ufficiale AdE |
| Prospetto F24 (codici tributo 1550 registro e 1552 bollo) | Word |
| Richiesta di acquisto contrassegni per la tabaccheria | Word, stampa |
| Checklist degli adempimenti e quadro normativo/fiscale | Word |

## Moduli ufficiali

La cartella `moduli-ufficiali/` contiene i PDF originali scaricati da [agenziaentrate.gov.it](https://www.agenziaentrate.gov.it):

- `AA5_6_modello_editabile.pdf` – modello AA5/6 editabile (versione di giugno) e `AA5_6_istruzioni_2025.pdf` (provvedimento prot. 491453 del 17/11/2025);
- `AA7_10_modello.pdf` e `AA7_10_istruzioni_2025.pdf` (aggiornamento del 31/12/2025);
- `Modello_69.pdf` e `Modello_69_istruzioni.pdf`.

Gli stessi file sono incorporati in `index.html`. Il modello AA5/6 viene compilato nei suoi campi modulo (la cifratura del file originale, che consente la compilazione dei moduli, è rimossa nella copia incorporata solo per permettere la compilazione automatica; il contenuto non è modificato). AA7/10 e Modello 69 non hanno campi modulo e vengono compilati in sovrastampa alle coordinate esatte delle caselle.

Quando l'Agenzia pubblica una nuova versione di un modello occorre sostituire il PDF e verificare le coordinate nel codice (`pdfAA710`, `pdf69`) o i nomi dei campi (`pdfAA56`).

## Riferimenti normativi recepiti

D.Lgs. 117/2017 (CTS) · D.Lgs. 112/2017 · D.Lgs. 36/2021 e 39/2021 · L. 3818/1886 · L. 104/2024 · D.L. 84/2025 · D.Lgs. 186/2025 · D.M. 106/2020 come modificato dal D.M. 2/2026 · D.M. 18/02/2026 · Circolari AdE 1/E e 7/E del 2026 · Risoluzione AdE 9/E/2020 (codici tributo atti privati).

## Codice fiscale

Inserendo il codice fiscale di un fondatore, l'app verifica il carattere di controllo (anche in caso di omocodia) e compila data di nascita, sesso e luogo di nascita, con il comune valido alla data di nascita (archivio storico dei comuni ANPR) o lo Stato estero (tabella dei codici dell'Agenzia delle Entrate, provincia «EE»). I dati passano automaticamente in atto, statuto e moduli ufficiali.

## Archivio pratiche

Le pratiche si salvano nel browser (e, nella versione pubblicata su claude.ai, nell'archivio personale). Usare **Archivio pratiche → Esporta JSON** per il backup e **Importa JSON** per il ripristino.

---

Sandalia Srls – Via Libio 77, 07046 Porto Torres (SS) – C.F. e P.IVA 02973580901 – info@sandaliasrls.it

## Esportazione documenti

- **Word (.docx)**: formato standard (stili, intestazione Studio, numerazione pagine per documento) oppure **uso bollo** (Courier grassetto, 25 righe rigate per facciata, margini del modello dello Studio) per atto costitutivo, statuto, verbale e domanda di ammissione.
- **PDF impaginato**: ogni documento è suddiviso in pagine A4 con piè di pagina "Pagina X di Y", senza righe o tabelle spezzate; il fascicolo completo include i modelli ufficiali AA5/6, AA7/10 e 69 compilati.
- **Ricevuta di acquisto dei contrassegni**: dati dell'ente e dell'incaricato precompilati, spazi per la rivendita, quantità, importo in cifre e in lettere, codici identificativi e quietanza.
