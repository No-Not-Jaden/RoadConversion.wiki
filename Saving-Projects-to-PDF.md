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

* `Fence> Define from shape...` In the menu that pops up, add your level, color, weight, and style for the rectangle. If you are using different print segments, make sure the color number matches the boundary color. Also make sure that "Create one print definition for each matching shape" is selected.

![Define From Shape](https://github.com/No-Not-Jaden/RoadConversion/assets/62413473/38eadd75-a85b-4361-b586-5aa4ccc3c85d)

* `Levels>+` Add a new level for the rectangle and select it to be Off. This makes sure that you don't see the print boundary in the pdf.

![Print Style Level](https://github.com/user-attachments/assets/2bc1bc87-a18c-41f1-b428-0a04f36e3be0)

When you are done, hit save in the top left. If you want to use this same print style in future projects, select `File>Export XML`. You can import the saved file next time instead of doing this step.

# [3] Create Pages
Open the Print Organizer tool and select `File>Add Files to Set`. In the newly opened window, select "Add" and find the DGN file you want to print with. Next, select the print style with your boundary settings from [part 2](https://github.com/No-Not-Jaden/RoadConversion/wiki/Saving-Projects-to-PDF/#2-create-a-print-style). You can click the 3 little dots next to the Print Style Name box to browse your saved print styles. Finally, click "OK".

![Add Files to Set](https://github.com/user-attachments/assets/21c473ba-f897-4150-a1b1-9cbdb19c66ec)

You should see all of your pages appear in the Print Organizer window. Preview them by selecting the magnifying glass. Sometimes files won't let you preview them, so you have to double click the individual files in the list to preview them. Make sure they are in the correct order; if they aren't, you can click and drag the files in the list to change their order.

![Print Organizer](https://github.com/user-attachments/assets/01fea0bd-551b-4d96-b075-ffeef4f290e5)

# [4] Printing
Select the folder above all of your pages in Print Organizer. Then select the print option. You may have to set up the Printer Driver Configuration. I'm using the default Bently PDF printer driver that was located in `C:\Program Files\Bentley\MicroStation 2023\MicroStation\Default\pltcfg\pdf.pltcfg`

Name your file with the destination box or the 3 dots next to the box and click "OK" to create your PDF. 

![Print Options](https://github.com/user-attachments/assets/c934c11e-3f5f-46db-babb-efb6a9f4a300)

# Printing with Multiple Segments
If you have multiple segments you want to print separately, you need to change the color of the print boundary box around your maps (Level: Print Segment) for each segment. 

![Multiple Print Segments](https://github.com/user-attachments/assets/aa41b8a0-5714-4737-9ce2-aecde790d95a)

You also need to add a new print style to match each segment/color. After you created or imported a print style from [part 2](https://github.com/No-Not-Jaden/RoadConversion/wiki/Saving-Projects-to-PDF/#2-create-a-print-style), right click the print style in the print styles window and select "Copy" to create a duplicate. 

![Multiple Print Styles](https://github.com/user-attachments/assets/c460d543-060d-481a-8f91-3db90c5d4d54)

For each new print style, you need to change the associated color. To do this, select a print style, and click the `Fence>Define from Shape` button. A new window will appear.

![Define From Shape](https://github.com/user-attachments/assets/ef3f287e-0e68-44a9-97b2-9469bdedf539)

Change the "Color" option to match the color corresponding to that print segment. Each color in MicroStation has a number to represent it. To view the colors and numbers, you can go to `Home>Attributes>Color` in the main MicroStation window.

![Colors](https://github.com/user-attachments/assets/7fcc8851-4d21-49a1-b2c4-8893f5500670)

After you changed the color for your print style, select "OK" to return back to the Print Styles window and click the save icon to save your print style. Repeat this until you have changed the color for all your new print styles.

After you have all of your print styles formatted, you can close out of the Print Styles window and continue with [step 3 and 4](https://github.com/No-Not-Jaden/RoadConversion/wiki/Saving-Projects-to-PDF/#3-create-pages). You will have to repeat those steps for each segment you want to print.

# Troubleshooting
The cause of most problems is the print style being difficult. 
## Loss of Detail / Line Weights Become Thick
Make sure you have the correct print driver selected. Sometimes the default print driver will not be the Bently PDF printer driver which can change the paper size. It should be ANSI D. The print style usually controls this, but sometimes it can get overridden, so you should check in the print organizer window by double clicking on an added file to view its settings.
## Pages Not Showing Up in Print Organizer
Try using a different view in your print style. You'll have to redo steps 3 and 4 if you change any print style settings.
## Contents Are Not Sized Correctly
Try changing your units and size in the print style layout or change your paper size.
## Microstation freezes while rendering pages
This happens in certain files for some reason, and I’m not sure the cause of it. The way I’ve gotten around this so far is to copy a file that works, add the file I want to print as a reference, copy all the maps over, and print it from there.

