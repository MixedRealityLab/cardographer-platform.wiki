Once you have import one or more card use sessions, e.g. from Miro, 
Then to try an analysis... 

# Basic Analysis

In cardographer, in the Analyses tab, 
- create an analysis, and name it 
- Select the analysis, and in its session tab, 
  - select the session you just imported and "Save"
    - Note, there is an issue (2021-12-20) that the title and date that you see does not correspond with the title in the sessions list; for a miro board it will be fixed as the miro board title, and the date is something like the date you first uploaded from that particular miro board. 

Now try the analysis' other tabs, i.e. 
- In the Export tab, type "Card Use", check "separate boards" and "include details" and then "Export CSV"
  - From the "id" row you should see a session GUID but also the frame title
    - if you do not check "separate boards" then each column will be one Miro session, even if it had several frames in it
  - in each cell value you should the text of any shape(s) that the card was placed in (this is a JSON value)
    - if you do not check "include details" then each value will just count the number of times that card was used in that session/frame
- In the Export tab, type "Card adjacency", then "Export CSV"
  - this will give a matrix where the rows and columns are cards and the cell values are the number of times the two cards appear in the same session/frame.

# Basic Visualisation

In cardographer, in an Analysis,

- In the Graph tab,
  - you should see a basic visualisation of cards (circles, labelled with their name)
    - with lines between cards that appear together
  - click the "burger" menu at the right to see a detail panel, with
    - details of the currently selected card (if any)
    - A list of Miro frame titles, with the option to "Colour by Card Category", "Colour by X axis", "Colour by Y axis" or "Ignore" (which hides those cards)

# Advanced analysis

See 
[cardographer-jupyter](https://github.com/MixedRealityLab/cardographer-jupyter)
for some initial examples of using Jupyter notebook to help with analysing card use data exported from cardographer.
