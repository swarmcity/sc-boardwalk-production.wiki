![display-deal-btn](http://i.imgur.com/uXmqFvx.png)

This component is used to enable location services when the user agrees.

* **File Name: display-deal-btn.html**
* **Appears on: [Hastag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hastag)**

***

This component contains:

* **Big icon button, Plus blue**
* **`<data-local-storage id="storage"></data-local-storage>`** (non-visible)

***

* Makes a call to <data-local-storage id="storage"> to determine if there is an account on this machine.
     * this.$.storage.accountExists() returns true or false 

* If there is an account Route to X else Route to Y