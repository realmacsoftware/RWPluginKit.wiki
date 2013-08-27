## About The Sandbox
Before you start down the road to sandboxing your plugin, we highly recommend that you make yourself comfortable and familiar with Apple’s own Sandbox Design Guide. It provides you with all the technical details regarding how the sandbox is implemented.

This How-To guide assumes you are familiar with the Apple documentation, and you understand the information on the Reference page.

## General Points
As RapidWeaver plugins run within RapidWeaver’s own process (i.e. they appear in Activity Monitor as “RapidWeaver”), all third-party plugins have to adhere to the sandbox rules set by RapidWeaver.

Sandboxing is required for the Mac App Store, and to ensure that customers can continue to switch between App Store and Direct versions of RapidWeaver we will be sandboxing both versions (otherwise, the Mac App Store version will use a different set of preferences and App Support folder locations).

When RapidWeaver 5 and RapidWeaver 6 are installed on your system, you will need to pay careful attention to the version of RapidWeaver that is handling any requests to install a plugin (as RapidWeaver 5 will not see plugins installed via RapidWeaver 6, and vice-versa).

## First Steps to Sandboxing
Before making any further changes to your plugin, we’d recommend you audit your code and UI for the following:

- Absolute file paths
- NSOpenPanel and NSSavePanels
- Any private data access (that is, Address Book, Calendar or Location Services access)
- Any text fields that the user can enter file paths into

The areas above are ones which will, in our experience, need careful attention (and error handling).

Any sandbox-unsafe calls will be logged to the Console by sandboxd with a stack trace (see [“Debugging the Sandbox”](https://github.com/realmacsoftware/RWPluginKit/wiki/Reference#debugging-the-sandbox)). Whilst Apple’s own advice is that you can ignore any logged sandbox violations so long as they don’t cause a crash or affect the functionality of your app/plugin, we highly recommend that you eliminate anything that causes sandbox violations to be logged by your plugins.

Next Step: [[Sandbox Your Plugin]]