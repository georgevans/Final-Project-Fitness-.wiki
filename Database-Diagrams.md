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

### Description (What change was and why it was made)

Added in new tables so that a user can have multiple exercises on one workout (for Bob's triathlon). We also added the following tables; UserGroups, TrainingGroups, Users, Goals, TimeGoals, WeightGoals, DistanceGoals, RaceLog, Races, Events, and Cardio.

The tables for TimeGoals, WeightGoals and DistanceGoals have been specifically added to meet user story #5 for Alice who wants to set a time goal for exercise and specific workouts.

This fixes the issue in the first database schema as well as adding in the capability for necessary features described in our user stories and the project specification.
