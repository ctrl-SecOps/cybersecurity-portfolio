# Project 5: IDOR & SSRF — Vulnerable Code, Exploitation, and Remediation

## Objective
Build and exploit two commonly-found, high-impact web vulnerabilities — 
Insecure Direct Object Reference (IDOR) and Server-Side Request Forgery 
(SSRF) — in isolated lab applications, then implement and verify fixes 
for each. Both map to the OWASP Top 10 (A01: Broken Access Control, 
A10: Server-Side Request Forgery).

## Part 1: Insecure Direct Object Reference (IDOR)

### Vulnerable Code
A Flask application exposing an `/invoice/<id>` route that returns 
invoice data based solely on a user-supplied ID, without verifying the 
logged-in user owns that record:

```python
@app.route("/invoice/<int:invoice_id>")
def view_invoice(invoice_id):
    if "username" not in session:
        return redirect(url_for("login"))
    invoice = INVOICES.get(invoice_id)
    if not invoice:
        return "Invoice not found", 404
    return render_template_string(INVOICE_PAGE, invoice_id=invoice_id, invoice=invoice)
```

### Exploitation
1. Logged in as user "alice" (user_id: 1)
2. Navigated to `/invoice/1` — correctly showed Alice's own invoice
3. Manually changed the URL to `/invoice/2` — the application returned 
   **Bob's private invoice** (amount and description), despite Alice 
   having no legitimate access to it

**Impact**: Any authenticated user could enumerate invoice IDs 
sequentially and access every other user's financial records, simply 
by changing a number in the URL.

### Remediation
Added an explicit ownership check before returning any record:
```python
if invoice["owner_id"] != session["user_id"]:
    return "Forbidden: you do not have access to this invoice", 403
```

### Verification
Repeated the same exploit attempt post-fix — the application correctly 
returned `403 Forbidden` and did not disclose Bob's invoice data.

---

## Part 2: Server-Side Request Forgery (SSRF)

### Scenario
A "URL preview" feature — a common pattern in real applications (chat 
apps, social platforms) that fetches and displays a preview of a 
user-submitted link.

### Vulnerable Code
```python
@app.route("/", methods=["GET", "POST"])
def preview():
    if request.method == "POST":
        url = request.form.get("url")
        response = requests.get(url, timeout=3)
        result = response.text[:500]
    return render_template_string(FORM_PAGE, result=result)
```

The application fetches whatever URL is supplied with no validation of 
the target host.

### Exploitation
A separate internal-only service was set up, bound to `127.0.0.1:6000`, 
simulating an internal admin panel containing a sensitive API key — 
representative of real internal services (cloud metadata endpoints, 
internal admin panels, etc.) that should never be reachable from a 
public-facing application.

```bash
curl -X POST http://localhost:5001/ -d "url=http://127.0.0.1:6000"
```

**Result**: The public-facing preview tool successfully fetched and 
returned the internal service's content, including its secret API key:
INTERNAL ADMIN PANEL - Secret API Key: sk_live_51H8xJ2KL9mN3pQ7r


**Impact**: This class of vulnerability was the root cause of the 2019 
Capital One breach, where SSRF was used to reach AWS's internal 
metadata service and steal cloud credentials. In this lab, a 
public-facing feature is shown to reach and leak data from an 
internal-only service that should be completely inaccessible from 
outside the server.

### Remediation
Added hostname resolution and validation to block requests to private, 
loopback, and link-local IP ranges before making any outbound request:
```python
def is_safe_url(url):
    parsed = urlparse(url)
    if parsed.scheme not in ("http", "https"):
        return False
    ip = socket.gethostbyname(parsed.hostname)
    ip_obj = ipaddress.ip_address(ip)
    if ip_obj.is_private or ip_obj.is_loopback or ip_obj.is_link_local or ip_obj.is_reserved:
        return False
    return True
```

### Verification
- Malicious request (`http://127.0.0.1:6000`) → correctly blocked: 
  *"Blocked: URL points to an internal, private, or disallowed address."*
- Legitimate request (`https://example.com`) → still functions normally, 
  confirming the fix does not break intended functionality

## Conclusion
Both vulnerabilities demonstrate a common theme: trusting user-supplied 
input (an ID, a URL) without validating that the request is actually 
authorized or safe. IDOR and SSRF are both consistently ranked among 
the most impactful real-world web vulnerabilities, precisely because 
they are easy to overlook during development — the code "works" for 
the intended use case, and the missing check isn't visible until 
someone deliberately tests for it.
