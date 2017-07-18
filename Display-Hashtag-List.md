`<display-hashtag-list>`

![](http://i.imgur.com/fkQ2XcG.png)

* Make a call to `<data-web3 id="web3">`
     * this.$.web3.hashtagList() returns an array of hash tags and the number of deals done for each

* Make a call to `<data-local-storage id="storage">` with this.$.storage.accountExists() 
     * This returns the account object, which will have a location or be false
     * If it's false send the user to location/ with `this.path = 'location/'`
     * Make the account object available with this.account as we will need it in routing thats detailed below

* These 2 above can both be called at the same time with [Promise.all](https://developers.google.com/web/fundamentals/getting-started/primers/promises)

* As soon as we have both a user location and the array of hashtags,
     * Make an empty array
     * Inside a loop, call to `<data-utility id="utility">` this.$.utility.geoHashDistance(geoHashA, geoHashB) 
     * Push the results into the empty array, 
     * The results are the distance in meters between each hashtag and the user. 
     * Compare this distance to the distance the user selected in the paper slider
     * Filter the list of hashtags with dom-repeat filter and sort (sort by the number of deals)
     * Remember the slider has only 6 settings, these can be hard coded. Make a switch statement.

* **Routing** When the user click on a hashtag we need to know if they need to allow us access to geo location or not to do this we will use this.account to see if the user has accepted geolocartion before
     * Routing: If the user has not previously granted access to the user's location then clicking a hashtag will take the the user to [Location](https://github.com/swarmcity/sc-boardwalk-production/wiki/Location) 
     * Routing: if the user has previosly agreed, clicking the hashtag takes the user to [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag)
     * you can find which one was selected by attaching an on-click event to each hash tag to cal a function with an event as the argument, then check `event.model.__data.index` to find out which one was clicked, you can se an example in the language display 