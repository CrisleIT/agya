# Changelog

## v1.1.0 [stable] - 2026-12-14

Supporto nativo ai token OAuth `unified` di Antigravity CLI con piena retrocompatibilità legacy.

### Novità e miglioramenti
- **Supporto formato `antigravity-oauth-token-unified`** ([agy-account](agy-account), [agy-wrapper](agy-wrapper)):
  - Riconoscimento e gestione sia del formato unified (`antigravity-oauth-token-unified` + marker `antigravity-oauth-token-unified-session`) sia del formato legacy (`antigravity-oauth-token`), mantenendo la stessa precedenza di risoluzione di `agy-bin`.
  - Aggiunti helper dedicati Bash (`is_unified_token`, `resolve_cli_token_file`, `install_cli_token`) e Python (`is_unified_token_data`, `resolve_cli_token_path`, `install_cli_token_bytes`).
  - Pulizia automatica dei file token del formato opposto al cambio profilo o alla sincronizzazione (`setup_unified_links`, `safe_sync_token`, `sync_refreshed_bytes`, `cmd_switch`, `cmd_run`).
  - Aggiornati `agya list`, `agya whoami`, `agya save`, `agya login` (`cmd_add`), `agyas` (`cmd_run`) e il probe ACP (`probe_acp_token`).
- **Ripristino e migrazione automatica nel wrapper `agy`** ([agy-wrapper](agy-wrapper)):
  - Ripristino pre-esecuzione nel percorso corretto (legacy o unified) a partire dal `token.json` del profilo attivo.
  - Migrazione automatica al formato unified se un profilo unified era stato scritto temporaneamente in `antigravity-oauth-token` (con verifica di corrispondenza email).
  - Aggiornamento `sync_on_exit` per sincronizzare sia `token.json` sia la home isolata del profilo nel formato appropriato, rimuovendo eventuali file obsoleti.
- **Sicurezza e igiene repository** ([.gitignore](.gitignore)):
  - Esclusi anche `antigravity-oauth-token-unified` e `antigravity-oauth-token-unified-session` dal tracciamento Git.
- **Documentazione** (commit `ebb392a` dopo `v1.0.0`):
  - Esplicitato lo sviluppo assistito da IA in [README.md](README.md), [README.it.md](README.it.md), [NOTICE](NOTICE) e nelle intestazioni degli script.

## v1.0.0 [stable] - 2026-11-28

Prima release stabile di Antigravity CLI Accounts (`agya`).
