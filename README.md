<div align="left">
  <h1>EoL Notice</h1>
  <p><b>PancakeStore is officially EoL (End-of-Life) as of 8/22/2026.</b></p>
  <p>Apple has implemented server-side changes to the iTunes API that's used in PancakeStore, as well as other popular tools such as <a href="https://github.com/majd/ipatool/">ipatool</a>, which primarily include <b>SEP-based device attestation.</b> What this means, in short, is that PancakeStore <b>will not work ever again</b> unless someone figures out an alternative route for downgrading apps, or successfully re-implements the attestation logic (both of which are very difficult).</p>
  <p>Until then, <b>consider the project EoL.</b></p>
  
  <p><b>Update 12/18/2026:</b><br>We have been aware that an upstream fix from ipatool has been available, amongst various other tools with working authentication. However, we are yet to see a new authentication strategy implemented without adding a number of additional dependencies to the project or thousands of lines of code written entirely by AI. Additionally, license conflicts from MuffinStoreJailed make bringing in third-party work very complicated, and PancakeStore likely conflicts as is.<br>We have no plans to continue or update PancakeStore without a full rewrite of the project, which we also currently have no plans to do. In the meantime, you may seek out a slopped-up fork to shove your account details into instead at your own risk.</p>
</div>

<div align="center">
  <br>
  <img src="https://github.com/jailbreakdotparty/PancakeStore/blob/main/PreviewIcon.png?raw=true" alt="App Icon" width="175">
  <br>
  <h1>PancakeStore</h1>
  <p>iOS app downgrader based off of <a href="https://github.com/mineek/MuffinStoreJailed-Public">MuffinStore Jailed</a>.</p>
  <p>Supports iOS 16.4 and later.</p>
  <p><a href="https://jailbreak.party/discord">Discord Server</a> • <a href="https://jailbreak.party">Our Website</a></p>
</div>

>[!WARNING]
> **Logging in may break at random due to Apple's constant server-side changes.** If login fails, make sure that you're on the latest version of PancakeStore. Do NOT open any issues or ask for support regading logins. It will not speed up the process of fixing [authentication](https://jailbreak.party/pancakestore/authentication).

## Before you continue...
- Not only is authentication unstable, but there is no guarantee that user data will be retained when downgrading! Use this tool at your own risk.

## Installation
Please make sure that the following requirements are met:
- Your device is running iOS 16.4 or later.
- You have an Apple ID with 2FA enabled (highly recommended to be the one your iDevice is signed in with).
- You have a sideloading method of your choice to install this tool. Almost all methods of sideloading, including TrollStore and LiveContainer, are supported.

## Usage
The target app must meet the following requirements:
- This app has been purchased from the App Store with the same Apple ID you're using to log in.
- The app isn't installed on your device (offloading works).
- The app actually has vaild versions to downgrade to (some don't, so keep this in mind).

> Do NOT ask for support if a specific app can't be downgraded or crashes on launch. There is nothing we can do about this.

## Troubleshooting
- **"Failed to get pod" error:** This usually means that logging in will be impossible on this Apple ID, or that a server-side change has broke authentication. Please don't open any issues or ask for support if you get this error.
- **"Safari can't open the page" error:** Go to Settings > Apps > Safari, and under "Privacy & Security," disable "Not Secure Connection Warning." Also ensure that you don't have any VPN or DNS settings that might be affecting this.

## Credits
- [Mineek](https://github.com/mineek): Created the original project.
- [skadz108](https://github.com/skadz108): Project maintainer, backend developer, and various authentication fixes.
- [lunginspector](https://github.com/lunginspector): Frontend manager and QoL improvements.

**Translators**

- [Isacucho](https://github.com/isacucho): Spanish
- [gerda](https://github.com/gerdaroot): Russian
- [rooootdev](https://github.com/rooootdev): German
- [TrollStoreX](https://github.com/TrollStoreX): Chinese (Simplified)
- [neonmodder123](https://github.com/neonmodder123): Arabic
- [Jurre](https://github.com/jurre111): Dutch
- [MineTurtlee](https://github.com/MineTurtlee): Vietnamese
- [nxtcoreee3](https://github.com/nxtcoreee3): Swedish, Romanian, and Norwegian
- [fil](https://github.com/tiziodied): Italian
