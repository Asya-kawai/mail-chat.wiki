# Domain Design

As the first step, We document the Mail-chat system workflow.

## Understanding the production

This production has some domains.
* User registration
* User space creation
* Default chat room creation
* Custom chat room creation

Convene stakeholders to organize the outline of various workflows, information necessary for workflow configuration, and connections between workflows.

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

## Document commands
The commands represent what these domains do for me.
The commands also help show why these domains occur (domain input) and what they create (domain output).

### Examples
* When the command was "Occur X", then the domain event is "X happened"
  * The domain event of "X happened" is the output of this domain, and also the input for another domain
* When the command was "Register membership", then the domain event is "Membership registered"
* When the command was "Create user list", then the domain event is "User list created"

# Documenting Domains

The first step in domain design is to use a text-based language (that is, natural or mini-language) to understand your workflow and avoid being content with technical implementations.

## User registration Domain
```
Bounded context: "User registration"
Workflow:
  triggered by: "Register an email and verify it from the user registration page."
  Primary input:
    - registration form
  Other input:
    - User list(Make sure this user is not yet registered)
    - Confirmation page(Access from the email confirmation page within the deadline)
  Output events:
    - User registered
  Side effect:
    - Register this member's information in the user list
    - Send an email notifying you that registration is complete
```

## User space creation Domain
```
Bounded context: "User space creation"
Workflow:
  triggered by: "User have completed user registration and logged in."
  Primary input:
    - User registered
  Other input:
    - User list(Make sure this user already has registered)
    - User space list(Check whether this user does not yet have a space)
  Output events:
    - User space created
  Side effects:
    - Register this user space in the user space list
    - Send a notification that the user space has been created
```

## Default chat room creation Domain
```
Bounded context: "Default chat room creation"
Workflow:
  triggered by: "User spaced have been created."
  Primary input:
    - User space created
  Other input:
    - User space list(Make sure that this user already has a space)
    - Default chat room list(List of chat rooms to create by default)
  Output events:
    - Default chat rooms created
  Side effects:
    - Register default chat rooms in the default chat room list
    - Send a notification that default chat rooms have been created
```

## Custom chat room creation Domain
```
Bounded context: "Custom chat room creation"
Workflow:
  triggered by: ""
  Primary input:
    - Custom chat room form
  Other input:
    - User list(Make sure this user already has registered)
    - Chat room list(Check whether this room is not yet owned by this user)
  Output events:
    - Custom chat room created
  Side effects:
    - Register the custom chat room in the custom chat room list
    - Send a notification that custom chat room has been created
```

# Documenting Data

And define the data structures associated with the workflow.

## User registration Domain Data
```
User:
  - Email address
  - ??? // don't know yet
```
## User space creation Data
```
User:
  - Email address
  - ??? // don't know yet

User space:
  - User space list
```
## Default chat room creation Data
```
User space:
  - User space list
    - ??? // don't know yet
Default rooms:
  - Default room list
    - ??? // don't know yet
```
## Custom chat room Data
```
User space:
  - User space list
    - ??? // don't know yet
Custom rooms:
  - Custom room list
    - ??? // don't know yet
```
# Deep Diving Domain Data

Next step, we try to understand the user registration form.

What kind of items does the user registration form have other than email?

If the domain expert says "Email only", then User Registration Domain Data can be defined.
```
User:
  - Email address
```

And also, User Space Data's one is defined.
```
User:
  - Email address
```
We should understand for user space list.

Through interviews with domain experts, find out user space list items.
```
User space list:
  - User email address
  - Display name
```

In this way, other data structures will also fill in the items.
```
Default room list:
  - Room name

Custom room list:
  - User email address
  - User space name
  - Custom room name
```


# Defining the steps in the Workflow

Third step, the workflow can be broken down into smaller steps.
smaller step is similar to a "function".

In this case(it is mail-chat), validation, checking user exist and so on.

```
```
