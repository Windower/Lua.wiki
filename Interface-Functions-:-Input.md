Input functions are used to retrieve information from the game.

### get_windower_settings()
This function returns a table with information on Windower.  The structure is as follows:
```
{  
  x_res: int  
  y_res: int  
  ui_x_res: int  
  ui_y_res: int  
  launcher_version: number  
  window_x_pos: int  
  window_y_pos: int  
}
```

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
    in_combat: bool  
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

### get_ffxi_info()
Returns a table containing information on the current state of FFXI, such as day/weather and if the player is logged in.  Structure is:
```
{  
  day: string  
  day_element: string  
  moon: string  
  moon_pct: int  
  time: number  
  zone: string  
  zone_id: int  
  logged_in: bool  
  weather: string  
  weather_element: string  
  weather_id: int  
  target: {mob structure}  
}
```

### convert_auto_trans(string msg)
* msg [string] - Message to convert autotranslate codes in

The return value from this function will be the input message with autotranslate codes replaced with the english text of the autotranslate lookup

### get_camera()
Returns a table containing information about the camera. The structure of the table is:
```
{  
  x: number
  y: number
  z: number
  orientation_x: number
  orientation_y: number
  orientation_z: number
  orientation_w: number
  matrix: table
}
```

[[Back to Interface Functions|Interface Functions]]