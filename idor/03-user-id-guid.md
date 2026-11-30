# PortSwigger Lab: User ID controlled by request parameter, with unpredictable user IDs

## Lab Description
- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Apprentice
- **Objective:** Find the GUID for `carlos`, then submit his API key as the solution. The lab has a horizontal privilege escalation vulnerability on the user account page but identifies users with GUIDs.

## Vulnerability Analysis
The application is vulnerable to horizontal privilege escalation (IDOR) on the user account page. The page determines which user's data to display based on a client-controlled parameter (`id`) in the URL, which contains a GUID.

The root cause is that the server does not verify that the requested user ID belongs to the authenticated session user. Although GUIDs are unpredictable, the application leaks them in public areas (e.g., blog posts or comments). Once the GUID for `carlos` is obtained, any authenticated user can change the `id` parameter to that GUID and access his account details, including the API key.

## Exploitation Steps
1. Logged in to the application using the provided credentials (`wiener:peter`) and navigated to the account page.
2. Observed the URL contained a GUID parameter (e.g., `/my-account?id=<wiener_guid>`).
3. Searched the application (e.g., blog posts) for activity by `carlos` and extracted his GUID from the page source or links.
4. Modified the `id` parameter to `carlos`'s GUID.
5. The server returned `carlos`'s account page, including the API key.
6. Submitted the API key to solve the lab.

## Evidence

### Lab Solved
![Lab Solved](screenshots/04-idor-guid-solved.png)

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

The key difference is that the server always retrieves the data for the session user, ignoring any `id` parameter supplied by the client. This prevents horizontal privilege escalation, even if GUIDs are leaked elsewhere.