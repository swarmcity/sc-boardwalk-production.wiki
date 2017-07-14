* Route: /hashtag-list
* File Name: page-hashtag-list.html


The hashtag list presents a list of hashtags and for each hashtag the number of deals done is shown.

![](http://i.imgur.com/shLzFgX.png)
[Invision](https://projects.invisionapp.com/d/main#/console/11405131/241909869/preview)


* **My User Info**
     * `<display-my-info>`
     * Shown when the user has an account in local storage 
     * The component consists of a circular image, the user's name and the SWT balance. 

* **Back Icon**
     * Routing:  [Welcome](https://github.com/swarmcity/sc-boardwalk-production/wiki/Welcome)

* **Filter List**
     * Clicking the text link "Filter List" will show and hide `<display-distance-slider distance="{{distance}}">`
     * filter by distance of the deals within each hashtag to the user
     * when more hashtags have deals in same location range, they get sorted by number of deals in hashtag
     * The filter feature will be useful when we have allot of hashtags and users but it's also allot of data to download at once. 

   

* **Hashtag List**
     * `<display-hashtag-list distance="{{distance}}" allowed="{{allowed}}">`

* **Routing** When the user click on a hashtag we need to know if they need to allow us access to geo location or not to do this we will use `<display-location allowed="{{allowed}}">` in the page determines the routing
     * Routing: If the user has not previously granted access to the user's location then clicking a hashtag will ask the the user to [Approve Location](https://github.com/swarmcity/sc-boardwalk-production/wiki/Approve-Location) 
     * Routing: if the user has previosly agreed, clicking the hashtag takes the user to [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag)


### Hashtag Data

```
        name: 'Pioneer'
        hashtagID: '8317d4c60a2fc3f1d586d2ca9d66b52f80a013c9'
        location: '9q8yfr43d4'
        deals: 230,
        description: 'pioneer is the first amazing hashtag',
        contact:[
           {name: 'twitter', link: 'http://www.twitter.com/@pioneer'},
           {name: 'facebook', link: 'http://www.facebook.com/pioneer'},
        ],
        deals:[
           {
              DealID: '1317d4c60a2fc3f1d586d2ca9d66b52f80a013c9', 
              location: '3q8yfr43d4'
              time: 1500063570,
              username: 'Arian Bronson'
              reputation: 12
              avatar: 'QmVLDAhCY3X9P2uRudKAryuQFPM5zqA3Yij1dY8FpGbL7T',
              description: 'Ride from literton buss stop to protest'
              value: 5
           },
           {
              DealID: '1317d4c60a2fc3f1d586d2ca9d66b52f80a013c9', 
              location: '3q8yfr43d4'
              time: 1500063570,
              username: 'Arian Bronson'
              reputation: 12
              avatar: 'QmVLDAhCY3X9P2uRudKAryuQFPM5zqA3Yij1dY8FpGbL7T',
              description: 'Ride from literton buss stop to protest'
              value: 5
           },
        ],
```
_time, username, reputation, avatar, description and value, are not required and we could make a second http request for this data on hashtag. But if we are getting a big chunk of data should we get all we need in one shot??_

### Smart Contract

Every time a new deal is done, some process generates and publishes this data file for the hashtag, sort of like a cache. It seems we need to create a trusted authority layer, to prevent non-authorities from polluting the cache