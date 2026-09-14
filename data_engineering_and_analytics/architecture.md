# Microsoft Fabric

```
                  DATA SOURCES
                       │
             ┌─────────┴─────────┐
             │                   │
          PostgreSQL           APIs
             │                   │
             └─────────┬─────────┘
                       │
                       ▼
              ┌─────────────────┐
              │  Fabric Data    │
              │    Factory      │
              │   Pipelines     │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │     OneLake     │
              │                 │
              │  Bronze         │
              │  raw data      │
              └────────┬────────┘
                       │
                 PySpark / SQL
                       │
                       ▼
              ┌─────────────────┐
              │     Silver      │
              │ cleaned data    │
              └────────┬────────┘
                       │
                 SQL / PySpark
                       │
                       ▼
              ┌─────────────────┐
              │      Gold       │
              │ business-ready  │
              │ data            │
              └────────┬────────┘
                       │
              ┌────────┴────────┐
              │                 │
              ▼                 ▼
       Data Warehouse      Power BI
                              │
                              ▼
                    Semantic Model
                              │
                              ▼
                       Reports / DAX
```
