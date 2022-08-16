# Application Schema [DRAFT]

```mermaid
erDiagram
  Team ||..|{ Project : has_many
  Competition ||--|{ Project : has_many
  TeamUser }|--|| User : has
  TeamUser }|--|| Team : has

  User {
    string id PK
    string discordId
  }

  Team {
    string id PK
    string country
    string state "region, province"
    string city
  }

  TeamUser {
    string id PK
    string user_id FK
    string team_id FK
    bool admin
  }

  Competition {
    string id PK
    string name
    string description
    datetime start
    datetime end
  }

  Project {
    string id
    string competition_id FK
    string team_id FK
  }
```