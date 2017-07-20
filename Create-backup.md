* Route: /create-backup
* File Name: create-backup.html

The page allows the user to enter an email address, and make a selection to email and/or download the wallet file. The user can then select to view the private key

![](http://i.imgur.com/Qg7v9CM.png)
[Invision](https://projects.invisionapp.com/d/main#/console/11405131/241042236/preview)


* Title
     * Text: "Send your wallet file to your email or choose the download option to start a direct download"

* Email entry
     * Black color centered text and underline
     * Validate is email 

* Button
     * Text: "send my wallet file"
     * Action: creates a mailto with file attachment, the user is taken to their email client
     * Route: [Account-Success](https://github.com/swarmcity/sc-boardwalk-production/wiki/Account-Success)

* Button
     * Text: "download my wallet file"
     * Action: download the file

* Horizontal Ruled line 

* Text Link
     * Text: "show my keys"
     * Blue color, no underline
     * Route: [My-Keys](https://github.com/swarmcity/sc-boardwalk-production/wiki/My-Keys)
   
