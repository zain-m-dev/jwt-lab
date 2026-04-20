# JWT Security Questions

Answer each question in 2-3 sentences. Refer to what you observed in your scripts when possible.

## Question 1
**Why shouldn't you store passwords or credit card numbers in a JWT payload?**

Your answer: You shouldn't store them as they are sensitive data that can be exposed if the 
token is interecepted. JWTs should contain minimal sensitive information as possible.


## Question 2
**What happens if someone steals your JWT secret key? What's the impact, and what would you need to do?**

Your answer: They can forge valid tokens and impersonate any user including admins. You would need to rotate the secret immediately and revoke all existing tokens.


## Question 3
**Why do JWTs have an expiration time (`exp` claim)? What would happen if tokens never expired?**

Your answer: There is an expiration time because it limits how long a token can be used if stolen. Without expiration, a lost token could be used indefinitely, which causes long-term security risk.


## Question 4
**In the tamper demo, you changed `role` from `"user"` to `"admin"` and `jwt.decode()` showed it as admin. But `jwt.verify()` rejected it. Explain why this matters — what would go wrong if a server used `decode()` instead of `verify()`?**

Your answer: jwt.decode() does not verify the token's signature, so it will accept any payload as valid. jwt.verify() ensures the token hasn't been tampered with by checking the signature against the secret key.


## Question 5
**Supabase Auth stores the JWT in the browser's `localStorage`. Research one risk of storing tokens in localStorage (hint: think about XSS). What's an alternative storage method that's more secure?**

Your answer: Storing tokens in localStorage is risky because it is vulnerable to XSS attacks that results in bad scripts stealing the token. An alternative that's more secure would be storing tokens in HTTP-only cookies that aren't accessible by JavaScript.
