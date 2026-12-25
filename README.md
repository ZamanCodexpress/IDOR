# Insecure Direct Object References (IDOR)

> A deep-dive guide for ethical hacking students. Covers what IDOR is, why it's so common, how to test for it responsibly, and how to fix it.

---

## Table of Contents

1. [Overview](#overview)
2. [Classification](#classification)
3. [Root Cause — Why This Bug Exists](#root-cause--why-this-bug-exists)
4. [Real-World Impact](#real-world-impact)
5. [How To Test For IDOR (Methodology)](#how-to-test-for-idor-methodology)
6. [Code Walkthrough: Vulnerable vs Secure](#code-walkthrough-vulnerable-vs-secure)
7. [Common Variations](#common-variations)
8. [Prevention Checklist (For Developers)](#prevention-checklist-for-developers)
9. [Tools Used By Professionals](#tools-used-by-professionals)
10. [Legal & Ethical Notice](#legal--ethical-notice)
11. [References & Further Reading](#references--further-reading)

---

## Overview

**IDOR (Insecure Direct Object Reference)** happens when an application exposes a reference to an internal object — a database row ID, a filename, a user ID, an order number — and lets a user access that object just by knowing or guessing the reference, **without checking whether that user is actually allowed to see it**.

It's one of the most common vulnerabilities found in bug bounty programs, precisely because it requires **no exploit code, no malware, and no special tools**. It is a logic mistake, not a technical one.

**Classic example:**

```
GET /api/invoices/1042
```

If changing `1042` to `1043` shows you *someone else's* invoice, the application has an IDOR vulnerability — it checked that you were logged in, but never checked that invoice `1043` actually belongs to you.

---

## Classification

| Field | Value |
|---|---|
| CWE | CWE-639: Authorization Bypass Through User-Controlled Key |
| OWASP Category | A01:2021 – Broken Access Control |
| Attack Complexity | Low |
| Privilege Required | Low (often just a valid account) |
| Typical Discovery Method | Manual parameter tampering |

---

## Root Cause — Why This Bug Exists

Most IDOR bugs come from developers trusting **authentication** to do the job of **authorization**:

- **Authentication** answers: *"Who are you?"*
- **Authorization** answers: *"Are you allowed to do this specific thing, to this specific object?"*

A huge number of apps check the first and silently assume the second. The code pattern usually looks like this:

```
1. Check: is the user logged in?      ✅
2. Fetch object by ID from the URL    ✅
3. Return the object                  ❌ (no ownership check!)
```

Step 3 is where the bug lives. The server trusts that if you *know* the ID, you're *allowed* to see it — but IDs are often sequential, guessable, or exposed elsewhere in the app (e.g. in your own invoice history).

---

## Real-World Impact

IDOR has appeared in disclosed, public bug bounty reports against:

- E-commerce platforms — viewing other customers' order details and addresses
- Food delivery apps — reading other users' delivery addresses and phone numbers by changing an order ID
- Healthcare portals — the most severe cases, where patient records were exposed by ID
- SaaS dashboards — switching a `workspace_id` or `team_id` parameter to view another company's data

Severity ranges from "mildly embarrassing" (seeing someone's name) to "critical data breach" (seeing someone's medical records, financial data, or private messages), depending on what the object contains.

---

## How To Test For IDOR (Methodology)

This is how security researchers and bug bounty hunters approach it **on systems they are authorized to test** (their own app, a client's app, or a program's in-scope assets):

1. **Create two test accounts** (Account A and Account B) on the same application.
2. **Perform the same action on both** — e.g., create an invoice, a message, an order — and note the object's ID/reference for each.
3. **Log in as Account A**, then try to access Account B's object directly by changing the ID/reference in the request (URL parameter, JSON body field, or API path).
4. **Observe the response:**
   - If you get Account B's data → IDOR confirmed.
   - If you get a 403/401 or "not found" → access control is working correctly.
5. **Repeat across every object type** in the app: profile, orders, messages, documents, settings, payment methods, support tickets.
6. **Check indirect references too** — not just numeric IDs, but UUIDs, filenames, and hashed references (these can still be IDOR if the server doesn't check ownership, even though they're harder to guess).
7. **Test both read and write actions** — IDOR isn't only "can I view X", it's also "can I edit/delete X that isn't mine".

This entire methodology is just **structured, careful testing of your own authorized test accounts** — it does not require writing any exploit code.

---

## Code Walkthrough: Vulnerable vs Secure

**❌ Vulnerable (Node.js / Express):**

```javascript
app.get('/api/invoices/:id', requireLogin, async (req, res) => {
  const invoice = await Invoice.findById(req.params.id);
  res.json(invoice); // No check that invoice.userId === req.user.id
});
```

**✅ Secure version:**

```javascript
app.get('/api/invoices/:id', requireLogin, async (req, res) => {
  const invoice = await Invoice.findById(req.params.id);

  if (!invoice || invoice.userId !== req.user.id) {
    return res.status(404).json({ error: 'Not found' });
  }

  res.json(invoice);
});
```

The fix is always the same idea: **re-check ownership on every single request that touches an object, every time** — never trust that a valid session alone is enough.

---

## Common Variations

- **IDOR in file access** — `/download?file=report_2023.pdf` → changing the filename pulls someone else's file.
- **IDOR in APIs with GraphQL** — querying another user's node ID directly.
- **IDOR via mass assignment** — sending an extra field like `"userId": 55` in a request body that the backend doesn't strip out.
- **Horizontal vs Vertical IDOR** — horizontal = accessing another *regular* user's data; vertical = accessing *admin-level* data as a regular user (more severe).

---

## Prevention Checklist (For Developers)

- [ ] Every object lookup re-verifies the requesting user owns or is permitted to access that object
- [ ] Use centralized authorization middleware/functions — don't re-implement ownership checks ad hoc in every route
- [ ] Prefer non-guessable identifiers (UUIDv4) over sequential integers *as a defense-in-depth layer* (not a replacement for real access control)
- [ ] Apply the same checks to write/delete endpoints, not just read endpoints
- [ ] Add automated tests that specifically try cross-account access and assert it fails
- [ ] Log and alert on repeated "not found/forbidden" responses from the same account — can indicate active probing

---

## Tools Used By Professionals

- **Burp Suite** (Community/Pro) — intercept and modify requests to swap IDs between two authenticated sessions
- **OWASP ZAP** — free alternative to Burp for request interception
- **Postman** — manually test API endpoints with different auth tokens
- **Autorize (Burp extension)** — automates comparing responses between a low-privilege and high-privilege session

---

## Legal & Ethical Notice

Only test for IDOR on applications you **own**, or where you have **explicit written authorization** (a bug bounty program's published scope, a client engagement letter, or a CTF environment). Testing production systems you don't have permission to test — even "just checking" — can be a criminal offense in most countries, regardless of intent. Always disclose findings responsibly through the program's official channel.

---

## References & Further Reading

- OWASP Testing Guide — Testing for Insecure Direct Object References
- OWASP Top 10 2021 — A01: Broken Access Control
- PortSwigger Web Security Academy — Access Control Vulnerabilities
- CWE-639 (MITRE)
