This component has two functions: send SWT to another user/pubkey OR show a temporary shortcode.

* **File Name: display-transaction-status.html**
* **Appears on: [Wallet-view](https://github.com/swarmcity/sc-boardwalk-production/wiki/Wallet-view)**

![Display transaction status - Mobile](https://i.imgur.com/V51rVnJ.png)

***

This component has 8 states and each of them contain an speficic set of elements.

* **default:**
     * (CLICKABLE) txt big button (grey4): "send SWT": _Route: > to **sending-one**_
     * (CLICKABLE) txt big button (grey4): "shortcode": _Route: > to **show-shortcode**_
* **show-shortcode:**
     * txt (body-default,grey4): "Your temporary shortcode"
     * shortcode (main-title3,grey4)
     * (CLICKABLE) X-mark (50x50px, grey3): _Route: > back to **default**_
* **receiving:**
     * txt (body-default, grey4): "You’re receiving {{amount}} from {{username}}".
     * loading dots (grey4): we see 3 white dots. The dots are by default 4x4 px, 0.5 opacity and each dot has a right margin of 8px. Each dot in its turn does a small animation, starting with the first, then the second, then the third, then the first again, second, third... looping until the step is completed. The small animation = the dot growing to 6x6 px and getting full opacity. > the loading dots are also described on the [conversion process-page](https://github.com/swarmcity/sc-boardwalk-production/wiki/Conversion-processing) under the section 'Extra non-visible design-info' > 'Process-item' > 'In progress'.
     * (CLICKABLE) txt big button (grey4): "send SWT": _Route: > to **sending-one**_
     * (CLICKABLE) txt big button (grey4): "shortcode": _Route: > to **show-shortcode**_
* **received:**
     * txt (body-default, grey4): "You’re receiving {{amount}} from {{username}}".
     * (CLICKABLE) V-mark (small,grey4): _Route: > to **default**_
     * (CLICKABLE) txt big button (grey4): "send SWT": _Route: > to **sending-one**_
     * (CLICKABLE) txt big button (grey4): "shortcode": _Route: > to **show-shortcode**_
* **sending-one:**
     * inputfield: label 'Amount'
     * inputfield: label 'Receiver’s shortcode or public key'
     * (CLICKABLE) X-mark (normal,grey4): _Route: > back to **default**_
     * (CLICKABLE) Big icon button (next, blue): _> to password unlock_
* **sending-two:**
     * txt (body-default, grey4): "Looking for receiver…"
     * (CLICKABLE) X-mark (normal,grey4): _Route: > back to **default**_
* **sending-three:**
     * txt (body-default, grey4): "Receiver found!"
     * avatar receiver (50x50px)
     * username receiver (small-bold,grey4)
     * pubkey receiver (small-light,grey4)
     * (CLICKABLE) X-mark (normal,grey4): _Route: > back to **default**_
     * (CLICKABLE) Big icon button (next, blue): _to [Confirm-Transaction](https://github.com/swarmcity/sc-boardwalk-production/wiki/Confirm-transaction)_
* **sending-four:**
     * txt (body-default, grey4): "{{username}} received {{amount}} from you.".
     * (CLICKABLE) V-mark (small,grey4): _Route: > to **default**_
     * txt big button (grey4): "send SWT": _Route: > to **sending-one**_
     * txt big button (grey4): "shortcode": _Route: > to **show-shortcode**_

