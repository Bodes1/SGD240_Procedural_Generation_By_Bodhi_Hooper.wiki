Welcome to the SGD240_Procedural_Generation_By_Bodhi_Hooper wiki!

Reference: [CodingWithRus](https://www.youtube.com/@CodingWithRus/featured)

# Sprint 1 (Week 6 & 7)
## Run 1
* Added a script to generate a grid of cubes
  * Can control how big the gird can be
  * Control the distance between cubes
![PG 1](https://github.com/user-attachments/assets/91f953d7-a180-497e-9931-d86cb56525a0)
## Run 2
* Added Perlin Noise to the code
  * Gives grid a more Minecraft feel
  * Can control how much the noise can effect the grid
![PG 2](https://github.com/user-attachments/assets/5658c2f4-404a-47a1-a46d-ed1d8578331e)
## Run 3
* Added a list to track cube positions in the grid
  * Can procedurally generate objects on the grid
  * Can control the amount of random object that will spawn
  * Added color to make it more visually appealing

Low object spawn
![PG 3](https://github.com/user-attachments/assets/13620fe0-40e3-4fdf-8147-5358ffbaf767)

High object spawn
![PG 3-1](https://github.com/user-attachments/assets/441e6152-04a3-49b8-a959-f7e50a52dfab)
# Problems 1
* Had to change game engines part ways through, which wasted time
* The grid has no randomness in its generation, always set to a certain pattern depending on the size
* The grid has a set size limit, cant add more terrain when its running

# Sprint 2 (Week 8 & 9)
## Run 4
* The terrain will follow the player and generate more ground
  * The terrain generated is the same size as the initial terrain generation
  * List to keep track of cubes in the grid to stop any overlap
  * Terrain generate
![GIF of PG](https://github.com/user-attachments/assets/df73078a-cd25-458e-b47a-202f731801ea)
d by the player wont add any objects
