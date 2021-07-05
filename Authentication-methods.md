I will present you the implemented ways to authenticate a user.
The user registers with
# User 
* User name (no restrictions)
* Email (Should be valid email regex)
* Passwords

Multi-Factor passwords are integral part of our authentication methods nowadays.
The main way is sending the user some random number to his personal phone.

Another approach is graphical passwords. The main advantage of this passwords is that they use other part of your brain. 
The user needs to remember some photos, or regions inside image, or draw some shape.
The main disadvantage is that can be hard to remember many of those to many applications.

I wrote a pilot where the user can interact with some of those graphical password, so we get the feeling of this kind of authentication. 


# Passwords
## 1. Text password
This is the default authentication way and chosen by-default.
Valid password should contain:
* At least one digit
* At least one uppercase letter
* At least one lowercase letter
* At least one special symbol
* The length at least 6

## 2. Grid photos
The photos presented to the user are 9 random photos (from bigger bank), so every user has different photos.
The user should press few photos and remember the order.

![](https://github.com/CrABonzz/SmartAuthentication/blob/main/RunningExamples/Register/photo_grid_screen.PNG)

For example: "Fish", "Yahoo", "Fish". 
(Notice: A photo can be chosen more than once).

This authentication way is unique for the reason should remember small amount of photos, some icons.

## 3. Pixel
In this screen, the user presented with one big picture, and should choose few dots.
The user presses the screen in places he will remember.

![](https://github.com/CrABonzz/SmartAuthentication/blob/main/RunningExamples/Register/pixels_screen.PNG)

I store small circle around every chosen dot, and obviously not the pixel directly.
This way, the next the time tries to login, even if he pressed in the same place (but a little bit to right/left), I will pass it.
This authentication method is unique because the user should remember few places from a big photo.

## 4. Draw lines
The user presented with this grid:

![](https://github.com/CrABonzz/SmartAuthentication/blob/main/RunningExamples/Register/draw_screen_empty.PNG)

And he needs to press some initial point, then he moves the line to another cube he wants and presses the mouse again.
In the end, the user draws some lines, and gets to something like this:

![](https://github.com/CrABonzz/SmartAuthentication/blob/main/RunningExamples/Register/draw_screen_lines.PNG)

The user shouldn't remember the point he pressed, but only the cube.
This authentication method is unique because the user should draw some unique shape.