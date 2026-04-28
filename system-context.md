# System Context Diagram

This diagram shows the system boundaries, users, and external systems.

```mermaid
%%{init: {"theme": "default"} }%%
C4Context
    title System Context diagram for User Profile System

    Person(user, "User", "A person who uses the system.")
    System(profileSystem, "User Profile System", "Manages user profiles.")
    System_Ext(notif, "Notification Service", "Third-party email/SMS service.")

    Rel(user, profileSystem, "Uses")
    Rel(profileSystem, notif, "Sends notifications via")
```