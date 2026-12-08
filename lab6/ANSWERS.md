# Lab 6 — Answers

## Question 1

They are different because bcrypt adds a random salt each time. `compare` still works because the salt is saved inside the hash (the 22 characters after `$2b$12$`), so it can hash the password again the same way and compare.

## Question 2

Without `await`, `compare` returns a Promise, not `true`/`false`. A Promise is an object, so it is always truthy and `!passwordOk` is always false. The admin logged in with a wrong password (200).

## Question 3

Different messages would tell an attacker which emails have an account. With the same 401 message, they learn nothing.

## Question 4

`connect.sid=s%3A...; Path=/; Expires=Mon, 07 Dec 2026 12:35:02 GMT; HttpOnly; SameSite=Lax`

`HttpOnly`: JavaScript can't read the cookie, so an XSS script can't steal it.
`SameSite=Lax`: the cookie is not sent on requests from another site, which blocks CSRF.

## Question 5

`/me` gives 401. Sessions are stored in the server's memory, so the restart deleted them. In a real app they would be stored in a database or Redis.

## Question 6

From `req.user.id`, the user found from the session. Never from `req.body`, because the client can write anything there (like Fatou's fake `ownerId`).

## Question 7

`requireAuth` first, then `requireRole("admin")`. `requireRole` needs `req.user`, which `requireAuth` creates. Swapped, it crashes with a 500 instead of a 401.

## Question 8

A role says who you are, not what you own. Fatou can delete events, but only hers, and only the route can check `event.ownerId === req.user.id`. The admin list has no owner, so the role is enough.

## Question 9

`*` with cookies would let any website send requests with the user's session and read the answers. So with credentials the browser requires one exact origin.

## Question 10

With the proxy the browser only talks to `localhost:5173`, so it's the same origin. No CORS check, and cookies are sent normally. Vite forwards the request to port 3000.

## Question 11

Both return 403. Hiding buttons protects nothing, because anyone can send the request from the console or with curl. The real protection is on the server.
