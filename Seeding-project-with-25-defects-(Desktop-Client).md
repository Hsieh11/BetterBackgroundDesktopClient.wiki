# Build instructions. How to run the project.

Install Meteor, and then:

git clone git@github.com:elGatoMantocko/BetterBackground.git
cd BetterBackground
meteor
The app is now serving at localhost:3000.

Windows workaround

xolvio:cucumber currently does not run on Windows, so you will need to disable the test suite:

meteor remove xolvio:cucumber
Now you should be able to run the server correctly with meteor, but without the cucumber acceptance tests :(

Run tests

The test suite uses both xolvio:cucumber and sanjo:jasmine packages. They can be run in CI mode by running ./run_tests.sh.

To run the desktop portion of the application navigate to src/com/BetterBackground/gui/Initialize.java and run the file as a Java Application.

# Defect Log

Defect # | Defect | Output before seeding | Output after seeding | Suggested correction | Black / White box testing | Severity
--- | ------- | ---------- | ---------- | ---------- | ---- | ---
1 | Pressing 'Login' results in no changes to the GUI | Login updates text with messages every time it is pressed | Text only sometimes updates | Ensure you re-validate/repaint the GUI each time any text changes | White | 3
2 | Empty fields for username and password results in null-pointer exceptions | Error saying you cannot input blank fields | The application crashes/there is no message sent to the user | Check the length of the strings for username and password before parsing | Black | 2
3 | Login panel is never disposed until the MainUI is closed, or the user closes it themselves | After you login successfully the login window disappears | Login window remains even after creating the MainUI | Dispose of the login window immediately after a successful login | Black | 2
4 | Once you minimize the application in the system tray, you can not reopen it. | In the system tray you can open the application from the system tray with a drop down menu | No options are available to reopen the application | Add an option for a drop down menu in the system tray that will make the application visible again. | Black | 2
5 | Multiple identical urls can appear from sending the same channel over and over | There will not be any duplicates in the wallpaper changer and they will appear in the same order | There will be duplicates and it will be shown more than once in a series of wallpapers | Check to see if a channel name has seen before and if it has ignore | Black | 3
6 | The ImageDownloader incorrectly downloads a series of images | The program will skip them and move on to download more images | The program will try to switch to them causing it to make a black screen | Add in try catches to make sure they are not getting switched to |White | 1
7 | The Wallpapercycler cycles only once | The program cycles through multiple times all of the pictures in the images array | The program will only run through once | Make sure that there is a while loop inside the thread so it continues to execute | White | 1
8 | The array to append onto the end of the existing array does not append properly | The program shows all pictures downloaded through the various additions | The program does not show every set of images | Check to see if the strings are getting properly appended | White | 1
9 | Some channels are not causing wallpaper cycling after being toggled | GetChannelUrl is triggered for all togglable buttons | Assign the proper channel id to each tab in the GUI | GetChannelUrl is not triggered for anything other than the first channel tab | Black box | 2
10 | User shown incorrect password error when not connected to the internet while attempting to log in | User displayed not connected to internet error when attempt to connect to ddpclient fails | No update occurs when failed connect attempt to ddpclient | Update the connection status when it changes in the ddpclient | Black box | 2
11 | Channel updates stop occuring after the first subscription comes in from the ddpclient | Updates continue to occur after the initial channel subscription is made through the ddpclient | After one update occurs no longer checks for subscription updates and stops adding new subscribed channels to the gui | Continuously check the collection to see if updates have occurred | White box | 2
12 | getChannelUrls call doesn't use a listener so it sometimes returns null | Uses a ddpclient listener to check when results have returned and sends out the proper returned urls afterwards | Uses thread.sleep() for a short period to simulate network access | Switch from thread.sleep() to a listener in order to ensure that the results have returned | White box | 3
13 | The application continues to run after closing it, it is simply set to invisible, but it does not quit. | The application would close. | The application would continue to run in the background. | Ensure the buttons to close the application exit all windows, and cease all operations. | White | 2 