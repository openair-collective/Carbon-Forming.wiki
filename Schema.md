# Application Schema [DRAFT]


```mermaid
classDiagram
  User -- Team : admin
  Team "1" --> "0..*" User : members
  Team "1" <-- "0..*" Project : projects
  Competition "1" <-- "0..*" Project : projects
  
  class User {
    +String _id
    +String _discordId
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
    +Boolean submitted
  }

```