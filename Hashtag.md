This page is used to display the deals on a certain hashtag. The deals can be filtered. The user can also create a new deal on this hashtag.

* **File Name: page-hashtag.html**
* **_Route_: /hashtag/`<selected>`**

***

#### Without account
![Hashtaglist - mobile](http://i.imgur.com/zDPCtz3.png)
[Invision](https://projects.invisionapp.com/d/main#/console/11405131/241909866/preview)
![Hashtaglist - desktop](http://i.imgur.com/ibQ6oxK.png)

#### No deals 
![Hashtag no deals - mobile](http://i.imgur.com/TNKdRjZ.png)
![Hashtag no deals - desktop](http://i.imgur.com/f3lUtoc.png)

#### With account
![Hashtaglist with account - mobile](http://i.imgur.com/bO0c1Zk.png)
![Hashtaglist with account - desktop](http://i.imgur.com/vaxPfSM.png)


***

This page contains:

* **`<display-my-info>`:** > more info on the [display-my-info component-page](https://github.com/swarmcity/sc-boardwalk-production/wiki/Display-My-Info)

* **(CLICKABLE) arrowleft-icon - grey4, normal:** serves as a back-button
     * _Routing_:[Hashtag List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List)
* **Big Hashtag (main-title2, grey4):** is the title of the hashtag the user is on
* **`<display-hashtag-about>`:** toggle the 'about'-information of a certain hashtag
* **`<display-filter-deals>`:** filters the deals in `<display-hashtag-deals>`
* **`<display-hashtag-deals>`:** show all the deals on this specific hashtag
* **(CLICKABLE) `<display-deal-btn>`:** is tapped when the user wants to create a deal on this hashtag
     * _Routing_:[New Request](https://github.com/swarmcity/sc-boardwalk-production/wiki/new-request)

***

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

***

Extra non-visible design-information
* Sticky header. Contains of `<display-my-info>`, the arrowleft-icon (on the upper row), the big hashtag, `<display-hashtag-about>` and `<display-filter-deals>` (on the lower row). Header has the same bg as the total page. `<display-hashtag-deals>` is 100% width, scrolls "under the header"
* `<display-hashtag-deals>` has a desktop-specific styling > more info on the [display-hashtag-deals component-page](https://github.com/swarmcity/sc-boardwalk-production/wiki/Display-Hashtag-Deals)

***

Page specific transitions:

#### Hashtag > Hashtag List (8 animations in total)
* (_Hashtag List_) The words 'Filter-list' should appear:
    * check [Hashtag-List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) for this animation

* (_Hashtag List_) The Logout-icon appears while moving down a little:
    * check [Hashtag-List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) for this animation

*  (_Hashtag List_) All the hashtags in hashtaglist should come from the left and move right in of the view-port:
    * check [Hashtag-List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) for this animation

* (_Hashtag_) The +button should appear and move down a little:
    * from: {'opacity':'0'; 'transform':'translate(0)'};
    * to:  {'opacity':'1'; 'transform':'translateY(30px)'};
    * duration: 300
    * bezier curve: bezier(0.42,0,0.58,1)

* (_Hashtag_) The left-arrow icon should move out of viewport to the right:
    * from: {'transform':'translate(0)'};
    * to:  {'transform':'translateX(100px)'};
    * duration: 300
    * bezier curve: bezier(0.42,0,0.58,1)

* (_Hashtag_) The hashtag and hashtag-about should move out of viewport to the right:
    * from: {'transform':'translate(0)'};
    * to:  {'transform':'translateX(110%)'};
    * duration: 300
    * bezier curve: bezier(0.42,0,0.177,0.751)


* (_Hashtag_) The filter-deals should move out of viewport to the right:
    * from: {'transform':'translate(0)'};
    * to:  {'transform':'translateX(100px)'};
    * duration: 300
    * bezier curve: bezier(0.42,0,0.177,0.751)


* (_Hashtag_) The deals should move out of viewport to the right:
    * from: {'transform':'translate(0)'};
    * to:  {'transform':'translateX(100%)'};
    * duration: 300
    * bezier curve: bezier(0.42,0,0.177,0.751)

[Check out the video: 'Animation: Hashtaglist to Hashtag'](https://youtu.be/Omwhfi8ab-w)


#### Hashtag List > Hashtag (8 animations in total)
* (_Hashtag List_) The words 'Filter-list' should disappear:
    * check [Hashtag-List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) for this animation


* (_Hashtag List_) The Logout-icon disappears while moving up a little:
    * check [Hashtag-List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) for this animation


*  (_Hashtag List_) All the hashtags in hashtaglist should move left out of the view-port:
    * check [Hashtag-List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) for this animation

* (_Hashtag_) The +button should disappear and move up a little:
    * from: {'opacity':'1'; 'transform':'translate(0)'};
    * to:  {'opacity':'0'; 'transform':'translateY(-30px)'};
    * duration: 300
    * bezier curve: bezier(0.42,0,0.58,1)

* (_Hashtag_) The left-arrow icon should move in from the right:
    * from: {'transform':'translateX(100px)'};
    * to:  {'transform':'translate(0)'};
    * duration: 300
    * bezier curve: bezier(0.42,0,0.58,1)


* (_Hashtag_) The hashtag and hashtag-about should move in from the right:
    * from: {'transform':'translateX(100%)'};
    * to:  {'transform':'translate(0)'};
    * duration: 300
    * bezier curve: bezier(0.42,0,0.58,1)

* (_Hashtag_) The filter-deals should move in from the right:
    * from: {'transform':'translateX(100%)'};
    * to:  {'transform':'translate(0)'};
    * duration: 300
    * bezier curve: bezier(0.42,0,0.58,1)

* (_Hashtag_) The deals should move in from the right (further then the rest):
    * from: {'transform':'translateX(200%)'};
    * to:  {'transform':'translate(0)'};
    * duration: 300
    * bezier curve: bezier(0.42,0,0.58,1)

[Check out the video: 'Animation: Hashtaglist to Hashtag'](https://youtu.be/Omwhfi8ab-w)

#### Expand filter-deals (2 animations)
* (_page hashtag_) The menu should slide down:
    * from:
    * to:  
    * duration: 200ms
    * bezier curve: bezier(0.42,0,0.177,0.751)

* (_page hashtag_) The opacity of the hashtag-list itself should reduce to 20%:
    * from: {opacity:100%};
    * to: {opacity:20%};
    * duration: 100ms
    * bezier curve: bezier(0.42,0,0.177,0.751)

[Check out the video: 'Animation: display-filter-deals toggle'](https://youtu.be/unyL07Fven0)


#### Collapse filter-deals (2 animations)
* (_page hashtag_) The menu should slide up:
    * from:
    * to:  
    * duration: 200ms
    * bezier curve: bezier(0.42,0,0.177,0.751)

* (_page hashtag_) The opacity of the hashtag-list itself should increase to 100%:
    * from: {opacity:20%};
    * to: {opacity:100%};
    * duration: 100ms
    * bezier curve: bezier(0.42,0,0.177,0.751)

[Check out the video: 'Animation: display-filter-deals toggle'](https://youtu.be/unyL07Fven0)

#### Expand hashtag-about (2 animations)
* (_page hashtag_) The menu should slide down:
    * from:
    * to:  
    * duration: 200ms
    * bezier curve: bezier(0.42,0,0.177,0.751)

* (_page hashtag_) The opacity of the hashtag-list itself should reduce to 20%:
    * from: {opacity:100%};
    * to: {opacity:20%};
    * duration: 100ms
    * bezier curve: bezier(0.42,0,0.177,0.751)
[Youtube-link t.b.d.](yesyes)


#### Expand hashtag-about (2 animations) > if filter is open, then it should collaps when expanding the hashtag-about
* (_page hashtag_) The menu should slide up:
    * from:
    * to:  
    * duration: 200ms
    * bezier curve: bezier(0.42,0,0.177,0.751)

* (_page hashtag_) The opacity of the hashtag-list itself should increase to 100%:
    * from: {opacity:20%};
    * to: {opacity:100%};
    * duration: 100ms
    * bezier curve: bezier(0.42,0,0.177,0.751)

[Youtube-link t.b.d.](yesyes)


---
### Worker call:

## <a name="getDealList"></a>getDealList

**Expects:**

hashtag 0x...

**Returns:**

---

### Worker subscription:

## <a name="Deals"></a>Deals

**Expects:**

hashtag 0x...

**Returns:**


