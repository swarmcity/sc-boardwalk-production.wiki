## Component Types
**1. Dapp**
The dapp controls routing and global layout, there is only 1 dapp component that is loaded from index.html. 

**2. Page**
Page components have page specific styles and animations, they position and style all display components they import.

**3. Display**
Display components do a specific task, they handle all events, react to properties passed to them and make calls to data components for specific tasks to be done. 

**3. Data**
Data components provides public methods that can be called from any display component, these components are created around a group of similar tasks.

### Dapp
* All page components are lazy loaded, all routes are defined.
* Any layout that will be present on all pages. Examples may be a header, footer or drawer.
* All global styles are defined here such as a background color/image
* The dapp is named swarm-city.htm and is located in /src

### Page
* As we browse the internet we browse from page to page, each page will be represented as a page component 
* Page components have page specific styles and animations, they position and style all display components they import.
* Positioning is done through iron-flex-layout, layout for mobile is the default and then with iron-media-query is adjusted for desktop.  Giving a mobile first approach. 
* Routes are the same for mobile and desktop giving a responsive site 
* Properties are passed from one page to another on the url not on a query string 
* Data can also be passed around via redux
* Custom events are not fired between components
* Each page imports the components it uses and does not rely on inheritance outside the component  

### Display
* Display components do a specific task, they handle all events, react to properties passed to them and make calls to data components for specific tasks to be done. 
* Display components do not change the troute,instead they pass rute changes to the page.
* CSS values are not set but mixins expose CSS selectors for styling from the page components. As an example a display component may have a paper-input with a class of .password, in the css we would only have a mixin like “font-size: --login-font-size” we would not have “font-size: 13px” if we need to apply large amounts of css to a single selector we can use the @apply(--login-styles)
* Div’s can be added around installed components but again mixins are applied not css.
* Display components are named display-name.htm and and are located in /display
* Display and data components mimic the Polymer 1.0 behavior pattern
* CSS selectors are always styles not ID’d and have a 2 word name with a dash, such as class=”save-button”

### Data
* A data component provides public methods that can be called from any display component, these components are created around a group of similar tasks.
* There is no HTML or CSS in a data component,however they can import external JavaScript if needed. The smallest and only what is absolutely needed should be imported
* Public and private methods return promises, they both have try catch and resolve reject statements, Public methods orchestrate private methods through promises.
* All promises must resolve an object, even if just one result is resolved.
* Data components are named data-name.htm and are located in /data
* Data components making XHR requests must all have fallbacks to public alternatives