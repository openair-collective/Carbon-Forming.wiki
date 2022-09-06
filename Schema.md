## Application Schema [DRAFT]

```mermaid
erDiagram
  User ||..|{ Team : as_team
  Team ||..|{ User : as_member
  Team ||..|{ Project : as_project
  Project ||..|| Team : as_team
  Competition ||..|{ Project : as_project
  Project ||..|{ Material : as_materials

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
    map members "map<User.id, string>"
    map projects "map<Project.id, string>"
  }

  Project {
    string id PK
    string name
    array bill_of_materials "array<Material>"
    string design_doc_link "url to remote file or cloud store upload"
    number captured_co2
    boolean opensource_terms
    integer state "draft = 0, submitted = 1"
    number measurement_start
    number measurement_end
    number humidity
    number temp
    number energy
    Team team_id
  }

  Competition {
    string id PK
    string name
    string description
    datetime start
    datetime end
    map projects "map<Project.id, string>"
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
