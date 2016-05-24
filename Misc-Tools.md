1. [Fastlane - https://fastlane.tools](https://fastlane.tools)

    A bunch of command-line tools to help manage the iOS development process, and manage the iOS Developer Portal.

2. [isign - https://github.com/saucelabs/isign](https://github.com/saucelabs/isign)

    `codesign` your iOS / macOS apps on Linux. Doesn't help you build your app on Linux (you are still constrained to a macOS box), but it will allow you to re-sign a binary for various purposes. For example, you could distribute a binary (thus your source is still closed), and a developer with a cert can re-sign it, then deploy the app using [ios-deploy](https://) for example. Since `Xcode 7`, anyone can deploy to a device without a Developer Program account -- you only need an Apple ID, and you can get your certs that way (check your `Keychain Access` app).

3. [Adobe PhoneGap Build - https://build.phonegap.com](https://build.phonegap.com)

    Simply upload your HTML5, CSS, and JavaScript assets to the Adobe® PhoneGap™ Build cloud service and we do the work of compiling for you. You don't even need a macOS machine to [generate the certificate signing request needed to create your code signing certificates](packaging#creating-your-certificate-signing-request-from-a-non-macos-machine).