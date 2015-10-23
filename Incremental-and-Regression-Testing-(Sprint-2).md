# Desktop Client Modules and Tests

## Module: DesktopGUI Component: Login
### Incremental Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | Username and password entered by user should receive an authentication by server. If exception is thrown due to inability to connect user, there is no output. | 2 | Place update of connection status in GUI regardless of connected or not. The more important update is if connection is thrown, so user can try again.
2 | Server is successfully connected to, but a response is never heard. (I.E. network connection timeout after sending request, so response is never heard). | 1 | Set timer for response. If it expires inform the user.
3 | UserHandler is created but response is never heard. User is informed. In this scenario GUI is updated, but the listener is still active. If a late response is heard the listener will trigger leading to the possibility of the listener being called multiple times.| 2 | Track which request was sent. If it is heard after timer expires, ignore it.

### Regression Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | No updates to GUI if connection failed. This is because the server activates the listener. The listener makes an update to the label on the GUI. | 3 | Add function to update GUI if an exception is thrown. Listener never needs to be triggered. Check if update was actually made.
1 | UserHandler is never created and instead throws exception it cannot connect. User has no way to recreate the object that connects to server. | 1 | When the user presses “Login” we always check if the UserHandler is created, if not try to recreate it.
2-3 |Response is never heard. GUI must update and listener must be disabled for that request. If listener is heard before GUI updates, GUI will still attempt to update. This will create an error since the Login window no longer exist. | 3 | Disable listener before updating GUI. Check if Login window exist before update. We must ensure the order of disabling/updating is robust.

***

## Module: BackgroundManager

## Module: DDP Client/UserHandler
### Incremental Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | Checks were being done on the channels collection to see if the size of the collection changed. If there was a change then it updated the background manager. However, if there was a change and the size didn't change, then no update would occur (add one channel and remove another) | 2 | Store a copy of the collection in the UserHandler and check equality against the channels collection in the observer to see if any changes were made.
2 | Periodic checks were done to see if the state of the observer was connected. If a disconnect occurred between checks then it wasn't made known until the next check was performed. | 3 | Add a listener that triggers on state change of the observer. Following, add methods to check if the state change was caused by a disconnect.
3 | After subscribing to Meteor channels, the client retrieved the channel collection from the observer. However, if the user was not subscribed to any channels then it caused the code to stop execution. | 1 | Add a check to ensure that the "channels" key exists in the observer collection before trying to retrieve the contents.

### Regression Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | Using an observer and listener on the observer for state changes causes unit tests to pass without checking asserts | 3 | Mock ddp client state changes so that there are no async calls.
2 | After adding a listener to the observer for state changes, the methods called by the state change listener were sometimes incorrect because of improper classification of the event that occurred. | 1 | Add more strict criteria so that the proper methods are called when the state change listener is triggered.