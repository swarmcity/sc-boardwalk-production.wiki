* Route: /json-file

* File Name: json-file.html

The page allows the user to select a JSON file

![](http://i.imgur.com/3rUjQPm.png)
[Invision](https://projects.invisionapp.com/d/main#/console/11599889/244956784/preview)
![](http://i.imgur.com/QUErOkf.png)
[Invision](https://projects.invisionapp.com/d/main#/console/11599889/244956783/preview)

* X button
     * Route: [Stop Signup](https://github.com/swarmcity/sc-boardwalk-production/wiki/stop-signup)

* Title
     * Text: "Restore your account file"

* Button
     * Text: "Select your account file"

* Next Button
     * if geth standard wallet is detected: Route:[Choose Username](https://github.com/swarmcity/sc-boardwalk-production/wiki/Choose-Username)
     * if arc-wallet is detected: Route:[Hashtag List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) user logged in, account locked
     * if sc account file is detected: Route:[Hashtag List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) user logged in, account locked 
