Once you have import one or more card use sessions, e.g. from Miro, 
Then to try an analysis... 

# Creating a Simple Analysis

In cardographer, in the Analyses tab, 

<img width="300" alt="cardographer analysis tab" src="https://user-images.githubusercontent.com/194427/209140313-2dbe6c3e-8b79-4736-b435-864c801447cd.png">

Create an analysis (scroll down to "+ New Analysis"), and name it 

<img width="300" alt="cardographer analysis details" src="https://user-images.githubusercontent.com/194427/209140544-4b27e006-3cf2-42f2-9770-1aa5f02d3f88.png">

With the analysis, select its session tab, 

<img width="300" alt="cardographer analysis sessions" src="https://user-images.githubusercontent.com/194427/209140938-cd5541a5-1ede-44c3-9d7a-20d3e0527925.png">

Select the session you just imported and "Save" the analysis (at the bottom). Note, if you saved the state of board several times then you should see each distinct save state as a separate option, with the date/time it was saved.

Note, you can add as many sessions to an Analysis as you want, and they will all be included in the analysis.

# Basic Visualisation

In Cardographer, in an Analysis select its "Graph" tab; 
you should see a basic visualisation of cards (circles, labelled with their name), with lines between cards that appear together

<img width="300" alt="cardographer analysis graph" src="https://user-images.githubusercontent.com/194427/209141814-3c7bca12-96f6-4c2c-8152-14e132f6f575.png">

Click the "burger" menu at the right to see a detail panel, with
    - details of the currently selected card (if any)
    - A list of Miro frame titles, with the option to "Colour by Card Category", "Colour by X axis", "Colour by Y axis" or "Ignore" (which hides those cards)

<img width="300" alt="cardographer analysis graph sidebar" src="https://user-images.githubusercontent.com/194427/209142014-8bb3c735-5d9a-42f6-bcdf-17c5689fb93c.png">

# Data Export

To export card use data for external analysis, in the Analysis selects its "Export" tab,

<img width="300" alt="cardographer analysis export" src="https://user-images.githubusercontent.com/194427/209142364-938a53b5-5add-41d6-86ce-26d2d12ec1ff.png">

To get the most information, select type "Card Use", check "separate boards" and "include details" and then "Export CSV".
From the "id" row you should see a session GUID but also the frame title.
In each cell value you should the text of any shape(s) that the card was placed in (this is a JSON value).
(As of 2022-12-22 there seems to be a bug in picking up the shape text; only the frame title is shown)

![excel export card use details](https://user-images.githubusercontent.com/194427/209142899-6d965248-1d65-4437-b9de-498ba44cc95a.png)

Note, 
- if you do not check "separate boards" then each column will be one Miro session, even if it had several frames in it
- if you do not check "include details" then each value will just count the number of times that card was used in that session/frame

To export only information about card co-occurence (e.g. for a graph analysis) select export type "Card adjacency", then "Export CSV".
This will give a matrix where the rows and columns are cards and the cell values are the number of times the two cards appear in the same session/frame.

# Advanced analysis

See 
[cardographer-jupyter](https://github.com/MixedRealityLab/cardographer-jupyter)
for some initial examples of using Jupyter notebook to help with analysing card use data exported from cardographer.
