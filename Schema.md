# Application Schema [DRAFT]


```mermaid
classDiagram
  direction LR
  TeamMember -- User
  TeamMember -- Team
  Team "1" --> "0..*" Project : projects
  Competition "1" --> "0..*" Project : projects
  Team "1" ..> "1..*" User : members
  User "1" ..> "1..*" Team : teams
  Competition "1" ..> "1..*" Team : teams
  Team "1" ..> "1..*" Competition : competitions
  
  class User {
    +ObjectId _id
    +String _discordId
  } 

  class TeamMember {
    +ObjectId _id
    +ObjectId team_id
    +ObjectId user_id
    +Boolean admin
  }

  class Team {
    +ObjectId _id
    +String name
  }
  
  %% How are competitions created?
  class Competition {
    +ObjectId _id
    +String name
    +DateTime start
    +DateTime end
  }

  class Project {
    +ObjectId _id
    +ObjectId team_id
    +ObjectId competition_id
    +String name
    +ProjectState state
  }

  class ProjectState {
    <<enumeration>>
    DRAFT,
    SUBMITTED,
    REVIEWED
  }

```
***
---
```mermaid
erDiagram
  Team ||..|{ Project : contains
  Competition ||--|{ Project : contains
  TeamUser }|--|| User : has
  TeamUser }|--|| Team : has

  User {
    string id
    string discordId
  }

  Team {
    string id
  }

  TeamUser {
    string id
    string user_id FK
    string team_id FK
    bool admin
  }

  Competition {
    string id
  }

  Project {
    string id
    string competition_id FK
    string team_id FK
  }
```