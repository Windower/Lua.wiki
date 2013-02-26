Interface Functions are functions that are called from Lua that interact with Windower.  These are used for sending commands, outputting to the console or chat log, or querying game information.

## write(str)
* str [string] - Message to write to the console.

This function is used for writing text to the Windower console.

## send_command(str)
* str [string] - Command to send.

This function is used to send a command to Windower.  This command is treated as if it were entered into the windower console, so no // prefix is necessary.

## add_to_chat(mode, msg)
* mode [integer] - Chatmode to use.
* msg [string] - Message to write.

This function outputs to the chatlog.  The chatmode argument roughly corresponds to color; take a look at the spellcast color test XML to see what these values look like.

## get_player()
This function returns a table with information on the player.  The structure is as follows:  
{  
buffs: {int, int, ...}  
skills: {alchemy: int, bonecraft: int, ...}  
vitals: {hp: int, mp: int, max_hp: int, max_mp: int, hpp: int, mpp: int, tp: int}  
jobs: {BRD: int, BST: int, ...}  
name: string  
linkshell: string  
linkshell_rank: int  
linkshell_slot: int  
main_job: string  
main_job_level: int  
main_job_full: string  
main_job_id: int  
nation: int  
id: int  
status: string  
status_id: int  
target_id: int  
sub_job: string  
sub_job_level: int  
sub_job_full: string  
sub_job_id: int  
targets_target_id: int  
}

## get_mob_by_id(id)
* id[integer] - ID to lookup

Returns either an empty table, or a table containing the mob information if it is found.  Mob information is structured as follows:  
{  
name: string  
claim_id: int  
distance: number  
facing: number  
hpp: int  
id: int  
is_npc: int  
mob_type: int  
model_size: number  
speed: number  
speed_base: number  
render: int  
status: int  
target_id: int  
x_pos: number  
y_pos: number  
z_pos: number  
}

## get_mob_array()
Returns a table of mob entries, keyed by the string representation of their ID.
