## High-Level Context Diagram
The diagram below visualizes how each persona interacts with the NYU Marketplace system. Each interaction corresponds to one or more Epics defined above.
![Context Diagram](https://github.com/gcivil-nyu-org/team3-mon-fall25/blob/develop/images/context_diagram.png)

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
| 1. Authenticate Users.      | ✅    | ✅     | ✅    |
| 2. Manage Listings.         |       | ✅     |       |
| 3. Search & Discover Listings| ✅    |        |       |
| 4. Chat & Negotiate         | ✅    | ✅     |       |
| 5. Record & Process Transactions | ✅    | ✅     | ✅    |
| 6. Review                  | ✅    | ✅     |       |
| 7. Notify Users            |       |        | ✅    |
| 8. Administer & Analyze Platform        |       |        | ✅    |

---

### 1. Authenticate Users [issue #3]
Ensures that only NYU students and approved admins can securely access the platform.

1. As a **buyer**, I want to log in using my NYU NetID so that I can access the marketplace securely.  
2. As a **seller**, I want to log out securely so that my account cannot be misused.  
3. As an **admin**, I want to log in with elevated privileges so that I can access moderation features.  
4. As an **admin**, I want user sessions to expire after inactivity so that the platform remains secure.  
5. As an **admin**, I want the platform to show an error when SSO is down so that users aren’t confused.

---

### 2. Manage Listings [issue #2]
Supports sellers in managing posts.

6. As a **seller**, I want to create a new listing by filling out a form with a title, category, price, description, and my dorm/location, so that buyers have the essential information to consider the item.
7. As a **seller**, I want to upload multiple photos to the listing so that a clear visual of the item's condition and features is delivered to the buyer.  
8. As a **seller**, I want to edit their existing listings so that they can update the price, change the description, or add new photos.  
9. As a **seller**, I want to mark a listing as "Sold" once they have completed a transaction, so they stop receiving inquiries and other users know the item is unavailable.
10. As a **seller**, I want to delete the listing if they decide to and no longer want to sell the item, so that it is completely removed from the marketplace.

---

### 3. Search & Discover Listings [issue #4]
Allows buyers to find relevant items using filters and keyword search.

11. As a **buyer**, I want to search listings by keyword so that I can quickly find what I need.  
12. As a **buyer**, I want to filter listings by category, dorm, price range, and availability so that I see relevant results.  
13. As a **buyer**, I want to sort results by relevance, price, or newest first so that I can compare options easily.  
14. As a **buyer**, I want search suggestions while typing so that I discover related items.  
15. As an **admin**, I want listings to have indexed fields so that search performance remains fast.

---

### 4. Chat & Negotiate [issue #5]
Provides messaging and offer negotiation between buyers and sellers.

16. As a **buyer**, I want to message the seller directly from a listing so that I can ask questions or make offers.  
17. As a **seller**, I want to view past messages with buyers so that I can manage ongoing negotiations.  
18. As a **buyer**, I want to make offers and counteroffers so that I can negotiate pricing easily.  
19. As a **buyer** or **seller**, I want to block or report users in chat so that I stay safe.  
20. As an **admin**, I want to review reported chats so that I can take action on abusive behavior.

---

### 5. Record & Process Transactions [issue #6]
Enables custom payment tracking and transaction status updates.

21. As a **buyer**, I want to choose my preferred payment method (cash, Venmo, PayPal) so that I can pay securely.  
22. As a **buyer**, I want to view my transaction history so that I can track what I’ve purchased.  
23. As a **seller**, I want to mark transactions as completed so that buyers know the deal is done.  
24. As a **buyer**, I want to track transaction status so that I know if it's still pending.  
25. As an **admin**, I want to flag suspicious off-platform payments so that users stay safe.

---

### 6. Review [issue #7]
Builds trust via ratings and reports, and gives admins tools to respond.

26. As a **buyer**, I want to rate a seller after a transaction so that I can share my experience.  
27. As a **seller**, I want to rate a buyer after a deal so that others can make informed decisions.  
28. As a **buyer** or **seller**, I want to report users or listings that violate rules so that the platform remains safe.  
29. As an **admin**, I want to view and sort reports so that I can prioritize moderation tasks.  
30. As an **admin**, I want to suspend or ban repeat offenders to protect users.

---

### 7. Notify Users [issue #8]
Keeps users informed with alerts about key activity.

31. As a **buyer**, I want to receive in-app notifications when I get new messages or offers so that I respond quickly.  
32. As a **seller**, I want to get reminders when listings are about to expire so that I can renew or remove them.  
33. As a **buyer** or **seller**, I want to mute certain notification types so that I’m not overwhelmed.  
34. As a **seller**, I want instant alerts for incoming offers so that I can act fast.

---

### 8. Administer & Analyze Platform [issue #17]
Gives admins tools to monitor platform usage and take action.

35. As an **admin**, I want to view dashboard stats (users, listings, reports) so that I can monitor platform health.  
36. As an **admin**, I want to filter reports by time or category so that I manage workload efficiently.  
37. As an **admin**, I want to ban users or remove listings directly from the dashboard so that I can act fast.  
38. As an **admin**, I want to export platform logs so that I can analyze performance trends.  
39. As an **admin**, I want to view top categories and transaction volume so that I know what’s trending.

### 9. Moderate Content [issue #18]
Focuses on the enforcement of community rules and handling abuse reports.

40.	As an admin, I want to receive flagged content in real time.
41.	As an admin, I want to set thresholds for auto-hiding listings.
42.	As an admin, I want to view the moderation history for each user.
43.	As an admin, I want to communicate moderation decisions to users.