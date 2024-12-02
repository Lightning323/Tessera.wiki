# Lightning in Xbuilders 3
- We MUST to wait for all neighbors to be loaded before sunlight generation (skipping neighbors that won’t be generated on the top and bottom of the world )
  - We could also wait for all neighbors before loading chunk due to the creation being the first step.
- We need to implement the sunlight algorithm just like in Xb2.
- We need to test the mesh generation with light to see if we need to multithread the mesh generation algorithm first
  - We don’t need to do that.


# **Sunlight generation for infinite world height** 
XBuilders does not have infinite chunk height but if it did, Here is the best strategy to generate sunlight I have come up with so far:

![Illustration](https://github.com/zipCoder933/Xbuilders/blob/main/notes/images/Aspose.Words.8be60a4a-9944-4201-8d2f-bcd24db6042c.001.jpeg)

Description automatically generated](Aspose.Words.8be60a4a-9944-4201-8d2f-bcd24db6042c.001.jpeg)



Sunlight generation must happen before the mesh gets rendered if you are baking light into the mesh.



- All sun values should be 0 on initialization 
- Neighboring chunks are just chunks that are sharing a face



**Generate the sunlight immediately, taking nodes from our future chunk (if it exists).**

- If the top neighbor is loaded, propagate sun from the top chunk’s bottom layer
- If top neighbor is not loaded
  - if the top of the chunk is above the ground, propagate sun from our top layer
  - If the top of the chunk is below the ground, skip it
- If nodes go outside of our chunk
  - If the chunk exists, put them in a cache in the chunk
  - Otherwise place them in the future chunk
- Regenerate the below chunk if it already had sunlight





**If this chunk already has generated sunlight** 

- If the above neighbor was generated with opaque objects or had opaque objects placed in it
  - Propagate downwards all sun values from the bottom layer of that neighbor that are less than 15 in value, 
  - Repropagate light from the edges of the darkened area of this chunk
  - The next chunk will continue the shadow downwards





**Let's wait for all neighbors to have loaded terrian before doing sunlight**

- Its simpler to do it this way
- It will save on performance because we don’t have to recalculate for every chunk



**Let's wait for all neighbors to have loaded terrain before creating mesh**

- We have had several artifacts from meshes that generated prematurely
- We already would have to regenerate the mesh when all neghbors have terrain
- It saves preformance and simplifies things

