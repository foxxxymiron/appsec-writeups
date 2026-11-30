# PortSwigger Lab: User ID controlled by request parameter

## Lab Description
- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Apprentice
- **Objective:** Obtain the API key for the user `carlos` and submit it as the solution. The lab has a horizontal privilege escalation vulnerability on the user account page.

## Vulnerability Analysis
The application is vulnerable to a horizontal privilege escalation (IDOR) on the user account page. The page determines which user's data to display based on a client-controlled parameter (`id`) in the URL.

The root cause is that the server does not verify that the requested user ID belongs to the authenticated session user. Any authenticated user can change the `id` parameter in the URL to another user's ID and access their account details, including the API key.

## Exploitation Steps
1. Logged in to the application using the provided credentials (`wiener:peter`) and navigated to the account page.
2. Observed the URL contained a user ID parameter (e.g., `/my-account?id=wiener`).
3. Modified the `id` parameter to target the user `carlos` (e.g., `/my-account?id=carlos`).
4. The server returned `carlos`'s account page, including the API key.
5. Submitted the API key to solve the lab.

## Evidence

### Lab Solved
![Lab Solved](screenshots/03-idor-classic-solved.png)

## Mitigation
To fix this vulnerability, the server must not rely on client-supplied parameters to determine which user's data to display. The user ID should be derived from the authenticated session, not from a request parameter.

### Fixed Code (Conceptual)
```python
@app.route('/my-account')
def my_account():
    if 'username' not in session:
        return redirect(url_for('index'))
    
    conn = get_db_connection()
    user = conn.execute('SELECT * FROM users WHERE username = ?', (session['username'],)).fetchone()
    conn.close()
    
    return render_template('account.html', user=user)
```

The key difference is that the server always retrieves the data for the session user, ignoring any `id` parameter supplied by the client. This prevents horizontal privilege escalation.