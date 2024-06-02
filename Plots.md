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
    * Add or remove the display of the median +- standard deviation (_13_).
* Tests
    * Change the statistic test which will be used to test data (_14_).
* Sizes
    * Change the font size of all text elements in the plot (_15_).
    * Change the size of the displayed P-Values relative to the other text elements (_16_).
    * Change the line size (_17_).
    * Change the jitter point size (_18_).
* P-Values
    * Change the placement type (_19_)  either to _Absolute_ (All extra info elements will be at the same height) or to _Relative_ (All extra info elements will be placed above the individual boxes).
    * Change the distance between the top of the boxes and the observation count (_20_).
    * Change the distance between the top/bottom of the boxes and the significance stars (_21_&_22_).
    * Change the distance between the significance stars and the p-values (_23_).
* Other
    * Set the limits of the y-axis (_24_).
    * Set the angle of the x-axis labels (_25_).
    * Set the transparency of the jitter points (_26_).
    * Set the design for the plot. It is recommended to use the theme with the same name as the plot for maximum compability. The analysis themes are giving extra tools such as gridlines (_27_).
    * Set the label of the Y-Axis. Use one of the prewritten templates or use a custom one (_28_).
    * Change the used font (_29_).
    * Use fixed plot dimension (_30_).
## Ratioplots
![detective plots ratioplots preview](https://github.com/christianhermann/detectIVe/assets/89738195/df277e2e-e86d-4c55-90ab-d6b8b908fe6c)
* Settings for ratioplots are identical to boxplots.
## Single Traces
![detective plots single traces legend in plot](https://github.com/christianhermann/detectIVe/assets/89738195/912e6fc6-6426-4d96-90c4-72c192cefcf9)
* Data
    * Select the series (summary sheet) which contains the data to be displayed (_1_).
    * Select the measurements to be displayed (_2_).
    * Select the measurement values to be displayed (_3_).
* Settings
    * Change the legend labels of the selected measurements (_4_).
    * Display the plot as whole or splitted at the reverse potential (_5_).
![detective plots single traces split plot plot](https://github.com/christianhermann/detectIVe/assets/89738195/68f450ed-2cb2-4731-adba-0ad2bb98f9c3)
    * Seperate the legend from the plot and save it as individual file (_8_).
## Matrix Traces
![detective plots matrix traces](https://github.com/christianhermann/detectIVe/assets/89738195/2bf08be2-abaf-4b3f-a1f5-c5c7143d0cf3)
* Settings are identical to previous plots
## Median Traces
![detective plots median traces](https://github.com/christianhermann/detectIVe/assets/89738195/cad466c4-d6a2-4638-a495-dd9bd1f21126)
* Settings
    * Select the way the displayed deviations are calculated (_1_).
    * Select the direction the deviation shadow will be displayed (+ for on top of the line; - for underneath the line) (_2_).
* Other options are identical to previous plots.

## P-Plot
![detective plots pplot](https://github.com/christianhermann/detectIVe/assets/89738195/27a7f440-bc0d-4369-b92b-7ebeef3d8566)
* Settings are identical to previous plots.
## Stitched Plots
### Stitched Plots complete
![detective plots stitched ](https://github.com/christianhermann/detectIVe/assets/89738195/a85df95a-feeb-4556-99eb-a6767a0601bc)
* Data
    * Select the columns which will be displayed (_1_). The arrows indicate the position in the final plot.
* Settings
    * Adding spacer plots(_2_), which can be removed later by editing the graph, can be useful to obtain plots of the same size when creating     several plots with different number of series.    
* All remaining options are identical to previous plots.
### Stitched Plots splitted
![detective plots stitched split ](https://github.com/christianhermann/detectIVe/assets/89738195/23e81add-0e2f-4afb-a44d-ea40c13c63b9)

