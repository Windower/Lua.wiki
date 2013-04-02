*base table {  
 *actor_id = int ---mob id of item user  
 *target_count = int  
 *targets {  
  *actions {  
   *has_spike_effect = int  
   effect = int  
   message = int  
   unknown = int  
   add_effect_effect = int  
   spike_effect_effect = int  
   add_effect_message = int  
   param = int  ---item ID  
   add_effect_param = int  
   animation = int  
   spike_effect_message = int  
   spike_effect_param = int  
   has_add_effect = int  
   reaction = int  
   spike_effect_animation = int  
   stagger = int  
  }  
  action_count = int  
  id = int --- mob id on item used on  
 }  
 animation = int  
 param = int (355 on use 115 on interrupt)  
 category = int (9)  
 unknown = int  
 animation_category = int  
}  