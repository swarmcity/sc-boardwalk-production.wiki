This component lets the user select a language and has 2 appearances: **_selected_** or **_buttons_**.

* **File Name:** display-language.html
* **Appears on:** [Welcome](https://github.com/swarmcity/sc-boardwalk-production/wiki/Welcome) (as **_selected_**), [Language](https://github.com/swarmcity/sc-boardwalk-production/wiki/Language) (as **_buttons_**)


First check local storage for a selected language, if none is found then detect browsers language, if we have a translation that matches the found language display it otherwise select english.

If the user selects a language save the selection to local storage.

Change the display based on the display property found in redux

`<display-language selected language="{{language}}">`

![](http://i.imgur.com/NDKhxaV.png)

`<display-language buttons>`

![](http://i.imgur.com/xtnm20s.png)

* Make a call to `<data-language id="language">`
     * this.$.language.exists(language) returns true or false
     * this.$.language.all() returns an array of languages we have


`<display-language language="{{language}}">`
displays no HTML