# Container Diagram

This diagram zooms into the **User Profile System** to show its high-level technical building blocks (containers).

```mermaid
%%{init: {"theme": "default"} }%%
C4Container
    title Container diagram for User Profile System

    Person(user, "User")

    Container(web, "Web App", "React", "Provides UI for profile management.")
    Container(api, "API", "Node.js", "Handles business logic.")
    ContainerDb(db, "Database", "PostgreSQL", "Stores user profiles.")
    System_Ext(notif, "Notification Service")

    Rel(user, web, "Uses", "HTTPS")
    Rel(web, api, "Calls", "JSON/HTTPS")
    Rel(api, db, "Reads/Writes", "SQL")
    Rel(api, notif, "Sends", "API call")
```