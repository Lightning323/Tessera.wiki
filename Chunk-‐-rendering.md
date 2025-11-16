# Chunk Mesh

## Greedy Meshing
Chunk meshes are generated using greedy meshing.
https://0fps.net/2012/06/30/meshing-in-a-minecraft-game/

This demo is a stripped-down example of Greedy meshing:
[greedy meshing demo.md](https://github.com/user-attachments/files/23570865/greedy.meshing.demo.md)


## Mesh vertices
Each vertex contains the following properties:
* position (x,y,z)
* UV coordinates (u,v)
* texture
* normal (face direction)
* animation time length
* light (packed sunlight and torchlight values)


In order to save memory and improve performance, these properties are packed into a space that is as small as possible. We are able to pack all of these properties into just 3 integers, where each integer is 32 bits or 4 bytes each:

| Integer | Bits | Purpose                  |
|---------|------|--------------------------|
| 1       | 12   | X position               |
| 1       | 12   | Y position               |
| 1       | 3    | face normal              |
| 1       | 5    | texture animation length |
| 2       | 12   | Z position               |
| 2       | 10   | U                        |
| 2       | 10   | V                        |
| 3       | 16   | texture                  |
| 3       | 16   | packed light             |

# Chunk mesh Light rendering

- Minecraft renders light by setting the color of vertices to match the light values of the chunk, so yes. Minecraft bakes lighting into the chunk mesh
- Entity lighting is determined by the light of a voxel at the entity's feet.

## **What is the best way to render light for performance?**
- <https://www.reddit.com/r/VoxelGameDev/s/Y0fE0D7og3>
- <https://www.reddit.com/r/VoxelGameDev/s/VzGsqnbgFR>
- <https://www.reddit.com/r/gamedev/s/OQaC7HqIok>

- The clear winner is a texture lightmap. However, implementing a texture lightmap that is performant and memory efficient is a **major challenge** compared to just baking it into a mesh.
  - In order to make sure that the texture map is efficient, each chunk gets its own 3d texture map. That’s because if we were using a world map, we would have to send the entire thing over when the map shifted.
    - So large entities still can't have a lightning gradient with this configuration, unless there was a way for meshes to load 9 textures or more at the same time. Sounds like a big pain, in of itself.
  - The texture map must be memory efficient, there are lots of challenges to making that happen. 
  - The texture maps must be multithreaded. 








# Rendering light in a chunk mesh
## Smooth lighting in Chunk Mesh
By easily interpolating light values between vertices, we not only get smooth lighting, but also ambient occlusion and flat lighting.

https://youtu.be/ouNONhk3tnw?t=65&feature=shared



## Details
if the vertex sampled all 8 voxel positions, it would result in the model picking up its own light values which would usually be 0. this is not good.

[<img src="https://github.com/zipCoder933/Xbuilders/blob/main/notes/images/s1.png" width="300"/>](image.png)


to solve this, we only sample the 4 light values that are parallel with the face normal instead.

[<img src="https://github.com/zipCoder933/Xbuilders/blob/main/notes/images/s2.png" width="300"/>](image.png)

This way, we not only get smooth lighting but we get flat shading and ambient occlusion for free!

To see how all that works, observe the photo: note how the corners are dark but that does not effect neighboring faces.

[<img src="https://github.com/zipCoder933/Xbuilders/blob/main/notes/images/s4.png" width="300"/>](image.png)

Observe in the below image:
Based on the orientation of the face (shown in yellow), we retrieve the 4 voxels (outlined in black) touching the vertex (red) and then we average all 4 voxel light values together.

[<img src="https://github.com/zipCoder933/Xbuilders/blob/main/notes/images/s3.png" width="300"/>](image.png)

## Possible naïve or greedy optimizations:
* If a block is transparent, we could just return the light value within it
    * Probs not a good idea. Although it would save compute, I would miss out on ambient occlusion for all transparent blocks
	
## Implementation in naïve meshing solutions:
1. We could get the interpolated values for each corner of a voxel as if it was a perfect cube and then interpolate between those values
2. We could calculate the interpolated values for each face as if it was a perfect cube and assign the values to each face of our model that has the same normal as the calculated faces
	
## Implementation in greedy meshing 
1. For each greedy quad, we will have to get 9 light values instead of 1.
2. We can pack these nine 4 bit values into a 36 bit number and only merge faces if the 2 numbers are the same
3. When we render the quad, we unpack the light values and interpolate them for each vertex
	* NOTE: to save memory and time, it might be better to interpolate the light values for each vertex ahead of time. That means we only have 4 values to remember when comparing quads, saving memory

### Memory
* Our current Packed light with a single torch channel uses up 8 bits = 32 bits for our light
* if we had rgb lighting, it would be 16 bits = 64 bits for light

Should to separate the light mask from the block ID mask?
* with both in the same mask, we run into. 2 problems:
	1. 16 for block id + 32 for light = 48. that means we have 16 bits left over if we use a long data type for the mask
	2. if we use RGB light, the entire 4 light values use 16 * 4 = 64 bits. (1 long)
* However, when separating the lightmaps, we have to take these things into 
 	1. Whenever we compare 2 parts of the mask to check if they are equal, we also need to check if the lightmap parts are equal as well, otherwise we end up with faces that merge only by voxel and not by light
  		2. We can create a method that compares 2 indexes and than compare both in that method

