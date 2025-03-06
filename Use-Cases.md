# Use Case 1 - Collect Workout Data
* ID: UC1
* Description: User wants to store their workout data for a given workout
* Actor : User working out
* Preconditions: User has an account. 
* Trigger: User finished working out 
* Flow:
1. User opens app
2. User chooses to examine data or **login** 
3. User logs into console
4. User chooses workout or enters a new one
5. User enters workout time or reps
6. System stores workout data 
7. System asks user if there is another workout to log
 * Postconditions: Workout data is stored and tagged with appropraite user, workout, time/reps
 * Frequency of use: Whenever a workout is completed 

# Use Case 2 - Report Individual Workout Data
* ID: UC2
* Description: User wants to examine their workout data for a given workout
* Actor : User with data in system
* Preconditions: User has an account and data for at least one workout. 
* Trigger: User wants to track a specific workout
* Flow:
1. User opens app
2. User chooses to **examine data** or login
3. User chooses to analyze data or **report data**
4. User chooses to report all data or **their data only **
5. User logs into console
6. User chooses workout that has data for them
7. System reports out all data for particular workout with timestamps and minutes / reps
8. System asks user if there is another workout to examine
*Postconditions: User has now examined data 
*Frequency of use: Whenever workout data observation is needed 

# Use Case 3 - Report Particular Workout Data For All Users
* ID: UC3
* Description: User wants to examine the workout data for a given workout for all users
* Actor : Anyone with access to system
* Preconditions: There is data for at least one workout to be examined 
* Trigger: User wants to examine workout data for specific workout and all users with data for that workout 
* Flow:
1. User opens app
2. User chooses to **examine data** or login
3. User chooses to analyze data or **report data**
4. User chooses to report **all data** or their data only 
5. User chooses workout that has data 
6. System reports out all data for particular workout with timestamps and minutes / reps (maybe include names)
7. System asks user if there is another workout to examine
*Postconditions: User has now examined data 
*Frequency of use: Whenever workout data observation is needed 

# Use Case 4 - Analyze Workout Data for individual
* ID: UC4
* Description: User wants to analyze the workout data for a given workout for themselves
* Actor : User with data in the system
* Preconditions: There is data for at least one workout to be examined 
* Trigger: User wants to analyze their workout data for specific workout
* Flow:
1. User opens app
2. User chooses to **examine data** or login
3. User chooses to look at all data or **their data only**
4. User chooses to analyze data or report data 
4. User chooses workout that has data 
5. System reports out all data for particular workout with timestamps and minutes / reps (maybe include names)
7. System asks user if there is another workout to examine
*Postconditions: User has now examined data 
*Frequency of use: Whenever workout data observation is needed 


