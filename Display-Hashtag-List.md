![display-hashtag-list](http://i.imgur.com/BR9Nl6p.png)

This component shows a list of hashtag with some extra info (= how many deals done) on these hashtags.

* **File Name: display-hashtag-list.html**
* **Appears on:[Hashtaglist](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List)**

***

This component contains:
* **repeater of hashtags**
* **(CLICKABLE) each hashtag:**
     * hashtagtitle (main-title2, grey4)
     * extra info (small-light, grey3)
     * Next-icon (small, grey4) 

***

Clicking on a hashtag:

When the user click on a hashtag we need to know if they need to allow us access to geo location or not to do this we will use this.account to see if the user has accepted geolocartion before:

     * _Routing:_ If the user has not previously granted access to the user's location then clicking a hashtag will take the the user to [Location](https://github.com/swarmcity/sc-boardwalk-production/wiki/Location) 

     * _Routing:_ if the user has previosly agreed, clicking the hashtag takes the user to [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag)

(You can find which one was selected by attaching an on-click event to each hash tag to cal a function with an event as the argument, then check `event.model.__data.index` to find out which one was clicked, you can se an example in the language display.)


***


* Make a call to `<data-web3 id="web3">`
     * this.$.web3.hashtagList() returns an array of hash tags and the number of deals done for each

* As soon as we have both a user location and the array of hashtags,
     * Make an empty array
     * Inside a loop, call to `<data-utility id="utility">` this.$.utility.geoHashDistance(geoHashA, geoHashB) 
     * Push the results into the empty array, 
     * The results are the distance in meters between each hashtag and the user. 
     * Compare this distance to the distance the user selected in the paper slider
     * Filter the list of hashtags with dom-repeat filter and sort (sort by the number of deals)
     * Remember the slider has only 6 settings, these can be hard coded. Make a switch statement.
