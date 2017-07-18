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
     * Clicking the text link "Filter List" will show and hide the slider within `<display-distance-slider distance="{{distance}}" path="{{path}}" account="{{account}}">`
     * First filter hashtags by distance.
     * Then order the remaining hashtags by the number of deals within each hashtag.
     * If the the user has not yet allowed access to the geo location then take the user to /location/hashtag-list, once completed the user will be returned here 

* **Hashtag List**
     * `<display-hashtag-list distance="[[distance]]" path="{{path}}" account="[[account]]">`


### Hashtag Data

```
        name: 'Pioneer'
        hashtagID: '8317d4c60a2fc3f1d586d2ca9d66b52f80a013c9'
        location: '9q8yfr43d4'
        deals: 230,
        description: 'pioneer is the first amazing hashtag'
```


