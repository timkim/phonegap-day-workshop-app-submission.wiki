## Submitting your App

## Table of Contents
1. [iOS](#submitting-for-ios)
  1. [Creating the iTunes application record](#creating-the-itunes-application-record)
  1. [Sending your ipa to the Apple Store](#sending-your-ipa-to-the-apple-store)
  1. [What to expect after submitting](#what-to-expect-after-submitting)
1. [Android](#submitting-for-android)
  1. [What to expect after submitting](#what-to-expect-after-submitting-1)
1. [Windows](#submitting-for-windows)

## Submitting for iOS
After you have finished packaging your app for iOS, it is now time to upload your ipa file. If you haven't uploaded your app before, you will need to create a new record for the app. 

### Creating the iTunes application record

Login to https://itunesconnect.apple.com/ and under `My Apps`, click the '+` to create a new app. Fill out all the information and it should create a new record. 

Next, you'll need to configure your page that gets listed on the App Store. In short, you'll need:

1. Application icons to be used for the App Store and Featured listing
1. Minimum of 1 screenshot per locale, up to 4 total. [See this screen shot guide for more information.](https://developer.apple.com/library/ios/documentation/LanguagesUtilities/Conceptual/iTunesConnect_Guide/Appendices/Properties.html)
1. App Preview Video (optional but highly recommended)

However, packaged with the App using your config.xml settings, you'll need:

1. Device home screen app icon
1. Splash screen 
1. Notification icons

Here's a sample from the PhoneGap Developer App:
```
<platform name="ios">
        <icon height="76" src="resources/icon/ios/icon-76.png" width="76" />
        <icon height="152" src="resources/icon/ios/icon-76@2x.png" width="152" />
        <icon height="72" src="resources/icon/ios/icon-72.png" width="72" />
        <icon height="144" src="resources/icon/ios/icon-72@2x.png" width="144" />
        <icon height="60" src="resources/icon/ios/icon-60.png" width="60" />
        <icon height="120" src="resources/icon/ios/icon-60@2x.png" width="120" />
        <icon height="180" src="resources/icon/ios/icon-60@3x.png" width="180" />
        <icon height="50" src="resources/icon/ios/icon-50.png" width="50" />
        <icon height="100" src="resources/icon/ios/icon-50@2x.png" width="100" />
        <icon height="40" src="resources/icon/ios/icon-40.png" width="40" />
        <icon height="80" src="resources/icon/ios/icon-40@2x.png" width="80" />
        <icon height="57" src="resources/icon/ios/icon.png" width="57" />
        <icon height="114" src="resources/icon/ios/icon@2x.png" width="114" />
        <icon height="29" src="resources/icon/ios/icon-small.png" width="29" />
        <icon height="58" src="resources/icon/ios/icon-small@2x.png" width="58" />
        <splash height="480" src="resources/splash/ios/Default~iphone.png" width="320" />
        <splash height="960" src="resources/splash/ios/Default@2x~iphone.png" width="640" />
        <splash height="1024" src="resources/splash/ios/Default-Portrait~ipad.png" width="768" />
        <splash height="2048" src="resources/splash/ios/Default-Portrait@2x~ipad.png" width="1536" />
        <splash height="768" src="resources/splash/ios/Default-Landscape~ipad.png" width="1024" />
        <splash height="1536" src="resources/splash/ios/Default-Landscape@2x~ipad.png" width="2048" />
        <splash height="1136" src="resources/splash/ios/Default-568h@2x~iphone.png" width="640" />
        <splash height="1334" src="resources/splash/ios/Default-667h.png" width="750" />
        <splash height="2208" src="resources/splash/ios/Default-736h.png" width="1242" />
        <splash height="1242" src="resources/splash/ios/Default-Landscape-736h.png" width="2208" />
    </platform>
```

The whole process is better detailed in this guide: [Apple app store customization page](https://developer.apple.com/library/ios/documentation/LanguagesUtilities/Conceptual/iTunesConnect_Guide/Chapters/FirstSteps.html)

### Sending your ipa to the Apple Store
There are a couple of different ways to send your package to the Apple Store. After you create a record in iTunes Connect, go to your app and click the `+ Version or Platform`:
![Click the version or platform](https://github.com/timkim/phonegap-day-workshop-app-submission/blob/master/images/ios_create_version.png)

This will create a new record for app submission. On this screen you'll be able to:

1. Version update information - create a short blurb on what's new 
1. Modify in app screen shots/videos
1. Modify the app description
1. Add keywords, change the support url, change the marketing url
1. Change App Icon
1. Change the copyright and contact information
1. Include review information where you supply your own email, name, address and some instructions to the reviewer on how to test your app
1. Set how you want to release this app version (manually vs automatically release on successful review vs release on a date)
1. Select which uploaded build for this version 
1. Submit for review

To send the built ipa to iTunes connect, you can use Xcode Organizer to send an archived project to iTunes Connect:
![organizer](https://github.com/timkim/phonegap-day-workshop-app-submission/blob/master/images/ios_xcode_organizer.png)

Or use Application Loader to upload your ipa file:
![application loader](https://github.com/timkim/phonegap-day-workshop-app-submission/blob/master/images/ios_xcode_application_loader.png)

After you upload your application, it'll go through a lengthy verification process which can take up to twenty minutes. During this process, it checks if there are conflicts with the app id, missing assets, or any other errors. Usually by the time you get to this step, the changes needed to fix the problem are easy to manage. 

### What to expect after submitting
The iOS review process definitely takes the longest out of the three platforms. For the PhoneGap Developer App, the review process is about a week. If you filled out the review information section, Apple will email you about the review progress. It usually takes a couple of days to move to the in-review process and another few to clear. If there are any problems, Apple will email you for further clarification and you may have to make changes to re-submit your app. 

[Here's a helpful list of the most common errors that pop up during the review process.](https://developer.apple.com/app-store/review/rejections/)

## Submitting for Android
After you have created your apk file, you'll need to upload it to the Google Play Store. Login to [https://play.google.com/apps/publish](https://play.google.com/apps/publish). If you haven't uploaded the created the app listing before, select the `+Add new Application` button. Otherwise, select your already uploaded app and select the `APK` and then `Upload new APK to Production`. Once you upload to the Google Play Store, it will verify the apk (check the app id, icons, etc). Then you can roll out to do an Alpha, Beta, or just straight to production. 

You can modify your app's details by going to the `Store Listing` tab. On that tab, you'll be able to include:

1. Title of the app 
1. Add a short description
1. Add a full description 
1. Upload screenshots for the phone and tablet resolutions (minimum two per resolution and max of eight)
1. Hi-Res icon
1. Feature graphic (needed if you want to have a graphic if you get featured)
1. Promo graphic (for use with older Android devices < 4.0)
1. TV banner
1. Promo video
1. Change application type
1. Change application category
1. Set the Content rating
1. Set the New Content rating (have to complete a questionnaire)
1. Add contact details: website, email and phone
1. Include a privacy policy

To note: The launch icons, splash screens and notification icons should have been included in your packaged app. 

### What to expect after submitting
There is no review process for Android other than doing your own Alpha/Beta roll out. Once you publish to production, the apk that you uploaded will begin appearing in the store a few hours after publishing. So make sure you test your app because there will be no reviewer to catch any errors!

## Submitting for Windows
Once you have your xap all packaged up, login to the [Windows Dev Center](https://developer.microsoft.com/dashboard/). If you haven't submitted your app to the Windows Dev Center, head to the Dashboard and click on the 'Create a new app' link. This will create the record for your app and as well as check the name availability. Otherwise, you can create a new Submission and then be guided through a wizard to update your app. 

To have a listing in the Windows Phone Store, you'll need to have:

1. Icons for the Windows Phone Store
1. Screenshots of the app for the Windows Phone Store (minimum one screenshot in the highest resolution supported by your app and up to eight screenshots per resolution).
1. Optional promotional images (but recommended)

For each submission, you can modify:

1. The pricing and availability (how much and which locals can download the app)
1. App properties (what genre of app and rating for age, etc)
1. The uploaded xap package
1. The description of the app
1. Notes for certification (instructions for the app reviewer)

To note: The launch icons, splash screens and notification icons should have been included in your packaged app. 

[A complete list of options you can enable for your app can be found here](https://msdn.microsoft.com/library/windows/apps/hh694062.aspx)

After you have submitted your app, a review process will take place. The Windows Phone Store reviewers are fairly quick and for the PhoneGap Developer App, the process takes about three days. However, they don't email you so you have to login to check on the status of the submission. 
