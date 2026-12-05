# SQL Injection – Retrieving Hidden Data

## Lab Information

- **Platform:** PortSwigger Web Security Academy
- **Topic:** SQL Injection
- **Lab:** SQL injection vulnerability in WHERE clause allowing retrieval of hidden data
- **Difficulty:** Apprentice
- **Environment:** Authorised PortSwigger training lab
- **Status:** Completed

## 1. Objective

Understand how SQL injection in a category filter can allow a user to manipulate a database query and retrieve data that should not normally be displayed.

## 2. Initial Observation

- **Page tested:** Product category page
- **Input parameter:** category
- **Normal behaviour:** seen some items in category gifts.

## 3. Testing Methodology

1. Opened the authorised PortSwigger lab.
2. Selected a product category.
3. Inspected the HTTP request using Burp Suite / browser.
4. Identified the category parameter.
5. Tested the following input:

`Gifts' OR 1=1--`

6. Observed the server response.

## 4. Results

- **Observed response:** I observed that many hidden items are displayed from category gift.
- **Hidden products displayed:** Yes
- **Lab status:** Solved

## 5. Vulnerability Explanation

SQL injection occurs when untrusted user input is incorporated into SQL queries without safe handling.

An attacker may manipulate query logic to retrieve information beyond what the application intended to display.

## 6. Security Impact

Depending on the query and database permissions, SQL injection can expose unauthorised data and potentially allow further database manipulation.

## 7. Remediation

- Use parameterised queries or prepared statements.
- Avoid building SQL queries through string concatenation.
- Apply appropriate input validation.
- Use least-privilege database accounts.
- Handle database errors securely.

## 8. Key Learning
This exercise helped me understand how SQL injection can affect database query logic. I practised inspecting HTTP requests, modifying parameters and analysing responses using Burp Suite Repeater.

## 9. Evidence
SQL-Injection01_lab_solved.png

---

**Disclaimer:** This write-up documents practice in an authorised PortSwigger Web Security Academy lab. No real-world system was tested.
