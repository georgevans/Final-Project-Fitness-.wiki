# Meeting notes

## Product owner Meeting 1
Date: 02/03/26

Location: Bragg 2.07

Meeting Purpose: 
* In this first meeting we discussed expectations of the project with our product owner.

Attendance: 4/4 team members 
* George Evans
* Matthew Ebanks
* Sarah Rehman
* Haoyang Yuan


Issues Covered:
- The database schema we initially designed. We will use the feedback to inform our decisions relating to the database schema. 
- Expectations of the UI. We are at the stage where we need to look at creating some UI wireframes for our first few sprint goals so we made sure to get information on expectations of the UI which will help in informing our design decisions later.


Responsibilites from Decisions:
- Decision: 
- Who's Responsible:
- Action to be taken:
- Updates(from previous meeting):

Unresolved issues: none 



## Team Meeting 2
Date: 10/03/26

Location: Laidlaw Library

Meeting Purpose: 
* In this meeting, we spoke a bit more about starting the code for our project. 
* We also began dividing the project into sub tasks.

Attendance: 3/4 team members 
* George Evans
* Matthew Ebanks
* Sarah Rehman

Issues Covered:
* Decided on using python as this was the language everyone was most confident in 
* Divided project brief into sub-tasks based on pages from UI framework
* Choose to start with sprint goal #1 which is allowing a user to login/signup. This is because it seemed like a good place to begin with, as it's the first encounter for a user on the website.
* Decided to have a short survey after the sign up page which will ask a user about what activity they are interested in and physical fitness level in order to tailor the website towards their interest/level. 
* Planned to use Kanban board to keep track of which tasks need doing, which tasks are in the process of being done and which tasks are done. This way all team members can actively see what is being done to avoid any confusion and improve tea effectiveness 
* We will use comments/edits on each task on board to summarise what we have done to improve documentation and clarification to team 



## Team Meeting 3
Date: 16/03/26

Location: Bragg 2.07

Meeting Purpose: 
* In this meeting, we discussed development tools and frameworks.  
* Caught up on the work we had done the previous week.

Attendance: 3/4 team members 
* George Evans
* Matthew Ebanks
* Sarah Rehman

Issues Covered:
* Discussed different frameworks and decided on react, however after the meeting we realised react may not be the best choose as it meant re-doing a lot of back end work that had already been completed. This was decided as a team to be the best decision gong forward. 
* Focussed on doing more sprint goals covering all the features we wanted for our website. This meant adding more user stories and goals as the project progressed. 



## Team Meeting 4
Date: 23/03/26

Location: Bragg 2.07

Meeting Purpose: 
* In this meeting, we got up to date on previous tasks. 
* Each member also assigned a task for themselves to work on as we are approaching end of semester 2. 

Attendance: 4/4 team members 
* George Evans
* Matthew Ebanks
* Sarah Rehman
* Haoyang Yuan


Issues Covered:
* Each member assigned themselves a sprint goal to work with. The idea is to use that sprint goal and develop it into a working function on our website, for example if a sprint goal is a user is successfully able to login/signup, then the team member will work on a login or home page for the website. 
* We chose Neon as our database provider because it supports branching, which mirrors our Git workflow. Each developer creates a matching Neon branch when working on a feature, meaning any database schema changes or test data are isolated to that branch and cannot affect the main production database. This prevents breaking changes from reaching other team members and keeps the main database stable throughout development.



## (Team) Meeting 5 
Date: 24/04/26 - during Spring break 

Location: Brotherton Library

Meeting Purpose: 
* This was a relatively short meeting since it was during Easter break, main purpose was fixing minor errors and getting a second opinion/review. 

Attendance: 2/4 
* Matthew Ebanks
* Sarah Rehman

Issues Covered:
* Main issue was changes for a specific branch were getting overwritten 
* Found the cause of problem was due to not creating a new pull request and merging to main 
* Resolved the problem by writing the changes again, saving, creating pull request and merging to main once approved



## Team Meeting 6
Date: 27/04/26

Location: Bragg 2.07

