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

Page specific transitions:

#### Expand filter-list (2 animations)
* (_page hashtag list_) The menu should slide down:
    * from:
    * to:  
    * duration: 200ms
    * bezier curve: bezier(0.42,0,0.177,0.751)

* (_page hashtag list_) The opacity of the hashtag-list itself should reduce to 20%:
    * from: {opacity:100%};
    * to: {opacity:20%};
    * duration: 100ms
    * bezier curve: bezier(0.42,0,0.177,0.751)


#### Collapse filter-list (2 animations)
* (_page hashtag list_) The menu should slide down:
    * from:
    * to:  
    * duration: 200ms
    * bezier curve: bezier(0.42,0,0.177,0.751)

* (_page hashtag list_) The opacity of the hashtag-list itself should increase to 100%:
    * from: {opacity:20%};
    * to: {opacity:100%};
    * duration: 100ms
    * bezier curve: bezier(0.42,0,0.177,0.751)

