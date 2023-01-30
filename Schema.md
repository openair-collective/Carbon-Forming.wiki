## Application Schema [DRAFT]

```mermaid
erDiagram
  User ||..|{ Team : contains
  Team ||..|{ User : contains
  Team ||..|| FileUpload : has
  Project ||..|| Team : belongs_to
  Project ||..|| Competition : belongs_to
  Ranking ||..|| Competition : belongs_to
  Project ||..|{ Material : contains
  Project ||..|| FileUpload : has
  Competition ||..|| FileUpload : has

  User {
    string id PK "discordId"
    map teams "map<Team.id, TeamRole>"
  }

  Team {
    string id PK
    string city
    string region "state/region/province"
    string country
    string description
    object avatar "FileUpload"
    boolean terms
    array discord_members "string[]"
    map members "map<User.id, TeamRole>"
    map projects "map<Project.id, Project>"
  }

  Competition {
    string id PK
    string name
    string description
    string rules
    string success_criteria
    string judging_criteria
    string assessment_metric
    datetime start_date
    datetime end_date
    array prizes "string[]"
    map projects "map<Project.id, Project>"
    map results "map<Project.id', Ranking>"
    boolean results_disabled
    object image "FileUpload"
  }

  Project {
    string id PK
    string name
    array materials "Material[]"
    string design_doc_link "url to remote file"
    boolean terms
    object image "FileUpload"
    object team "Team"
    object competition "Competition"
  }

  Material {
    string id PK
    string name
    string price
    number quantity
    string url 
  }

  Ranking {
    number position
    any value 
  }

  FileUpload {
    string url
    string filename
  }

```

## Queries [DRAFT]

* User - users/{user_id}
* Teams - teams/
* User Teams - teams where [members.{user.id}] === true
* Team Users - users where [teams.{team.id}] != null
* Team Projects - projects where team_id === team.id
* All Competitions - competitions/
* Competition Projects - projects where competition_id === competition.id
