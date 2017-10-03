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

***
Page transitions:

#### Welcome > Hashtag List (6 animations, 7 if account is found)
* (_Welcome-page_) The yellow part should slide up:
    * from: {'transform': 'translate(0)'};
    * to:  {'transform': 'translateY(-100%)'};
    * duration: 300
    * bezier curve: bezier(0.42,0,0.58,1)

* (_Welcome-page_) The white part should slide down:
    * from: {'transform': 'translate(0)'};
    * to:  {'transform': 'translateY(300%)'};
    * duration: 300
    * bezier curve: bezier(0.42,0,0.58,1)

* (_Welcome-page_) The grey part should slide down as well (not visible but just in case):
    * from: {'transform': 'translate(0)'};
    * to:  {'transform': 'translateY(300%)'};
    * duration: 300
    * bezier curve: bezier(0.42,0,0.58,1)


*  (_/htg-view-list-page_) fade-in and move-up of hashtaglist:
    * check [Hash Tag List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) for this animation

*  (_/htg-view-list-page_) fade-in of logouticon:
    * check [Hash Tag List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) for this animation

*  (_/htg-view-list-page_) fade-in of filter list:
    * check [Hash Tag List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) for this animation

*  (_/htg-view-list-page_) if account is found, the display-my-info should appear and move down:
    * check [Hash Tag List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) for this animation


[Check out the video: 'Animation: Welcome to Hashtaglist'](https://youtu.be/B5BohAIGvKw)

#### Hashtag List > Welcome  (6 animations, 7 if account was found)
* (_Welcome-page_) The yellow part should slide down:
    * from: {'transform': 'translateY(-100%)'};
    * to:  {'transform': 'translate(0%)'};
    * duration: 300
    * bezier curve: bezier(0.42,0,0.58,1)

* (_Welcome-page_) The white part should slide up:
    * from: {'transform': 'translateY(300%)'};
    * to:  {'transform': 'translate(0)'};
    * duration: 300
    * bezier curve: bezier(0.42,0,0.58,1)

* (_Welcome-page_) The grey part should slide up as well (not visible but just in case):
    * from: {'transform': 'translateY(300%)'};
    * to:  {'transform': 'translate(0)'};
    * duration: 300
    * bezier curve: bezier(0.42,0,0.58,1)


*  (_/htg-view-list-page_) fade-out and move-down of hashtaglist:
    * check [Hash Tag List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) for this animation

*  (_/htg-view-list-page_) fade-out of logouticon:
    * check [Hash Tag List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) for this animation

*  (_/htg-view-list-page_) fade-out of filter list:
    * check [Hash Tag List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) for this animation

*  (_/htg-view-list-page_) if account is found, the display-my-info should disappear and move up:
    * check [Hash Tag List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) for this animation

[Check out the video: 'Animation: Welcome to Hashtaglist'](https://youtu.be/B5BohAIGvKw)

#### Welcome > Language  (2 animations)
*  (_Language_) slide over of language-bg:
    * check [Language](https://github.com/swarmcity/sc-boardwalk-production/wiki/Language) for this animation
*  (_Language_) slide over and fade-in of elements on language-page:
    * check [Language](https://github.com/swarmcity/sc-boardwalk-production/wiki/Language) for this animation

[Check out the video: 'Animation: Welcome to Language'](https://youtu.be/6m-jKn0P3OA)


#### Language > Welcome  (2 animations)
*  (_Language_) slide out of language-bg:
    * check [Language](https://github.com/swarmcity/sc-boardwalk-production/wiki/Language) for this animation
*  (_Language_) slide out and fade-in of elements on language-page:
    * check [Language](https://github.com/swarmcity/sc-boardwalk-production/wiki/Language) for this animation

[Check out the video: 'Animation: Welcome to Language'](https://youtu.be/6m-jKn0P3OA)

---
### Worker:

## <a name="connected"></a>Connected

```
/**
 * Represents a socket connection
 * @response
 * @param {boolean} success - If the request was successful or not
 * @param {string} version - The version of the protocol running on the node
 */
{ 
    success: <Boolean>, 
    version: <String>
}
```