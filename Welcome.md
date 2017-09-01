### STATUS:
- **UX / UI:** done on 08.25.2017
- **Tech / data:** in progress
***
This page is the first page a user will see when going to http://swarm.city. It exists of 3 big parts/sections: YELLOW (for actually entering Swarm City), WHITE (extra information about Swarm City), and GREY (links to Swarm City on different platforms and social media sites).

* **File Name: page-welcome.html**
* **_Route_: /**

[Check out the clickmodel in Invision](https://projects.invisionapp.com/d/main#/console/11599889/244956800/preview)

![Welcome Mobile](http://i.imgur.com/oTBemzT.png)
![Welcome Dekstop](http://i.imgur.com/90xZef6.png)

***

This page contains:
### YELLOW part
* **Component:`<display-language display="selected">`**
     * _Routing_: [Change Language](https://github.com/swarmcity/sc-boardwalk-production/wiki/Change-Language)
* **Swarm City Logo**
* **Uppertitle:** "Welcome to"
* **Title:** "swarm.city"
* **Big text button:** "Entere here" + "Boarwalk v2.0" 
     * _Routing_: [Hashtag List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List)

### WHITE part
* **blue link:** [This is Swarm City](https://thisis.swarm.city)
* **blue link:** [[Support](http://swarmcitizens.org)
* **blue link:** [[FAQ](http://swarmcitizens.org/app.php/help/faq?sid=f4439589cebbcbfea36e2508ec12f155)
* **blue link:** [[Advisors](https://advisors.swarm.city)

### GREY part
* **Bodytext (body-bold):** "Find Swarm City on:"
* **grey link:** [[Facebook](https://www.facebook.com/groups/SwarmCity/)
* **grey link:** [[Discord](https://discord.gg/6CsYT64)
* **grey link:** [Slack](https://swarm-slack-invite.herokuapp.com/)
* **grey link:** [Medium](https://medium.com/swarm-city-times)
* **grey link:** [Github](https://github.com/swarmcity)
* **grey link:** [Twitter](https://twitter.com/swarmcitydapp)
* **grey link:** [Youtube](https://www.youtube.com/channel/UCsHBWn_ytZ3xdMbTyYe5Ifg)
* **grey link:** [Reddit](https://www.reddit.com/r/SwarmCity/)


***

Extra non-visible design-info:

When hitting the 'enter-here' button with the next screen not ready yet, the button disappears and has a loading animation (3 dots) on the place where the button was.

On desktop, the elements in the yellow part are not centered: the logo+titles are aligned left and the button is aligned right. Display-language-selected is still in the same position. In the white part, the links are inline positioned.
