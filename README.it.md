# Antigravity CLI Accounts (`agya`)

🌐 **Lingua:** [English](README.md) · **Italiano**

Gestore multi-account Google rapido e sicuro per **Google Antigravity CLI (`agy`)** su **Linux**.

Consente di memorizzare più profili Google sullo stesso sistema Linux, verificarne lo stato di autenticazione e il piano Google AI attivo, passare da un account all'altro con un solo comando o eseguire sessioni al volo con un profilo specifico mantenendo unificata la cronologia locale delle conversazioni (`/resume` e `--resume`).

**Scopo del progetto:** `agya` **non** è pensato per eludere o aggirare limiti di utilizzo o quote, bensì per utilizzare **l'account Google corretto per ogni progetto**: ad esempio lavorare su sviluppi aziendali con l'account aziendale e su sviluppi personali con l'account personale.

> **Nota legale e di affiliazione:** Questo è un progetto open-source indipendente e **non ufficiale**. Non è affiliato, approvato, sponsorizzato o supportato da Google LLC. *Google* e *Google Antigravity* sono marchi registrati dei rispettivi proprietari.

---

## Caratteristiche principali

- **Cambio account immediato (`agys`)**: imposta l'account predefinito globale per tutti i comandi `agy`.
- **Esecuzione al volo isolata (`agyas`)**: avvia `agy` con un profilo specifico senza modificare l'account predefinito attivo (supporta prompt, opzioni e `--resume=<ID>`).
- **Verifica stato token e piano Google AI (`agya list`)**:
  - Controlla in parallelo la validità effettiva della sessione tramite l'interfaccia ufficiale `agy-bin acp`.
  - Rinnova automaticamente i token temporanei scaduti quando il `refresh_token` è valido, oppure segnala chiaramente `Scaduto (login)` se il login va ripetuto.
  - Mostra il piano rilevato dal backend (`Google AI Pro (Attivo)`, `Google AI Plus (Attivo)`, `Google AI Ultra (Attivo)`, `Free (Nessun abb. attivo)`).
  - Supporta `--offline` (`--cached`) per consultare istantaneamente i dati in cache locale senza chiamate di rete.
- **Protezione anti-corruzione dei token**: prima di aggiornare o sincronizzare un file `token.json`, verifica la corrispondenza esatta tra l'email salvata nel profilo (`meta.json`) e l'email contenuta nel token.
- **Sessioni locali unificate**: condivide conversazioni, cronologia e directory `brain` tra i profili sullo stesso utente Linux, così da poter elencare e riprendere qualsiasi sessione con `/resume` o `--resume=<id>`.
- **Wrapper intelligente `agy`**: traduce trasparentemente `--resume=<id>`, `--resume <id>`, `-r <id>`, `resume <id>` verso il flag nativo `--conversation`, mantenendo sincronizzato il token al termine dell'esecuzione.
- **Portabile per Linux (root e utenti standard)**: supporta l'installazione in `~/.local/bin` (e `/usr/local/bin` se scrivibile) con completamento automatico Bash.

---

## Come funziona (Architettura)

Il progetto è composto da due script Bash con helper Python standard library (zero dipendenze esterne):

1. **[`agy-account`](agy-account)** (collegato come `agya`, `agys`, `agyas`, `agy-account`, `agy-switch`, `agy-as`):
   - Gestisce i profili isolati in `~/.agy-accounts/profiles/<nome>/` (directory con permessi `0700`, file `token.json` con permessi `0600`).
   - Esegue login, salvataggio, verifica live via `agy-bin acp`, cambio profilo, esecuzione al volo (`agyas`), sub-shell e unificazione delle conversazioni locali.
2. **[`agy-wrapper`](agy-wrapper)** (installato come `agy`):
   - Mantiene il binario ufficiale originale come `agy-bin` senza alterarlo.
   - Traduce i parametri `--resume` e sincronizza in sicurezza gli eventuali refresh token prodotti durante la sessione.

---

## Requisiti

- Sistema **Linux** con **Bash**
- **Google Antigravity CLI (`agy`)** già installato ufficialmente e accessibile nel `PATH` (o in `~/.local/bin` / `/usr/local/bin`)
- **Python 3** (usa esclusivamente moduli della libreria standard)

---

## Installazione

```bash
git clone https://github.com/crisleit/agya.git
cd agya
chmod +x agy-account agy-wrapper
./agy-account install
source ~/.bashrc
```

Cosa esegue `./agy-account install`:
1. Individua il binario nativo di Antigravity CLI e lo preserva come `agy-bin` (senza modificarlo).
2. Installa il wrapper `agy` e i collegamenti `agya`, `agys`, `agyas`, `agy-account`, `agy-switch`, `agy-as` in `~/.local/bin` (e in `/usr/local/bin` se eseguito con i permessi adeguati).
3. Unifica eventuali conversazioni pregresse e ricrea i link delle sessioni condivise.
4. Aggiunge in modo idempotente l'autocompletamento TAB in `~/.bashrc`.

> Se `~/.local/bin` non è ancora nel tuo `PATH` e non hai usato `sudo`, aggiungi al tuo `~/.bashrc`:
> ```bash
> export PATH="$HOME/.local/bin:$PATH"
> ```

---

## Utilizzo rapido

### 1. Salvare o aggiungere account Google

Se hai già effettuato il login con `agy`:
```bash
agya save personale
```

Per autenticare un nuovo profilo tramite il flusso di login ufficiale di `agy-bin`:
```bash
agya login lavoro
```

### 2. Verificare stato token e piano Google AI

```bash
agya list
```

Esempio di output:
```text
Profili Google Account configurati per AGY:

    PROFILO          EMAIL GOOGLE                 SCADENZA TOKEN       STATO TOKEN      ABBONAMENTO AI
--- ---------------- ---------------------------- -------------------- ---------------- -------------------------
*   lavoro           nome@azienda.example         2026-11-28 04:20:11  Attivo           Google AI Pro (Attivo)
    personale        utente@personale.example     2026-11-28 04:25:19  Attivo           Google AI Pro (Attivo)
    test             demo@test.example            2026-11-28 04:25:21  Attivo           Free (Nessun abb. attivo)
```

Per consultare istantaneamente i dati già memorizzati in cache senza contattare la rete:
```bash
agya list --offline
```

Dettagli dell'account attivo corrente:
```bash
agya whoami
```

### 3. Cambiare account attivo (`agys`) o usarlo al volo (`agyas`)

Cambio permanente del profilo predefinito usato da `agy`:
```bash
agys lavoro
agy
```

Esecuzione singola con un profilo diverso, senza cambiare il predefinito globale:
```bash
agyas personale
agyas personale -p "Riassumi questo repository"
agyas personale --resume=<ID_CONVERSAZIONE>
```

Apertura di una sub-shell dedicata a un profilo specifico:
```bash
agya shell lavoro
```

### 4. Riprendere conversazioni locali (`resume`)

```bash
agya resume
agy --resume=<ID_CONVERSAZIONE>
```

---

## Riepilogo comandi

