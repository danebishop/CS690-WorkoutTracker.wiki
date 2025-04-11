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
* *  .NET SDK : Development platform used to build, test and run the application. 
* *  Git : Versioning platform used to store, clone, update, and manage the code through its life cycle. 
* *  xUnit : Testing framework used to automate, write, run and evaluate the project based on tests created. 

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