REST API with JWT Authentication.

Authentication
Register a new user: POST /api/auth/register
Login to get token: POST /api/auth/login
Use the token in the Authorization header: Bearer <token>
Roles
USER: Can access user endpoints
ADMIN: Can access all endpoints including admin
