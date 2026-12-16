# CGFinal


# WaterShader

<img width="950" height="332" alt="image" src="https://github.com/user-attachments/assets/15d3d793-7b5a-457f-a93c-e569bd373376" />

shader Graph
<img width="1425" height="847" alt="image" src="https://github.com/user-attachments/assets/870b71c8-472a-4f4d-a1d6-5e5a8bed806d" />

For the water shader, I used a combination of scrolling shader and noise to impact the way the water looks. the water moves up and down randomly using a   gradient noise,and the normal vector, it adds it and outputs it to the vertex positions. the base color remains simple. the gradient makes the water move   naturally instead of using the sine function we used in class.

# Hologram Shader

<img width="770" height="245" alt="image" src="https://github.com/user-attachments/assets/deee7f28-e15b-493b-b53d-dcd86f6a4321" />
<img width="1072" height="785" alt="image" src="https://github.com/user-attachments/assets/993ac1b0-8a84-44e6-9496-9321d862fccf" />


I used a hologram shader for the healthbar as I thought it fit the vibe well. the first branch is the fresnel branch, it gets the world space, and uses  
a fresnel effect to create the rim of the healthbar. I then use the time, and step to create the lines seen in the hologram shader and add it to the  
fresnel branch. it creates a the standard hologram effects that makes it very intresting. the shader was bit boring, so to mafke it look more static like  
I used voronoi noise in order to create a pattern, and used a scrolling pattern for it. 

# Fireball Shader

<img width="365" height="255" alt="image" src="https://github.com/user-attachments/assets/1a5c7db7-8c62-4744-b593-c464b4671858" />
<img width="1122" height="742" alt="image" src="https://github.com/user-attachments/assets/2e7036a4-86bb-4be5-9c98-01eedaa9ea66" />


for the fireball shader, I wanted something chaotic, with specs o color inside to recreate the feel of retro fireball sprites. I did this by using a   
sine function to create a cycle, than added it to the cell density. This created a zoomin/zoomout effect with the voronoi noise, which was not chaotic  
enough, then I added a random branch to the sine, and used it as an input for tiling and offset. it creates an effect that looks intresting,  
and quite faithful to the way retro games look

# Tank Treadsd
<img width="756" height="215" alt="image" src="https://github.com/user-attachments/assets/b48c6b6f-0a54-4f0f-9e15-34c3c3818c08" />

<img width="1012" height="500" alt="image" src="https://github.com/user-attachments/assets/5f415f12-fc2a-415c-bb29-6d6d01cdbdd7" />

For the tank treads I wanted to make a scrolling texture. however a standard scrolling texture was kind of boring so instead I opted for a more random  
intrestng look for it. it makes the tank treads almost look futuristic and out of this world. I did this with another scrolling texture, except this time  
it only affected one axis. I used the split function to make it take only the vertical stripes. it creates a really cool effect that gives kind of an
ephemeral look of the tank treads.
