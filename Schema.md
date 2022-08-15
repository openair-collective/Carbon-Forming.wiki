# Application Schema [DRAFT]


```mermaid
classDiagram
  direction LR
  TeamMember -- User
  TeamMember -- Team
  Team "1" --> "0..*" Project : projects
  Competition "1" --> "0..*" Project : projects
  Team "1" <.. "0..*" User : members
  User "1" <.. "0..*" Team : teams
  
  class User {
    +String _id
    +String _discordId
  } 

  class TeamMember {
    +String _id
    +String team_id
    +String user_id
    +Boolean admin
  }

  class Team {
    +String _id
    +String name
  }
  
  %% How are competitions created?
  class Competition {
    +String _id
    +String name
    +DateTime start
    +DateTime end
  }

  class Project {
    +String _id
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
