# High-Level Design: Manage Listings

This document provides the High-Level Design for the Manage Listings epic of the NYU Marketplace project. The sequence diagram illustrates how different system components: User, Marketplace UI (Frontend), Marketplace Backend, Database, and Media Storage, interact to support core marketplace functionalities.

The design builds on the High-Level Analysis work, refining it into concrete workflows and communication flows. It highlights end-to-end scenarios, including requests from the user interface, validations in the backend, and data persistence in the database and storage layers.

<img width="2255" height="2500" alt="BASIC CRUD NEW _ Mermaid Chart-2025-10-03-193339" src="https://github.com/user-attachments/assets/141356b1-7c6a-4186-a523-97c29917f036" />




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