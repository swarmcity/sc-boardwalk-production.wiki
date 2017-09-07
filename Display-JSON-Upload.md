**When no file is selected:**

![Display JSON - no file selected](https://i.imgur.com/YW3vFrv.png)

**When a file is selected:**

![Display JSON - file selected](https://i.imgur.com/CsxexMZ.png)

***
This component will be used to upload the JSON file when restoring an account.

It first appears as a big text button. Clicking this will open the browser-window, in which the user selects his file. Then the filename is repeated with an x-mark next to it (to remove the file). A icon-button with V-mark is displayed on the button to confirm using this file.

* **File Name: display-json-upload.html**
* **Appears on: [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag)**

***

This component contains:

* **(CLICKABLE) Big text button (full white, blue):** "select file" > is only visible when no file is uploaded. Tapping on this will open a browser window to locate the file
* **Filename (body-bold, grey4):** > is only visible when a file is uploaded.
* **(CLICKABLE) X-mark (normal, grey4):**  > is only visible when a file is uploaded. When tapped, it will remove the uploaded file and show the big text button 'select file' again.
* **(CLICKABLE) Big icon button (V-mark, blue):** > is only visible when a file is uploaded. Look at 'Extra non-visible design-info' for more info on where this leads when tapped

***

Extra non-visible design-info:

* On desktop, all elements align to the left > See the component in the [JSON upload page](https://github.com/swarmcity/sc-boardwalk-production/wiki/JSON-File) to see how it aligns
* Big icon button with blue V-mark - Routing (By Will):
     * if geth standard wallet is detected: Route:[Choose Avatar and Username](https://github.com/swarmcity/sc-boardwalk-production/wiki/Choose-avatar-and-Username)
     * if arc-wallet is detected: Route:[Hashtag List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) user logged in, account locked
     * if sc account file is detected: Route:[Hashtag List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List) user logged in, account locked 
