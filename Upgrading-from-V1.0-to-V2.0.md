There are a significant number of changes to the Licensing App between versions 1 and 2.  This guide hopefully addresses most of these issues.

## Events - Moved

The Events previously raised through the application are now raised from a single Events codeunit.

## CheckActive

The beating heart of this application is the CheckActive functionality, which needed to be abstracted to support new methodologies.

As such, the old function "CheckActive" from the "Extension Registration" codeunit has been obsoleted and moved to the new CheckActive codeunit.

## Interface Changes

An additional interface now exists for additional functionality in communicating with Licensing platforms.  Platform extensions should implement both Interfaces at this time.

## New Events

During the CheckActive functionality, new events are thrown in case of diagnostic wants in regards to the Licensing reporting as "Inactive".

