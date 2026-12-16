My first shader was the waterfall effect behind the main scene. 
It was created using a combination of scrolling textures and a sine wave moving to recreate the effect of a waterfall going down and also changing shape.
I created the scrolling texture in MSPaint and added a Texture2D node. Then I added a tiling and offset node that multiplies with time and a direction variable.
I set this direction variable to X: 0 Y: 1 which made the textures scroll down to match the waves of a waterfall.
I then added a Sine node which consisted of multiplying speed and time, position with tiling and offset, then multiplied split frequency and finally added a multiplied amplitude, which I combined with a previously used split node.
I then changed the value of the speed, frequency, and amplitude until I created something resembling a waterfall.
I believe it is better because the physical geometry of the waterfall itself changes in real time, as well as keeping the scrolling textures.

ADD PICTURE HERE*****************************************************************

My second shader was the hologram shader used for the sword beam attack.
It was created using a combination of scrolling textures as well as a Fresnel effect for the Rim Lighting, as well as changing the shader to transparent.
I first made a hologram lined texture in MSPaint and added a Texture2D node. Then I added a tiling and offset node that multiplies with time and a direction variable.
I set this direction to X: 1 Y: 0 which made the textures scroll down because of my rotated game object. 
I then created a Fresnel effect node and made a variable for the power.
I changed the graph settings to 'Transparent' instead of 'Opaque' which added an alpha variable I could change to make it see-through.
Once adding the shader to a material I changed the power until it looked like a good amount for hologram rim lighting.
I believe this is better because it shows the futuristic tech of Sparkster's sword beam.

ADD PICTURE HERE*****************************************************************

