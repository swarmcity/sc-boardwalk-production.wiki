The page allows the user to paste a private key to be used for restoring an account.

* **File Name: private-key.html**
* **_Route_: /private-key**

![Private key - Mobile](http://i.imgur.com/MnuL1aA.png)

![Private key - Desktop](http://i.imgur.com/5K0yC9e.png)

[ > clickmodel in Invision](https://projects.invisionapp.com/d/main#/console/11599889/244956785/preview)


**behaviour when private key is entered:**

![Private key with pk - Mobile](http://i.imgur.com/q9QYAxT.png)


**behaviour when what is entered is to short to be a pk:**

![Private key pk to short - Mobile](http://i.imgur.com/yjDcScP.png)


***

This page contains:

* **(CLICKABLE) X-mark (grey3, small):**
    * _Routing_: [stop-signup](https://github.com/swarmcity/sc-boardwalk-production/wiki/Stop-Signup)
* **Title (main-title1, grey3b):** "Submit your private key."
* **(CLICKABLE) Inputfield:** "label: Private key?"
* **!OPTIONAL: errormsg (body-bold, red) ** > check 'extra non-visible design-info' for more info
* **!OPTIONAL: full private key (small-light, grey4) ** > check 'extra non-visible design-info' for more info
* **(CLICKABLE) Link (blue):** "scan QR code" > leads to QR code scanner on device
    * _Routing_: t.b.d.
* **(CLICKABLE) Icon button (V-mark, blue):** is disabled until a valid private key is entered
     * Route: [Choose-Avatar-and-Username](https://github.com/swarmcity/sc-boardwalk-production/wiki/Choose-avatar-and-Username)
***

Extra non-visible design-info:

* When something is entered that is to short to be a private key, the errormsg will be visible
* When a valid private key is entered, it is showed below in his full length. Use CSS-wordbreak to make sure the full key is shown and it doesn't "stick outside" of the layout.
* When a valid private key is entered, the V-mark icon-button is enabled

* On desktop, all elements align to the left
* This layout looks similar to pages of the stop-signup-type, but is different in that the bottom part can vary in height (when a key is pasted, when the errormsg is visible or not, ...) so I would only define the upperpart. Upperpart mobile: 40vh, upperpart desktop: 50vh. The title should be align vertical + end-justified (so that it floats to the bottom of the div) with a bottom padding of 10vh.