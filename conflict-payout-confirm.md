The page asks the user (which is the seeker) to confirm that he wants to payout the deal that is in conflict, thus resolving the conflict.

* **_Route:_ /conflict-payout-confirm**
* **File Name: conflict-payout-confirm.html**

![Conflict Payout confirm - mobile](https://i.imgur.com/rlSs9w0.png)
![Conflict Payout confirm - desktop](https://i.imgur.com/xFq4QQM.png)

[> clickmodel in Invision]()

***


This page contains:

* **Title (main-title1, white):** "Do you want to payout {{dealmsg}}?."

* **Sub Title (small-light, white):**: "This can’t be undone. The hashtag owner wille be notified that the conflict is resolved."

* **(CLICKABLE) X-mark:**
     * _Route_: back to previous pag
* **(CLICKABLE) Icon Button Big, V-mark:**
     * Route: First unlock, then > [Conflict payout processing](https://github.com/swarmcity/sc-boardwalk-production/wiki/conflict-payout-progressing)

***

Extra non-visible design-info:
* On desktop, align all elements towards the left
* On desktop, the title and subtitle have a maxwidth to not fill the complete screen.

