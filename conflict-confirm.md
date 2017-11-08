The page asks the user to confirm that he wants to put the deal in conflict.

* **_Route:_ /confirm-conflict**
* **File Name: confirm-conflict.html**

![Confirm Sending - mobile](https://i.imgur.com/pmOyuT8.png)
![Confirm Sending - desktop](https://i.imgur.com/xFq4QQM.png)

[> clickmodel in Invision]()

***


This page contains:

* **Title (main-title1, white):** "Do you want to start a conflict on {{dealmsg}}?."

* **Sub Title (small-light, white):**: "This can’t be undone. The funds will be locked and the hashtag provider will be notified and try to solve this conflict."

* **(CLICKABLE) X-mark:**
     * _Route_: back to previous pag
* **(CLICKABLE) Icon Button Big, V-mark:**
     * Route: First unlock, then > [Conflict processing](https://github.com/swarmcity/sc-boardwalk-production/wiki/conflict-progressing)

***

Extra non-visible design-info:
* On desktop, align all elements towards the left
* On desktop, the title and subtitle have a maxwidth to not fill the complete screen.

