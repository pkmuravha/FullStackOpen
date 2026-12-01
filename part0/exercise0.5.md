# Exercise 0.5 

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Browser
    participant Server

    User->>Browser: Open the SPA address
    Browser->>Server: GET /exampleapp/spa
    activate Server
    Server-->>Browser: Return the SPA HTML document
    deactivate Server

    par Get styles
        Browser->>Server: GET /exampleapp/main.css
        Server-->>Browser: Return CSS
    and Get application code
        Browser->>Server: GET /exampleapp/spa.js
        Server-->>Browser: Return JavaScript
    end

    Note over Browser: The SPA JavaScript starts running
    Browser->>Server: GET /exampleapp/data.json
    activate Server
    Server-->>Browser: Return the notes as JSON
    deactivate Server
    Note over Browser: JavaScript creates the note elements and displays them
```

