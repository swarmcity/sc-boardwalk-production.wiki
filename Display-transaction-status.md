This component has two functions: send SWT to another user/pubkey OR show a temporary shortcode.

* **File Name: display-transaction-status.html**
* **Appears on: [Wallet-view](https://github.com/swarmcity/sc-boardwalk-production/wiki/Wallet-view)**

![Display transaction status - Mobile](https://i.imgur.com/V51rVnJ.png)

***

This component has 8 states (default | show-shortcode | receiving | received | sending-one | sending-two | sending-three | sending-four). Each of them contain an speficic set of elements:

     * **default:** 2 big txt btns: "send SWT" and "Shortcode"

     * **show-shortcode:** txt (body-default, grey4) "Your temporary shortcode", shortcode (main-title2, grey4), X-mark (grey3, normal)


