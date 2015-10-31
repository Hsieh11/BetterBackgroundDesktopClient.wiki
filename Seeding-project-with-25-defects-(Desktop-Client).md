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
1 | Channel title field can be submitted while empty | Error message stating "The title field is required" after submitting | Redirect to the channel's page with an empty title field | Restore validation checks to the Channel's title field before saving | Black | 2
2 | Channel title field can be submitted while empty | Error message stating "The title field is required" after submitting | Redirect to the channel's page with an empty title field | Restore validation checks to the Channel's title field before saving | Black | 2
3 | Channel title field can be submitted while empty | Error message stating "The title field is required" after submitting | Redirect to the channel's page with an empty title field | Restore validation checks to the Channel's title field before saving | Black | 2
4 | Channel title field can be submitted while empty | Error message stating "The title field is required" after submitting | Redirect to the channel's page with an empty title field | Restore validation checks to the Channel's title field before saving | Black | 2
5 | Multiple identical urls can appear from sending the same channel over and over | There will not be any duplicates in the wallpaper changer and they will appear in the same order | There will be duplicates and it will be shown more than once in a series of wallpapers | Black | 3