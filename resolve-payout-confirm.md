The page asks the user (which is the hashtagowner) to confirm that he wants to resolve the conflict in the selected way (this is being selected in detail of the deal).

* **_Route:_ /resolve-payout-confirm**
* **File Name: resolve-payout-confirm.html**

![Resolve Payout confirm - mobile](https://i.imgur.com/b0kxpU9.png)
![Resolve Payout confirm - desktop](https://i.imgur.com/0Sf53Iv.png)

[> clickmodel in Invision]()

***


This page contains:

* **Title (main-title1, white):** "You’re resolving this conflict {{division to resolve in}}."

* **Sub Title (small-light, white):**: "{{user1}} will receive {{amount}}. {{user2}} will receive {{amount}}."

* **(CLICKABLE) X-mark:**
     * _Route_: back to previous pag
* **(CLICKABLE) Icon Button Big, V-mark:**
     * Route: First unlock, then > [Resolve payout processing](https://github.com/swarmcity/sc-boardwalk-production/wiki/resolve-payout-progressing)

***

Extra non-visible design-info:
* On desktop, align all elements towards the left
* On desktop, the title and subtitle have a maxwidth to not fill the complete screen.

