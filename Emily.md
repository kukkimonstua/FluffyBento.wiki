# Table of Contents
1. [Week 1](#week-1)
2. [Week 2](#week-2)
3. [Week 3](#week-3)
4. [Week 4](#week-4)
5. [Week 5](#week-5)
6. [Week 6](#week-6)
7. [Week 7](#week-7)
8. [Week 8](#week-8)
9. [Week 9](#week-9)
9. [Week 10](#week-10)
9. [Week 11](#week-11)
9. [Week 12](#week-12)
9. [Week 13](#week-13)


# Week 1

This first week was team formation and pre-production planning. I kicked it off by creating the FluffyBento repo on Github, Wiki for team blogging, and team logo. I also started getting familiar with Github and markdown language to format the Wiki for better readability.

I mainly worked on the completion of our game proposal, Project Meteor (subject to change), as well as the slides. It took a lot of brainstorming, discussions, and arguments, but we eventually came to a mutual agreement of the game's core mechanics and the features that will need to be prioritized. Although we could not meet in person after our initial meeting in the lab, we keep in contact and regularly communicated over Facebook Messenger. This allowed us to connect our ideas and keep the creativity and productivity flowing. Using Google Docs, we ironed out our concepts and collaboratively wrote the proposal. I created images for the initial setting/world which will be changed as the weeks go by.

Eventually we will host the project files we will be working on in this repo. There's not much to reflect on yet as it has been one week since we teamed up. It is good that we got to come to an agreement of our ideas and start creating an awesome game together. I hope to be creating a lot of assets to be used in game to make it as professional as possible.

# Week 2

My second week consited of fixing bugs, research on shaders, planning for art direction, and discussions about art/story/gameplay. I've taken charge of the art direction and have started to sort out the responsibilities and workflow for the art side of the team. Through in-depth discussions with the team through texting, we have officially decided on the art style we wanted to follow as well as the theme of the game. This is great I can start creating art concepts and research on how to achieve such a style. The style will be similar to the game _Okami_ (2006, [Link to wiki](https://en.wikipedia.org/wiki/%C5%8Ckami)) with the art brush strokes and lightly coloured environments. From here, I started to look at shaders and effects that I can apply easily into Unity on our models. This would help achieve a more connected look and feel with all the models. 

<img src="https://www.allkeyshop.com/blog/wp-content/uploads/Okami-HD-image-1.jpg" width="500">

*Okami in-game shot*

As for bug fixing for prototype 1, the bug consisted of the player falling into oblivion when falling from a height. This is because the player's y speed is multiplied when falling down (gravity) and when colliding with the plane, it just glitches through. To fix this, I hardcoded the player's y position to be at a fixed position if it's y position was less than the plane's y position. Therefore, when the player is **under** the plane, it would be forced to be above the plane.

![](https://media.giphy.com/media/KzDqHhADspu99MKrOf/giphy.gif) | <img src="https://github.com/kukkimonstua/FluffyBento/blob/872d893d113472c9ba0f9fdc77280017296f5b9e/fix%20falling%20to%20oblivion.png" width="400">
:-------------------------:|:-------------------------:
*Bug Encounter- Infinitely falling to oblivion. Glitch showed in Unity* | *C++ Code. The addition of an if statement fix*

# Week 3

This week I started to work on the art and animation prototypes. I experimented with shaders, models, materials, and textures that I found online. These include the shaders that I researched on the first week and what I did was apply them in Unity to the models. The result was not what I expected and so I need to research more on shaders or perhaps another way to create the effect I imagined (okami thick strokes). I've also applied a "fireball" texture on the meteors that is quite nice. It is animated to look like the sphere is "magma-like". In addition, the plane has been replaced with a terrain. This is so that we can add in hills/dips and mountains for dynamism. However with terrains, because our system moves the character through rotating the world and not using velocity/force, the player goes through the terrain when going too fast.

<img src="https://github.com/kukkimonstua/FluffyBento/blob/Wiki/look%20up%20angle.png" width="700">

*Overview of meteors, temple, skybox, and ground*

With these in place, I have also started to prototype level 2 with the scenary and buildings. Level 2 will feature tall buildings that the player will have to climb and jump over if they want to get to the other side. Also, falling down in between the cracks will add to that challenge. In addition, I created a prototype character model that I animated and scripted to play when walking left or right.

<img src="https://media.giphy.com/media/JtAeLA1MUSZ5e2jf45/giphy.gif" width="400"> | <img src="https://github.com/kukkimonstua/FluffyBento/blob/Wiki/level%202.png" width="400">
:-------------------------:|:-------------------------:
*Player picking up sword and running around*            |  *Level 2*

# Week 4

This week I taught Howard how to use Unity and told him to start placing grayblocks around the world. With this first iteration, I can now clearly see how objects can be placed around the world to utilize the 3D environment better to create a dynamic world. As we kicked off to complete the first playable prototype, I started to come up with creative obstacles and platforms the Player has to go through in the world. By creating these obstacles, I can then start level designing as we finalize what game mechanics we want the player to have such as **momentum, sliding, wall jumping, and double jumping**. Knowing the mechanics, I started to level design through sketching a top down view of the world and imagining all the possible mechanics/obstacles I can utilize. I also looked into adding  third party clothing to the player character model as he is shirtless right now. By finding outside sources, I can learn and experiment them and create something original easier.

![](https://github.com/kukkimonstua/FluffyBento/blob/Wiki/mechanics_1.jpg?raw=true) | ![](https://github.com/kukkimonstua/FluffyBento/blob/Wiki/mechanics_2.jpg?raw=true) |  ![](https://github.com/kukkimonstua/FluffyBento/blob/Wiki/mechanics_3.jpg?raw=true) 
:-------------------------:|:-------------------------:|:-------------------------:|
<p align="center"> <em>Mechanics and Obstacles: How to portray them within the environment</em> </p>


![](https://github.com/kukkimonstua/FluffyBento/blob/Wiki/leveldesign_v1.jpg?raw=true)
|:-------------------------:|
*Level Design v1 Sketch*

# Week 5


# Week 6
This week I took the draft character model (player model) I created from VRoid and modeled clothes over it, using the concept art I requested from an external source (Yoher Wang). It took a while to figure out how to model clothes as it was my second time doing it. The process was: First import the reference images (concept art), then going into a 2D view, start off with a simple plane and extrude from the bottom up. This helped me model the front part of each component. However if the clothing was very close to the body such as the cuff and inside shirt, I take the body mesh, select the faces that the clothing would cover up and duplicate it. This is a fast process to create clothing that would have good topology. Using the same strategy I made pants, a sash, sandals, hand cuff, and 3 layers for the body: a white shirt, an orange shirt, and a long sleeved half jacket (haori). With each component modeled, next came the rigging. When rigging, I started on the body first and dealt with any problematic vertex that were rigged to the wrong bones.
Originally I made a hakama (skirt-like pants) but that proved to be very difficult to rig and I made trousers instead.

![](https://images-na.ssl-images-amazon.com/images/I/61lUZ%2B0IA1L._UX679_.jpg) | ![](https://github.com/kukkimonstua/FluffyBento/blob/Wiki/charvisual4.png) | ![](https://github.com/kukkimonstua/FluffyBento/blob/Wiki/charvisual3.png)
|:-------------------------:|:-------------------------:|:-------------------------:|
<p align="center"> <em>Hakama (left), concept art (middle, right)</em> </p>

![](https://media.discordapp.net/attachments/375180019510804482/632948546362015757/unknown.png) | ![](https://cdn.discordapp.com/attachments/466114482704482322/634264758119301121/unknown.png) |  ![](https://cdn.discordapp.com/attachments/375180019510804482/634264328677097482/unknown.png)
|:-------------------------:|:-------------------------:|:-------------------------:|

<p align="center"> <em>Character Modeling: Stages from left to right - Modeling, Rigging, and outcome</em> </p>

# Week 7
This week I mainly worked on the visualization of the environment (terrain), objects, effects, and timing window cutscene.
## Environment - Terrain:
Updates to terrain include, details and painting texures. Grass detail was added/painted on to the terrain. There was performance issues on laptops, however, it ran fine when on my desktop. This means that there is too much detail and needs to be optimized. However, this could be fixed by lowering the culling of detail. I updated the water texture to fit a more toony feel as the model and objects follow this rule.
Another environment update is the skybox, the new one I picked contains a more toony feel, however, it lacks urgency and is too happy feely.

## Objects:
I updated the shaders and textures on the meteor, torii gates, grayblocks, and boats, going for a cel-shaded feel. I added a new shader called 'Ark-Toon' that I discovered instead of the 'VMR-Toon' shader. This 'Ark-Toon' shader offered a larger variety of options to tweak such as shadows. The meteor now has a new model as well as texture, it now looks more like a meteor instead of a fireball. Realizing that the boats were not scaled quite right, I rescaled them.

## Effects - Sword & Meteor:
The sword has a better effect where there is a magic ring around it. This allows for more visibility of the world as well as the sword. It also puts attention to the sword, clearly indicating that this is important. The meteor now has a flame particle effect that looks like it's falling down from the sky. This effect can be changed easily through Unity which allows for flexibility and reusability.

## Timing Window:
I've started to work on the storyboarding the animation for the "epic" sequence that happens when you move to destroy the meteor. I have gotten approval from my teammates and have discussed the way to implement this. To do this, I would manually animate everything (similar to animating in Maya) and the whole sequence will play like a movie.

# Week 8

# Week 9
This week, I started to create the timing window event animation. It was really challenging to implement this because I not only needed to revise my storyboard as I went along, but also think outside the box. I had taken my inspiration from _Persona 5's_ "All out attack" which features anime like cut ins and silhouettes. I wanted to use the 3D aspect as well as put in 2D cut ins for the anime-feel. To do this, I created sprites in _Clip Studio Paint_ as well as transparent sprites to do transitions. Using a tool that adds a brush like feel to the paint, I made stylized sprites. I also used the particle systems' trail effect in Unity to create a slashing effect. After creating all the assets, I used Unity's Timeline to create the sequence animation and allow for event triggers to be used in game.

# Week 10

# Week 11

# Week 12

# Week 13
For the last push of the project, I focused on making sure level 2 (which was a different environment) did not have any bugs or issues with the platforming, as weel as improving on the performance. For the performance, I used a plug-in from Unity that combined models and created texture atlases automatically. This allows for better performance as the computer doesn't have to processes as much textures separately. There were however, lots of issues when applying this plug-in. For example, the models that we used from Unity store were not all optimized for this type of application. As a result, I had to combine, and un-combine lots of times to experiment which took a long time since the textures were big files.