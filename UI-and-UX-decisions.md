# Overview of design approach

The UI and UX of this system were designed with a user centred approach, where all interface and interaction decisions were driven by the needs of our 5 core persona's; Alice, Cody, Bob, Jed and Mike. These personas were chose as they represent a wide range of experience levels and goals (both need to be catered for in our system).

A key design goal was to ensure the system is accessible and intuitive for begineers, whilst still being able to support more advanced training and tracking requirements. This led to our focus being on simplicity and clarity, where users are only shown information relevant to the task they are performing. 

An example of this is for casual users such as Alice who require quick frictionless workout logging and easy-to-understand summaries of activity. Users like Bob and Mike require structured training plans, performance tracking and more detailed data input. The UI therefore prioritises workflows that scale in complexity depending on a user's intent. One example of this can be seen with the programmes feature, where in a programme is only added to the home screen if a user has set one up. This makes the UI simpler for users like Alice, whilst still offering the extra functionality associated with a structured training plan for users like Bob and Mike.

The system was also designed with mobile users in mind. As someone like Alice is more likely to use this system on her mobile device we kept in mind users who would be viewing the page on a smaller, vertical browser and thus made sure to use responsive font and window sizes to keep the site functional for those casual users who use the site on mobile versus a PC or laptop.

The site prioritises:
- Ease of use for beginners (Cody, Alice)
- Structured planning for athletes (Bob)
- Efficiency and clarity for advanced users (Mike, Jed)

# Key user requirements (relating to UI and UX)

The system was designed around 5 personas, each represents a different level of fitness experience, motivation and interaction style. The UI and UX decisions were influenced by extracting core requirements from these personas and applying them to our interface. 

## Alice - Casual fitness user

**Key UI requirements:**
- Fast and simple workout logging with minimal inputs
- Clear and readable summaries of weekly/monthly activity
- Avoidance of complex data or technical terminology
- Immediate feedback on progress and consistency

**Priorities**:
- Speed
- Clarity
- Low cognitive load

## Cody - Beginner gym user

**Key UI requirements:**
- Suggested workout programmes to reduce decision making
- Clear instructions for exercises (sets, reps, weights)
- Simple logging interface with minimal complexity
- Protection from overwhelming or overly technical features

**Priorities:**
- Guided workflows
- Structured input forms

## Bob - Competitive athelete

**Key UI requirements:**
- Ability to follow and manage structured training programmes
- Clear seperation of different activity types
- Visibility of training consistency and progress over time
- Efficient logging to reduce time spent on data entry

**Priorities:**
- fast navigation interface
- data focus

# Mike - Advanced lifter

**Key UI requirements:**
- Ability to create and customise workout programmes
- Logging of sets including weight and reps
- Tracking of performance progression over time
- Access to detailed training data

**Priorities:**
- detailed data entry
- clear analytical clarity

# Navigation design decisions

The goal of the UI was clarity, speed of access and low cognitive load, ensuring users can reach core functions quickly without unnecessary complexity that would discourage users like Alice and Cody.

## Consistent Global Navigation

A fixed nav bar is used on all pages to provide direct access to the system core features:
- Home
- Add workout
- Programmes
- Competitions
- Progress 
- Guides
- Settings
- Logout

This design was chosen so that users don't need to learn different navigation structures.

## Rationale behind navigation simplicity

We chose a single navbar over a complex routing structure as it better suites non-technical and beginner users:
- **Alice (casual user)** - benefits from immediate access to logging 
- **Cody (Beginner user)** - avoids confusion caused by multi-layered navigation structures
- **Bob (Competitive athlete)** - needs fast switching between training, progress, and programme views

## Home page as central dashboard
The home page was designed to be more of a hub than a static landing page. It shows a current training programme overview, list of logged workouts, search and filter functions for past workouts.

This supports users who need a quick snapshot of their training status.
- **Bob** benefits from quickly reviewing programme progress
- **Mike** can monitor training consistency 
- **Alice** can immediately see a overview of activity 

## Workflow-based navigation

Instead of organising navigation purely around features, it was designed around workflows.
- Logging a workout -> add workout page
- Reviewing progress -> progress page
- Following training plans -> programmes page
- Checking overall activity -> Home page

## Trade-offs and design limitations

Simplified navigation improves the usability, it introduces several trade-offs:
- All features are presented on the navbar which may become slightly crowded as the system scales
- Advanced grouping 
- Users must rely on page familiarity rather than structured menus for discovery 

## Summary

This approach ensures that users with very different needs, from casual tracking to structured athletic training, can access all key features easily.

# Layout and component design

The interface users a card-based layout to organise content into clear, visually seperated sections

# Workout logging interface

# Programme system UI

# Visual design choices

# Usability decisions

# Trade-offs and limitations

# Evaluation of design against user needs

# Future improvements

Adding a hamburger menu (for mobile users)