## Intro
In order to submit your app, you will need to package your app in a very specific way. There are a lot of pitfalls in this particular step, so it's helpful to have a release process that involves a checklist. 

## Table of Contents
1. [Setting up your config.xml](#understanding-configxml)
1. [iOS](#ios)
  1. [Registering your App ID in Member Center](#registering-your-app-id-in-member-center)
  1. [Setting up your certificates and provisioning profile](#setup-your-certificates-and-provisioning-profile)
    1. [Creating a signing identity](#to-create-a-signing-identity)
    1. [Creating your store provisioning profile](#creating-your-store-provisioning-profile)
        1. [Did you know this about provisioning profiles?](#did-you-know-this-about-provisioning-profiles)
    1. [Creating your certificate signing request from a non-macOS machine](#creating-your-certificate-signing-request-from-a-non-macos-machine)
  1. [Using the PhoneGap CLI to package your app](#build-your-ios-app-with-the-phonegap-cli)
  1. [Using Xcode to package your app](#build-your-ios-app-with-xcode)
1. [Android](#android)
  1. [Signing your app](#sign-your-android-app)
  1. [Using the PhoneGap CLI to package your app](#build-your-android-app-with-the-phonegap-cli)
  1. [Keep your keystore safe](#keep-your-keystore-safe)
1. [Windows](#windows)
  1. [Using the PhoneGap CLI to package your app](#build-your-windows-app-with-the-phonegap-cli)
  1. [Using Visual Studio to package your app](#build-your-windows-app-with-visual-studio)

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

`<name>`: The name of the app. 

`<widget description>`: The description of the app. 

`<author>`: Authors of the app. 

[To further customise your `config.xml` file, read this doc for the complete list of values and attributes.](http://cordova.apache.org/docs/en/latest/config_ref/index.html)

## iOS
Packaging for iOS is by far the most complicated and error prone process. The most common errors are provisioning and certificate errors occur when you try to build your app. If you find yourself running into these errors, you are in good company! Luckily, these errors are actually not too hard to solve once you get a hang of the process. To note, you must have a mac and XCode to package for iOS. 

### Registering your App ID in Member Center
In order to submit your app to Apple App Store, you need to setup an App ID in the Member Center. This App ID should match the `widget id` value. You can also allow certain App Services to be turned on or off.

From the [Apple documentation](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/MaintainingProfiles/MaintainingProfiles.html):

1. In Member Center, select Certificates, Identifiers & Profiles.
1. Under Identifiers, select App IDs.
1. Click the Add button (+) in the upper-right corner.
1. Enter a name or description for the App ID in the Description field.
![Create an app id](https://github.com/timkim/phonegap-day-workshop-app-submission/blob/master/images/ios_create_id.png)
1. Set the explicit App ID to the `widget id` value from your config.xml.
![Set an explicit app id](https://github.com/timkim/phonegap-day-workshop-app-submission/blob/master/images/ios_explicit_app_id.png)
1. Next you can select the various App Services that you think your app will need.
![Select app services](https://github.com/timkim/phonegap-day-workshop-app-submission/blob/master/images/ios_app_services.png)

### Setup your certificates and provisioning profile
To setup your certificates, you should know that there are two types: development and distribution. The differences as explained by the [Apple documentation](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/MaintainingCertificates/MaintainingCertificates.html):

"A **development certificate** identifies you, as a team member, in a development provisioning profile that allows apps signed by you to launch on devices. 

A **distribution certificate** identifies your team or organization in a distribution provisioning profile and allows you to submit your app to the store. Only a team agent or an admin can create a distribution certificate."

To set up your certificate, you will create a signing identity through Xcode and then make sure it shows up in the Member Center and in your Keychain Access. For app submission, you must create a **distribution certificate** and sign the app with it. To note, to create a distribution certificate, you must be a team agent in the Member Center. 

### To create a signing identity:
From the [Apple documentation](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/MaintainingCertificates/MaintainingCertificates.html):

1. In the Xcode Preferences window, click Accounts.
1. Select the team you want to use, and click View Details.
![Create a certificate](https://github.com/timkim/phonegap-day-workshop-app-submission/blob/master/images/ios_create_certificate.png)
1. In the dialog that appears, click the Create button in the row of the type of certificate you want to create.
![Select certificate type](https://github.com/timkim/phonegap-day-workshop-app-submission/blob/master/images/ios_create_certificate_type.png)

Next, you should make sure the certificates are valid in the Member Center and in your Keychain access. If all is successful, it should show up in both locations. 

![Member center certificate](https://github.com/timkim/phonegap-day-workshop-app-submission/blob/master/images/ios_verify_certificate_member_center.png)

![Keychain access](https://github.com/timkim/phonegap-day-workshop-app-submission/blob/master/images/ios_verify_keychain_expand.png)

**Important debugging tip:** If your certificate is getting rejected when you are building your app, check your Keychain access and make sure you can expand the triangle on your certificate. Also make sure it has the green checkmark. If there isn't a green checkmark or if you aren't able to expand the triangle, your certificates are invalid and will need to be re-installed! You can do this by re-downloading the certificate from the Member Center and double clicking the .p12 file. [Further certificate troubleshooting can be found here](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/Troubleshooting/Troubleshooting.html).

### Creating your store provisioning profile
There are a few types of provisioning profiles: development, ad hoc and store. For app submission, you will need to use the store provisioning profile. However, an interesting fact is that you can upload your app to the store if you have a distribution certificate and don't enable any app services. In order to create a store provisioning profile, you have to a distribution certificate already.

To create a provisioning profile according to the [Apple docs](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/MaintainingProfiles/MaintainingProfiles.html):

1. In Certificates, Identifiers & Profiles, select Provisioning Profiles.
1. Click the Add button (+) in the upper-right corner.
1. Select the distribution method, and click Continue.
1. For iOS and watchOS apps, select App Store.
1. Choose the App ID you used for development (the App ID that matches your bundle ID) from the App ID pop-up menu, and click Continue.
1. If you used a team provisioning profile during development and the menu contains only the Xcode Wildcard App ID, select it. 
1. If the menu contains an Xcode-managed explicit App ID (it begins with “Xcode” and contains your bundle ID), select that App ID. If you created your own App ID, select that one.
1. Select your distribution certificate, and click Continue. A store provisioning profile contains a single distribution certificate.
1. Enter a profile name, and click Generate.
1. Wait while Member Center generates the provisioning profile.
1. At the bottom of the page, Click Done.

Once you have the provisioning profile, you can either download it from the Member Center or use Xcode to manage it. Just make sure to double click the provisioning profile file if you download it manually. 

To download it from Xcode:

1. In the Xcode Preferences window, click Accounts.
1. Select your team, and click View Details.
![download provisioning profile](https://github.com/timkim/phonegap-day-workshop-app-submission/blob/master/images/ios_save_provisioning_profile.png)
1. In the dialog that appears, click the "Download all” button in the lower-left corner under the Provisioning Profiles table. Xcode updates the list of profiles in the Provisioning Profiles table.

#### Did you know this about provisioning profiles?

Provisioning profiles contain all the certificates linked to the provisioning profile. For Developer provisioning profiles, this will contain all the Developer certs, but for Production/Ad-hoc provisioning profiles, it will only contain the one. 

Even if you delete a certificate in your `Keychain Access`, it may re-appear since it is contained in a provisioning profile (that may have expired), so clear out unused provisioning profiles!

### Creating your certificate signing request from a non-macOS machine

You can create a [Certificate Signing Request](https://en.wikipedia.org/wiki/Certificate_signing_request) using [OpenSSL](http://www.openssl.org/). There is a blog post outlining this at [https://www.iandevlin.com/blog/2012/11/phonegap/building-an-ios-signing-key-for-phonegap-in-windows](https://www.iandevlin.com/blog/2012/11/phonegap/building-an-ios-signing-key-for-phonegap-in-windows).

Using the steps above in the blog post, you would generate a private key, and using that private key, you will create a Certificate Signing Request (.csr) file, which you will upload to the [iOS Developer Portal](https://developer.apple.com/account) when you [create a certificate](https://developer.apple.com/account/ios/certificate/). This process will at the end allow you to download your  certificate (.cer). Using additional steps in the blog post, you would convert the .cer to a .pem file. Using the .pem file along with your private key, you will then generate a .p12 file.

Using this .p12 file (your certificate and private key) and [your provisioning profile](https://developer.apple.com/account/ios/profile/) associated with your certificate, you can upload these to a build service such as [Adobe PhoneGap Build](https://build.phonegap.com).

### Build your iOS app with the PhoneGap CLI
This is the command you will use to build the signed app for store submission:
`phonegap build ios --verbose --device --release --buildConfig=./path/to/my/build-config.json`

You'll notice that we have the flags `--device`, `--release`, and `--buildConfig`. The flags `--device` and `--release` are fairly self explanatory. That is, we are building for a release that can be installed on device. However, the `--buildConfig` flag is fairly new and not widely in use (at this time of writing). Basically this file lets the PhoneGap CLI know how to sign your app based on a `development` or `release` mode. 

Here's what it should look like:
```
{
     "ios": {
         "debug": {
             "codeSignIdentity": "iPhone Developer",
             "provisioningProfile": "xxxxx-xxxxx-xxxxx-xxxxx"
         },
         "release": {
             "codeSignIdentity": "iPhone Distribution",
             "provisioningProfile": "xxxxx-xxxxx-xxxxx-xxxxx"
         }
     }
 }
```

To actually fill out those X'd out values, you need to use Xcode to find what the provisioning profile's name as they exist on your system. 

To find the provisioning profile's name on your system:

1. In the Xcode Preferences window, click Accounts.
1. Select your team and navigate to the provisioning profile that allows you to distribute to the store
1. Right click on it and select 'Show in Finder'
![Provisioning profile show in finder](https://github.com/timkim/phonegap-day-workshop-app-submission/blob/master/images/ios_find_provisioning_profile.png)
1. Take note of what the name of this file is and copy the file name to the json file. 
![Provisioning profile file name](https://github.com/timkim/phonegap-day-workshop-app-submission/blob/master/images/ios_provisioning_profile_on_system.png)

After running the command successfully, your ipa file should be built in the `yourProjectFolder/platforms/ios/build/device/YourAppName.ipa`.

### Build your iOS app with Xcode
To build your app with Xcode:

1. Make sure to update the ios platform folder by running the command: `phonegap build ios --device --release`
1. Open the `platforms/ios/YourApp.xcodeproj` Xcode project. 
1. Navigate to the `Build Settings` tab of your project
1. Make sure to set the proper Code Signing properties
![Code signing](https://github.com/timkim/phonegap-day-workshop-app-submission/blob/master/images/ios_code_signing.png)
1. Product > Archive

## Android

### Sign your Android App
To submit your Android App to the store, your app requires to be signed using a keystore file that is generated using a Java tool. Here's the syntax to generate the keystore file:

```
keytool -genkey -v -keystore <keystoreName>.keystore -alias <Keystore AliasName> -keyalg <Key algorithm> -keysize <Key size> -validity <Key Validity in Days>
```

And an example:
```
keytool -genkey -v -keystore myapp.keystore -alias myappmobileapps -keyalg RSA -keysize 2048 -validity 10000

keystore password? : xxxxxxx
What is your first and last name? :  xxxxxx
What is the name of your organizational unit? :  xxxxxx
What is the name of your organization? :  xxxxxxx
What is the name of your City or Locality? :  xxxxxxx
What is the name of your State or Province? :  xxxxx        
What is the two-letter country code for this unit? :  xx
```

Once you have generated the keystore file, you can sign your app using the `jarsigner` tool:
```
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore <keystorename <Unsigned APK file> <Keystore Alias name>    
```
And as an example:
```
$ jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore myapp.keystore Example-release-unsigned.apk xxxxxmyapp
```
[Source](http://developer.android.com/tools/publishing/app-signing.html)

### Build your Android App with the PhoneGap CLI
Building your Android App is one of the easier tasks. Simply run: 
```
phonegap build android --verbose --release --buildConfig=./path/to/my/build-config.json
```

Using the `--buildConfig` flag, you can setup a json file to automatically sign the Android app for you. Otherwise, you will have to manually run the signing command as described in the previous section. To setup the buildConfig json file, follow this example and fill in the appropriate values for you:
```
{
     "android": {
         "debug": {
             "keystore": "path/to/my-app.keystore",
             "storePassword": "secretPassword!",
             "alias": "myAlias",
             "password" : "secretPassword!",
             "keystoreType": ""
         },
         "release": {
             "keystore": "path/to/my-app.keystore",
             "storePassword": "secretPassword!",
             "alias": "myAlias",
             "password" : "secretPassword!",
             "keystoreType": ""
         }
     }
 }
```
### Keep your keystore safe

You need to keep your keystore in a safe place. If you lose it, you can't update your app, thus you will lose all those users that have already installed your app. As a result, you will have to publish a new app, and can't use the current one, if you lose your keystore.

## Windows
### Build your Windows App with the PhoneGap CLI
To build your Windows App, run:
```
phonegap build wp8 --release --verbose
```
If the command runs successfully, your compiled app should be located in `yourProjectFolder/platforms/wp8/Bin/Release/CordovaAppProj_Release_AnyCPU.xap`.

### Build your Windows App with Visual Studio

1. Make sure your platform files are up to date:
```
phonegap build wp8
```
1. Then navigate to `yourProject/platforms/wp8/YourProject.sln`. 
1. Set the target to be `Device` and `Release` and then click the green arrow.
![WP Set Target](https://github.com/timkim/phonegap-day-workshop-app-submission/blob/master/images/wp_set_target.png)
1. Your compiled app should be located in `yourProjectFolder/platforms/wp8/Bin/Release/CordovaAppProj_Release_AnyCPU.xap`.
