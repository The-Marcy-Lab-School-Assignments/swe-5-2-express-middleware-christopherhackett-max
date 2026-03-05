# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1: Express vs `node:http`

Express is described as a framework that "wraps" `node:http`. What does that mean? Compare how you would handle a `GET /api/users` request in `node:http` versus in Express. What does Express do for you automatically that you had to write manually with `node:http`?

**Your answer here**:

Express wraps `node:http`, abstracting away the boilerplate of creating a server and defining endpoints. Instead of `if/else` logic and manual callbacks, you define controllers and pass them into `app.get()` with a URL. A server spins up with just `express()`, and `res.send` handles the header, JSON stringification, and connection teardown automatically.

## Question 2: Endpoints, Controllers, and Middleware

What are **controllers** and **middleware** in Express? What are each responsible for and how do they work together to handle incoming requests?

**Your answer here**:

**Controllers** are functions passed into `app.get()` that define what data the server sends back when a client hits an endpoint. **Middleware** functions run before any endpoint returns a response, passing control down the chain through `next()`. Middleware handles things like logging request time, date, and the endpoint hit, while controllers take care of sending data back to the client.

## Question 3: Query Strings and Route Parameters

How are **query strings** and **route parameters** similar? How are they different? In your answer, provide an example of when you would use each.

**Your answer here**:

**Query strings** and **route parameters** both attach to existing endpoints to modify the returned data, but have different purposes. Query strings filter data across multiple results, useful for narrowing by tags. Route parameters locate a specific resource by ID, returning a single matching object.

## Question 4: Same-Origin Requests

For API fetch calls from a client-side application, explain the difference between fetching from endpoints with relative paths like `/api/quotes` and fetching from endpoints with a full URL like `https://dog.ceo/api/breeds/image/random`. Why do we not send a fetch using a url like `http://localhost:8080/api/quotes`?

**Your answer here**:

When fetching from your own backend, use relative paths like `/api/quotes` instead of full URLs. Hardcoding a domain causes problems when deploying to a different environment, while relative paths automatically inherit the current domain, making the app more portable and adaptable to domain changes.