The planning done to accomplice different tasks are shown below: 
Task identifier 	Task name	Parent requirement identifier	Effects estimate( in days)	Duration(in days)	Dependencies on other tasks
getView	View task	-	1	1	-
getAdd	Add task	-	1	1	-
shouldDelete	Delete task	getView	1	1	View task
ShouldUpdate	Update task	getView	1	1	View task
getCalender	Calender	-	2	2	MVP
sendNotification	Notification	getView	3	3	MVP
setPersonal	Personal settings	-	3	3	MVP

