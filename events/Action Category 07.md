Category for the initiation of weapon skill or monster TP move.

  * `actor_id`: mob id of the WS user
  * `category`: `7`
  * `param`: `24931` (initiation), `28787` (failure)
  * **`targets`**
    * `id`: target_ID
    * **`actions`**
        * `param`: WS ID.
          * For Players, add `768` and compare with abils.xml
          * For Monsters, subtract `256` and compare with mabils.xml
        * `unknown`: always `0`?
        * additional effect information: Sometimes appears for these messages, but just mimics messages received by other people on your server. SE simply doesn't re-initialize the values to 0 when sending out information.
  * `unknown`: always `0`?


Synergy Furnaces occasionally send messages with this information (for overloads) even if you are in the moghouse.