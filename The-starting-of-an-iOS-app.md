# Steps: 

- you have to prepare environment for iOS. Details are provided here: http://appium.io/slate/en/master/?ruby#system-setup-(ios)

- you have to download the desktop app [for Mac OS X](https://bitbucket.org/appium/appium.app/downloads/) or install it using _npm_ 
_$ npm install -g appium_ or _$ npm install appium@required_version_

- it needs to launch the appium server. If you use the server installed via npm then 

  _$ node **the_path_to_js_file** --arg1 value1 --arg2 value2_ 
where **the_path_to_js_file** is the full path to **appium.js** file (if the node server version version <= 1.4.16) or **main.js** (if the node server version version >= 1.5.0). It is not necessary to use arguments. The list of arguments: http://appium.io/slate/en/master/?ruby#appium-server-arguments

# The starting of an app

It looks like creation of a common [RemoteWebDriver](https://selenium.googlecode.com/git/docs/api/java/org/openqa/selenium/remote/RemoteWebDriver.html) instance. 

[Common capabilities](http://appium.io/slate/en/master/?ruby#the---default-capabilities-flag)

[iOS-specific capabilities](http://appium.io/slate/en/master/?ruby#ios-only)
