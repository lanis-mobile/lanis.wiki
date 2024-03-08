Um mit dem Schulortal zu interagieren muss (fast) jede Anfrage autorisiert werden. Dies passiert durch den "sid" (=Session ID) Cookie, der bei der Authentifizierung erhalten wird. 

Das Folgende Schema beschreibt den Authentifizierungs-Workflow des Schulportals (nur Pädergogische Organisation), den der Webbrowser macht.

```mermaid
sequenceDiagram
    participant Browser
    participant Client
    participant Schulportal

    Client->>Schulportal: [POST] request to login URL
    Schulportal-->>Client:[302] Responds with redirect if credentials are valid
    Client->>Schulportal: [GET] follow redirect to optain login URL
    Schulportal-->>Client: [302] Redirects with login URL
    Client-->>Browser:[GET] Open login URL to Authenticate Browser
    Client->>Schulportal: [GET] follow redirect to log into session
    Schulportal->>Client: [200] Set Cookie-Header with SID
```

Um sicherzustellen, dass der Login erfolgreich abläuft, müssen die Cookies bei jeder Anfrage genauso, wie im Browser geparsed werden. Andernfalls ist eine Authentifizierung nicht möglich.

## request to login URL
**Method:** POST

**URL:** "https://login.schulportal.hessen.de/?i=$schoolID"

**Query Parameters:**
- **user**: "schoolID.username"
- **user2**: "username"
- **password**: "password"

**Options:**
- Content Type: "application/x-www-form-urlencoded"
