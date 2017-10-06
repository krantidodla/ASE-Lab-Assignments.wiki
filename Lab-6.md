Lab 6 is about building an ionic app that integrates 2 APIs which I have taken as FourSquare and Google search API which gives location of the searched data.

The FourSquare API which we have used in Lab 3 for finding the restaurants nearby location provided. Along with that we have used Ionic framework which allowed us to build the app that contains the mash up of above 2 APIs. I have deployed the same on the Emulator. Below are the results of both web and Emulator after it gives the search results.

Web application Output:

![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%206/Documentation/search.png)

Android app output:
Below are the commands that have to be executed to deploy the app on Emulator:

1. > cd 'go to the current directory of the application'
2. > ionic cordova add android   - 'cordova' helps in converting web application to mobile app 
3. > ionic cordova build android  - build the app and prepares it for running and deploying
4. > ionic cordova run android  - runs the android app and deploys it to the Emulator which can be opened from Android studio

![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%206/Documentation/Emulator%20output.png)