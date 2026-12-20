# First API Request: JSONPlaceholder Exercise

## What I did
I tested a free fake API called JSONPlaceholder. I used my browser to send 2 GET requests. No account or key was needed.
## 1. Request one: Get One Post
* **Method:** `GET`
* **Base URL:** `https://jsonplaceholder.typicode.com/posts/1`
* **What it means:** Give me post number 1 only. 
* **Response:** I got one object {} with userId, Id, title and body.

## 2. Get Posts by User
* **Method:** `GET`
* **Base URL:** `https://jsonplaceholder.typicode.com/posts?userId=1`
 * **What it means:** Give me all posts written by User 1.
* **Response:** I got an array [] with 10 posts inside.

## 3. What I learnt 
{} means one thing. [] means a list of many things. The ?userId=1 is a filter.
