![Building Blocks](https://tse1.mm.bing.net/th?&id=HN.608037923595878952&w=300&h=300&c=0&pid=1.9&rs=0&p=0)

There are many framework building blocks and principles that can be used independently or together to make writing selenium tests easier and robust. 

### [Driver](https://github.com/BenjaminLimb/web-test-framework/blob/master/src/main/java/org/syftkog/web/test/framework/Driver.java) 
- performs and logs actions together with [Page](https://github.com/BenjaminLimb/web-test-framework/blob/master/src/main/java/org/syftkog/web/test/framework/Page.java)s and [Element](https://github.com/BenjaminLimb/web-test-framework/blob/master/src/main/java/org/syftkog/web/test/framework/Element.java)s
- extends the [Selenium WebDriver](https://selenium.googlecode.com/git/docs/api/java/org/openqa/selenium/WebDriver.html) so if you can't do it natively using this framework, just dive into all the Selenium goodness.
```java
// Give me a driver. I don't care what kind. (By default it will instantiate a firefox browser)
Driver driver = DriverFactory.getDriver();

// I need a chrome driver
DesiredCapabilities caps = DesiredCapabilitiesFactory.chrome();    
WebDriver driver = factory.getDriver(caps);

// So like, I want to leverage this framework and use this sweet new driver with my existing WebDriver.
WebDriver webDriver = new FirefoxDriver(); // Let's get a plain Selenium WebDriver
driver.navigate().to("https://google.com");

Driver coolDriver = new Driver(webDriver); 
coolDriver.prepareToNavigateToNewUrl();
coolDriver.navigate().to("http://yahoo.com");
```
### [Page](https://github.com/BenjaminLimb/web-test-framework/blob/master/src/main/java/org/syftkog/web/test/framework/Page.java) objects 
- model web pages and provide an easy way to do complex things. They define the page to be tested and organize custom helper functions used for testing.
[Page](https://github.com/BenjaminLimb/web-test-framework/blob/master/src/main/java/org/syftkog/web/test/framework/Page.java)s are used to organize [Element](https://github.com/BenjaminLimb/web-test-framework/blob/master/src/main/java/org/syftkog/web/test/framework/Element.java)s that will be interacted with. This also contains the logic for determining when a page is loaded, what url a page is expected to have, and other additional page level tasks.
```java 
package org.example.pages;

import org.syftkog.web.test.framework.HasDriver;
import org.syftkog.web.test.framework.Page;
import org.syftkog.web.test.framework.elements.Textbox;


/**
 *
 * @author BenjaminLimb
 */
public class GoogleHomePage extends Page<GoogleHomePage> {

  /**
   * Declare the page url or path expected
   */
  public static String url = "https://google.com";

  /**
   * Let's add an element
   */
  public Textbox searchBox = new Textbox(this,"Search Textbox","[name='q']");
    
  /**
   * This is the page constructor. It's especially important because it passes the url to the base Page object.
   * @param hasDriver
   */
  public GoogleHomePage(HasDriver hasDriver) {
        super(hasDriver, url);
    }

}

```
### [Element](https://github.com/BenjaminLimb/web-test-framework/blob/master/src/main/java/org/syftkog/web/test/framework/Element.java)s 
- provide helper functions that do a lot of heavy lifting for you. They are a model representation of a page element. There are several built in [Element](https://github.com/BenjaminLimb/web-test-framework/blob/master/src/main/java/org/syftkog/web/test/framework/Element.java)s that extend the base [Element](https://github.com/BenjaminLimb/web-test-framework/blob/master/src/main/java/org/syftkog/web/test/framework/Element.java) class. They include:

* [Container](https://github.com/BenjaminLimb/web-test-framework/blob/master/src/main/java/org/syftkog/web/test/framework/elements/Container.java) - generic representation of a web page element that has a selector and typically will contain other elements.
* [Text](https://github.com/BenjaminLimb/web-test-framework/blob/master/src/main/java/org/syftkog/web/test/framework/elements/Text.java) - a representation of a label, paragraph, or other text on the page.
* [Textbox](https://github.com/BenjaminLimb/web-test-framework/blob/master/src/main/java/org/syftkog/web/test/framework/elements/Textbox.java) - a representation of an text control that accepts input such as an input field, textarea, etc.
* [Link](https://github.com/BenjaminLimb/web-test-framework/blob/master/src/main/java/org/syftkog/web/test/framework/elements/Link.java) - a representation of a clickable element that should contain an href.
* [Button](https://github.com/BenjaminLimb/web-test-framework/blob/master/src/main/java/org/syftkog/web/test/framework/elements/Button.java) - a representation of a clickable element that should not contain an href and do more than page navigation.
* [Selectbox](https://github.com/BenjaminLimb/web-test-framework/blob/master/src/main/java/org/syftkog/web/test/framework/elements/Selectbox.java) - a representation of a select element with options.
* [Radio](https://github.com/BenjaminLimb/web-test-framework/blob/master/src/main/java/org/syftkog/web/test/framework/elements/Radio.java) - a representation of an input radio element.
* [Trigger](https://github.com/BenjaminLimb/web-test-framework/blob/master/src/main/java/org/syftkog/web/test/framework/elements/Trigger.java) - a specialized target that causes a  toggle between states which state evaluated by a css class. This is especially used for inline expand collapse controls.

## States, Waits, & Asserts

### States
- are built in functions that return the immediate boolean state of an Element or Page. They are useful to direct test flow.
```java
// Check to see if the page is loaded and ready for interaction. It calls isCorrectPage() and isLoadContionMet().
boolean loaded = page.isLoaded(); 

// Check that the correct URL is loaded by checking against the defined URL in the Page object.
boolean correctPage = page.isCorrectPage();

/** 
 * Check that a customizable load condition is met
 * isLoadConditionMet is an overridable method to be used in Page objects that determines a page is ready.
 * the default behavior of this function is to simply return true. 
 */
boolean loadConditionMet = page.isLoadConditionMet(); 
```
### Waits
- are built in functions that wait for expected conditions before continuing up until a timeout period. 
- should only be used if immediately calling an Assert on an element would return a false result.
- provide human readable text log entries when called.
```
page.waitUntil().loaded();
page.waitUntil().correctPage();
page.waitUntil().jQueryToExist();
page.waitUntil().jQueryNotActive();

element.waitUntil().isDisplayed(timeoutInSeconds);
element.waitUntil().isSelected(timeoutInSeconds);
element.waitUntil().isNotSelected(timeoutInSeconds);
element.waitUntil().isEqualTo(text, timeoutInSeconds);
element.waitUntil().isNotEqualTo(text, timeoutInSeconds);
element.waitUntil().containsText(text, timeoutInSeconds);
element.waitUntil().doesNotContainsText(text, timeoutInSeconds);
element.waitUntil().isEnabled(timeoutInSeconds);
element.waitUntil().isNotEnabled(timeoutInSeconds);

```

### Asserts
- are built in functions that assert a page or element reaches an expected state before a timeout period.
- provide human readable text log entries when called.

```
page.assertPage().correctURL();
page.assertPage().loaded();

element.assertElement().isEnabled();
element.assertElement().isNotEnabled();
element.assertElement().isDisplayed();
element.assertElement().isNotDisplayed();
element.assertElement().isGreaterThan(number);
element.assertElement().isLessThan(number);
element.assertElement().containsText(text);
element.assertElement().doesNotContainText(text);
element.assertElement().equals(text);
element.assertElement().doesNotEqual(text);
element.assertElement().isSelected();
element.assertElement().isNotSelected();
element.assertElement().selectedStateIs(booleanState);

```