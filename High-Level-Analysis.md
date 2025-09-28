## High-Level Context Diagram
The diagram below visualizes how each persona interacts with the NYU Marketplace system. Each interaction corresponds to one or more Epics defined above.


## User Personas

### Buyer  
This persona consists of NYU students who are interested in **purchasing items or services** posted by fellow students. Buyers can use NYU Marketplace to:

- Browse and search listings by category (e.g., textbooks, furniture, event tickets, meal swipes)  
- Filter and sort listings by price, date, or relevance  
- View detailed listing pages with descriptions and photos  
- Chat with sellers to ask questions or negotiate terms  
- Report suspicious or inappropriate listings  
- Leave reviews after successful transactions  

### Seller  
This persona consists of NYU students who want to **sell or give away items or services** they no longer need. Sellers can use NYU Marketplace to:

- Post listings with title, category, description, price, and images  
- Edit or delete their listings after posting  
- Manage their current and past listings  
- Receive and respond to buyer messages  
- Complete peer-to-peer transactions directly with buyers  

### Admin  
This persona includes platform moderators or NYU staff responsible for **keeping the system secure and functional**. Admins can use NYU Marketplace to:

- Authenticate users via NYU NetID login  
- Monitor and moderate reported listings or users  
- Respond to feedback and resolve system issues  
- Suspend or remove suspicious listings or accounts  
- Maintain community safety by enforcing platform terms and policies

## Epics & User Stories

### Epic Overview Table

| Epic                        | Buyer | Seller | Admin |
|-----------------------------|:-----:|:------:|:-----:|
| 1. Authentication & Access  | ✅    | ✅     | ✅    |
| 2. Listings Management      |       | ✅     | ✅    |
| 3. Search & Discovery       | ✅    |        |       |
| 4. Messaging & Negotiation  | ✅    | ✅     | ✅    |
| 5. Transactions & Payments  | ✅    | ✅     |       |
| 6. Reputation & Moderation  | ✅    | ✅     | ✅    |
| 7. Notifications            | ✅    | ✅     |       |
| 8. Admin & Analytics        |       |        | ✅    |

---

### 1. Authentication & Access

- **Narrative**: As an NYU student, I want to log in using my NetID so that I can trust the platform is secure and student-only.
- **Personas**: Swipe Seller Sarah, Freshman Fiona, Admin Alex
- **Acceptance Criteria**:
  - Only NetID-authenticated users can log in
  - Supported roles: Student, Admin, Moderator
  - Session managed with JWT or equivalent
  - Secure logout clears session
- **Dependencies**: NYU NetID SSO
- **Risks**: SSO downtime blocks login

---

### 2. Listings Management

- **Narrative**: As a seller, I need the ability to create, edit, and manage listings so that buyers can discover them.
- **Personas**: Furniture Mover Mike, Textbook Hunter Ben, Event Hustler Emma
- **Acceptance Criteria**:
  - Form: title, category, price, description, location, expiration
  - Upload multiple images
  - Edit/delete listings
  - Mark as “sold”
- **Dependencies**: Media storage, filter integration
- **Risks**: Incomplete listings reduce trust, storage costs increase

---

### 3. Search & Discovery

- **Narrative**: As a buyer, I want search and filtering to quickly find relevant items.
- **Personas**: Textbook Hunter Ben, Freshman Fiona, Swipe Buyer Sam
- **Acceptance Criteria**:
  - Search by keyword
  - Filter by category, dorm, price, availability
  - Sort by relevance, price, date
- **Dependencies**: Listings must have searchable fields
- **Risks**: Poor UX causes churn

---

### 4. Messaging & Negotiation

- **Narrative**: As a user, I want to negotiate in-app without exposing personal info.
- **Personas**: Sarah, Mike, Ben, Admin Alex
- **Acceptance Criteria**:
  - Message from listings
  - Secure message history with timestamps
  - “Make Offer” and counteroffers
  - Block/report users
- **Dependencies**: Listings system
- **Risks**: Spam or scaling issues

---

### 5. Transactions & Payments

- **Narrative**: As a buyer, I want to safely complete and track transactions.
- **Personas**: Swipe Buyer Sam, Furniture Mover Mike, Freshman Fiona
- **Acceptance Criteria**:
  - Choose payment method (cash, Venmo, PayPal)
  - Track transaction status: pending → completed
  - History visible to both parties
- **Dependencies**: Messaging, Offers
- **Risks**: Fraud via off-platform payments

---

### 6. Reputation & Moderation

- **Narrative**: As a user, I want to rate and report others to ensure trust and safety.
- **Personas**: Fiona, Ben, Admin Alex
- **Acceptance Criteria**:
  - Ratings only after confirmed transactions
  - One review per transaction
  - Report content/users
  - Admin dashboard for moderation
- **Dependencies**: Messaging, Transactions
- **Risks**: Fake reviews, spam reporting

---

### 7. Notifications

- **Narrative**: As a user, I want alerts for important actions and expiring items.
- **Personas**: Sarah, Mike
- **Acceptance Criteria**:
  - In-app notifications for messages and offers
  - Alerts for expiring listings
  - Mute/unmute notification types
- **Dependencies**: Listings, Messaging
- **Risks**: Notification fatigue

---

### 8. Admin & Analytics

- **Narrative**: As an admin, I want moderation and analytics tools to manage the platform.
- **Personas**: Admin Alex
- **Acceptance Criteria**:
  - Dashboard: active listings, users, reports
  - Take action (ban, delete, warn)
  - Export logs, filter reports
- **Dependencies**: Listings, Reports, Messaging
- **Risks**: Feature creep delays MVP