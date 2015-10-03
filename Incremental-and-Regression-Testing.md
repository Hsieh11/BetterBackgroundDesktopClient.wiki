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
### Incremental Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | When downloading the image and naming it with ImageDownloader using the naming scheme "BetterBackground" + count caused the folder to be very confusing and cut off the .jpg, .png, etc file names | 1 | Parse the string of the url and just make the image name the string after the last "/" so users know what the name is
2 | When trying to download an image past the cache limit sometimes the wrong image would be removed | 2 | Use an arraylist to remove the oldest image
3 | Sometimes it would take a while for the ImageDownloader to download the intial cache amount of files so the wallpaper would not change for a while | 3 | Start the wallpaperChanger thread after the first wallpaper is downloaded

### Regression Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | When the ImageDownloader is passed a faulty URL, the Background manager would throw an error when trying to switch to that background that was supposedly downloaded | 1 | Use various try catches and return a string based on if the Image was successfully downloaded or not in the ImageDownloader. 
2 | When the WallpaperCycler grabs a image with an improper name or filepath it changes the background to black | 1 | Add a check to the filepath to make sure the file is valid 

***

## Module: DDP Client
### Incremental Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | When logging into an existing account using the UserHandler class there is a call being made through the ddp client to perform the 'login' operation and we don't know whether it succeeds or fails from the Desktop Client. | 2 | Have a callback listener to determine whether or not the operation was successful
2 | Client should not continue attempting to connect after a number of failed attempts | 3 | Implement a counter for connection attempts and provide feedback to user after a number of failed attempts
3 | If connection is lost during use, the client should attempt to reconnect | 2 | Add a check that ensures there is a connection otherwise attempt to reconnect

### Regression Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | Using an observer for the login callback causes the unit tests to pass before results are evaluated | 3 | Make sure that the observer contains a valid value before making any assertions on it during testing
2 | After reconnecting, a user that lost internet access should be automatically logged in | 3 | Add a check to UserHandler that can tell when attempting to reconnect so that the client knows to log in the user