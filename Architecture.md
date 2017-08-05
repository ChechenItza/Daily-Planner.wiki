# Architecture design
This application follows the `MVC` architecture design pattern. 
## Models
1. `class Date` 
1. `class Year` 
1. `class Month` 
1. `class Day`
1. `class DayTask`
1. `struct Break`
1. `struct Task`
1. `struct Group`

All of those models are declared in two files: `date.h` and `task.h`. `date.h` contains `Date, Year, Month, Day` and `task.h` has the rest.
### Date
Has an array of `Year` objects `std::array<Year, Constants::FINAL_YEAR - Constants::START_YEAR> date_arr` and overloaded operator `Year& operator[](int)` that returns requested `Year` object from that array. This class is used solely for the purpose of instantiating and accessing `Year` objects. 
### Year
Has an array of `Month` objects `std::array<Month, 12> month_arr` and overloaded operator `Month& operator[](int)` that returns requested `Month` object from that array. Currently, this class is used solely for the purpose of instantiating and accessing `Month` objects, but that might change in the future.
### Month
Has a vector of `Day` objects `std::vector<Day> day_vec` and overloaded operator `Day& operator[](int)` that returns requested `Day` object from that array. Currently, this class is used solely for the purpose of instantiating and accessing `Day` objects, but that might change in the future.
### Day
Represents a day. A day contains the information about user's satisfaction level with the day `Constants::status_t status`, user notes `QString note` and tasks added to that day `std::vector<DayTask> daytask_vec`.
### DayTask
Represents a day task. A task is made from template task `Task` and is added to a day `Day`. A task has a start time `QTime start_time`, end time `QTime end_time`, note(deprecated) `QString note`, breaks `std::vector<Break> break_vec`, template task id `int task_id` and its own id `int id`. 
### Break
Represents a task break. A break has a start time `QTime start_time`, end time `QTime end_time` and id `int id.
### Task
Represents a task template from which task is made. A task template has a name `QString text`, group `int group_id`, icon `QString icon_path` and id `int id`.
### Group
Represents a group that task template belongs to. A group has a name `QString name`, color `QString color` and id `int id`.

## Controllers
1. `class DayTaskController`
1. `class BreakController`
1. `class DayController`
1. `class DbController`

All of those controllers are declared in two files: `datecontrollers.h` and `db.h`. `db.h` contains `DbController` and `datecontrollers.h` has the rest.
All the controllers in `datecontrollers.h` are just classes with static methods and no data. 
### DayTaskController
Contains methods for manipulating `DayTask`s.
### BreakController
Contains methods for manipulating `Break`s.
### DayController
Contains methods for manipulating `Day`s.
### DbController
Manages the database. 

## Views
1. `class MainWindow`
1. `class TaskDialog`
1. More are coming.

### MainWindow
See screenshots.
### TaskDialog
See screenshots.

# Database architecture
![DB Architecture](http://i.imgur.com/0DJBIsE.jpg)