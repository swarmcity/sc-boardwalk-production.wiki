This page shows the chat-section of a certain deal. On this page seeker and provider can chat about the deal. (This page is only available when the provider has already accepted the deal.)

* **File Name: page-dealchat.html**
* **_Route_: /detail/{{requestid}}/dealchat**

***

![dealchat - mobile](https://i.imgur.com/3Y87KMq.png)
![dealchat - desktop](https://i.imgur.com/H6j3cID.png)

***

This page contains:

* **`<display-my-info>` (only visible when account is found on device):** > more info on the [display-my-info component-page](https://github.com/swarmcity/sc-boardwalk-production/wiki/Display-My-Info)
* **top-area:**
     * **(CLICKABLE) Icon arrow down (small, blue):** > tapping this will lead you back to the detail of this specific deal > _Routing:_ [detail](https://github.com/swarmcity/sc-boardwalk-production/wiki/Detail)
     * **Content of deal-msg (body-detail, grey4):** > to have a reference of the deal you're chatting about, the msg of this specific deal is put here again. Single line, if the msg is longer > ellips.
     * **(CLICKABLE) Icon X-mark (small, grey4):** > tapping this will lead you back to hashtag > _Routing:_ [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag)
* **line**
* **msg-area with chatmsgs:** > see 'Extra Non-visible Design info' for more info. Each chatmsg has:
     * **avatar of sender of the msg (30x30px)**
     * **timestamp of msg (smallest-light, grey2)**
     * **Chat-msg (body-detail, grey4)**
* **msg-input-area:** > this component contains:
     * **avatar of current user(40x40px)**
     * **inputfield for chatmsg:** > no label
     * **(CLICKABLE) Normal Icon Button (chat, blue)**

*** 
Extra Non-visible Design info:
* If the message comes from the current user, it is aligned to the left. If the message comes from anyway that's not the current user, it is aligned to the right.
* If there is no txt in the inputfield, the chat-icon button is disabled. 
* The function triggered by tapping the chat-icon button should also work with hitting enter on the keyboard
