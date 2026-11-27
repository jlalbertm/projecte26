# projecte26
Projecte intermodular 2º de Desenvolupament d'aplicacions WEB


erDiagram
    USERS ||--o{ API_KEYS : genera
    USERS ||--o{ FAVORITE_CHARGERS : guarda
    USERS ||--o{ CHARGER_REPORTS : envia
    USERS ||--o{ CHARGER_REPORTS : revisa
    USERS ||--o{ API_LOGS : registra
    CHARGING_STATIONS ||--o{ FAVORITE_CHARGERS : es_favorit
    CHARGING_STATIONS ||--o{ CHARGER_REPORTS : rep

    USERS {
        bigint id PK
        string username UK
        string email UK
        string password
        enum role "conductor, gestor, admin"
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
        enum status "disponible, en_revisio, no_disponible"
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
        enum reason "avariat, ocupat, altres"
        string comment
        enum status "pendent, aprovat, rebutjat"
        bigint reviewed_by FK
        timestamp created_at
    }
    API_KEYS {
        bigint id PK
        bigint user_id FK
        string key_hash
        int rate_limit
        boolean is_active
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

