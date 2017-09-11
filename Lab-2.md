Source code contains different pages which cover all the requirements of lab assignment
1. Login and Register pages
2. Traffic API Map
3. HTML5 new features page(main)

In this website the flow navigates from login --> Traffic page --> Main page


**1. Login And Register pages:**

These pages have all the necessary fields to gain information from the user and they store this information in local storage which is the new feature of HTML5. 

The code snippet below explains it for Register page:

localStorage.setItem("username", inputUsername.value);
    localStorage.setItem("dateofbirth", inputUserdob.value);
    localStorage.setItem("useremail", inputUsermail.value);
    localStorage.setItem("password", inputPassword.value);

![]( https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%202/Documentation/Register.png)

If a user is already registered he/she can directly login again this action will fetch data from local storage to validate user


if ((username == localStorage.getItem('username')) && (password == localStorage.getItem('password'))) {
        document.getElementById('welcomeMessage').innerHTML = "Welcome " + localStorage.getItem('username') + "!";
    } else {
        document.getElementById('welcomeMessage').innerHTML = "Invalid Log-in!";
    }

![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%202/Documentation/Sign-in.png)


**2. Traffic API Map**:

For this I have used MapQuest traffic API of which was suggested in the assignment document. For that I have used their dataset and the libraries which fetch traffic of a particular city. I have registed in the website to get the key and they used it to fetch the data in the format of JSON

map = L.map('map', {
                layers: mapLayer,
                center: [ 39.125212, -94.551136 ],
                zoom: 12

![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%202/Documentation/Map.png)

![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%202/Documentation/Layer%20choice.png)

![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%202/Documentation/MapQuest%20Traffic%20flow.png)


**3. HTML5 Tutorial page:**


This contains new features of HTML like header, footer, articles, video embed, figure etc.
I have used these along with CSS3 and bootstrap to give a well designed look. It also contains navigation menu which when pressed takes to the particular tab. It is like single page app.

![](https://github.com/krantidodla/ASE-Lab-Assignments/blob/master/Lab%202/Documentation/HTML5%20Tutorial.png)