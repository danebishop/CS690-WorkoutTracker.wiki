# Purpose

This is guide for the various requirements, development processes, and project environments for future users to be able to effeciently build, update and maintain the WorkoutTracker project.

***

# Tools 

* .NET SDK : Development platform used to build, test and run the application. 

* Git : Versioning platform used to store, clone, update, and manage the code through its life cycle. 

* xUnit : Testing framework used to automate, write, run and evaluate the project based on tests created. 

* Spectre.Console : Table creation, user input handling, mode selection handling 

# Project Set Up
* Ensure you have proper tools organized and installed on your local machine
  *  .NET SDK : Development platform used to build, test and run the application. 
  *  Git : Versioning platform used to store, clone, update, and manage the code through its life cycle. 
  *  xUnit : Testing framework used to automate, write, run and evaluate the project based on tests created. 

### Clone the repository 
To clone the repo to your local machine, run the following command:

`git clone https://github.com/danebishop/CS690-WorkoutTracker.git`

# Testing the Project
* To run the test on your local machine
  * Navigate to your local directory that contains the solution 
`cd CS690-WorkoutTracker/WorkoutTracker/WorkoutTracker.Tests`
  * Once in the .Tests directory, run the following command
`dotnet test`
  * This will execute all test files in the test folder


# Development Practices Used
## 1. Branching 
  * A new branch was created for any changes, there by protecting the main branch for use by other developers
  * Naming convention for merge of branches - featureaddedoraltered/ or bugfix/.
## 2. Commits and Pushing 
  * Ensure you have tested all changes before attempting to commit / push
  * Ensure that when you commit your changes you enclude a descriptive message explaining what changes have been made
  * Ensure you push your changes to remote repo (git): `git push origin`
## 3. Create Pull Request
  * Ensure descripton of changes, issues fixed, or features added 
  * Ensure changes are tested and passed in repo
  * Then pull branch back to main on GitHub
## 4. Merge after Review
  * Push changes if needed, ensure auto test passed
  * Merge pull request and delete branch if neccesary 
## 5. Create a Release
  * Build a release while in dev envrionment `dotnet publish`
  * Navigate to dotnet publish `cd WorkoutTrackerTracker/bin/Release/net8.0` 
  * Zip release into executable able to be dissemenated `zip -r WorkoutTracker.zip`
## 6. Create a Release on Github
  * Navigate to [release](https://github.com/danebishop/CS690-WorkoutTracker/releases) 
  * Attach zip file to release
  * Tag release with current version number (e.g. v1.0.0)
  * Add notes to release detailing any changes, updates, etc. 