<!-- # NatCruise User Guide -->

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
[About NatCruise Interim](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide#about-natcruise-interim)

[Installation](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#installation)

[Using NatCruise Interim](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#using-natcruise-interim)

[- Saving Changes](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#saving-changes)

[Create New Cruise](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#create-new-cruise)

[Sale Information](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#sale-information)

[Cruise Information](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#cruise-information)

[Units Setup](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#units-setup)

[Strata Setup](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#strata-setup)

[ - Stratum Details](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#stratum-details)

[ - Fields](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#fields)

[ -- Defaults and Locked and Hidden Fields](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#defaults-and-locked-and-hidden-fields)

[ - Cutting Units](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#cutting-units)

[ - Sample Groups](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#sample-groups)

[ -- Sample Group Details](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#sample-group-details)

[ -- Subpopulations](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#subpopulations)

[Field Data](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide#field-data)

[Species](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#species)

[Audit Rules](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#audit-rules)

[Tree Default Values](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#tree-default-values)

[Design Templates](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#design-templates)

[ - Stratum Template](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#stratum-template)

[ - Tree Fields](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#tree-fields)

[Design Checks](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide#design-checks)

[Template (.cut) Files](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#template-cut-files)

[APPENDIX A: Cruise Design Forms](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-Appendix-A:-Cruise-Design-Forms)

[ - Sale Information](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-Appendix-A:-Cruise-Design-Forms#sale-information)

[ - Cutting Units](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-Appendix-A:-Cruise-Design-Forms#cutting-units)

[ - Stratum](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-Appendix-A:-Cruise-Design-Forms#stratum)

[ - Tree Defaults](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-Appendix-A:-Cruise-Design-Forms#tree-defaults)

[ - Tree Audit Rules](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-Appendix-A:-Cruise-Design-Forms#tree-audit-rules)


***

## About NatCruise 

NatCruise is part of the third generation of software for the U.S. Forest Service’s [National Cruise System](http://www.fs.fed.us/fmsc/measure/cruising/). It is used to establish new sales, customize data entry forms, and modify cruise designs. It is designed to work with the latest versions of Cruise Processing and Cruise Design. NatCruise Interim serves as an intermediate desktop software solution while a server-based cruise management system is developed (anticipated release in fall 2023).
NatCruise Interim currently supports the cruise methods outlined in the [Timber Cruising Handbook](https://usdagcc.sharepoint.com/sites/fs-orms/orms-directives/Pages/Browse-Directives.aspx) (FSH 2409.12), including 100 percent cruise, fixed plot, fixed count-measure, point sampling, point count-measure, sample tree, 3P, fixed plot-3P, point-3P, 3P-point, and fixed plot-count.
This document is a work in progress and may be changed frequently.

## Installation

Installation files for NatCruise can be obtained from the Forest Management Service Center personnel while in testing. Following production release installation files will be available on the Software Center for Forest Service users, or from the [Forest Management Service Center website](https://www.fs.fed.us/forestmanagement/products/measurement/) for others. The default directory for all cruise files and template files is
```C:/users/<username>/Documents/CruiseFiles/```

## Using NatCruise

The opening screen for NatCruise contains a File menu and a Tool menu. The File menu has five options: New Cruise, New Template, Open File, Open Recent, and Exit. The Tool menu has one option to combine files. Version information is found at the top of the window (Figure 1). 

![Figure 1-NatCruise Opening Screen](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/NatCruise/NCS%20V%203.1.1.3/StartPage.png)

<p align = "center">Figure 1 - <i>NatCruise Opening Screen</i></p>

Once a cruise file is created or an existing cruise file is opened, the best way to fill out information is to move from top to bottom down the left hand menu and from left to right within nested menus (Figure 2).

![Figure 2 – nested menus within NatCruise](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/NatCruise/NCS%20V%203.1.1.3/NestedMenus.PNG)

<p align = "center">Figure 2 – <i>nested menus within NatCruise</i></p>

### Saving Changes

There is no Save option in the File menu because changes are automatically saved whenever you check a box or click into a new textbox. If the program crashes all changes prior to that point will be retained.

## Create New Cruise

The New Cruise button will launch a Create New Cruise window (Figure 3).

![Figure 3 - Cruise File Creation Prompt](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/NatCruise/NCS%20V%203.1.1.3/NewCruise.PNG)

<p align = "center">Figure 3 - <i>Cruise File Creation Prompt</i></p>

The first step in establishing a new cruise is to define the cruise information. At the top of this form, you will be asked to select a Template by using the Browse button. NatCruise accepts both V3 templates (file extension .crz3t) and V2 templates (file extension .cut). The default location for Template files installed with V2 software is ```C:/users/<username>/Documents/CruiseFiles/Templates/``` Template files can also be downloaded [from the FMSC website](https://www.fs.fed.us/forestmanagement/products/measurement/cruising/cruisemanager/index.php) as a ZIP file. Version 2 Template files can be edited in Cruise Manager (part of the version 2 software suite). Although selecting a Template file is optional, it contains establishment and design information you will have to enter manually if you do not select one.

Once a template has been selected:
* Enter the Sale Name and Number (usually 5 digits)
* Select Region and Forest from the pull down lists. District number (2 digits) will need to be typed.
* Select Purpose from the pull-down list (usually Timber Sale or Recon).
* UOM is the default Unit of Measure for the sale. This value will be used as the default whenever UOM needs to be entered. If you are using FIXCNT method with other cruising methods, you can change the UOM to 04 for those FIXCNT populations.
* The checkbox labeled Number Plot Trees Sequentially Across Strata will determine how tree numbers auto populate within plots (1 through n for each stratum vs 1 through n for the plot as a whole).


Note that all information entered in this screen can be edited later, except for the Template file applied. Once all the information has been entered, click on the Save As button, navigate to your desired save location, edit the file name if desired, and press Save to move on to subsequent setup steps. Unlike in V2, there is not currently an option to create a sale folder; this will need to be done manually if desired.

From this point onwards, the interface does not differ between new sale entry and editing an existing file.

## Sale Information

The Sale screen shows the Sale Name, Sale Number (usually 5 digits), Region, Forest, and District (2 digits) in editable fields. As in initial setup, Region and Forest are drop-down menus, while the other fields are typed into.

![Figure 4 - Sale level information](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/NatCruise/NCS%20V%203.1.1.3/NestedMenus.PNG)

<p align = "center">Figure 4 - <i>Sale level information</i></p>

## Cruise Information

The Cruise screen shows the Cruise Number, Purpose, Unit of Measure, and a Remarks field along with an option to number plot trees sequentially across strata. If purpose is set to Timber Sale the cruise number defaults to the Sale Number. If a different purpose is selected a code indicating the purpose of the cruise will be appended to the end of the sale number. If the box for numbering plot trees sequentially is checked, all trees on a plot will be numbered sequentially in the order they are entered into FSCruiser regardless of strata. 

> This screen was added to NatCruise Interim in anticipation of a future release which will allow for multiple cruises (e.g. Recon, Timber Sale, and Check Cruise) to be stored within one Sale-level file.

![Figure 5 – Cruise level information ](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/NatCruise/NCS%20V%203.1.1.3/CruiseInfo.PNG)

<p align = "center">Figure 5 – <i>Cruise level information</i></p>

## Units Setup

The next step is to enter the Unit-level information. To begin, enter an alphanumeric unit code into the box in the top left next to the green plus sign. Press the green plus sign to add the unit to the file; to delete a unit, highlight it in the menu on the left and press the red minus button (Figure 6).

![Figure 6 - Unit Information/add a unit](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/NatCruise/NCS%20V%203.1.1.3/UnitInfo.PNG)

<p align = "center">Figure 6 - <i>Unit Information/add a unit</i></p>

Each unit requires a Description and Area (in acres). In addition, Logging Method, Payment Unit, Prescription (Rx), and Remarks can be entered. These fields will all display in the cruise output, but only Area, Logging Method, and Payment Unit will be imported into TIM.

## Strata Setup

In NatCruise Interim Strata, Sample Groups, and Sampling Frequency are all set up using the submenus within the Strata page. Complete data can be entered one stratum at a time (recommended), or each submenu can be completed for all strata at once.

### Stratum Details

To create a new stratum enter a code in the textbox on the left. Optionally, you can apply a Stratum Template by selecting one from the dropdown menu before pressing the green plus sign (Figure 7). If a template is not selected, the cruise method can be set manually. For plot-based cruise methods a field will appear for basal area factor (BAF) or fixed plot size (FPS). Fixed plot size is entered as the inverse of the plot size (e.g. for 1/20th acre plots FPS is 20). The selected template will set up a default list of fields, which can then be modified (see [Fields](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#fields)).

![Figure 7 – Stratum Details and Templates](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/NatCruise/NCS%20V%203.1.1.3/Stratumdetails.PNG)

<p align = "center">Figure 7 – <i>Stratum Details and Templates</i></p>

### Fields

Fields can be selected manually, or you can start from a template (see [Design Templates](https://github.com/FMSC-Measurements/NatCruise/wiki/NatCruise-Interim-User-Guide/#design-templates)). A Default Value can be assigned to each field, and the field can be either locked or hidden. To rearrange the fields select one from the list and use the Move Up and Move Down buttons (Figure 8). Changes are applied to the Stratum highlighted on the left.

![Figure 8 – Fields Setup](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/NatCruise/NCS%20V%203.1.1.3/StratumFields.PNG)

<p align = "center">Figure 8 – <i>Tree Fields Setup</i></p>

Fields should be added to each stratum as needed for the region where cruising is taking place. For example, Primary Merch Height and Secondary Top DOB are required values for volume equations commonly used in Region 8 but may not be needed elsewhere. If you are unsure of which fields to include, contact your local check cruiser.

#### Defaults and Locked and Hidden Fields
Default values can be used as a nudge for cruisers, or as a time saving device in the appropriate situation. For example, a default value of 0 may be placed in primary defect for non-sawtimber products as a reminder to cruisers that these products are not to be defected following sawtimber rules. If the field is not locked, they will be allowed to edit the field if defecting for rot. If only one cruiser is expected to collect data, the Default Value for Initials can be set for that person. In the case that someone else collects data they will be able to enter their own initials unless the field is locked.

Locked fields can be used when a default value is to be assigned to a field. For example, if no defect at all will be taken on non-sawtimber products then Seen Defect can be set to 0 and locked for that sample group. If the hidden defect for one sample group differs from the species default hidden defects, a sample group-level hidden defect can be assigned and locked. In a future release hidden defect will be able to be assigned at the Subpopulation level.

Hidden fields can be used when a field is needed for data processing but won’t be collected by field users. Most commonly this will be used when fields are also locked but may be used in the rare case that a field will be entered by someone other than the field user.


### Cutting Units

Select the desired Stratum from the list on the left and check the boxes for the corresponding Cutting Units. All units can be selected by using the Select All button, and all selections can be cleared by using the Clear All button (Figure 9).

![Figure 9 – Stratum Cutting Units setup](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/NatCruise/NCS%20V%203.1.1.3/CuttingUnits.PNG)

<p align = "center">Figure 9 – <i>Stratum Cutting Units setup</i></p>

### Sample Groups

You will establish sample groups, frequencies (if applicable), and subpopulations (species lists) through the two submenus within Sample Groups.

#### Sample Group Details

Sample Group Details is where you will enter the sample group Code that will be displayed on the tally/plot page in FS Cruiser V3. Code and Primary Product are required fields. In addition, a Description, Secondary Product, Biomass Product, Cut/Leave designation, and Live/Dead Default can be set. If no choices are made, the program will default to Cut and Live (Figure 10). If the sample method selected involves frequency sampling, related field entry will be available (frequency, insurance frequency, sample selector type, big BAF, KZ, etc. depending on cruise method).

![Figure 10 – Sample Group Details page](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/NatCruise/NCS%20V%203.1.1.3/SampleGroups.PNG)

<p align = "center">Figure 10 – <i>Sample Group Details page</i></p>

There is a checkbox in this menu for Tally by Species. If checked, trees will be tallied at the Species Level. If left unchecked, trees will be tallied at the Sample Group level.

#### Subpopulations

Use this menu to assign species to the selected Sample Group. Species codes can be selected from the drop down, or a new code can be typed in. Press the green plus button to add the species to the list. The default Live/Dead indicator is determined by the Sample Group default but can be changed after the species code is added. Adding a duplicate of an existing species code will create a copy with the opposite Live/Dead default (Figure 11). The program will not allow more than two replicates of the same species code.

![Figure 11 – Subpopulations setup](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/NatCruise/NCS%20V%203.1.1.3/Subpopulations.PNG)

<p align = "center">Figure 11 – <i>Subpopulations setup</i></p>

## Field Data

Once data is collected in the field it can be viewed in this section. The data can be sorted by Cutting Unit, Plot, Strata, Sample Group, or a combination of the four. The columns can also be moved left and right to and rearranged the data fields to your prefered order for your project needs. The arrow on the right can be used to pull up specific tree data (Figure 12).

![Figure 12 – Field Data](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/NatCruise/NCS%20V%203.1.1.3/FieldData.PNG)

<p align = "center">Figure 12 – <i>Field Data</i></p>

## Species

The Species menu shows species codes present in the Template File, as well as any additional species codes entered into the cruise setup. Each species code can be assigned a Contract Species and FIA code (Figure 13). The FIA code links the species to volume equations within Cruise Processing, although this can also be done manually if the field is left blank.

![Figure 13 – Species Setup](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/NatCruise/NCS%20V%203.1.1.3/Species.PNG)

<p align = "center">Figure 13 – <i>Species Setup</i></p>

## Audit Rules

Audit rules can be used to test entered tree data. If data violates the Audit Rules a warning will be generated within FS Cruiser V3 as well as within the Cruise Processing program. Errors triggered by audit rules can be suppressed to enable processing, so audit rules like minimum heights can be used even if they may be violated on rare occasions.

To create an audit rule, establish the rule on the left hand side of the screen in the Add Audit Rule area. Choose a Tree Field, and minimum and/or maximum allowed value. A description can also be added for clarity (Figure 14).

![Figure 14 – Audit Rule Setup](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/NatCruise/NCS%20V%203.1.1.3/AuditRules.PNG)

<p align = "center">Figure 14 – <i>Audit Rule Setup</i></p>

To apply the audit rule to a Species, Product, and Live/Dead combination, highlight the rule on the left and use the drop down menu on the right in the Add Population To Audit Rule area. Note that ‘Any’ is an option for all three dropdowns. In the event that audit rules conflict with one another, the most specific rule will take precedence (for example, if a rule limits DBH for Sawtimber of Any species to 12.0 inches or greater but another rule limits DBH for Ponderosa Pine Sawtimber to 10.0 – 99.9 inches, a value of 11.0 inches will not produce an error).

To delete an Audit Rule or to delete a Population from an audit rule, highlight the desired line and press the appropriate Delete button at the bottom of the screen.

## Tree Default Values

The Tree Defaults table displays a list of species code/product combinations present in the Template File. The columns can also be moved left and right to and rearranged the data fields to your prefered order for your project needs. If any additional species codes have been used, or if no Template file was collected, those codes will need to be added to the Tree Default Values list before the cruise file can be processed. Many default values can be set for each species. Primary Product Cull, Primary Product Hidden Defect, and Tree Grade can be assigned different default values for Live and Dead trees using the same species code (Figure 15). If you wish to have multiple Hidden Primary Defect percent for the same Species, Primary Product, and Live/Dead combination, you will have to create a new record with a different Species code to distinguish it from the original code. This list can be edited, new records can be added, and existing records can be deleted.

![Figure 15 – Tree Default Values setup](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/NatCruise/NCS%20V%203.1.1.3/TreeDefault.PNG)

<p align = "center">Figure 15 – <i>Tree Default Values setup</i></p>

## Design Templates

Templates for each cruise method can be edited or new templates can be created using the Design Templates menu.

### Stratum Template

A default Code, Yield Component, and Basal Area Factor or Fixed Plot Size can be set for each cruise method. To create a new template, type the code into the box on the left and hit the green “+” button (Figure 16).

![Figure 16 – Stratum Template setup](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/NatCruise/NCS%20V%203.1.1.3/DesignTemplates.PNG)

<p align = "center">Figure 16 – <i>Stratum Template setup</i></p>

### Tree Fields and Log Fields

Default fields can be established for each Template, as well as assigning default values and either locking or hiding each one. Highlight the desired template on the left to edit the associated fields. Fields can be added and removed using the green “+” or the red “-“ buttons (Figure 17).

![Figure 17 – Tree Fields setup](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/NatCruise/NCS%20V%203.1.1.3/StratumFields.PNG)

<p align = "center">Figure 17 – <i>Tree Fields setup</i></p>

## Design Checks

This section should be viewed at the end of creating a cruise to see if anything was missed. Here NatCruise will display error or warning messages to let the user know where there may be a design flaw or mistake (Figure 18).

![Figure 18 – Design Checks](https://github.com/FMSC-Measurements/NatCruise/blob/master/doc/screenshots/NatCruise/NCS%20V%203.1.1.3/DesignChecks.PNG)

<p align = "center">Figure 18 – <i>Design Checks Messages</i></p>

## Template (.cut) Files

In the current version of NatCruise Interim, Template Files from Version 2 of the National Cruise software suite are used in setup. These .cut files contain information that will be used to fill in default values in new cruises, including species information and field setup settings. 

The information in Template Files can be edited directly using Cruise Manager (available in the Forest Service Software Center or from the [Forest Management Service Center website](https://www.fs.fed.us/forestmanagement/products/measurement/cruising/cruisemanager/index.php)). To edit a Template File, Click on the Open File button. In the Open File dialog box, use the pull down list at the bottom for Files of type: and select Cruise Template File (*.cut). By default, Template Files will be stored in My Documents/Cruise Files/Template Files. Select a Template File and click Open. The Template Editor allows the user to setup and edit Template data (Figure 19). 

![Figure 19 - Template Editor in Cruise Manager](https://github.com/FMSC-Measurements/NatCruise/raw/Dev/doc/NatCruiseUserGuide/media/image23.png)

<p align = "center">Figure 19 - <i>Template Editor in Cruise Manager</i></p>

# Combine Files
The Combine Files page, located under the **Tools** menu, provides the ability to combine data from multiple devices for a given cruise into a single file so that your data can be easily viewed all at once and be processed in [**Cruise Processing**](https://www.fs.usda.gov/forestmanagement/products/measurement/cruising/cruiseprocessing/index.php).

> **Note:** This system that allow you to cruise using multiple devices at one time is a bit different from the system used in V2 with Cruise Manager and FScruiser. You are longer required to create component files ahead of time. When you export your files from FScruiser, it will automatically chose a file name based on the time you exported the file and the name of your device. This is purely to help you keep track of your files and you can the change file names however works best in your situation. 

The combine file process works by combining the data from each of your Crew files one at a time into a single Output file. It will also check for and update records that exist in multiple files. Updating records based on when they were last modified. When inserting or updating records from each file it will also check for conflicts from records in the Output file that have come from any of the previously combined files.

To get started combining file, click on **Add Crew File**. You add file individually or by holding your `ctrl` key select multiple files at a time. After at least one file is selected, a location for your output file will be automatically chosen. You can change this path if you wish to use a filename or directory for your output file. 

![Select Crew Files](https://github.com/FMSC-Measurements/NatCruise/raw/master/doc/screenshots/NatCruise/CombineFiles.PNG)

Once you have selected all the files you wish to combine, click **Start Combining Files**. One at a time, each file is first checked to see if it has any conflicts and then if no conflicts are found it is data is copied into the output file. 

> **Note:** because files are combined one at a time, data from one file can affect how data from proceeding files are combined. The order that files are combined might be something to consider, specifically when dealing with [deleted records](#deleted-records). 

## Conflicts
If any conflicts are found, you will see a page listing the conflicts by record type i.e. Cutting Unit, Tree, Plot.
For each conflict you will see two panels side-by-side displaying the record from the Crew File as well as the conflicting record already in the Output from one of the previously combined files. After a resolution has be selected for all the conflicts, click **Resolve Conflicts and Continue**. The resolution options you chose will be applied and the file will be rechecked. You will see an notification if any conflicts weren't resolved or if any new conflicts found. Otherwise, the process will continue combining files until all files are combined or other conflicts are found.

![Conflicts Page](https://github.com/FMSC-Measurements/NatCruise/raw/master/doc/screenshots/NatCruise/CombineFiles_conflicts.PNG)

### Resolution Options
Above the two records you will also see a *Resolution* dropdown with different options for resolving the conflict. There are tree core resolution options but with a variation for both the output and crew file for a total of six options. 

 - Keep ____ File Record 
    - keeps the file record from the chosen file and discards the other, as well as all child records that may belong to it. This would be a likely option if you accidently entered the same plot data into two files, and wished to only keep one of the copies of the data.
 - Keep ___ File Record and Merge Downstream Records 
    - keeps the file record from the chosen file and discards the other, child records from both files if any will kept. This would be a likely option if you had two conflicting Cutting Units but wanted to keep all the tree data from both devices.  
 - Modify ___ File Record
    - this allow you to modify the identifying field on the record so that is no longer causing a conflict. This would be a likely option if you had forgotten to enter the correct number on a plot and just need change it to the correct plot number.

![Resolution Options](https://github.com/FMSC-Measurements/NatCruise/raw/master/doc/screenshots/NatCruise/CombineFiles_resolutionOptions.PNG)

### Downstream Conflicts
For some record types you may also see a list of *Downstream conflicts*. This refers to conflicts between child records of that record. These Downstream Conflicts are show separate from other conflicts of the same given record type, because how you chose to resolve the conflict for the parent record will determine whether or not you will need to resolve the downstream conflicts. You will only need to select resolutions for the downstream conflicts if you chose one of the resolution options that merge the downstream records. 

## Design Mismatch Errors
In addition to checking for conflicts the combine file process also will check Strata and Sample Groups records to insure compatibility of any cruise data 
belonging to them. This will check the Cruise Method as well as any other parameter that effect how the data was collected, so that if the files contain any cruise data, that cruise data can be combined without compromising the statistical accuracy of the data. These design checks are only performed when a population contains data.


## Deleted Records
When are record is deleted either directly from the crew file using NatCruise or deleted in FScruiser, NatCruise will not delete it if it exists in other crew files. Each cruise file keeps track of records that have been deleted, so that when a record is deleted it wont be "undeleted" when data from another file is combined with it. This is were combining files in a particular order could be worth considering. If you delete a record it will prevent the same record from being reimported from other files that are combined after it. So if you have multiple records you need to delete from multiple files, a quick way to do so would be to delete the records from one file and then when combining files make sure that you select that crew file as the first file to be combined.
