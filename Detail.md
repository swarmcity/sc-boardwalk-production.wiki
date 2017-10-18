This page shows the detail of a deal/request. 

* **File Name: page-detail.html**
* **_Route_: /detail/{{requestid}}**

***
### With account

![Request Detail with account - mobile](https://i.imgur.com/bngSl9E.png)
![Request Detail with account - desktop](https://i.imgur.com/4JreJ8S.png)

### Without account

![Request Detail without account - mobile](https://i.imgur.com/3TspsFy.png)
![Request Detail without account - desktop](https://i.imgur.com/9j7OgA0.png)

[Invision](https://projects.invisionapp.com/d/main#/console/11405131/241909869/preview)

***

This page contains:

* **`<display-my-info>` (only visible when account is found on device):** > more info on the [display-my-info component-page](https://github.com/swarmcity/sc-boardwalk-production/wiki/Display-My-Info)
* **X-mark (small, grey3):**
     * _Routing_:  [Hastag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hastag)
* **avatar of seeker (owner of the request/deal) (50x50px)**
* **original timestamp of request (small-light, grey4):** (human readable time, hour > if it's less then 24hrs ago, day and hour > if it's older than a day)
* **username + SWR (of that hashtag) of seeker (small-bold, blue)**
* **Request/deal-msg (body-detail, grey4)**
* **current hashtag (body-bold, grey4)**
* **txt (body-bold, yellow):** "for"
* **dealoffer (main-title3, yellow)**
* **link (grey):** "shareable link"
* **line**
* **`<display-dealstate-detail>` (if {{am-i-owner}} = false):** > more info on the [display-dealstate-detail component-page](https://github.com/swarmcity/sc-boardwalk-production/wiki/Display-dealstate-detail)
* **`<display-dealstate-mydetail>` (if {{am-i-owner}} = true):** > more info on the [display-dealstate-mydetail component-page](https://github.com/swarmcity/sc-boardwalk-production/wiki/Display-dealstate-mydetail)

*** 

### {{am-i-owner}}

To determine which of the two displays should be shown, the question is answered: "Is the current user the seeker (=owner of the request)?". This will be answered by comparing the pubkey of the seeker with the pubkey of the current user. If this variable is false, (this means the current user is not the seeker of this request/deal) > the `<display-dealstate-detail>` is rendered. If this variable is true, (this means the current user IS the seeker of this request/deal) > the `<display-dealstate-mydetail>` is rendered. 

***