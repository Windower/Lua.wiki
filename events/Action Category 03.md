Category for the execution of player WSs or direct damage abilities like Jump

  * `actor_id`: mob id of WS/Ability user
  * `category`: `3`
  * `param`: Ability or WS ID (`abil.xml`, Ability IDs are unshifted and WS IDs are shifted to `+768`)
  * **`targets`**
    * `id`: mob id the WS/Ability is used on
    * **`actions`**
        * `param`: Damage dealt
        * `message`: Always non-`0`?
        * `reaction`: `4` (Jump) and `6` (Gale Axe) observed
        * `unknown`: always `0`?
        * `add_effect_message`: Valid only for skillchains
  * `unknown`: always `0`?