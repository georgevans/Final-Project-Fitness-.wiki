# Technical Decisions

This page just briefly explains certain design choices in the codebase and why they were made in relation to user stories and personas.

## Sprint 1

### Adding exercises

```Kotlin
get("/add-workout") { 
 call.respondHtml {
  head {
   title { +"Add Workout"}
  }
  body {
   div {
    h1 { +"Add Workout" }
    input {
     type = InputType.text
     placeholder = "Workout Name"
    }
    a(href="/add-workout/1/add-exercise/1") { +"Add Exercise to workout"} 
   }
  }
 }
}
```
The a tag line (whilst not complete) gives room for adding multiple exercise types to a workout. We did not directly implement this yet as in sprint 1 we are just focused on casual users like Sarah who will only need to log casual exercise of one type (hence the 1 used as a placeholder for what will eventually replaced by a workout_id and a exercise_id respectfully). By adding in these placeholder we can develop the basic function of adding a workout before implementing more complex features (like multi-exercise workouts).

### Adding sets to weight exercises

```Kotlin
input { type = InputType.number; placeholder = "Reps per set" }
```

This "reps per set" option has been implemented temporarily over the end goal (which is to have a + button to add a unique rep count and weight per set which will require adding an additional form. This added complexity isn't relevant to the sprint 1 (which focuses on just logging activity and seeing results) so we have decided to abstract it for now and just have a "reps per set" option and assume the same weight for each set. 

```Kotlin
get("/add-workout/{workout_id}/add-exercise/{exercise_id}") 
```

The above line shows how we plan on using this id and exercise id later. By using 1 as a placeholder we can ensure we stay focused on just the first sprint goal.