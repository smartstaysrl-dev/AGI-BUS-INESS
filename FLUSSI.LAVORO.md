# FLUSSI DI LAVORO — Processi End-to-End

## Flusso 1: Approvvigionamento Materia Prima

```
AMMINISTRAZIONE.ACQUISTI          Identifica necessità, negozia con fornitori
        │
        ▼
RICEZIONE.MATERIAPRIMA            Riceve merce, verifica DDT e quantità
        │
        ▼
LABORATORIO.ANALISI               Analizza campioni, emette certificato
        │
        ▼
UFFICIO.QUALITA                   Approva / Rigetta il lotto
        │
        ├── ✅ Approvato → Magazzino (LOGISTICA)
        └── ❌ Rigettato → Reso al fornitore (ACQUISTI)
```

## Flusso 2: Ciclo di Produzione

```
UFFICIO.PRODUZIONE                Pianifica produzione, richiede materie prime
        │
        ▼
UFFICIO.LOGISTICA                 Prepara materiali da magazzino
        │
        ▼
UFFICIO.PRODUZIONE                Esegue produzione
        │
        ▼
LABORATORIO.ANALISI               Analisi prodotto finito
        │
        ▼
UFFICIO.QUALITA                   Certificazione qualità
        │
        ├── ✅ Conforme → Magazzino prodotti finiti (LOGISTICA)
        └── ❌ Non conforme → Rilavorazione o scarto (PRODUZIONE)
```

## Flusso 3: Ciclo Commerciale (Ordine → Consegna)

```
AMMINISTRAZIONE.PROPOSTE          Riceve richiesta cliente, crea preventivo
        │
        ▼
AMMINISTRAZIONE.COMMERCIALE       Negozia condizioni, conferma ordine
        │
        ▼
UFFICIO.PRODUZIONE                Inserisce ordine in pianificazione
        │
        ▼
UFFICIO.LOGISTICA                 Prepara spedizione prodotto finito
        │
        ▼
AMMINISTRAZIONE.CONTABILITA       Emette fattura
        │
        ▼
AMMINISTRAZIONE.FINANZA           Monitora incasso
```

## Flusso 4: Gestione Personale

```
AMMINISTRAZIONE.PERSONALE         Riceve richiesta assunzione / modifica
        │
        ├── Assunzione → LEGALE (contratto) → PAGHE (setup busta paga)
        ├── Formazione → SICUREZZA (corso obbligatorio) → PERSONALE (aggiorna fascicolo)
        └── Cessazione → LEGALE (chiusura contratto) → PAGHE (liquidazione)
```

## Flusso 5: Manutenzione

```
UFFICIO.MANUTENZIONE              Riceve segnalazione guasto
        │
        ├── Intervento interno → esegue e documenta
        └── Intervento esterno → ACQUISTI (ordine ricambi/servizio)
                │
                ▼
        UFFICIO.SICUREZZA          Verifica sicurezza post-intervento
```

## Flusso 6: Escalation

```
Qualunque agente                  Problema non risolvibile
        │
        ▼
DIRETTORE.OPERATIVO               Valuta e decide
        │
        ├── Risolto → Risponde all'agente
        └── Strategico → DIRETTORE.GENERALE → Decisione finale
```
