Most of the information here will be geared towards hosts, but other staff members should find some useful info here as well.

### Starting out
Once you have gotten a tournament created, you can check out the **Settings** page to see what you can edit. There, you will see up to nine different editors:
* Tournament Settings Editor
* Player Editor
* Team Editor (if teams are enabled)
* Staff Member Editor
* Staff Role Editor
* Round Editor
* Slot Editor (when a round is selected)
* Match Editor (when a round is selected)
* Submit Match Editor (when a round is selected)

The designated **owner** will have all permissions at all times. At this time, as the owner, in addition to specifying the tournament settings (make sure you hit **Apply Changes**), you will want to create **Staff Roles** and **Staff Members**. An important example would be to add a **Host** role with all permissions (besides **Register**), then add yourself as a **Staff Member** with the **Host** role (even if you are the tournament owner, you won't show up as a staff member until you do this).

Now let's go through each editor and explain how to use them.

### Tournament Settings
This one is a long but important one. Let's go through it section at a time.

<img height="430" src="https://github.com/user-attachments/assets/bad621c9-acd7-4107-83cc-e13d151c4d44" />

* Name - Can only be changed while the tournament is in the **Planning** stage.
* Acronym - Can't be changed once created. (if you really need to during the Planning phase, you can ask me)
* Unlisted - When this is checked, the tournament will not show up on the Tournaments page. Useful for planning phase. Can be edited at any stage, even Concluded.
* Progress Stage - Important setting. This determines which stage the tournament is in, and determines which actions are allowed. For example, rounds can't be created until Registration stage. This setting can only be changed by itself by pressing the button, and any other pending changes you had will be cleared, so be mindful of that.
* Game Mode - Can only be changed in the **Planning** stage.
* Banner - A URL for an image that will show up on the tournament front page. Recommended to use the file upload.
* Icon - A URL for an image that will show up at the top left and on the tournaments list. Recommended to use the file upload.
* Description - Block of **markdown formatted** text that will show up on the tournament front page. You can think of this as similar to the forum post, but in markdown format.
* Links - Click the + button to add links. They will show up on the tournament front page as a **Links** button. Usual examples would be forum post and Discord invite, Challonge bracket, etc. You can have up to 20 links.

<img height="420" src="https://github.com/user-attachments/assets/d975123e-90fd-4983-bb62-55e4c6a83106" />

* Enable teams - Tick this if your tournament uses teams. Can only be edited in the **Planning** stage.
* Enable team edits - This setting allows players to do all the actions related to teams such as create, join, leave, and edit team name/image. Presumably it's enabled during **Registration** stage unless your tournament is a country-based tournament. It's also up to you whether to keep this enabled after registrations end. Presumably you'll want to disable team edits at the start of the first round, but you'll still need to do it yourself, it's not automatic.
* Registration settings - These settings can only be edited until the **Ongoing** stage.
  * Start/End date - These dates are only for enforcement, which means it will not allow players to register outside of this date range. It doesn't affect the Progress Stage - that should be advanced separately. You can still manually add players and teams at any stage (besides Concluded).
  * Min/Max team size - Not really enforced, because team building is a process, but there will be a warning message shown to teams that do not meet the team size requirements. After registrations end, you may want to remove teams that don't meed the requirements.
  * Min/Max rank - Enforced. Players outside of the rank range will be prevented from registering.
  * Enforce discord - If enabled, this requires players to have their Discord account linked and for it to be in the specified Discord server (see below), otherwise it prevents registration.
  * Allowed countries - For regional tournaments, specify which countries are allowed to participate. For international tournaments, leave blank. If countries are specified, only players whose profile flag is on that list will be allowed to register.

<img height="410" src="https://github.com/user-attachments/assets/316ed8bf-d7fb-4e2f-a807-12cd2c68693d" />

* Discord settings - Set up Kamex the Discord bot to access features like server membership enforcement, logging, and match reminder pings! Click the invite link to invite the bot to your tournament server, then fill in the fields below for whichever features you want. To get the IDs of things within Discord, you first need to enable **Developer Mode** in your Discord settings, then simply right click something like the server icon and **Copy Server ID** should appear as an option.
  * Server ID - Required to actually do things within the server. Be sure that the bot is actually in the server!
  * Log Channel ID - When filled in, the bot will log some things to the specified channel. Examples include players registering/unregistering, team edits, and referees submitting match results.
  * Player Role ID - When filled in, the bot will automatically assign the specified Discord role to the the linked Discord member when a player registers, and also remove it upon unregistering.
  * Match Reminder Channel ID / Minutes - When filled in, the bot will send a message in the specified channel X minutes before each match time, pinging all participants and staff involved (as long as they have Discord linked).
* Theme
  * Primary/Accent Colors - Give your tournament a little bit of flavor by setting two different colors that will be used in various UI elements. The default is Angular's defaults, which is indigo `#3f51b5` and pink `#ff4081`.
  * Custom font - Specify a custom font to use. It's pulled from Google Fonts, so only fonts that are on there can be used. The default is Roboto.

<img height="440" src="https://github.com/user-attachments/assets/deaa918a-4921-4cec-a068-882fb367feed" />
<img height="360" src="https://github.com/user-attachments/assets/a3697d66-364f-416d-a69c-9eda41946003" />
<img height="190" src="https://github.com/user-attachments/assets/804eb089-3a2a-4d00-a5c5-e13d9c0f4445" />

* Slot Categories - Click the + button to add slot categories. As the description says, it's for grouping your mappool slots, like NM, HD, HR, etc. Mappool slots will be based on the order specified here. You can change the order by drag and drop using the 6-dot icons. You can have up to 20 slot categories.
  * Name - Name of the category. On a mappool slot, the **Category** field is where you'll specify this name to tell it that it's this category.
  * Color - The color of the mappool slot card's header.
  * Icon Link - A URL for an image that will show up at the top right of the mappool slot card. Recommended to use the file upload.
* Podium - Click the + button to add a podium participant. They will show up on the front page once the tournament is in the **Concluded** stage! You can have up to 10 podium participants.

### Player Editor
<img height="355" src="https://github.com/user-attachments/assets/e0c7fe62-e669-4f4e-be9d-89fe440aa18f" />

This will probably rarely be used. The few cases are, manually adding or removing players, manually setting a player's seed, or refreshing player data. On the last point, normally, players' username, country, and rank are captured upon registration and saved, but if a player changes their username or country on osu!, then this is useful for updating it on Kamex. **Refresh all player data** would normally be used after registrations end to ensure that all participants are within the rank range.