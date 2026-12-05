# Broken Access Control – User ID Controlled by Request Parameter

## Lab Information

- **Platform:** PortSwigger Web Security Academy
- **Category:** Broken Access Control
- **Vulnerability:** Insecure Direct Object Reference (IDOR)
- **Difficulty:** Apprentice
- **Tool:** Burp Suite
- **Environment:** Authorised training lab
- **Status:** Completed

## 1. Objective

Understand how changing a user-controlled identifier can expose another user's account information when the application does not properly enforce authorisation.

## 2. Initial Observation

After logging in, I accessed the My Account page.

I observed that the account URL contained a user identifier.

- Original account identifier: `wiener`
- Test account identifier: `carlos`
- Parameter tested: `id`

## 3. Testing Methodology

1. Logged in using the credentials supplied by PortSwigger.
2. Opened the My Account page.
3. Captured the HTTP request using Burp Suite.
4. Sent the request to Burp Repeater.
5. Modified the user identifier from `wiener` to `carlos`.
6. Sent the modified request.
7. Analysed the HTTP response.
8. Confirmed the lab was successfully solved.

## 4. Results

- **Vulnerability identified:** Broken Access Control (IDOR)
- **Testing tool:** Burp Suite Repeater
- **Lab status:** Successfully solved
- **Observation:** The application allowed access to another user's account information by modifying the user identifier.

## 5. Vulnerability Explanation

Insecure Direct Object Reference (IDOR) is an access-control weakness in which an application uses a user-controlled object identifier without correctly checking whether the current user is authorised to access that object.

## 6. Potential Security Impact

- Unauthorised access to user information.
- Exposure of sensitive account data.
- Horizontal privilege escalation.
- Privacy and confidentiality violations.

## 7. Recommended Remediation

- Enforce server-side authorisation checks.
- Verify resource ownership for every sensitive request.
- Never rely solely on user-controlled identifiers.
- Apply role-based or attribute-based access controls where appropriate.
- Test access restrictions using multiple authorised test accounts.

## 8. Key Learning

This exercise helped me understand the difference between authentication and authorisation. I practised modifying HTTP request parameters using Burp Suite Repeater and identifying an access-control weakness.

## 9. Evidence



## Disclaimer

This exercise was performed in the authorised PortSwigger Web Security Academy training environment. No real-world system was tested.
