# 1. High-Level Design: Manage Listings

This document provides the High-Level Design for the Manage Listings epic of the NYU Marketplace project. The sequence diagram illustrates how different system components: User, Marketplace UI (Frontend), Marketplace Backend, Database, and Media Storage, interact to support core marketplace functionalities.

The design builds on the High-Level Analysis work, refining it into concrete workflows and communication flows. It highlights end-to-end scenarios, including requests from the user interface, validations in the backend, and data persistence in the database and storage layers.

```mermaid
sequenceDiagram
  participant User as User
  participant Marketplace UI as Marketplace UI
  participant Marketplace Backend as Marketplace Backend
  participant Database as Database
  participant MediaStorage as Media Storage

  rect rgb(230, 240, 255)
    Note over User, MediaStorage: USER STORY 1: VIEWING LISTINGS
    
    Note right of User: 1a. FETCH ALL LISTINGS
    User ->>+ Marketplace UI: Request listings page
    Marketplace UI ->>+ Marketplace Backend: Marketplace UI asks the Marketplace Backend for the first page of listings, providing pagination details such as page number and items per page
    Marketplace Backend ->>+ Database: SELECT * FROM Listing
    Database -->>- Marketplace Backend: Return listing records + total count
    Marketplace Backend -->> Marketplace UI: 501 RESP in case of error
    Marketplace Backend -->>- Marketplace UI: Marketplace Backend responds with a success message and sends listings data, total pages, and current page number
    Marketplace UI -->>- User: Display paginated listings grid
    
    Note right of User: 1b. FETCH PARTICULAR LISTING BY ID
    User ->>+ Marketplace UI: Click on listing or navigate to /listing/:id
    Marketplace UI ->>+ Marketplace Backend: Marketplace UI requests detailed information for a specific listing by providing its unique ID
    Marketplace Backend ->>+ Database: SELECT * FROM Listings WHERE listing_id = :id
    Marketplace Backend -->> Marketplace UI: 404 RES Listing Not Found if id not in DB
    Database -->>- Marketplace Backend: Return listing details
    Marketplace Backend -->> Marketplace UI: RESPONSE listing
    Marketplace Backend ->>+ Database: SELECT user_name FROM Users WHERE user_id = seller_id
    Database -->>- Marketplace Backend: Return seller info
    Marketplace Backend -->>- Marketplace UI: Marketplace Backend responds with full listing details and the seller's information
    Marketplace UI -->>- User: Display full listing page
    
    Note right of User: 1c. FETCH ALL LISTINGS BY SELLER
    User ->>+ Marketplace UI: Navigate to "My Listings"
    Marketplace UI ->>+ Marketplace Backend: Marketplace UI asks the Marketplace Backend to return all listings that belong to the currently logged-in seller, sorted by most recent first
    Marketplace Backend ->>+ Database: SELECT * FROM Listings WHERE seller_id = :userId ORDER BY created_at DESC
    Marketplace Backend -->> Marketplace UI: Error if user/listings does not exist
    Database -->>- Marketplace Backend: Return user's listings
    Marketplace Backend ->>- Marketplace UI: Marketplace Backend sends back all listings for that seller in a success response
    Marketplace UI -->>- User: Display seller's listings
    
    Note right of User: 1d. PAGINATION CONTROLS
    User ->>+ Marketplace UI: Click "Next Page" or page number
    Marketplace UI ->>+ Marketplace Backend: Marketplace UI asks the Marketplace Backend to fetch the next set of listings, providing the page number and limit
    Marketplace Backend ->>+ Database: SELECT * FROM Listings WHERE status='active' LIMIT 20 OFFSET 20
    Database -->>- Marketplace Backend: Return next page of listings
    Marketplace Backend -->>- Marketplace UI: Marketplace Backend responds with listings for the requested page along with total page count
    Marketplace UI -->>- User: Display next page of listings
  end

  rect rgb(240, 255, 240)
    Note over User, MediaStorage: USER STORY 2: CREATING A LISTING
    
    Note right of User: 2a. CREATE A LISTING
    User ->>+ Marketplace UI: Click "Create Listing"
    Marketplace UI ->>+ Marketplace Backend: Marketplace UI requests the Marketplace Backend to provide the form structure and available categories for creating a listing
    Marketplace Backend -->>- Marketplace UI: Marketplace Backend responds with the structure of the form and available categories
    Marketplace UI -->> User: Display create form
    User ->> Marketplace UI: Fill form & submit
    Marketplace UI ->>+ Marketplace Backend: Marketplace UI sends the completed listing details, including title, category, price, description, location, tags, images/videos, and the user's authentication token to the Marketplace Backend for verification
    Marketplace Backend -->> Marketplace UI: If the authentication token is invalid, the Marketplace Backend immediately responds with an "Unauthorized" error
    Marketplace Backend -->> Marketplace UI: If any field is missing or invalid, the Marketplace Backend responds with a "Bad Request" error and explains what went wrong
    Marketplace Backend ->>+ MediaStorage: Upload images/videos
    MediaStorage -->>- Marketplace Backend: Return media URLs
    Marketplace Backend ->> Database: INSERT INTO Listings (listing with media URLs)
    Marketplace Backend -->>- Marketplace UI: If all checks succeed, the Marketplace Backend confirms the new listing was created and shares its ID along with a success message
    Marketplace UI -->>- User: Success message & redirect to listing
  end

  rect rgb(255, 250, 240)
    Note over User, MediaStorage: USER STORY 3: EDITING A LISTING
    
    Note right of User: 3a. UPDATE A LISTING
    User ->>+ Marketplace UI: Click "Edit" on listing
    Marketplace UI ->>+ Marketplace Backend: Marketplace UI requests the Marketplace Backend for the current details of the listing so it can pre-fill the edit form
    Marketplace Backend ->>+ Database: SELECT * FROM Listings WHERE listing_id = :id AND seller_id = :userId
    Database -->>- Marketplace Backend: Return listing data if owner
    Marketplace Backend ->>- Marketplace UI: Marketplace Backend sends the listing details back for editing
    Marketplace UI -->> User: Display pre-filled edit form
    User ->> Marketplace UI: Modify fields & submit
    Marketplace UI ->>+ Marketplace Backend: Marketplace UI sends the updated listing information along with the user's authentication token for validation
    Marketplace Backend -->> Marketplace UI: If the token is invalid or the user is not the owner, the Marketplace Backend returns an "Unauthorized" error
    Marketplace Backend -->> Marketplace UI: If the updated information is invalid, the Marketplace Backend responds with a "Bad Request" error and explains the problem
    Marketplace Backend ->>+ MediaStorage: Upload new images/videos (if any)
    MediaStorage -->>- Marketplace Backend: Return new media URLs
    Marketplace Backend ->>+ MediaStorage: Delete old images/videos (if replaced)
    MediaStorage -->>- Marketplace Backend: Confirm deletion
    Marketplace Backend -->>- Marketplace UI: If valid, the Marketplace Backend confirms the update and returns the new listing data with a success message
    Marketplace Backend ->> Database: UPDATE listings_table SET (new listing with updated media URLs) WHERE id=:listing.id
    Marketplace Backend -->> Marketplace UI: 501 RESP if update error
    Marketplace Backend ->> Marketplace UI: 201 RESP Success
    Marketplace UI -->>- User: Success message & show updated listing
  end

  rect rgb(255, 240, 240)
    Note over User, MediaStorage: USER STORY 4: DELETING A LISTING
    
    Note right of User: 4a. DELETE A LISTING
    User ->>+ Marketplace UI: Click "Delete" on listing
    Marketplace UI -->> User: Show confirmation dialog
    User ->> Marketplace UI: Confirm deletion
    Marketplace UI ->>+ Marketplace Backend: Marketplace UI sends a delete request to the Marketplace Backend, including the user's authentication token, asking to remove the listing
    Marketplace Backend -->> Marketplace UI: If the token is invalid or the user is not the owner, the Marketplace Backend responds with an "Unauthorized" error
    Marketplace Backend ->>+ Database: SELECT media_urls FROM Listings WHERE listing_id = :id
    Database -->>- Marketplace Backend: Return media URLs
    Marketplace Backend ->>+ MediaStorage: Delete associated images/videos
    MediaStorage -->>- Marketplace Backend: Confirm media deletion
    Marketplace Backend -->>- Marketplace UI: If valid, the Marketplace Backend confirms the deletion by sending back a success response with no additional content
    Marketplace Backend ->> Database: DELETE FROM listing_table WHERE id=:id
    Marketplace Backend -->> Marketplace UI: 501 RESP Error if delete Failed
    Marketplace Backend ->> Marketplace UI: RES Success
    Marketplace UI -->>- User: Success message & remove from view
  end

  rect rgb(250, 240, 255)
    Note over User, MediaStorage: USER STORY 5: MARKING AS SOLD
    
    Note right of User: 5a. MARK LISTING AS SOLD
    User ->>+ Marketplace UI: Click "Mark as Sold" on listing
    Marketplace UI -->> User: Show confirmation dialog
    User ->> Marketplace UI: Confirm action
    Marketplace UI ->>+ Marketplace Backend: Marketplace UI sends update request to change listing status from "for sale" to "sold"
    Marketplace Backend -->> Marketplace UI: If the token is invalid or the user is not the owner, the backend returns an "Unauthorized" error
    Marketplace Backend ->> Database: UPDATE listings_table SET status='sold' WHERE id=:listing.id
    Marketplace Backend -->> Marketplace UI: 501 RESP if update error
    Marketplace Backend -->>- Marketplace UI: Marketplace Backend confirms the status update with a success message
    Marketplace UI -->>- User: Success message & show updated listing status
  end
```




