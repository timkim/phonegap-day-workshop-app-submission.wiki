## Intro
In order to submit your app, you will need to package your app in a very specific way. Luckily, the PhoneGap/Cordova CLI contains many helpful commands to ease this process. However, there are still many common pitfalls to this step. 

## Table of Contents
Packaging for:

1. [Setting up your config.xml](#understanding-configxml)
1. [iOS]()
  1. [Setting up your certificates and provisioning profile]()
  1. [Using the PhoneGap CLI to package your app]()
  1. [Using XCode to package your app]()
  1. [Troubleshooting]()
1. [Android]()
  1. [Signing your app]()
  1. [Using the PhoneGap CLI to package your app]()
1. [Windows]()
  1. [Using the PhoneGap CLI to package your app]()
  1. [Using Visual Studio to package your app]()

## Understanding config.xml
Your config.xml is a key file for submitting your app. When your app enters the build phase of your project, the PhoneGap CLI will use this file to populate the packaged app's configuration. Therefore, it's really important that some values in this file don't change in order for your app to be accepted by the app store. 

Here's a snippet from the PhoneGap Developer App's config.xml:
```
<widget id="com.adobe.phonegap.app" version="1.5.13" xmlns="http://www.w3.org/ns/widgets" xmlns:gap="http://phonegap.com/ns/1.0">
    <name>PhoneGap</name>
    <description>
        The PhoneGap Developer app is a testing utility for web developers and designers using the PhoneGap framework. After installing this app on your device you will be able to connect it to the PhoneGap desktop app to instantly view and test your work
    </description>
    <author email="support@phonegap.com" href="http://phonegap.com">
        Adobe PhoneGap Team
    </author>
``` 
`<widget id>`: is a reverse domain name and unique identifier for your app. If you upload your app, change this value, and then try to upload as the same app, all of the app stores will reject your submission. Set this once and don't change it again.

`<widget version>`: controls the version number of your app. Ideally you should be increasing this value based on the semantic versioning paradigm, but as long as you upload in increasing version numbers the app stores won't reject your submission. 

`<widget name>`: 

`<widget description>`: 

`<author>`: