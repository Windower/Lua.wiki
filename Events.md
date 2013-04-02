Events are functions in addons that are automatically called in response to conditions within the game changing, such as gaining/losing HP, or an incoming chat message.

The event functions are:

## [[event_action]]

## event_load()
This event fires when the addon is loaded.

## event_unload()
This event fires immediately before the addon is unloaded.

## event_addon_command(...)
This event is called when a user command is triggered via the //lua c <addon name> command.  Arguments to this command are passed as variable arguments to the lua function.  It is suggested to bind top-level windower commands to plugins via the built-in alias functionality, for example, if your addon was named 'example' and you wanted to bind //test to it, you could write:  
function event_load()  
  send_command('alias test lua c example')  
end  

function event_unload()  
  send_command('unalias test')  
end  

## event_ipc_message(msg)
* msg [string] - IPC message sent
This event is called to handle an IPC message.  The message is originated from the send_ipc_message function called on another windower instance with the same addon loaded.  The msg argument contains the text which send_ipc_message was called with.

## event_gain_status(id, name)
* id [integer] - The ID of the status that was gained
* name [string] - The text name of the status that was gained

This event fires any time a status is gained.  There is no differentiation between positive statuses (buffs) and negative statuses (debuffs).

## event_lose_status(id, name)
* id [integer] - The ID of the status that was lost
* name [string] - The text name of the status that was lost

This event fires any time a status is lost.  There is no differentiation between positive statuses (buffs) and negative statuses (debuffs).

## event_logout(name)
* name [string] - The name of the character that logged out

## event_login(name)
* name [string] - The name of the character that logged in

## event_levelup(level)
* level [integer] - The new level attained by the character

## event_leveldown(level)
* level [integer] - The new level of the character

## event_gain_experience(isLimit, experience, chainNr)
* isLimit [boolean] - Whether or not the experience gained is applied to limit points.
* experience [integer] - The amount of experience gained.
* chainNr [integer] - The chain number of the kill that awarded the experience.

## event_lose_experience(experience)
* experience [integer] - The amount of experience lost.

## event_job_change(mjobId, mjob, mjobLvl, sjobId, sjob, sjobLvl)
* mjobId [integer] - The ID of the main job being changed to.
* mjob [string] - The string representation of the main job being changed to.
* mjobLvl [integer] - The level of the main job being changed to.
* sjobId [integer] - The ID of the sub job being changed to.
* sjob [string] - The string representation of the sub job being changed to.
* sjobLvl [integer] - The level of the sub job being changed to.

## event_target_change(targId)
* targId [integer] - The ID of the new target

This event fires when the players target changes.  The target can be a NPC, player, or monster.

## event_weather_change(id, name)
* id [integer] - The ID of the weather changed to.
* name [string] - The string representation of the weather changed to.

## event_status_change(old, new)
* old [string] - The status prior to changing.
* new [string] - The new status being changed to.

This event fires when the player status (Idle, Resting, Engaged, Dead or Zoning) changes.

## event_hp_change(old, new)
* old [integer] - The prior HP value.
* new [integer] - The new HP value.

## event_mp_change(old, new)
* old [integer] - The prior MP value.
* new [integer] - The new MP value.

## event_tp_change(old, new)
* old [integer] - The prior TP value.
* new [integer] - The new TP value.

## event_hpp_change(old, new)
* old [integer] - The prior HPP value.
* new [integer] - The new HPP value.

## event_mpp_change(old, new)
* old [integer] - The prior MPP value.
* new [integer] - The new MPP value.

## event_hpmax_change(old, new)
* old [integer] - The prior maximum HP value.
* new [integer] - The new maximum HP value.

## event_mpmax_change(old, new)
* old [integer] - The prior maximum MP value.
* new [integer] - The new maximum MP value.

## event_chat_message(isGM, mode, player, message)
* isGM [boolean] - Flag to indicate if the message comes from a GM.
* mode [integer] - The chatmode being used.
    * 0: /say
    * 1: /shout
    * 3: /tell
    * 4: /party
    * 5: /linkshell
    * 26: /yell
* player [string] - Name of the player the chat message comes from.
* message [string] - The message text.

## event_emote(senderId, targetId, emoteId, motionOnly)
* senderId [integer] - ID of the emote sender.
* targetId [integer] - ID of the emote recipient.
* emoteId [integer] - ID of the emote being used.
* motionOnly [boolean] - Flag to indicate of the emote is being used as a motion only.

## event_party_invite(senderId, sender, region)
* senderId [integer] - ID of the sender.
* sender [string] - Name of the player sending the party invite.
* region [integer] - Region ID.

## event_examined(examiner)
* examiner [string] - Name of the player that examined.

## event_time_change(old, new)
* old [number] - Old timestamp.
* new [number] - New timestamp.

## event_day_change(day)
* day [string] - Name of the day changed to.

## event_moon_change(moon)
* moon [string] - Name of the moon phase changed to.

## event_moon_pct_change(pct)
* pct [integer] - New moon percentage.

## event_linkshell_change(linkshell)
* linkshell [string] - Name of the linkshell being changed to.

## event_zone_change(fromId, from, toId, to)
* fromId [integer] - Zone ID of the departing zone.
* from [string] - Name of the departing zone.
* toId [integer] - Zone ID of the arriving zone.
* to [string] - Name of the arriving zone.

## event_incoming_text(original, modified, color)
* original [string] - The original incoming text message, before any modification by Windower
* modified [string] - The current, modified, text message
* color [integer] - The chatmode/color to use for this message

This event is invoked on any INCOMING text to windower.  This is essentially anything that shows in your chat log (including add_to_chat messages, so be careful when calling that from within this method, as you can cause infinite loops).  
**This function MUST return a string,int for the new modified and color values**

## event_outgoing_text(original, modified)
* original [string] - The original outgoing text message, before any modification by Windower
* modified [string] - The current, modified, text message

This event is invoked on any OUTGOING text to the game.  This boils down to anything entered into the game command line, as well as commands representing any action taken via menus or macros.  For instance, even though nothing is manually entered into the chatline for using echo drops via the inventory, this event will be called with the appropriate /item command.  
**This function MUST return a string for the new modified value**