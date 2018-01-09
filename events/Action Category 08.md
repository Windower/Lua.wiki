Category for the initiation of spells.

  * `actor_id`: mob id of caster
  * `category`: `8`
  * `param`: `24931` (initiation), `28787` (failure)
  * **`targets`**
    * `id`: mob id the spell is used on
    * **`actions`**
        * `param`: Spell ID (from `spells.xml` resource)
        * `message`: See `dialog4.xml`
        * `reaction`: `0` and `16` observed
        * `unknown`: always `0`?
        * additional effect information: Sometimes appears for these messages, but just mimics messages received by other people on your server. SE simply doesn't re-initialize the values to `0` when sending out information.
  * `unknown`: Seems to predict casting animation
  * `recast`: always `0`?