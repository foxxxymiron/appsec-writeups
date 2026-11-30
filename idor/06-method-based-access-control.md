# PortSwigger Lab: Method-based access control can be circumvented

## Lab Description
- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Practitioner
- **Objective:** Log in using the credentials `wiener:peter` and exploit the flawed access controls to promote yourself to become an administrator. The lab implements access controls based partly on the HTTP method of requests.

## Vulnerability Analysis
The application implements access controls that are partially based on the HTTP method used in requests. Specifically, the server checks whether a user has administrative privileges only for certain HTTP methods (e.g., `POST`), but fails to enforce the same checks for other methods (e.g., `GET`).

The root cause is that the authorization logic is tied to the request method rather than the user's actual role. An attacker can bypass the check by changing the HTTP method of the request (e.g., using `GET` instead of `POST`) while keeping the same administrative action parameters.

## Exploitation Steps
1. Logged in as `administrator:admin` and explored the admin panel. Identified the endpoint for promoting a user (e.g., `POST /admin-roles` with `username=wiener&action=upgrade`).
2. Logged out and logged in as `wiener:peter`.
3. Tried to send the promotion request as `wiener` using `POST`. The server rejected it with `401 Unauthorized` (or `403 Forbidden`).
4. Changed the HTTP method from `POST` to `GET` (e.g., `/admin-roles?username=wiener&action=upgrade`).
5. The server accepted the `GET` request and promoted `wiener` to administrator, bypassing the method-based access control.

## Evidence

### Admin Panel (Promotion Form)
![Admin Form](screenshots/09-method-admin-form.png)

### Bypass via GET Request
![Console Request](screenshots/10-method-console-request.png)

### Lab Solved
![Lab Solved](screenshots/11-method-lab-solved.png)

## Mitigation
To fix this vulnerability, the server must enforce authorization checks consistently across **all** HTTP methods. The role check must be based on the authenticated user's actual privileges (stored server-side), not on the request method.

### Fixed Code (Conceptual)
```python
@app.route('/admin-roles', methods=['GET', 'POST'])
def admin_roles():
    if 'username' not in session:
        return redirect(url_for('index'))
    
    # Check role from the database, regardless of HTTP method
    conn = get_db_connection()
    user = conn.execute('SELECT role FROM users WHERE username = ?', (session['username'],)).fetchone()
    conn.close()
    
    if not user or user['role'] != 'admin':
        return "Access denied", 403
    
    # Process the promotion
    target_user = request.values.get('username')
    action = request.values.get('action')
    if target_user and action == 'upgrade':
        conn = get_db_connection()
        conn.execute('UPDATE users SET role = ? WHERE username = ?', ('admin', target_user))
        conn.commit()
        conn.close()
        return "User promoted", 200
    
    return "Invalid request", 400
```

The key difference is that the authorization check is performed before any action, regardless of whether the request is `GET` or `POST`.