This is to ensure that we follow a standard when completing work.

There should already be a sprint goal for what you are trying to implement. 

However if not create one

Checklist:

1. Select Sprint

2. Create Branch ```git checkout -b feature/your-feature-name```

3. Create branch on neon (check below section)

4. Create .env file (add it to .gitignore)

5. Develop your feature. Make sure you use the coding standards in the wiki.

6. Write unit tests and use ```pytest tests/``` to run them. If all pass then create a pull request

7. Get someone else to review your pull request (check tests and code standards) before merging to main

8. Explain technical decisions on the wiki in the "Technical Decisions" file (especially ones that fit the sprint goal directly such as abstracting a certain feature for now)

9. Done!

## Editing Actual Code

ALWAYS BRANCH!

### Branching

1. Run the git code ```git checkout -b feature/your-feature-name``` 
2. You should see in the terminal a orange text with the branch name at the end of the command line
3. When closing the branch (when the feature is done and tested) make a pull request.

### Branching on Neon

1. Navigate to branch option on left panel menu
2. Click on create branch and then write the branch name you want in the entry
3. Copy the connection string and put it in your .env file.(replace current conn string)
4. Any changes you make to the db will now only apply to your branch

### Create pull request

1. Click on pull requests tab on github repo

2. swap compare branch with your branch

3. Click create new pull request

4. Get others to approve it

5. Merge to main

**From source control**

<img width="245" height="150" alt="Screenshot 2026-03-10 at 8 18 58 PM" src="https://github.com/user-attachments/assets/61a94f8e-9aa8-4bec-b3d7-2a7eafabd9f9" />

Add title and description





