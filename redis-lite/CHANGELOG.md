# Registro delle modifiche - Redis Lite

## [1.0.8] 2026-12-11

#### Updated
- Updated base image to v3.24-2026.11.1

## [1.0.7] 2026-11-13

#### Updated
- Updated base image to v3.24-2026.11.0

## [1.0.6] 2026-11-04

#### Updated
- Updated base image to v3.24-2026.10.3

## [1.0.5] 2026-09-12

#### Updated
- Updated base image to v3.24-2026.08.0

## [1.0.4] 2026-06-16

#### Updated
- Updated base image to v3.24

## [1.0.3] 2026-04-16

#### Deprecated
- 32-bit architecture support deprecated following Home Assistant OS 17.0: i386, armhf, armv7 removed from build.yaml

## [1.0.2] 2026-01-18

#### Aggiunto
- Supporto AOF (Append Only File) per persistenza in tempo reale
- Health Check automatico

#### Ottimizzazioni
- Migliorata diagnostica all'avvio con info su file di persistenza
- Ottimizzata configurazione con formato ibrido RDB+AOF

## [1.0.1] 2026-01-17

#### Aggiornato
- Alpine to 3.23

## [1.0.0] 2025-12-20

### Prima release

#### Aggiunto
- **Server Redis base**: Implementazione leggera di Redis/Valkey server
- **Configurazione memoria**: Limite memoria configurabile (default 128MB)
- **Politiche di eviction**: 8 politiche disponibili (default: allkeys-lru)
- **Persistenza opzionale**: Salvataggio dati su disco attivabile/disattivabile
- **Autenticazione password**: Protezione opzionale con password
- **Logging dettagliato**: Informazioni di avvio e configurazione

#### Caratteristiche tecniche
- Basato su Alpine Linux 3.22
- Redis server dalla repository ufficiale Alpine
- Bind su 0.0.0.0 per accessibilità da altri addon
- Porta standard 6379
- Directory dati persistente in `/data/redis`

#### Ottimizzazioni
- **Footprint minimo**: Solo ~20 MB di spazio disco
- **RAM configurabile**: Da 64 MB a diversi GB
- **Avvio rapido**: < 2 secondi
- **Zero dipendenze extra**: Solo Redis, nessun modulo aggiuntivo

#### Casi d'uso supportati
- Cache per Nextcloud/Nextfiles
- File locking distribuito
- Cache distribuita per applicazioni
- Session storage
- Queue management

#### Configurazione predefinita
```yaml
maxmemory: 128mb
maxmemory_policy: allkeys-lru
save_to_disk: true
password: ""
```

### Note sulla compatibilità
- ✅ Home Assistant OS
- ✅ Home Assistant Supervised
- ✅ Home Assistant Container
- ✅ Home Assistant Core (con Docker)
- ✅ Tutte le architetture supportate (ARM, x86, x64)

### Addon compatibili
- **Nextfiles**: Configurare `redis_host: xxxxxxxc-redis-lite`
- Altri addon che richiedono Redis server standard

### Requisiti minimi
- 64 MB RAM disponibile (+ memoria configurata)
- 50 MB spazio disco libero
