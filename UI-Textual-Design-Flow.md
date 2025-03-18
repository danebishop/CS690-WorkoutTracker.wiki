This will be a console application and I will be using [Spectre Console](https://spectreconsole.net/) to improve asethetics. 

### [UC1: User Create Login](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> Login OR **Create Account**
* Create Account
  * Enter new user name: **Prompt user for username**
  * Enter new user password: **Prompt user for password**
  * Reenter password: **Prompt user for password**
  * Returns user to Main Menu
* * Select Mode -> Workout Tracking OR Workout Reports OR **Logout**

### [UC2: User Collects Workout Data for a New Workout](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> **Login** OR Create Account
  * Enter user name: **Prompt user for username**
  * Enter user password: **Prompt user for password**
* This will happen in a loop:
* * Select Mode -> **Workout Tracking** OR Workout Reports OR Logout
* This will happen in a loop: 
* * Select mode -> existing workout or a **new workout**: List of workouts in system
    1. Enter new workout Name: **Running a mile**
    2. Choose workout type: Repetitions or **Timed**
    3. Enter your time for **Running a Mile(minutes,seconds)**: 10,24 
    4. Select mode -> Enter Another Wokrout or **Main Menu**
* * Select Mode -> Workout Tracking OR Workout Reports OR **Logout**

### [UC3: User Collects Workout Data for a Existing Workout](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> **Login** OR Create Account
  * Enter user name: **Prompt user for username**
  * Enter user password: **Prompt user for password**
* This will happen in a loop:
* * Select Mode -> **Workout Tracking** OR Workout Reports OR Logout
* This will happen in a loop: 
* * Select mode -> **existing workout** or a new workout: List of workouts in system
    1. Enter your time for Running a Mile(minutes,seconds): 9,25
    2. Select mode -> Enter Another Workout or **Main Menu**
* * Select Mode -> Workout Tracking OR Workout Reports OR **Logout**



### [UC4: Report Individual Workout Data](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> **Login** OR Create Account
  * Enter user name: **Prompt user for username**
  * Enter user password: **Prompt user for password**
* This will happen in a loop:
* * Select Mode -> Workout Tracking OR **Workout Reports** OR Logout
* Workout Reports
  * This will happen in a loop: 
    1. Select mode -> analyze reports OR **report data** OR group data
    2. Select mode -> report all data OR **their data only**
    3. Chooses a workout: List of workouts that user has data in system 
    4. System prints out a table with all data from user's Running a Mile 
    5. Select mode -> Examine More Workouts OR **Main Menu**
* * Select Mode -> Workout Tracking OR Workout Reports OR **Logout**

### [UC5: Report Particular Workout Data for All Users](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> **Login** OR Create Account
  * Enter user name: **Prompt user for username**
  * Enter user password: **Prompt user for password**
* This will happen in a loop:
* * Select Mode -> Workout Tracking OR **Workout Reports** OR Logout
* Workout Reports
  * This will happen in a loop: 
    1. Select mode -> analyze reports OR **report data** OR group data
    2. Select mode -> **report all data** OR their data only
    3. Chooses a workout: List of workouts that have data in system 
    4. System prints out a table with all data for workout Running a Mile 
    5. Select mode -> Examine More Workouts OR **Main Menu**
* * Select Mode -> Workout Tracking OR Workout Reports OR **Logout**

### [UC6: Analyze Workout Data for individual](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> **Login** OR Create Account
  * Enter user name: **Prompt user for username**
  * Enter user password: **Prompt user for password**
* This will happen in a loop:
* * Select Mode -> Workout Tracking OR **Workout Reports** OR Logout
* Workout Reports
  * This will happen in a loop: 
    1. Select mode -> **analyze reports** OR report data OR group data
    2. Select mode -> report all data OR **their data only**
    3. Chooses a workout: List of workouts that user has data in system 
    4. System prints out a table with the mean, median, and mode for workout: Running a Mile 
    5. Select mode -> Examine More Workouts OR **Main Menu**
* * Select Mode -> Workout Tracking OR Workout Reports OR **Logout*** 

### [UC7: Analyze Workout Data for All Users](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> **Login** OR Create Account
  * Enter user name: **Prompt user for username**
  * Enter user password: **Prompt user for password**
* This will happen in a loop:
* * Select Mode -> Workout Tracking OR **Workout Reports** OR Logout
* Workout Reports
  * This will happen in a loop: 
    1. Select mode -> **analyze reports** OR report data OR group data
    2. Select mode -> **report all data** OR their data only
    3. Chooses a workout: List of workouts that have data in system 
    4. System prints out a table with the mean, median, and mode for workout: Running a Mile 
    5. Select mode -> Examine More Workouts OR **Main Menu**
* * Select Mode -> Workout Tracking OR Workout Reports OR **Logout*** 


### [UC8: Track Workout Data for a User Group](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> **Login** OR Create Account
  * Enter user name: **Prompt user for username**
  * Enter user password: **Prompt user for password**
* This will happen in a loop:
* * Select Mode -> Workout Tracking OR **Workout Reports** OR Logout
* Workout Reports
  * This will happen in a loop: 
    1. Select mode -> analyze reports OR report data OR **group data**
    2. Choose group to analyze data for: List of groups user belongs to
    2. Select mode -> **report all data** OR their data only
    3. Chooses a workout: List of workouts that have data in system  from at least 2 group members
    4. Select -> Running A Mile
    4. System prints out a table with the mean, median, and mode for each user in group for workout: Running a Mile 
    5. Select mode -> Examine More Workouts OR **Main Menu**
* * Select Mode -> Workout Tracking OR Workout Reports OR **Logout*** 

