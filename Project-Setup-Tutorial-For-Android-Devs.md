### General Remarks
Aciktim contains two sub projects one is the backend maven project the other is the android projects. Android devs would normally need only the adnroid project setup but in case there is a need to make some changes to the backend and run it locally or a need to collaborate with other groups we included the setup instructions for both projects. Note that android devs should push their commit to their seperate branch and collaborate on that branch and make a pull request when the feature is finished.

### Back-end Project
* Open IntelliJ Ultimate Edition
* Import Porject by opening
"File -> New -> Project From Existing Source"
and select aciktim-web as the root directory
* Import the project as a Maven Project

In order to run the project in localhost run the following Maven tasks
* Clean
* Compile
* Package
* Tomcat7:run

### Android Project
* Open Android Studio
* Import Project by opening 
"File -> New -> Import Project..."
and select aciktim-android as root directory