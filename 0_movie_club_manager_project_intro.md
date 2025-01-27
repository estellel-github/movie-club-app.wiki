# Movie Club Manager

**REF NEWS APP:**

[https://github.com/StartSteps-Digital-Education-GmbH/Course-Navigator/tree/56ab70f120431650478cde85e25ebef994e54846/Curriculum/05. Full-Stack TypeScript Development/NEWS_APP](https://github.com/StartSteps-Digital-Education-GmbH/Course-Navigator/tree/56ab70f120431650478cde85e25ebef994e54846/Curriculum/05.%20Full-Stack%20TypeScript%20Development/NEWS_APP)

# Tech Stack

- [x]  **Version Control/ Repo:**
    - [x]  Git
    - [x]  GitHub
- [x]  **Backend:**
    - [x]  NodeJS
    - [x]  Express
    - [x]  TypeScript
    - [x]  Zod
    - [x]  Vitest
    - [x]  JWT / Argon2
- [x]  **Database:**
    - [x]  PostgreSQL
    - [ ]  Supabase
    - [x]  TypeORM
- [x]  **Containerization:**
    - [x]  Docker Compose
- [ ]  **Frontend:**
    - [ ]  React (Vite)
    - [ ]  TypeScript
    - [ ]  (Astro for public pages)
- [ ]  **UI:**
    - [ ]  Tailwind
    - [ ]  Daisy UI
- [ ]  **Deployment:**
    - [ ]  DigitalOcean
    - [ ]  (Coolify?)

# MVP

## Core Functionalities

### Limited Pre-registration Content

- Public landing page (”About” page) - Astro
- Public contact page - Astro
- Public Event page (Pre-registration) (Title, Description, Date only) - Astro
    - Functions as a list of movies watched previously
- Consider lazy loading or pagination for the public event list to handle long lists efficiently.
- Add a contact form with basic spam protection (e.g., CAPTCHA, rate limiting).

### User authentication

- Users sign up with an email and password. Should also write an intro message describing themselves as an introduction for the group (e.g. what is their favorite movie?).
    - Passwords are securely hashed and stored in the database.
    - Use a secure hashing algorithm - Argon2.
    - BACKEND: Use JWT for session persistence, FRONTEND<>BACKEND: storage in HTTP-only cookies.
    - Enforce strong passwords (e.g., at least 8 characters, a mix of letters, numbers, and symbols).
    - FRONTEND: Implement CAPTCHA to prevent brute force attacks.
- 
- **Auth Flow Details**
    
    **Sign-Up Flow**
    
    1. **Frontend**: Provide a simple registration form for name, nickname, email, password, intro_msg.
    2. **Backend**:
        - Validate email format and password strength.
        - Hash the password using argon2 before storing it in the database.
        - Store the hashed password and email in the database
    3. **Security Tips**:
        - Enforce strong passwords (e.g., at least 8 characters, a mix of letters, numbers, and symbols).
        - Frontend: Implement CAPTCHA to prevent brute force attacks.
    
    **Login Flow**
    
    1. **Frontend**: Provide a login form for email and password.
    2. **Backend**:
        - Verify the user's email exists in the database.
        - Compare the submitted password with the hashed password using argon2.
        - If valid, issue a JWT for session persistence.
    3. **Frontend: Session Options**:
        - **Frontend (e.g. JS Cookie) ⇒ HTTP-only cookies**:
            - Store the token in a secure, HTTP-only cookie.
            - Provides built-in protection against XSS attacks.
    
    **Logout Flow**
    
    1. **Frontend**: Provide a "Logout" button that clears the token (from cookies or storage).
    2. **Backend** (Optional): Implement a blacklist for invalidated tokens if required for immediate logout.
    
    **Password Reset Flow (Optional for MVP)**
    
    1. Allow users to request a password reset.
    2. Generate a time-limited one-time token (JWT) for resetting the password.
    3. Provide a password reset form linked to the token.
- **Security Enhancements**
    1. **Rate Limiting**:
        - Prevent brute force attacks using libraries like **express-rate-limit.**

### Registered User Actions

- Display registered Event list (Full view, for registered users)
- Display activity feed, including posts when:
    - New user joined, link to their profile
    - Event created, link to the event
    - Event updated, with list of changes and link to the event
    - User adds or edits RSVP, with link to the event
    - Comment is added on event thread, and link to the event
- RSVP to an event
- Comment on an event thread
- Display user profile (own or others)
- Edit own profile info
- Request password reset (in MVP: admin applies the reset manually)
- Delete own profile (in MVP: info is removed, later: anonymize associated data)

### Movie Entry

- All users can:
    - Display the list of movies in the database
- Hosts or admin can:
    - Perform CRUD operations on movie entries in the database

### Event Management

- All users can:
    - RSVP to an event’s attendance list (add attendance, remove attendance)
    - OR add themselves to event waitlist if attendance list is full
    - Users are auto-promoted to the attendee list when someone cancels. (Consider notifying users when they are promoted from the waitlist.)
    - Either way, the list is defined based on priority field (and updated if users remove their wish to attend)
- Hosts or admin can:
    - Assign / unassign a responsible host (all hosts if left empty)
    - Create/manage events
        - Set movie, date/time, host, location, additional event details
        - Set max number of attendees possible

### **Admin Account Management**

- Admin can perform account management for other users:
    - Grant roles to users (typically normal user or event host. Can assign other admin role manually for backup)
    - Suspend account (account suspension prevents user from interacting, their data is not deleted. They need to contact admin to request reactivation or deletion)
    - Delete account (in MVP: info is removed, later: anonymize associated data)
    - Reset password for others (manual admin actions). Later: implement proper email-based features (like reset passwords) if/when mailer is operational).

