## SQL Injection — Authentication Bypass (Admin Account Takeover)

**Severity**: Critical
**Location**: `POST /rest/user/login`
**Category**: OWASP Top 10 — A03:2021 Injection

**Description**:
The login endpoint fails to sanitize user input before constructing its 
backend SQL query. Submitting a crafted payload in the email field allows 
an attacker to alter the query's logic and bypass authentication entirely, 
without knowing any valid credentials.

**Payload used**:
```json
{
  "email": "' OR 1=1--",
  "password": "test"
}
```

**Evidence**:
The request returned `HTTP/1.1 200 OK` with a valid authentication token 
and successfully authenticated as the first user in the database — the 
administrator account:
"umail": "admin@juice-sh.op"

**Impact**:
This is a complete authentication bypass. Since the injected condition 
(`1=1`) is always true, the query returns the first matching user record 
regardless of the password supplied — in this case, granting full admin 
access. An attacker gains complete control of the admin account, 
including access to all administrative functions, user data, and 
potentially the ability to modify application data or configuration.

**Remediation**:
- Use parameterized queries / prepared statements for all database 
  interactions — never concatenate user input directly into SQL queries
- Implement an ORM (e.g. Sequelize, TypeORM) with built-in query 
  parameterization if not already in use
- Apply input validation and sanitization as a defense-in-depth measure
- Enforce account lockout / rate limiting on repeated failed login 
  attempts to slow down brute-force and injection attempts
- Conduct regular code review and static analysis (SAST) to catch 
  unsanitized query construction
