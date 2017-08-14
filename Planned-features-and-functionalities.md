## Long-term
- Statistics
- Ability to expand the task to several days
- Ability to add one time tasks
- Google android 5 emojis instead of status bar on day buttons
- Markdown syntax in note edit 
- Notifications
- Pomodoro technique
- <s>A better way to navigate through months and years</s>
- Rewrite standard widgets to follow application design (QTabBar, QScrollBar, etc.)
- Animations
- Release first working build

## Ongoing
- <s>Ability to delete task templates `Task`. All corresponding tasks `DayTask` should be deleted too. One way to implement that is to connect every `DayTask` instance to a signal from `Task`.  </s>  
- <s>Ability to edit task templates `Task`. Main concern is the style of edit window. </s>
- <s>Ability to add groups `Group`.</s>
- <s>Ability to edit and delete groups</s>
- <s>Edit task time</s>
- Break window
- <s>Replace end_time with duration</s>
- Change the type of start_time from `QTime` to `QDateTime`
- If the task is in progress, marking it done should change the `end_time` value to `QTime::currentTime()` 