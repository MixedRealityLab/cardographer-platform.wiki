# Overview

(New, January 2025)

The mobile-friendly live session view can be used alongside a Miro session to provide extra features, including:
- card close-ups,
- shared highlighting of chosen card(s) (called "Spotlight"),
- a separate "hand" of cards for each user,
- dealing cards to users.

Practically, the Session Live View 
- can sync to the current Miro board state (via the Miro Cardographer plugin),
- displays the cards in two different zones (shapes) of the current board (and frame) at the same time,
- allows users to select and move cards between those zones (assuming they are non-readonly).

<img width="250" alt="live view example with 2 zones" src="https://github.com/user-attachments/assets/b1404358-0bbf-4ff1-8648-d117489d6ea5">

(The existing Deck/Session WebApp view allows you to look through all of the cards associated with a deck or session, plus filter and select at random, but this is NOT linked to the actual board state.)

# Setting up a Live Session

## Miro Setup

You need to create a Miro board and linked Cardographer Session, as per [the wiki](https://github.com/MixedRealityLab/cardographer-platform/wiki/Using-Cardographer-with-Miro).
- The session mush have at least one Deck - the live view will ONLY show cards from the deck(s) associated with the session (if you have other cards on the Miro board they will not be visible in the Live view).
- The Miro board must have at least one frame (start with just one frame).
- The Frame should have a brightly coloured shape on it called "Spotlight".
- The frame should have other shapes on it to provide areas to hold cards, and the shape's text content should be its title.
- If you want players to have separate hands then some of these shapes should have title/content like "@Player1", "@Player2".

For example, a single frame with one main card area ("All Cards"), 2 hand areas ("@P1" and "@P2") and one "Spotlight" area:

<img alt="miro board example" width="300" src="https://github.com/user-attachments/assets/f0ebd768-221d-415f-b7fc-349351eba70c">

Add all the cards you are going to use to the board, e.g. using the Miro Cardographer plugin, "Session" tab as per [the wiki](https://github.com/MixedRealityLab/cardographer-platform/wiki/Using-Cardographer-with-Miro).

Save a snapshot of the board using the Miro Cardographer plugin.

## Cardographer Setup

Open the session in the Cardographer website (e.g. from the open icon in the Miro plugin) and on the session "Details" tab ensure the "Live session support" is enabled, and click "Save". 
You should now need "Join" and "Join (readonly)" buttons:

<img alt="session details with join" width="300" src="https://github.com/user-attachments/assets/a11956a1-62f2-407f-8283-5d5fe912fcba">

Each button just opens a corresponding URL, i.e. a live view for this session, or a readonly live view.
The URL includes a joining code.
Anyone you send these URLs to will be able to join the Cardographer Live Session View, irrespective of whether they can join the corresponding Miro board.

# Managing a Session

To do 

# Joining a Session

To do 

# Hands, Cards and Spotlight

To do

# All Cards and Dealing

To do

# Saving Session State

To do 

# Live Sessions Without Miro

To do

