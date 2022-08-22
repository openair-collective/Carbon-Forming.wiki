# Authentication [DRAFT]

```mermaid
sequenceDiagram
    User->>Firebase: Login to IDP
    activate Firebase
    Firebase-->>User: Redirect to Discord auth
    deactivate Firebase
    User->>Discord: Authenticate/Authorize
    activate Discord
    Discord->>Firebase: Create Firebase/Discord tokens
    activate Firebase
    deactivate Discord
    Note right of Firebase: find/create Firestore User (discordId)
    Firebase-->>User: Return Firebase/Discord tokens
    deactivate Firebase
            
```