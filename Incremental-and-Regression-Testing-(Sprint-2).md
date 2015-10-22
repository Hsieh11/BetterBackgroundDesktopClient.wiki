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