Events are functions in addons that are automatically called in response to conditions within the game changing, such as gaining/losing HP, or an incoming chat message.

The event functions are:

## event_gain_status(id, name)
* id [integer] - The ID of the status that was gained
* name [integer] - The text name of the status that was gained

This event fires any time a status is gained.  There is no differentiation between positive statuses (buffs) and negative statuses (debuffs).

## event_lose_status(id, name)
* id [integer] - The ID of the status that was lost
* name [integer] - The text name of the status that was lost

This event fires any time a status is lost.  There is no differentiation between positive statuses (buffs) and negative statuses (debuffs).