This component has two functions: send SWT to another user/pubkey OR show a temporary shortcode.

* **File Name: display-transaction-status.html**
* **Appears on: [Wallet-view](https://github.com/swarmcity/sc-boardwalk-production/wiki/Wallet-view)**

![Display transaction status - Mobile](https://i.imgur.com/V51rVnJ.png)

***

This component has 8 states and each of them contain an speficic set of elements.

* **default:**
     * txt big button (grey4): "send SWT"
     * txt big button (grey4): "shortcode"
* **show-shortcode:**
     * txt (body-default,grey4): "Your temporary shortcode"
     * shortcode (main-title3,grey4)
     * (CLICKABLE) X-mark (50x50px, grey3): _Route: > back to **default**_
* **receiving:**
     * t
* **received:**
     * t
* **sending-one:**
     * t
* **sending-two:**
     * t
* **sending-three:**
     * t
* **sending-four:**
     * t

