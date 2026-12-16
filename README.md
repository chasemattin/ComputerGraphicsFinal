![gameview](https://github.com/chasemattin/ComputerGraphicsFinal/blob/main/gameview.png)

My first shader was the waterfall effect behind the main scene. 
It was created using a combination of scrolling textures and a sine wave moving to recreate the effect of a waterfall going down and also changing shape.
I created the scrolling texture in MSPaint and added a Texture2D node. Then I added a tiling and offset node that multiplies with time and a direction variable.
I set this direction variable to X: 0 Y: 1 which made the textures scroll down to match the waves of a waterfall.
I then added a Sine node which consisted of multiplying speed and time, position with tiling and offset, then multiplied split frequency and finally added a multiplied amplitude, which I combined with a previously used split node.
I then changed the value of the speed, frequency, and amplitude until I created something resembling a waterfall.
I believe it is better because the physical geometry of the waterfall itself changes in real time, as well as keeping the scrolling textures.

![watergraph](https://github.com/chasemattin/ComputerGraphicsFinal/blob/main/watergraph.png)

My second shader was the hologram shader used for the sword beam attack.
It was created using a combination of scrolling textures as well as a Fresnel effect for the Rim Lighting, as well as changing the shader to transparent.
I first made a hologram lined texture in MSPaint and added a Texture2D node. Then I added a tiling and offset node that multiplies with time and a direction variable.
I set this direction to X: 1 Y: 0 which made the textures scroll down because of my rotated game object. 
I then created a Fresnel effect node and made a variable for the power.
I changed the graph settings to 'Transparent' instead of 'Opaque' which added an alpha variable I could change to make it see-through.
Once adding the shader to a material I changed the power until it looked like a good amount for hologram rim lighting.
I believe this is better because it shows the futuristic tech of Sparkster's sword beam.

![hologramgraph](https://github.com/chasemattin/ComputerGraphicsFinal/blob/main/hologramgraph.png)

My third shader was a blinking light with a diffuse with ambient shader.
It was created using a combination of a sine wave, and the diffuse and ambient shader.
I added a sine wave and time multiplied by a variable for speed. I then connected it to the emission.
I also added a Texture2D with color to the Base Color part, and added two variables for metallic and smoothness.
I changed both the speed variable, as well as the metallic and smoothness ones until I was happy with the result.
I believe this is better because it identifies an enemy as a red blinking light which is easy for players to understand the meaning of.

![blinkergraph](https://github.com/chasemattin/ComputerGraphicsFinal/blob/main/blinkergraph.png)

My final shader was a blinking glow around the player.
It was created using a Fresnel effect connected to a sine wave.
I made the Fresnel effect, connected it to my emission, the connected a sine node to the power. I connected a time node and speed variable to the sine wave.
I then changed the speed to a desirable amount once added to the player.
I believe this is better because it helps the player identify Sparkster better.

![glowgraph](https://github.com/chasemattin/ComputerGraphicsFinal/blob/main/glowgraph.png)