| Comando | Alias | Descrizione |
| :--- | :--- | :--- |
| `agya list [--offline]` | `agya ls` | Verifica token, rinnovo automatico e piano Google AI di tutti i profili |
| `agya whoami [--offline]` | `agya status`, `current` | Mostra profilo attivo, email, validità token, piano AI e sessioni |
| `agys <nome>` | `agya switch <nome>`, `use` | Imposta `<nome>` come account predefinito globale per `agy` |
| `agyas <nome> [args...]` | `agya run <nome>`, `exec` | Esegue `agy` al volo con `<nome>` senza cambiare il default globale |
| `agya login <nome>` | `agya add <nome>`, `new` | Avvia il login ufficiale di `agy` in ambiente isolato e salva il profilo |
| `agya save <nome>` | `agya import <nome>` | Salva la sessione `agy` attualmente attiva come profilo `<nome>` |
| `agya shell <nome>` | — | Apre una sub-shell configurata per usare il profilo `<nome>` |
| `agya resume [id]` | `sessions`, `history` | Elenca le ultime sessioni locali o riprende direttamente `[id]` |
| `agya repair` | `fix-conversations` | Unifica i database locali delle conversazioni tra tutti i profili |
| `agya sync` | — | Sincronizza manualmente il token attivo nel profilo corrispondente |
| `agya rename <v> <n>` | — | Rinomina un profilo esistente |
| `agya remove <nome>` | `rm`, `delete` | Elimina un profilo salvato (previa conferma) |
| `agya install` | — | Installa/aggiorna wrapper, link simbolici e completamento Bash |
| `agya version` | `--version`, `-v` | Mostra la versione corrente di Antigravity CLI Accounts |
| `agya help` | `--help`, `-h` | Mostra la guida ai comandi |

> La documentazione estesa multilingua (inclusa la guida approfondita su `agyas`) è disponibile nella **GitHub Wiki** (`Home` -> `IT-Home` / `EN-Home`).

---

## Sicurezza, Privacy e Conformità ai Termini Google

Questo strumento è stato progettato tenendo conto della sicurezza locale e dei **Google Terms of Service** / **Google Antigravity Additional Terms of Service**:

1. **Solo binario e protocollo ufficiali (`agy-bin`)**:
   - `agya` non modifica `agy-bin`, non estrae segreti/credenziali client OAuth interni, non chiama endpoint privati non documentati e non funge da bridge o proxy OAuth verso client di terze parti non autorizzati (pratica vietata dai termini di Antigravity).
   - Tutte le operazioni di login, esecuzione e verifica stato (`agy-bin acp`) avvengono tramite l'eseguibile ufficiale installato dall'utente.
2. **Usare l'account corretto per ogni progetto (nessun aggiramento dei limiti):**
   - `agya` **non** è pensato per eludere il superamento dei limiti d'uso o delle quote, ma per usare **l'account Google corretto per ogni progetto**: ad esempio lavorare su sviluppi aziendali con l'**account aziendale** e su sviluppi personali con l'**account personale**.
   - **Attenzione:** non utilizzare profili multipli o automazioni per aggirare sistematicamente limiti d'uso, rate-limit o quote (`429` / `RESOURCE_EXHAUSTED`). L'evasione dei limiti di servizio può violare i Termini di Servizio di Google e comportare la limitazione o sospensione degli account.
3. **Storage locale protetto**:
   - Tutti i token restano esclusivamente in locale (`~/.agy-accounts/profiles/<nome>/token.json`, permessi `0600`, cartelle `0700`).
   - Non includere mai la directory `~/.agy-accounts` o file `token.json` in backup pubblici o repository Git.

---

## Autore e Licenza

- **Sviluppatore:** Cristian Salvo Leonardi
- **Nome in codice progetto:** `agya`
- **Sito Web:** [https://www.crisle.it](https://www.crisle.it)
- **Sviluppo:** Progetto sviluppato mediante l'uso di sistemi di Intelligenza Artificiale (IA)
- **Licenza:** [Apache License 2.0](LICENSE) (vedi [NOTICE](NOTICE) — si applica esclusivamente ai file di questo repository; Google Antigravity CLI resta regolato dai Termini di Servizio di Google)

---

> [!CAUTION]
> **⚠️ Disclaimer — Nessuna rotazione automatica degli account**
>
> In **Antigravity CLI Accounts (`agya`)** **non sarà mai implementata la rotazione automatica degli account** (né alcun meccanismo di failover automatico al raggiungimento di limiti di utilizzo, rate-limit o errori `429`), in quanto ciò comporterebbe una violazione dei Termini di Servizio del software originale (**Google Antigravity**).
>
> La selezione e il cambio di profilo avvengono esclusivamente su comando manuale dell'utente.
