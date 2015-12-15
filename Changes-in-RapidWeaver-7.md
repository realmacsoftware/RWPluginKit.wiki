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
```