## Permissions by role

|  | Unregistered User | Suspended User | Registered User | Event Host | Admin |
| --- | --- | --- | --- | --- | --- |
| Display public pages (landing “about” page, event list, contact page) | **Yes** | **Yes** | **Yes** | **Yes** | **Yes** |
| Display members’ activity feed  | No | No | **Yes** | **Yes** | **Yes** |
| Display members’ event list | No | No | **Yes** | **Yes** | **Yes** |
| RSVP to an event (or be added to waiting list), update own RSVP | No | No | **Yes** | **Yes** | **Yes** |
| Add a comment to an event | No | No | **Yes** | **Yes** | **Yes** |
| Display other users' profiles | No | No | **Yes** | **Yes** | **Yes** |
| Display own user profile | No | No | **Yes** | **Yes** | **Yes** |
| Edit own profile info | No | No | **Yes** | **Yes** | **Yes** |
| Request reset for own password | No | No | **Yes** | **Yes** | **Yes** |
| V2 Nominate a movie for future voting rounds | No | No | **Yes** | **Yes** | **Yes** |
| V2 Vote for movie in current voting round | No | No | **Yes** | **Yes** | **Yes** |
| Create events, update events | No | No | No | **Yes** | **Yes** |
| Add movie to the collection, update movie details, delete movie | No | No | No | **Yes** | **Yes** |
| Suspend an account | No | No | No | No | **Yes** |
| Update user roles | No | No | No | No | **Yes** |
| Reset password for others | No | No | No | No | **Yes** |

# v2

## Movie Info API

- Connect to an API to retrieve movie details (title, description, cover image)…  = e.g. IMDB API

## Nomination/Voting Feature

- Users
    - Nominate a movie for future voting rounds (limited to one submission per user per round. If movie doesn’t exist in DB yet, user can add a movie to DB. Submission is approved automatically on a trust basis)
    - Vote for movie in current voting round (single choice, possible to edit before voting round gets closed, results secret until voting round closes. In case of tie, random selection of winning movie by the system)
    - Comment in a voting round thread
- Hosts/admins:
    - Assign / unassign a responsible host (all hosts if left empty)
    - Manage voting round (open, close, check/edit movie details, delete movie (e.g. duplicate))
- Automatic approval based on trust but:
    - Allow admins to review nominations (e.g., for inappropriate submissions).
    - Notify users if their movie nomination is rejected (optional).

# v3

## (v2 or v3) Password Reset / Social Auth

- Add email-based features (like reset passwords) once mailer is operational.
- **Email Verification** (Optional):
    - Require users to verify their email before accessing the app (e.g., by sending a verification link). You can defer this until you set up a mailer.
- Implement social auth (Google / GitHub)
1. **Two-Factor Authentication (Optional)**:
    - Add 2FA with a time-based one-time password (TOTP) library like **speakeasy** if you need extra security later.

## (v2 or v3) In-App Notifications

