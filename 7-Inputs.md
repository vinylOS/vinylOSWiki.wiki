You get the input from the class VinylInput.

You can detect different things there:

VinylInput.IsScratching ... is the player scratching right now?
VinylInput.DirectionJustChanged ... has the direction changed since the last frame

Example:

`if(VinylInput.IsScratching(3, 0.0f, 0.18f) && VinylInput.DirectionJustChanged()){`
`Instantiate (shot, this.transform.position, this.transform.rotation);`
`}`