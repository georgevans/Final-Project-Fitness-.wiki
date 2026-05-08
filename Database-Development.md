# Database Diagrams
This page discusses the database scheme for our tracker. It includes the iterations of our designs and the reasons for changes between iterations/

## First iteration

### Image

<img width="800" height="742" alt="image" src="https://github.com/user-attachments/assets/791b71c2-4686-4f8d-906c-1882873d785f" />

### Description

This database allows users to make an account and log a basic workout of one type (cardio or weights). 

### Issue

If a user wanted to log multiple types of exercise in one workout (such as Bob training for a triathlon) then this would not work as one workout type can be associated with only one workout. To change this we need another table.

## Second iteration

### Image

<img width="1707" height="1451" alt="image" src="https://github.com/user-attachments/assets/764d1923-6ee6-47b4-b63b-cbedec5c89c6" />

### Description (What change was made and why)

Added in new tables so that a user can have multiple exercises on one workout (for Bob's triathlon). We also added the following tables; UserGroups, TrainingGroups, Users, Goals, TimeGoals, WeightGoals, DistanceGoals, RaceLog, Races, Events, and Cardio.

The tables for TimeGoals, WeightGoals and DistanceGoals have been specifically added to meet user story #5 for Alice who wants to set a time goal for exercise and specific workouts.

This fixes the issue in the first database schema as well as adding in the capability for necessary features described in our user stories and the project specification.

## Third iteration

### Description (What change was made and why)

#### New tables
**Programme**
- Stores named training programme belonging to a specific user
- Includes a start and end date so system knows when programme is supposed to end
- Includes an optional entry for a target event, this could be a user's end goal (like a triathlon for Bob)
- Links to Users via the UserID attribute with a cascading delete feature so that any time a user is removed from Users all their associated programmes are removed

**ProgrammeDay**
- Stores the weekly schedule for a given programme
- Each row records the planned activity name, type, optional notes and whether it has been completed
- Links to Programme via ProgrammeID with cascading delete (for the same reason as the Programme table)

#### Why changes made
- Existing schema only supported ad-hoc workout loggin
- Without these tables it was not possible to show a user what they should be doing on a given day and did not allow a user to log their activity in relation to a programme.

#### How this fits the Sprint goal
The sprint goal for this iteration is *"Competitive athletes can plan and track a structured multi-sport training programme"*. 

These two tables are the entire data foundation for that goal:
- **Bob** - Bob is training for a triathlon and needs a structured plan covering swimming, cylcing and running across the week. There is even a default option available for him and the option to make his own custom programme.
- **Alice** - Alice (a more casual user) can benefit from default plans like "General Fitness" without needing the knowledge to build her own plan. This makes the feature accessible to more casual/less experienced users.
- **Mike** - Mike is a more advanced lifter and can create his own custom programme with whatever focus he wants, allowing him to use his own expertise to develop a plan that suits him. He can also try out the default workouts to see what suits him.

#### Future
This new schema also allows us to develop programme sharing, where a user can share their programme to others. This could feature things like favouriting programmes and maybe even social features such as liking others programmes and maybe even comments.

## Fourth Iteration

### Description

**New table: Settings**

Sql:
```sql
CREATE TABLE "Settings" ( 
SettingsID SERIAL PRIMARY KEY, 
"UserID" INT NOT NULL, 
WeightUnit VARCHAR(5) NOT NULL DEFAULT 'kg', 
DistanceUnit VARCHAR(5) NOT NULL DEFAULT 'km', 
CreatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP, 
UpdatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP, 

CONSTRAINT fk_settings_user 
FOREIGN KEY ("UserID") 
REFERENCES "Users"("UserID") ON DELETE CASCADE 
);
```

This table introduces user-level configuration that control how data is displayed across the application

It stores:
- Prefered measurement units for weight and distance
- Timestamps for creation and last update
- A direct relationship to the user via userId

Each user has one settings record each, allowing personalisation of workout data without altering stored workout history

This table includes:
- Foreign key relationship to users
- Cascading delete so settings are removed automatically if user account is deleted

### Why changes were made

Before this, all users used fixed units, regardless of preference or background.

This created issues:
- Competitive athletes needing consistent performance metrics across sports may face confusion
- Casual users wanting familiar units
- Advanced users requiring consistency for analysis across datasets
- No flexibility for future expansion 

The settings table resolves this by separating user preference data from core workout data, this allows the system to remain consistent while still being personalised.

### How this fits goals
- **Alice** - Improves usability by allowing simple, readable workout summaries without technical measurement friction
- **Bob** - Supports multi-sport clarity by allowing appropriate unit representation across different training types
- **Mike** - Enables more accurate analysis and consistency in strength tracking and progression modelling
- **Cody** - Reduces complexity during onboarding by allowing simplified or default unit settings
- **Jed** - Ensures client data is displayed consistently during sessions, improving communication and adjustments

One other change that was made during the implementation of the settings page was the addition of the WeightUnit and DistanceUnit columns in the ExerciseSet and Cardio tables. This was required so that users like **Alice** (casual users) dont have to convert the weights from pounds to kilograms or distances from miles to kilometre, thus making the system better suited to those users by removing the cognitive load associated with calculating unit conversions.

## Fifth iteration

### Description (What change was made)

In this iteration we added two new tables "Programme" and "ProgrammeDay". Programme stores any training programmes a user has created or subscribed to. It includes a name, start and end date, and an optional target event. The ProgrammeDay table stores the logged activity for any given day on a training programme, whether the user completed it and any optional notes.  ProgrammeDay is linked to the Programme table via ProgrammeID as a foreign key, and ProgrammeDay is linked to Workout using WorkoutID.

### Why this change was made
- The current schema only supported adding workouts when needed with no planned schedule. This does not meet the needs of users like **Bob** and **Mike**.
- Without these tables there was no way of letting users know what they should be doing on a given day. It also meant they could not log the completion of a day which undermined the purpose of the Programmes feature.
- The completed field and ProgrammeDay table allow both simple logging as just "completed" or (by linking a ProgrammeDay entry to the workout table) we can log workout details for completing a programme day which massively improved the UX of the site as it is now much easier to see how workouts link to programmes.

### How this fit user stories
- **Bob** - "As a competitive athlete, I can create a multi-sport training programme so that I can prepare for events". This table is necessary for this user story to be met. It allows Bob to plan swimming, cycling and running sessions across a structured weekly schedule as well as logging his target event (Triathlon)
- **Mike** - "As an advanced lifter, I can create and customise workout programmes so that they can match my goals". Mike can create a custom programme using his own knowledge with a weights focus is desired.
- **Cody** - "As a beginner user I can view simple workout plans so that I am now overwhelmed". The default programme options provided give cody a ready made schedule without needing any knowledge.

## Sixth Iteration

### Description (What changed)

Added a "Competitions" table which stores details of races and events a user has entered or completed. Each record includes a CompetitionID, UserID, Race (name of event), Description (optional), Completed (boolean), ResultTime, CompetitionType (run, cycle etc) and Distance.

### Why this change was made
- Currently there is no existing way for users to record upcoming races or log their results after completing them
- The completed and result time fields allow the tracking of both planned and finished events in one place
- CompetitionType and Distance allow the table to support many different event types without needing separate tables per sport

### How this fits user stories and personas
- **Bob** - "As a competitive athlete, I can log workouts and view progress so that I can analyse strengths and weaknesses". This gives Bob the ability to record his upcoming triathlon, then log his results time once completed to track and improve
- **Mike** - "As an advanced lifter, I can compare past and recent sessions so that I can identify trends". Mike can use competition results to benchmark his performance over time.

# To add
- ProgrammeDay table change (adding column for WorkoutID so that advanced users can log details for programme day entries)