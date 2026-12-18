# Capstone Project – A Small Solar System

Link:
https://abdallah-tah.github.io/cos452-abdallah/capstone/

For my capstone, I built a small solar system using WebGL2. The scene has a sun and three planets that move at different speeds.

I built the spheres using triangles and used depth testing to show the closer objects in front of the others.

I used model, view, and projection matrices to place the planets and move the camera.

I used textures to give each planet a different color and pattern.

I used the dot product to calculate the lighting. The side facing the sun is brighter, and the other side is darker. I also added ambient light and a small highlight.

I used delta time to keep the animation speed consistent.

I can drag the scene or use the arrow keys to move the camera. I can also zoom in, zoom out, pause the planets, and reset the camera. When I pause the planets, I can still move the camera.