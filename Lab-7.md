In this Lab I tried to implement oauth login along with the usual app that I did in Lab 6 i.e., finding restaurants using four square API. I have used brackets to develop the code and deployed the code on Emulator. I used the below commands to make deploy the code on Emulator

>>> ionic cordova add android --->  which helped in converting the web app into a mobile app using cordova in ionic framework
>>> ionic cordova build android ---> which built the code i.e., it compiles and checks for error in the code 
>>> ionic cordova run android  ---> which compressed the app into a .apk file compatable on Android Emulator.

It first gives an **Index page** which looks as below:
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%207/Documentation/index.png)

then, User selects either Login or SignUp basing on whether he/she is a new user or not which results in below pages:

**Signup Page:**
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%207/Documentation/signup.png)

then the user **Registers:**
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%207/Documentation/registration.png)


**Login Page:**
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%207/Documentation/login.png)


After the user logs in successfully, it gives the **Search Page** which looks as below:
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%207/Documentation/search.png)

Then user searches for Restaurants basing on place and choice of food which gives **Results Page** as below:
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%207/Documentation/results.png)