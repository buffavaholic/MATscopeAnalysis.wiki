# MATscope Analysis Add-on

Welcome to the MATscopeAnalysis wiki!

This repository contains MATLAB classes and functions that can be used to analyze microscopy images acquired using the [MATscope library](https://github.com/buffavaholic/MATscope).
Therefore, you will need both the [MATscope library](https://github.com/buffavaholic/MATscope) and the [MATscopeAnalysis](https://github.com/buffavaholic/MATscopeAnalysis) files to analyze images images with these methods.

## Setup

Requirements:
* MATLAB v2015a or later
* [MATscope library](https://github.com/buffavaholic/MATscope)
* [MATscopeAnalysis files](https://github.com/buffavaholic/MATscopeAnalysis)

To use the MATscopeAnalysis methods you need to have both the [MATscope library](https://github.com/buffavaholic/MATscope) and the [MATscopeAnalysis files](https://github.com/buffavaholic/MATscopeAnalysis) added to the [ MATLAB search path](https://www.mathworks.com/help/matlab/matlab_env/add-remove-or-reorder-folders-on-the-search-path.html). 

## Analysis Classes

The classes and sub-classes used to analyze images and store image analysis results:

* Results - A MATLAB class for storing results of image analysis.
	* MultiPositionResults - Sub-class of Results containing methods for storing the results of multiposition image analysis.
		* MultiPosotionSingleCellResults - A Sub-class of MultiPositionResults for storing the results from single cell image analysis derived from a multiposition image set.
* CellLabel - A MATLAB class that stores and processes image segmentation.
* Registration - A MATLAB class to register images.

## Using the MATscopeAnalysis classes

### Results 

Since this MATLAB library was written with the primary goal of studying live-cell responses this documentation will mainly provide information on how to use the features designed for that purpose. 
Therefore, the main class that will be used to store results is **MultiPosotionSingleCellResults** and more detailed information on its use can be found [here](MultiPositionSingleCellResults_use).

### CellLabel

Segmentation (**need to update**)

### Registration

**Add description**

## Using MATscopeAnalysis tools

### Manual Segmentation GUI - **StackROIgui**

Run ```StackROIgui``` from the command line to bring up a GUI for defining and editing manually assigned cell ROIs. 
 
