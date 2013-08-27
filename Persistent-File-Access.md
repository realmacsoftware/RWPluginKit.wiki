## Persistent File Access

If your plugin references files outside the RapidWeaver sandbox, you’ll need to make sure you support sandbox-safe file access - Security Scoped Bookmarks.

It is important that plugin developers only use the methods provided by RapidWeaver to export security-scoped bookmark data. **Do not** attempt to access the RapidWeaver document object directly to create security scoped bookmarks using Apple’s own sample code.

### Preparing Your Data in RapidWeaver 5.4

The first thing to do when opening a document in 5.4 is to make sure you have NSURL bookmark data for any files you reference. As an example, in the QuickTime plugin we store the user specified movie file as an NSURL. Once the document has loaded, we add an NSData blob alongside it as needed. You can see the code that does this here:

	- (void)documentWasLoaded 
	{ 
		// Add NSURL bookmark data for pre-existing documents. 
		if ((self.bookmarkData == nil) && (theMovieURL != nil)) 
		{ 
			NSError *bookmarkCreationError = nil; 
			NSURL *documentURL = [[self document] fileURL]; 
			self.bookmarkData = [self bookmarkDataForURL:theMovieURL relativeToDocumentURL:documentURL error:&bookmarkCreationError]; 

			// Do not include logging statements in shipping plugins
			if (self.bookmarkData == nil) NSLog(@"%s - error: %@", SELNAME(_cmd), bookmarkCreationError); 
		} 
	}

Note that RWAbstractPlugin now contains a convenience method to create the actual bookmark data for you. The method signature is:

`- (NSData *)bookmarkDataForURL:(NSURL *)fileURL relativeToDocumentURL:(NSURL *)documentURL error:(NSError **)error;`

You should use this method anytime you need bookmark data in your plugin.

### Exporting to RapidWeaver 6 in RapidWeaver 5.4

Simply use the File menu -> Export to RapidWeaver 6 option to kick this off.

All that happens during an “upgrade export” (that is, saving to RW6, sandbox-safe, format) is that we create a new RW6 document bundle and save the sandwich inside that. Otherwise, the call to save the document data is exactly the same as it would be during a normal save. What we need to do is make sure any bookmark data we've created is properly scoped. We do that by calling this method to up-convert any bookmark data during save.

`- (NSData *)archiveReadyBookmarkDataWithData:(NSData *)bookmarkData error:(NSError **)error;`

For example, from the RapidWeaver QuickTime plugin:

	NSData *archiveReadyBookmarkData = [self archiveReadyBookmarkDataWithData:self.bookmarkData error:&bookmarkConversionError];
	[dictionary setValue:archiveReadyBookmarkData forKey:@"bookmarkData"]; 
	[dictionary setValue:[theMovieURL path] forKey:@"lastKnownPath”];

### Handling File Access in RapidWeaver 6

#### Update any access to resolve bookmark data first.

Anywhere the code actually reads from disk we need to use the bookmark data. An example of this from the QuickTime plug-in can be seen in the -loadMovie method. First we resolve the bookmark data to get the current file URL. Then we bracket access to the file with calls to -start/stopAccessingSecurityScopedResource.
Use the following API to resolve bookmark data:

`-[RWAbstractPlugin resolvedURLForBookmarkData:relativeToDocumentURL:error:];`

#### Update capture code to generate bookmark data.

If we get a file URL from the NSOpenPanel or via drag and drop we need to generate new bookmark data from it at that time. Storing the URL or path is no longer necessary as we'll be referencing the data. I do find that it's useful to store the path regardless as it's not easy to pull the path info out of the bookmark data if the referenced file goes missing.

#### Up-convert data on first save.

There's an issue with document-scope bookmarks in that they can only be created if the document already exists on disk. This is an issue with newly created documents as we don't support autosave (yet) so there's no file to reference until the user manually saves. We work around this in the API by creating app-scope bookmarks and allowing the plug-ins to up-convert on first save. To do this, plug-ins must implement the following API:

`-[RWAbstractPlugin updateBookmarkDataWithDocumentURL:];`

This will only ever be called once. The plug-ins job is to take all it's stored bookmark data blobs and up-convert them to doc-scoped. The up-conversion is done by calling the following API:

`-[RWAbstractPlugin documentScopeBookmarkDataFromAppScopeBookmarkData:relativeToDocumentURL:error:];`

Basically, the API does the work for the plug-in but it’s the plug-ins job to keep track of it's own data blobs and let us know about them when we ask.