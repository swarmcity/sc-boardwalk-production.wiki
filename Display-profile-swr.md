![Display profile swr (collapsed) - Mobile](https://i.imgur.com/Q8KnpBd.png)

![Display profile swr (expanded) - Mobile](https://i.imgur.com/3sEE3Ko.png)


***
This component will be used to display the SWR a user has on a hashtag. Each hashtag will have his seperate instance of this component, which has a collapsed (not showing the deals) and an expanded (showing the deals) state.  

* **File Name: display-profile-swr.html**
* **Appears on: [My Profile](https://github.com/swarmcity/sc-boardwalk-production/wiki/My-Profile)**

***

This component contains:

* **txt (body-bold, grey4):** > the hashtag
* **txt (body-default, grey4):** > the value in SWR
* **txt (small-light, grey4):** "You’ve earned {{value}} SWR on #{{hashtag}}."
* **txt (small-light, grey4):** "{{nmbr of deals done}} deals done, {{nmbr of conflicts}} conflict(s > depends on amount!)."

**COLLAPSED VERSION:**
* **(CLICKABLE) link (blue):** "show deals"

**EXPANDED VERSION:**
* **repeater of items(deals/conflicts) per hashtag:** Every item is CLICKABLE and will lead to the detail of that deal. Every item has:
  * seeker-avatar (30x30px) - provider-avatar (30x30px)
  * seeker-username (smallest-light, grey4) + "•" + provider-username (smallest-light, grey4)
  * deal-msg (body-default, grey4)
  * In case of a completed deal: "Deal complete." (small-bold, grey4) + icon v-mark (, green) + "+{{swr-amount earned on this deal}} SWR" >  OR in case of a resolved conflict: "Conflict resolved." (small-bold, grey4) + icon v-mark (, grey4) + "+{{swr-amount earned on this deal}} SWR"


* **(CLICKABLE) link (blue):** "hide deals" > clicking this will collapse the item


*** 

Extra non-visible design-info:
