# Lightning in Xbuilders 3
- We MUST to wait for all neighbors to be loaded before sunlight generation (skipping neighbors that won’t be generated on the top and bottom of the world )
  - We could also wait for all neighbors before loading chunk due to the creation being the first step.
- We need to implement the sunlight algorithm just like in Xb2.
- We need to test the mesh generation with light to see if we need to multithread the mesh generation algorithm first
  - We don’t need to do that.


# Sunlight updating
Sunlight does updates very differently than when it is generated, although all the principles are the same.
Sunlight updating is highly optimized to make it as fast as possible. The basic layout when updating sunlight is as follows:

1. Find the exact boundary of all the opaque nodes
2. Go down from the top of the boundary
   1. Propagate darkness downward untill we are past the bottom of the boundary and all voxels in the row are 0
   2. Go just outside the perimeter of the boundary. For each sun value of the perimeter:
      1. if less than 15 and greater than 0, add them to a erasing BFS
      2. else, any nodes that are greater than 1
3. Propagate the nodes
   1. Same as initial light propagation 

So far we have effectively halved the time. The bottleneck now is the propagation when there are too many initial nodes
* the BFS algorithm can set too many nodes for repropagation
* (The erasure BFS already uses a hash set when adding re-propagation nodes)
* Sometimes the erasure BFS can take a while


If we can somehow reduce the number of re-propagation nodes 
* we could check if the perimeter sun is less than the inside sun before adding it to the erasure queue
* We could have every other node get erased (checkerboard pattern)
* We could make the propagation use a hash-set of nodes?
* Maybe we could iterate over each initial node first 
* Maybe we could take off the top node instead of the first one (removing the last item in a list is faster)
* Maybe we could use an executor service and mutithread it somehow?
  * The information about what nodes to skip is encoded in the blocks
  * Nodes that have already been completed will know it when they measure the block state 
  * We could divide the initial nodes, giving an equal portion to each
  

###  With initial light propagation, we
1. Start with all bright nodes
2. Go down the world and paint darkness 
3. Go down again and check for every transparent block that is 0
   1. add any neighbors that are greater than 0 to the propagation queue
4. When propagating, we can go any direction. (When checking neighbors):
   1. If we are going down and the center light is 15, set 15 and add a node
   2. Any other direction, if the light value we will set (center value -1) is greater than the existing value, set it and add node






# Initial Sunlight Generation



## (Idea) Initial Sunlight generation for infinite world height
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

