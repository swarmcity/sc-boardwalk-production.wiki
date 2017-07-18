`<display-hashtag-list>`

![](http://i.imgur.com/fkQ2XcG.png)

* Make a call to `<data-web3 id="web3">`
     * this.$.web3.hashtagList() returns an array of hash tags and the number of deals done for each

* Make a call to `<data-local-storage id="storage">`
     * this.$.storage.accountExists() returns the account object, which may have a location, if it doesn't send the user to /location

* Make a call to `<data-utility id="utility">`
     * this.$.utility.geoHashDistance(geoHashA, geoHashB) the distance in meters

* **Routing** When the user click on a hashtag we need to know if they need to allow us access to geo location or not to do this we will use `<data-local-storage>` to see if the user has accepted geolocartion before
     * Routing: If the user has not previously granted access to the user's location then clicking a hashtag will ask the the user to [Approve Location](https://github.com/swarmcity/sc-boardwalk-production/wiki/Approve-Location) 
     * Routing: if the user has previosly agreed, clicking the hashtag takes the user to [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag)