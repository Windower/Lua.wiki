Events are functions in addons that are automatically called in response to conditions within the game changing, such as gaining/losing HP, or an incoming chat message.

The event functions are:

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

## event_gain_experience(isLimit, exp, chainNr)
* isLimit [boolean] - Whether or not the experience gained is applied to limit points.
* exp [integer] - The amount of experience gained.
* chainNr [integer] - The chain number of the kill that awarded the experience.

## event_lose_experience(exp)
* exp [integer] - The amount of experience lost.