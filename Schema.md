## Application Schema [DRAFT]

```mermaid
erDiagram
  Team ||..|{ Project : has_many
  Competition ||--|{ Project : has_many
  TeamMembership }|--|| User : has
  TeamMembership }|--|| Team : has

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

  TeamMembership {
    string id PK
    string user_id FK
    string team_id FK
    integer role "admin = 0, standard = 1"
  }

  Competition {
    string id PK
    string name
    string description
    datetime start
    datetime end
  }

  Project {
    string id PK
    string competition_id FK
    string team_id FK
    string name
    string documentation
    number captured_co2
    boolean terms
    integer state "draft = 0, submitted = 1"
  }
```

## Sample Queries [DRAFT]

* All Competitions (active/inactive?)
* All Projects that belong to a Competition
* All Users that belong to a Team
* All Projects that belong to a Team
