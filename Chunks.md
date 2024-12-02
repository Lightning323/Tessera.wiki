Each chunk in xbuilders is 32x32x32 in size. 

# Chunk Mesh
Chunk meshes are generated using greedy meshing.
https://0fps.net/2012/06/30/meshing-in-a-minecraft-game/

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