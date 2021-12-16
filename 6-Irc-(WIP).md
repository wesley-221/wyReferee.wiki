# This page is WIP

![irc](images/irc/irc.png)
Now of course, the thing what it is all about- the irc client it self! The client has all the usual irc functionalities such as joining/leaving channels (or starting a DM channel), sending and receiving messages.

Now of course because we have a lot of other tools round the client such as the tournament and mappools, we will be able to utilize those when a multiplayer channel has been opened.

# General functionality
## Joining a channel
Now to join a channel, all you have to do is press the **Join channel** button in the top left corner. Here you will be able to join a channel.

To send a direct message to a specific player, all you have to do is enter their username and you're good to go.
To join a channel such as #osu, #ctb, #lobby, all you have to do is enter the channel. Make sure to add the # as well, otherwise you won't be talking in the appropriate channel.
To join a multiplayer lobby, you have to enter **#mp_xxxxxx**, where **xxxxxx** is the id of the multiplayer link.

## Channels
On the left side of the screen will be all the channels you have joined and/or are talking in. To move around the channels, simply drag & drop the channels to the index you want.

To close and leave a channel, hover over the given channel and press the **X** button.

By default, there will be no sound when someone sends a message in a channel. To turn on or off the sound when someone sends a message in a channel, click on the **Volume** button.

## Chat
This is the normal irc layout. You will be able to send messages by typing in the text box at the bottom and pressing enter. Links will show up as a hyperlink and are clickable, you are able to click on the usernames and will be redirected to their userpage.

# Multiplayer lobby functionality
As you might have noticed in the first picture, you will see the current score and next pick just above the chat area as well as three buttons on the right side. These things will only show up in multiplayer channels, not in any other channels.

The current score and next pick will automatically update when a map has finished.

## First button
When you click on the first button, it will open a side menu with various settings.

- Team mode
    - This is a dropdown that will make you able to change the **team mode** without remembering all the commands and numbers.
    - Once you changed the value of this field, it will take 3 seconds to update so you can change the **win condition** and **lobby size** without spamming the chat with commands.
- Win condition
    - This is a dropdown that will make you able to change the **win condition** without remembering all the commands and numbers.
    - Once you changed the value of this field, it will take 3 seconds to update so you can change the **team mode** and **lobby size** without spamming the chat with commands.
- Lobby size
    - This is a dropdown that will make you able to change the **lobby size** without remembering all the commands and numbers.
    - Once you changed the value of this field, it will take 3 seconds to update so you can change the **win condition** and **win condition** without spamming the chat with commands.
- Mappool
    - This is a dropdown that will show you all the modbrackets and maps from the selected mappool.
- Search for beatmap
    - This will filter out all the beatmaps with the given value

### Mappool
The mappool it self is divided by the mod brackets. Each map has two buttons.
- Hammer/thumbs-up
    - As the icon already somewhat suggests, this will ban a map. You will be able to select which team or player has banned the map.
    - You will also be able to unban a map, in case something went wrong
- Pin
    - This will pick the given map. It will also add all the mods that were added to the mod bracket when it was created

## Second button
This will redirect you to the lobby overview page.

## Third button
When you click on the third button, it will open a menu just below the chat box. All the players will show up in here, basically a multiplayer lobby view.

**Note**: If this isn't fully synchronized or some things are wrong, run `!mp settings` once and it will update everything according to the multiplayer lobby.

Every player will have a background colour depending in which team they are in. If there are no teams, it will show the default grey background.

Each player tile has four buttons:
- First button
    - This will open a pop-up menu, helping you move around this player
- Second button
    - This will change the team of the player to red or blue
- Third button
    - This will give the host to the player
- Fourth button
    - This will kick the player

![irc settings](images/irc/irc_settings.png) ![irc player menu](images/irc/irc_player_menu.png)