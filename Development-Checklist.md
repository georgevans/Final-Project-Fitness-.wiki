# Development Checklist

This ensures that we follow a consistent standard when completing work. There should already be a sprint goal or user story that is relevant to what you are trying to do.

---

## Checklist

1. Select your sprint goal
2. Create a branch — `git checkout -b feature/your-feature-name`
3. Create a matching branch on Neon *(see Neon branching section below)*
4. Create your `.env` file and add it to `.gitignore`
5. Develop your feature following the coding standards in the wiki
6. Write unit tests and run them with `pytest tests/` — if all pass, create a pull request
7. Get someone else to review your pull request *(check tests and coding standards)* before merging to main
8. Document any technical decisions on the wiki in the **Technical Decisions** file — especially ones that directly relate to the sprint goal

---

## Editing Code

> **ALWAYS BRANCH — never commit directly to main.**

---

### Creating a Branch

1. Run `git checkout -b feature/your-feature-name`
2. You should see orange text with the branch name at the end of your command line confirming the switch
3. When the feature is done and tested, open a pull request to merge back to main

---

### Branching on Neon

1. Navigate to the **Branch** option on the left panel menu
2. Click **Create Branch** and enter your branch name
3. Copy the connection string and paste it into your `.env` file, replacing the current connection string
4. Any database changes you make will now only apply to your branch and won't affect main

---

### Creating a Pull Request

**Via GitHub:**

1. Go to the **Pull Requests** tab on the GitHub repo
2. Set the compare branch to your feature branch
3. Click **Create New Pull Request**
4. Get at least one teammate to approve it
5. Merge to main once approved

BE SURE TO FOLLOW THE DEFINITION OF DONE BEFORE PULL REQUEST (its on the bottom of this page)

**Via VS Code Source Control:**

![Screenshot](https://github.com/user-attachments/assets/61a94f8e-9aa8-4bec-b3d7-2a7eafabd9f9)

Add a title and description before submitting.

# Definition of Done:

A story is considered DONE only when ALL the following are true:

### Working & Verified
* Acceptance criteria manually checked
* At least one failure case handled
* No crashes - errors return meaningful responses
### Code Quality Baseline
* Naming and formatting follow class standard.
* Route is thin (business logic not embedded in routing).
* No unsafe !! without justification.
* No obvious duplicated logic.
### Testing
* At least one of the following:
* One automated test, OR
* A written manual test checklist that was run.
### Pull Request & Integration
* Opened as a PR (not pushed directly to main).
* At least one teammate reviewed it.
* Automatic CI tests must pass
* Reviewer confirmed:
* Code is understandable.
* It meets the DoD.
* It doesn’t break existing functionality.
* PR builds and runs after merge