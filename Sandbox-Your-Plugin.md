## Changes in your Plugin for the Sandbox

The Export to RW6 Preflight performs a check on your plugin’s PLIST. You will need to add a BOOL to your plugin’s `Info.plist` file for the key `RWPluginSupportsSandbox` with the value set to YES.

You should also take this opportunity to add (or update) a string to your plugin’s `Info.plist` file for the `RWAddonSupportURLString` key, as well as a `RWAddonAuthor` string. This web address **must** be included if you choose to list your plugin in the [RapidWeaver Addons](http://www.realmacsoftware.com/addons) area. The RWAddonAuthor key will prevent your add-on from being shown as from an Unknown Developer within the RapidWeaver UI.

If your plugin does NOT use or require persistent file access you’re basically done - however you should check for:

- Absolute file paths
- NSOpenPanel and NSSavePanels
- Any private data access (that is, Address Book, Calendar or Location Services access)
- Any text fields that the user can enter file paths into

If your plugin allows the user to enter file paths, you will need to prompt the user to re-allow access to that path via an NSOpenPanel, and store the necessary security-scoped bookmark to the document. If your file references files on disk (instead of copying into the document bundle) via either drag and drop, or an NSOpenPanel you will need to make some further changes to your document.

Next Step: [[64-bit]]