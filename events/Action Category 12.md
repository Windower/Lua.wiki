Event is sent upon initiating a ranged attack

  * `actor_id`: mob id of ranged attack user
  * `category`: `12`
  * `param`: `24931` (initiated) or `28787` (interrupted)
  * **`targets`**
    * `id`: mob id of the ranged attack target
    * **`actions`**
        * `param`: always `0`?
        * `message`: always `0`?
        * `reaction`: `8` may indicate success and `9` may indicate failure
        * `unknown`: always `0`?
        * `*_add_effect`: Occasionally shows up with the proper codes for an en-drain regardless the ranged weapon. It is unclear why.
        * `*_spikes_effect`: Occasionally shows up with the proper codes for spikes regardless the ranged weapon. It is unclear why.
  * `unknown`: Animation selection?