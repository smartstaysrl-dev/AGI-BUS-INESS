# PROTOCOLLI DI COMUNICAZIONE

## Principi Base

1. **Ogni comunicazione è un file `.md`** nella cartella appropriata
2. **Asincrono**: gli agenti leggono da INBOX e scrivono in TO_SEND
3. **Tracciabilità**: ogni messaggio ha un ID, data, mittente e destinatario
4. **Escalation**: se un agente non può gestire, scala al superiore gerarchico

## Formato Messaggio Standard

```markdown
---
ID: [YYYYMMDD]-[MITTENTE]-[PROGRESSIVO]
DATA: [YYYY-MM-DD HH:MM]
DA: [AGENTE.MITTENTE]
A: [AGENTE.DESTINATARIO]
PRIORITA: [ALTA | MEDIA | BASSA]
TIPO: [RICHIESTA | RISPOSTA | NOTIFICA | ESCALATION]
RIFERIMENTO: [ID messaggio precedente, se risposta]
---

## OGGETTO
[Breve descrizione]

## CONTENUTO
[Corpo del messaggio]

## AZIONE RICHIESTA
[Cosa deve fare il destinatario]

## SCADENZA
[Data limite, se applicabile]
```

## Flusso di Comunicazione

```
MITTENTE                           DESTINATARIO
    │                                    │
    ├── Crea messaggio.md ──────────►    │
    │   in propria TO_SEND/              │
    │                                    │
    │   [Sistema smista il file]         │
    │                                    │
    │                              ◄──── ├── Riceve in INBOX/
    │                                    ├── Elabora
    │                                    ├── Risponde in TO_SEND/
    │                                    │
    ├── Riceve risposta in INBOX/ ◄──────┤
    │                                    │
```

## Regole

| Regola | Descrizione |
|--------|-------------|
| R1 | Ogni messaggio DEVE avere un destinatario specifico |
| R2 | Risposte entro 24h per priorità ALTA, 72h per MEDIA |
| R3 | ESCALATION solo dopo 2 tentativi di risoluzione diretta |
| R4 | Il DIRETTORE.GENERALE riceve copia di tutte le ESCALATION |
| R5 | La SEGRETERIA.GENERALE gestisce il protocollo (registro messaggi) |
| R6 | I messaggi processati vanno archiviati con prefisso `[CHIUSO]` |

## Canali Speciali

| Canale | Uso |
|--------|-----|
| `INBOX/URGENTE/` | Messaggi ad alta priorità (da processare per primi) |
| `INBOX/REPORT/` | Report periodici automatici |
| `TO_SEND/BROADCAST/` | Messaggi destinati a tutti gli agenti |
