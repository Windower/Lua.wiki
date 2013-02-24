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