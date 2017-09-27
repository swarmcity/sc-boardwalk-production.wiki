This component has two functions: send SWT to another user/pubkey OR show a temporary shortcode.

* **File Name: display-transaction-status.html**
* **Appears on: [Wallet-view](https://github.com/swarmcity/sc-boardwalk-production/wiki/Wallet-view)**

![Display transaction status - Mobile](https://i.imgur.com/V51rVnJ.png)

***

This component has 8 states and each of them contain an speficic set of elements.

* **default:**
     * txt big button (grey4): "send SWT": _Route: > to **sending-one**_
     * txt big button (grey4): "shortcode": _Route: > to **show-shortcode**_
* **show-shortcode:**
     * txt (body-default,grey4): "Your temporary shortcode"
     * shortcode (main-title3,grey4)
     * (CLICKABLE) X-mark (50x50px, grey3): _Route: > back to **default**_
* **receiving:**
     * txt (body-default, grey4): "You’re receiving {{amount}} from {{username}}".
     * loading dots (grey4): > the loading dots are described on the [conversion process-page](https://github.com/swarmcity/sc-boardwalk-production/wiki/Conversion-processing) under the section 'Extra non-visible design-info' > 'Process-item' > 'In progress'.
     * txt big button (grey4): "send SWT": _Route: > to **sending-one**_
     * txt big button (grey4): "shortcode": _Route: > to **show-shortcode**_
* **received:**
     * txt (body-default, grey4): "You’re receiving {{amount}} from {{username}}".
     * V-mark (small,grey4)
     * txt big button (grey4): "send SWT": _Route: > to **sending-one**_
     * txt big button (grey4): "shortcode": _Route: > to **show-shortcode**_
* **sending-one:**
     * t
* **sending-two:**
     * t
* **sending-three:**
     * t
* **sending-four:**
     * txt (body-default, grey4): "{{username}} received {{amount}} from you.".
     * V-mark (small,grey4)
     * txt big button (grey4): "send SWT": _Route: > to **sending-one**_
     * txt big button (grey4): "shortcode": _Route: > to **show-shortcode**_

