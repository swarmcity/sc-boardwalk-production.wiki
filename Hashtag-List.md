The hashtag list presents a list of hashtags and for each hashtag the number of deals done is shown.

* **File Name: page-hashtag-list.html**
* **_Route_: /hashtag-list**

***
#### Without account:

![Hashtaglist, no account - Mobile](http://i.imgur.com/UpSLQWb.png)
[Invision](https://projects.invisionapp.com/d/main#/console/11405131/241909869/preview)

![Hashtaglist, no account - Desktop](http://i.imgur.com/V1xZAD1.png)

#### With account:
![Hashtaglist - Mobile](http://i.imgur.com/DdUPAFD.png)

![Hashtaglist - Desktop](http://i.imgur.com/b9IC6ge.png)


***

This page contains:

* **`<display-my-info>`:** > more info on the [display-my-info component-page](https://github.com/swarmcity/sc-boardwalk-production/wiki/Display-My-Info)

* **(CLICKABLE) Logout-icon - grey4, normal:** serves as a back-button
     * _Routing_:  [Welcome](https://github.com/swarmcity/sc-boardwalk-production/wiki/Welcome)

* **`<display-filter-list>`:** serves as a toggle to show/hide the slider within `<display-filter-list distance="{{distance}}" path="{{path}}" account="{{account}}">` > more info on the [display-distance-slider component-page](https://github.com/swarmcity/sc-boardwalk-production/wiki/Distance-Slider)
     
* **`<display-hashtag-list distance="[[distance]]" path="{{path}}" account="[[account]]">`:** > more info on the [display-hashtag-list component-page](https://github.com/swarmcity/sc-boardwalk-production/wiki/Display-Hashtag-List)



***

Hashtag Data


```
{
        name: 'Pioneer'
        hashtagID: '8317d4c60a2fc3f1d586d2ca9d66b52f80a013c9'
        location: '9q8yfr43d4'
        deals: 230,
        description: 'pioneer is the first amazing hashtag'
},
```


***

Extra non-visible design-information
* Sticky header. Contains of `<display-my-info>`, the logout-icon and `<display-filter-list>`. Header has the same bg as the total page. `<display-hashtag-list>` is 100% width, scrolls "under the header"
* `<display-hashtag-list>` has a desktop-specific styling > more info on the [display-hashtag-list component-page](https://github.com/swarmcity/sc-boardwalk-production/wiki/Display-Hashtag-List)
* distance `<display-my-info>` to `<display-filter-list>`: mobile: 50px - desktop: 100px

***

Page transitions:

#### Welcome > Hashtag List (6 animations - 7 if account is found)
* (_Welcome-page_) The yellow part should slide up:
    * check [Welcome](https://github.com/swarmcity/sc-boardwalk-production/wiki/Welcome) for this animation

* (_Welcome-page_) The white part should slide down:
    * check [Welcome](https://github.com/swarmcity/sc-boardwalk-production/wiki/Welcome) for this animation

* (_Welcome-page_) The grey part should slide down as well (not visible but just in case):
    * check [Welcome](https://github.com/swarmcity/sc-boardwalk-production/wiki/Welcome) for this animation

*  (_/htg-view-list-page_) fade-in and move-up of hashtaglist:
    * from: {'opacity':'0'; 'transform':'translate(0)'};
    * to:  {'opacity':'1'; 'transform':'translateY(-100px)'};
    * duration: 200
    * delay: 100
    * bezier curve: bezier(0.42,0,0.58,1)


*  (_/htg-view-list-page_) fade-in of logouticon:
    * from: {'opacity':'0'};
    * to:  {'opacity':'1'};
    * duration: 200
    * delay: 100
    * bezier curve: bezier(0.42,0,0.58,1)

*  (_/htg-view-list-page_) fade-in of filter list:
    * from: {'opacity':'0'};
    * to:  {'opacity':'1'};
    * duration: 200
    * delay: 100
    * bezier curve: bezier(0.42,0,0.58,1)


*  (_/htg-view-list-page_) if account is found, the display-my-info should appear and move down:
    * from: {'opacity':'0'; 'transform':'translate(0)'};
    * to:  {'opacity':'1'; 'transform':'translateY(30px)'};
    * duration: 200
    * delay: 100
    * bezier curve: bezier(0.42,0,0.58,1)

[Check out the video: 'Animation: Welcome to Hashtaglist'](https://youtu.be/B5BohAIGvKw)



#### Hashtag List > Welcome (6 animations, 7 if account is found)
* (_Welcome-page_) The yellow part should slide up:
    * check [Welcome](https://github.com/swarmcity/sc-boardwalk-production/wiki/Welcome) for this animation

* (_Welcome-page_) The white part should slide down:
    * check [Welcome](https://github.com/swarmcity/sc-boardwalk-production/wiki/Welcome) for this animation

* (_Welcome-page_) The grey part should slide up as well (not visible but just in case):
    * check [Welcome](https://github.com/swarmcity/sc-boardwalk-production/wiki/Welcome) for this animation

*  *  (_/htg-view-list-page_) fade-out and move-down of hashtaglist:
    * from: {'opacity':'1'};
    * to:  {'opacity':'0'};
    * duration: 300
    * delay: 150
    * bezier curve: bezier(0.42,0,0.58,1)

*  (_/htg-view-list-page_) fade-out of logouticon:
    * from: {'opacity':'1'};
    * to:  {'opacity':'0'};
    * duration: 200
    * delay: 100
    * bezier curve: bezier(0.42,0,0.58,1)

*  (_/htg-view-list-page_) fade-out of filter list:
    * from: {'opacity':'1'};
    * to:  {'opacity':'0'};
    * duration: 200
    * delay: 100
    * bezier curve: bezier(0.42,0,0.58,1)

*  (_/htg-view-list-page_) if account is found, the display-my-info should disappear and move up:
    * from: {'opacity':'1'; 'translate':'transform(0)'};
    * to:  {'opacity':'0';  'translate':'transformY(-50px)'};
    * duration: 200
    * delay: 100
    * bezier curve: bezier(0.42,0,0.58,1)

[Check out the video: 'Animation: Welcome to Hashtaglist'](https://youtu.be/B5BohAIGvKw)


#### Hashtag List > Hashtag (8 animations in total)
* (_Hashtag List_) The words 'Filter-list' should disappear:
    * from: {'opacity':'1'};
    * to:  {'opacity':'0'};
    * duration: 100
    * bezier curve: bezier(0.42,0,0.177,0.751)

* (_Hashtag List_) The Logout-icon disappears while moving up a little:
    * from: {'opacity':'1'; 'transform':'translate(0)'};
    * to:  {'opacity':'0'; 'transform':'translateY(-30px)'};
    * duration: 100
    * bezier curve: bezier(0.42,0,0.177,0.751)

*  (_Hashtag List_) All the hashtags in hashtaglist should move left out of the view-port:
    * from: {'transform':'translate(0)'};
    * to:  {'transform':'translateX(-100%)'};
    * duration: 300
    * bezier curve: bezier(0.42,0,0.177,0.751)

* (_Hashtag_) The +button should appear and move down a little:
    * check [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag) for this animation

* (_Hashtag_) The left-arrow icon should move in from the right:
    * check [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag) for this animation

* (_Hashtag_) The hashtag and hashtag-about should move in from the right:
    * check [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag) for this animation

* (_Hashtag_) The filter-deals should move in from the right:
    * check [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag) for this animation

* (_Hashtag_) The deals should move in from the right (further then the rest):
    * check [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag) for this animation

[Check out the video: 'Animation: Hashtaglist to Hashtag'](https://youtu.be/Omwhfi8ab-w)



#### Hashtag > Hashtag List (8 animations in total)
* (_Hashtag List_) The words 'Filter-list' should appear:
    * from: {'opacity':'0'};
    * to:  {'opacity':'1'};
    * duration: 100
    * bezier curve: bezier(0.42,0,0.177,0.751)

* (_Hashtag List_) The Logout-icon appears while moving down a little:
    * from: {'opacity':'0'; 'transform':'translate(0)'};
    * to:  {'opacity':'1',  'transform':'translateY(30px)'};
    * duration: 100
    * bezier curve: bezier(0.42,0,0.177,0.751)

*  (_Hashtag List_) All the hashtags in hashtaglist should come from the left and move right in of the view-port:
    * from: {'transform':'translateX(-100%)'};
    * to:  {'transform':'translate(0)'};
    * duration: 300
    * bezier curve: bezier(0.42,0,0.177,0.751)

* (_Hashtag_) The +button should disappear and move up a little:
    * check [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag) for this animation

* (_Hashtag_) The left-arrow icon should move out of viewport to the right:
    * check [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag) for this animation

* (_Hashtag_) The hashtag and hashtag-about should move out of viewport to the right:
    * check [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag) for this animation

* (_Hashtag_) The filter-deals should move out of viewport to the right:
    * check [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag) for this animation

* (_Hashtag_) The deals should move out of viewport to the right:
    * check [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag) for this animation

[Check out the video: 'Animation: Hashtaglist to Hashtag'](https://youtu.be/Omwhfi8ab-w)


#### Expand filter-list (2 animations)
* (_page hashtag list_) The menu should slide down:
    * from:
    * to:  
    * duration: 200ms
    * bezier curve: bezier(0.42,0,0.177,0.751)

* (_page hashtag list_) The opacity of the hashtag-list itself should reduce to 20%:
    * from: {opacity:1};
    * to: {opacity:0.2};
    * duration: 100ms
    * bezier curve: bezier(0.42,0,0.177,0.751)

[Check out the video: 'Animation: display-filter-deals toggle'](https://youtu.be/iVN0T2N9haU)


#### Collapse filter-list (2 animations)
* (_page hashtag list_) The menu should slide up:
    * from:
    * to:  
    * duration: 200ms
    * bezier curve: bezier(0.42,0,0.177,0.751)

* (_page hashtag list_) The opacity of the hashtag-list itself should increase to 100%:
    * from: {opacity:0.2};
    * to: {opacity:1};
    * duration: 100ms
    * bezier curve: bezier(0.42,0,0.177,0.751)

[Check out the video: 'Animation: display-filter-deals toggle'](https://youtu.be/iVN0T2N9haU)


---

### Worker call:

## <a name="getHashtagList"></a> getHashtagList

**Expects:**

**Returns:**


### Worker subscription:

## <a name="Hashtags"></a> Hashtags

**Topic:**

**Returns:**


