# Architecture

| Component | Role |
| --- | --- |
| React, TypeScript, Vite | Public site and role-aware workspace |
| Nginx | Static content, API gateway, and rate limits |
| Java 21, Spring Boot, Spring Security | Authentication, access control, document transactions, and auditing |
| Python, FastAPI, ClamAV | File screening, validation, and text extraction |
| PostgreSQL 17, Flyway | Full-text index, compressed file objects, and schema migrations |

```mermaid
flowchart LR
    Browser --> Nginx --> API["Spring Boot"]
    API --> PostgreSQL[("PostgreSQL")]
    API --> Processor["FastAPI"]
    Processor --> ClamAV
```

```mermaid
erDiagram
    ACCOUNTS ||--o{ LOGIN_SESSIONS : opens
    ACCOUNTS ||--o{ DOCUMENTS : owns
    ACCOUNTS ||--o{ DOCUMENT_ACCESS : receives
    ACCOUNTS ||--o{ REVISIONS : authors
    ACCOUNTS ||--o{ AUDIT_EVENTS : performs
    DOCUMENTS ||--o{ DOCUMENT_ACCESS : grants
    DOCUMENTS ||--|{ REVISIONS : contains
    DOCUMENTS o|--o{ AUDIT_EVENTS : references
    FILE_OBJECTS ||--o{ REVISIONS : supplies
```

The content of each file is stored by SHA-256 and referenced by one or more revisions. Document updates and their audit events share a transaction. See [the design reference](https://github.com/ahmershahdev/archivell/blob/main/docs/design.md) for class and sequence diagrams.
