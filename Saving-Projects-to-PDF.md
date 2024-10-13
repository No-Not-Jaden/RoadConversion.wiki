This guide shows how to save projects with multiple pages using the Print Organizer tool.
# [1] Draw rectangles around each page to be printed
There are multiple ways to do this, but I prefer to use the rectangle tool to draw a rectangle slightly bigger than what I want on a page. Whatever is inside this shape will be added to the page. Leaving some space between the edges makes it look better.

![Print Segment](https://github.com/No-Not-Jaden/RoadConversion/assets/62413473/7c74101c-9e27-4c34-8e45-fb3e4d1d700d)

Next, create a level to add to this rectangle. In this example, I'm using the `Print Segment` level. Assign a basic color, weight and style. I'm using 1, 0, 0 in that order. (We will need these later)

Now that we have a template, the rectangle can be copied over to the other parts that you want to print. For an easy way to align them: select the rectangle with element selection and activate the copy tool. This will allow you to select a position within your page as the origin of the copy. Because all of my pages have the same frame, I select the corner of the frame, and when I'm pasting the rectangle on other pages, I select the same corner. That way everything is centered the same on the page.

# [2] Create a Print Style
Open the print styles tool. If you already have created a print style before, you can import it with File>Import and click save. Otherwise create a new print style. There are many options you can play around with, but these are the important ones:
* `Main> Print area:` Fence

![Main Print Style](https://github.com/No-Not-Jaden/RoadConversion/assets/62413473/5feb8c68-8182-48c8-91af-3e9511775868)

* `Fence> Define from shape...` In the menu that pops up, add your level, color, weight, and style for the rectangle. Also make sure that "Create one print definition for each matching shape" is selected.

![Define From Shape](https://github.com/No-Not-Jaden/RoadConversion/assets/62413473/38eadd75-a85b-4361-b586-5aa4ccc3c85d)

* `Levels>+` Add a new level for the rectangle and select it to be Off

When you are done, hit save in the top left. If you want to use this same print style in future projects, select `File>Export XML`. You can import the saved file next time instead of doing this step.

# [3] Create Pages
Open the Print Organizer tool and select `File>Add Files to Set`. In the newly opened window, select "Add" and find the DGN file you want to print with. Next, select the print style you just created and hit "OK". You should see all of your pages appear in the Print Organizer window. Preview them by selecting the magnifying glass.

# [4] Printing
Select the folder above all of your pages in Print Organizer. Then select the print option. You may have to set up the Printer Driver Configuration. I'm using the default Bently PDF printer driver that was located in `C:\Program Files\Bentley\MicroStation 2023\MicroStation\Default\pltcfg\pdf.pltcfg`

Name your file with the destination window and click "OK" to create your PDF.

# Troubleshooting
The cause of most problems is the print style being difficult. 
## Pages Not Showing Up in Print Organizer
Try using a different view in your print style
## Contents Are Not Sized Correctly
Try changing your units and size in the print style layout or change your paper size
## Loss of Detail
Try changing your paper size to be bigger