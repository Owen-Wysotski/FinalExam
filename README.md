Ice texture:
https://ambientcg.com/view?id=Ice002

metal texture:
https://ambientcg.com/view?id=Metal055A


## Reflections

<img width="522" height="284" alt="image" src="https://github.com/user-attachments/assets/f7e20950-b4e7-4519-b000-b57057061689" />
<img width="458" height="167" alt="image" src="https://github.com/user-attachments/assets/5f889ec7-a5f2-49d1-b709-4046081a6f07" />

I implemented reflections by sampling a cubemap based on the view direction and normal vector, then adding it to the final color by putting it in the emission input. This allows it to reflect the sky, and is very important for accurately depicting the reflectiveness of the ice on a skating rink.

<img width="728" height="365" alt="image" src="https://github.com/user-attachments/assets/682c3c46-f242-40da-b50c-1bd9eb863a29" />
<img width="719" height="389" alt="image" src="https://github.com/user-attachments/assets/b0d4820b-c7b5-43ea-ad41-1bb99b332542" />

I also implemented normal mapping and roughness mapping to improve the detail of the ice texture, modernizing it further. It's not super noticable with this specific texture, so here is an image with the main texture disabled. This effect will look especially good when the game uses an ice texture that includes skate marks, which will make a larger difference in the normal map. Although I unfortunately wasn't able to find a good enough ice texture to convey this during this exam.

## Transparency

<img width="515" height="314" alt="image" src="https://github.com/user-attachments/assets/ba57fa5d-8648-4bf1-ab86-70106ff255dc" />
<img width="596" height="419" alt="image" src="https://github.com/user-attachments/assets/ba2a5ac2-9bef-48a1-beb1-25c410864a3e" />

I created a transparency effect for the glass barriers around the rink. To do this, I enabled the transparency option in the shadergraph settings, and allowed the alpha to be set to a float. I also allowed for a tint effect by sampling a texture, multiplying it by an input, and adding it to the scene color. This can allow a colored texture to be slightly visible, adding for more detail and fidelity. This is perfect for the glass barriers, because they have texture due to the scratching and wear from the many impacts they take during games. This shader also has roughness and metallicity, making a more accurate shine on the glass.
 
## Rim Lighting (second half of course)
<img width="256" height="292" alt="image" src="https://github.com/user-attachments/assets/24a23b07-2614-4052-8d64-302574fbaea6" />
<img width="605" height="374" alt="image" src="https://github.com/user-attachments/assets/18113461-9cff-45aa-b143-010e92737587" />
<img width="976" height="404" alt="image" src="https://github.com/user-attachments/assets/abc5ee9e-1066-45d8-9021-1fb11187063b" />

I implemented a rim lighting effect by creating a fresnel outline with a dot product of the view direction and normal direction, inverting it, and powering it to make the rim smaller. This rim lighting effect will be especially useful for distinguishing between which player is under your control. In this game, you frequently swap control of different players, meaning that it's very important that there are very noticeable signifiers to draw your attention to the correct player. Not only does this rim lighting effect use the emission channel to add a bright glow around players, but it pulses the rim power using sin(time), creating a movement that draws even more attention to it. It also has a parameter for rim colour, so that during couch co-op, each player can have a rim color unique to them.

## Simple Diffuse Ambient (first half of course)
<img width="681" height="148" alt="image" src="https://github.com/user-attachments/assets/86ad187f-7e07-4c75-8855-326275304677" />
<img width="708" height="409" alt="image" src="https://github.com/user-attachments/assets/eb07c2f3-4d90-42e8-bd1b-3ad6b84a0807" />

I implemented a simple diffuse and ambient shader, using HLSL code in a custom function to create the ambient light effect in a shadergraph. This shader also has a texture input with tiling settings. This shader is useful for the walls around the rink, because it accurately simulates light from a single light source, which is fitting for an outdoor rink such as this one. The tiling options are also very useful as the walls are different sizes, and tiling allows the same texture to be used on each while staying correctly sized.


## Final Result with all shaders:
<img width="2560" height="1600" alt="image" src="https://github.com/user-attachments/assets/ffe34229-546d-4965-8258-c1e7be44d59c" />

