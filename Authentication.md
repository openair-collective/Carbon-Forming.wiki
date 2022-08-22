# Authentication [DRAFT]

```mermaid
sequenceDiagram
    User->>Firebase: Login to IDP
    activate Firebase
    Firebase->>User: Redirect to Discord auth
    deactivate Firebase
    User->>Discord: Authenticate/Authorize
    activate Discord
    Discord-->>Firebase: Authorized
    activate Firebase
    deactivate Discord
    Note right of Firebase: Find/create Firestore User (discordId)
    Firebase-->>User: Return Firebase/Discord tokens
    deactivate Firebase
            
```