2021-12-20 – initial outline notes 

# Getting Cards into Miro 

Miro needs one image file per card, and the file name needs to match the card ID in cardographer in order to match up the metadata at the analysis step. 

If you build your cards in cardographer then you can test getting the cards into miro by 

- Making sure the IDs in the spreadsheet will uniquely identify each card (preferably something like “DECKNAME_CATEGORY_CARD” 
- Building them 
- Downloading the zip of _output with the image files 
- Unzipping it 
- Uploaded all the card images to a folder in onedrive 
- Making a board in miro 
- Using the “Upload” option, enable onedrive integration 
  - Select the cards you want and add them 
  - You probably want to select them all and scale them together! 
- Try using them in miro… 

If the cards are not built in cardographer then jump in at the “upload to onedrive” step, but make sure that the card image filenames are all unique, as they will be used as the card IDs. (Note that many of Miro's options for uploaded images do NOT preserve the link to the filename in a way we can use, so PLEASE use OneDrive unless you are certain that another route works!)

# Setting up Boards in Miro 

In miro you should normally make one or more frames as top-level “card use areas”, and you can add shapes (e.g. boxes) within that to create regions in which cards can be placed which have more specific meanings.  

In general, make sure each frame has a title and each shape that you want to identify has some text on it – these are used to identify them after exporting. 

# Exporting Data from Miro 

Exporting data from Miro uses a custom cardographer downloader Miro app. 
If you have your own installation of Miro then you will need to set up a corresponding Miro app and share it: Miro gives a link which can be shared with potential users so that they can enable it.

If you are using the University of Nottingham/Horizon Cardographer installation then you should have been given an authorization link to use for the associated Miro app.
Click the link and (something like `https://miro.com/oauth/authorize/...`)
and pick the team with your board in. 

If it works you’ll get a small “upload” cloud button labelled "Cardographer upload" in the top right-ish pull down menu. 
Click it and you should get a side bar with “upload” and “download” options. 

Try download and you should get a Json file of your current miro board, including the frames, boxes and cards. 

# Importing a Session to Cardographer  

You can try to upload this to cardographer, so back in the platform… 

- Under the sessions tab, select “+ Upload sessions” 
- Select the JSON file you downloaded from Miro 

Note that uploading the same Miro file repeatedly will have no effect. 
But changing a Miro board, downloading it and Uploading it again to cardographer will result in a new session.  

Once the session has uploaded, select the newly created session 

- Within that session, under decks, select the deck that you used and "Save" (you may need to edit the deck definition and tick “usable” first) 

(there’s also a board specification spreadsheet that can be uploaded to the session which might help to tailor the analysis, but it may not be used at the moment) 

# Analysing Card Use 

Then to try an analysis... in cardographer: 

- In the Analyses tab, create an analysis, and name it 
- Within the analysis, session tab, select the session you just imported and "Save"
  - Note, there is an issue (2021-12-20) that the title and date that you see does not correspond with the title in the sessions list; for a miro board it will be fixed as the miro board title, and the date is something like the date you first uploaded from that particular miro board. 

Now try the other analysis tabs, i.e. 
- In the Export tab, type "Card Use", check "separate boards" and "include details" and then "Export CSV"
  - From the "id" row you should see a session GUID but also the frame title
    - if you do not check "separate boards" then each column will be one Miro session, even if it had several frames in it
  - in each cell value you should the text of any shape(s) that the card was placed in (this is a JSON value)
    - if you do not check "include details" then each value will just count the number of times that card was used in that session/frame
- In the Export tab, type "Card adjacency", then "Export CSV"
  - this will give a matrix where the rows and columns are cards and the cell values are the number of times the two cards appear in the same session/frame.
- In the Graph tab,
  - you should see a basic visualisation of cards (circles, labelled with their name)
    - with lines between cards that appear together
  - click the "burger" menu at the right to see a detail panel, with
    - details of the currently selected card (if any)
    - A list of Miro frame titles, with the option to "Colour by Card Category", "Colour by X axis", "Colour by Y axis" or "Ignore" (which hides those cards)

 

 