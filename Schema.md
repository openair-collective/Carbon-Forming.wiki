## Application Schema [DRAFT]

```mermaid
erDiagram
  User ||..|{ Team : contains
  Team ||..|{ User : contains
  Team ||..|| FileUpload : has
  Project ||..|| Team : belongs_to
  Project ||..|| Competition : belongs_to
  Project ||..|{ Material : contains
  Project ||..|| FileUpload : has

  User {
    string id PK "discordId"
    map teams "map<Team.id, boolean>"
  }

  Team {
    string id PK
    string country
    string state "region, province"
    string city
    string avatar "FileUpload"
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
    string design_doc_link "url to remote file"
    string design_doc "FileUpload"
    number captured_co2
    boolean terms
    integer state "draft = 0, submitted = 1"
    number measurement_start
    number measurement_end
    number humidity
    number temp
    number energy
    number team_id "Team.id"
    number competition_id "Competition.id"
  }

  Material {
    string id PK
    string name
    string price
    number quantity
    string url 
  }

  FileUpload {
    string url
    string filename
  }

```

## Queries [DRAFT]

* User - users/{user_id}
* Teams - teams/
* User Teams - teams where team.id is "in" user.teams.keys array
* Team Users - users where user.id is "in" team.members.keys array
* Team Projects - projects where team_id === team.id
* All Competitions - competitions/
* Competition Projects - projects where competition_id === competition.id
