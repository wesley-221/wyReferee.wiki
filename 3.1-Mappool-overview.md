![mappool overview](images/mappool/mappool_overview.png)
Now this is where a lot of quality of life features come from. Here you can create a mappool allowing referees to simply import them so they don't have to setup anything themselves. 

## Create a mappool
To create a mappool, simply press on the button **create a new mappool**. This will open a new screen showing you all the options to create a mappool to your own needs.

### General settings
- Mappool description
    - The name that will be used for the mappool
- Mappool gamemode
    - The gamemode of the mappool. This will make sure maps gets picked for the correct gamemode
- Mappool type
    - What type of mappool this is.
        - **Normal**: Normal Team vs. score system.
        - **AxS**: Uses the score system for **AxS**. For more information visit the [forum post](https://osu.ppy.sh/community/forums/topics/982107)
        - **Mystery tournament**: Instead of picking maps yourself, this will pick maps for you. Maps will be unknown to both referees and player to keep everything truly random. For more information visit the [forum post](https://osu.ppy.sh/community/forums/topics/1072284)
- Availability
    - To who this mappool will be available for. This only affects published mappools.

## Mod brackets
![mod bracket](images/mappool/mod_bracket.png)

Of course every **mappool** needs a **mod bracket**. Because there are a lot of different tournaments out there, you will be able to customize this to your own needs.

First start by clicking on **create new bracket**. 
- Mod bracket name
    - This is the name of the mod bracket itself

### Mods
Here you can add any mod combination to the **mod bracket**. These mods will be picked alongside the map when it gets picked by the referee. Click on **add new mod** to add a new mod. Next click on the **Mod** dropdown and select which mod you want to add. 

**NOTE:** No validation is done when selecting mods. Invalid mod combinations are possible to be selected (ex. **Easy** + **Hardrock**). This will try to select both **Easy** and **Hardrock**, however this will not properly work in game.

### Beatmaps
Of course every mod bracket needs beatmaps. Here you will be able to add an "infinite" amount of beatmaps to the mod bracket. Click on **add new beatmap** to add a new beatmap to the **mod bracket**. 
- Beatmap id
    - The id of the beatmap you wish to add to the mod bracket

Once you have entered all the beatmap id's, you can click on **synchronize all beatmaps**. This will try and get the beatmap data from the osu! servers. If the correct beatmap shows up next to the beatmap id, you can continue, otherwise change the beatmap id and **synchronize** again. To synchronize a single beatmap instead of all, you can also click on the **green button** on the same line.

## Finalizing the mappool
Now that you have created all the **mod brackets** and added all the maps to it, you can go ahead and click on the **Create** button in the bottom left corner. Either this will give you a warning that the **mappool** wasn't filled in correctly or give you a success message that the **mappool** has been created.

If you get the warning, you have to scroll up and find any fields that are marked as **red**. Follow the instructions that are below the fields. If the error has been resolved, the **red** outlining and message will dissapear. Once all the **red** fields have dissapeared, go ahead and press the **Create** button once again and it'll create the **mappool**!

## Publishing a mappool
In order for you to publish a **mappool**, you have to be given permissions by [Wesley (Wesley#2772 on Discord)](https://osu.ppy.sh/users/2407265). If you want permissions, just shoot me a pm and we can get this sorted!
Once you have been given the permissions, you will be able to see a button on the right side of the **mappool** in the **mappool overview**. All you have to do, is press this button and this will publish the mappool. 

## Published mappools
Now that you have published some mappools, you might want to change some things about it. Simply click on the button **my published mappools**. This will show you all your published mappools. You can change anything here. Once a **mappool** has been updated here, all the referees who have previously imported a mappool (see next step about importing) will get a popup that shows on top of the **mappool** that there is an update. All they have to do there is click on the update button and boom, they now have the latest version again!

## Importing a mappool
Of course to make your life just a little bit easier you can import already published mappools. Simply ask for the id of the published mappool from the creator, enter it in the **Import mappool by id** field and click on the button next to it. If you have the proper permissions to import the **mappool**, you will see the **mappool** show up in your overview.