The page is identical to [resize avatar page](https://github.com/swarmcity/sc-boardwalk-production/wiki/resize-avatar). It allows the user to resize or rotate the picture he just uploaded as a new avatar. It also gives the option of uploading another picture.

* **_Route:_ /resize-avatar**
* **File Name: page-resize-avatar.html**

![Resize avatar - mobile](https://i.imgur.com/zeLTjgQ.png)
![Resize avatar - desktop](https://i.imgur.com/DnrzhKk.png)


[> clickmodel in Invision](https://projects.invisionapp.com/d/main#/console/11599889/245060108/preview)

***

This page contains:

* **Grey-4 square (250px x 250px) with avatar(100px x 100px) in center (avatar with 2px blue border):**
* **(CLICKABLE) Icon (img-rotate) in right bottom corner of grey4 square:** Clicking this will make the picture rotate 90°
* **txt (small-bold, grey4):** On mobile: "Pinch to zoom - drag to move", on desktop: "Scroll to zoom - drag to move" 
ORDER DEPENDEND ON VIEWPORT:
----Mobile:
* **(CLICKABLE) Icon (X-mark, grey4, small):**
     * _Route:_ [Choose avatar and username](https://github.com/swarmcity/sc-boardwalk-production/wiki/Choose-Avatar-and-Username)
* **(CLICKABLE) Big icon button (V-mark, blue, normal):**
     * _Route:_ [Choose avatar and username](https://github.com/swarmcity/sc-boardwalk-production/wiki/Choose-Avatar-and-Username)
* **(CLICKABLE) link (blue):** "choose another file" > clicking opens the browser-window to choose another picture

----Desktop:
* **(CLICKABLE) link (blue):** "choose another file" > clicking opens the browser-window again
* **(CLICKABLE) Icon (X-mark, grey4, small):**
     * _Route:_ [Choose avatar and username](https://github.com/swarmcity/sc-boardwalk-production/wiki/Choose-Avatar-and-Username)
* **(CLICKABLE) Big icon button (V-mark, blue, normal):**
     * _Route:_ [Choose avatar and username](https://github.com/swarmcity/sc-boardwalk-production/wiki/Choose-Avatar-and-Username)

***

Extra non-visible design-info:
* On desktop, align all elements to the left
* Mobile or desktop is a different order of arranging the elements!