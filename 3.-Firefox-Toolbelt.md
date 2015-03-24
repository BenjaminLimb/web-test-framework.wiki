I personally love to use firefox for my initial test creation because it doesn't require any additional drivers to run.  I can also use Add-ons like Firebug and Firefinder to work with elements in identifying good selectors to use for my Page Objects.

### How to set up your firefox tool-belt:
1. Download and Install Firefox
 ***Turn off automatic updates so that when new versions of firefox come out your tests won't break before selenium  releases updates to work with new versions. See <http://www.seleniumhq.org/>

2. Set up a firefox profile to run your tests with.(This is especially helpful so you can use firebug and firefinder as you are debugging your tests.
<https://support.mozilla.org/en-US/kb/profile-manager-create-and-remove-firefox-profiles>

3. Install Firefox Add-on Firebug
<https://addons.mozilla.org/en-US/firefox/addon/firebug/?src=search>

4. Install Firefox Add-on 
<https://addons.mozilla.org/en-US/firefox/addon/firefinder-for-firebug/>

5. Configure Selenium to use your firefox profile
Set the property webdriver.firefox.profile=yourProfileNameHere
<https://code.google.com/p/selenium/wiki/FirefoxDriver>