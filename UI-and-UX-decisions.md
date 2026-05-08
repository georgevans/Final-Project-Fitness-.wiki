# Overview of design approach

The UI and UX of this system were designed with a user centred approach, where all interface and interaction decisions were driven by the needs of our 5 core persona's; Alice, Cody, Bob, Jed and Mike. These personas were chose as they represent a wide range of experience levels and goals (both need to be catered for in our system).

A key design goal was to ensure the system is accessible and intuitive for beginners, whilst still being able to support more advanced training and tracking requirements. This led to our focus being on simplicity and clarity, where users are only shown information relevant to the task they are performing. 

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

<img width="1847" height="57" alt="image" src="https://github.com/user-attachments/assets/77803f37-f651-43e1-bd52-c98bcc66f0a9" />

This design was chosen so that users don't need to learn different navigation structures.

## Rationale behind navigation simplicity

We chose a single navbar over a complex routing structure as it better suites non-technical and beginner users:
- **Alice (casual user)** - benefits from immediate access to logging 
- **Cody (Beginner user)** - avoids confusion caused by multi-layered navigation structures
- **Bob (Competitive athlete)** - needs fast switching between training, progress, and programme views
- **Jed (Personal Trainer)** - Needs fast access to client data and performance history without navigating through other features he won't use

## Home page as central dashboard
The home page was designed to be more of a hub than a static landing page. It shows a current training programme overview, list of logged workouts, search and filter functions for past workouts.

This supports users who need a quick snapshot of their training status.
- **Bob** benefits from quickly reviewing programme progress
- **Mike** can monitor training consistency 
- **Alice** can immediately see a overview of activity 
- **Jed** can quickly review a client workout history and performance data from the home page without needing to go digging through multiple screens and menus

## Workflow-based navigation

Instead of organising navigation purely around features, it was designed around workflows.
- Logging a workout -> add workout page
- Reviewing progress -> progress page
- Following training plans -> programmes page
- Checking overall activity -> Home page

## Summary

This approach ensures that users with very different needs, from casual tracking to structured athletic training, can access all key features easily.

# Layout and component design

The interface users a card-based layout to organise content into clear, separated sections. This allowed for easy addition of new components and features as well as allowing users to quickly identify relevant information without having to read a large quantity of text.

Some choices we made:
- Section for workouts with clear card for each workout instance
- Consistent spacing and alignment 
- Grouped form inputs to reduce chance of user error

### Users benefitted:
- **Alice and Cody** by making the UI easy to understand fast
- **Bob and Mike** by allowing quick navigation through data

# Workout logging interface

The workout logging interface is critical to this project and was therefore a key focus in the design of the UI. The goal was to minimise friction while supporting both simple and more complex data entry.

Key features:
- Separate flows for different workout types (cardio vs weight)
- Input fields for sets, reps and weights
- Step-by-step form layout

This reduces the cognitive load for beginners.

### Users benefited:
- **Cody** benefits from clear guidance and reduced confusion
- **Alice** can log simple workouts quickly
- **Mike and Bob** can input structured performance data

# Programme system UI

The programme system UI is another critical component of this project. It needed to provide both guided and custom training options to support users of varying experience levels.

Key features:
- Predefined programmes for beginners
- Clear week based structure for workouts
- Card-based display of programmes for easy selection, editing and removal

### Users benefited:
- **Cody** can follow structured plans without knowledge
- **Bob and Mike** can manage and follow structured training schedules

# Visual design choices

The system uses a dark theme by default with clear contrast and minimal colour usage to improve both the readability and focus of the site.

Decisions:
- Dark background to reduce eye strain
- Accent colours to highlight key actions
- Clean typography for readability and hierarchy
- Consistent use of colours reinforced by a default colour list in the main.css file:
```css
:root {
    --toasted-almond: #EA8C55;
    --rosy-copper: #C75146;
    --brick-red: #AD2E24;
    --dark-wine: #81171B;
    --black-cherry: #540804;
    --charcoal: #3B3738;

    --bg: #1a1517;
    --surface: #2a2224;
    --surface-raised: #332729;
    --text-primary: #f0e8e0;
    --text-secondary: #a89890;
    --border: rgba(234, 140, 85, 0.15);
}
```

These decisions were made as they benefit users like **Mike and Jed** who are likely to be using the site for extended periods (checking data and progress). The consistent colours and theme also benefit users like **Alice and Cody** who can better understand the function of buttons due to clear colouring (like delete buttons being red, accept being green etc)

## WCAG

Full WCAG checklist can be found in the WCAG Criteria Checklist page. All colour combinations used in system were checked against WCAG AA contrast requirements.

# Usability decisions

Usability was a massive priority for this system. Part of this was reduction in unnecessary interactions

Key decisions:
- Minimal steps required to complete core tasks
- Clear input fields and structured forms
- Consistent navigation across pages

### Users benefited:
- Fast interaction for **Alice**
- Reduced errors for **Cody**
- Efficient workflows for **Jed**

# Specific changes made during development and why they were made (both UI and UX)

