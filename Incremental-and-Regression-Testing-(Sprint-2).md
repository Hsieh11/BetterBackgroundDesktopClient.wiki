# Desktop Client Modules and Tests

## Module: DesktopGUI
### Incremental Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | Application should not crash if empty string is parsed. | 1 | Create a check to see if string is empty before parsing it.
2 | When dynamically creating buttons on the MainUI. Too many buttons would make it so the buttons would appear off the visible part of the UI. | 2 | Created scroll bar to view more channels.
3 | Current channels selected toggled quickly will send too many request for the User Handler in a timely fashion. | 3 | Wait a few seconds before sending our changes to the User Handler.

### Regression Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | User inputs correct username and password, clicking (login) quickly could generate two windows of the Main UI. Found by checking if new window existed. | 2 | Made the Main UI class static so only one will exist.

***

## Module: BackgroundManager

## Module: DDP Client/UserHandler
### Incremental Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | Checks were being done on the channels collection to see if the size of the collection changed. If there was a change then it updated the background manager. However, if there was a change and the size didn't change, then no update would occur (add one channel and remove another) | 2 | Store a copy of the collection in the UserHandler and check equality against the channels collection in the observer to see if any changes were made.
2 | Periodic checks were done to see if the state of the observer was still connected. If a change occurred between checks then it wasn't made known until the next check was performed. | 3 | Add a listener that triggers on state change of the object. Following, added methods to check if the state change was caused by a disconnect.
3 | After subscribing to Meteor channels, the client retrieved the channel collection from the observer. However, if the user was not subscribed to any channels then it caused the code to stop execution. | 1 | Add a check to ensure that the "channels" key exists in the observer collection before trying to retrieve the contents.

### Regression Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | Using an observer and listener on the observer for state changes causes unit tests to pass without checking asserts | 3 | Mock ddp client state changes so that there are no async calls.
2 | After adding a listener to the observer for state changes, the methods called by the state change listener were sometimes incorrect because of improper classification of the event that occurred. | 2 | Add more strict criteria so that the proper methods are called when the state change listener is triggered.