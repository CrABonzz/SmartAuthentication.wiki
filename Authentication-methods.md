I will present you the implemented ways to authenticate a user.
The user registers with
# User 
* User name (no restrictions)
* Email (Should be valid email regex)
* Passwords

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

![](https://github.com/CrABonzz/SmartAuthentication/blob/main/RunningExamples/Register/photo_grid_screen.PNG)

The photos presented to the user are 9 random photos (of bigger bank), so every user has different photos.
The user should press few photos and remember the order.


For example: "Fish", "Yahoo", "Fish". 
(Notice: A photo can be chosen more than once).