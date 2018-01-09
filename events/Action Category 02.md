Category for the execution of a ranged attack

  * `actor_id`: mob id of ranged attack user
  * `category`: `2`
  * `param`: Unknown? - Could be another Success/Failure flag?
  * **`targets`**
    * `id`: mob id the WS/Ability is used on
    * **`actions`**
        * `param`: Damage dealt/HP healed/etc.
        * `message`: Always non-`0`?
          * `352` - regular hit  
          * `353` - crit  
          * `354` - miss  
          * `576` - squarely  
          * `577` - truestrike 
        * `unknown`: always `0`?
  * `unknown`: Animation-related