# This page is WIP

![irc](images/irc/irc.png)
Now of course, the thing what it is all about- the irc client it self! The client has all the usual irc functionalities such as joining/leaving channels (or starting a DM channel), sending and receiving messages.

Now of course because we have a lot of other tools round the client such as the tournament and mappools, we will be able to utilize those when a multiplayer channel has been opened.

# General functionality
## Joining a channel
Now to join a channel, all you have to do is press the **Join** button in the top left corner. Here you will be able to join a channel.

To send a direct message to a specific player, all you have to do is enter their username and you're good to go.
To join a channel such as #osu, #ctb, #lobby, all you have to do is enter the channel. Make sure to add the # as well, otherwise you won't be talking in the appropriate channel.
To join a multiplayer lobby, you have to enter **#mp_xxxxxx**, where **xxxxxx** is the id of the multiplayer link.

**Note:** If you want all the tournament capabilities as well, make sure to go to **Lobby > Create new multiplayer lobby** and enter the multiplayer link there and then create the lobby. This way you will also have all the mappools and such.

## Channels
On the left side of the screen will be all the channels you have joined and/or are talking in. To move around the channels, simply drag & drop the channels to the index you want.

To close and leave a channel, hover over the given channel and press the **X** button.

By default, there will be no sound when someone sends a message in a channel. To turn on or off the sound when someone sends a message in a channel, click on the **Volume** button.

You can also change the label of the lobby. Click on the **Edit** button, change the label to whatever you would like and press the **Save** button. 

## Chat
This is the normal irc layout. You will be able to send messages by typing in the text box at the bottom and pressing enter. Links will show up as a hyperlink and are clickable, you are able to click on the usernames and will be redirected to their userpage.

When a tournament has been setup and the mappool mod brackets have an acronym set, things like **NM1**, **HD3**, **MM2**, etc. will also be highlighted. When you click on those buttons, it will pick those maps. This will also still check whether they can pick this map.

# Multiplayer lobby functionality
## Score header
![irc score header](images/irc/irc_score_header.png)
When you create a match (with the exception of a qualifier match), you will have this score header shown on your match. This will show the status of the match without you having to keep track of it. 
Once a map has been played, the score will be automatically updated.

Now of course something could go wrong, someone might've been on the wrong team so you want to change the score.
- To add a point to either one of the teams, **Left click** on their circles to add a point to their team
- To remove a point from either one of the teams, **Right click** on their circles to add a point to their team
- To reset the score to whatever the score was before you added or removed a point to either one of the teams, **Midle mouse click** on their circles to reset it back to the initial score

By now you should have also noticed the big red bar saying "You haven't set the **First pick** of the match yet. As you might've guessed, you should click on this after the **First pick** of the match is known. Once this is known, click on the red bar and the following dialog will show up:

![irc settings](images/irc/irc_settings.png)

Select either one of the teams who is supposed to pick first, and press on **Update settings**. 
The score header will now look like this: 

![irc score header](images/irc/irc_score_header_first_pick_set.png)

As you can see the **Next pick is for** has been updated. This will continue to update when the match is going on.

## Player menu
![player menu](images/irc/irc_player_menu.png)

With the player menu you are able to see what player is in what slot, what mods they have enabled and whether they are ready or not. 

The following things will be updated automatically: 
- When a player joins the lobby
- When a player leaves the lobby
- When a player gets host
- When the host gets cleared
- When a player moves slot
- When a player changes team

One thing that will not be automatically updated are the mods and ready status. These things will update once the `!mp settings` command has been run. This command will update the whole player menu with the latest information.

There are 4 buttons next to the players, in order these will do the following: 
- Move the player to a different slot
- Change the team colour of the player
- Give the player host
- Kick the player from the match

## Sidebar
![irc side bar](images/irc//irc_side_bar.png)

Now this is where a lot of the magic happens. This is packed with functionality so lets get right to it.

### Top buttons
---
First off there's 5 buttons on top, in order these do the following: 
- The first button opens the lobby settings, this is the same dialog you saw when you pressed on the red bar in the **Score header** section
- The second will grab the latest data from the multiplayer lobby and will update the score, next pick, etc. 99% of the times you will not be needing this as this will be done automatically once a map has been finished
- The third button will bring you back to the lobby overview
- The fourth button will show you all the maps that have been played in the lobby. When pressed it will open a dialog that looks like this: 
    ![irc beatmap result](images/irc/irc_side_bar_beatmap_result.png)
    
    The map that has been played last will show up as the first beatmap. When you click on the **Arrow** button in the bottom right corner, it will send the result of that beatmap to the irc lobby. This will look like this (may vary depending on the tournament setting): 
    ![irc match result](images/irc/irc_side_bar_match_result.png)
- The fifth button will send the final result to Discord. You just have to follow the steps shown on the dialog

### Multiplayer lobby settings
---
Next up are the regular multiplayer lobby settings:
- Team mode
    - This is a dropdown that will make you able to change the **team mode** without remembering all the commands and numbers.
    - Once you changed the value of this field, it will take 3 seconds to update so you can change the **win condition** and **lobby size** without spamming the chat with commands.
- Win condition
    - This is a dropdown that will make you able to change the **win condition** without remembering all the commands and numbers.
    - Once you changed the value of this field, it will take 3 seconds to update so you can change the **team mode** and **lobby size** without spamming the chat with commands.
- Lobby size
    - This is a dropdown that will make you able to change the **lobby size** without remembering all the commands and numbers.
    - Once you changed the value of this field, it will take 3 seconds to update so you can change the **win condition** and **win condition** without spamming the chat with commands.

### Teams
---
Click on the **Teams** header to show what teams are playing in the lobby. This will use the teams you have used to create the lobby for. 
![irc teams](images/irc/irc_side_bar_teams.png)

Click on the **+** button to invite any of the players. It will attempt to invite them through their user id first if those are set, otherwise it will default to their username. 

### Mappool
---
The mappool is divided by mod brackets. When a beatmap has been picked, it will show a **Red** or **Blue** background and the team name who has picked that beatmap. If the beatmap has been banned by one of the teams, it will have a **Grey** background instead. 

- To pick a beatmap, simply go to the beatmap you want to pick and click on the **Pin** button. 
    - If you clicked on the incorrect beatmap by accident, you can always unpick it by clicking on the same **Pin** button to unpick it.
    - If it somehow shows the incorrect team that has picked the beatmap, you can click on the **2 rotating arrow** button to change which team has picked the beatmap. 99% of the time this is not needed
- To ban a beatmap, simply go to the beatmap you want to ban and click on the **Hammer** button. 
    - If you clicked on the incorrect beatmap (or selected the wrong team for banning), you can click on the **Thumbs up** button to unban the beatmap