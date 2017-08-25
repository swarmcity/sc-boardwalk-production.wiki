#### Display Language - Selected
![display-language selected](http://i.imgur.com/rMRTOxi.png)

#### Display Language - Buttons
![display-language buttons](http://i.imgur.com/K9bH8Tt.png)

***

This component lets the user select a language and has 2 appearances: **_selected_** or **_buttons_**.

* **File Name:** display-language.html
* **Appears on:** [Welcome](https://github.com/swarmcity/sc-boardwalk-production/wiki/Welcome) (as **_selected_**), [Language](https://github.com/swarmcity/sc-boardwalk-production/wiki/Language) (as **_buttons_**)

***

Local storage is checked for a selected language, if none is found then the browsers are detected for language: If we have a translation that matches the found language, it is displayed. Otherwise English is selected.

If the user selects a language the selection is saved to local storage.

The display is changed based on the display property found in redux

`<display-language selected language="{{language}}">`

***

* Make a call to `<data-language id="language">`
     * this.$.language.exists(language) returns true or false
     * this.$.language.all() returns an array of languages we have

`<display-language language="{{language}}">`
displays no HTML