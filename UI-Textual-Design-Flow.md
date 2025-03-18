This will be a console application and I will be using [Spectre Console](https://spectreconsole.net/) to improve asethetics. 

### [UC1: User Create Login](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> Login OR **Create Account**
* Create Account
  * Enter new user name: **Prompt user for username**
  * Enter new user password: **Prompt user for password**
  * Reenter password: **Prompt user for password**
  * Returns user to Select Mode 

### [UC2: User Collects Workout Data for a New Workout](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> **Login** OR Create Account
  * Enter user name: **Prompt user for username**
  * Enter user password: **Prompt user for password**
* This will happen in a loop:
* * Select Mode -> **Workout Tracking** OR Workout Reports OR Logout
* This will happen in a loop: 
* * Select mode -> workout or a **new workout**: List of workouts in system
    1. Enter new workout Name: **Running a mile**
    2. Choose workout type: Repetitions or **Timed**
    3. Enter your time for **Running a Mile(minutes,seconds)**: 10,24 
    4. Select to enter another workout(ANOTHER) or back to main menu(MAIN):
     * ANOTHER asks for workout or new workout
     * MAIN returns user to main menu
* * Select Mode -> Workout Tracking OR Workout Reports OR **Logout**

### [UC3: User Collects Workout Data for a Existing Workout](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> **Workout Tracking** OR Workout Reports OR Create Account
* Workout Tracking
  * Enter user name: **Prompt user for username**
  * Enter user password: **Prompt user for password**
  * This will happen in a loop: 
    1. Select -> **existing workout** or a new workout: List of workouts in system
    2. Enter your time for Running a Mile(minutes,seconds): 9,25
    3. Select to logout(END) or enter another workout(ANOTHER)
     * END stops loop
     * ANOTHER asks for workout or new workout

### [UC4: Report Individual Workout Data](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> Workout Tracking OR **Workout Reports** OR Create Account
* Workout Reports
  * This will happen in a loop: 
    1. Select mode -> analyze reports OR **report data** OR group data
    2. Select mode -> report all data OR **their data only**
    3. Enter user name: **Prompt user for username**
    4. Enter user password: **Prompt user for password**
    5. Chooses a workout: List of workouts that user has data in system for
    6. System prints out a table with all data from user's Running a Mile 
    7. Select to logout(END) or enter another workout(ANOTHER)
     * END stops loop
     * ANOTHER asks for workout or new workout

### [UC5: Report Particular Workout Data for All Users](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> Workout Tracking OR **Workout Reports** OR Create Account
* Workout Reports
  * This will happen in a loop: 
    1. Select mode -> analyze reports OR **report data** OR group data
    2. Select mode -> report **all data** OR their data only
    3. Chooses a workout: List of workouts that have data in system for 
    4. Choose -> Running a Mile
    5. System prints out a table with all data from workout: Running a Mile 
    6. Select to logout(END) or enter another workout(ANOTHER)
     * END stops loop
     * ANOTHER asks for workout or new workout

### [UC6: Analyze Workout Data for individual](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> Workout Tracking OR **Workout Reports** OR Create Account
* Workout Reports
  * This will happen in a loop: 
    1. Select mode -> **analyze reports** OR report data OR group data
    2. Select mode -> analyze all data OR **their data only**
    3. Enter user name: **Prompt user for username**
    4. Enter user password: **Prompt user for password**
    5. Chooses a workout: List of workouts that have data in system for 
    6. System prints out a table with the mean, median, and mode for workout: Running a Mile 
    7. Select to logout(END) or enter another workout(ANOTHER)
     * END stops loop
     * ANOTHER asks for workout or new workout

### [UC7: Analyze Workout Data for All Users](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> Workout Tracking OR **Workout Reports** OR Create Account
* Workout Reports
  * This will happen in a loop: 
    1. Select mode -> analyze reports OR **report data** OR group data
    2. Select mode -> analyze **all data** OR their data only
    3. Chooses a workout: List of workouts that have data in system for 
    4. System prints out a table with the mean, median, and mode for workout: Running a Mile 
    5. Select to logout(END) or enter another workout(ANOTHER)
     * END stops loop
     * ANOTHER asks for workout or new workout

### [UC8: Track Workout Data for a User Group](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> Workout Tracking OR **Workout Reports** OR Create Account
* Workout Reports
  * This will happen in a loop: 
    1. Select mode -> analyze reports OR report data OR **group data**
    2. Enter user name: **Prompt user for username**
    3. Enter password: **Prompt user for password**
    4. Choose group to analyze data for: List of groups user belongs to
    5. Chooses a workout: List of workouts that have data in system ftom at least 2 members of group
    6. Choose -> Running a Mile
    7. System prints out a table with the mean, median, and mode for each user in group for workout: Running a Mile 
    8. Select to logout(END) or enter another workout(ANOTHER)
     * END stops loop
     * ANOTHER asks for workout or new workout