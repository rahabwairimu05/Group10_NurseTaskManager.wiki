The add nurse functionality  adds a new nurse to the system.The functionality is implemented using Javascript and ajax. this is for robust communication between the pages.

The html file, add nurse.The html file contains a form which takes in the nurse details. The fields in the form include: nurse id , nurse first name, nurse second name and the nurse contact.

The nurses.php extends the adb class which connects to the database.it contains add nurse method. The method takes four parameters. addNurse($id,$fname,$sname,$contact), In the method the details are inserted to a mysql  table addnurse through sql query , which calls the query method in the adb class.

The ajax add nurse  file  gives a detailed  implementation of add nurse method in ajax. it contains the addnurse method. In its implementation it takes the values returned by javascript page.

Js file, contains the javascript method addNurse() which takes the input the uses has entered in the form when the user clicks the button register in the form. it stores them in a variables and calls the url addnurseajax..with all the parameters which finally inserts to the database.