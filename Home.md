# Overview #

A model for salmon population dynamics has been coded in the R programming language.  Provides an analytical framework for habitat action effectiveness monitoring.

The model implements the Beverton-Holt spawner-recruit salmon population dynamics model (Beverton and Holt 1957).  Inputs describing one or more sites within a watershed, survival estimates by life stage, etc., are user specified model inputs, as are measures of uncertainty in parameter estimates, and estimates of natural parameter spatial, temporal, and pure variability.  Initial salmonid populations, by life stage, are also user specified.  The model calculates fish populations by life stage over for each subsequent year up to a user specified number of years.  Hatchery fish introductions into a watershed, and parameters describing the relative robustness and fecundity of hatchery fish and their descendants, can also be user specified.

Included in the model is the option for user specified levels of stochasticity, applied at various levels.  This stochasticity serves two functions: 1) estimation of uncertainty of model results stemming from uncertainty of input parameters; and 2) estimation of temporal, spatial, and pure variability in the results stemming from temporal, spatial, and pure variability in the input parameters.  Stochasticity at all levels is user specified, and structured so as to give rise to natural correlations among input parameters.  These correlation structures enable a stochastic model much more reflective of natural processes than could be achieved by assuming independence across all parameters.  

Also included in the model is the ability to include time based trends and/or step function changes for all user specified parameters.  Such changes may reflect, for example, changes in watershed management that lead to gradual increases in forested lands within a watershed, or discrete changes, such as a change in dam management, leading to a step function shift in seasonal water flows.   

Multiple sites may be modeled simultaneously.  “Sites”, in this model, refer to a user-defined spatial scale over which the user wishes to define the input parameters.  A site may be a reach within a tributary, a tributary within a watershed, a watershed within a subbasin, etc. The advantages of concurrent modeling of multiple sites, as opposed to modeling one site at a time, are two-fold:  First, sites within a watershed are likely not independent; a low water year for a single site is likely a low water year for all sites within a watershed; this model can account for such correlations.   Secondly, modeling multiple sites concurrently allows for inclusion of cross-site migration, where fish at various life stages have some user specified non-zero probability of migrating to a different site within a watershed.  In addition, modeling multiple sites concurrently allows summarization of results at whatever spatial level he or she chooses, after the completion of the simulation (i.e. results may be summarized by site, stream, river, watershed, etc).

The model has been structured such that it is flexible enough to handle different species of salmonids (though they cannot be modeled simultaneously).  This includes steelhead, which are generally more complex than other salmonid species, as far as modeling the transitions from one life stage to the next.  


## Using the CHaMP/ISEMP Life Cycle Model ##
Running the CHaMP/ISEMP life cycle model requires filling out a series of input files describing capacities by life stage, density independent survival by life stage, site-site migration, as well as a large number of other input parameters.  Full instructions are provided in the file "Watershed Model User's Guide", and example input files to be used as templates are included in the controlled files available with the source code.

Note that methods for estimating input parameters are not included here.

## Files Included ##
### Documentation ###
* Watershed Model User's Guide.docx:  This file provides instructions for using the Watershed life cycle model, as well as complete descriptions of the calculations and stochastic processes modeled.
* Watershed Model Introduction.docx:  This is quick introduction to the program, describing the input files and system requirements for running the life cycle model.

### R Code ###
* Watershed.R: This is the main scripts that the user uses to run the watershed model.  All other functions are called from this script.  This is the only script the user needs to open when running the model.
* Watershed_ReadData.R: This script contains functions used to read the input files.
* Watershed_MonteCarlo.R:  This scripts contains functions to select parameter values from random distributions as specified in the input files.  These parameter values may be temporally and spatially correlated as specified in the input files.  
* Watershed_BevHolt.R  This scripts contains the main Beverton-Holt equations and related calculations to estimate population dynamics for the given set of user defined inputs.  This is the main engine of the program.
* Watershed_PostProcessing.R: This script generates plots and output .csv files of the results.



