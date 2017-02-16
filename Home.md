## Welcome to the ASE_Assignment4 wiki!

The main objective of this assignment is to provide an overview on creating a native android application using android studio. The application uses the help of "Speech to Text Google API" to convert the speech of the user to text. The speech made by the user is taken as input and is converted to text, which is then displayed on the screen.

## Android Application 

### Application:

The app icon is the image given to the android application and in the menu the app looks like below.

![appicon](https://github.com/kalyankilaru/ASE_Assignment4/blob/master/Documentation/Screenshots/appicon.png)


![apps search](https://github.com/kalyankilaru/ASE_Assignment4/blob/master/Documentation/Screenshots/appsearch.png)

### Login Screen:

On launching the application,the first screen is the Login page.
Initially, any new user must register into the application by adding their Username/Email address and setting up a password.

![Sign in](https://github.com/kalyankilaru/ASE_Assignment4/blob/master/Documentation/Screenshots/signin.png)


![Sign in Error](https://github.com/kalyankilaru/ASE_Assignment4/blob/master/Documentation/Screenshots/signinerror.png)

### Sign Up Screen:

This screen consists of the basic details like Username,Email and password. Once the user signed up in to the account,the user will be navigated to the home screen.

![Sign up](https://github.com/kalyankilaru/ASE_Assignment4/blob/master/Documentation/Screenshots/signup.png)

If the user does not enter valid details then the Error message will be display. It checks for a proper Email address, both password and confirm password are equal and also all the fields are not empty.

![Sign up error](https://github.com/kalyankilaru/ASE_Assignment4/blob/master/Documentation/Screenshots/signuperror.png)


![Sign up Error2](https://github.com/kalyankilaru/ASE_Assignment4/blob/master/Documentation/Screenshots/signuperror2.png)

### Speech To Text Screen:

Once the user logged or registered in to the application the home page is displayed, where the speech is converted to text and is displayed.

![Home page](https://github.com/kalyankilaru/ASE_Assignment4/blob/master/Documentation/Screenshots/speechtotext.png)

To speak the user need to press the Speech to Text button and it then generates a popup, where the voice is taken as input. This is achieved through the Google Speech to Text API.

![Speak](https://github.com/kalyankilaru/ASE_Assignment4/blob/master/Documentation/Screenshots/speak.png)

If there is any error or if it cannot recognize the voice properly it then displays a message as shown below. The user then needs to try again by pressing this icon.

![Try Again](https://github.com/kalyankilaru/ASE_Assignment4/blob/master/Documentation/Screenshots/tryagain.png) 

### Speech To Text Output:

After the Speech which is taken as input it then displays the speech in the text format.

![Text output](https://github.com/kalyankilaru/ASE_Assignment4/blob/master/Documentation/Screenshots/textoutput.png) 