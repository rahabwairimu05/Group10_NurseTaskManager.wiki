Add Task functional requirements adds a new task to the system. The admin is responsible for adding the upcoming tasks.The functional requirement is successfully implemented using four files
1 Addtask.html
2 script.js
3 ajax addtask.php
4 Task.php

The Add task.html file contains a form which takes in the details of the task to be added. The fields in the form include: Task unique id,Task name ie immunization, Task description, Task start date and task end date.

The script.js  contains a method addTask() which takes the input on the form once the button is clicked. it passes the information to ajax addtask.php  which in turn calls the addtask method in the task class

AjaxAddTask.php receives the inputs fields from the script.js. it also uses a switch command to execute the listed methods.

The Task.php file extends the adb class which connects to the database. for this file too, it contains one method addTask($id,$name,$desc,$sdate,$edate) and passes the parameters to an sql query which inserts to the database




