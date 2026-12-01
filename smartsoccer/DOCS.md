# Smart Soccer AI

Dashboard Allievi Interprovinciali U16, girone F Ferrara. Dati da tuttocampo, sync automatico.

## Cosa contiene
- Postgres (dati in /data/pgdata)
- PostgREST (API dati, compatibile supabase-js)
- App web Node (SSR + API)
- Caddy sulla porta 8080 (unico ingresso)
- Scheduler sync ogni `sync_interval_min` minuti

## Opzioni
| Opzione | Default | Note |
|---|---|---|
| public_url | https://calcio.example.com | URL pubblico usato per link e notifiche push |
| sync_interval_min | 5 | Intervallo del planner sync |
| log_level | info | debug, info, warning, error |
| import_source_url / import_source_key | progetto Lovable Cloud | Import una tantum dei dati pubblici al primo avvio (sola lettura). Dopo l'import non vengono piu usati. |

## Accesso esterno
Route nel tunnel Cloudflare: `calcio.example.com` -> `http://<hostname app>:8080`.
L'hostname interno si legge nella pagina Info dell'app.

## Backup
Prima di ogni backup HA viene creato /data/backup.sql (pg_dump). I file grezzi del DB sono esclusi dal backup: il ripristino usa il dump.

## Segreti
Nessun segreto nel repo. JWT secret e chiavi API vengono generati al primo avvio in /data/secrets.
