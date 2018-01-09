Output Functions send commands out of LuaCore and back to Windower. Apart from the commands that can be seen below, there are these two clear subclasses of Output Functions:
* [[Interface Functions : Images]]
* [[Interface Functions : Text Boxes]]

### write(str)
* str [string] - Message to write to the console.

This function is used for writing text to the Windower console.

### send_command(str)
* str [string] - Command to send.

This function is used to send a command to Windower.  This command is treated as if it were entered into the windower console, so no // prefix is necessary.

### send_ipc_message(msg)
* msg [string] - Message to send.

This function sends an IPC message to all other windower instances that have the same addon loaded.  This message is handled by the event_ipc_message event.

### open_url(url)
* url [string] - URL to open.

This function opens a URL in the default browser.  Similar to chatmon, it suffers the same limitation of some incompatibility, particularly with Firefox.

### add_to_chat(mode, msg)
* mode [integer] - Chatmode to use.
* msg [string] - Message to write.

This function outputs to the chatlog.  The chatmode argument roughly corresponds to color; take a look at the spellcast color test XML to see what these values look like.

### set_mob_name(id, name)
* id [integer] - ID of the mob
* name [string] - New name to set for the mob

This function changes the name of a mob to the string you specify.
[[Back to Interface Functions|Interface Functions]]