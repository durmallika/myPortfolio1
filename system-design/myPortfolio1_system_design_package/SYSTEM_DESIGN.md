# System Design Document — myPortfolio1

## 1. Project Overview

**Project:** myPortfolio1  
**System type:** Personal portfolio website  
**Current architecture:** Static, client-side web application  
**Primary purpose:** Present a developer's profile, skills, projects, and recommendations to visitors.

The documented implementation is a browser-based frontend. 
The website's structure and content are supplied by HTML, its appearance by CSS, and interactive behavior by JavaScript.

## 2. Goals and Scope

### Goals
- Present personal and professional information.
- Showcase technical skills and selected projects.
- Display recommendations.
- Allow a visitor to submit a recommendation through the page interface.
- Provide a responsive, accessible browsing experience.

### Out of scope in the current implementation
- Server-side application logic.
- REST API endpoints.
- Database persistence.
- User accounts and authentication.
- Administrative moderation.

## 3. Current-State Architecture

The application follows a simple separation of frontend responsibilities:

1. **Content/presentation structure — HTML**
   - Defines page sections, navigation, project information, skills, and recommendation content.
2. **Styling — CSS**
   - Controls layout, typography, colors, spacing, and responsive presentation.
3. **Client-side behavior — JavaScript**
   - Handles recommendation form interaction, DOM updates, and confirmation popup behavior.
4. **Browser runtime**
   - Loads the static assets and executes JavaScript.
   - Displays dynamically inserted recommendation elements in the current page session.

There is no backend or database in the current-state design.

## 4. Logical Architecture

```mermaid
flowchart TD
    U[Visitor] --> B[Web Browser]
    B --> H[HTML: page structure and content]
    B --> C[CSS: layout and visual styling]
    B --> J[JavaScript: client-side interactions]
    J --> DOM[Browser DOM]
    DOM --> R[Rendered portfolio sections]
    J --> P[Recommendation confirmation popup]
```

## 5. Main Components

### 5.1 Navigation
Provides in-page navigation to the portfolio sections using links/anchors.

### 5.2 About Me
Presents the developer's introduction and background.

### 5.3 Skills
Displays technical skills in a structured visual layout.

### 5.4 Projects
Showcases selected development projects with supporting descriptions or imagery.

### 5.5 Recommendations
Displays recommendation content included in the page.

### 5.6 Recommendation Submission
The client-side recommendation flow is handled by JavaScript. Based on the described implementation, it:
- Reads the visitor's entered recommendation.
- Checks whether the input is empty.
- Creates a DOM element for a non-empty recommendation.
- Adds the element to the currently rendered page.
- Clears the input field.
- Shows a confirmation popup.

**Persistence limitation:** A recommendation inserted only into the DOM is not saved to a server or database.
It will generally disappear when the page is reloaded.

## 6. Recommendation Submission Workflow

```mermaid
flowchart TD
    A([Visitor opens portfolio]) --> B[Opens Recommendations section]
    B --> C[Enters recommendation]
    C --> D[Submits form]
    D --> E[JavaScript handler runs]
    E --> F{Input empty?}
    F -->|Yes| G[Do not add recommendation]
    F -->|No| H[Create recommendation DOM element]
    H --> I[Append element to page]
    I --> J[Clear input]
    J --> K[Show confirmation popup]
    K --> L[Visitor dismisses popup]
```

## 7. Data Architecture

| Data | Current source/storage | Persistence |
|---|---|---|
| Profile information | HTML content | Static source file |
| Skills | HTML content | Static source file |
| Project details | HTML content | Static source file |
| Existing recommendations | HTML content | Static source file |
| Newly submitted recommendation | Browser DOM | Current page only |
| Images and icons | Static asset files | Repository/deployed static files |

No database is part of the current implementation.

## 8. Technology Stack

| Area | Technology | Responsibility |
|---|---|---|
| Markup | HTML5 | Page structure and content |
| Styling | CSS3 | Layout and visual design |
| Client logic | JavaScript | User interaction and DOM updates |
| Static assets | Image/SVG files | Portfolio visuals |
| Version control | Git | Source history and collaboration |
| Code hosting | GitHub | Repository hosting |
| Static hosting | GitHub Pages (possible option) | Publish the static website |

The hosting row is a deployment option, not a claim that deployment is already configured.

## 9. Repository/Folder Organization

A typical project organization for the described source is:

```text
myPortfolio1/
├── index.html
├── style.css
├── script.js
├── html_finalprojimages/
└── README.md
```

The exact asset filenames and any additional folders should be confirmed against the repository before treating this as a complete inventory.

## 10. Deployment View

A suitable static deployment flow is:

```mermaid
flowchart TD
    DEV[Developer] --> GIT[Git repository]
    GIT --> HOST[Static hosting, e.g. GitHub Pages]
    HOST --> BROWSER[Visitor browser]
```

The browser downloads the static HTML, CSS, JavaScript, and image assets. 
JavaScript interactions execute in the visitor's browser.

## 11. Non-Functional Considerations

### Performance
- Keep images appropriately sized and compressed.
- Avoid unnecessary JavaScript and large dependencies.
- Minimize blocking resources.

### Accessibility
- Use semantic HTML elements.
- Provide labels for form fields.
- Ensure keyboard navigation and visible focus states.
- Provide meaningful alternative text for informative images.
- Maintain sufficient color contrast.

### Security
- Treat visitor-submitted text as untrusted input.
- Prefer safe DOM APIs such as `textContent` when inserting user-provided text.
- Do not place secrets or credentials in frontend JavaScript.
- If a backend is added, validate input on the server as well.

### Reliability
- A static site has few runtime dependencies.
- Client-only recommendation submissions are temporary and are not durable records.

## 12. Limitations of the Current Design

- No server-side processing.
- No database-backed recommendation storage.
- No authentication or authorization.
- No server-side validation or moderation.
- New DOM-only recommendations are not shared with other visitors and are lost on reload.

## 13. Proposed Future Full-Stack Architecture

If persistent recommendations are required, a possible future design is:

```mermaid
flowchart TD
    U[Visitor] --> FE[Portfolio frontend]
    FE --> API[HTTPS REST API]
    API --> CTRL[Spring Boot Controller]
    CTRL --> SVC[Recommendation Service]
    SVC --> REPO[Spring Data JPA Repository]
    REPO --> DB[(MySQL Database)]
```

### Proposed responsibilities
- **Frontend:** Collect and display recommendations.
- **REST API:** Expose endpoints such as `POST /api/recommendations` and `GET /api/recommendations`.
- **Controller:** Handle HTTP requests and responses.
- **Service:** Apply business rules and validation.
- **Repository:** Read and write recommendation records.
- **MySQL:** Persist recommendations across sessions and visitors.

This is a future enhancement, not part of the current implementation.

## 14. Suggested Future API Contract

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/recommendations` | Retrieve approved recommendations |
| POST | `/api/recommendations` | Submit a new recommendation |

Example request body:

```json
{
  "message": "A thoughtful example recommendation."
}
```

The backend should validate length and content, store submissions safely, and consider moderation before public display.

## 15. Interview Summary

The project is a static, client-side personal portfolio built with HTML, CSS, and JavaScript. 
HTML defines the page content, CSS handles presentation, and JavaScript implements interactive behavior such as adding a recommendation to the DOM and displaying a confirmation popup. 
The current version has no backend or database, so newly submitted recommendations are temporary. 
A logical next step would be to add a Spring Boot REST API and MySQL persistence if durable, shared recommendations are needed.
