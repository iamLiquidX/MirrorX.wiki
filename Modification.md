Customising Bot /start Message
:octocat: In Order to Customise Bot Start Message You have to Edit few lines in __main__.py file.

You Can Find __main__.py File Here arrow_down

MirrorX/bot/__main__.py
or
https://github.com/iamLiquidX/MirrorX/blob/master/bot/__main__.py
In Order to Customise the way you want the start Message of Bot, modify line 46 & line 47 from __main__.py file

link Line 46 can be Opened from here

start Message

Example :
Below is the Just an Example of How I Customised start message of my Bot. This is Just to Give you an Idea, You can Customise as You like.

final start Message

Changing Bot Commands
:octocat: In Order to Customise Bot Commands, You have to Edit Commands in bot_commands.py File. You Can Find bot_commands.py File Here arrow_down

MirrorX/bot/helper/telegram_helper/bot_commands.py
or
https://github.com/iamLiquidX/MirrorX/blob/master/bot/helper/telegram_helper/bot_commands.py
Example :
I Changed My Bot Commands Like Following. You Can easily understand by looking at & edit as you want them.

Bot_Commands

Changing Max Allowed Downloads and Set Auto Cancel Time If No Seeders Available
:octocat: In Order to Change Max Allowable Torrents at a Time & Auto Cancel If No Seeders are Available, You Have to Edit aria.sh file

Max Allowed Downloads
You can limit maximum concurrent downloads by changing the value of MAX_CONCURRENT_DOWNLOADS in aria.sh file. By default, it's set to 7

Auto Cancel a Torrent
You can Set the Bot to Auto Cancel a Torrent, If No Seeders are Available by changing the value of --bt-stop-timeout in aria.sh file. By default, it's set to 1200. ( It means after 1200 Seconds, Torrent will get Auto Cancelled)

If You Don't want the Bot To Auto Cancel The Torrent If No Seeders Availabe
You Have to remove --bt-stop-timeout=1200 from Line 17 in aria.sh file.

link Line 17 Can be Opened from Here

See the Below Image and Remove the High Lighted Text from aria.sh

no auto cancel

Customising Bot Message When Bot Auto Cancels the Torrent Due to No Seeders are Available
:octocat: In Order to edit Bot Auto Cancel Message, You Have to Edit aria2_download.py file.

You Can Find the aria2_download.py file Here arrow_down

MirrorX/bot/helper/mirror_utils/download_utils/aria2_download.py
or
https://github.com/iamLiquidX/MirrorX/blob/master/bot/helper/mirror_utils/download_utils/aria2_download.py
The Line Which You Have to Edit is Line 65 link Line 65 can be opened from here

Example:
This is How I Modified Auto Cancel Message. You Can Modify as You Like.

𝐘𝐨𝐮𝐫 𝐓𝐨𝐫𝐫𝐞𝐧𝐭 𝐇𝐚𝐬 𝐍𝐨 𝐒𝐞𝐞𝐝𝐬, ⚠️ 𝐃𝐞𝐚𝐝 𝐓𝐨𝐫𝐫𝐞𝐧𝐭 !
Auto cancel

Customising Bot Stats Message
:octocat: In Order to Customise stats Message, You have to Edit few lines in __main__.py file.

You Can Find __main__.py File Here arrow_down

MirrorX/bot/__main__.py
or
https://github.com/iamLiquidX/MirrorX/blob/master/bot/__main__.py
The Lines Which You Have to Edit are from Line 31 to Line 39 . You can Customise the emojis and Words .

Note: Don't Change Anything Which is written in { } , Unless you know what you are doing.
link Line 31 to 39 can be opened from here

stats message

Customising Mirror Status
:octocat: In Order To Customise MirrorStatus, You Have to Edit Line 17 to Line 23 in bot_utils.py file. You Can Find bot_utils.py File Here arrow_down

MirrorX/bot/helper/ext_utils/bot_utils.py
or
https://github.com/iamLiquidX/MirrorX/blob/master/bot/helper/ext_utils/bot_utils.py
link Line 17 to 23 can be opened from here

MirrorStatus

Customising Mirror Progress Bar
:octocat: In Order To Customise Mirror Progress Bar, You Have to Edit Line 27 ,Line 84 & Line 87 in bot_utils.py file. You Can Find bot_utils.py File Here arrow_down

MirrorX/bot/helper/ext_utils/bot_utils.py
or
https://github.com/iamLiquidX/MirrorX/blob/master/bot/helper/ext_utils/bot_utils.py
link Line 27 In Line 27 Replace ▓ with the character of your Choice. This Character is Seen When Download Completes.

link Line 84 In Line 84 Replace ▓ with the character of your Choice. This Character will Indicate the Downloaded Part.

link Line 87 In Line 84 Replace ░ with the character of your Choice. This Character Will Indicate the Incomplete Download Part

Progress Bar

Customising Bot status Message
:octocat: In Order To Customise Bot status Message, You Have to Edit Line 96 to Line 112 in bot_utils.py file.

You Can Find bot_utils.py File Here arrow_down

MirrorX/bot/helper/ext_utils/bot_utils.py
or
https://github.com/iamLiquidX/MirrorX/blob/master/bot/helper/ext_utils/bot_utils.py
Note: Don't Change Anything Which is written in { } , Unless you know what you are doing.
Bot Status Message

Example : This Is How It Looks arrow_down
botstatus

Customising Bot After Download Complete Message
:octocat: In Order To Customise Bots Message after Downnload Complete, You Have to Edit Line 149 to Line 177 in mirror.py file. You Can Find mirror.py File Here arrow_down

MirrorX/bot/modules/mirror.py
or
https://github.com/iamLiquidX/MirrorX/blob/master/bot/modules/mirror.py
link Line 149

mirror.py

This Is an Example, How I Edited Mine arrow_down
mirror.py edited

Output of Edited Mirror.py file from Bot Message
![](https://camo.githubusercontent.com/6a217817990407dcb5e5d1f36c4e92028a0794f8adf3a8c05e9f625c27dade00/68747470733a2f2f692e6962622e636f2f4e7370544b57372f6d6972726f722d70792d6f75747075742e706e67)

This is Just a Small Guide using which small small Customisations can be made in Mirror Bot.
I Hope It is Helpful to Beginners.
If I Missed any Part, You can request for that.
