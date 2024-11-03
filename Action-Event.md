 ⚠️ This event is deprecated! Use the `incoming chunk` event and check for ID `0x028`.

```lua
windower.register_event('action', function(act)
    --[[ Code to execute ]]
end)
```

The `act` parameter is a table containing the action information.  The structure is as follows:  

  * `actor_id` *int*<br>The ID belonging to the person performing the action. In the case of an attack, this would be the attacker.
  * `target_count` *int*<br>Number of targets.
  * `category` *int*
    * `01`: [[Melee attack|Action Category 01]]
    * `02`: [[Finish ranged attack|Action Category 02]]
    * `03`: [[Finish weapon skill|Action Category 03]]
    * `04`: [[Finish spell casting|Action Category 04]]
    * `05`: [[Finish item use|Action Category 05]]
    * `06`: [[Use job ability|Action Category 06]]
    * `07`: [[Begin weapon skill or TP move|Action Category 07]]
    * `08`: [[Begin spell casting or interrupt casting|Action Category 08]]
    * `09`: [[Begin item use or interrupt usage|Action Category 09]]
    * `10`: **Unknown** -- Probably was intended to be the "readies" messages for JAs, which was unnecessary because they are instant.
    * `11`: [[Finish TP move|Action Category 11]]
    * `12`: [[Begin ranged attack|Action Category 12]]
    * `13`: [[Pet completes ability/WS|Action Category 13]]
    * `14`: [[Unblinkable job ability|Action Category 14]]
    * `15`: [[Some RUN job abilities|Action Category 15]]
  * `param` *int*<br>A parameter passed usually to further identify the type of action, such as spell/ability ID.
  * `unknown` *int*<br>Related to cast animations; not fully understood.
  * `recast` *int*<br>Spell recast time.
  * `targets` *array*<br>Contains all targets affected by the action, each consisting of the following values:
      * `id` *int*<br>The ID of the target that was affected.
      * `action_count` *int*<br>The number of actions directed at that target. In the case of a melee round, this would be the number of attacks in that round.
      * `actions` *array*<br>Contains all actions performed on a single target (with ID `id`).
          * `reaction` *int*
            * `1`: Evade
            * `2`: Parry
            * `4`: Block/Guard
            * `8`: Hit
          * `animation` *int*
            * `0`: Main hand
            * `1`: Off hand
            * `2`: Left kick
            * `3`: Right kick
            * `4`: Daken
          * `effect` *int*
            * `2`: Critical Hit
          * `stagger` *int*<br>Animation the target does when being hit. It appears with categories 3 and 7 as well (physical and magic WS respectively).
          * `param` *int*<br>A specific parameter for this action. Typically the damage number or spell ID.
          * `message` *int* _ A message to be displayed, given certain parameters. Refer to [[Message IDs]] for a full reference.
          * `unknown` *int*<br>**Unknown**
          * `has_add_effect` *boolean*<br>`true` if there is an additional effect, `false` otherwise
          * `add_effect_animation` *int*<br>ID of the animation. See [[Additional Effect IDs]] for a full reference.
          * `add_effect_effect` *int*<br>0 for attacks and abilities that do not have an additional status effect.
          * `add_effect_param` *int*<br>Usually the damage dealt by the additional effect, including Skillchain damage for weapon skills.
          * `add_effect_message` *int*<br>Message for the additional effect. See the [[Message IDs]] reference.
          * `has_spike_effect` *boolean*<br>`true` if there is a spike effect, `false` otherwise.
          * `spike_effect_animation` *int*
            * `1`: Blaze Spikes
            * `2`: Ice Spikes
            * `3`: Dread Spikes
            * `4`: Water Spikes
            * `5`: Shock Spikes
            * `6`: Reprisal
            * `7`: Wind Spikes
            * `8`: Stone Spikes
            * `63`: Counter
          * `spike_effect_effect` *int*
            * `2`: Critical hit
          * `spike_effect_param` *int*<br>**Unknown**
          * `spike_effect_message` *int*<br>
            * Message for the spike effect. See the [[Message IDs]] reference.