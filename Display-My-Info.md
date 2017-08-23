This component shows the avatar, username and  balance of the current user. It's located in the same position on every page.

* **File Name: display-my-info.html**
* **Appears on: [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag), [Hashtaglist](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List), (more t.b.d.)...**



![Avatarheader](http://i.imgur.com/jiYFlWt.png)


* make a call to `<data-local-storage id="storage">`
     * this.$.storage.accountExists() returns true or false if the account exists
     * If the account exists show the HTML if not hide it with dom-if