# Authentication [DRAFT]

```mermaid
sequenceDiagram
    Client->>Firebase: Login to IDP
    activate Firebase
    Firebase->>Client: Redirect to Discord auth
    deactivate Firebase
    Client->>Discord: Authenticate/Authorize
    activate Discord
    Discord-->>Client: Redirect with OAuth 2.0 Auth Code
    activate Client
    deactivate Discord
    Client->>Firebase: Auth Code to Firebase
    activate Firebase
    Note right of Firebase: Find/create Firebase User using discordId.
    Firebase-->>Client: Return Firebase/Discord tokens
    deactivate Firebase
            
```

---
### Notes

1. We authenticate users through Discord and Firebase so they can use things like Firestore
1. Authenticated OAuth2 Discord users can only retrieve their own data and a limited subset of data from their Guilds
1. Authenticated OAuth2 Bots have full access to all discord APIs for their Guilds. We would have to sort out how to use a Bot as a service in order to pull Guild member information into the application.