# **WEB AND MOBILE PROGRAMMING**

## **Introduction:**

To understand the starter code given for text view, button view and make a simple login application with the following requirements.

*  The main activity should look as below (make suitable changes to the login app!).

* Create the 'LOGIN' button in login screen

*  When clicked on 'LOGIN' button, the screen should navigate to welcome screen if the login credentials are valid otherwise app should display an appropriate message to the user.

*  Create the 'LOGOUT' button in welcome screen.

*  When clicked on 'LOGOUT' button, the screen should navigate to login screen

## **Software required:**

Android Atudio

Github

## **Implementation:**

* Adding internet permission in AndroidManifest.xml file

**Activity_home.xml:**

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP8/Documentation/6.PNG)

* **Login- Code & Layout:**

* Called mylogin() function where it checks-

If Username & Password are not empty. If not empty then checks username=sarika & password=sarika later redirects to Home page

If not empty displays warning message.

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP8/Documentation/1.PNG)

* After Pressing Logout Button calls calls to myLogout() function which routes to Main Page.

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP8/Documentation/2.PNG)

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP8/Documentation/3.PNG)

**Error Message For wrong Credentials:**

If the user given wrong credentials we get a message stating "Invalid Credentials"

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP8/Documentation/4.PNG)

**Empty Username or Password:**

If the user given wrong credentials we get a message stating "Username and Password Shouldn't be Empty"

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP8/Documentation/5.PNG)

**Successful Login:**

If the user given wrong credentials we get a message stating "Login Successful"

![](https://github.com/SarikaReddyKota/web-programming/blob/master/ICP8/Documentation/3.PNG)

