Category for the execution of the use of an item.

  * `actor_id`: mob id of item user
  * `category`: `5`
  * `param`: item id
  * **`targets`**
    * `id`: mob id the item is used on
    * **`actions`**
        * `param`: Status ID gained or HP/MP/TP amount gained depending on the message
        * `message`: `0` indicates no log message (like for food)
        * `reaction`: `8` may indicate success and `9` may indicate failure (like hit and miss for Action Category 01)
        * `unknown`: always `0`?
  * `unknown`: always `0`?