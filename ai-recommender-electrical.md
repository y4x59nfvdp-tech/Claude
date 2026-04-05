# AI Recommender — Progettazione Elettrica & Fotovoltaica

Web app a file singolo (HTML + CSS + JS inline) che interroga OpenAI GPT-4o per raccomandare il modello AI più adatto tra **Claude Pro**, **ChatGPT Go (GPT-4o)** e **Gemini Plus**, in base al compito professionale selezionato.

---

## File

```
ai-recommender-electrical.html
```

Nessuna dipendenza esterna. Nessun framework. Nessun backend.

---

## Utilizzo

```bash
# Apri direttamente nel browser
xdg-open ai-recommender-electrical.html

# oppure tramite server locale (consigliato per evitare restrizioni CORS)
python3 -m http.server 8080 --directory .
# poi: http://localhost:8080/ai-recommender-electrical.html
```

---

## Flusso utente

1. Inserisci la chiave API OpenAI (`sk-...`) → **Salva**  
2. Seleziona la categoria di compito dal dropdown  
3. (Opzionale) Aggiungi un dettaglio specifico nel campo testo (max 300 caratteri)  
4. Clicca **Ottieni raccomandazione**  
5. Leggi l'output e accedi al servizio consigliato tramite i link in fondo

---

## Categorie di compiti

| # | Categoria |
|---|-----------|
| 1 | Redazione relazione tecnica / perizia elettrica |
| 2 | Analisi e interpretazione normativa (CEI, IEC, DM, GSE, ARERA) |
| 3 | Descrizione impianto per schema unilineare |
| 4 | Pratica autorizzativa (SUAP, SUAP energetico, Terna, GSE) |
| 5 | Redazione offerta / preventivo strutturato |
| 6 | Analisi dati produzione FV e storage (PVGIS, fasce orarie, C-rate) |
| 7 | Automazione e scripting (AutoLISP, VBA, Python, Excel, AutoCAD) |
| 8 | Ricerca normativa o prezzi aggiornati |
| 9 | Gestione email professionale tecnica |
| 10 | Revisione / adattamento documento esistente |

---

## Architettura tecnica

### Struttura del file

```
ai-recommender-electrical.html
├── <head>
│   └── <style>          CSS inline (dark theme, CSS custom properties)
└── <body>
    ├── .container        Layout principale (max-width: 760px)
    │   ├── header        Titolo e sottotitolo
    │   ├── #api-key      Input chiave API + pulsante Salva
    │   ├── #category     Dropdown categorie
    │   ├── #detail       Textarea dettaglio (max 300 car.)
    │   ├── #btn-run      Pulsante invio
    │   └── #output-section
    │       ├── #output-box   Area risposta (font monospace)
    │       └── .service-links  Link Claude / ChatGPT / Gemini
    └── <script>          JS inline
```

### Chiamata API

**Endpoint:** `POST https://api.openai.com/v1/chat/completions`

**Parametri:**
```json
{
  "model": "gpt-4o",
  "temperature": 0.3,
  "max_tokens": 600,
  "messages": [
    { "role": "system", "content": "<SYSTEM_PROMPT>" },
    { "role": "user",   "content": "Compito selezionato: ...\nDettaglio aggiuntivo: ..." }
  ]
}
```

**Timeout:** 28 secondi (`AbortController`)

### System prompt

```
Sei un esperto di AI applicata alla progettazione elettrica e fotovoltaica.
Conosci in dettaglio le caratteristiche dichiarate e i punti di forza di
Claude Pro (Anthropic), ChatGPT Go con GPT-4o (OpenAI) e Gemini Plus (Google),
basandoti su:
- documentazione ufficiale e linee guida pubblicate dai rispettivi produttori
- feedback e confronti presenti in forum tecnici e community online
  (Reddit r/ClaudeAI, r/ChatGPT, Hacker News, forum specializzati AI)

Quando ti viene descritto un compito professionale in ambito elettrico
o fotovoltaico, rispondi SOLO con:
1. Il modello più adatto e perché (testo libero, max 5 righe)
2. Il modello alternativo e perché (max 3 righe)
3. Eventuali limitazioni del modello consigliato per quel compito
   specifico (max 2 righe, solo se rilevanti)

Tono: tecnico, diretto, nessuna formula di cortesia.
```

---

## Gestione chiave API

- L'utente inserisce la chiave nel campo dedicato e clicca **Salva**
- Salvata con `sessionStorage.setItem('oai_key', value)`
- Rimossa automaticamente alla chiusura del browser (sessione)
- Non appare mai nell'output, nei log visibili o nel DOM in chiaro
- Non hardcoded nel codice

---

## Gestione errori (messaggi in italiano)

| Codice HTTP / Condizione | Messaggio visualizzato |
|---|---|
| 401 / `invalid_api_key` | Chiave API non valida o non autorizzata. Verifica la chiave inserita. |
| 429 / `rate_limit_exceeded` | Quota API esaurita o limite di velocità raggiunto. Attendi qualche minuto. |
| 402 / `insufficient_quota` | Credito OpenAI insufficiente. Verifica il tuo account su platform.openai.com. |
| 5xx | Errore del server OpenAI. Riprova tra qualche istante. |
| Timeout (28s) | Il server non ha risposto entro 28 secondi. Riprova. |
| Rete assente | Errore di rete. Controlla la connessione e riprova. |

---

## CSS — variabili principali

```css
--bg:        #0f1117   /* sfondo pagina */
--surface:   #1a1d27   /* sfondo input/output */
--border:    #2c2f3e   /* bordi */
--accent:    #4f8ef7   /* blu primario */
--ok:        #3ecf8e   /* stato chiave salvata */
--warn:      #f7a24f   /* avviso caratteri (≥250) */
--err:       #f75f5f   /* errore / limite caratteri */
--font-mono: 'Cascadia Code', 'Fira Code', 'Consolas', monospace
```

---

## Vincoli rispettati

- Nessuna libreria esterna o framework
- Nessuna logica di raccomandazione hardcoded
- Nessuna memorizzazione permanente (solo `sessionStorage`)
- Responsive: desktop e tablet (`max-width: 760px`, media query a 520px)
- File singolo autocontenuto
