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
*Postconditions: Workout data is stored and tagged with appropraite user, workout, time/reps
*Frequency of use: Whenever a workout is completed 

# Use Case 2 - Report Workout Data
* ID: UC2
* Description: User wants to examine their workout data for a given workout
* Actor : User with data in system
* Preconditions: User has an account. 
* Trigger: User wants to track a specific workout
* Flow:
1. User opens app
2. User chooses to **examine data** or login 
3. User logs into console
4. User chooses workout or enters a new one
5. User enters workout time or reps
6. System stores workout data 
7. System asks user if there is another workout to log
*Postconditions: Workout data is stored and tagged with appropraite user, workout, time/reps
*Frequency of use: Whenever a workout is completed 