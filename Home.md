# Domain Design

As the first step, We document the Mail-chat system workflow.

## Understanding the production

This production has some domains.
* Membership registration
* User space creation
* Default chat room creation

## Glossary

Domains have different business activities.
* Workflows
* Business processes
* Use cases
* Scenarios

Workflows is a detailed description for business processes.
It represents the flow of each business step that an employee takes to achieve a goal or subgoal.

Scenarios is similar to a "story" in agile development.
This represents the flow to the goal or condition that the customer wants to achieve.

Use cases are included in the scenario flow to achieve the scenario subgoals. 

## Member registration Domain
```
Bounded context: "Membership registration"
Workflow:
  triggered by: "Register an email and verify it from the membership registration page."
  Primary input:
    - registration form
  Other input:
    - User list(Make sure this user is not yet registered)
    - Confirmation page(Access from the email confirmation page within the deadline)
  Output events:
    - Create an user space
  Side effect:
    - Register this member's information in the user list
    - Send an email notifying you that registration is complete
```

## User space creation Domain
```
Bounded context: "User space creation"
Workflow:
  triggered by: "User have completed membership registration and logged in."
  Primary input:
    - User login
  Other input:
    - User list(Make sure this user already has registered)
    - User space list(Check whether this user does not yet have a space)
  Output events:
    - Create default chat rooms
  Side effects:
    - Nothing
```

## Default chat room creation Domain
```
Bounded context: "Default chat room creation"
Workflow:
  triggered by: "User spaced have been created."
  Primary input:
    - User space
  Other input:
    - User space list(Make sure that this user already has a space)
    - Default chat room list(List of chat rooms to create by default)
  Output events:
    - Nothing
  Side effects:
    - Nothing
```

## Chat room creation Domain
```
Bounded context: "Chat room creation"
Workflow:
  triggered by: ""
  Primary input:
    - Chat room form
  Other input:
    - User list(Make sure this user already has registered)
    - Chat room list(Check whether this room is not yet owned by this user)
  Output events:
    - Nothing
  Side effects:
    - Nothing
```