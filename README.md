# SecureAuth — User Authentication System

A backend-style authentication system providing secure user registration, login, and account protection.

**Live demo:** https://sachinsharma-ai.github.io/secureauth/

## Features
- Salted SHA-256 password hashing via WebCrypto (plaintext never stored)
- JWT-style signed, expiring sessions with remember-me
- 2FA one-time codes and progressive brute-force lockout
- Login risk engine scoring new device, unusual hour and failed attempts
- Security-score dashboard, audit trail, change password, 2FA toggle

## Tech
HTML, CSS, JavaScript. The demo runs entirely in the browser: a simulated REST API/service layer handles data operations with localStorage as the database, so every flow (cart, orders, auth, tasks) works end-to-end without a server.

## Run locally
Open `index.html` in any modern browser. No build step or dependencies.

## Author
Sachin Sharma — B.Tech CSE, Jaipur National University (Class of 2028)
Portfolio: https://sachinsharma-ai.github.io/
GitHub: https://github.com/sachinsharma-ai
