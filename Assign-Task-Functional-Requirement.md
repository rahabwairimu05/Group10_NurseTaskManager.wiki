Assign task functional requirement assigns a nurse  a task to work on. The assignTask takes the task details as well as the details of the nurse who will be assigned the task. The fields include, nurse id, nurse name, task id, task name, task description, start date and end data. The fields gives detailed information for the functional requirement.

For a task to be assigned out , it must be entered in the tasks database and it should be one on the tasks with a close deadline. Also a nurse needs to have been registered with  the  system before he receives any tasks. I achieved this by making the task id and the nurse id  foreign keys in the the assign task table.

In the assignTask  class, there is  assigTask($taskid,$taskname,$nurseid,$nursename,$taskdesc,$startdate,$enddate), it  enters a record of the task assigned.

In the taskAssignment.php file, the assignTask() method takes the varibles passed by javascript   file trough the url and calls the assignTask(---) method in assigntask Class.

The task.js, takes the parameters entered by the administrator or the nurse in the html page and later passes them as the url

The ajax ensures fast communication between the different pages and also prevents re-loading of pages when  a page is called.