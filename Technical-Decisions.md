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

### Default path

In sprint 1 the focus is on alice (our casual user). We can assume that most people regularly accessing the site will have an account and expect to be logged in. During the development of sprint one however we want to focus on simple function before we add in features like user sessions and cookies. So for now we plan on just routing all traffic to the site to the /signup page:

```python
@app.get("/")
async def root():
    return RedirectResponse(url="/signup")
```

This allows us to later add in checks that could see if a user has an account then check if they are logged in, if they are then the site could load /home instead of /signup.

## Sprint 5 

"Competitive athletes can plan and track a structured multi-sport training programme"

### Decision - Dropping the 'Weights' table

#### What changed
- Weights table removed
- Difficulty moved to Exercise table
- ExerciseSet now references Exercise using ExerciseID
- Unit column removed from ExerciseSet 

#### Why changes were made
- Weights table didn't really do anything, it just stored the Difficulty attribute which is closer linked to a set than an entire weight based workout making the table useless
- Moving Difficulty means all exercise level data lives in one place which makes queries simple and makes the SQL a bit more readable (as what previously required two statements now only requires one, this also reduces server side load)

#### How this links to user stories
- **Mike (Advanced Lifter)** — "I can log sets (weight/reps) so that I can track performance"
- **Mike (Advanced Lifter)** — "I can view strength progression graphs so that I can analyse training"
- **Bob (Competitive Athlete)** — "I can log workouts and view progress so that I can analyse strengths and weaknesses"
- **Jed (Personal Trainer)** — "I can view a client's historical weight performance for a specific exercise"

## Sprint 3

"Competitive athletes can plan and track a structured multi-sport training programme"

### Decision 
**Hardcoding default workout programmes into site**:
```code
DEFAULT_PROGRAMMES = {
    "Triathlon Training Plan": [
        {"day": "Monday", "activity": "Rest", "type": "rest"},
        {"day": "Tuesday", "activity": "Open Water Swim", "type": "cardio"},
        {"day": "Wednesday", "activity": "Cycle", "type": "cardio"},
        {"day": "Thursday", "activity": "Run", "type": "cardio"},
        {"day": "Friday", "activity": "Rest", "type": "rest"},
        {"day": "Saturday", "activity": "Long Cycle", "type": "cardio"},
        {"day": "Sunday", "activity": "Long Run", "type": "cardio"},
    ],
    "5K Running Plan": [
        {"day": "Monday", "activity": "Rest", "type": "rest"},
        {"day": "Tuesday", "activity": "Easy Run", "type": "cardio"},
        {"day": "Wednesday", "activity": "Cross Train", "type": "cardio"},
        {"day": "Thursday", "activity": "Tempo Run", "type": "cardio"},
        {"day": "Friday", "activity": "Rest", "type": "rest"},
        {"day": "Saturday", "activity": "Long Run", "type": "cardio"},
        {"day": "Sunday", "activity": "Recovery Run", "type": "cardio"},
    ],
    "General Fitness Plan": [
        {"day": "Monday", "activity": "Strength Training", "type": "weights"},
        {"day": "Tuesday", "activity": "Cardio", "type": "cardio"},
        {"day": "Wednesday", "activity": "Rest", "type": "rest"},
        {"day": "Thursday", "activity": "Strength Training", "type": "weights"},
        {"day": "Friday", "activity": "Cardio", "type": "cardio"},
        {"day": "Saturday", "activity": "Active Recovery", "type": "cardio"},
        {"day": "Sunday", "activity": "Rest", "type": "rest"},
    ],
    "Strength Training Plan": [
        {"day": "Monday", "activity": "Upper Body", "type": "weights"},
        {"day": "Tuesday", "activity": "Lower Body", "type": "weights"},
        {"day": "Wednesday", "activity": "Rest", "type": "rest"},
        {"day": "Thursday", "activity": "Upper Body", "type": "weights"},
        {"day": "Friday", "activity": "Lower Body", "type": "weights"},
        {"day": "Saturday", "activity": "Full Body", "type": "weights"},
        {"day": "Sunday", "activity": "Rest", "type": "rest"},
    ]
}
```

#### What changed
- Default workout programmes defined as static array within code
- Programmes are loaded directly from app rather than database
- No database tables required

#### Why changes were made
- Removes dependency on database
- Reduces the system complexity during development
- Improves performance by avoiding unnecessary queries
- Allows faster iteration during early deployment 

#### How this links to user stories
- **Cody (Beginner gym user)** - "I can follow a clear workout programme so that I know what exercises to do"
- **Alice (Casual fitness user)** - "I can quickly start logging workouts without complex setup"
- **Bob (Competitive athlete)** - "I can follow a structured training plan so that I can train consistently across multiple sports"

### Decision 
**Supporting Both Default and Custom Programme Creation**:

#### What changed
- Added support for two programme creation paths
- Users can select a predefined plan or create their own weekly schedule
- Backend handles both flows using a single endpoint with conditional logic

#### Why changes were made
- Provides flexibility 
- Reduces friction for new users by allowing use of structured plans
- Supports more advanced users who require control over their training schedule
- Ensures consistent data structure regardless of how programme is created

#### How this links to user stories
- **Cody (Beginner Gym User)** — "I can follow a clear workout programme so that I know what exercises to do"
- **Alice (Casual Fitness User)** — "I can quickly start using the app without complex setup"
- **Bob (Competitive Athlete)** — "I can create structured multi-sport training plans so that I can train effectively"
- **Mike (Advanced Lifter)** — "I can create custom workout programmes so that I can optimise my training"