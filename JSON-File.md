The page allows the user to select a JSON file.

* **File Name: json-file.html**
* **_Route_: /json-file**


**When no file is uploaded:**

![JSON I - Mobile](http://i.imgur.com/gIlZKP1.png)

![JSON I - Desktop](http://i.imgur.com/xIsFBop.png)

**When a file is uploaded:**

![JSON II - Mobile](http://i.imgur.com/MCXPjiQ.png)

![JSON II - Desktop](http://i.imgur.com/QOj9cNb.png)

[ > clickmodel in Invision](https://projects.invisionapp.com/d/main#/console/11599889/244956784/preview)


***

This page contains:

* **(CLICKABLE) X-mark (grey3, small):**
    * _Routing_: [Stop Signup](https://github.com/swarmcity/sc-boardwalk-production/wiki/stop-signup)
* **Title (main-title1, grey3b):** "Upload your account file."
* **(CLICKABLE) Big text button (full white, blue):** "select file" > is only visible when no file is uploaded. Tapping on this will open a browser window to locate the file
* **Filename (body-bold, grey4):** > is only visible when a file is uploaded.
* **(CLICKABLE) X-mark (normal, grey4):**  > is only visible when a file is uploaded. When tapped, it will remove the uploaded file and show the big text button 'select file' again.
* **(CLICKABLE) Big icon button (V-mark, blue):** > is only visible when a file is uploaded. Look at 'Extra non-visible design-info' for more info on where this leads when tapped
***

Extra non-visible design-info:

* On desktop, all elements align to the left
* Big icon button with blue V-mark - Routing (By Will):
     * if geth standard wallet is detected: Route:[Choose Username](https://github.com/swarmcity/sc-boardwalk-production/wiki/Choose-Username)
     * if arc-wallet is detected: Route:[Hashtag List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) user logged in, account locked
     * if sc account file is detected: Route:[Hashtag List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) user logged in, account locked 
