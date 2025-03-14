### [UC1: User Create Login](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> Workout Tracking OR Workout Reports OR **Create Account**
* Create Account
  * Enter new user name: Unique_User
  * Enter new user password: Password12
  * Reenter password: Password12
  * Returns user to Select Mode 

### [UC2: User Collects Workout Data for a New Workout](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> **Workout Tracking** OR Workout Reports OR Create Account
* Workout Tracking
  * User enters user name: Unique_User
  * User enters user password: Password12
  * This will happen in a loop: 
    1. Choose existing workout or a **new workout**: List of workouts in system
    2. A new workout
    3. Enter new workout Name:Running a mile
    4. Choose workout type: Repetitions or Timed 
    5. Timed
    7. Enter your time for Running a Mile(minutes,seconds): 10,24 
    8. Select to logout(END) or enter another workout(ANOTHER)
     * END stops loop
     * ANOTHER asks for workout or new workout

### [UC3: User Collects Workout Data for a Existing Workout](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> **Workout Tracking** OR Workout Reports OR Create Account
* Workout Tracking
  * User enters user name: Unique_User
  * User enters user password: Password12
  * This will happen in a loop: 
    1. Choose **existing workout** or a new workout: List of workouts in system
    2. Runnig a Mile
    3. Enter your time for Running a Mile(minutes,seconds): 9,25
    4. Select to logout(END) or enter another workout(ANOTHER)
     * END stops loop
     * ANOTHER asks for workout or new workout

### [UC4: Report Individual Workout Data](https://github.com/danebishop/CS690-WorkoutTracker/wiki/Use-Cases)
* Select Mode -> Workout Tracking OR **Workout Reports** OR Create Account
* Workout Reports
  * This will happen in a loop: 
   1 User selects either analyze reports OR **report data** OR group data
   2 User selects either report all data OR **their data only**
   3 User enters user name: Unique_User
   4 User enters user password: Password12
   4 User chooses a workout from a list of workouts they have data recorded in system for 
   5 Choose -> Running a Mile
   6 
   * Runnig a Mile
   * Enter your time for Running a Mile(minutes,seconds): 9,25
   * Select to logout(END) or enter another workout(ANOTHER)
    * END stops loop
    * ANOTHER asks for workout or new workout
