Welcome to the Main2 script wiki!

This wiki page is used to help the user understand how the main function of this code works by going through groups of lines and explaining what happens. The words that are seen to be bolded are different variables used within the code and will be defined at the bottom of the page.  

Line 1-3: clears the workspace and command window

Line 4-6: lets user open the folder with the .csv files they want to use and select the Master Demographic Excel Sheet with all of the insert demographic information

Line 8-12: Opens up the folder and assigns all the .csv files to their Bio ID#, which is considered their name (variables **names**). The variable **dat** 

Line 14-15: Takes the data in the Master Demographic Excel Sheet and splits the data into **num**, **txt** and **raw** variables that will be called on later in the code.

Line 16-18: This for loop runs for all the ____ in **raw**. This turns raw into a string that can later on be manipulated. 

Line 19: The variable **v** is defined by this specific matrix and will be used to set the axis parameters for plotting.

Line 21-209: For loop that runs through each of the inserts
    
    23-27: calls the .csv file, reads the data and sorts the data by column
    
    29-30: takes the z coordinates  (3rd column of the .csv) that are less than 5 and creates a new data set 
           (**datasort**) with those points 
           (thresholding)
    
    32-46: plots a deviation map of the top surface of the insert (using the points in ****datasort****) with a colormap 
           of the deviation(line 34). The rest of 
           the lines are about making the figure "look pretty". 
    
    46-48: creates a new **datasort** by keeping the x coordinates that fall between -6.8 and 6.8  
    
    53-61:
    
    63-86: based off **raw** and using if else statements, determines what insert type, size of insert, size of femoral 
           component, left or right side and the length of implantation (LOI) are. 
    
    89-92: 

Variables:

**names** = Bio ID # for each insert being tested

**dat**= used for the output into an excel file; this will have 21 columns defined in the end of Main2 and have as may rows as # of inserts being tested

**v** = predetermined axis parameters 

num

txt

raw

**datasort** = the data set that includes the x y z components of the pristine model and deviations of the each point in the insert


