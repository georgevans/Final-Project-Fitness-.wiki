# Technical Decisions

This page just briefly explains certain design choices in the codebase and why they were made in relation to user stories and personas.

## Sprint 1

### Sign up form 

This form directly supports our first sprint goal as it allows users to sign up which is a large part of the sprint. For alice the form is intentionally minimal - just a username, email and password field - which aligns with her need for a low friction and simple experience. For Bob and Jed, having an account system is a prerequisite for any of their more advanced features like visualisations, triathlon training and monitoring clients. 

```html
<html>
    <head>
        <title>Sign Up</title>
    </head>
    <body>
        <div>
            <h1>Sign Up</h1>
            <form action="/signup" method="post">
                <label>Username</label><br>
                <input type="text" id="username" name="username" placeholder="Enter username" required><br><br>

                <label>Email</label><br>
                <input type="email" id="email" name="email" placeholder="Enter email" required><br><br>

                <label>Password</label><br>
                <input type="password" id="password" name="password" placeholder="Enter password" required><br><br>

                <label>Confirm Password</label><br>
                <input type="password" id="confirmPassword" name="confirmPassword" placeholder="Confirm password" required><br><br>

                <button type="submit">Sign Up</button>
            </form>
            <p>Already have an account? <a href="/login">Log in</a></p>
        </div>
    </body>
</html>
```