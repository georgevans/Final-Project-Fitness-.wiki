# Testing plan and Tests

This document shows a few tests from out testing and how they link to user stories and personas.

It's critical in web testing to consider your users which is why all our tests were designed with our personas in mind.

## Testing

### Signup 

```python 
def test_signup_post_redirects_on_success():
    response = client.post("/signup", data={
        "username": "testuser",
        "email": "email@testemail.com",
        "password": "ValidPassword91!",
        "confirmPassword": "ValidPassword91!"
    }, follow_redirects=False)

    assert response.status_code == 303
```

#### Justification:
This test makes sure that a user can actually create an account and is redirected correctly. It ensure the onboarding process works well which is critical to UX. 

#### Personas:
- Cody - Needs smooth and simple onboarding to start using the site
- Alice - Expects quick frictionless access 

### Add workout

```python
def test_add_workout_page_returns_200(logged_in_client):
    client, _ = logged_in_client
    response = client.get("/add-workout")
    assert response.status_code == 200
```

def test_add_workout_post_missing_workout_name_returns_422(logged_in_client):
    client, _ = logged_in_client

    response = client.post("/add-workout", data={
        "workoutType_1": "cardio",
        "exerciseName_1": "Running",
        "duration_1": "30",
        "distance_1": "5",
        "calories_1": "300"
    }, follow_redirects=False)

    assert response.status_code == 422
```

#### Justification: 
This ensure that authenticated users can access the workout logging page. The main function of the site is to log workouts meaning validating that this works is critical.

#### Personas:
- Alice - needs quick access to log simple workouts
- Cody - relies on easy access to track sessions

### Workout validation test

```python
def test_add_workout_post_missing_workout_name_returns_422(logged_in_client):
    client, _ = logged_in_client

    response = client.post("/add-workout", data={
        "workoutType_1": "cardio",
        "exerciseName_1": "Running",
        "duration_1": "30",
        "distance_1": "5",
        "calories_1": "300"
    }, follow_redirects=False)

    assert response.status_code == 422
```

#### Justification
This test was made to protect the system from storing incomplete data. This stops error passing on issues in calculations later.

#### Personas:
- Mike - Depends on accurate data for performance analysis
- Jed - Requires constant and correct data for managing clients

### Competition display test

```python
@pytest.mark.parametrize("race, date, description", [
    ("Park Run", "2026-06-01", "Local race"),
    ("City Marathon", "2026-10-01", "Big event"),
    ("Swim Race", "2026-08-15", ""),
])
def test_upcoming_competitions_display_in_table(loggedInClient, race, date, description):
    client, username = loggedInClient

    conn = get_connection()
    cursor = conn.cursor()
    cursor.execute('SELECT "UserID" FROM "Users" WHERE "Username" = %s', (username,))
    userId = cursor.fetchone()[0]

    cursor.execute('''
        INSERT INTO "Competitions" ("Race", "CompetitionType", "Distance", "Date", "Description", "UserID", "Completed")
        VALUES (%s, %s, %s, %s, %s, %s, %s)
    ''', (race, "Run", 5, date, description, userId, False))

    conn.commit()
    cursor.close()
    conn.close()

    response = client.get("/competitions")

    assert response.status_code == 200
    assert race in response.text
    assert date in response.text
    assert description in response.text
    assert "Complete" in response.text
```

#### Justification
The competitions feature is important for 2 of our personas and therefore ensuring the information stored displays correctly is really important. This test also tests the full flow of competitions from data storage to retrieval then displaying it.

#### Persona:
- Bob - neds to view upcoming events to plain training
- Mike - May use competitions to plan training

### Workout validation test

```python
def test_personal_bests_shows_best_time(logged_in_client):
    client, username = logged_in_client
    conn = get_connection()
    cursor = conn.cursor()

    cursor.execute('SELECT "UserID" FROM "Users" WHERE "Username" = %s', (username,))
    userId = cursor.fetchone()[0]

    cursor.execute('''
        INSERT INTO "Competitions" ("Race", "CompetitionType", "Distance", "Date", "Description", "UserID", "Completed", "ResultTime")
        VALUES (%s, %s, %s, %s, %s, %s, %s, %s)
    ''', ("5K Run", "Run", 5, "2026-04-01", "", userId, True, 23))

    cursor.execute('''
        INSERT INTO "Competitions" ("Race", "CompetitionType", "Distance", "Date", "Description", "UserID", "Completed", "ResultTime")
        VALUES (%s, %s, %s, %s, %s, %s, %s, %s)
    ''', ("10K Run", "Run", 10, "2026-04-15", "", userId, True, 45.0))

    conn.commit()
    cursor.close()
    conn.close()

    response = client.get("/competitions")

    assert "PERSONAL BEST" in response.text
    assert "TIME(MINS)" in response.text
    assert "5K Run" in response.text
    assert "23" in response.text
    assert "45" in response.text
```

#### Justification
Incomplete data poses a real threat to our system as it could corrupt our pace calculations and predictive analysis. Our tests stops that error passing on by testing for missing values (in this case its name)

#### Personas:
- Mike - Depends on accurate data for performance analysis (and the in-built predictive analysis)
- Jed - Requires constant and correct data for managing clients