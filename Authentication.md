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
    Note right of Firebase: Find/create Firebase User using discordId. Return Firebase/Discord tokens.
    Firebase-->>User: Return Firebase/Discord tokens
    deactivate Firebase
            
```

---
### Notes

1. We authenticate users through Discord and Firebase so they can use things like Firestore
1. Authenticated OAuth2 Discord users can only retrieve their own data and a limited subset of data from their Guilds
1. Authenticated OAuth2 Bots have full access to all discord APIs for their Guilds. We would have to sort out how to use a Bot as a service in order to pull Guild member information into the application.