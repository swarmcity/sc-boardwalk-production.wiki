This page shows the detail of a deal. 

* **File Name: page-deal-detail.html**
* **_Route_: /deal/{{dealid}}**

***
### With account

![Deal Detail with account - mobile](https://i.imgur.com/2swlxcp.png)

### Without account

![Deal Detail without account - mobile](https://i.imgur.com/AuPaxNp.png)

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
* **`<display-dealstate-detail>` (determines dealstate and renders accordingly):** > more info on the [display-dealstate-detail component-page](https://github.com/swarmcity/sc-boardwalk-production/wiki/Display-dealstate-detail)

