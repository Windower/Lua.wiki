Category for the execution of pet TP moves.

  * `actor_id`: mob id of ability user (pet)
  * `category`: `13`
  * `param`: ability id (see the `abil.xml` resource)
  * **`targets`**
    * `id`: mob id of the ability target
    * **`actions`**
        * `param`: Status ID gained or HP/MP/TP amount gained depending on the message
        * `message`: Never `0`?
        * `reaction`: `8` may indicate success and `9` may indicate failure (like hit and miss for [[Action Category 01]])
        * `unknown`: always `0`?
  * `unknown`: always `0`?