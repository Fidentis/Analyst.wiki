## FIDENTIS Changelog

### v. 13.2_13b (18th October 2017)
**New Functionality**

* User can now change the number of the depth maps used in 2D to 3D module
* Added option to load default landmark definition
* Added option to import/export landmark description
* Visual export result option now offers a dialog window allowing to change the export resolution
* Procrustes Analysis visualization now shows all landmarks used in the analysis
* Added option to visualize local differences in N:N module

**Bug fixes**

* Fixed bug in 2D to 3D landmark export. Landmarks should now load correctly
* Fixed bug where some landmark descriptions weren't saved when new landmark description was added
* Models now stay centered in the window after visual result export
* Models are now centered for cross-cut visualization if they weren't registered in FIDENTIS beforehand 
* Models don't loose texture after analysis
* Typos fixed 

**Notes**

* When attempting to close Landmark Description window, software now warns the user, if the changes performed in the window weren't saved. Similarly, the software warns users if they try to export landmark description, but changed weren't saved yet
* Vector visualization was removed from the programme
* Landmark visualization after the Procrustes Analysis now works even when some of the previously required landmarks are missing

***
### v. 13.2_12b (3rd July 2017) 

**New Functionality**

* Transparency settings in Fog visualization can now be adjusted numerically, not only through slider
* Auxiliary results in Surface Comparison mode now contain magnifying glass
* Visualizations in 1:N module are now recomputed automatically when the visualization is changed, not when Recompute button is pressed
* Cross-cut visualization now exports both screens

**Bug fixes**

* Small bug fixes in the visualization code
* Register button now appears active after landmarks are exported in the 2D to 3D module
* Fixed error where landmarks imported from the 2D to 3D module couldn't be used for the analysis
* Relative/absolute values now show properly when tabs are switched
* Fixed error with model ordering in auxiliary results
* Fixed error with visualization when switching displayed model in 1:N and N:N modules
* Procrustes Analysis Visual Result Export doesn't show error anymore
* Fixed size of landmarks after registration with scaling
* Register button in the Landmark Registration now updates properly
* Registered models now show correctly when clicked on in the project tree
* Landmarks don't show behind the model when different model is selected to be displayed
* Different small bugs fixed in the area selection
* Different small bugs fixed in the Cross-cut visualization
* Different small bugs fixed in the open/save project code
* Optimized code to run faster and more efficiently

**Notes**

* Average model is now saved with the project in N:N module
* Temporary files from previous runs of the software are now deleted when the software is started 

***
### v. 1.32_10b (15th May 2017)

**New Functionality**

* Smoothing added to 2D to 3D module
* Landmarks can be loaded to 2D to 3D module in any landmark format supported by FIDENTIS
* Landmarks can be exported from 2D to 3D module
* Added option to import landmarks into the 2D to 3D module

**Bug fixes**

* Fixed errors with texture rendering
* Fixed camera error when landmark registration using scaling was used (1:1 module)

**Notes**

* CSV format, previously used in 2D to 3D module is no longer supported

***
### v. 1.32_09b (11th April 2017)


**New Functionality**

* Added option to scale window in 2D to 3D module
* Landmarks are now indexed from 1, not 0

**Bug fixes**

* Models are now rendered when texture rendering is turned on
* Fixed error when Continue Comparison checkbox wasn't working correctly in N:N mode
* Fixed error with result recomputing of the numerical results in 1:N and N:N mode
* Name of the main model now shows properly in 1:N project tree
* Landmarks are now exported even if no format was specified (as .fp)
* "Undefined" landmark was given ID 0 and is considered erroneous/missing value 
* Algorithms in Surface Comparison were changed to use less memory
* Scale checkbox was removed from Comparison Configuration tab in 1:1
* Fixed errors causing wrong alignment when using landmarks
* Fixed errors causing wrong scaling when using landmarks
* RAN_L and RAN_R were removed from the list of the default landmarks
* Minor fixed to lower the memory usage
* Minor fixed to increase the algorithm speed 

**Notes**

* (Known bug) Texture rendering currently doesn't work correctly in all module

***
### v. 1.32_08b (15th November 2016)

**New Functionality**

