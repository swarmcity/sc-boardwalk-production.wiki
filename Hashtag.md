This page is used to display the deals on a certain hashtag. The deals can be filtered. The user also gets to possibility of creating a new deal on this hashtag.

* **File Name: page-hashtag.html**
* **_Route_: /hashtag/`<selected>`**


The page is split into 2 section top and Bottom. And a paper Fab is floating bottom right.

Hashtags have **requests** and **replies**

![](http://i.imgur.com/bqeKiVM.jpg)

[Invision](https://projects.invisionapp.com/d/main#/console/11405131/241909866/preview)

### Top

* **`<display-my-info>`**
* **Back**
* **About Hashtag**
     * Clicking the about hashtag will show and hide `<display-hashtag-about>`

* **Filter List**
     * Clicking the text link "Filter List" will show and hide `<display-distance-slider distance="{{distance}}">`


### Bottom

* `<display-deal-list distance="{{distance}}">`

* Paper Fab
The paper fab will link to two different location depending if the user has an account.

### Hashtag Data

```
{
                name: 'Pioneer',
                id: '8317d4c60a2fc3f1d586d2ca9d66b52f80a013c9',
                location: '9q8yfr43d4',
                deals: 230,
                description: 'pioneer is the first amazing hashtag',
                maintainer: 'pioneer is maintained by the hashtag commision',
                contact: [
                    {name: 'twitter', link: 'http://www.twitter.com/@pioneer'},
                    {name: 'facebook', link: 'http://www.facebook.com/pioneer'},
                ],
                items: [
                {
                    DealID: '1317d4c60a2fc3f1d586d2ca9d66b52f80a013c9',
                    location: '3q8yfr43d4',
                    time: 1500063570,
                    username: 'Arian Bronson',
                    reputation: 12,
                    avatar: 'QmVLDAhCY3X9P2uRudKAryuQFPM5zqA3Yij1dY8FpGbL7T',
                    description: 'Ride from literton buss stop to protest',
                    value: 5,
                },
                {
                    DealID: '1317d4c60a2fc3f1d586d2ca9d66b52f80a013c9',
                    location: '3q8yfr43d4',
                    time: 1500063570,
                    username: 'Arian Bronson',
                    reputation: 12,
                    avatar: 'QmVLDAhCY3X9P2uRudKAryuQFPM5zqA3Yij1dY8FpGbL7T',
                    description: 'Ride from literton buss stop to protest',
                    value: 5,
                },
                ],
            };
```

