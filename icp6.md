Member 1 Name: nukala lakshmi naga sai sandeep

Class id: 20

Member 2 Name: sireesha pandala

Class id: 24

Wiki link:https://github.com/SireeshaPandala/ASE/wiki/ICP-6

ICP team ID: 6-2

## The Summary of the ICP 6 is:

1.Create a simple ionic application using any of the ionic templates [tabs, sidemenu]

2.Make changes to the template to display1.Login Page with [ username, password] fields and [login] button

3.Register Page with [Username, first name, Last name, Password, Confirm password] fields and [Register] button

4.Deploy the application to android device/ web/ ionic lab 


## step 1
### create ionic app

installing node js which we had already done in the lab assignment-1 so, we can move forward to the next step which is creating an ionic application

![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp6/doccumentation/creating%20ionic%20app.png)


after creating the application, we need to see whether the application works or not, therefore, we need to hit ionic serve command in the terminal, then a tab opens showing that our application has been running successfully

![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp6/doccumentation/first%20serve.png) 


## step 2
### generating ionic pages

You have to create a page for welcome, login and signup models. The following ionic command helps you to created automatically.

![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp6/doccumentation/adding%20login%20signup%20to%20app.png)


## step 3
### app.module.ts

Now got src/app/app.module.ts and import Welcome, Login and Signup pages

![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp6/doccumentation/app%20module.png)


## step 4
### app.component.ts

Modify root page configuration, just replace tabs page with Welcome.

![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp6/doccumentation/app%20components.png)


## step 5
### Theme - variables.scss

Go to src -> theme and modify brand colors

![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp6/doccumentation/theme.png)


## step 6
### welcome.html

Design welcome page with Ionic components, for more understanding please watch the video tutorial.

![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp6/doccumentation/welcomehtml.png)


## step 7
### welcome.scss

SASS nested for welcome page design

![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp6/doccumentation/welcomesccs.png)


## step 8
### login.ts

The login page is redirecting to TabsPage, this page is configured with home, contact and about pages.

![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp6/doccumentation/logints.png)


## step 9
### home.html

Home page with logout buttons.

![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp6/doccumentation/homehtml.png)


## step 10
### home.ts

Logout action to navigation to Welcome page.

![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp6/doccumentation/homets.png)


## step 11
### Build Android App

Open Android build using Android SDK>

$ cordova platform add android
$ ionic build android


## login page

 when we hit the ionic serve command in the terminal, it looks like the image shown below

![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp6/doccumentation/serve%20command.png)

after all the pages and buttons are added to the application, when we hit the ionic serve in the terminal run, the application will be deployed in the web on localhost 8100


![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp6/doccumentation/Screen%20Shot%202018-02-23%20at%203.54.39%20PM.png)


## register page

after the login page pops up we can see a signup button there, when we hit that one it will be redirected to the register page 

![](https://github.com/nlns3444/Advanced-Software-Engineering2018/blob/master/icp6/doccumentation/Screen%20Shot%202018-02-23%20at%203.55.06%20PM.png)


REFERENCE:

Framework Documentation:https://ionicframework.com/docs/intro/tutorial/

Ionic-1 Tutorials:https://www.youtube.com/watch?v=0jamhGf-8ww&list=PLYxzS__5yYQljbuGjaeugpqs9U07gS5P5&index=1





