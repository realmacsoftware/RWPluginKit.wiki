## The RapidWeaver 5 to 6 User Flow

As a result of how the sandbox is enforced, RapidWeaver 6 will not be able to open RapidWeaver 5 documents. RapidWeaver 5.4 will be the final RapidWeaver 5 release (launched close to, or with, RapidWeaver 6) and will have 2 important characteristics:

1. RapidWeaver 5.4 will NOT be sandboxed.
2. RapidWeaver 5.4 will generate RapidWeaver 6 documents.

To test this out, create a new document in RapidWeaver 5.4 with a Styled Text page, and a third-party plugin [which you will need to install into RapidWeaver 6]. Save the document in 5.4, and export to RW6. Because the third-party plugin is not sandbox ready, you will be unable to export.

When a user goes to export their project to RapidWeaver 6 format, RapidWeaver 5.4 will preflight all the plugins used in the document to ensure they have been marked as sandbox-ready. This is not a check you will be able to work around: plugins MUST be marked as sandbox safe in order to export to the RapidWeaver 6.0.

So, what changes do you need to make to pass this preflight check?

[[Sandbox Your Plugin]]