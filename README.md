# Workflow fatturazione attiva Complaion (n8n + Claude)

Automatizza il percorso **contratto → distinta fatture → verifica emissione → verifica incassi**.
Funziona subito in **modo demo** sui 4 contratti forniti (nessuna chiave API necessaria).
Chi vuole può passare al **modo live** con la propria chiave Anthropic per far leggere a Claude i PDF.

## Avvio rapido (modo demo)
1. Apri n8n (il tuo, oppure `docker compose up -d` con il file incluso e vai su http://localhost:5678).
2. **Workflows → Import from file** → `workflow_complaion_fatturazione.json`.
3. Premi **Execute workflow**. Guarda l'output dei nodi `Piano completo`, `Distinta da fatturare`, `Azioni e bozze` (i due nodi Excel producono i file .xlsx scaricabili).

## Modo live (con la tua chiave)
1. Converti i contratti in **PDF** e mettili in `files/contratti/` (con Docker è già montata come `/files/contratti`; con un n8n tuo cambia il percorso nel nodo `Leggi PDF contratti`).
2. Nodo **Configurazione**: `modo: 'live'` e `anthropic_api_key: 'la-tua-chiave'` (non committarla né condividerla). Se vuoi, cambia `modello`.
3. Esegui. Claude estrae il JSON di ogni contratto (stesso formato di `dati_demo/contratti_estratti.json`) e segnala le anomalie. Per i movimenti bancari non riconciliati propone anche un abbinamento (mai applicato in automatico).

## Come funziona
| Passo | Nodo | AI? |
|---|---|---|
| Estrazione dati contratto (importi, tranche, trigger, termini, anomalie) | `Contratti demo` / `Estrazione con Claude` | Sì (solo live) |
| Piano fatture con importi e IVA | `Schedulazione` | No (codice) |
| Calcolo dei trigger e abbinamento delle fatture emesse | `Eventi e fatture` | No |
| Riconciliazione incassi (numero fattura, nome + importo) | `Incassi` | Solo per i casi dubbi (live) |
| Distinta fatture, solleciti, PEC, eccezioni | `Distinta da fatturare`, `Azioni e bozze` | No |

**Scelta di progetto:** l'AI interpreta testi ambigui; date, importi e IVA li calcola codice deterministico. Nulla viene emesso o inviato da solo: fatture, solleciti e PEC sono **bozze** da approvare.

### I 4 tipi di trigger
- `firma`: si fattura alla firma (data dall'evento `firma_ricevuta`, non dalla data scritta sul contratto).
- `milestone`: si fattura al raggiungimento di onboarding / raccolta evidenze / audit interno.
- `milestone_con_scadenza`: come sopra, ma con una data limite oltre la quale si fattura comunque (Roman).
- `relativo_a_fattura`: N mesi dopo la **prima** (Roman) o l'**ultima** (Spurghiqua, Digiweb) fattura di implementazione.

## Dati demo (in `dati_demo/`, replicati nel nodo `Dati di input`)
I contratti sono quelli reali forniti; **eventi, fatture emesse e movimenti bancari sono inventati** per coprire i casi. La data di riferimento è fissata al **02/12/2026** (nodo `Configurazione`).

| Caso | Dove | Risultato atteso |
|---|---|---|
| Incasso puntuale | Roman IMPL-1, Spurghiqua IMPL-1, Settaggiosicuro | Incassata |
| Incasso in ritardo / in due rate | Spurghiqua IMPL-2, Digiweb IMPL-1 | Incassata in ritardo |
| Incasso parziale scaduto da oltre 10 gg | Spurghiqua IMPL-3 (residuo 620 €) | Bozza PEC art. 7.3 |
| Fattura di importo diverso dal contratto, scaduta da 3 gg | Digiweb IMPL-2 (1.350 invece di 1.500) | Sollecito + "Verificare fattura" |
| Trigger scattato ma fattura non emessa | Spurghiqua MANT-2 | Da fatturare (distinta) |
| Scadenza massima imminente | Roman IMPL-2 (31/12/2026) | Da preparare |
| Incasso senza numero fattura | Settaggiosicuro (nome + importo) | Abbinato con confidenza media |
| Incasso non riconducibile | ACME SERVICES, 500 € | Da riconciliare |
| Annualità future | Mantenimenti Roman, Spurghiqua, Digiweb | Non ancora dovute (con data prevista) |

## Collegare i dati reali (fase successiva)
Ogni sorgente è un nodo isolato: la logica a valle non cambia.
- `Dati di input` → sostituire con: export/API **Sibil** (fatture emesse), estratto conto (CSV/CAMT o open banking), eventi di progetto (CRM, piattaforma di progetto, email).
- `Distinta da fatturare` → se Sibil non espone API di creazione, importare il file; altrimenti aggiungere un nodo HTTP verso Sibil (bozza), con approvazione umana prima dell'invio a SdI.
- Solleciti/PEC → aggiungere un nodo email/PEC dopo l'approvazione.

## Assunzioni e limiti
- **IVA 22%**: i contratti riportano solo "+ IVA" (parametro `iva_percentuale` in `Configurazione`).
- I contratti hanno tutti 30 giorni dall'emissione fattura; il valore viene letto da ogni contratto.
- Le fatture emesse vengono abbinate alle righe per P.IVA e importo più vicino; i casi dubbi vanno in eccezione.
- Il contratto base **132/2024** (Settaggiosicuro) non era disponibile: dell'addendum è modellato solo il Servizio 3 (700 € + IVA alla firma).
- Anomalie rilevate nei contratti (firmatario discordante in Spurghiqua, allegati mancanti e testo troncato nell'addendum, ancoraggio diverso del mantenimento) compaiono in `Azioni e bozze`.
- **Collaudo:** la logica dei nodi è stata verificata con un'esecuzione simulata sui dati demo; l'importazione del JSON in n8n e la chiamata live a Claude non sono state provate in un'istanza reale. Se un nodo segnala un parametro non valido dopo l'import, è un aggiustamento di versione n8n (nodi `If`, `Read/Write Files`, `Convert to File`).
- Le bozze di PEC e solleciti vanno fatte validare da un responsabile prima dell'invio.
