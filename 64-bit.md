## Going 64-bit

RapidWeaver 6 is 64-bit **only**, and your RapidWeaver plugins must use the .rapidweaverplugin file extension. When rebuilding your plugin, link against the 64-bit version of RMKit included with RapidWeaver 6.0.

RapidWeaver 6 no longer links against QuickTime.framework as this framework is not 64-bit, and you should audit your code for any calls to this framework.

[This 64-bit migration guide from Apple](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/Cocoa64BitGuide/64BitChangesCocoa/64BitChangesCocoa.html) may prove useful in auditing other areas of your code to ensure 64-bit readiness.

Next Step: [[Persistent File Access]]