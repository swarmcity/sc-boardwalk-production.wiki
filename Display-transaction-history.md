This component shows a log of all the transactions a user has done (both sending and receiving).

* **File Name: display-transaction-history.html**
* **Appears on: [Wallet-view](https://github.com/swarmcity/sc-boardwalk-production/wiki/Wallet-view)**


**Transaction state: log**

![Display transaction History, State: log - Mobile](https://i.imgur.com/X7ZQxqM.png)


**Transaction state: pending**

![Display transaction History, State: pending - Mobile](https://i.imgur.com/NmsDRA8.png)


**Transaction state: Complete**

![Display transaction History, State: complete - Mobile](https://i.imgur.com/m6E5Mjd.png)

***

This component contains a repeater of transaction-logs and their according states. Each transaction has 3 possible states, which result in 3 different visual forms.

* **state: pending:**
     * timestamp (smallest-light, grey3)
     * txt (body-default, grey2): transaction msg > describes the tx: “Sending” OR “Receiving” + amount in SWT + “to” OR “from“ + username recepient
     * loading dots (blue)

* **state: complete:**
     * timestamp (smallest-light, grey3)
     * txt (body-default, grey2): transaction msg > describes the tx: “Sending” OR “Receiving” + amount in SWT + “to” OR “from“ + username recepient
     * V-mark (small, blue)

* **state: log:**
     * timestamp (smallest-light, grey2)
     * txt (body-default, grey2): transaction msg > describes the tx: “Sending” OR “Receiving” + amount in SWT + “to” OR “from“ + username recepient

***

Extra Non-visible Design Info:
* A new tx-logitem enters from the top. See this behaviour in the video 
* When a new tx-logitem enters, it is in pending state (showing the loading dots)
* When the tx of the current logitem is complete, the state transfers to ‘complete’, showing the blue V-mark. At this point a time-out function of 5 seconds is triggered: after 5 seconds, the state of this item changes to ‘log’ automatically, fading out the blue V-mark and changing the color of the txt. This only happens when a new tx-logitem is added: if the user reloads or closes the page, a logitem that has already passed the pending state will automatically jump to the log state, skipping the complete: the complete state is only there to announce that the current tx is complete. For more info on this behaviour, check the video.
* If there are more then 5 tx-logitems, the 5 most recent will be shown and a grey link “show more” will be added. Clicking this link will show more tx-logitems (chronologically organised from recent to old).