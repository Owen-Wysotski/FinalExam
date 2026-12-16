Ice texture:
https://ambientcg.com/view?id=Ice002


## Reflections

<img width="522" height="284" alt="image" src="https://github.com/user-attachments/assets/f7e20950-b4e7-4519-b000-b57057061689" />


<img width="728" height="365" alt="image" src="https://github.com/user-attachments/assets/682c3c46-f242-40da-b50c-1bd9eb863a29" />

I also implemented normal mapping and roughness mapping to improve the detail of the ice texture, modernizing it further. It's not super noticable with this specific texture, so here is an image with the main texture disabled. This effect will look especially good when the game uses an ice texture that includes skate marks, which will make a larger difference in the normal map. Although I unfortunately wasn't able to find a good enough ice texture to convey this during this exam.

## Transparency

<img width="527" height="293" alt="image" src="https://github.com/user-attachments/assets/77e84c57-5eae-4354-874f-c102b96e0f19" />

I created a transparency effect for the glass barriers around the rink. To do this, I enabled the transparency option in the shadergraph settings, and allowed the alpha to be set to a float

## Rim Lighting
<img width="256" height="292" alt="image" src="https://github.com/user-attachments/assets/24a23b07-2614-4052-8d64-302574fbaea6" />

This rim lighting effect will be especially useful for distinguishing between which player is under your control. In this game, you frequently swap control of different players, meaning that it's very important that there are very noticeable signifiers to draw your attention to the correct player. Not only does this rim lighting effect use the emission channel to add a bright glow around players, but it pulses the rim power using sin(time), creating a movement that draws even more attention to it. It also has a parameter for rim colour, so that during couch co-op, each player can have a rim color unique to them.

