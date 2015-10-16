## Design Inspection Defects

ID | Modules Interacting | Defect | Solution | Severity
--- | --- | --- | --- | ---
1 | GUI - Background Manager | User selects/toggles channels to quickly stalling the background manager. | After a change in selected channels is done, we will wait set amount of time before registering newly selected channels | 3
2 | GUI - API (Auth. Listener) | Username and password is sent to server for validation, but a message is never received because of infinite loop or faulty connection.  | A timer is placed on a response. If it takes to long tell the user to send it again/double check input. | 2
3 | GUI - Background Manager | User selects new channel, but old channels that are still cached continue to display | The cached images will be removed immediately after the new channel is selected | 3
4 | Background Manager - API | API sends hyperlinks to images for the selected channel, but some images return 404 | Check to ensure that links passed in return 200 when retrieved by the desktop client | 2
5 | Background Manager - Meteor Web App | Background manager attempts to retrieve an image that returns a 404, the Web app continues to send the non-working link to the desktop client | Update Meteor links when bad URL is attempted on the Desktop side | 3
6 | GUI - Background Manager | The desktop client should handle when no channels are currently selected | Set a default background or use one of the original ones when the app was first started | 2

## Code Inspection Defects
ID | Inefficient/Bad code | Solution | Severity
--- | --- | --- | ---
1 | Username and passwords cannot have spaces in them. In order to check this a regex expression was used (string.replaceAll("\\s+", "")) to remove all of the spaces. The size before and after was then checked. Before this process was done we did not check the length of the strings, so they could be 0 initially. The Application would occasionally CRASH if we attempted to parse an empty string.  | The solution to this defect was to add an if statement checking the length of password and username before doing any other validation. | 1
2 | When creating an account using the UserHandler class there is a call made through the ddp client to perform the 'userCreate' operation and we don't know whether it succeeds or fails from the Desktop Client. | The solution is to have a callback, of which, allows us to determine whether the operation was successful. | 2
3 | When logging into an existing account using the UserHandler class there is a call being made through the ddp client to perform the 'login' operation and we don't know whether it succeeds or fails from the Desktop Client. | The solution is to have a callback to determine whether or not the operation was successful on the meteor side. | 2
4 | When checking for unsupported chars a separate line of code was used to check each unsupported char. This made it difficult to add new unsupported chars to our list and clutter in reading the code, it was also inefficient. | A char[] array was added that holds all unsupported chars. A loop was added to check the username/password for all of these chars. | 3
5 | When using a URL to download an image, an array of bytes is created to help read in the data from the URL through an input stream. The array size was set at too small of a size which in effect caused some images that were later set as the wallpaper to not be displayed properly | The byte [] array was changed to have a size of 900,000 bytes which allows for higher resolution wallpapers to be downloaded and properly displayed. | 1
6 | When using the Background Manager for the first time, the code to make a directory checks only to see if the directory exists and if it does not it creates the directory. Should the Background Manager be run again with a different set of URLs then the existing code would add the images to a folder with images already in it. | The code was replaced by checking to see if a folder was made or not, and if the folder was not made it would make a call to destroy that folder. This makes it so that images are not added on to existing images when being cycled through | 2

## Unit Testing

ID | Module - Test| Input | Output | Severity
--- | --- | --- | --- | ---
1 | DDP Client - Ping | Perform ping with ddp client using "ping1" as the id | Expect the returned ping id to be "ping1" | 1
2 | DDP Client - Close Connection Callback Handler | Close connection with ddp client using reason "test" | Expect the callback handler to return reason "test" and closed from remote to be true | 1
3 | DDP Client - Close Connection | Connect with meteor using the ddp client and check state to ensure connected then perform a disconnect | Ensure that the state of the ddp client is closed | 1
4 | DDP Client - Open Connection | Connect with meteor using the ddp client | Ensure that the state of the ddp client is connected | 1
5 | Desktop Client - Window Creation | Application is run. Test is run just after the initial startup. | Ensure that the window was actually created with its components. Ensure it can dispose properly - it should not be able to be displayable after. | 1
6 | Desktop Client - Username/Password Validation | Username/Password fields of the user. No spaces, special characters...etc. are allowed. | Validation (true/false) of username/password. | 2
7 | Background Manager - Invalid URL to Image Downloader | An invalid URL is passed to the image downloader | Ensure that the Image Downloader returns a proper response to tell the Background Manager it was an invalid URL | 1
8 | Background Manager - Change Wallpaper | A valid path is given to the changeWallpaper method | The wallpaper on the desktop is changed | 1