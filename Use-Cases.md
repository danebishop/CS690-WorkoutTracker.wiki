# Use Case 1 - User Creates Login
* ID: UC1
* Description: User wants to create a login to use workout tracker
* Actor : User wishing to track workouts 
* Preconditions: User has access to application. 
* Trigger: User wishes to make an account 
* Flow:
1. User installs and opens app
2. User chooses to Login or **Create Account**
3. User enters username
4. User enters password
5. User reenters password
6. System stores username and password in a .txt file
7. System takes user back to start page
 * Postconditions: Username and password are stored in a .txt file for later access 
 * Frequency of use: Whenever a new user wants to create profile 

# Use Case 2 - Collect Workout Data for New Workout 
* ID: UC2
* Description: User wants to store their workout data for a given workout
* Actor : User working out
* Preconditions: User has an account. 
* Trigger: User finished working out and wants to log a new workout 
* Flow:
1. User opens app
2. User chooses to **Login** or Create Account
3. User logs into console
4. User chooses workout reports or **workout tracking** or logout 
5. User chooses new workout
6. User enters a new workout name
7. User chooses to record repetitions or a timespan
8. User enters thier workout reps or timespan
9. System stores workout data 
10. User chooses to log another workout or **back to main menu**
11. User chooses workout reports or workout tracking or **logout**
 * Postconditions: Workout data is stored and tagged with appropraite user, workout, time/reps, timestamp
 * Frequency of use: Whenever a workout is completed 

# Use Case 3 - Collect Workout Data for Existing Workout 
* ID: UC2
* Description: User wants to store their workout data for a given workout
* Actor : User working out
* Preconditions: User has an account. 
* Trigger: User finished working out and wants to log workout data
* Flow:
1. User opens app
2. User chooses to **Login** or Create Account
3. User logs into console
4. User chooses workout reports or **workout tracking** or logout 
4. User chooses workout
5. User enters thier workout reps or timespan
6. System stores workout data 
10. User chooses to log another workout or **back to main menu**
11. User chooses workout reports or workout tracking or **logout**
 * Postconditions: Workout data is stored and tagged with appropraite user, workout, time/reps, timestamp
 * Frequency of use: Whenever a workout is completed 


# Use Case 4 - Report Individual Workout Data
* ID: UC4
* Description: User wants to examine their workout data for a given workout
* Actor : User with data in system
* Preconditions: There is data for at least one workout to be reported
* Trigger: User wants to track a specific workout
* Flow:
1. User opens app
2. User chooses to **Login** or Create Account
3. User logs into console
4. User chooses **workout reports** or workout tracking or logout 
5. User chooses to analyze data or **report data** or look at group data
6. User chooses to report all data or **their data only**
7. User chooses workout that has data for them
8. System reports out all data for particular workout with timestamps and minutes / reps
9. User chooses to report another workout or **back to main menu**
10. User chooses workout reports or workout tracking or **logout**
 * Postconditions: User has now examined data 
 * Frequency of use: Whenever workout data observation is needed 

# Use Case 5 - Report Particular Workout Data For All Users
* ID: UC5
* Description: User wants to examine the workout data for a given workout for all users
* Actor : Anyone with access to system
* Preconditions: There is data for at least one workout to be reported
* Trigger: User wants to examine workout data for specific workout and all users with data for that workout 
* Flow:
1. User opens app
2. User chooses to **Login** or Create Account
3. User logs into console
4. User chooses **workout reports** or workout tracking or logout 
5. User chooses to analyze data or **report data** or look at group data
6. User chooses to report **all data** or their data only 
7. User chooses workout that has data 
8. System reports out all data for particular workout with timestamps and minutes / reps (names not included)
9. User chooses to report another workout or **back to main menu**
10. User chooses workout reports or workout tracking or **logout**
 * Postconditions: User has now examined data 
 * Frequency of use: Whenever workout data observation is needed 

# Use Case 6 - Analyze Workout Data for individual
* ID: UC6
* Description: User wants to analyze the workout data for a given workout for themselves
* Actor : User with data in the system
* Preconditions: There is data for at least one workout to be analyzed
* Trigger: User wants to analyze their workout data for specific workout
* Flow:
1. User opens app
2. User chooses to **Login** or Create Account
3. User logs into console
4. User chooses **workout reports** or workout tracking or logout 
5. User chooses to **analyze data** or report data or look at group data
6. User chooses to look at all data or **their data only**
7. User chooses workout that has data 
8. System reports out mean, median and mode for particular workout
9. User chooses to analyze another workout or **back to main menu**
10. User chooses workout reports or workout tracking or **logout**
 * Postconditions: User has now analyzed data 
 * Frequency of use: Whenever workout data analyzation is needed 

# Use Case 7 - Analyze Workout Data for All Users
* ID: UC7
* Description: User wants to analyze the workout data for a given workout for everyone with data in system for particular workout 
* Actor : Anyone with access to system
* Preconditions: There is data for at least one workout to be analyzed
* Trigger: User wants to analyze workout data for specific workout and all users with data for that workout 
* Flow:
1. User opens app
2. User chooses to **Login** or Create Account
3. User logs into console
4. User chooses **workout reports** or workout tracking or logout 
5. User chooses to **analyze data** or report data or look at group data
6. User chooses to look at **all data** or their data only
7. User chooses workout that has data 
8. System reports out mean, median and mode for particular workout
9. User chooses to analyze another workout or **back to main menu**
10. User chooses workout reports or workout tracking or **logout**
 * Postconditions: User has now analyzed data 
 * Frequency of use: Whenever workout data analyzation is needed 

# Use Case 8 - Users Can Track Workout Data of Thier **Group**
* ID: UC8
* Description: User and user's friends want to track their workout data 
* Actor : User/Users who want to track workout data together 
* Preconditions: User has the Username of other users to track workout with 
* Trigger: User wishes examine workout data for themselves and their friends
* Flow:
1. User opens app
2. User chooses to **Login** or Create Account
3. User logs into console
4. User chooses **workout reports** or workout tracking or logout 
5. User chooses to analyze data or report data or look at **group data**
6. User chooses a group to look at that they are a member of (users will only see group options they have been enrolled in)
7. User chooses workout from a list that shows workouts with data from at least 2 members
8. System reports out mean, median and mode for particular workout and then reports the last 3 workouts from each user with data in that workout 
9. User chooses to analyze another workout or **back to main menu**
10. User chooses workout reports or workout tracking or **logout**
 * Postconditions: User has now looked at data for thier group
 * Frequency of use: Whenever a new user wants to look at their group data for a given workout 