First check local storage for a selected language, if none is found then detect browsers language and set this.language.

If the user selects a language save the selection to local storage.

Change the display based on the display property set.

`<display-language display="selected" language="{{language}}">`

![](http://i.imgur.com/NDKhxaV.png)

`<display-language display="buttons" language="{{language}}">`

![](http://i.imgur.com/xtnm20s.png)

`<display-language language="{{language}}">`