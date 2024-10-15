## 0-9
### 100
Cruise Method: [100 Percent](./List-Of-Cruising-Methods#100-percent-cruise-100) also sometimes referred to as 100pct

### 3P 
Cruise Method: [Probability Proportional to Prediction](./List-Of-Cruising-Methods#probability-proportional-to-prediction-3p)

### 3PPNT 
Cruise Method: [Point Sampling using Probability Proportional to Prediction](./List-Of-Cruising-Methods#plot-based-cruising-methods)

### 479 Height
Another term for [Upper Stem Height](#upper-stem-height), used in Region 8

## B
### Blocked Sampling 
A method of sampling trees where samples are distributed in blocks. Typically `frequency x 10 = block size`. This method balances a guaranteed number of samples with hard to predict sampling. This is the default for [STR](#str) cruise method.

### BAF 
Stratum Field: Basal Area Factor. Value used in combination with the trees distance from plot and [DBH](#dbh) to determine if a tree falls within a plot. Typically this is performed by observing a tree through a prism corresponding to a specific BAF.

## C
### Child Record  
A record that is one of many belonging to another record. i.e. trees with in a plot, plots with in a cutting unit. 

### Clicker Tallying
Method of sampling trees using a hand clicker. With this sampling method, the user rather than the cruising application determines when a sample should be taken.

### Contract Species

### Count or Measure
Tree Field: Used to indicate if tree is a sample/measured tree, [Insurance Tree](#insurance-tree), or counted tree. Single character value C = count, M = measure, I = insurance. When cruising with tree based methods only Measure or Insurance trees are allowed, count trees are not used as place holders for non-sample trees. 

### Cutting Unit 
Geographic area within a sale/cruse designated for harvest.

## D
### DBH 
Tree Field: Diameter at breast Height. 

### DIB
Diameter inside bark. Found on tree fields TopDIBPrimary and TopDIBSecondary

### DOB
Diameter outside bark

### DRC
Tree Field: Diameter at root collar. 

## F
### F3P 
Cruise Method: [Fixed Area Plot with 3P Subsampling](./List-Of-Cruising-Methods#plot-based-cruising-methods)

### FCM
Cruise Method: [Fixed Count/Measure](./List-Of-Cruising-Methods#plot-based-cruising-methods)

### FIA Code
2 - 4 (usually 3) digit numeric code used to represent a single or family of tree species.
Often used to indicate which [Volume Equation Number](#volume-equation-number) to calculate volume with when processing the cruise. Can be edited in NatCruise Species Page.

### FIX
Cruise Method: [Fixed Plot](./List-Of-Cruising-Methods#plot-based-cruising-methods)

### FIXCNT 
Cruise Method: [Fixed Count Plot Method](./List-Of-Cruising-Methods#plot-based-cruising-methods)

### FMSC 
Forest Management Service Center

### Form Class
Tree and Tree Default Value field: ratio as a percentage of diameter inside bark (DIB) at the top of the first log to DBH.

### FPS 
Stratum Field: Fixed Plot Size. Although plots are measured in fractions of an acre, the FPS value is the denominator of that fraction. i.e. a FPS of 8 corresponds to a 1/8th of a plot. 

## I
### Insurance Tree
A tree selected using random selecting of the data collection application that is not measured at the time of cruising. These trees can be measured later if the desired number of samples or sampling error is not met. 

### Insurance Frequency 
The frequency of which insurance trees are selected. This value is relative to the sampling frequency or KZ of the sample group. For example if the insurance frequency is 4 then for every 4 standard samples you should see one additional insurance sample. But insurance samples are still random and will  not fall any fixed number of samples after a standard sample. 

## K
### KZ
Sample Group Field: Indicates the Sampling Rate in a 3P cruise. It is the estimated stratum volume divided by the desired number of sample trees. See section 36.3--4 in the [Cruising Handbook](https://www.fs.usda.gov/im/directives/fsh/2409.12/2409.12_35.6-38.3.pdf)

### KPI
Estimated volume or value given to an individual tree by the cruiser during a 3P cruise.

## L
### Logging Method
Cutting Unit Field: A two digit code used to indicated the intended logging method for a Cutting Unit. 

## N
### NatCruise
National Cruise Systems

### Null Plot
Is a plot that is established during a cruise that does not contain any trees. Removes confusion between a plot that doesn't have any tree records because it has not been cruised and one that has been cruised. 

## P
### P3P
Cruise Method: [Point Sampling with 3P Subsampling](./List-Of-Cruising-Methods#plot-based-cruising-methods)

### PCM 
Cruise Method: [Point Count/Measure](./List-Of-Cruising-Methods#plot-based-cruising-methods)

### Plot 
Geographic point location or area around a location within a [Cutting Unit](#cutting-unit) selected for cruising that can be used to surveyed and expanded to estimate the entire population.

### PNT 
Cruise Method: [Point Sampling](./List-Of-Cruising-Methods#plot-based-cruising-methods)

### Product Code
Two digit code used to indicate the product type of timber being cruised. e.g. `01` for sawtimber, `02` for pulpwood. Most commonly product code is used on the Primary Product and Secondary Product fields of [Sample Group](#sample-group) records.

## R

### Reference Height
Another term for [Upper Stem Height](#upper-stem-height)

## S

### S3P 
Cruise Method: [Sample Tree with 3P](./List-Of-Cruising-Methods#tree-based-cruising-methods)

### Sample Group
Sub-component of a [Stratum](#stratum). Which defines product type, sample selection frequencies, and whether the sample group should be cruise by species or by sample group (See [Tally Population](#tally-population)). Under which one or more species can be added: See [Subpopulation](#subpopulation)

### Species Code
Code used to identify a species or class of species being cruised. Some regions use the [FIA code](#fia-code) and others use an abbreviation of the species name. 

### STR 
Cruise Method: [Single trees are sampled with equal probability of selection](./List-Of-Cruising-Methods#sample-tree-with-complete-tally-str)

### Stratum 
A subdivision of a forest based on the group of trees with the same species, composition, age, height, etc.

### Subpopulation 
A sub-component [Sample Group](#sample-group) that define what species belong to a sample group. Can also define live or dead. For [FixCNT](#fixcnt) cruise method also defines range and intervals of size classes use for each species. 

### Systematic Sampling
A method of sampling where one sample is guaranteed to occur once over a given frequency. This is the sampling method used for all [plot based cruise methods](./List-Of-Cruising-Methods#plot-based-cruising-methods) that use a sampling frequency. This sampling method is also an option for [STR](#str), where it may be a better option when expected number of samples is low.

## T
### Tally Population
Represents the level at which the cruiser will sample trees using their data recorder. Whether they chose to tally by species or by sample group, which is selected on the [Sample Group](#sample-group) record. Each tally button in FScruiser equates to a tally population. 

### TIM 
Timber Information Manager. A server based application that stores design information and calculated data from completed timber cruises. 

### Tree Default Value
Set of default values that are applied to tree records for fields where values weren't/can't be measured during cruising. Tree default values are applied based on [Species Code](#species-code) and/or [Product Code](#product-code) of a given tree. Although a single tree default value can be defined to apply to any or all species/products.

## U
### UOM 
Unit of Measure. Editable in the Cruise page. Although, when using the [FixCNT](#fixcnt) cruise method a UOM of '04' will be applied at the Sample Group level. 

### Upper Stem Height
Tree Field. Also known as [Reference Height](#reference-height) and [479 Height](#479-height)


## V
### Volume Equation Number
A Volume Equation Number is a 10 character, alpha numeric code which identifies a specific mathematical model to calculate the volume of a specific species and can be specific to a geographic region/area. 
 - first character: geographic code. Typically indicates region , but in the case of `I` or `F` can indicate model. 
 - second and third character: sub-regional code. Typically forest number, or `00` for region wide. 
 - fourth, fifth and sixth characters: define model
 - seventh character: defines western vs eastern U.S. (W, E)
 - eight, ninth and tenth characters: define species using FIA code

When volume equation number begins with `NVB` the format is slightly different and adds an optional 11th character
 - NVB : first three characters
 - fourth to seventh characters: EcoRegion division code
 - eight to tenth characters: FIA code
 - optional 11th character: `P` indicating plantation

## Y
### Yield Component
Stratum Field: two character code with four possible values: 
 - `CL` Chargeable Live
 - `CD` Chargeable Dead
 - `NL` Non-Chargeable Live
 - `ND` Non-Chargeable Dead





