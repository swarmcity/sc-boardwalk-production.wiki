![display-hashtag-list](http://i.imgur.com/FJK0W5V.png)

This component shows a list of deals on a hashtag.

* **File Name: display-hashtag-deals.html**
* **Appears on:[Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag)**

***

This component contains:
* **repeater of deals**
* **(CLICKABLE) each deal:**
     * Avatar of requester (30px x 30px)
     * Date, time (smallest-light, grey2)
     * Requester name • SWR of requester on this hashtag (small-bold, blue)
     * Number of replies (body-bold, grey4) 
     * Icon (reply, small, grey4)
     * Request msg (body-default, grey4)
     * 'for' (smallest-bold, yellow)
     * Amount + 'SWT' (body-bold, yellow)

***
(By Will)

* Make a call to <data-web3 id="web3">
     * this.$.web3.dealList(hashtag) returns an array of objects
* .then get IPFS images from `<data-ipfs id="ipfs">
     * this.$.ipfs.getHash(ipfsHash, 'img') returns the URL of the image