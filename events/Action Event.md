```lua
windower.register_event('action', function(act)
    --[[ Code to execute ]]
end)
```

The `act` parameter is a table containing the action information.  The structure is as follows:  

  * `int **actor_id**`
    *The ID belonging to the person performing the action. In the case of an attack, this would be the attacker.
  * `int **target_count**`
    * Number of targets.
  * `int **category**`
    - [[Category 01|Melee attack]]
    - [[Category 02|Finish ranged attack]]
    - [[Category 03|Finish weapon skill]]
    - [[Category 04|Finish spell casting]]
    - [[Category 05|Finish item use]]
    - [[Category 06|Use job ability]]
    - [[Category 07|Begin weapon skill or TP move]]
    - [[Category 08|Begin spell casting or interrupt casting]]
    - [[Category 09|Begin item use or interrupt usage]]
    - *Unknown* -- Probably was intended to be the "readies" messages for JAs, which was unnecessary because they are instant.
    - [[Category 11|Finish TP move]]
    - [[Category 12|Begin ranged attack]]
    - [[Category 13|Pet completes ability/WS]]
    - [[Category 14|Unblinkable job ability]]
    - [[Category 15|Some RUN job abilities]]
  * `int **param**`
    * A parameter passed usually to further identify the type of action, such as spell/ability ID.
  * `int **unknown**`
    * Related to cast animations; not fully understood.
  * `int **recast**`
    * Spell recast time.
  * `array **targets**`
    * Contains all targets affected by the action, each consisting of the following values:
      * `int **id**`
        * The ID of the target that was affected.
      * `int **action_count**`
        * The number of actions directed at that target. In the case of a melee round, this would be the number of attacks in that round.
      * `array **actions**`
        * Contains all actions performed on a single target (with ID `id`).
          * `int **reaction**`
            * 1: Evade
            * 2: Parry
            * 4: Block/Guard
            * 8: Hit
          * `int **animation**`
            * 0: Main hand
            * 1: Off hand
            * 2: Left kick
            * 3: Right kick
          * `int **effect**`
            * 2: Critical Hit
          * `int **stagger**`
            * Animation the target does when being hit. It appears with categories 3 and 7 as well (physical and magic WS respectively).
          * `int **param**`
            * A specific parameter for this action. Typically the damage number or spell ID.
          * `int **message**`
            * A message to be displayed, given certain parameters. Refer to [[:lua:game_ids:messages|message IDs]] for a full reference.
          * `int **unknown**`
            * Unknown
          * `boolean **has_add_effect**`
            * `true` if there is an additional effect, `false` otherwise
          * `int **add_effect_animation**`
            * ID of the animation. See [[:lua:game\_ids:additional_effects|here]] for a full reference.
          * `int **add_effect_effect**`
            * 0 for attacks and abilities that do not have an additional status effect.
          * `int **add_effect_param**`
            * Usually the damage dealt by the additional effect, including Skillchain damage for weapon skills.
          * `int **add_effect_message**`
            * Message for the additional effect. See the [[:lua:game_ids:messages|message ID]] reference.
          * `boolean **has_spike_effect**`
            * `true` if there is a spike effect, `false` otherwise.
          * `int **spike_effect_animation**`
            * 1: Blaze Spikes
            * 2: Ice Spikes
            * 3: Dread Spikes
            * 4: Water Spikes
            * 5: Shock Spikes
            * 6: Reprisal
            * 7: Wind Spikes
            * 8: Stone Spikes
            * 63: Counter
          * `int **spike_effect_effect**`
            * 2: Critical hit
          * `int **spike_effect_param**`
            * Unknown
          * `int **spike_effect_message**`
            * Message for the spike effect. See the [[:lua:game_ids:messages|message ID]] reference.