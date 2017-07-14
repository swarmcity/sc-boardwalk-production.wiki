* Route: /hashtag-list
* File Name: page-hashtag-list.html


The hashtag list presents a list of hashtags and for each hashtag the number of deals done is shown.

![](http://i.imgur.com/shLzFgX.png)
[Invision](https://projects.invisionapp.com/d/main#/console/11405131/241909869/preview)

*  My User Info 
     * `<display-my-info>`
     * Shown when the user has an account in local storage 
     * The component consists of a circular image, the user's name and the SWT balance. 

* Back Icon
     * Routing:  [Welcome](https://github.com/swarmcity/sc-boardwalk-production/wiki/Welcome)

* Filter List
     * `<display-distance-slider distance="{{distance}}">`
     * Clicking here will open a slider that allows the user to select a distance, from 5km to Worldwide. As the user changes the slider, the list of hashtags will change instantly.

* Hashtag List
     * The filter enables the user to set a geographical range to filter items "near me" or "worldwide"  
     * `<display-hashtag-list distance="{{distance}}">`
     * `<display-location allowed="{{allowed}}">` in the page determinesthe routing
     * Routing: If the user has not previously granted access to the user's location then clicking a hashtag will ask the the user to [Approve Location](https://github.com/swarmcity/sc-boardwalk-production/wiki/Approve-Location) 
     * Routing: if the user has previosly agreed, clicking the hashtag takes the user to [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag)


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

