## Player
- For the Character Controller, make sure you set the objects you want considered as the ground to the `Ground` layer. This layer mask is required for the character controller to know what is the "ground."
  - In the Player script, assign the `layerMask` to `Ground`.
  - Make sure to also assign the `Vector3 groundPoint` to the player prefab, find a point at the bottom of it.