This component has two functions: send SWT to another user/pubkey OR show a temporary shortcode.

* **File Name: display-transaction-status.html**
* **Appears on: [Wallet-view](https://github.com/swarmcity/sc-boardwalk-production/wiki/Wallet-view)**

** State: default**

![Display transaction status, State: default - Mobile](https://i.imgur.com/AQMQNK4.png)

** State: Show shortcode**

![Display transaction status, State: Show shortcode - Mobile](https://i.imgur.com/0F25Z5p.png)

** State: Send One**

![Display transaction status, State: Send One - Mobile](https://i.imgur.com/gWqvL9J.png)

** State: Send Two**

![Display transaction status, State: Send Two - Mobile](https://i.imgur.com/FOIGqgf.png)

** State: Send Three**

![Display transaction status, State: Send Three - Mobile](https://i.imgur.com/dnOwQyj.png)



[Check out the component-video of 'display-transaction-status'](https://youtu.be/w4BlSh6agn0)

***

This component has 5 states and each of them contain an speficic set of elements.

* **default:**
     * (CLICKABLE) txt big button (grey4): "send SWT": _Route: > to **sending-one**_
     * (CLICKABLE) txt big button (grey4): "shortcode": _Route: > to **show-shortcode**_
* **show-shortcode:**
     * txt (body-default,grey4): "Your temporary shortcode"
     * shortcode (main-title3,grey4)
     * (CLICKABLE) X-mark (50x50px, grey3): _Route: > back to **default**_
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
