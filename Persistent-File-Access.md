## Persistent File Access

If your plugin references files outside the RapidWeaver sandbox, you’ll need to make sure you support sandbox-safe file access - Security Scoped Bookmarks.

It is important that plugin developers only use the methods provided by RapidWeaver to export security-scoped bookmark data. **Do not** attempt to access the RapidWeaver document object directly to create security scoped bookmarks using Apple’s own sample code.


### Exporting from RapidWeaver 5.4 to RapidWeaver 6

Simply use the File > Export to RapidWeaver 6 menu item to kick this off.

As far as plugins are concerned, an "upgrade export" is exactly the same as a regular save operation. For plugins that don't require security-scoped file access there's nothing to do. Your data should be exported to the new document without issue.

For plugins that do require security-scoped file access, we need to modify our save routine to register said file URLs. We do this via the following API method:

`- (NSString *)registerFileURL:(NSURL *)fileURL error:(NSError **)error;`

Calling this on the plugin instance will return a _identifier_ for the provided URL. This identifier is all the plugin requires to track this file across runs of the application. Take the provided identifier and include it in your archive data when saving. For example:

	NSString *bookmarkToken = [self registerFileURL:theMovieURL error:NULL];
	[encoder encodeObject:bookmarkToken forKey:@"bookmarkToken"];

### Handling File Access in RapidWeaver 6

#### Update file access to use identifiers.

Anywhere the code actually reads from disk we need to use the identifier to get a sandbox-safe NSURL object. We do this with the following code:

	NSError *error = nil;
	NSURL *resolvedFileURL = [self fileURLForToken:bookmarkToken error:error];

At this point we have a usable NSURL object as resolved by the system. The only thing left to do is inform the system when we begin and end our file access. We do this like so:

	if (![resolvedFileURL startAccessingSecurityScopedResource]) {
	  // File access here.
	  [resolvedFileURL stopAccessingSecurityScopedResource];
	}

#### Update capture code to register file URLs with the document.

If we get a file URL from the NSOpenPanel or via drag and drop we need to register it with the document at that time. We do this the same way we did when doing an "upgrade export". While it's no longer necessary to track files via path it can be useful to keep the path info around in case a file can't be resolved. This typically happens if the user has deleted a file or moved it to a different volume. In these cases, having the path info allows us to show the user which file we were expecting to find.
