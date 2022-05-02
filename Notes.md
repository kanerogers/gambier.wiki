# Notes
Here's a random collection of unordered thoughts about rendering and Vulkan. They are probably unhelpful for anyone except me. 😄 

## General observations
- With Vulkan there are often many different ways to skin a cat. It's important to remember that Vulkan is just an abstraction over GPU hardware instructions, and that different abstractions will have different performance/characteristics on different hardware.
- That said it can be a real rabbit hole to just focus on hardware documentation. Unfortunately our hardware vendor, Qualcomm is probably the worst in terms of documentation, compared to say, arm, AMD or NVIDIA. Sigh.
- Remember that graphics is a _very_ complicated topic: even people who've been doing this for years are comfortable just using abstractions (eg. projection matrices) to accomplish their goals. Not everything should be NIH.
  - That said if you do use an off the shelf technique it's important to understand its assumptions and constraints. Mixing and matching of abstractions can be dangerous, if they've different core assumptions.
- Remember that the spec is king - always come back to the spec, regardless of how complex or annoying it seems.

## Specifics
### Depth testing
- How exactly does depth testing work?
- Arseny Kapoulkine mentions using "reverse infinite projection", which seems to have some interesting benefits re: precision at long distances, but I'm really not sure how it works

### Cameras
- Remember that a "view" is just an inverse transform of the camera's positions - if the "camera" moves to the left, we want the object to move to the right.
- Aside: but why does this not follow for z position?
- Seems like with the "negative Z" technique the entire scene is flipped!
- Fixed now - looks like there were a couple of bugs
  - When I corrected the projection matrix to flip the y scaling, I was using `.m11` - but this syntax is 1 indexed, so I was modifying the x scaling
  - Updated camera control correctly - all is now well
  - Remember with rotation that the camera's Z is facing away from the screen, so rotating on the Y axis clockwise will rotate the screen counterclockwise.

### Images
- Remember the image creation dance
  - Create image
  - Allocate memory
  - Bind memory
  - Create image view

### Textures
- Hotham _doesn't_ use any compression on images by default at the moment - this is a bit of a problem.
- We should investigate different approaches; particularly BASIS_U compression, ATSC on Android, etc.

## TODO
- Reach out to someone at Qualcomm - maybe there's something useful to be gained