Initial wireframes are documented separately - see UI wireframes page. The final system is the result of multiple iterations from these intial sketches. Particularly iterations of the home page layout and the flow of logging a workout.

### Enhanced "Add workout" button visual design

We found when testing with new users (those who had never seen the site before) that they struggled to figure out how to log a workout. It took close to a minute for some testers to even find the button. For that reason we decided to create a button that would be more eye catching whilst still fitting in with the style of the site.

The low visibility was primarily due to two things:
- The transparent background
- The location of the button

We decided to make two changes that would make the button easier to find. The button was redesigned to be green to make it more visually prominent as well as including another version of the add workout button to the home page when a new user first logs in.

**Design rationale:**
- Visual Hierarchy: The green colour immediately draws the user's eye to the primary action of the page, this cognitive load for users who are trying to quickly log a workout (Users like **Alice** and **Cody**)
- Position: For new users who simply wish to use the site to log basic training (**Alice**, **Cody** and **Bob**) the original location of the button (the navbar) may be difficult to find. Usually the home page displays the workouts logged, but in the case of a new user we want the logging of the first workout to be as seamless as possible so the add workout button is temporarily displayed in the middle of the page until the first workout is logged.
<img width="1416" height="287" alt="image" src="https://github.com/user-attachments/assets/87a10276-399a-4115-96d0-4cbe28638e59" />

**User alignment:**
- **Alice** benefits from the high contrast, easily identifiable button that speeds up her workflow
- **Cody** gains confidence from clear visual signposting
- **Bob** can quickly navigate to logging without searching for the button during time sensitive sessions

This change massively reduced the time for new users to log a workout and also helped with returning users in finding the button faster (as it was now accented)

### Programme to workout context preservation

When a user completes training programme day they are given the two choices:
- Quick complete a programme day - In this case the programme table is updated and ticked off their programme schedule
- Complete and log a day - The user can complete the full add workout form and their workout will become part of the home page, progress page and be linked to that programme.
In this case the the programme name is passed to the add workout form.

**UX rationale:**
- Reduce friction as users don't need to manually type or remember which programme they were following
- Context preservation maintains the mental model that the workout being logged is part of the programme day the user is completing
- Workflow efficiency improves. This particularly benefits users like **Bob** and **Mike** who follow structured plans and need to log workouts quickly without losing context

**Users benefitting:**
- **Cody** benefits from clear guidance to reduce confusion
- **Alice** can log simple workouts quickly
- **Mike** and **Bob** can input structured performance data

### Light mode
The default colour scheme of the site is predominantly blacks and greys. We realised that this could be an issue for visibility on old screens and dimly lit devices.

**UX rationale:**
- Improving visibility on dimly lit screens. Some users who visit the site may have issues with seeing the content due to their screens being outdated or broken. The light mode helps to mitigate these effects.
- By giving the user a choice we also introduce a level of customizability to the system
which more advanced users like **Mike** may benefit from

### Colour coded calendar
The calendar feature displays upcoming competitions, training programme days and past logged workouts using colours to differentiate between them. This improves readability when reviewing training schedules

**UX rationale:**
- Visual distinction means users can easily differentiate between the different item types which significantly speeds up information retrieval
- Pattern recognition due to the colour system allows users to identify training density as well as how far away they are from a competition
- Accessibility. The colours chosen with sufficient contrast to ensure users with visibility issues could still see the calendar.

**Persona alignment:**
- **Bob** benefits from immediately seeing competition dates relative to training plans, this makes preparation easier
- **Mike** can quickly assess training volume and consistency over time through visual pattern recognition
- **Alice** can see her workout streak or identify gaps without needing detailed analysis

### Navigation bar usability test

During our initial informal tests we found new users unfamiliar with the system, we found the navbar labels were not immediately clear in terms of where to find past workouts. The user navigated to Add workout when trying to find their workout history. In order to get around this we changed the home page to have section headers that clearly describe the function of the section. This directly benefits **Alice** and **Cody** as they are less likely to intuitively understand technical navigation labels. It also benefits **Jed** as he can quicker find client data without confusion.

# Evaluation of design against user needs

The system successfully addresses the needs of different personas:
- **Alice** can log workouts quickly and view simple summaries
- **Cody** benefits from guided programmes and clear structure
- **Bob** can follow structured training and track progress
- **Jed** can access performance data efficiently
- **Mike** can log detailed workouts and monitor progression

# Trade-offs and design limitations

To keep the system simple we had to make some design related trade offs:
- Reduced feature visibility to avoid overwhelming users
- Limited advanced configuration in favour of usability
- Flat navigation structure rather than hierarchical menus

While this improves beginner accessibility, it may limit flexibility for advanced users like Mike.

# Future improvements
- Adding a hamburger menu (for mobile users)
- Introducing a light mode
- More advanced analytics and visualisations
- Improved mobile responsiveness
- Drag-and-drop programme builder for easier customisation
- Integration of recovery data 
- Enhanced exercise guidance

These changes would improve support for both user types (advanced and beginner).