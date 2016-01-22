**ALL DETAILS IN THIS DOCUMENT ARE SUBJECT TO CHANGE PRIOR TO RAPIDWEAVER 7’S RELEASE**

## Controlling whether a page can be created

In RapidWeaver 7, we're allowing you to decide if a new page can be created using your plugin. You could use this to provide different pricing tiers for example (more pages for more $$$), or to ensure that only one instance of your plugin ever exists in a project.

To do this, implement the `+canCreateNewPage:` method and return either YES or NO. If you return NO, you are expected to populate the error reference with a reason why the page creation was denied.

For example, to limit the number of instances of your plugin in a project to three you might do something like this:

```objc
NSInteger currentNumberOfPages = 0;
NSInteger allowedNumberOfPages = 3;
+ (BOOL)canCreateNewPage:(NSError **)errorRef
{
    if (currentNumberOfPages == allowedNumberOfPages){
        *errorRef = [NSError errorWithDomain:[[NSBundle bundleForClass:[self class]] bundleIdentifier] code:0 userInfo:@{NSLocalizedDescriptionKey : @"Some error message here"}];
        return NO;
    }
    currentNumberOfPages++;
    return YES;
}

- (void)dealloc
{
    currentNumberOfPages--;
    [super dealloc];
}
```

You will also want to take care to ensure this functionality works as expected when a document is loaded from disk (since in the example above, the counter will be reset to 0 but may already have 3 pages).

## Providing a different icon for the "Add Page" menu

Now that RapidWeaver 7 has a dark sidebar, you might like to provide a different icon for RapidWeaver 7's "Add Page" menu. To do it, simply add an icon file to your plugin named the same as your existing `RWPluginIconSmall` icon, but append `_addmenu` to the end of the filename:

- `plugin.png` -> `plugin_addmenu.png`
- `plugin@2x.png` -> `plugin_addmenu@2x.png`

## Handling migrations

In RapidWeaver 7 it is possible to change where your addons are stored. If the user changes this location and chooses to move any existing addons in the process, your plugin will be notified:

``` objc
+ (void) willMigrateAddonLocation
{
	// If you'd like to be notified if the user migrates their addon folder to a new location,
	// implement this method and do any necessary work before returning
}
```

Please note: if the user decides _not_ to move existing addons then you will not be notified of a change in location.

## Memory Management

As of RapidWeaver 7 Public Beta 1, RapidWeaver will no longer call `-unloadPluginOnDocumentClose`, as we have improved the memory footprint of RapidWeaver. If you were previously using `-unloadPluginOnDocumentClose` to do any teardown, you should move that teardown to `-dealloc`, as we’ve fixed the issue that blocked `dealloc` from being called.