### Input File Examples / Templates  ###
A series of inputs files for a simple model are included as examples / templates.  These are specific to the Middle Fork John Day, but could be easily modified and re-named for other watersheds.  It is not advised for users to start from scratch, but rather to modify existing input files, as the cell locations must remain exactly the same for all simulations.  

Note: The file "Watershed_Header_File.csv" is required to have that name.  All other file names may be user defined, but must be listed in the file "Watershed_Header_File.csv".

* Watershed_Header_File.csv: Contains basic run information including the number of sites being modeled, the number of time steps to run, the stochastic elements to include in the model, and the names of additional input files to be read.
* MiddleFork_JohnDay_Inits.csv: Contains initial population numbers, by life stage, to begin the simulation. It is not critical that the true values are known, but rather this file must at least provide some initial non-zero values and the program can be run until a steady state population is reached.
* MiddleFork_JohnDay_Inputs_base.csv: Site level survival, capacity, movement probabilities, etc., inputs specific to a single sub-population within the watershed being modeled.
* Cross_Site_Migration_T1.csv: Specification of location-location movement percentages within a watershed.  Note this doesn't describe normal movement (smolting, spawing), but rather migration from location to location within juvenile life stages, or straying away from the natal location while spawning.


# 2017 Updates #
Many updates to the ISEMP life cycle model occurred in 2017, including some drastic simplification of the code, some of which was visible to users, and some not.  In addition, various user requested changes and additions were completed.  Source code and a complete user’s guide, as well as example input files, are available via github at:  

## 1.	Model Simplification ##

##Simplification of data structures##
Over time, many of the internal data structures in the code developed into complex, often redundant data structures as the requirements of the model continued to change and evolve and generally become more complex.  In 2017 we radically restructured the data structures in order to meet the wider objectives with a more streamlined code.  This not only allows the code to run a bit faster, but more importantly makes it drastically easier to support and modify the code moving forward.  Many of the additional changes below benefited from the simplified and improved data strcture.

## Reduction in Plus-One Stages from 10 to 5 ##

No users had any need to allow for plus-one steelhead to remain as plus ones for more than five years, so we reduced the plus one range to 0 to 5.  This allowed for the elimination of several rows from the input file, and decreased time required to run the code.  See section 8.2.6, “One Plus Inputs”, of the life cycle model user’s guide.

## Reduction in Adult Ocean Years from 10 to 6 ##

No users had any need to allow for adult fish more than five years old, so we reduced the adult age range to 0 to 5.  This also allowed for the elimination of several rows from the input file, and decreased time required to run the code.  See section 8.2.7, of the life cycle models user’s guide.

## Simplification of wild-hatchery interaction model ##

Previously we tracked not only wild and hatchery fish, but two additional generations of wild-hatchery fish interactions, which involved specifying fecundity and relative survival inputs for 11 difference genetic subtypes.  We have reduced this down to only two genetic subtypes:  hatchery or wild.  Any fish emerging from a spawning ground is now considered a wild fish, regardless of whether its parents were wild or hatchery born.

## 2.	Harvest Model Updates ##
The harvest model available to the users was expanded to allow for more complex, more realistic management scenarios.  Previously the user could only input a fixed percentage harvest for each of wild and hatchery fish.  Now the user can allow for a fixed number of fish to pass before harvest begins, then specify a starting harvest rate, and gradually allow that harvest rate to ramp up to a maximum harvest rate.  The min and max harvest rates occur upon meeting user specified escapement targets.  See section 4.10 of the life cycle model user’s guide.  The user must specify four terms for both hatchery and wild fish.

•	Min_Spawn:  The minimum number of spawners allowed passage before any harvest rate is specified.  Can be zero for hatchery fish.
•	Min_Harvest_Rate: The minimum harvest rate specified once the minimum number of fish is allowed to pass
•	Max_Harvest_Rate:  The maximum harvest rate specified assuming plenty of fish
•	Rate:  Specifying how the rate changes from Min_Harvest_Rate_h to Max_Harvest_Rate_h versus pre-fishery escapement

