This component will render a deal that the user is involved in, in a certain state.

* **File Name: display-deal-involved.html**
* **Appears on: [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag)**

The way the state is determined is similar to how it is determined in [Display-dealstate-detail](https://github.com/swarmcity/sc-boardwalk-production/wiki/Display-dealstate-detail) ( > is this true?? doublecheck)

***

Based on the state the item is rendered. Each state contains each own specific set of elements:

////// 
### openrequest (user = not seeker):
![openrequest, i'm seeker - mobile](https://i.imgur.com/g4AsWFv.png)
* **avatar (30x30):** > of the seeker
* **txt (smallest-light, grey4):** "You replied on this request"
* **txt (body, grey4):** > request-msg


////// 
### openrequest (user = seeker):
![openrequest, i'm not seeker - mobile](https://i.imgur.com/zyCPZhD.png)
* **avatar (30x30):** > of the seeker
* **txt (smallest-light, grey4):** "Your request"
* **txt (body, grey4):** > request-msg
* **txt (body-bold, grey4):** > nmbrs of replies
* **icon (reply, mini)**


////// 
### providerselected (user = seeker):
![providerselected, i'm seeker - mobile](https://i.imgur.com/7ugSQud.png)
* **avatar (30x30):** > of the seeker
* **txt (smallest-light, grey4):** "Your request"
* **txt (body, grey4):** > request-msg
* **txt (body-bold, grey4):** > nmbrs of replies
* **icon (reply, mini)**
* **txt (body-bold, grey4):** "You selected {{provider}} to (blue > ) make a deal ( < blue)."

////// 
### providerselected (user = provider):
![providerselected, i'm not seeker - mobile](https://i.imgur.com/Rbr9Pkz.png)
* **avatar (30x30):** > of the seeker
* **txt (smallest-light, grey4):** "You replied on this request"
* **txt (body, grey4):** > request-msg
* **txt (body-bold, grey4):** "You're selected to make a (blue > )deal( < blue)."

////// 
### providerselected (user = NOT provider):
![providerselected, i'm not seeker - mobile](https://i.imgur.com/p2rkN57.png)
* **avatar (30x30):** > of the seeker
* **txt (smallest-light, grey4):** "You replied on this request"
* **txt (body, grey4):** > request-msg
* **txt (body-bold, grey4):** "You're  not selected to make a deal."


////// 
### indeal (user = seeker):
![indeal, i'm seeker - mobile](https://i.imgur.com/36izlug.png)
* **avatar (30x30):** > of the seeker
* **avatar (30x30):** > of the provider
* **txt (smallest-light, grey4):** "Your deal"
* **txt (body, grey4):** > request-msg
* **txt (body-bold, grey4):** "You're  in a (green > )deal (< green) for {{amount}} SWT."


////// 
### indeal (user = provider):
![indeal, i'm provider - mobile](https://i.imgur.com/sWn3Aud.png)
* **avatar (30x30):** > of the seeker
* **avatar (30x30):** > of the provider
* **txt (smallest-light, grey4):** "You replied on this request"
* **txt (body, grey4):** > request-msg
* **txt (body-bold, grey4):** "You're  in a (green > )deal (< green) for {{amount}} SWT."


////// 
### inconflict (user = seeker):
![indeal, i'm seeker - mobile](https://i.imgur.com/kpoIju4.png)
* **avatar (30x30):** > of the seeker
* **avatar (30x30):** > of the provider
* **txt (smallest-light, grey4):** "Your deal"
* **txt (body, grey4):** > request-msg
* **txt (body-bold, grey4):** "This deal is (red> )in conflict (< red)."



////// 
### inconflict (user = provider):
![indeal, i'm provider - mobile](https://i.imgur.com/eLOd4QB.png)
* **avatar (30x30):** > of the seeker
* **avatar (30x30):** > of the provider
* **txt (smallest-light, grey4):** "You replied on this request"
* **txt (body, grey4):** > request-msg
* **txt (body-bold, grey4):** "This deal is (red> )in conflict (< red)."




////// 
### inconflict (viez for HASHTAGOWNER):
![indeal, i'm hashtagowner - mobile](https://i.imgur.com/VKbGjUf.png)
* **avatar (30x30):** > of the seeker
* **avatar (30x30):** > of the provider
* **txt (small-bold, red):** "Deal in conflict"
* **txt (small-bold, grey4):** "for {{amount}} SWT"


***