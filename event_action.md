```lua
function event_action(act)
end
```

The act parameter is a table containing the action information.  The structure is as follows:  
* [[actor_id|event_action/actor_id]]: int
* [[target_count|event_action/target_count]]: int
* [[category|event_action/category]]: int
* [[param|event_action/param]]: int
* [[animation_category|event_action/animation_category]]: int
* [[animation|event_action/animation]]: int
* [[unknown|event_action/unknown]]: int
* [[targets|event_action/targets]]: table