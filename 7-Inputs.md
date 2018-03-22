You get the input from the class VinylInput.

You can detect different things there:

VinylInput.IsScratching() ... is the player scratching right now?
VinylInput.DirectionJustChanged() ... has the direction changed since the last frame

Example:

`if(VinylInput.IsScratching(3, 0.0f, 0.18f) && VinylInput.DirectionJustChanged()){`
`Instantiate (shot, this.transform.position, this.transform.rotation);`
`}`



It is recommended to tune your own scratch manually so that it fits best to your project and desire:
in Unity project try to use some public values for VinylInput, then change them in run-time in Unity and get the values back to your code:

Example:

`public int numScratchesNeedToShoot = 3;`<br>
`public float minScratchTimeToShoot = 0.0f;`<br>
`public float maxScratchTimeToShoot = 0.18f;`

`if(VinylInput.IsScratching(numScratchesNeedToShoot, minScratchTimeToShoot, maxScratchTimeToShoot) && VinylInput.DirectionJustChanged()){`<br>
`Instantiate (shot, this.transform.position, this.transform.rotation);`
`}`