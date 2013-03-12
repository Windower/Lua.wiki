Interface Functions are functions that are called from Lua that interact with Windower.  These are used for sending commands, outputting to the console or chat log, or querying game information.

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

### get_player()
This function returns a table with information on the player.  The structure is as follows:
```
{
    buffs: {int, int, ...}
    skills: {
        alchemy: int,
        bonecraft: int,
        ...
    }
    vitals: {
        hp: int,
        mp: int,
        max_hp: int,
        max_mp: int,
        hpp: int,
        mpp: int,
        tp: int
    }
    jobs: {
        WAR: int,
        MNK: int,
        ...
    }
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
```

### get_mob_by_id(id)
* id[integer] - ID to lookup

Returns either an empty table, or a table containing the mob information if it is found.  Mob information is structured as follows:
```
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
    pet_index: number  
}
```

### get_mob_by_target_id(id)
* id[integer] - TargetID to lookup

Exactly the same as get_mob_by_id, but operates on target ID instead of ID.

### get_mob_array()
Returns a table of mob entries, keyed by the string representation of their ID.

### get_items()
Returns a table containing information on the players current items.  The structure is as follows:
```
{
    bank: {
        1: {
            count: int,
            flags: int,
            id: int,
            slot_id: int,
            bazaar: int,
            extdata: {
                0: byte0 int,
                1: byte1 int,
                ...
            }
        },
        2: {...},
        ...
    }
    locker: {...}
    sack: {...}
    satchel: {...}
    inventory: {...}
    storage: {...}
    temporary: {...}
    max_bank: int
    max_locker: int
    max_sack: int
    max_satchel: int
    max_inventory: int
    max_storage: int
    max_temporary: int
    inventory_flags: int
    storage_flags: int
    equipment: {
        ammo: int
        ammo_slot_id: int
        back: int
        back_slot_id: int
        ...etc.
    }
}
```

### tb_create(tb_name)
* tb_name[string] - name of the text box to create.  Try to choose something unique.

### tb_delete(tb_name)
* tb_name[string] - name of the text box to delete.

### tb_set_bg_color(tb_name, a, r, g, b)
* tb_name[string] - name of the text box to operate on
* a[integer] - Alpha
* r[integer] - Red
* g[integer] - Green
* b[integer] - Blue

### tb_set_bg_visibility(visible)
* tb_name[string] - name of the text box to operate on
* visible[boolean] - visibility

### tb_set_bold(tb_name, bold)
* tb_name[string] - name of the text box to operate on
* bold[boolean] - boldness

### tb_set_color(tb_name, a, r, g, b)
* tb_name[string] - name of the text box to operate on
* a[integer] - Alpha
* r[integer] - Red
* g[integer] - Green
* b[integer] - Blue

### tb_set_font(tb_name, font_name, font_size)
* tb_name[string] - name of the text box to operate on
* font_name[string] - font to use
* font_size[integer] - font size

### tb_set_italic(tb_name, italic)
* tb_name[string] - name of the text box to operate on
* italic[boolean] - italics

### tb_set_location(tb_name, x_pos, y_pos)
* tb_name[string] - name of the text box to operate on
* x_pos[number] - X position
* y_pos[number] - Y position

### tb_set_right_justified(tb_name, right_justified)
* tb_name[string] - name of the text box to operate on
* right_justified[boolean] - right justification

### tb_set_text(tb_name, text)
* tb_name[string] - name of the text box to operate on
* text[string] - Text to set

### tb_set_visibility(tb_name, visible)
* tb_name[string] - name of the text box to operate on
* visible[boolean] - Visibility

### get_party()
Returns a table containing party information.  The structure of this table is:
```
{  
  p0: {  
    hp: int  
    hpp: int  
    mp: int  
    mpp: int  
    tp: int  
    zone: int  
    name: string  
    mob: {mob structure, will not exist if member is not in zone}  
  }
  p1: {...}  
  etc.
}  
```
Table keys go from p0-p5, a10-a15, a20-a25

### prim_create(prim_name)
* prim_name[string] - name of the primitive to create.  Try to choose something unique.

### prim_delete(prim_name)
* prim_name[string] - name of the primitive to delete.

### prim_set_color(prim_name, a, r, g, b)
* prim_name[string] - name of the primitive to operate on
* a[integer] - Alpha
* r[integer] - Red
* g[integer] - Green
* b[integer] - Blue

### prim_set_fit_to_texture(prim_name, fit)
* prim_name[string] - name of the primitive to operate on
* fit[boolean] - FitToTexture

### prim_set_position(prim_name, x_pos, y_pos)
* prim_name[string] - name of the primitive to operate on
* x_pos[number] - X position
* y_pos[number] - Y position

### prim_set_size(prim_name, x, y)
* prim_name[string] - name of the primitive to operate on
* x[number] - X size
* y[number] - Y size

### prim_set_texture(prim_name, texture)
* prim_name[string] - name of the primitive to operate on
* texture[string] - texture to set.  This path is relative to your addon directory.

### prim_set_repeat(prim_name, x_repeat, y_repeat)
* prim_name[string] - name of the primitive to operate on
* x_repeat[number] - X repetition value
* y_repeat[number] - Y repetition value

### prim_set_fit_to_texture(prim_name, visible)
* prim_name[string] - name of the primitive to operate on
* visible[boolean] - Visibility