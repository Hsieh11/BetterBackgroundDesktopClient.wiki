## Design Inspection Defects

ID | Modules Interacting | Defect | Solution | Severity
--- | --- | --- | --- | ---
1 | GUI - UserHandler | Server responses for login & channel information was shared in an observer. Observer would trigger if response was received for either. | Individual listeners were added for each type of response we would receive from the server. | 2

## Code Inspection Defects
ID | Inefficient/Bad code | Solution | Severity
--- | --- | --- | ---
1 | Server responses for login & channel information was shared in an observer. Observer would trigger if response was received for either.  | Individual listeners were added for each type of response we would receive from the server. | 2
2 | The LoginUI & listeners were stored in the same function. In turn they would both be created in the same call. | Separated the code to create the UI so individual properties could be read more easily/testing was simplified for each piece. | 3

## Unit Testing

ID | Module - Test| Input | Output | Severity
--- | --- | --- | --- | ---
1 | GUI - Close application to System Tray | User pressing the ‘x’ on the top left of the window. | Expect application to close. An icon appears in the System Tray to represent it. | 2
2 | GUI - Close application from System Tray | User right clicks the icon in the System Tray. Menu appears. User selects ‘close app’. | The application will shut down. | 3
3 | GUI - Open application from System Tray | User right clicks the icon in the System Tray. Menu Appears. User selects ‘close app’. | The application will appear, and resume interactions as normal. | 1
4 | GUI - UserHandler | User clicks login. Strings are check against server. | If the username/password are incorrect the user must try again. If the username/password are correct, we open the MainUI. | 1