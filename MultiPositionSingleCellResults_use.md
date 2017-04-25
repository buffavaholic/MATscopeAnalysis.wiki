# MultiPositionSingleCellResults use guide

Here we will describe some of the most important methods to use the **MultiPositionSingleCellResults** class, which will be abbreviated as **mpscResults** in the descriptions.

## Initializing or opening an existing mpscResults class

Create a results variable by calling the *MultiPositionSingleCellResults* with the only input being the path to the location of the Results you wish to open or where the results will be saved.

```Matlab
%% Key user input - the path where the images are
pth='D:\jDoe\Neural_cAMP\Dendrite_ICUE_170110\dish1'; 


%% Init R
R = MultiPositionSingleCellResults(pth); 
```




