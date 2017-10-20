The page informs the user they completed setting up an account. The avatar, username and public key of the new account is shown. The option is given to backup. 

* **Route: account-complete/**
* **File Name: account-complete.html**

![Account complete - mobile](https://i.imgur.com/SiGIwnC.png)
![Account complete - desktop](https://i.imgur.com/5bcww5J.png)

**When tapped on pubkey (more info below):**

![Account complete pubkey shown - mobile](https://i.imgur.com/buMb9rL.png)
![Account complete pubkey shown - desktop](https://i.imgur.com/xXcVZ5X.png)

**When tapped on "show private key":**

![Account complete private shown - mobile](https://i.imgur.com/X3KrOkn.png)
![Account complete private shown - desktop](https://i.imgur.com/US8Z5FJ.png)

[ > clickmodel in Invision](https://projects.invisionapp.com/d/main#/console/11599889/244956781/preview)

***

This page contains:

* **Title (main-title1, blue):** "Great!"
* **bodytext (body-bold, grey4):** "You now have a Swarm City account.  Let’s create a backup and you’re all set! "
* **avatar (90x90)**
* **username (body-bold, grey4)**
* **public key (small-light, grey2)** > check Extra Non-visible Design-info for more info
* **(CLICKABLE) Big Text Button (blue txt, full white bg):** "backup my wallet"
     * Route: [Make Backup](https://github.com/swarmcity/sc-boardwalk-production/wiki/Make-Backup)

***

Extra Non-visible Design-info:

* On desktop all elements align to the left
* On desktop username/pubkey is to the right of avatar
* Clicking the public key should show it in his full form. When the pubkey is shown, an x returns the pubkey to its default state. Also, when pubkey is shown, a link is shown that says 'show my private key' (> when tapping on this link, the link is replaced by the private key). See the screens for how it is arranged. 