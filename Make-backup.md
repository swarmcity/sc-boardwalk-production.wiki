* Route: /make-backup
* File Name: make-backup.html

This view is platform dependent: 
iOS cannot download directly. Depending on the platform we show one or two options and change the copy.

The page allows the user to enter an email address, and make a selection to email and/or download the wallet file. The user can then select to view the private key

![](http://i.imgur.com/DfTba91.png)
[Invision](https://projects.invisionapp.com/d/main#/console/11405131/241042236/preview)

* X button
     * Route: [Stop signup](https://github.com/swarmcity/sc-boardwalk-production/wiki/Stop-Signup)

* Title 
     * Text: "Send your account file to your email or choose the download option to start a direct download"

* Title alt
     * Text: "Send your account file to your email"

* Email entry
     * Black color centered text and underline
     * Validate is email 

* Button 
     * Text: "email my account file"
     * Action: creates a mailto with file attachment, the user is taken to their email client
     * Route: [Account Success](https://github.com/swarmcity/sc-boardwalk-production/wiki/Account-Success)

* Button (not ios)
     * Text: "download my wallet file"
     * Action: download the file
     * Route: [Account Success](https://github.com/swarmcity/sc-boardwalk-production/wiki/Account-Success)

* Horizontal Ruled line 

* Text Link
     * Text: "show my keys"
     * Blue color, no underline
     * Route: [My Keys](https://github.com/swarmcity/sc-boardwalk-production/wiki/My-Keys)
   
