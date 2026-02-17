# Changelog

## v1.2.1 → v1.3.0 (21 maggio 2024)

### Feature / Miglioramenti
- **Parser CarColourService:** nuovo parser per ordini CarColourService (#115)
- **Svuota macchina automatica:** primo sviluppo (poi disabilitato) (#98)
- **Fotocellule sulle Action Pages:** informazioni sulle fotocellule nelle pagine di azione (#128)
- **Etichette DYMO 21x51:** supporto nuovo formato etichetta, rinomina `VERY_SMALL` → `TINY` (#137)
- **Opzione "Print All":** aggiunta scelta di stampa completa (#139)
- **Pagina Debug:** modificata (#118)
- **Limite righe tabelle Jar/Order:** aumentato (#117)
- **Barcode refill con FL OZ:** gestione unità `FL OZ` nel refill via barcode (#132)
- **ColorName in `extra_lines_to_print`** (#126)
- **Gestione ordini JSON:** migliorata (#135)
- **FORCE_ORDER_JAR_TO_ONE:** controllo setting durante creazione ordini da file (#129)
- **Logica `delete_entering_jar`:** migliorata (#110)
- **Ottimizzazione ordini:** gestione jar più piccoli del volume ordine (#133)
- **Gestione `upload_json_formula`:** migliorata

### Fix
- **Fix calcolo volumi barcode:** corretto calcolo errato del volume totale nei controlli barcode jar (#138)
- **Fix `get_not_dispensed_ingredients`** (#111)
- **Messaggi refill:** migliorati durante i controlli barcode (#134)

---

## v1.3.0 → v1.4.0 (27 giugno 2024)

### Feature / Miglioramenti
- **Parser Akzo Azure:** aggiunto parser per AkzoNobel Azure InstrumentCloud
- **Parser Axalta PDF:** migliorato per nuovi template PDF SERVIND (EN e CZ) (#144)
- **Refill senza barcode:** implementato flusso completo (#141)
- **Segnalazione esito ordine su Redis:** invio esito ordine via Redis (#142) [Akzo Azure InstrumentCloud]
- **Upload JSON formula:** gestione file Akzo JSON

### Modifiche / Cleanup
- **Svuota macchina:** implementazione revertita
- **Fix header Akzo Azure InstrumentCloud**
- **Cleanup codice:** rimossi leftover da PR #142 (`update_lbl_recovery`, `store_jar_data hasattr`)
- **Fix logging:** forzatura impostazioni logging all'avvio
- **Fix `pre_load_libGLX_on_banana()`:** chiamata solo fuori da Docker

---

## v1.4.0 → v1.5.0.post1 (20 novembre 2024)

### Feature / Miglioramenti
- **Lingua polacca:** aggiunta completa localizzazione PL
- **Parser CarColourService ordini:** nuovo parser ordini (#145)
- **Messaggi UI:** maggiore chiarezza, nuovi messaggi per IT, FR, ES, DE
- **Manuali e QR Code:** aggiunti per troubleshooting

### Fix
- **Fix traduzioni PL:** fix multipli sulle traduzioni polacche
- **Fix `UnboundLocalError`:** corretto riferimento a variabile `url` prima dell'assegnazione
- **Fix `async_timeout`:** aggiunta keyword `async` mancante per context manager

---

## v1.5.0.post1 → v1.5.0.post2 (29 novembre 2024)

### Fix
- **Fix `RedisOrderPublisher`:** rimossa keyword `await` non necessaria da `_setup_comm()`

---

## v1.5.0.post2 → v1.5.0.post3 (5 dicembre 2024)

### Fix
- **Fix barcode info Mixit Cloud:** corretto problema di informazioni mancanti sul barcode con Mixit Cloud

---

## v1.5.0.post3 → v1.5.0.post4 (11 dicembre 2024)

### Miglioramenti
- **Parser Palini INI:** `parse_palini_ini_order` ora gestisce serie toner diverse dalla 907

---

## v1.5.0.post4 → v1.5.0.post5 (3 marzo 2025)

### Fix / Miglioramenti
- **Generazione nome file JSON:** slash (`/`) sostituiti con underscore (`_`) nei nomi file

---

## v1.5.0.post5 → v1.5.0.post6 (17 marzo 2025)

### Fix / Refactoring
- **Icona warning lampeggiante:** visibile solo se stato app ≠ `app_running` dopo controlli firmware (RM232)
- **Refactoring logica warning icon**
- **Fix:** `assert` in `set_warning_icon` sostituito con controllo condizionale

---

## v1.5.0.post6 → v1.5.0.post7 (18 marzo 2025)

### Fix / UI
- **Fix eventi spuri barcode reader:** migliorata logica di filtraggio
- **UI sinottico four_head:** rimosso bottone non necessario da `four_head.ui`

---

## v1.5.0.post7 → v1.6.0 (7 aprile 2025)

### Feature / Miglioramenti
- **Sistema Svuota Macchina CR:** implementazione completa (#148) con validazione (#149)
- **Recovery mode per mancato refill:** recupero ordine per mancato refill (#150), poi revertito e rielaborato
- **Popup Barcode Refill:** refactoring (#151)
- **HeadStatusApi:** nuova API per lo stato delle teste
- **Lingue nordiche:** aggiunte localizzazioni danese, finlandese e norvegese
- **Input barcode manuale:** toggle tastiera per dialog di input barcode manuale
- **Rimozione jar async:** riordinata per garantire rimozione dal JSON di recovery prima della cancellazione del task
- **Fix rimozione jar veloce:** rimozione jar dai dati di recovery se rilevato troppo velocemente
- **Fix path KCC gravity in Docker:** ri-aggiunto bottone “download KCC Gravity file” nella pagina debug
- **Feature batch marzo 2025** (#152)
- **Fix InputDialog:** corretto `hide_dialog()` mancante
- **Bottone:** svuota lista recovery jars

---

## v1.6.0 → v1.7.0 (31 luglio 2025)

### Feature / Miglioramenti
- **DevTools PyQtWebEngine:** aggiunti DevTools nel browser integrato
- **Barcode reader:** ulteriori miglioramenti per ridurre letture di eventi spuri

### Fix
- **Fix recovery mode:** fix minore

---

## v1.7.0 → v1.8.0 (12 dicembre 2025)

### Feature / Miglioramenti principali
- **Supporto CRX:** logica completa per varianti macchina CR2/CR3 (#153)  
  - inizializzazione task jar personalizzata  
  - gestione barcode pendente con doppio shuttle su `JAR_INPUT_ROLLER_PHOTOCELL` e `JAR_DISPENSING_POSITION_PHOTOCELL`
  - check presenza PPS HEAD 1 (rm414)
  - action pages per varianti CRX 
- **Barcode EAN13:** troncato a 12 cifre (sia manuale che scan CR3/CR2)
- **Parser nuovi:** Multichem Greenline Cloud PDF
- **Lettura volume via barcode:** nuova modalità (rm396), con miglioramenti iterativi
- **Web UI `app_settings`:** interfaccia web per modificare `app_settings` (rm335)
- **Popup Refill migliorato:**  
  - bottone “FILL UP” (rm393)  
  - selezione circuito manuale (rm394)  
  - font più grande per scelte refill  
  - ignorato buffer da barcode fisso CR4/CR6 (rm343)  
  - ridotte da 6 a 5 le impostazioni del popup
- **Recovery mode:** miglioramenti UX (rm338), gestione CR2, fix `run_recovery_actions`
- **Popup eventi:** descrizione salvata in lingua inglese (#154), evitato popup per RESET
- **Lingua thai:** aggiunta localizzazione tailandese
- **Traduzioni:** aggiunte traduzioni mancanti per ar, da, de, es, fi, fr, it, no, pl
- **Parser migliorati:**  
  - PaliniColorFinder con `mime_type` `x-wine-extension-ini` (rm321)  
  - `parse_MIXIT_xml` migliorato (rm339)
- **Barcode label:** consapevole della variante macchina per package/shuttle
- **UI:** adattamento per lingue con etichette lunghe (es. tedesco)
- **Fix `barcode_read_blocked_on_refill`** in `RefillDialog`
- **Timeout aumentato:** `wait_for_cr_linear_deliver_line_available`
- **Cleanup:** pulizia `base_application.py`

---

## v1.8.0 → HEAD (ramo dev, in sviluppo)

Il branch `dev` è attualmente allineato a v1.8.0 con i seguenti commit aggiuntivi verso la v1.9.0:

- **Parser Surquimica PDF:** nuovo parser con gestione header “Recipe %” e “Recipe (%)”
- **Dual barcode sincronizzato:** sincronizzazione lettori barcode shuttle/formula con `asyncio.Event`
- **WebSocket hardening:** protezione `ws_server` contro client stale e connection leak  
  - diagnostica eccezioni WebSocket con traceback
- **Fix MachineHead:** prevenuto `IndexError` su lista runners vuota durante `DISPENSING`
- **Fix barcode carousel frozen:** ripristino flag `ready_to_read_a_barcode` quando il carousel è congelato