The true harvest rate is then calculated as follows.
1.	Harvest_Rate_after_min = Min_Harvest_Rate + 
(Max_Harvest_Rate-Min_Harvest_Rate)* 
(1-exp((-1*(Escapement-Min_Spawn))*Rate_p))
2.	Harvest = Harvest_Rate_after_min * (Escapement - Min_Spawn)
3.   Harvest_Rate = Harvest / Escapement

## 3.	Run reconstruction ##

This is described fully in section 5 of the watershed life cycle model user’s guide.  The ISEMP Watershed Model tracks spawners and recruits for each year, to be output and/or plotted by an external function.  This code is has no effect on the working of the model, but rather merely enables generation of Productivity vs Abundance Plots (Section 10.2 of the life cycle mode user’s guide).  The major change to the code was to augment data structures such that was can reconstruct individual brood years after spawning occurs, where spawning may be spread out over multiple years.


#  4.	Chinook Sub-Yearlings ##

Chinook may now smolt as sub-yearlings (i.e. in the fall) or they may, as in previous versions of the code, smolt as yearlings.  Users now specify a survival term for both sub-yearlings and yearlings, as well as a proportion of the fish that smolt as sub-yearlings.  The fraction of sub-yearlings is specified independently for males and females.  See section 8.2.5 of the user’s guide for full detals.


## 5.	Density-independent survival entering mainstem. ##

A density independent survival term has been added for fish entering the mainstem.  This could be set to 1 if the user doesn’t wish for a culling of the population at this stage, which is equivalent to the prior model.  This survival term could be used, for example, to account for pinniped mortality entering the mainstem.  See section 4.10 of the user’s guide.

## 6.	Post-harvest density-independent survival ##

Similarly, a density independent survival term has been added for fish post - harvest.  This could be set to 1 if the user doesn’t wish for a culling of the population at this stage, which is equivalent to the prior model.  This survival term could be used to account for mortality between the harvest stage and the spawning grounds.  See section 4.10 of the user’s guide.

## 7.	Mating Pair Functions ##

We have made adjustments to the way in which steelhead and resident rainbow interbreed.  Previously, there was no interbreeding between the two groups.  Now, steelhead will preferentially breed with steelhead, and resident rainbows will preferentially breed with resident rainbows; but, if there are extra male in one group, and insufficient males in the other groups to completely fertilize female spawners, then males can fertilize females from the other group.  See the user’s guide section 8.2.13 for full details.  The basic algorithm, provided by Haley Ohm, is as follows.

First, we calculate the number of mating pairs that should be used in the Beverton-Holt equation
for spawners.  Assumptions are

•	All mating combinations are possible (steelhead males and females x rainbow trout males and females).
•	Each phenotype prefers to mate with its own phenotype.
•	The number of mating pairs is an adjusted minimum of males or females.
•	Both male phenotypes can spawn multiple times. The multiple for male spawning is user specified for both steelhead (anadromous) and resident rainbow. This is independent of the female phenotype they are spawning with.
•	Steelhead and rainbow trout females are different sizes, so a rainbow trout male cannot fully fertilize a steelhead female,but a steelhead male can fertilize many females. 
•	what these values are, so for now lets call them λi.
•	Steelhead females preferentially mate with steelhead males, then will mate with rainbow trout males once all of the steelhead males are `gone' (i.e., spawned out).
•	Rainbow trout females preferentially mate with rainbow trout males, then will mate with steelhead males once all of the rainbow trout males are `gone' (i.e., spawned out).

## 8.	Outputs for Spawners by sex, age, anadromous vs resident, wild vs hatchery ##

In support of the updated mating pairs functionality, we have modified the output file that gives spawners counts.  We now output spawners for all combinations of sex, age, steelhead (anadromous) vs resident, and wild versus hatchery.  See section 10.1.3 of the user’s guide for details.

## 9.	TBD: Updated hatchery management algorithm ##

Planned for early 2018 is an updated hatchery management algorithm.  In previous versions of the model, the user could simply add a specified number of smolts to each year’s population.  The updated algorithm will allow for management based on each years wild and hatchery returns and PNI objectives.  It will also results in a fraction of wild spawners being removed for hatchery augmentation.

