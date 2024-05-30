## General Settings
The settings for saving a plot, changing the colors, and displaying a plot are the same for all different kinds of plots.     
  
![detective plots plot settings general](https://github.com/christianhermann/detectIVe/assets/89738195/64574868-e820-4e41-84ed-d9ed267ce623)    
The Save Plot box (1) is used to save the plot with a name and a file type of your choosing. The width and height of the plot are given in millimeters. Once the Save Plot button is pressed, the plot will be saved in the current workspace.      
The Colors box sets up the colors for the different plot elements. Colors are given as HTML color codes or hexadecimal codes. Either individually (a) or as text separated by semicolons (b). Different color inputs can be viewed and chosen through the color list (c). The switch (_d_) is used to change between the different color inputs (_a_ & _b_). Hexcodes for different colors can be found on websites such as [htmlcolorcodes](https://htmlcolorcodes.com/).      
Through the _Plot Updates_ (_3_) box the active plot can be either viewed as size reduced preview plot (_e_) in the preview box or in fullsize in a modal window (_f_).
The modal plot window includes the created plot and 3 buttons to make the plot an interactive html plot (_1_), to quicksave the plot in the current workspace (_2_) and to save the plot as .rData file (_3_) for later editing in R. 
![detective modal update plot](https://github.com/christianhermann/detectIVe/assets/89738195/4f5ad8e2-ef94-486a-82da-170a2e008c2d)         
The interactive plot can be used to analyze plots in more detail, by allowing the user to zoom in oder get extra infos when hovering over specific parts of the plot.
![detective modal update Interactive](https://github.com/christianhermann/detectIVe/assets/89738195/0d683862-0986-4d81-980b-cc65e8d5cde6)     
## Boxplots
![detective plots boxplots pvaluesAbsolute](https://github.com/christianhermann/detectIVe/assets/89738195/b5cc7e84-7890-4ec9-a872-b57bcd102b2c)
* Data      
    * Select which series to display as box plots (_1_) and how to label them under the X-axis (_2_).       
    * Choose whether to display the "Before/Bef" boxes (_3_).      
    * Adding spacer boxes (_4_), which can be removed later by editing the graph, can be useful to obtain boxes of the same size when creating     several plots with different number of series.      
    * Select whether outliers should be part of the plot or not (_5_&_6_). 
* Composition
    * Add or remove the error bars from the boxes (_7_).
    * Add or remove the jitter/dots from the boxes (_8_).
    * Add or remove violin plots (_9_).
    * Add or remove the number of observations (_10_).
    * Add or remove the p-values of the selected significance test (_11_).
    * Add or remove the stars corresponding to the p-values of the significance test (_12_).
    * Add or remove the display of the median +- standard deviation (_13_)
* Tests
* Sizes
* P-Values
* Other
## Ratioplots
## Single Traces
## Matrix Traces
## Median Traces
## P-Plot
## Stitched Plots