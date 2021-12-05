# User Registration

```
Workflow:
  triggered by: "Register an email and verify it from the user registration page."
  Primary input:
    - Registration form
  Other input:
    - User list(Make sure this user is not yet registered)
    - Confirmation page(Access from the email confirmation page within the deadline)
  Output events:
    - User registered
  Side effect:
    - Register this member's information in the user list
    - Send an email notifying you that registration is complete

  // Step 1
  do Validate email
  // Step 2
  do validate display name
    if 0 < length name < 128 then ok
    else ng
  // Step 3
  do Pre-register user
  // Step 4
  do Register user
  // Step 5
  return "User registered"(if no errors)
```

Registration form:
```
Display name
Email address
```

Output:
We should use the result type?
```
Result type?
```