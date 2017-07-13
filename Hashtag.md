* Route: /hashtag/`<selected>`
* File Name: page-hashtag.html

The page is split into 2 section top and Bottom. And a paper Fab is floating bottom right

![](http://i.imgur.com/1vJ9KcF.jpg)

### Top

* if logged in show `<display-my-info>`
     * make a call to `<data-local-storage id="storage">`
     * this.$.storage.accountExists() returns tru or false if the account exists
* Back
* About Hashtag <=== How does this work?
* Filter List <=== How does this work?

### Bottom

* `<display-deal-list>`

* Paper Fab
The paper fab will link to two different location depending if the user has an account.
