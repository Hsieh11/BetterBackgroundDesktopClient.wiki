## Design Inspection Defects

ID | Modules Interacting | Defect | Solution | Severity
--- | --- | --- | --- | ---
1 | GUI - UserHandler | Server responses for log in and channel information was shared in an observer. Observer would trigger if response was received for either. | Individual listeners were added for each type of response we would receive from the server. | 2
2 | GUI - UserHandler | The state of the observer being used for the login call to meteor would not reflect a failed log in. Only a successful call triggers a state change. This means that the GUI would hang when the call to log in failed. | Overriding the onResult method for the ddp client listener allows the UserHandler to notify the GUI if the log in succeeded or failed. | 1
3 | GUI - UserHandler | Standard non-toggle-able buttons were used for the GUI. Each time a channel button was pressed it would subscribe to the channel instead of subscribe and unsubscribe. This means that the channels were unable to be turned off | Changing to toggle-able buttons results in subscribe and unsubscribe from the selected channels | 3
4 | GUI - UserHandler | Subscribing to "myChannels" from Meteor was being called by the GUI when it needed the information. This meant that it had to wait for the call to be made and the result to be returned. | Instead of being called by GUI, the UserHandler makes the call immediately after logging in successfully. This allows for the "myChannel" information to be readily available. | 3
5 | BackGroundManager-ImageDownloader | If the ImageDownloader is passed a URL which results in a 403 error it hangs and changes the background to black | Use a try catch block to catch the 403 error and make the image downloader download the next image instead of this one | 2
6 | BackGroundManager-ImageDownloader | If the ImageDownloader is passed a URL yet the internet connection falters the BackGroundManager will hang and sometimes crash | Add a catch exception and try the image twice more before trying to move and download the next one. Should the internet connection remain down the Background Manager will reach the end of the available pictures and wait. | 1

## Code Inspection Defects
ID | Inefficient/Bad code | Solution | Severity
--- | --- | --- | ---
1 | Server responses for log in & channel information was shared in an observer. Observer would trigger if response was received for either.  | Individual listeners were added for each type of response we would receive from the server. | 2
2 | The LoginUI & listeners were stored in the same function. In turn they would both be created in the same call. | Separated the code to create the UI so individual properties could be read more easily/testing was simplified for each piece. | 3
3 | A ddp client observer is being used to subscribe and call methods from the meteor server. After making a call or subscribe Thread.sleep was being used. If the call took longer than expected then the results wouldn't be returned yet. | Added a listener to the update method of the Observer so that we are notified when the state of the observer has changed. | 2
4 | onResult with the ddp client listener was being used for the subscribe to "myChannels" instead of using an observer. After results were retrieved from Meteor, if the user subscribed to new channels the UserHandler would not be notified of the changes. | Using an observer in combination with a listener allows the UserHandler to be notified with the state of the observer has changed. Specifically the "myChannels" collection update for this code. | 2
5 | The code to change the wallpaper and the code to download an image had the same variable count which was passed between them. When using the initial for loop to download the initial images the count variable would be incremented differently and some wallpapers would appear longer than others | Make it so that the code to download the initial wallpapers used the same method calls as to normally download wallpapers later in the code. Also change how the count variable was modified | 3
6 |  The code to pass new URLs caused some confusion because it would reset the count variable and the list of URLs. The count variable used in other programs would sometimes increment and reset at different times so it would give an ArrayIndexOutOfBoundsError | Change it so that when passing more URLS of the same channel it appends to the existing URL leaving no chance for bad variables | 2
7 | When using HttpURLConnection images would not download because of the request not looking like a proper web browser | Add to the connection object using .setRequestProperty code to make the request look like it came from a web browser and download successfully | 1
## Unit Testing

ID | Module - Test| Input | Output | Severity
--- | --- | --- | --- | ---
1 | GUI - Close application to System Tray | User pressing the ‘x’ on the top left of the window. | Expect application to close. An icon appears in the System Tray to represent it. | 2
2 | GUI - Close application from System Tray | User right clicks the icon in the System Tray. Menu appears. User selects ‘close app’. | The application will shut down. | 3
3 | GUI - Open application from System Tray | User right clicks the icon in the System Tray. Menu Appears. User selects ‘close app’. | The application will appear, and resume interactions as normal. | 1
4 | GUI - UserHandler | User clicks login. Strings are checked against the server. | If the username/password are incorrect the user must try again. If the username/password are correct, we open the MainUI. | 1
5 | GUI - UserHandler | User opens GUI with no internet connection. | 20 attempts to connect are made before returning an error. | 2
6 | BackgroundManager - newChannel | DDP creates a new channel and passes a new array of 64 urls | The app successfully gets the urls and the name of the channel and starts to change the wallpapers| 1
7 | BackgroundManager - passURLS | A method calls passURLs to the BackgroundManager | The BackgroundManager adds the 64 new URLS to the existing URLs and downloads them succesfully | 1
8 | BackgroundManager - wallpaperCycler | The wallpapercycler is given 5 URLs with different types of addresses | The wallpaper cycler downloads and cycles through them.
9 | BackgroundManager -BackgroundManagerTest | A BackgroundManager object is created and the methods newChannel, startWallpaperCycler(), and passURLs() are called | A new channel with images is created and the program is started. The wallpapers later passed are also successfully shown | 1