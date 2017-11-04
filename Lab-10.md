Aim of the lab tutorial
1. A REST application deployed on smart watch emulator
2. Node JS mashup - deployed on Heroku 

Question 1 - Smart watch emulator

1. REST call to image search API - enter the name and image is displayed in the smart watch

Screenshots:
Initial Screen
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010/Documentation/LAb102-1.jpg)
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010/Documentation/LAb102-2.jpg)
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010/Documentation/LAb102-3.jpg)
Enter the name you want to search for - here I choose Bush
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010/Documentation/LAb102-4.jpg)
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010/Documentation/LAb102-5.jpg)
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010/Documentation/LAb102-6.jpg)
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010/Documentation/LAb102-7.jpg)
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010/Documentation/LAb102-8.jpg)

Question 2 
Screenshots
Initial screen
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010_2/Documentation/lab10-1.jpg)
Search for a movie and the details of the movie are displayed
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010_2/Documentation/lab10-2.jpg)
We can create a list of our favorite movies
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010_2/Documentation/lab10-3.jpg)
Deployed it to local web, where it runs at localhost:5000
Commands to local web
* --->$ git init
* --->$ git add .
* --->$ heroku --version
* --->$ heroku login
	Enter your Heroku credentials:
    Email: dnr38@mail.umkc.edu
Password: *********
Logged in as dnr38@mail.umkc.edu
* --->$ heroku local web
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010_2/Documentation/lab10-4.jpg)
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010_2/Documentation/lab10-5.jpg)
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010_2/Documentation/lab10-6.jpg)
commands to deploy to Heroku
* --->$ heroku local web
* --->$ git add .
* --->$ git commit -am "lab 10"
* --->$ heroku create
* --->$ git push https://quiet-bayou-21639.herokuapp.com/ master
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010_2/Documentation/lab10-7.jpg)
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010_2/Documentation/lab10-8.jpg)
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010_2/Documentation/lab10-9.jpg)
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010_2/Documentation/lab10-10.jpg)
![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%2010_2/Documentation/lab10-11.jpg)






Lab 10 question 1 [Source Code](https://github.com/krantidodla/ASE-Lab-Assignments/tree/master/Lab%2010/Source)
Lab 10 question 2 [Source code 2](https://github.com/krantidodla/ASE-Lab-Assignments/tree/master/Lab%2010_2/Source)
link to deployed Heroku site [click me](https://quiet-bayou-21639.herokuapp.com/)