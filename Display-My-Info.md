![Avatarheader](http://i.imgur.com/v8NLs3C.png)

This component shows the avatar, username and  balance of the current user. It's located in the same position (left-top corner) on every page it appears.

* **File Name: display-my-info.html**
* **Appears on: [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag), [Hashtaglist](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List), (more t.b.d.)...**

***

This component contains:

* **(CLICKABLE) Avatar image (40px x 40px):**
     * _Route_: [Profile](https://github.com/swarmcity/sc-boardwalk-production/wiki/My-Profile)

* **(CLICKABLE) Username (small-bold - grey4):**
     * _Route_: [Profile](https://github.com/swarmcity/sc-boardwalk-production/wiki/My-Profile)

* **(CLICKABLE) Balance of user (main-tittle4 - yellow):**
     * _Route_: [Walletview](https://github.com/swarmcity/sc-boardwalk-production/wiki/wallet-view)



***

Data connection:

Make a call to `<data-local-storage id="storage">`
     * this.$.storage.accountExists() returns true or false if the account exists
     * If the account exists show the HTML if not hide it with dom-if

***

Extra non-visible design-info:

On desktop, the avatar becomes 60px x 60px. The username/balance is horizontally centered against the avatar.
Between the avatar and the username/balance, a distance is used of 10px.
