### Symptom :angry:
Your project is not considered a C++ project. Several functions you are used to in Eclipse no longer work as they should. 


### Reason :open_mouth: 
Most likely you have just imported the project after cloning the repository. The project is currently a _General Project_ and has to be promoted to a C/C++ project.

More unlikely the `.cproject` for your project is gone. This could happen if the file was previously accidentally pushed and then deleted. Once you pull the file will vanish.


### Solution :smiley:
Right click the project and select **_New ->Convert to a C/C++ project (Adds C/C++ Nature)_**. This will allow you to work with your project as a C++ project again