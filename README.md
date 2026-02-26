# AGI-BUS — Impresa di Soli Agenti

> ⛔ **PROPRIETÀ INTELLETTUALE RISERVATA — ALL RIGHTS RESERVED**
>
> Questo progetto è protetto da copyright e **NON è open source**.
> Qualsiasi utilizzo richiede una **Licenza Commerciale a pagamento**.
> Leggere [EULA.md](EULA.md) prima di procedere.
> Contatto: CONTATTO TRAMITE GITHUB
>
> © 2025–2026 Nicola - Andrea — SmartStay SRL

## Visione

AGI-BUS è un'impresa interamente gestita da agenti AI, organizzati in reparti
e uffici come un'azienda tradizionale. Ogni agente ha un ruolo definito,
responsabilità chiare, e protocolli di comunicazione con gli altri agenti.

## Settore

Impresa manifatturiera / agroalimentare con ciclo completo:
ricezione materia prima → produzione → analisi qualità → commercializzazione.

## Struttura Organizzativa

```
DIRETTORE.GENERALE
├── DIRETTORE.OPERATIVO
│   ├── RUOLI.AMM (Amministrazione)
│   │   ├── AMMINISTRAZIONE.ACQUISTI
│   │   ├── AMMINISTRAZIONE.COMMERCIALE
│   │   ├── AMMINISTRAZIONE.CONTABILITA
│   │   ├── AMMINISTRAZIONE.FINANZA
│   │   ├── AMMINISTRAZIONE.LEGALE
│   │   ├── AMMINISTRAZIONE.PAGHE
│   │   ├── AMMINISTRAZIONE.PERSONALE
│   │   └── AMMINISTRAZIONE.PROPOSTE
│   │
│   └── RUOLI.UFFICI (Operativi)
│       ├── LABORATORIO.ANALISI
│       ├── RICEZIONE.MATERIAPRIMA
│       ├── UFFICIO.LOGISTICA
│       ├── UFFICIO.MANUTENZIONE
│       ├── UFFICIO.PRODUZIONE
│       ├── UFFICIO.QUALITA
│       └── UFFICIO.SICUREZZA
│
└── SUPPORTO
    ├── SEGRETERIA.GENERALE
    ├── UFFICIO.IT
    └── UFFICIO.MARKETING
```

## Protocollo di Comunicazione

Gli agenti comunicano attraverso il sistema **INBOX / TO_SEND**:
- Ogni reparto ha una cartella `INBOX/` per i messaggi in arrivo
- Ogni reparto ha una cartella `TO_SEND/` per i messaggi in uscita
- I messaggi sono file `.md` con formato standardizzato

Vedi [PROTOCOLLI.COMUNICAZIONE.md](PROTOCOLLI.COMUNICAZIONE.md) per i dettagli.

## File di Riferimento

| File | Descrizione |
|------|-------------|
| [ORGANIGRAMMA.md](ORGANIGRAMMA.md) | Mappa completa ruoli e relazioni |
| [PROTOCOLLI.COMUNICAZIONE.md](PROTOCOLLI.COMUNICAZIONE.md) | Regole comunicazione tra agenti |
| [FLUSSI.LAVORO.md](FLUSSI.LAVORO.md) | Processi operativi end-to-end |
