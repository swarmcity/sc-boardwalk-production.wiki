This page is the place where the user can find all information/options involving his own account. The different options are: changing avatar/username, checking their public & private keys, checking their SWR (rep) for each hashtag, creating a backup of the account, logging out this account, deleting this account.

* **_Route:_ /my-profile**
* **File Name: my-profile.html**

![MyProfile - mobile](https://i.imgur.com/r5BbOMA.png)
![MyProfile - Desktop](https://i.imgur.com/MrrDrez.png)

[invision](https://projects.invisionapp.com/d/main#/console/11599889/244956770/preview)

***
This page contains:

* **X-mark - Esc (grey2)**
     * _Routing:_ back where you came from
* **(CLICKABLE) Avatar (size= 90x90px) and upload icon (Arrow up, white, small, blue background):**
     * _Route:_ [Resize avatar](https://github.com/swarmcity/sc-boardwalk-production/wiki/resize-avatar)
* **(SELECTABLE) Inputfield:** label: username - value: username
* **(CLICKABLE) Pubkey abbreviation (small-light, grey3):** > this pubkey has a maxwidth of 75px. With the mixin no-wrap (css ellipsis) this results in the 3 dots on overflow. Clicking this will does the same action as clicking 'show my keys': showing the full keys
* **(CLICKABLE) link (blue):** "show my keys" > clicking this will trigger the action of showing the keys > more info in 'Extra Non-visible Design-info'
* **(CLICKABLE) notifications-box:** > shows the number of notifications in a box (grey4 bg, rounded edges) with white txt (small-light, white). When they're no notifications, the box is #DADADA (no sc-color!) and the txt is grey4.
     * _Route:_ [Notifications](https://github.com/swarmcity/sc-boardwalk-production/wiki/notifications)
* **A repeater of `<display-profile-swr>`'s:** for each hashtag that this user has a SWR for, a `<display-profile-swr>` is shown > more info on the `<display-profile-swr>` on the [component-page of display-profile-swr](https://github.com/swarmcity/sc-boardwalk-production/wiki/Display-profile-swr/)
* **(CLICKABLE) Big txt btn (grey4):** "Logout this user" > logs out the user
     * _Route:_ [Welcome](https://github.com/swarmcity/sc-boardwalk-production/wiki/welcome)
* **(CLICKABLE) Big txt btn (grey4):** "Backup this user" > leads to a page where the user can choose and option to create a backup
     * _Route:_ [Make Backup](https://github.com/swarmcity/sc-boardwalk-production/wiki/Make-backup)

* **(CLICKABLE) Big txt btn (red):** "Delete this user" > leads to a page where the user is asked to confirm his action of deleting the user from this device
     * _Route:_ [Warning Delete](https://github.com/swarmcity/sc-boardwalk-production/wiki/warning-delete)


***

Extra non-visible design-info:
* On desktop, align all elements differently. Check the screenshots for details.
* Check the video on My Profile to see the behaviour of the 'show my keys'-link
* Check the component-page of `<display-profile-swr>` or the video on My Profile to see the behaviour of `<display-profile-swr>`