## Enable Verbose Logging for Plugin Updates

RapidWeaver 6 includes plugin update checking to negate the need to include a copy of Sparkle. Optional plugin update logging can be enabled by entering the following in the Terminal.

`defaults write com.realmacsoftware.rapidweaver6 RWVerboseAddonUpdateChecking YES`

## Sandbox Reference Guide

RapidWeaver 5.4 will accompany RapidWeaver 6. Please ensure you are familiar with the differences between RapidWeaver 5.4 and 6.0.

### RapidWeaver 5.4
- Not Sandboxed
- 32-bit app
- 32-bit RMKit
- OS X 10.6.8+
- Open & Save .rwsw (Sandwich) Documents
- Exports .rw6 Documents on versions of OS X supported by RW6

### RapidWeaver 6
- Sandboxed (N.B. Both the Mac App Store **and** Direct versions will be sandboxed)
- 64-bit only app
- 64-bit RMKit
- Opens & Saves .rw6 Documents

## WWDC Sandboxing Reference Video
If you are unfamiliar with the concept of sandboxing, please watch [WWDC 2013 session 710](https://developer.apple.com/wwdc/videos/index.php?id=710)!

## More Details on the Sandbox

As a result of being sandboxed, all RapidWeaver 6 resources (including the Preferences and App Support folder) are stored in the following Finder location:

`~/Library/Containers/com.realmacsoftware.rapidweaver6/`

Please be aware that you **must not** use this path in your code - this is simply for your reference in locating the sandbox in the Finder: instead, you should make use of the NSString method `stringByExpandingTildeInPath`. **Under no circumstances** should you use absolute paths.

As the sandbox gives the app the equivalent of a user home directory, the RapidWeaver App Support folder is located at:

`~/Library/Containers/com.realmacsoftware.rapidweaver6/Data/Library/Application Support/`

Reminder: **Under no circumstances** should you use absolute paths. This path is documented solely for your reference.

## Sandboxing Entitlements in RapidWeaver 6

The following entitlements are the ones that we will be officially supporting in RapidWeaver 6. Remember that your plugin will be running in the RapidWeaver process, and you are bound by the entitlements applied to RapidWeaver 6.

We may, at our discretion, include other entitlements (including temporary ones) however unless documented below any other entitlements should be treated as a Private API that you cannot depend on, and you should not assume their presence when updating your plugins. In short: anything deemed “Private API” should **not** be used in your plugins.

The entitlements below are all set to YES in the RapidWeaver entitlements file and are considered a Public API, and documented part of the RapidWeaver Plugin SDK.

- Sandbox Enabled
- Network: Allow Outgoing Connections
- Network: Allow Incoming Connections
- Printing
- Allow Address Book Data Access
- User Selected Files: Read & Write
- Music Folder: Read-Only
- Pictures Folder: Read-Only
- Movies Folder: Read-Only

Should you wish to confirm the entitlements that RapidWeaver has applied to it, you can run the following Terminal command with the path to the RapidWeaver app:

`codesign -d --entitlements - /path/to/RapidWeaver.app`

You cannot modify the entitlements of RapidWeaver yourself.

We will not be adding carte-blanche entitlements to RapidWeaver as this defeats the point of the sandbox, and would not pass App Review. Please bear in mind that only truly extraordinary circumstances or technical reasons would give us cause to consider adding to the entitlements that RapidWeaver uses.

## Debugging the Sandbox

When debugging your plugins in a sandboxed build of RapidWeaver, it may be useful to set up a custom Console query to look for log messages from `sandboxd`.  Any attempts by RapidWeaver to access resources which it is not permitted to access are logged to the console by sandboxd and include a stack trace to help you figure out where the requests are coming from.