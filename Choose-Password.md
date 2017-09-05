The page allows the user to enter a password of any length, and confirm the password.

* **_Route:_ choose-password/**
* **File Name: choose-password.html**

![Choose passw - mobile](https://i.imgur.com/KcvavbG.png)
![Choose passw - desktop](https://i.imgur.com/TyISRii.png)
[> clickmodel in invision](https://projects.invisionapp.com/d/main#/console/11599889/244956782/preview)

***

This page contains:


* **(CLICKABLE) X-mark (grey4, small):**
     * Route: [Stop signup](https://github.com/swarmcity/sc-boardwalk-production/wiki/Stop-Signup)

* **Title (main-title1, grey3b):** "Choose a password"

* **Password Input** > label: "Password?"
* **Confirm Password Input** > label: "Confirm password?"

* **(OPTIONAL) Error Label (body-bold, red)**: "The passwords don't match." > check Extra Non-visible Design-info for more info

* **(CLICKABLE) Icon button (Next,blue):**
     * Route: [Account complete](https://github.com/swarmcity/sc-boardwalk-production/wiki/Account-Complete)
     

***

Extra non-visible design-info:

* on desktop, align all elements to the left
* the errormsg is default not visible. When the 'confirm-password'-inputfield gets unfocused, a check should happen to see if the 2 passwords match: if this is not the case, the errormsg will appear.