* Landmarks can now be set to active/inactive (click on Edit button and then right-click on specific landmark) in comparison and 2D to 3D module
* 2D to 3D module now uses more than one depth map. The depth map is picked based on the gender and the age criteria
* Export landmarks button is now active/inactive based on the number of the landmarks loaded (at least 1 required)
* Add, Remove, and Edit functionality added to 1:N and N:N modules
* Register button is active/inactive based on the number of the loaded landmarks (at least 3 landmarks are required for each model)
* Added a window (shows after right-click in Edit mode for landmarks), where user can change Landmark ID, make the landmark active/inactive, and get the landmark description 

**Bug fixes**

* Increased the speed of the ICP algorithm
* Fixed error where wrong configuration was shown in N:N mode when displayed model was switched
* Only of of the Add, Edit, and Remove buttons are now active at the same time
* Fixed error where landmark description didn't show properly
* Landmark Information window now disappears when user clicks away from the model
* Increased the speed of the model rendering, GUI is now responsive even when larger number of the models is loaded
* In any give moment, only 2 models are loaded during the N:N Surface Comparison
* Increased speed of the Kd-Tree creation
* Fixed error where the last registration in N:N Surface Comparison algorithm didn't use undersampling
* Minor fixed to lower the memory usage

**Notes**

* Landmark registration doesn't need to be valid, despite the fact that the Register button is valid. In this case, the user is shown a dialog window, stating there are not enough corresponding landmarks. The user is given an option to continue further without registration

***
### v. 1.32_07b (13th October 2016)

**New Functionality**

* Added option to add, and remove the landmarks
* Extended option to edit the landmarks
* Landmarks are now recognized based on their ID, not their name
* Added option to add new definitions of the landmarks, and to edit existing definitions 

**Notes**

* Option to add, and remove landmarks is currently only available in 1:1 mode

***
### v. 1.32_06b (26th September 2016)

**New Functionality**

* After returning from the Comparison Configuration tab to the Registration Configuration tab in N:N module, Average Face shows exactly which face was used during ICP
* Values of the Overlay visualization are reset when returning from the Comparison Results tab to Comparison Configuration tab in 1:1 module
* The user is prompted to add the models manually, if they couldn't be found, when opening the project
* Magnifying glasses added to the N:N numerical results visualization
* Final average face is only computed once in N:N module, it is recomputed only when new models were added, or the registration was performed anew

**Bug fixes**

* Small fixed to speed up GUI
* Vector visualization now show the measured length correctly, when cylinder length is set to 1
* Fixed error that occurred during landmark detection, when material was present, but the texture wasn't
* Software now works properly, even if OpenCV library is not loaded correctly
* Fixed visualization error for landmarks in 1:1 module
* Deleted invalid buttons from Procrustes Analysis visualization
* Fixes to Open/Save project code
* Only models immediately used for the registration are loaded in the memory in landmark registration

**Notes**

* (Known bug) Visual results export when Vector visualization is picked is currently not working
* FIDENTIS currently only packs OpenCV texture for 64b Windows and Mac OSx, if the library isn't found, landmark detection is only performed on the point cloud

***
### v. 1.32_05b (6th June 2016)

**New Functionality**

* Added option to complement the landmark detection algorithm with the texture information
* Progress bar is now shown when the temporary files are being deleted

**Bug fixes**

* Increased responsiveness of the GUI
* Several errors fixed for Fog, and Overlay visualizations

**Notes**

* If the model doesn't contain a texture, landmark detection algorithm is only performed on the point cloud

***
### v. 1.32_04b (16th May 2016)

**Bug fixes**

* Fixed error where computation slowed down during the curvature comparison
* Decreased the memory usage of the curvature computation

***
### v. 1.32_03b (5th May 2016)

**New Functionality**

* Added option to adjust the lower, and upper thresholds for the histogram in the Comparison Result tab
* Result Recomputing now works with the chosen lower, and upper thresholds
* Landmark export added to all Registration Configuration tabs
* Numerical results now show used lower, and upper thresholds
* Landmarks for 2D to 3D module can now be added manually, as well as loaded from a file 

**Bug fixes**

* Fixed error where software tried to close, if the model wasn't successfully loaded
* 1:1 visualization now shows on the primary model
* Smaller fixes to 1:1 landmark registration visualization

***
### v. 1.32_02b (7th May 2016)

**New Functionality**
**Bug fixes**
**Notes**