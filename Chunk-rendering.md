# Light rendering for chunks
Let’s determine how mine-test handles light rendering
- <https://wiki.minetest.net/Light>
- <https://minecraft.fandom.com/wiki/Light>

## **How does Minecraft render light?**
- Minecraft renders light by setting the color of vertices to match the light values of the chunk, so yes. Minecraft bakes lighting into the chunk mesh
- Entity lighting is determined by the light of a voxel at the entity's feet.

## **What is the best way to render light for performance?**
<https://www.reddit.com/r/VoxelGameDev/s/Y0fE0D7og3>

- The clear winner is a texture lightmap. However, implementing a texture lightmap that is performant and memory efficient is a **major challenge** compared to just baking it into a mesh.
  - In order to make sure that the texture map is efficient, each chunk gets its own 3d texture map. That’s because if we were using a world map, we would have to send the entire thing over when the map shifted.
    - So large entities still can't have a lightning gradient with this configuration, unless there was a way for meshes to load 9 textures or more at the same time. Sounds like a big pain, in of itself.
  - The texture map must be memory efficient, there are lots of challenges to making that happen. 
  - The texture maps must be multithreaded. 
## **My Reddit posts:**
- <https://www.reddit.com/r/VoxelGameDev/s/VzGsqnbgFR>
- <https://www.reddit.com/r/gamedev/s/OQaC7HqIok>