Welcome to the Main2 script wiki!

This wiki page is used to help the user understand how the main function of this code works by going through groups of lines and explaining what happens. The words that are seen to be bolded are different variables used within the code and will be defined at the bottom of the page.  

Line 6-8: clears the workspace and command window

Line 9-11: lets user open the folder with the .csv files they want to use and select the Master Demographic Excel Sheet with all of the insert demographic information

Line 13-17: Opens up the folder and assigns all the .csv files to their Bio ID#, which is considered their name (variables **names**). The variable **dat** 

Line 19-20: Takes the data in the Master Demographic Excel Sheet and splits the data into **num**, **txt** and **raw** variables that will be called on later in the code.

Line 21-23: This for loop runs for all the ____ in **raw**. This turns raw into a string that can later on be manipulated. 

Line 24: The variable **v** is defined by this specific matrix and will be used to set the axis parameters for plotting.

Line 26-214: For loop that runs through each of the inserts
    
    28-32: calls the .csv file, reads the data and sorts the data by column
    
    34-35: takes the z coordinates  (3rd column of the .csv) that are less than 5 and creates a new data set 
           (**datasort**) with those points 
           (thresholding)
    
    37-50: plots a deviation map of the top surface of the insert (using the points in ****datasort****) with a colormap 
           of the deviation(line 34). The rest of 
           the lines are about making the figure "look pretty". 
    
    51-53: creates a new **datasort** by keeping the x coordinates that fall between -6.8 and 6.8  
    
    56-66:
    
    67-91: based off **raw** and using if else statements, determines what insert type, size of insert, size of femoral 
           component, left or right side and the length of implantation (LOI) are. 
    
    94-97: Declares a variable for the data from the .csv (**x**,**y**,**dev**)

    99-102: Changes data set to be centered around the origin of the insert

    104-118: Based off the new points, the points are associated with the left and right side

    120: Opens the folder to access two functions used in this script, cropdata2new and TKA_Area

    121-125: Using flag variable to call the points on the left side, these points run through the two functions to get 
             outputs listed in the functions (outputs will be described in the wiki for cropdata2new and TKA_Area)
    
    126-136: Repeats the same thing for the points on the right side.

    138-155: Plots the entire deviation map of the original isolated surface and saves to the folder

    158-165: Creates new thresholded data set for **x** **y** and **dev** by only keeping the points the points that are 
             less than -0.08. These new variables are **xnew** **ynew** and **devnew**

    166-168: If there are less than 10 x coordinates in the thresholded **xnew**, then use the original **xnew**

    169-171: Declares the minimum deviation from **devnew** and the x and y coordinates of this point

    172-190: Plots the thresholded points for the left and right articular surfaces with the LOI as the title

    193-212: Tells the user what each column in the output excel file is by the name of the variables(described in 
             cropdata2new and TKA_Area)

Line 215: Writes an excel sheet with all of the data outputs created in this code

Variables:

**names** = Bio ID # for each insert being tested

**dat**= used for the output into an excel file; this will have 21 columns defined in the end of Main2 and have as may rows as # of inserts being tested

**v** = predetermined axis parameters 

**num**= Bio ID #s from the Master Demographic Excel

**txt**= The headers for the columns in the Master Demographic Excel

**raw**= The information for all of the inserts in the Master Demographic Excel

**datasort** = the data set that includes the x y z components of the pristine model and deviations of the each point in the insert

**x** = x coordinates for all the points of the insert

**y** = y coordinates for all the points of the insert

**dev** = deviations of all the points of the insert

**xnew** = x coordinates of the points that passed the threshold

**ynew** = y coordinates of the points that passed the threshold

**devnew** = deviations of the points that passed the threshold


