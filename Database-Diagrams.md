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
