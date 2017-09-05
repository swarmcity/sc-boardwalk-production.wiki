The page allows the  user to choose an avatar and a a username or cancel the account creation process.

* **_Route:_ /choose-avatar-and-username** (doublecheck?)
* **File Name: choose-avatar-and-username.html** (doublecheck?)

![Choose avatar and username - mobile](https://i.imgur.com/MaMxoxW.png)
![Choose avatar and username - desktop](https://i.imgur.com/lgoDXKc.png)


[> clickmodel in Invision](https://projects.invisionapp.com/d/main#/console/11599889/244956786/preview)

***

This page contains:

* **(CLICKABLE) X-mark (grey4, small):**
     * Route: [Stop signup](https://github.com/swarmcity/sc-boardwalk-production/wiki/Stop-Signup)

* **Title (main-title1, grey3b):** "Choose an avatar and a username."
* **(CLICKABLE) Default avatar (t.b.d.) (size= 90x90px) and upload icon (Arrow up, white, small, blue background):**
     * _Route:_ [Resize avatar](https://github.com/swarmcity/sc-boardwalk-production/wiki/resize-avatar)
* **(SELECTABLE) Inputfield:** label: username - value: default username (t.b.d.)
* **(CLICKABLE) Big icon button (next, blue, normal):**
     * _Route:_ [Password warning](https://github.com/swarmcity/sc-boardwalk-production/wiki/Password-Warning)

***

Extra non-visible design-info:
* On desktop, align all elements to the left
* On desktop, the inputfield should appear to the right of the avatar+upload
* On desktop, it's important that the height of the upperpart is givven a height in vh. That way, it is resilient to unexpected changes in viewport (in other words: once it changes to "wide-layout", it should arrange itself according to the vh of the viewport)
* Check [> clickmodel in Invision](https://projects.invisionapp.com/d/main#/console/11599889/244956786/preview) for the distance between the upload-icon and the avatar, it is intentionally that the icon 'overlays' the avatar