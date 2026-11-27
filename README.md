# projecte26
Projecte intermodular 2º de Desenvolupament d'aplicacions WEB

## 📊 Model de Dades (Diagrama Entitat-Relació)

El següent diagrama mostra l'estructura relacional de la base de dades en **MySQL 8.0**, separant les dades públiques ingerides (punts de recàrrega, trànsit i meteorologia de l'àrea de València) de la gestió d'usuaris, reportes ciutadans i monitoratge del sistema.

```mermaid
erDiagram
    USERS ||--o{ API_KEYS : "1:N genera"
    USERS ||--o{ FAVORITE_CHARGERS : "1:N guarda"
    USERS ||--o{ CHARGER_REPORTS : "1:N envia"
    USERS ||--o{ CHARGER_REPORTS : "1:N revisa"
    USERS ||--o{ API_LOGS : "1:N registra"
    CHARGING_STATIONS ||--o{ FAVORITE_CHARGERS : "1:N es_favorit"
    CHARGING_STATIONS ||--o{ CHARGER_REPORTS : "1:N rep"

    USERS {
        bigint id PK
        string username UK
        string email UK
        string password
        enum role "conductor | gestor | admin"
        timestamp created_at
    }

    CHARGING_STATIONS {
        bigint id PK
        string external_id UK
        string name
        string operator
        decimal latitude
        decimal longitude
        string connector_type
        decimal power_kw
        enum status "disponible | en_revisio | no_disponible"
        timestamp updated_at
    }

    FAVORITE_CHARGERS {
        bigint id PK
        bigint user_id FK
        bigint charging_station_id FK
        timestamp created_at
    }

    CHARGER_REPORTS {
        bigint id PK
        bigint user_id FK
        bigint charging_station_id FK
        enum reason "avariat | ocupat | altres"
        string comment
        enum status "pendent | aprovat | rebutjat"
        bigint reviewed_by FK
        timestamp created_at
    }

    API_KEYS {
        bigint id PK
        bigint user_id FK
        string key_hash
        int rate_limit
        boolean is_active
        timestamp created_at
    }

    TRAFFIC_INCIDENTS {
        bigint id PK
        string external_id UK
        string title
        string description
        decimal latitude
        decimal longitude
        timestamp updated_at
    }

    WEATHER_OBSERVATIONS {
        bigint id PK
        string municipality_code
        decimal temperature
        int rain_probability
        string alert_level
        timestamp updated_at
    }

    API_LOGS {
        bigint id PK
        bigint user_id FK
        string endpoint
        int status_code
        int response_ms
        timestamp created_at
    }

    SERVICE_ALERTS {
        bigint id PK
        string service_name
        string error_message
        timestamp notified_at
        timestamp resolved_at
    }
```

### Relacions principals:
* **1:N (`users` → `favorite_chargers` ← `charging_stations`):** Permet als conductors registrats guardar fins a 10 punts de recàrrega habituals.
* **1:N (`users` → `charger_reports` ← `charging_stations`):** Gestiona els avisos d'avaria o ocupació enviats pels usuaris i la seua posterior validació per part d'un gestor (`reviewed_by`).
* **1:N (`users` → `api_keys`):** Assigna claus d'accés personalitzades per a consumir l'API pública amb un límit ampliat (120 req/min).
* **Taules independents (`traffic_incidents`, `weather_observations`):** S'actualitzen periòdicament mitjançant tasques programades (*Cron*) sense bloquejar les consultes dels usuaris.

