## Application Schema [DRAFT]

```mermaid
erDiagram
  User ||..|{ Team : contains
  Team ||..|{ User : contains
  Project ||..|| Team : belongs_to
  Project ||..|| Competition : belongs_to
  Project ||..|{ Material : contains

  User {
    string id PK "discordId"
    map teams "map<Team.id, boolean>"
  }

  Team {
    string id PK
    string country
    string state "region, province"
    string city
    string avatar "uri or cloud store reference"
    boolean terms
    map members "map<User.id, TeamRole>"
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
    array materials "array<Material>"
    string design_doc_link "url to remote file or cloud store upload"
    number captured_co2
    boolean terms
    integer state "draft = 0, submitted = 1"
    number measurement_start
    number measurement_end
    number humidity
    number temp
    number energy
    number team_id "Team reference"
    number competition_id "Competition reference"
  }

  Material {
    string id PK
    string name
    string price
    number quantity
    string url 
  }

```

## Queries [DRAFT]

* User - users/{user_id}
* Teams - teams
* User Teams - users/{user_id}/teams
* Team Users - teams/{team_id}/members
* Team Projects - teams/{team_id}/projects
* Project Teams - projects/{project_id}/teams
* All Competitions - competitions/
* Competition Projects - competitions/{comp_id}/projects
* Competition Project - competitionsProjects/{comp_id}/{project_id}
