Welcome to the Upsizing-Knee-Deviation-Area wiki!

The main focus of this code is to analyze the deviations between the pristine and retrieval models of a tibial insert. This idea contributes to the on going project, "The Effects of Differential Sizing of Femoral and Tibial Components in Total Knee Arthroplasty". Differential Sizing is when a femoral component and a tibial insert of two different sizes are used for a total knee replacement. Since this process pushes the contact between the two components toward the edges, this can cause edgeloading, which creates a new stress concentration that is closer to the edges of the insert rather than in the middle of the articular surface.

Two years ago, a summer student, Thu, created a code that analyzed the deviation of the entire surface of the insert, cut out the left and right articular surfaces, and found the deviation area of each side using a complex algorithm with the outcome measures of normalized area of deviation and weighted center of pressure. Since this algorithm is very involved, this is wiki page is used to explain the exact functions of the code created by Thu, which are split in 3 scripts: 
 - Main2 (the main function that the user will run) 
 - cropdata2new (function called during Main2 to crop the articular surfaces)
 - TKA_Area (function called during Main2 to calculate the deviation area)

Each script has a page explaining how the various functions within them that work to create the results the user would see. Hopefully this can help!