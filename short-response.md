# Short Response: Databases Checkpoint

Answer each question below in complete sentences. Aim for 3–5 sentences per answer — enough to show that you understand the concept, not just that you memorized a definition. Use the exact terms and concepts from the lessons, but write in your own words. Specific examples and analogies are encouraged.

---

## Question 1

What is the difference between **authentication** and **authorization**? Give a concrete example of how a user would encounter each in the context of a fullstack web application.

**Your answer:**
Authentication is the process of verifying a user’s identity, while authorization determines what that user is allowed to see and do. When a user is prompted to log in, that is authentication. Authorization occurs after authentication. Once a user logs in, if they try to access something they don’t have permission to like an admin page or another user’s page to delete or edit content, they will not be allowed to do so.
---

## Question 2

Why should passwords **never** be stored as plaintext in a database? Explain what hashing is and its key properties that allow a server to verify a password without ever storing the original?

**Your answer:**

When a user creates a password, we should not store it as plaintext because, if the database holding user information is breached, the passwords would be easily readable. This is why we convert passwords into hashes. A hash is a fixed-length, scrambled version of the password, and this is what gets stored in the database. When a user first creates an account, the username is stored, while the password goes through a hashing function. These hashing functions must have two properties: they must be one-way and pure. One-way means the hash cannot be reverse-engineered to retrieve the original password, and pure means the same input password will always produce the same hash. You cannot have one property without the other. If a function is pure but not one-way, a malicious user could reverse the hash and access the password. If a function is one-way but not pure, the system would not be able to reliably compare or verify a user’s password. After the password is hashed, it is stored in the database. However, hashing alone is not enough. If someone breaches the database, they could still attempt to guess commonly used passwords using a rainbow table. This is where salting comes in. A salt is a random string added to the password before it is hashed, and salt rounds refer to the number of times bcrypt re-salts and re-hashes the input password. Higher salt rounds increase security but also slow down the application. After the password is hashed and salted, the resulting hash is stored in the database along with the username. When the user signs in, the system looks up the stored hash and compares it to the hash of the entered password. If the hashes match, the user is allowed to sign in. This is why the hashing function must be pure.



---

## Question 3

Explain what it means when we say that "HTTP is stateless"? Explain why cookies are necessary in order to keep users logged-in across multiple sessions and how a server and a client work together to achieve this functionality.

**Your answer:**
HTTP is stateless, meaning every request sent to the server is independent. The server does not remember previous requests, which would require a user to sign in for every request they make. Cookies solve this by storing session tokens in the browser. When a user signs in, the server creates a session and sends it back as a cookie. For subsequent requests, the browser attaches the cookie to the request headers. When the server receives these requests, it checks the cookie in the header and uses it to recognize the user.

---

## Question 4

A frontend can hide a "Delete Account" button from users who aren't logged in. Why isn't that enough to protect the `DELETE /api/users/:id` route on the server? What are the two layers of protection that the backend implements to protect against this?

**Your answer:**
This is not enough because a hacker could bypass the UI and use these endpoints if they know a user’s ID. What is needed is authentication and authorization. These ensure that users are verified and that their requests and permissions are properly validated.

---

## Question 5

What is **SQL injection**? Explain what makes the code below unsafe, then describe how parameterized queries fix the problem.

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);
```

**Your answer:**
The code above is unsafe because it directly inserts whatever the user inputs as their username into our queries. This leaves our database vulnerable to SQL injection. SQL injection occurs when a malicious user inputs SQL code into a user input field instead of the expected data. With code like this, our database could execute that SQL as an actual command. This would allow users not only to delete or modify our database, but also to view the information stored there, making our application insecure. Parameterized queries fix this problem. They separate SQL commands from user input. The input is treated strictly as data, and PostgreSQL interprets it as a string only. As a result, even if someone inputs SQL code, it will not be executed.

---

## Question 6

What problem does the **`/api/auth/me`** endpoint pattern solve? When does the frontend call it and what does it return?

**Your answer:**
The `/api/auth/me` endpoint solves the problem of our application not knowing who is logged in when a new page loads. This happens because each page loads without any memory of the previous page. As a result, on every page load, the front end calls `/api/auth/me`, which sends the session cookie to the server. The server can then read the cookie, find the user in our database, and return their details.

---
