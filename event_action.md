```lua
function event_action(act)
end
```

The act parameter is a table containing the action information.  The structure is as follows:  
{  
[[category|event_action/category]]: int,  
[[animation|event_action/animation]]: int,  
[[animation_category|event_action/animation_category]]: int,  
[[actor_id|event_action/actor_id]]: int,  
[[param|event_action/param]]: int,  
[[unknown|event_action/unknown]]: int,  
[[target_count|event_action/target_count]]: int,  
[[targets|event_action/category]]: table,  
}