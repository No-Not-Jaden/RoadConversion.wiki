Road Converter by Jaden Paterson
# Installation
1. Go to [releases](https://github.com/No-Not-Jaden/RoadConversion/releases) and download the latest release.
![Download Link](https://github.com/No-Not-Jaden/RoadConversion/assets/62413473/ecf9066f-73e9-4d25-b48e-7bef70f6e4aa)

2. Extract the file

![File List](https://github.com/No-Not-Jaden/RoadConversion/assets/62413473/dcaa7f6f-6479-4325-91ca-3e03f33bcf29)

# Usage
## [1] Obtaining a *.csv file of text nodes from Microstation
* Open a segment in Microstation.
* Navigate to the Display Manager (Drawing>Home>Attributes>Level>Display).

![Display Manager](https://github.com/No-Not-Jaden/RoadConversion/assets/62413473/c61b9d1a-9013-4eef-bb27-7cb2510408aa)

* Find `CATV Line UBO Text` in the list of levels and double-click it to set it as your active attribute.
* Right-click the level and select "All Off". You should now only see the text in the file.
* Select the Fence tool (Drawing>Selection>Fence) and draw a fence around the text you want to extract.
* Select the Reports tool (Drawing>Analyze>Reports).
* Click the "New Report Definition" button and name the report anything.

![Create a Report](https://github.com/No-Not-Jaden/RoadConversion/assets/62413473/e1b92cf8-35d7-4eaf-b7a9-fb75c9de07ca)

* In the Properties tab to the right, navigate to Objects>Selected. Click the 3 dots at the right to change the selected object.

![Properties Before object](https://github.com/No-Not-Jaden/RoadConversion/assets/62413473/fffb47ba-0bc9-43d7-881f-e004a18ea607)

* In the new window that pops up, click the dropdown, and check the box next to Text. Hit "Ok" on the dropdown and then the window.

![Select Text](https://github.com/No-Not-Jaden/RoadConversion/assets/62413473/47191fce-9133-4722-81fd-ed329ff0490d)

* Back in the properties tab, navigate to the Selection area (Below Objects). Change the Selection Type to **By Fence**.

![Properties Before selection](https://github.com/No-Not-Jaden/RoadConversion/assets/62413473/b8bef240-0911-4d23-8784-997146da8848)

At the end, it should look like this:

![Properties After](https://github.com/No-Not-Jaden/RoadConversion/assets/62413473/127442c9-ec24-4a6a-95c1-cf5388d2ea0b)

* To the left of the window, click the arrow next to the report you created to expand its contents.

![Report unopened](https://github.com/No-Not-Jaden/RoadConversion/assets/62413473/6f4a05ef-d66c-4cd2-b0b8-268a8fd77d21)

* Click Columns>Add columns.

![Add columns](https://github.com/No-Not-Jaden/RoadConversion/assets/62413473/4067c00f-6d0d-40f7-afbb-241abbb9fd42)

* Navigate to Text>Contents and select **Text String**. Hit "Ok".

![Select Text String](https://github.com/No-Not-Jaden/RoadConversion/assets/62413473/b2c7dac6-2599-4a11-b573-26df4f97229a)

* Click Export Results at the top of the window. Make sure to change the type to **Comma-delimited(*.csv)**.

![Export Report](https://github.com/No-Not-Jaden/RoadConversion/assets/62413473/d42f3587-c6b8-4245-93d1-26793c99f456)

## [2] Using the Program
* Navigate to the downloaded files

![File List](https://github.com/No-Not-Jaden/RoadConversion/assets/62413473/b91209eb-4566-4efa-9a84-df21d0104b4d)

* Place the exported *.csv file into the "input_files" folder.
* Double-click the "Converter.exe" file to run the program.
* View your results in the "output_files" folder.

## Settings
To change the type of cable, edit the first line of the "cabel_type.txt" file


