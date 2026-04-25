# Web Vulnerabilities Basics

## 1. Cross-Site Scripting (XSS)

### What is XSS?
XSS is a vulnerability where an attacker injects malicious JavaScript into a website, which executes in the user's browser.

### Example Payload
<script>alert(1)</script>

### How I Test
- Enter payload in input fields (search, comment, etc.)
- Check if script executes in browser

---

## 2. SQL Injection (SQLi)

### What is SQL Injection?
SQL Injection is a vulnerability where an attacker manipulates database queries using malicious input.

### Example Payload
' OR 1=1--

### How I Test
- Enter payload in login or input fields
- Check if authentication is bypassed or data is exposed

---

## 3. Insecure Direct Object Reference (IDOR)

### What is IDOR?
IDOR occurs when an application allows access to data using user-controlled input without proper authorization.

### Example
/profile?id=1 → change to → /profile?id=2

### How I Test
- Intercept request using Burp Suite
- Modify ID values
- Check if other user data is accessible

---

## 4. Cross-Site Request Forgery (CSRF)

### What is CSRF?
CSRF is a vulnerability where an attacker tricks a user into performing unwanted actions on a website where they are authenticated.

### Example
- Changing password without user consent

### How I Test
- Check if request requires CSRF token
- Try to repeat request without token

---

## What I Learned

- Understanding of common web vulnerabilities
- How to test them using Burp Suite
- Basic attacker mindset for web applications
