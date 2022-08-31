## Application Schema [DRAFT]

```mermaid
erDiagram
  Team ||..|{ Project : has_many
  Competition ||--|{ Project : has_many
  TeamUser }|--|| User : has
  TeamUser }|--|| Team : has

  User {
    string id PK "discordId"
  }

  Team {
    string id PK
    string country
    string state "region, province"
    string city
    string avatar "uri or cloud store reference"
    boolean terms "uri or cloud store reference"
  }

  TeamUser {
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
    array bill_of_materials 
    string design_doc "link or file upload?"
    number captured_co2
    boolean opensource_terms
    integer state "draft = 0, submitted = 1"
    number measurement_start
    number measurement_end
    number humidity
    number temp
    number energy
  }
```

## Queries [DRAFT]

* User Teams
* Team Users
* All Teams
* Team Projects
* All Competitions
* Competition Projects
