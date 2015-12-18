
The view task from nurse view function basically deals with the functionality that allows a nurse to be able to view all the tasks that have been assigned to him/her by the district administrator.

Basically, the view task from nurse view branch has one main function; taskFunctionNurse.php. with this file, the nurse, upon logging in will be able to view his/her unique UI display. Also, the nurse will be able to view all the tasks that have been assigned to him/her or the other nurses. The administrator will have a different view of assign tasks. the difference will be that the administrator will be able to view nurses and assign task. the nurses will be able to view all tasks that have been assigned by the supervisor

The main method in this function is the displayAllTasks() method which queries the task database and then shows them in a table form to view all available assigned tasks from the database.