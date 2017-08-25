TO BE UPDATED

`<display-deal-list hashtag="{{hashtag}}">`

![](http://i.imgur.com/De93r1s.png)

* Make a call to <data-web3 id="web3">
     * this.$.web3.dealList(hashtag) returns an array of objects
* .then get IPFS images from `<data-ipfs id="ipfs">
     * this.$.ipfs.getHash(ipfsHash, 'img') returns the URL of the image