# First API Request: JSONPlaceholder Exercise

## Overview
This note documents two `GET` requests tested in the browser against the public JSONPlaceholder sample API (`https://jsonplaceholder.typicode.com`). No  account or API key was required.
## 1. Single Post Request 
* **Method:** `GET`
* **Base URL:** `https://jsonplaceholder.typicode.com`
* **Reusable Path:** `/posts/{id}`
* **Path Parameter:** `id` (integer, required)
* **Example URL:** `https://jsonplaceholder.typicode.com/posts/1`
* **Request Body:** None
* **Response Format:** Single JSON object (`{}`)
* **Fields Returned:** `userId`,`id`, `title`, `body`.

## 2. Post Filtered by User
* **Method:** `GET`
* **Base URL:** `https://jsonplaceholder.typicode.com`
* **Example URL:** `https://jsonplaceholder.typicode.com/posts?userId=1`
* **Query Parameter:** `userId=1` (filters post to user 1)
* **Request Body:** None
* **Response Format:** JSON array (`[]`) containing 10 post objects (`id` 1 through 10)
* **Fields per Item:** `userId`,`id`, `title`, `body`.

## 3. Key Takeaways for API Documentation 
* **Object (`{}`) vs. Array (`[]`):** `posts 1` returns one record,  while `/posts?userId=1` returns a list of matching records.
* **Why It Matters:** Showing the exact wrapper tells the readers and the developers whether to expect a single item or loop through a collection.
* **Reusable Path vs. Example:** Documenting `/posts/{id}` shows the template, while `/posts/1` proves what a real call looks like[span_12](start_span)[span_12](end_span).
