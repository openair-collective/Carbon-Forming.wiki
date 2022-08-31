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
    boolean terms
  }

  TeamUser {
    string id PK
    string team_id FK
    string user_id FK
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

  TeamProject {
    string id PK
    string team_id FK
    string project_id FK
  }

  CompetitionProject {
    string id PK
    string project_id FK
    string team_id FK
  }

```

## Queries [DRAFT]

* User - users/{user_id}
* User Teams - userTeams/{user_id}
* Team Users - teamUsers/{team_id}
* Team user - teamUsers/{team_id}/{user_id}
* All Teams - teams
* Team Projects - teamProjects/{team_id}
* Team Project - teamProjects/{team_id}/{project_id}
* All Competitions - competitions/
* Competition Projects - competitionProjects/{comp_id}
* Competition Project - competitionsProjects/{comp_id}/{project_id}
