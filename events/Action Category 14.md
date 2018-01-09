Category for the initiation/execution of non-blinkable job abilities (Jigs, Sambas, Steps, Waltzes, Desperate/Violent/Wild Flourish).

  * `actor_id`: mob id of JA user
  * `category`: `14`
  * `param`: Job ability ID (from `abils.xml` resource)
  * **`targets`**
    * `id`: mob id the ability is used on
    * **`actions`**
        * `param`: Status ID gained, damage done, or HP/MP/TP amount gained depending on the message
        * `message`: `0` indicates no log message (like for maneuvers)
        * `reaction`: `16` observed
        * `unknown`: always `0`?
  * `unknown`: always `0`?