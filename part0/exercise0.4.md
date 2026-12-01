# Exercise 0.4

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Browser
    participant Server

    User->>Browser: Fill in the note and submit the form
    Browser->>Server: POST /exampleapp/new_note
    activate Server
    Server-->>Browser: 302 redirect to /exampleapp/notes
    deactivate Server

    Browser->>Server: GET /exampleapp/notes
    activate Server
    Server-->>Browser: Return the HTML page
    deactivate Server

    par Load page styling
        Browser->>Server: GET /exampleapp/main.css
        Server-->>Browser: Return CSS
    and Load page behaviour
        Browser->>Server: GET /exampleapp/main.js
        Server-->>Browser: Return JavaScript
    end

    Note over Browser: JavaScript runs and requests the notes data
    Browser->>Server: GET /exampleapp/data.json
    activate Server
    Server-->>Browser: Return the notes as JSON
    deactivate Server
    Note over Browser: The browser builds the notes list and displays it
```
