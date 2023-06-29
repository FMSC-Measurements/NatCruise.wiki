
<!-- # FScruiser V3 User Guide -->

U.S. Forest Service<br />Washington Office, Forest Management Service Center | <img src="https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/NatCruiseUserGuide/media/FMSC_Round_Logo2.gif" width=60%>
--: | :--

> Updated for FScruiser version 3.1.7 (June 2023)

> _This user guide may  change periodically to reflect changes to the application or add additional information._

> _The latest version can be found at www.github.com/FMSC-Measurements/NatCruise/wiki_

<details>
    <summary>Non-Discrimination Disclosure</summary>

_The U.S. Department of Agriculture (USDA) prohibits discrimination in all its programs and activities on the basis of race, color, national origin, sex, religion, age, disability, political beliefs, sexual orientation, or marital or family status. (Not all prohibited bases apply to all programs.) Persons with disabilities who require alternative means for communication of program information (Braille, large print, audiotape, etc.) should contact USDA’s TARGET Center at (202) 720-2600 (voice and TDD). To file a complaint of discrimination, write USDA, Director, Office of Civil Rights, Room 326- W, Whitten Building, 1400 Independence Avenue, SW, Washington, DC 20250-9410 or call (202) 720-5964 (voice or TDD). USDA is an equal opportunity provider and employer._
</details>

***

## About FSCruiser V3

FSCruiser V3 is the latest generation of timber cruising field data collection software for the U.S. Forest Service’s National Cruise System. The mobile version of FSCruiser V3 is designed to operate on the Android operating systems. 

