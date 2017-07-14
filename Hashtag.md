* Route: /hashtag/`<selected>`
* File Name: page-hashtag.html

The page is split into 2 section top and Bottom. And a paper Fab is floating bottom right

![](http://i.imgur.com/bqeKiVM.jpg)

[Invision](https://projects.invisionapp.com/d/main#/console/11405131/241909866/preview)

### Top

* `<display-my-info>`
* Back
* About Hashtag
The hashtag has an ipfs object containing the metadata. In it is a description and an array of contact points (twitter, facebook, slack, email...)


* Filter List
     * The filter enables the user to set a geographical range to filter items "near me" or "worldwide"  
     * `<display-distance-slider distance="{{distance}}">`
     * Clicking here will open a slider that allows the user to select a distance, from 5km to Worldwide. As the user changes the slider, the list of hashtags will change instantly.


### Bottom

* `<display-deal-list>`

* Paper Fab
The paper fab will link to two different location depending if the user has an account.
