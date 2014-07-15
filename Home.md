RWPluginKit is the SDK used to build plugins for RapidWeaver. As we get closer to the RapidWeaver 6 launch we will be documenting the changes to the SDK here, including example code for the sandbox transition.

There are three areas of particular importance in your adoption of the RapidWeaver 6 Plugin SDK:

- Sandboxing
- RapidWeaver 6 being 64-bit only
- RapidWeaver 6 has a new design, and Plugin Icon Template PSDs are [included with the SDK](https://github.com/realmacsoftware/RWPluginKit/tree/master/Assets). We recommend that you make your plugin fit in with RapidWeaver by using it - however it is not required that you use this design.

The documents in this wiki will provide you with details on how to move to RapidWeaver 6.

As the methods to offer sandbox-safe file access are not available across the many versions of OS X supported by RapidWeaver 5, RapidWeaver 6 uses a new document format that is not backwards compatible. You can export from RapidWeaver 5 to RapidWeaver 6, but not _vice versa_. We strongly advise developers to ensure that they move to RapidWeaver 6 (and RapidWeaver-6-only) plugins as quickly as possible, and RapidWeaver 6’s `.rapidweaverplugin` extension for plugins means that only RapidWeaver 6 will open these plugin types.

## Documentation

- [[Sandboxing How-To Guide]]
- [[Reference]]

## SDK Details

- [[SDK Roadmap]]

## Looking for the Theme SDK?

Details of the changes to the RapidWeaver Plugin SDK are also [now available on Github](https://github.com/realmacsoftware/RWThemeKit/tree/master).