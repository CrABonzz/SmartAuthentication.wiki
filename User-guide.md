# Usage:
1. Clone the repo
2. Install all library dependency using "pip install -r requirements.txt"
3. Run main.py
4. Enjoy the GUI

# Running examples
The first screen you'll see is:

![](https://github.com/CrABonzz/SmartAuthentication/blob/main/RunningExamples/main.PNG)

I'll show now the main flow, in the end I'll talk about some other flows that can occuer.

## Register and login
Since you don't have registered user, please add one:
1. Fill the user, email and password fields:

![](https://github.com/CrABonzz/SmartAuthentication/blob/main/RunningExamples/Register/register_no_checkbox.PNG)

Note: There are restrictions on the fields, look here to see example: TODO

2. You can leave the checkbox empty and add user only with regular password option (which is one by default).
You can also add any amount to multi-factor authentication, I recommend adding all, like this:

![](https://github.com/CrABonzz/SmartAuthentication/blob/main/RunningExamples/Register/register_yes_checkboxs.PNG)

3. Then press register.
* If you haven't chose any other graphical password, you done and have registered (with only text password).
* If you did chose some checkbox, now you'll start choosing each of the password.

4. Grid photo screen
In the beginning it will look empty, you can press some photos (remember them and the order).
The order of the photos you pressed is the password.

![](https://github.com/CrABonzz/SmartAuthentication/blob/main/RunningExamples/Register/photo_grid_screen.PNG)

5. After you pressed, the "Finished" button below will show you how many presses you did.

![](https://github.com/CrABonzz/SmartAuthentication/blob/main/RunningExamples/Register/photo_grid_screen_finished.PNG)

6. Then you'll get to the "Pixel" password page,

![](https://github.com/CrABonzz/SmartAuthentication/blob/main/RunningExamples/Register/pixels_screen.PNG)

Press some dots on the screen, those dots will be your password.

7. Then you'll get to the "Draw lines" password page:

![](https://github.com/CrABonzz/SmartAuthentication/blob/main/RunningExamples/Register/draw_screen_empty.PNG)

Press some cube, and then move the lines to more cubes and press it in order to pin point.
For example,

![](https://github.com/CrABonzz/SmartAuthentication/blob/main/RunningExamples/Register/draw_screen_lines.PNG)

8. Hit the register key and that's it:

![](https://github.com/CrABonzz/SmartAuthentication/blob/main/RunningExamples/Register/register_success.PNG)

9. Now you have registered user, and you want to test it, so close the register window (unless you want to add another user).
Enter the login page, and fill the user and email

![](https://github.com/CrABonzz/SmartAuthentication/blob/main/RunningExamples/Login/login_fields.PNG)

10. Enter only the text password

![](https://github.com/CrABonzz/SmartAuthentication/blob/main/RunningExamples/Login/text_password.PNG)

11. Then you'll get to every one of the graphical password the user has registered to. Enter the valid the password in each round and that's it. You'll git "Login Success" popup.

## More code flows
* If you failed entering right password, you'll get invalid password pop-up.
You can close it, and try again.
* On entering wrong username or email, there is a pop-up indicating that the user doesn't exist.
I don't tell the user which one is wrong, to prevent attacks.
* There are restrictions on the text password, presented here: [Authentication-methods](https://github.com/CrABonzz/SmartAuthentication/wiki/Authentication-methods)
* On many failed attempts, the user is blocked and an email is sent to the user's mail.
* On entering invalid password (not satisfying all the requirements), the user is asked to enter stronger password.
* On entering invalid email address (not satisfying the right regex), the user is asked to enter valid email.