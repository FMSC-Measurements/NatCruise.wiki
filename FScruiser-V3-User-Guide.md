<!-- # FScruiser V3 User Guide -->

U.S. Forest Service<br />Washington Office, Forest Management Service Center | <img src="https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/NatCruiseUserGuide/media/FMSC_Round_Logo2.gif" width=60%>
--: | :--

> Updated October 2021

> _This document is currently a work in progress and may be changed frequently._

<details>
    <summary>Non-Discrimination Disclosure</summary>

_The U.S. Department of Agriculture (USDA) prohibits discrimination in all its programs and activities on the basis of race, color, national origin, sex, religion, age, disability, political beliefs, sexual orientation, or marital or family status. (Not all prohibited bases apply to all programs.) Persons with disabilities who require alternative means for communication of program information (Braille, large print, audiotape, etc.) should contact USDA’s TARGET Center at (202) 720-2600 (voice and TDD). To file a complaint of discrimination, write USDA, Director, Office of Civil Rights, Room 326- W, Whitten Building, 1400 Independence Avenue, SW, Washington, DC 20250-9410 or call (202) 720-5964 (voice or TDD). USDA is an equal opportunity provider and employer._
</details>

***

## Table of Contents
[About FScruiser V3](https://github.com/FMSC-Measurements/NatCruise/wiki/FScruiser-V3-User-Guide#table-of-contents)

[Installation](https://github.com/FMSC-Measurements/NatCruise/wiki/FScruiser-V3-User-Guide#installation)

[- Locating Files on Android Device](https://github.com/FMSC-Measurements/NatCruise/wiki/FScruiser-V3-User-Guide#locating-files-on-android)

[Using FScruiser V3](https://github.com/FMSC-Measurements/NatCruise/wiki/FScruiser-V3-User-Guide#using-fscruiser-v3)

[- Main Screen](https://github.com/FMSC-Measurements/NatCruise/wiki/FScruiser-V3-User-Guide/_edit#main-screen)

[- Importing Cruise Files](https://github.com/FMSC-Measurements/NatCruise/wiki/FScruiser-V3-User-Guide#basic-navigation)

[- Cutting Unit Info](https://github.com/FMSC-Measurements/NatCruise/wiki/FScruiser-V3-User-Guide/_edit#cutting-unit-info)

[Plot Based Cruise Methods](https://github.com/FMSC-Measurements/NatCruise/wiki/FScruiser-V3-User-Guide#plot-based-cruise-methods)

[Tree Based Cruise Methods](https://github.com/FMSC-Measurements/NatCruise/wiki/FScruiser-V3-User-Guide/_edit#tree-based-cruise-methods)

[Log Data](https://github.com/FMSC-Measurements/NatCruise/wiki/FScruiser-V3-User-Guide/_edit#log-data)

[Data Entry](https://github.com/FMSC-Measurements/NatCruise/wiki/FScruiser-V3-User-Guide#data-entry)

[Navigating Cruise File](https://github.com/FMSC-Measurements/NatCruise/wiki/FScruiser-V3-User-Guide#navigation-with-cruise-file)

***

## About FSCruiser V3

FSCruiser V3 is the latest generation of timber cruising field data collection software for the U.S. Forest Service’s National Cruise System. The mobile version of FSCruiser V3 is designed to operate on the Android operating systems.

FSCruiser V3 currently supports the cruise methods outlined in the Timber Cruising Handbook (FSH 2409.12), including 100 percent cruise, fixed plot, fixed count-measure, point sampling, point count-measure, sample tree, classical 3P, fixed plot-3P, point-3P, 3P-point, sample tree-3P, and fix-count.


Notes/reminders for writer:

Relationship with National Cruise

History / periodic modernization (as appendix?)

Perspective, scope and marketing - who uses - #crews, other agencies

etc.

## Installation

FSCruiser V3 is designed to be compatible with Android Operating systems, and currently works on Android 5.0 and higher, although some exceptions may exist when Operating Systems are modified by hardware manufacturers (including Trimble and Juniper Systems). While the software is in beta testing it is available from the Google Play Store only with permission granted to the user’s Google account.

To install FScruiser V3 open the Google Play store on Android tablet/device. Type `fscruiser` into the search bar at the top of the page.  Once navigated to the applications page select `install` to download app. Once downloaded select `Open` to run the application. 

<p align="center"><img width="50%" height="50%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/PlayStoreInstall%20(2).jpg></p>

<p align = "center">Figure 1 - <i>Google Play Store</i></p>

The application can be found in the Google Play Store by searching for FSCruiser or USDA Forest Service. By default any software updates will be automatically installed.

### Locating files on Android

Before using FSCruiser V3 in the field the user must ensure there is a folder on the Android Operating device that can store the cruise file created in National Cruise System. This can be done with the tablet attached to a computer or laptop with a USB connection in `File Explorer`. A folder can also be created on the Android device by using the following steps:

1. Select `Samsung` box from apps page (top left corner).
<p align="left"><img width="30%" height="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/AppsPage.PNG></p>

2. Select `My Files` to open storage.
<p align="left"><img width="30%" height="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/FilesPage.PNG></p>

3. Select `Internal Storage` to access files. 
<p align="left"><img width="30%" height="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/InternalStorage%20(2).PNG></p>

To create a folder for cruise files select the settings symbol (three vertical dots) in the top right corner. Then select `Create folder`. This folder is where the user can put cruise files. This folder can be accessed by FSCruiser when importing the cruise file.

## Using FSCruiser V3

### Main Screen

The Main Screen has three options: Select Cruise, Cruisers, and Utilities. Click `Select Cruise` to import a cruise file from National Cruise System.

<img width="50%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/HomeScreen.png></p>

Figure 2 - <i>FSCruiser Main Screen</i></p>

The `Utilities` option has the Limiting Distance Calculator tool allows the user to calculate limiting distance. Select `Variable Radius` and enter BAF/FPS. Then enter DBH, Slope, Slope Distance, Measuring To, and Azimuth. The `Limiting Distance` will appear at the top of the Orange Box and tell the user whether it `Tree is IN` or the `Tree is OUT` (Figure).

<img width="40%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/LimitDistance.PNG></p>

Figure - <i>Limiting Distance</i>

### Importing Cruise Files

FSCruiser V3 has access to the cruise file folder on the Android Operating systems internal storage. Select `Select Cruise` on the Main Screen to access the storage.
1. First Select `Import`
2. Then Select `Browse`
3. Choose desired cruise file
4. Select cruise file and hit `Import`
5. Select the cruise file a final time
6. Finally select `Open`

|Initial Import|Browse Selection|Select Cruise|
|:-:|:-:|:-:|
![initial Import Screen](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/Import.PNG)|![Browse Screen](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/BrowseFull.PNG)|![Select Cruise](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/CruiseBrowse.PNG)|

|Return Screen|Select Sale|Select Cruise|
|:-:|:-:|:-:|
![Final Import](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/BrowseOrange.PNG)|![Final Import](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/Finalimport.PNG)|![Cruise Options](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/OrangeCrzOptions.PNG)|

Once at the Return Screen select the cruise file and clock `Import`. On the `Select Sale` page select the cruise file a final time and FSCruiser will take the user to the `Select Cruise` page. The `Select Cruise` page has four options: Open, Export, Share, and Delete. The `OPEN` option will bring the user back to the main screen with the selected cruise file loaded. The `EXPORT` option allows the user to save the updated cruise file back to the device's internal storage. FSCruiser V3 will put a date and time stamp on the file that is exported. The `SHARE` option gives the user the ability to distribute the cruise file through Email, Wi-Fi direct, Nearby Share, etc.


### Navigation with Cruise File

The home screen has four options: Select Cutting Units, Sale, Cruisers, and Utilities. `Select Cutting Units` allows the user to select each unit. The `SALE` option displays the Sale Name, Sale Number, Region, Forest, and District. The `CRUISERS` option allows the user to input their initials for the cruise. The page has the option to ask cruisers initials when tree created. `Utilities` has the Limiting Distance Calculator tool.

<img width="50%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/SelectCuttingUnit.PNG></p>

Figure - <i>Select Cutting Units</i>

To pull up the `Cuttings Unit` page select the `Select Cutting Units`

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/UnitsTab.PNG></p>

Figure - <i>Cutting Units</i>

### Cutting Unit Info

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/CuttingUnitInfo.PNG></p>

Figure - <i>Cutting Unit Info</i>

This page displays the Cutting Unit Code, Description, and any Remarks for the user.

### Plot Based Cruise Methods

FScruiser V3's home page will appear different depending on the cutting units cruise method. For plot based cruise methods such as Fixed Plot and Point Sampling the home page will appear as such (Figure ).

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/CruiseMethodPlots.PNG></p>

Figure - <i>Plots Home Screen</p>

The `Plots` page displays the plots for the selected cutting unit <i>Figure</i>. To create a new plot select the orange `+` symbol at the bottom of the page. To edit a plot select the `pencil` symbol on the right side of the plot row. The edit button will bring the user to the `Edit Plot` page <i>Figure</i>. By selecting the three vertical dots on the far right side it will give the user the option to delete the plot. 

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/Plots.PNG></p>

Figure - <i>Plots</i>

The `Edit plot` page allows the user to create a new plot by inputting the Plot Number, Slope, and Aspect. On the right side of the page it displays the stratum that is associated with the cutting unit. The user has the ability to `ADD/REMOVE` the stratum from the plot as well as mark it as a `Null plot`. The Stratum details section also displays the BAF or FPS. This section will also show the Big BAF if one is entered in National Cruise System. From this page the user has access to the Limiting Distance Tool that will automatically input the BAF or FPS for that Stratum.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/EditPlot2Stratum.PNG></p>

Figure - <i>Edit Plot</i>

The individual plot page gives the user full access to data entry. Initially the drop down box at the top of screen will not appear. To engage this feature select one of the trees. This box gives the user the ability to enter the measurements for this specific tree. For more detailed data entry select the `EDIT` button. For cruises with logs select the `LOGS` button to open the logs entry page. To close the drop down page select the `HIDE` option. The `PREV` and `NEXT` buttons at the top of the box will the previous or next tree on the list. 

The green rectangles at the bottom of the plot entry sheet displays the trees that were entered into the cruise file from National Cruise Systems. Each box displays the Stratum, Sample Group, Species, and Live/Dead. 

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/Plotsdropdown.PNG></p>

Figure - <i>Plot One</i>

The tree edit page allows the the user to fully edit the tree selected. On this screen you can edit: Tree #, Stratum, Sample Group, Species, Live/Dead, Initials, Count/Measure, and desired tree measurements.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/Tree%235.PNG></p>

Figure - <i>Edit Tree #</i>


The `Plot Tree` page is useful as the user can see all the trees from every plot in one place. This page can be navigated to from the Plots Main Screen (Figure). The option `Only Trees With Errors` will show trees that have error messages. To edit a tree first select the desired tree row then select the green edit symbol in the bottom left corner. To filter trees select the `ALL` option next to plot in the top left corner.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/PlotTreesPage.PNG></p>

Figure - <i>Plot Trees</i>

### Tree Based Cruise Methods

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/CruiseMethodTally.PNG></p>

Figure - <i>Tally Home Screen</p>

On this page the user is able to tally the trees in the selected strata. The green tally buttons at the bottom of the screen have four different sets of characters. From left to right the characters are Stratum, Sample Group, Species, and Live/Dead. When the three vertical dots are selected it will take the user to the `Edit Tree Count` page. This page displays the Tree Count, Frequency, and Insurance Frequency. This page allows the user to edit the `Tree Count` by inputting the new count. Be sure to add a "-" symbol if subtracting trees.

When a tree is tallied it will appear at the top of the screen and the counter on that tally button will increase. When a `Measure` tree appears a audible noise will sound and the tally row will appear green with the tree number to alert the user. 

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/Tallmeasuretree.PNG></p>

<p align = "left">Figure - <i>Tally Page</i></p> 

<img width="29.5%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/EditTreeCount.PNG></p>

<p align = "left">Figure - <i>Edit Tree Count</i></p>

FSCruiser V3 will indicate an `Insurance` tree by audible noise and the tree row will be highlighted purple.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/InsuranceTree.PNG></p>

<p align = "left">Figure - <i>Insurance Tree</i></p>

The `Trees` page for Tree Based Methods look slightly different than Plot Based. This page allows the user to view all measured trees from the cutting unit. At the bottom of the page the user can add measure trees using the orange `+` button. To edit trees select the edit button on the bottom left corner of the screen. To delete measure trees select the desired tree row and press `DELETE`.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/TallyTreesCount.PNG></p>

Figure - <i>Tally Trees Page</i>

### Log Data

On the Tree Edit screen select `Logs` to get to the log entry page (Figure). On this screen the user is able to input logs by select the orange `+` symbol at the bottom of the page. To edit the logs select the log row to open the page for the individual log.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/LogPage.PNG></p>

Figure - <i>Logs Page</i>

To edit a log measurement select the desired row. When selecting `Grade` a box will appear with grade options `1-9` (Figure)

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/LogEditPage.PNG></p>

Figure - <i>Log Edit</i>

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/LogGradeSelect.PNG></p>

Figure - <i>Log Grade Select</i>

Settings: behavior, sounds, etc.

cruiser initials

etc.

## Data Entry

### 3P

When conducting a 3P cruise FSCruiser will ask the user to enter the KPI for each tallied tree. Type in the desired KPI then select `OK` to tally tree.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/F3PKPI.PNG></p>

Figure - <i>3P Plots</i>

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/3PTally.PNG></p>

Figure - <i>3P Tally</i>

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/3PKPI.PNG></p>

Figure - <i>KPI Entry</i>

   * tree-based methods (examples of each w/ screen shots: 100, STR, 3P, S3P)
      * the tally ledger
      * insurance trees
      * Recording an xyz point (GPS waypoint + distance + direction using module from TwoTrails)
      * clicker tallying
      * Digital STR (need variance letter?) 
   * area-based methods (examples of each w/ screen shots: FIX, FCM, F3P, FIXCNT, PNT, PCM, P3P, 3PPNT) 
      * stress need for accurate area determination, TwoTrails
   * field data audits and warnings
   * add population
   * log data 

## File Management
Cruises are imported into FSCruiser V3 using crz3 files established using NatCruise Interim desktop software. Any data collected or changes made within FSCruiser V3 are stored within the application and not automatically written to the crz3 file. The cruise file must be exported from the program to retrieve a .crz3 file with collected data. The entirety of the data being stored by the app can be backed up by going to the settings menu and selecting Backup Database. Files exported from FS Cruiser V3 will have a date and time stamp and unique device identifier appended to the end of the file name.

It is recommended that users store cruise files on their devices in the directory Documents/Cruise Files, either on their device's internal storage or an SD card.

## Misc topics for authors to integrate

* table of cruise methods
* pictures of timber crews and Allegro 2's
   * crew briefing
   * plot cruising
   * tree-based cruising
   * clicker tallying
   * destroyed FDR (backups and data safety)
* sample selection (mostly written - simple random, 3P, systematic, blocked, etc)

Glossary

Appendices
***