## 1. Viewing Listings

Fetch All Listings: A user requests the listings page. The frontend asks the backend for listings with pagination details (page number, items per page). The backend queries the database and returns listings with metadata (total pages, current page).

Fetch Listing by ID: A user clicks on a listing. The frontend requests details from the backend, which retrieves listing details and seller info from the database and returns them for display.

Fetch Listings by Seller: A seller navigates to “My Listings.” The frontend requests all listings owned by the logged-in seller. The backend queries the database with seller ID and returns the results.

Pagination Controls: When the user clicks “Next Page,” the frontend asks the backend for the next set of listings, which are fetched from the database with pagination limits.

## 2. Creating a Listing

The user clicks “Create Listing,” and the frontend requests the form structure and categories from the backend.

After filling the form, the frontend submits listing data (title, description, price, category, location, tags, images) along with the authentication token.

The backend validates the token and data. Invalid tokens return an Unauthorized error, while invalid data returns a Bad Request error.

If valid, the backend stores listing details in the database and uploads images/videos to media storage.

A success message with the new listing ID is returned to the frontend.

## 3. Editing a Listing

A seller clicks “Edit,” and the frontend requests the current listing details from the backend.

After modifying fields, the updated data is submitted with the authentication token.

The backend validates ownership and checks the data. Errors are returned for invalid tokens or fields.

If valid, the backend updates the listing in the database, manages media (upload/delete), and confirms the update.

The updated listing details are returned to the frontend.

## 4. Deleting a Listing

A seller selects “Delete” on a listing. The frontend shows a confirmation dialog before sending the delete request with the authentication token.

The backend verifies ownership and removes the listing. Media assets are also deleted from storage.

On success, the backend confirms deletion with a 204 No Content or success response, and the listing is removed from the user’s view.

## 5. Marking a Listing as Sold

A seller chooses to mark a listing as “Sold.”

The frontend sends the request with authentication.

The backend validates the request and updates the listing status in the database.

If valid, the backend confirms with a success response and the UI reflects the updated “Sold” status.

# 2. Deployment Diagram: System Architecture

The Deployment Diagram illustrates the physical architecture of the NYU Marketplace platform. It shows how system components are deployed across infrastructure layers and communicate in a production environment.

<img width="1056" height="1001" alt="image" src="https://github.com/user-attachments/assets/d98bc604-0f18-41d6-a3d7-cc43a26e7d8d" />

## 2.1 Overview

The NYU Marketplace is hosted on AWS Cloud Infrastructure, with services logically divided into application, data, and integration layers.

User Device (Frontend):
Students interact with the platform using a web browser or mobile device. The frontend, built using React or similar framework, sends HTTPS requests to the backend via RESTful APIs.

Application Server (AWS EC2 / Elastic Beanstalk):
The core logic of the application runs here using the Django Framework. It handles user authentication, request validation, CRUD operations, and business logic for the marketplace.

Database Server (AWS RDS):
Stores structured data such as user profiles, listings, categories, and transaction records. MySQL is used for relational consistency and performance.

Media Storage (AWS S3):
Stores uploaded media such as images or videos for listings. It provides scalable and secure access via signed URLs managed by the backend.

Authentication Service (NYU NetID via OAuth/SAML):
Provides secure login and identity verification for NYU students. The backend integrates with NYU’s authentication system to restrict access to verified users only.

Notification Service (AWS SNS / Firebase):
Handles asynchronous notifications like listing updates, messages, or offers. This ensures users are informed in real time without page reloads.

Admin Console:
Used by administrators for moderation, analytics, and user management. It interacts with backend APIs and can access system metrics and reports.

## 2.2 Deployment Flow

User Interaction: The user sends a request through the web or mobile interface.

Frontend Processing: The frontend processes the request and sends it to the backend API over HTTPS.

Backend Execution: The Django backend processes logic, interacts with the database, and S3 storage as needed.

Data Persistence: The database stores structured data, while media files go to S3.

Response Handling: The backend returns structured JSON responses, which are rendered by the frontend UI.

Authentication and Authorization: All requests are validated against NYU NetID authentication.

Notification Trigger: Actions like creating or selling listings can trigger notification events via AWS SNS/Firebase.

Admin Oversight: Admins can monitor and manage listings via the analytics dashboard.