Meeting Purpose: 
* This was the first meeting after Easter so main purpose was updating team on progress.
* Started breaking down ideas for demo and presenting.
* Talked about adding a few more pages to website to relate further with user stories

Attendance: 3/4
* George Evans
* Matthew Ebanks
* Sarah Rehman

Issues Covered: 
* Updated teammates on progress and pulled changes from main to see an overview of the work we currently have
* Decided to add a few more pages and work on minor changed to existing pages to relate more with user stories and our expectations
* Roughly talked about presenting for the final demonstration- decided to present each section of the website as our users and explain from their point of view. This way we will try to cover all aspects of website and relate them back to user experience and different scenarios 

##Team Meetings 7-12
Dates: 29/04/26 - 8/05/26

Locations: Bragg 2.07, Laidlaw Library, Brotherton Library

Meeting Purpose: 
* In the final 2 weeks, we met frequently to discuss final ideas, polish already done features and prep for demonstration and other required submissions such as poster.

Attendance: 3/4
* George Evans
* Matthew Ebanks
* Sarah Rehman

Issues Covered: 
* Reviewed completed features and identified areas for improvement
* Discussed additional features to implement before the deadline
* Agreed on which team members would take ownership of remaining features
* Reviewed open issues on the GitHub project board and prioritised remaining work
* Discussed ensuring consistent navbar links across all pages
* Worked collaboratively on the project poster using a shared link
* Discussed poster layout, colour scheme, key features and target users
* Began demo preparation and agreed on order of features to demonstrate
* Referenced personas and job stories for the demo
* Reviewed the final system to ensure all pages were working with no bugs
* Confirmed all pull requests were merged and main branch was clean



## Retrospective Notes 

**Sprint 1 Retrospective**
Date: Week 4-5 (March 2026)
Facilitator: Rotating team member
Format: Start/Stop/Continue

What went well:
* Core features were built and working including signup, add workout and some of the home page
* Team communicated regularly and assigned tasks clearly
* GitHub project board was used to track user stories

What didn't work:
* Team members were initially committing directly to main instead of using feature branches
* This caused merge conflicts when multiple people edited the same files
* Some team members did not have their .env file set up causing database connection issues locally

What will we START doing:
* Always create a feature branch before starting any new work
* Create a matching Neon branch for every feature branch

What will we STOP doing:
* Committing directly to main
* Making large changes without communicating with the team first

What will we CONTINUE doing:
* Weekly team meetings
* Assigning issues on the GitHub project board before starting work

Big issues identified:
* Merge conflicts due to lack of branching strategy needed to be resolved urgently

Actions:
* All team members to follow the development checklist going forward 



**Sprint 2 Retrospective**
Date: Week 6-8 (April-May 2026)
Facilitator: Rotating team member
Format: Start/Stop/Continue

What went well:
* Branching strategy improved significantly as all team members were consistently using feature branches
* Pull request process was working well with team members reviewing and approving each other's PRs before merging to main
* Progress page was successfully built with weekly training breakdown line graph, calorie tracking and training readiness score
* Key progress stats (workouts this week/month, calories) were integrated into the home page with donut charts giving users a quick overview without navigating away

What didn't work:
* CSS files were occasionally being overwritten when pulling from main, causing styling to be lost and needing to be restored
* CI test failures due to test fixtures using a hardcoded user that only existed in the local database and not the CI environment
* Some merge conflicts still occurred when multiple team members edited shared files like home.py and main.css
* The Settings table had a missing database column which caused CI tests to fail until it was fixed

What will we START doing:
* Using dynamic user creation in test fixtures so tests pass in CI as well as locally
* Communicating with the team before editing shared files like main.css or home.py

What will we STOP doing:
* Hardcoding test credentials that only exist in the local database
* Saving files without checking for conflicts first

What will we CONTINUE doing:
* Feature branch strategy with matching Neon branches
* Pull request reviews before merging to main
* Consistent commit messages explaining what was changed and why

Big issues identified:
* CI test failures need to be resolved before merging any PR to maintain code quality
* Shared files need better coordination between team members to avoid overwriting each other's work

Actions:
* All test files to be updated to use dynamic user creation going forward
* Team to communicate before editing shared files













