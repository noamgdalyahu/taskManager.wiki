# Login and Register

**URL:** `/login`

The only page you can open without signing in. Every other page redirects here until you have a session.

- **Sign in** with email and password.
- **Register** to create a new account.
- Sessions use JWT tokens. Passwords are stored as PBKDF2 hashes.

After signing in you land on [Projects](Projects), or go straight into your project if you only have one.
