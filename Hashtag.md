* Route: /hashtag/`<selected>`
* File Name: page-hashtag.html

The page is split into 2 section top and Bottom. And a paper Fab is floating bottom right

![](http://i.imgur.com/bqeKiVM.jpg)

[Invision](https://projects.invisionapp.com/d/main#/console/11405131/241909866/preview)

### Top

* `<display-my-info>`
* Back
* About Hashtag
     * `<display-hashtag-about>`
     * The hashtag has an ipfs JSON object with a description and and a contact array, the array consists of objects with name and link data.


In it is a description and an array of contact points (twitter, facebook, slack, email...)


* Filter List
     * The filter enables the user to set a geographical range to filter items "near me" or "worldwide"  
     * `<display-distance-slider distance="{{distance}}">`
     * Clicking here will open a slider that allows the user to select a distance, from 5km to Worldwide. As the user changes the slider, the list of hashtags will change instantly.


### Bottom

* `<display-deal-list>`

* Paper Fab
The paper fab will link to two different location depending if the user has an account.

### Hashtag Data

```
        name: 'Pioneer'
        id: '8317d4c60a2fc3f1d586d2ca9d66b52f80a013c9'
        location: '9q8yfr43d4'
        deals: 230,
        description: 'pioneer is the first amazing hashtag',
        contact:[
           {name: 'twitter', link: 'http://www.twitter.com/@pioneer'},
           {name: 'facebook', link: 'http://www.facebook.com/pioneer'},
        ],