- Implement in-app notifications: WebSockets
- Use **Redis Pub/Sub** or a similar system to broadcast events to WebSocket connections.
- Ensure notifications are grouped (e.g., one per event update instead of multiple).

- More details:
    
    "Introduce WebSocket readiness" means designing your application in a way that it can easily integrate WebSockets later if you decide to switch from polling (or long-polling) to real-time communication for notifications, updates, or other features.
    
    ### Why Consider WebSocket Readiness?
    
    - **Polling Limitations**: Polling sends repeated requests to the server at set intervals, which can be inefficient and cause unnecessary load on both client and server.
    - **WebSockets for Real-Time Updates**: WebSockets establish a persistent connection between the client and server, enabling instant, two-way communication. They're ideal for notifications, chat, or real-time data updates.
    
    ### What It Means Practically
    
    1. **Design Backend for Flexible Communication**:
        - **Polling First**:
            - Implement long-polling or regular polling for notifications as your MVP.
        - **WebSocket-Ready**:
            - Use an abstraction layer (like a service or utility function) for notification handling so you can easily switch to WebSockets later.
            - Plan the backend architecture to support WebSocket endpoints (e.g., with Socket.IO or WebSocket libraries).
    2. **Prepare Frontend for WebSocket Usage**:
        - Ensure the frontend can handle event-driven notifications in the future:
            - Use a centralized state management library (e.g., React Context, Redux) to handle notification updates.
            - Mock WebSocket behavior during development using polling to emulate receiving real-time updates.
    3. **Decouple Notification Logic**:
        - Design the notification system to work independently of how the updates are delivered. For example:
            - Use a single endpoint for fetching notifications (`/api/notifications`), whether via polling or WebSockets.

## (v2 or v3) Email notifications

- Let user opt in (when filling their profile initially? at any rate in profile settings)
- Clearly define trigger events
- Define frequency/ies (hourly or daily digest?)
- Research: React Email / Resend, SendGrid, PostMark

# Other Nice-to-have Features to think of…

- Feat: real-time chat capabilities
- Feat: add teasers (YouTube links) to movies
- Feat: separate account vs user in db ⇒ social login
- Feat: Img for profile
- Feat: UUID > NanoID
- Feat: Deleting profile would not lead to removing user info, only anonymizing it
- Feat: Decide if email is also considered as sensitive info —> exclude from response objects?

# Additional Features (dev)

- Set up testing plan (Jest)
    - Unit tests for core logic (e.g., user authentication).
    - Integration tests for critical flows (e.g., event creation + RSVP).
    - Integration tests for API routes.
    - E2E tests with tools like Cypress for user journeys.
- Set up GitHub Actions for CI/CD
    - Code quality checks (e.g., ESLint, Prettier).
    - Automated builds and tests for Docker containers.
    - + Security scans with Dependabot or Snyk.
    - + Container vulnerability scanning.
- Set up analytics for admins / stats for all users (?)
    - Explore visualization tools
- Security Check & Fix
- Accessibility Audit (e.g. Lighthouse)
- Set up logging and monitoring
    - Log application events with Winston or Pino.
    - Monitor errors and performance using Sentry (frontend) and APM tools (backend).
- Set up audit trail
    - Create DB table to store audit logs (user actions, admin actions).
    - Define retention policy (e.g., archive logs after a year).
    - Ensure sensitive data is excluded from logs (e.g., avoid logging passwords, JWTs).
- Set up maintenance plan to regularly update dependencies and security patches
- Write documentation for admins
    - Admin/Host manual: Role management, event creation.
    - Developer setup guide: Local development, Docker setup.
    - Add API documentation (e.g. Postman collections).
    - Gather in GitHub Repo, GitHub Books (?)

[1. Project Requirements](1%20Project%20Requirements%20159531f969c980fd8f16c07c37a7b5e4.md)

[2. MVP Main API Ref Draft](2%20MVP%20Main%20API%20Ref%20Draft%20159531f969c980feafc7d8063e6aba56.md)

[3. Initial DB Schema Draft](3%20Initial%20DB%20Schema%20Draft%20159531f969c98023af7bfa63d9431a43.md)

[4. Project Setup](4%20Project%20Setup%2015b531f969c980e98675c1b49f042218.md)

[Backend](Backend%2017e531f969c980c48bedd48bb7189422.md)