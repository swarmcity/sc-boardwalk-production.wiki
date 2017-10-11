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

***

Dealstate-detail Data:

The component `<display-dealstate-detail>` will render according to in what state the deal is in: we can determine this state by answering these questions:

* Is the current user the seeker (=owner of the request)? _(pubkey seeker = pubkey current user)_
* Did the current user reply on this deal? _(pubkey current user = pubkey of one of the replier)_
* Is a provider selected? _(pubkey provider is present)_
* Is the current user the provider? _(pubkey provider = pubkey current user)_
* Did the provider accept the deal? _(tx-hash of provider-funds on escrow is present)_
* Did the seeker payout the deal? _(tx-hash of payout is present)_


***