FSCruiser V3 currently supports the cruise methods outlined in the Timber Cruising Handbook (FSH 2409.12), including [100 percent cruise](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#100), [fixed plot](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#fix), [fixed count-measure](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#fcm), [point sampling](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#pnt), [point count-measure](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#pcm-1), [sample tree](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#str), [classical 3P](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#3p), [fixed plot-3P](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#f3p), [point-3P](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#p3p), [3P-point](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#3ppnt), [sample tree-3P](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#s3p), and [fix-count](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#fixcnt).

## Installation

FSCruiser V3 is designed to be compatible with Android Operating systems, and currently works on Android 5.0 and higher, although some exceptions may exist when Operating Systems are modified by hardware manufacturers (including Trimble and Juniper Systems). The application is available through the Google Play store. 

To install FScruiser V3 open the Google Play store on Android tablet/device. Type `fscruiser` into the search bar at the top of the page. Once navigated to the applications page select `install` to download app (Figure 1). Once downloaded select `Open` to run the application. 

Link to Download FSCruiser V3: (https://play.google.com/store/apps/details?id=com.FMSC.FScruiser&hl=en_US&gl=US)

<img width="40%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/PlayStoreInstall%20(2).jpg></p>

Figure 1 - <i>Google Play Store</i></p>

The application can be found in the Google Play Store by searching for FSCruiser or USDA Forest Service. By default any software updates will be automatically installed.

## Starting FSCruiser V3

### Home Screen

The Home Screen of FSCruiser V3 has few options prior to uploading a cruise file. The Home Screen has three options: Select Cruise, Cruisers, and Utilities (Figure 2). Click `Select Cruise` to import a cruise file from National Cruise System. 

<img width="50%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/HomeScreen.png></p>

Figure 2 - <i>FSCruiser Home Screen</i></p>

If FSCrusier in used in landscape mode the home screen will appear different than in portrait mode. The side menu will be displayed constantly while the application is in landscape mode (Figure 3). If the application is used in portrait mode the user can slide the side menu to the left to make it disappear. To pull the side menu back up the user can select the three horizontal bars in the top left corner of the screen. 

<img width="50%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/tablet/landscape/salePage.PNG></p>

Figure 3 - <i>Landscape Mode</i>

## File Management

Cruises are imported into FSCruiser V3 using crz3 files established using NatCruise desktop software. Any data collected or changes made within FSCruiser V3 are stored within the application and not automatically written to the crz3 file. The cruise file must be exported from the program to retrieve a .crz3 file with collected data. The entirety of the data being stored by the app can be backed up by going to the settings menu and selecting [Backup Database](https://github.com/FMSC-Measurements/NatCruise/wiki/FScruiser-V3-User-Guide#database-utilities). Files exported from FS Cruiser V3 will have a date and time stamp and unique device identifier appended to the end of the file name.

It is recommended that users store cruise files on their devices in the directory Documents/Cruise Files, either on their device's internal storage or an SD card. To see instructions on how to create/find a cruise files folder see [Locating Files on Android](https://github.com/FMSC-Measurements/NatCruise/wiki/FScruiser-V3-User-Guide#locating-files-on-android) in appendices.

### Importing Cruise Files

FSCruiser V3 has access to the cruise file folder on the Android Operating systems internal storage. Select `Select Cruise` on the Home Screen to access the storage.

1. To Begin, first Select `Import`.

<img width="40%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/Importbutton.PNG></p>

Figure 4 - <i>Import Button</i>

2. Then Select `Browse`. This will bring the user to the internal storage of the Android device.

<img width="40%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/BrowseButton.PNG></p>

Figure 5 - <i>Browse Button</i>

3. Select the desired cruise file from the Android device.

4. Highlight the cruise file by pressing on the cruise file's row. Then select `Import` at the bottom of the page.

<img width="40%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/CruiseimportBrowse.PNG></p>

Figure 6 - <i>Highlighted Cruise</i>

5. Select the cruise file a final time on the `Select Sale` page. This will bring the user to the `Select Cruise` page.

6. Finally select `Open` to load cruise.

At the Return Screen select the cruise file and click `Import`. On the `Select Sale` page select the cruise file a final time and FSCruiser will take the user to the `Select Cruise` page. The `Select Cruise` page has four options: Open, Export, Share, and Delete (Figure 7). The `OPEN` option will bring the user back to the main screen with the selected cruise file loaded. The `EXPORT` option allows the user to save the updated cruise file back to the device's internal storage. FSCruiser V3 will put a date and time stamp on the file that is exported. The `SHARE` option gives the user the ability to distribute the cruise file through Email, Wi-Fi direct, Nearby Share, etc.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/OrangeCrzOptions.PNG></p>

Figure 7 - <i>Cruise Options</i>

## Cruising

### Starting a Cruise

The home screen has four options: Select Cutting Units, Sale, Cruisers, and Utilities. `Select Cutting Units` allows the user to select each unit (Figure 9). Selecting `Select Cutting Units` will bring up a drop down with all the cutting units associated with the timber sale (Figure 10). See more below on the specifics of the selected cutting units. 

### Sale

The `SALE` option displays the Sale Name, Sale Number, Region, Forest, and District. 

### Cruisers

The `CRUISERS` option allows the user to input their initials for the cruise. The page has the option to ask cruisers initials when tree created. 

### Utilities 

The `Utilities` option has the Limiting Distance Calculator tool. This allows the user to calculate limiting distance while ensuring a uniformed equation is being applied across the forest. If variable radius, select the `Variable Radius` tab to turn it green and enter BAF/FPS. If the tab is grey, then it is set for a FIX Radius. Then enter DBH, Slope, Slope Distance, Measuring To, and Azimuth. The `Limiting Distance` will appear at the top of the Orange Box and tell the user whether it `Tree is IN` or the `Tree is OUT` (Figure 8).

<img width="40%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/LimitDistance.PNG></p>

Figure 8 - <i>Limiting Distance</i>

<img width="50%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/SelectCuttingUnit.PNG></p>

Figure 9 - <i>Select Cutting Units</i>

To pull up the `Cuttings Unit` page select the `Select Cutting Units`. This pop-up menu will display the cutting unit number and descriptions for each unit as they were entered into the cruise file from National Cruise Systems.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/UnitsTab.PNG></p>

Figure 10 - <i>Cutting Units</i>

### Cutting Unit Info

This page displays the Cutting Unit Code, Description, and any Remarks for the user that was entered in National Cruise System.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/CuttingUnitInfo.PNG></p>

Figure 11 - <i>Cutting Unit Info</i>

## Plot Based Cruise Methods

FScruiser V3's home page will appear different depending on the selected cutting unit's cruise method. For plot based cruise methods such as Fixed Plot and Point Sampling the home page will have the `Plots` option (Figure 12). Plot based cruse methods include [FIX](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#fix), [FCM](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#fcm), [F3P](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#f3p), [FIXCNT](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#fixcnt),[PNT](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#pnt), [PCM](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#pcm-1), [P3P](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#p3p), and [3PPNT](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#3ppnt). To learn more about these cruise methods see [List of Cruising Methods](https://github.com/FMSC-Measurements/NatCruise/wiki/List-Of-Cruising-Methods). 

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/CruiseMethodPlots.PNG></p>

Figure 12 - <i>Plots Home Screen</p>

### Plots Page

The `Plots` page gives the user the ability to create plots for the selected cutting unit (Figure 13). To create a new plot select the orange `+` symbol at the bottom of the page. To edit the plot select the edit (pencil) symbol on the right side of the plot row. The edit button will bring the user to the `Edit Plot` page (Figure 14). By selecting the three vertical dots on the far right side it will give the user the option to delete the plot. If the three vertical dots are accidently selected the user can `swipe` the row left to make the `DELETE` option disappear.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/Plots.PNG></p>

Figure 13 - <i>Plots</i>

### Edit Plots

The `Edit plot` page gives the user the ability to enter all the plot data including the Plot Number, Slope, and Aspect. On the right side of the page it displays the stratum(s) that are associated with the cutting unit (Figure 14). The user has the ability to `ADD/REMOVE` the stratum from the plot as well as mark it as a [Null plot](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#null-plot). By removing a stratum from the plot the stratum trees will not appear on the tree data entry page. The Stratum details section also displays the BAF or FPS. This section will also show the Big BAF if one is entered in National Cruise System. From this page the user has access to the Limiting Distance Tool that will automatically input the BAF or FPS for that Stratum.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/EditPlot2Stratum.PNG></p>

Figure 14 - <i>Edit Plot</i>

### Tree Edit

Once a plot is selected it gives the user access to enter tree data (Figure 15). The green boxes at the bottom of the plot entry screen displays the trees that were entered into the cruise file from National Cruise Systems. Each box displays the Stratum, Sample Group, Species, and Live/Dead. To enter a tree select the green box that coincides with the tree in the field. When a `Measure Trees` is selected it will be highlighted green. To enter data select the highlighted row. This will create a drop down menu at the top of screen. This drop down menu allows the user to enter the measurements for the specific tree. For more detailed data entry select the `EDIT` button. For cruises with log data select the `LOGS` button to open the logs entry page. To close the drop down page select the `HIDE` option. The `PREV` and `NEXT` buttons at the top of the drop down menu will take the user to the previous or next tree in that plot. 

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/Plotsdropdown.PNG></p>

Figure 15 - <i>Plot One</i>

The tree edit page allows the user to fully edit the selected tree (Figure 16). On this screen you can edit: Tree #, Stratum, Sample Group, Species, Live/Dead, Initials, Count/Measure, and desired tree measurements.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/Tree%235.PNG></p>

Figure 16 - <i>Edit Tree</i>

### Plot Trees

The `Plot Trees` page is useful as the user can view all the trees from the cutting unit (Figure 17). This page can be navigated to from the Plots Home Screen (Figure 12). The option `Only Trees With Errors` in the top right hand corner will only show trees that have error messages. To edit a tree first select the desired tree row. Once selected the tree row should turn blue. Then select the green edit symbol (pencil) in the bottom left corner. To filter trees select the `ALL` option next to plot in the top left corner. By selecting `ALL` a pop-up menu will appear showing the plots that have trees. This is useful if the user wants to look at a specific plot without going to the data entry page.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/PlotTreesPage.PNG></p>

Figure 17 - <i>Plot Trees</i>

## Tree Based Cruise Methods

User experience for Tree Based Cruise Methods is a little different than Plot Based Methods (Figure 18). On this page the user is able to tally the trees in the selected strata. Tree base cruise methods include [100](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#100), [STR](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#str), [3P](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#3p), and [S3P](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary#s3p). To learn more about these cruise methods see [List of Cruising Methods](https://github.com/FMSC-Measurements/NatCruise/wiki/List-Of-Cruising-Methods).  

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/CruiseMethodTally.PNG></p>

Figure 18 - <i>Tally Home Screen</p>

### Tally Page

The green tally buttons at the bottom of the screen have four different sets of characters (Figure 19). From left to right the characters are Stratum, Sample Group, Species, and Live/Dead.  When a tree is tallied it will appear at the top of the screen and the counter on that tally button will increase. When a `Measure` tree appears a audible noise will sound from the device (or vibrate if that setting is on) and the tally row will appear green with the tree number to alert the user. 

**Note:** When using `ClickerSelecter` **Sample Selector Type** with the STR cruse method, the behavior of the tally buttons change. When a tally button is pressed the tree count is incremented by the sampling frequency and a sample tree is created. This is to help with the process of [Clicker Tallying](../Cruising-Glossary#clicker-tallying)

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/Tallmeasuretree.PNG></p>

Figure 19 - <i>Tally Page</i></p> 

### Edit Tree Count

When the three vertical dots are selected on a green box it will take the user to the `Edit Tree Count` page. This page displays the Tree Count, Frequency, and Insurance Frequency (Figure 20). This page allows the user to edit the `Tree Count` by inputting the new count. Be sure to add a "-" symbol if subtracting trees. Note that if there are already trees tallied the 'Tree Count' entered will add to the already tallied trees. The new tree count will appear adjacent to the entered value.

<img width="29.5%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/EditTreeCount.PNG></p>

Figure 20 - <i>Edit Tree Count</i></p>

### Tally Trees Page

The `Trees` page for Tree Based Methods look slightly different than Plot Based. This page allows the user to view all measured trees from the cutting unit. At the bottom of the page the user can add measure trees using the orange `+` button (Figure 21). To edit trees select the edit button on the bottom left corner of the screen. To delete measure trees select the desired tree row and press `DELETE`.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/TallyTreesCount.PNG></p>

Figure 21 - <i>Tally Trees Page</i>

### Tally Insurance Trees

FSCruiser V3 will indicate an `Insurance` tree by audible noise (or vibration) and the tree row will be highlighted purple (Figure 22).

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/InsuranceTree.PNG></p>

Figure 22 - <i>Insurance Tree</i></p>

## Data Entry

### 3P

3P Sampling can be used in conjunction with both `Tree Based` and `Area Based` cruise methods. Entering data in FSCruiser V3 for 3P cruises are the same as other Area and Tree based cruises. The only difference is when conducting a 3P cruise FSCruiser will ask the user to enter the KPI for each tallied tree or plot tree. When selecting the tree button the window below (Figure 23) will appear. Type in the desired KPI then select `OK` to tally or enter tree into the plot.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/3PKPI.PNG></p>

Figure 23 - <i>KPI Entry</i>

The interface for 3P plots is the same for other areas based cruise methods but has the trees KPI displayed next to the tree number (Figure 24).

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/F3PKPI.PNG></p>

Figure 24 - <i>3P Plots</i>

Tally based 3P cruises. At the bottom of each tally button the cumulative total KPI and tree count is displayed for the specific cutting unit (Figure 25). By selecting the three vertical dots will open up the menu for the tree species. In this menu the user has the option to add or subtract the tree count along with the KPI. This page also shows the KZ.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/3PTally.PNG></p>

Figure 25 - <i>3P Tally</i>

### FIXCNT

FIXCNT is another cruise method designed to estimate the number of trees per acre. This is typically done by tallying trees by species and diameter classes. FSCruisver V3 allows the user to do just that. Begin by creating a plot. When the user selects the plot they will be given the option on the `Show FixCNT Tally Page` between `STANDARD` or `FIXCNT` (Figure 26).

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/showtallypage.PNG></p>

Figure 26 - <i>Show FIXCNT Tally Page</i>

The FIXCNT page is the preferable option for tallying trees as it gives the user the option to select the diameter of each tree and by selecting that diameter button it will tally that tree (Figure 27). 

<img width="40%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/fixcnttally.PNG></p>

Figure 27 - <i>FIXCNT Page</i>

The `STANDARD` option is similar to a typical tally screen with the option to tally the specific species. However, The user will have to manually input the trees `DBH` and `THT`. In the tree edit page the user is able to input the correct count for the tree (Figure 28).

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/fixcntstandard.PNG></p>

Figure 28 - <i>Standard Page</i>

### FCM

Fixed Plot Count Measure is a sampling technique where all the sample trees are counted on each plot but only a portion are measured. There are three different approaches to accomplishing this cruise. 

The first approach is **Measure plots**. This is where all the trees on some of the plots are measured and all the trees on other plots are counted. In this approach the user must ensure that they change all the trees on the plot to either `Count` or `Measure`. This can be accomplished by navigating to the `Tree Edit` page (Figure 16) and changing the `Count/Measure` to the desired `C` or `M` (Figure 29). This can be done by the user either on the plot page or plot trees page. 

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/C-I-M.PNG></p> 

Figure 29 - <i>Count/Measure</i>

The second approach is the **N<sup>th</sup> Sample** method. Every n<sup>th</sup> tree across the plots or a random sample with a 1 in n<sup>th</sup> probability of selection is used to determine the sample trees. For this type of cruise the user must enter the desired frequency on the [Sample Group Details](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-User-Guide#sample-groups) page in NatCruise.  

The third approach is **Small Fixed Plot**. This method uses a second, smaller-radius fixed plot to determine the sample trees for each plot. The smaller plot size will be determined prior to the cruise to ensure there is no bias in tree sampling.

### PCM

Point Count Measure has three different approaches of determining the sample trees that are to be measured. 

The first approach is **Measure Points**.  This is where all the trees on some of the points are measured. This method provides clusters of measure trees. In this approach the user must ensure that they change all the trees on the plot to either `Count` or `Measure`. This can be accomplished by navigating to the `Tree Edit` page (Figure 16) and changing the `Count/Measure` to the desired `C` or `M` (Figure 29). This can be done by the user either on the plot page or plot trees page. Another tip when setting up this cruise is setting the `Frequency` to 1 in NatCruise. 
 
The second approach to PCM is the **N<sup>th</sup> Sample** method. Every n<sup>th</sup> tree across points or a random sample with a 1 in n probability of selection is used to determine the sample trees for each sample group. For this type of cruise the user must enter the desired frequency on the [Sample Group Details](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-User-Guide#sample-groups) page in NatCruise.  

The third approach is the **Big BAF Method**. This method uses a second, larger BAF angle gauge to determine the sample trees on each point. This distributes the samples across all points in an unbiased manner. The `Big BAF` can also be set up in NatCruise on the [Sample Group Details](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-User-Guide#sample-groups) page.  


### Log Data

On the Tree Edit screen select `Logs` to get to the log entry page (Figure 30). On this screen the user is able to input logs by select the orange `+` symbol at the bottom of the page. To edit the logs select the log row to open the page for the individual log.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/LogPage.PNG></p>

Figure 30 - <i>Logs Page</i>

To edit a log measurement select the desired row and enter data (Figure 31). When selecting `Grade` a box will appear with grade options `0-9` (Figure 32).

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/LogEditPage.PNG></p>

Figure 31 - <i>Log Edit</i>

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/LogGradeSelect.PNG></p>

Figure 32 - <i>Log Grade Select</i>

# Manually adding Tree Data
Sometimes you may need to manual enter tree records. Currently adding tree, plots and logs records is only supported in FScruiser running on an Android Device. However records already in your cruise can be edited using NatCruise Desktop also. 

## Adding Plot Trees
For [plot based cruise methods](/FMSC-Measurements/NatCruise/wiki/List-Of-Cruising-Methods#plot-based-cruising-methods) trees can be added using the same process you would normally use for tallying. The difference is you would just need to change the Count Measure value on your trees.

## Tree Based Cruise Methods
For [tree based cruise methods](/FMSC-Measurements/NatCruise/wiki/List-Of-Cruising-Methods#tree-based-cruising-methods) trees can be manually added from the tree page. At the bottom of the tree page is a add tree button (➕), clicking it will add a new tree record. You can then enter your measurement data by selecting the tree and clicking the edit button (✏)

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/tablet/portrait/treesPage_addTree.PNG></p>

> note: manually added trees do not automatically count towards your tree count.  This is so you will not need to subtract your measured tree count from your overall tree count when entering the tree count for your tally populations. 

Manually Added trees will also show up in the tally page along side the rest of your tallies. But manually added trees can be differentiated from regular tallied trees because they will be indicated by light green rather than green.

## [Glossary](https://github.com/FMSC-Measurements/NatCruise/wiki/Cruising-Glossary)

## Appendices
### Settings

To reach the settings page select the gear symbol at the bottom of the home page of FSCruiser. The settings page will display five options. The first option is to turn on the `Analytics`. The second option is to turn on the `Crash/Error Reports`. The third option is to `Use New Limitin Distance Calculator`. Users should leave the limiting distance calculator unchecked. This option may not remain long as creators of this system are ensuring there is only one limiting distance calculation.

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/SettingsPage.PNG></p>

Figure 33 - <i>Settings Page</i>

### Database Utilities

The `DATABASE UTILITIES` button will open up another page with useful options. The first option is to `RESET DATABASE`. This will erase all of the cruise files that are uploaded onto FSCruiser V3. Prior to being deleted the program will ask the user if they would like to backup the cruise data prior to resetting the database. By selecting `Yes` it will take the user to a page similar to the `Importing cruise files` to save the database. The second option is `BACKUP DATEBASE`. This is the same as backing up the database prior to resetting it. This will take the user to the same files page as importing a cruise file. The final option in the database utilities page is `LOAD DATABASE`. This option allows the user to upload a saved database. 

<img width="40%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/DatabaseUtilities.PNG></p>

Figure 34 -<i>Database Utilities</i>

### Privacy Policy

<img width="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/PrivacyPolicy.PNG></p>

Figure 35 - <i>Privacy Policy</i>

### Locating Files on Android

Before using FSCruiser V3 in the field the user must ensure there is a folder on the Android Operating device that can store the cruise file created in National Cruise System. This can be done with the tablet attached to a computer or laptop with a USB connection in `File Explorer`. A folder can also be created on the Android device by using the following steps:

1. Select `Samsung` box from apps page (top left corner).
<p align="left"><img width="30%" height="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/AppsPage.PNG></p>

2. Select `My Files` to open storage.
<p align="left"><img width="30%" height="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/FilesPage.PNG></p>

3. Select `Internal Storage` to access files. 
<p align="left"><img width="30%" height="30%" src=https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/FScruiser/Tablet%20Portrait/InternalStorage%20(2).PNG></p>

To create a folder for cruise files select the settings symbol (three vertical dots) in the top right corner. Then select `Create folder`. This folder is where the user can put cruise files. This folder can be accessed by FSCruiser when importing the cruise file.