actions is a table representing a single action.  For example, in a combat event_action call, a single entry of this table represents 1 attack.  If you triple attack in a round of combat, there will be 3 actions, one for each individual hit.  The structure is as follows, and each attribute is clickable for more information. It is notable that Skillchains count as additional effects:  
* [[reaction|event_action/targets/actions/reaction]]: int
* [[animation|event_action/targets/actions/animation]]: int
* [[effect|event_action/targets/actions/effect]]: int
* [[stagger|event_action/targets/actions/stagger]]: int
* [[param|event_action/targets/actions/param]]: int
* [[message|event_action/targets/actions/message]]: int
* [[unknown|event_action/targets/actions/unknown]]: int
* [[has_add_effect|event_action/targets/actions/has_add_effect]]: boolean
* [[add_effect_animation|event_action/targets/actions/add_effect_animation]]: int
* [[add_effect_effect|event_action/targets/actions/add_effect_effect]]: int
* [[add_effect_param|event_action/targets/actions/add_effect_param]]: int
* [[add_effect_message|event_action/targets/actions/add_effect_message]]: int
* [[has_spike_effect|event_action/targets/actions/has_spike_effect]]: boolean
* [[spike_effect_animation|event_action/targets/actions/spike_effect_animation]]: int
* [[spike_effect_effect|event_action/targets/actions/spike_effect_effect]]: int
* [[spike_effect_param|event_action/targets/actions/spike_effect_param]]: int
* [[spike_effect_message|event_action/targets/actions/spike_effect_message]]: int