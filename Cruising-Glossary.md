# 0-9
### 100  
Cruise Method: [100 Percent](./List-Of-Cruising-Methods#100-percent-cruise-100)

### 3P 
Cruise Method: [Probability Proportional to Prediction](./List-Of-Cruising-Methods#probability-proportional-to-prediction-3p)

### 3PPNT 
Cruise Method: [Point Sampling using Probability Proportional to Prediction](./List-Of-Cruising-Methods#plot-based-cruising-methods)

# B
### Blocked Sampling 
A method of sampling trees where samples are distributed in blocks. Typically `frequency x 10 = block size`. This method balances a guaranteed number of samples with hard to predict sampling. This is the default for [STR](#str) cruise method.

### BAF 
Stratum Field: Basal Area Factor

# C
### Child Record  
A record that is one of many belonging to another record. i.e. trees with in a plot, plots with in a cutting unit. 

### Clicker Tallying
Method of sampling trees using a hand clicker. With this sampling method, the user rather than the cruising application determines when a sample should be taken.

### Contract Species


### Cutting Unit 
Area of timber designated for harvest

# D
### DBH 
Tree Field: Diameter at breast Height

# F
### F3P 
Cruise Method: [Fixed Area Plot with 3P Subsampling](./List-Of-Cruising-Methods#plot-based-cruising-methods)

### FCM
Cruise Method: [Fixed Count/Measure](./List-Of-Cruising-Methods#plot-based-cruising-methods)

### FIA Code
2 - 4 digit numeric code used to represent a single or family of tree species.
Used used by Cruise Processing to link species with volume equations. Can be edited in NatCruise Species Page.

### FIX
Cruise Method: [Fixed Plot](./List-Of-Cruising-Methods#plot-based-cruising-methods)

### FIXCNT 
Cruise Method: [Fixed Count Plot Method](./List-Of-Cruising-Methods#plot-based-cruising-methods)

### FMSC 
Forest Management Service Center

### FPS 
Stratum Field: Fixed Plot Size.

# I
### Insurance Tree


### Insurance Frequency 

# K
### KZ
Sample Group Field: Indicates the Sampling Rate in a 3P cruise. It is the estimated stratum volume divided by the desired number of sample trees. See section 36.3--4 in the [Cruising Handbook](https://www.fs.usda.gov/im/directives/fsh/2409.12/2409.12_35.6-38.3.pdf)

### KPI
Estimated volume or value given to an individual tree by the cruiser during a 3P cruise.

# N
### NatCruise
National Cruise Systems

### Null Plot
Is a plot that is established during a cruise that does not contain any trees.

# P
### P3P
Cruise Method: [Point Sampling with 3P Subsampling](./List-Of-Cruising-Methods#plot-based-cruising-methods)

### PCM 
Cruise Method: [Point Count/Measure](./List-Of-Cruising-Methods#plot-based-cruising-methods)

### Plot 
Area selected that can be used to survey and expanded to estimate the entire population.

### PNT 
Cruise Method: [Point Sampling](./List-Of-Cruising-Methods#plot-based-cruising-methods)

### PCM 
Cruise Method: [Point Count/Measure](./List-Of-Cruising-Methods#plot-based-cruising-methods)

# S

### S3P 
Cruise Method: [Sample Tree with 3P](./List-Of-Cruising-Methods#tree-based-cruising-methods)

### Sample Group
Part of the Stratum Design. This is where most options that determine rate of sampling are defined. 

### Species Code
Code used to identify a species or class of species being cruised.

### STR 
Cruise Method: [Single trees are sampled with equal probability of selection](./List-Of-Cruising-Methods#sample-tree-with-complete-tally-str)

### Stratum 
A subdivision of a forest based on the group of trees with the same species, composition, age, height, etc.

### Subpopulation 
A subset of the total population, under a sample group, that define what species belong to a sample group.

### Systematic Sampling
A method of sampling where one sample is guaranteed to occur once over a given frequency. This is the sampling method used for all [plot based cruise methods](./List-Of-Cruising-Methods#plot-based-cruising-methods) that use a sampling frequency. This sampling method is also an option for [STR](#str), where it may be a better option when expected number of samples is low.

# T
### TIM 
Timber Information Manager

### Tree Default Value
Set of default values that can be applied to tree records based on Species/Product codes.

# U
### UOM 
Unit of Measure. Editable in the Cruise page. Although, when using the [FixCNT](#fixcnt) cruise method a UOM of '04' will be applied at the Sample Group level. 

## V
### Volume Equation Number
A Volume Equation Number is a 10 character, alpha numeric code which identifies a specific mathemeatical model to calculate the volume of a specific species and can be specific to a geographic region/area. 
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





