# Parameterised SQL (SQL injection prevention)
- All database queries use ```%s``` placeholders meaning user input is never directly read into the query strings
- This prevents a SQL injection attack where a malicious actor could manipulate entries to access or destroy data

# Password Security
- Passwords are hashed using bcrypt before being stored - the plain text password is never written to the database at any point
- Bcrypt automatically handles salting which means that identical passwords will produce a different hash
- At login, bcrypt uses chechpw to verify that the password against the hash without decrypting the hash
- Password complexity requirements are also enforced on signup (min 8 chars, uppercase, number and special character)


# Session-based user scoping
- The logged in user's UserID is never passed through the URL or form. It is always read from the server-side session
- This was done to prevent a malicious actor from manipulating a URL parameter to access another user's data
- For example: a user could swap the URL from /workouts?userId=2 to /workouts?userId=3 to access user 3's information.

# Database scoping by UserID
- Every query that retrieves user data filters by UserID from the session 
- This means even if a user somehow accessed a route they shouldn't they would only be able to ever see their own data

# XSS protections
- User supplied data is not rendered directly as raw HTML. FastAPI has response handling that escapes content before display
- Error messages display pre-defined strings rather than raw user input, preventing reflected XSS.

# Input validation
- All form inputs are validated server side before interacting with the database
- Numeric fields are handled in try and except fields to prevent type errors crashing the site
- Empty and whitespace-only strings are rejected using .strip checks
- Password complexity is also enforced with regex checks before hashing or interacting with the database

# Authentication guards
- Every route checks if ```"userId" not in request.session``` before processing a request
- This means unauthenticated users are redirected to login with an error messaging explaining why to avoid confusion
- This also ensures no data is ever returned to an unauthenticated user regardless of the  route they are trying to access

# Development security
- We used .env files to secure our SECRET_KEY and DATABASE_URL. 
- Having both hard coded in would be a major security risk as the database key could be leaked through the github repo.
- Using a .env file that is referenced in the .gitignore file hides these secret values.