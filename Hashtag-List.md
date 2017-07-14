* Route: /hashtag-list
* File Name: page-hashtag-list.html


The hashtag list presents a list of hashtags and for each hashtag the number of deals done is shown.

![](http://i.imgur.com/xLbkYla.jpg)
[Invision](https://projects.invisionapp.com/d/main#/console/11405131/241909869/preview)

*  My User Info 
     * `<display-my-info>`
     * Shown when the user has an account in local storage 
     * The component consists of a circular image, the user's name and the SWT balance. 

* Back Icon
     * Routing:  [Welcome](https://github.com/swarmcity/sc-boardwalk-production/wiki/Welcome)

* Filter List <== How does this work?

* Hashtag List
     * `<display-hashtag-list>`
     * `<display-location allowed="{{allowed}}">` in the page determinesthe routing
     * Routing: If the user has not previously granted access to the user's location then clicking a hashtag will ask the the user to [Approve Location](https://github.com/swarmcity/sc-boardwalk-production/wiki/Approve-Location) 
     * Routing: if the user has previosly agreed, clicking the hashtag takes the user to [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag)
