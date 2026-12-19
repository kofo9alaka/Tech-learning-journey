# First API Request: JSONPlaceholder Exercise

## Overview
This note documents two `GET` requests tested in the browser against the public JSONPlaceholder sample API (`Https://jsonplaceholder.typicode.com`). No  account or API key was required [span_0] [start_span] [span_0] [end_span].
## 1. Single Post Request 
* **Method:** `GET`
* **Base URL:** `https://jsonplaceholder.typicode.com`
* **Reusable Path:** `/posts/{id}`
* **Path Parameter:** `id` (integer, required)
* **Example URL:** `https://jsonplaceholder.typicode.com/posts/1`
* **Request Body:** None
* **Response Format:** Single JSON object (`{}`)
* **Fields Returned:** `userId`,`id`, `title`, `body`[span_1](start_span) [span_1](end_span)[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span).

## 2. Post Filtered by User
* **Method:** `GET`
* **Base URL:** `https://jsonplaceholder.typicode.com`
* **Example URL:** `https://jsonplaceholder.typicode.com/posts?userId=1`
* **Query Parameter:** `userId=1` (filters post to user 1)
* **Request Body:** None
* **Response Format:** JSON array (`[]`) containing 10 post objects (`id` 1 through 10)
* **Fields per Item:** `userId`,`id`, `title`, `body`[span_4](start_span)[span_4](end-span)[span_5](start_span)[span_5](end_span).

## 3. Key Takeaways for API Documentation 
* **Object (`{}`) vs. Array (`[]`):** `posts 1` returns one record,  while `/posts?userId=1` returns a list of matching records[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span)[span_8](start_span)[span_8](end_span).
* **Why It Matters:** Showing the exact wrapper tells the readers and the developers whether to expect a single item or loop through a collection[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span).
* **Reusable Path vs. Example:** Documenting `/posts/{id}` shows the template, while `/posts/1` proves what a real call looks like[span_12](start_span)[span_12](end_span).
