# CW1 Assessment: Testing by Rayan Yousuf Syed.

## Introduction
The application will list the details for songs. Each song will contain the title, name of the artist, and play count.

##  Main Feature

The application has the following features:

Add a new song to the list of songs
Remove a new song from the list of songs
Print a list of all the songs stored
Print a list of songs over a given number of plays

## Testing

### Main Menu
![test1](https://github.com/rayansyed95/Rayan-CO452/blob/main/java/Rayan%20Syed-CO452/Friday10/images/Main%20menu.PNG)

### Main Menu Print All Songs
![test2](https://github.com/rayansyed95/Rayan-CO452/blob/main/java/Rayan%20Syed-CO452/Friday10/images/Print%20all%20songs.PNG)

### Add Song
![test3](https://github.com/rayansyed95/Rayan-CO452/blob/main/java/Rayan%20Syed-CO452/Friday10/images/Add%20songs.PNG)

### Delete Song
![test4](https://github.com/rayansyed95/Rayan-CO452/blob/main/java/Rayan%20Syed-CO452/Friday10/images/Delete%20Song.PNG)

### Print Top Songs
![test5](https://github.com/rayansyed95/Rayan-CO452/blob/main/java/Rayan%20Syed-CO452/Friday10/images/Print%20top%20songs.PNG)

## Black Box Tests on Menu Choice

Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Menu Choice | choice = 1 | Add Song Called | Add Song called | ok
Menu Choice | choice = 2 | Delete Song Called | Delete Song called | ok
Menu Choice | choice = 3 | Print All Song Called | Print All called | ok
Menu Choice | choice = 4 | Print Pops Called | Print Pops called | ok
Menu Choice | choice = 5 | Quit App | Quit App | ok
Menu Choice | choice = 0 | Goes back to the menu | and try again
Menu Choice | choice = 6 | Goes back to the menu | and try again
Menu Choice | choice = "one" | That is not a valid integer number! | Please enter your choice > 

## Black Box Tests on Add Song

Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Add Song | title="Starboy" artist="The Weeknd" play count "2100055576" | Add Song Called | Add Song called | ok
Add Song | title="Lemonade" artist="Internet Money" play count "183096867" | Add Song Called | Add Song called | ok
Add Song | title="Breathless" artist="Shayne Ward" play count "7809326" | Add Song Called | Add Song called | ok
Add Song | title="Ridin Solo" artist="Jason Derulo" play count "143098604" | Add Song Called | Add Song called | ok
Add Song | title="Save Your Tears" artist="The Weeknd" play count "908589432" | Add Song Called | Add Song called | ok
Add Song | title="Girls Like You" artist="Maroon 5" play count "60854387" | Add Song Called | Add Song called | ok
Add Song | title="Wake Me Up" artist="Avicii" play count "564980431" | Add Song Called | Add Song called | ok
Add Song | title="Laid" artist="Matt Nathanson" play count "4563876" | Add Song Called | Add Song called | ok
Add Song | title="Unholy" artist="Sam Amith" play count "21354675" | Add Song Called | Add Song called | ok
Add Song | title="Complicated" artist=Avril Lavigne"" play count "78654986" | Add Song Called | Add Song called | ok

## Black Box Tests on Remove Song
Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Remove Song | No. = 1 | Song 1 removed | Song 1 removed | ok
Remove Song | No. = 2 | Song 2 removed | Song 2 removed | ok
Remove Song | No. = 3 | Song 3 removed | Song 3 removed | ok
Remove Song | No. = 4 | Song 4 removed | Song 4 removed | ok
Remove Song | No. = 5 | Song 5 removed | Song 5 removed | ok
Remove Song | No. = 6 | Song 6 removed | Song 6 removed | ok
Remove Song | No. = 7 | Song 7 removed | Song 7 removed | ok
Remove Song | No. = 8 | Song 8 removed | Song 8 removed | ok
Remove Song | No. = 9 | Song 9 removed | Song 9 removed | ok
Remove Song | No. = 10 | Song 10 removed | Song 10 removed | ok

## Black Box Test on Print Songs
Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Print All | choice=3 | 10 Songs Printed | 10 Songs Printed | ok
Print Top Songs | plays = 0 | 10 Songs Printed | 10 Songs Printed | ok
Print Top Songs | plays = 1 | 10 Songs Printed | 10 Songs Printed | ok
Print Top Songs | plays = 10000000 | 10 Songs Printed | 10 Songs Printed | ok
Print Top Songs | plays = 100000000 | 5 Songs Printed | 5 Songs Printed | ok
Print Top Songs | plays = 1000000000 | 1 Songs Printed | 1 Songs Printed | ok

# Evaluation
These are the limitations or useful extensions that could be added to the application

1. It would be good if the user can print top songs multiple times.
2. Have an extension that can alphabetically sort the songs in alphabetical order when printing the song lists.
3. It would be improved by being able to print all the songs by play count, sorted in ascending or descending order.
4. Would be improved by having a GUI.