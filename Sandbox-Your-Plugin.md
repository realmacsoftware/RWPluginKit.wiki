## Changes in your Plugin for the Sandbox

The “Export to RW6” Preflight in RapidWeaver 5.4 performs a check on your RapidWeaver 5 plugin’s PLIST. You will need to add a BOOL to your plugin’s `Info.plist` file for the key `RWPluginSupportsSandbox` with the value set to YES.

> The `RWPluginSupportsSandbox` is not used in RapidWeaver 6 plugins, as any plugin that targets RapidWeaver 6 must be sandbox ready. It is only of use to plugins in RapidWeaver 5.4.

You should also take this opportunity to add (or update) a string to your plugin’s `Info.plist` file for the `RWAddonSupportURLString` key, as well as a `RWAddonAuthor` string. This web address **must** be included if you choose to list your plugin in the [RapidWeaver Addons](http://www.realmacsoftware.com/addons) area. The RWAddonAuthor key will prevent your add-on from being shown as from an Unknown Developer within the RapidWeaver UI.

If your plugin does NOT use or require persistent file access you’re basically done - however you should check for:

- Absolute file paths
- NSOpenPanel and NSSavePanels
- Any private data access (that is, Address Book, Calendar or Location Services access)
- Any text fields that the user can enter file paths into
- Any attempts to directly read preference files on-disk instead of via `NSUserDefaults` or `CFPreferences`. **Do not attempt to read preferences directly from a PLIST.**

If your plugin allows the user to enter file paths, you will need to prompt the user to re-allow access to that path via an NSOpenPanel, and store the necessary security-scoped bookmark to the document. If your file references files on disk (instead of copying into the document bundle) via either drag and drop, or an NSOpenPanel you will need to make some further changes to your document.

## Migrating Content from the RapidWeaver 5 App Support Folder

If your plugin stores content in the App Support folder, you should consider monitoring the `RWDidPerformSandboxMigration` boolean in the RW6 using `NSUserDefaults` to see whether the user has migrated from RapidWeaver 5, and respond accordingly - either by prompting the user, or ideally by seamlessly copying over your data from RW5 to your own sub-folder of the RW6 app support folder.

RapidWeaver has a temporary entitlement to access the RW5 App Support folder. We don’t envisage this disappearing in the near future, but remember that it is a temporary entitlement and that a policy change by Apple may require its unexpected removal. You **must** gracefully handle the inability to access the App Support folder.

Next Step: [[64-bit]]