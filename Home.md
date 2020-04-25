# How to Use the AddZoomMetadata Utility

With the software compiled type the following command:

    `AddZoomMetadata.exe --help`

You will get a list of command line options and some examples for usage.

## Initialization

Access to your *Kaltura* data is accomplished via the *Kaltura API Client*.  The client requires your Kaltura Partner ID and Admin Secret. To avoid requiring you to enter them each time you run the code, *AddZoomMetadata* stores that information in a standard .Net application config file in your user profile (see %HOMEDIR%\AppData\Local\AddZoomMetadata\).

To initialize your config file, use the following command:

    `AddZoomMetadata.exe --generate-xml false --partner-id {your pid} --api-secret {admin secret} --entry-id abc`

Verify your config file was created and the proper data was saved.  Execute this command:

    `AddZoomMetadata.exe --generate-xml false --entry-id abc`

The code should run to completion without an API exception.

### Adding Metadata

If you choose to add a metadata field to your media entries, you will have to determine the Metadata ID of the object you want to change or add.  Your custom metadata schemas are listed in the KMC under Settings -> Custom Data.  Use the **--metadata-profile-id {id}** option to set the target ID in your config file.

NOTE:  Since your custom metadata schema is not likely to be exactly like ours, you will need to modify the *KalturaUtilities -> addCustomMetadata()* method.  Keep in mind that the XML entries are order-dependent.  You will have to insert the target field in the proper order.

## Generate XML Mode

If you decide to add metadata to all *Zoom* recordings in your instance, you will probably want to do it via the Bulk Upload method.  Bulk Upload runs many times faster.  Our instance had 200k *Zoom* recordings.  It took almost a week to add a "zoom" tags (no custom metadata).  When we implemented the metadata handling, we processed all entries in about 12 hours.

The **--generate-xml** option is required. It requires a value:  *true* or *false*.  Examples are *--generate-xml=true* or *--generate-xml true*.  When in "generate XML" mode, the output is one or more XML files suitable for bulk upload processing.  The number of files generated depends upon the number of media entries to be processed.  The default page size returned by each API query is 500 items.

When processing is complete, simply submit the XML files via the Bulk Upload interface in the KMC.

## API Mode

After initially processing your media catalog, you will probably want to set up a scheduled task to add the tag and metadata to new entries each day.  To do that, use *--generate-xml false*.  The proper API calls will be made to add the information "on the fly".

## Single Entry Mode

To process a single media entry use the **--entry-id {id}** option.  The program will add a tag and a custom metadata field to the given Entry ID.

## Multiple Entries Mode

The normal mode of operation is to process all media entries since the last time the program was run.  Each time it is run the program stores the timestamp of the last Entry ID.  See the *startTimestamp* field in your user config file.  Single Entry Mode and Multiple Entries Mode are mutually exclusive.

In Multiple Entries Mode the program processes all *Zoom* recordings created after the last entry was processed.  It is possible to start processing at an arbitrary date using the *--start-date* option like this:  `Add ZoomMetadata --generate-xml false --start-date 2020-01-01`.  Any valid date format should be parsed properly.


## Logging