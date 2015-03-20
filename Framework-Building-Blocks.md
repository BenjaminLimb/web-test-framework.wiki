![Building Blocks](https://tse1.mm.bing.net/th?&id=HN.608037923595878952&w=300&h=300&c=0&pid=1.9&rs=0&p=0)

There are many framework building blocks and principles that can be used independently or together to make writing selenium tests easier and robust. 

### Driver 
- performs and logs actions together with Pages and Elements

### Page objects 
- model web pages and provide an easy way to do complex things. They define the page to be tested and organize custom helper functions used for testing.
Pages are used to organize Elements that will be interacted with. This also contains the logic for determining when a page is loaded, what url a page is expected to have, and other additional page level tasks.

### Elements 
- provide helper functions that do a lot of heavy lifting for you. They are a model representation of a page element. There are several built in Elements that extend the base Element class. They include:

* Container - generic representation of a web page element that has a selector and typically will contain other elements.
    * Text - a representation of a label, paragraph, or other text on the page.
    * Textbox - a representation of an text control that accepts input such as an input field, textarea, etc.
    * Link - a representation of a clickable element that should contain an href.
    * Button - a representation of a clickable element that should not contain an href and do more than page navigation.
    * Selectbox - a representation of a select element with options.
    * Radio - a representation of an input radio element.
    * Trigger - a specialized target that causes a  toggle between states which state evaluated by a css class. This is especially used for inline expand collapse controls.

## States, Waits, & Asserts

### States
- are built in functions that return the immediate boolean state of an Element or Page. They are useful to direct test flow.

### Waits
- are built in functions that wait for expected conditions before continuing up until a timeout period. 
- should only be used if immediately calling an Assert on an element would return a false result.
- provide human readable text log entries when called.

### Asserts
- are built in functions that assert a page or element reaches an expected state before a timeout period.
- provide human readable text log entries when called.

