This page is identical to [Make backup](https://github.com/swarmcity/sc-boardwalk-production/wiki/Make-backup)
exept for the x-button routes to [My profile](https://github.com/swarmcity/sc-boardwalk-production/wiki/My-Profile)

The page allows the user to make a selection to email and/or download the wallet file. The user can select to view the private key.

This view is platform dependent: 
iOS cannot download directly. Depending on the platform we show one or two options and change the copy.

* **_Route:_ /make-backup-profile**
* **File Name: make-backup-profile.html**

![Make backup - mobile](https://i.imgur.com/z0OVjDm.png)
![Make backup - desktop](https://i.imgur.com/tEgp6k7.png)

[ > clickmodel in invision](https://projects.invisionapp.com/d/main#/console/11599889/244956780/preview)

***

This page contains:

* **(CLICKABLE) X-mark (grey4, small):**
    * _Routing_: [Stop signup](https://github.com/swarmcity/sc-boardwalk-production/wiki/Stop-Signup)
* **Title (main-title1, grey3b):** "Make a backup."
* **Warning Box**
     * **icon(Alert, blue, normal)**
     * **Bodytext (body-bold, grey4):** "There are no central servers on which accounts are stored.  This means you are responsible for your own account at all times. Your backup is encrypted with your current password."


* **(CLICKABLE)Big Text Button (blue, full white bg):** "email my file"
     * Action: creates a mailto with file attachment, the user is taken to their email client
     * _Route:_ [email Success](https://github.com/swarmcity/sc-boardwalk-production/wiki/Email-Success)

* **(CLICKABLE)Big Text Button (blue, full white bg):** "download my file" > **(this btn doesn't appear on ios!)**
     * Action: download the file
     * _Route:_ [Download Success](https://github.com/swarmcity/sc-boardwalk-production/wiki/Download-Success)

* **Link (blue):** "show my keys"
     * Route: [My Keys](https://github.com/swarmcity/sc-boardwalk-production/wiki/My-Keys)

***

Extra Non-visible Design-info:

* on desktop, align all elements to the left
* on desktop, the alert-icon is aligned to the left of the text, instead of above it. It is also "in" the white box, instead of half above it.
