A blue screen that requests access to the users location

* Route: /location/`<return route>`
* File Name: page-location.html

![](http://i.imgur.com/awmff1U.png)
[Invision](https://projects.invisionapp.com/d/main#/console/11405131/241909874/preview)

* Title centered in white
     * Text: 'Can we ask for your location'

* Sub Title
     * Text: 'When accepting your browser will ask you to enable location-services'

* Circular Buttons
     * Routing: [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag)
     * Tick, Action: `<data-utility id="loc">` and call `this.$.loc.getLocation()` then save to `data-local-stroage`

