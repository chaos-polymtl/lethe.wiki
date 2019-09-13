Lethe contains a prototypes folder that is used to generate prototype applications that will eventually become merge into Lethe as part of individual solvers or applications.
The prototypes folder contains a template folder which contains a virgin prototype. Each prototype should be implemented within their own folder.
When implementing a new prototype, the following should be done:
* Copy the template folder to a new folder within the prototypes folder that bears the name of what you want to develop
* Within the new folder, modify the CMakeLists.txt file to ensure that the name of the application has the name you want it to have. This is achieved my modifying the SET(TARGET "protype_template") line to SET(TARGET "my_project_name")
* Modify the name of the .cc files so that it corresponds to the name of your prototype. All .cc and .h files will be detected automatically by the CMakeLists.txt GLOB instructions
* Add the new folder to the list of prototypes to be taken into account by modifying the prototypes/CMakeLists.txt and adding a  ADD_SUBDIRECTORY(my_prototype)
