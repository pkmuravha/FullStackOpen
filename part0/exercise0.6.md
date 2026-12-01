# Exercise 0.6

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Browser
    participant Server

    User->>Browser: Enter a note and submit the form
    Note over Browser: JavaScript handles the submit event and prevents normal form navigation
    Browser->>Server: POST /exampleapp/new_note_spa (JSON note data)
    activate Server
    Server-->>Browser: JSON response: {"message":"note created"}
    deactivate Server
    Note over Browser: JavaScript creates a note element and adds it to the displayed list
```


