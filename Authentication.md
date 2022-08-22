# Authentication [DRAFT]

```mermaid
sequenceDiagram
    User->>Firebase: Login to IDP
    activate Firebase
    Firebase-->>User: Redirect to Discord Auth
    deactivate Firebase
    User-->>Discord: Authenticate
    activate Discord
    Discord->>Firebase: Create Firebase/Discord Tokens (Authorize)
    activate Firebase
    deactivate Discord
    Firebase-->>User: Return Firebase/Discord tokens
    deactivate Firebase
            
```