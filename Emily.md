# Week 1

This first week was team formation and pre-production planning. I kicked it off by creating the FluffyBento repo on Github, Wiki for team blogging, and team logo. I also started getting familiar with Github and markdown language to format the Wiki for better readability.

I mainly worked on the completion of our game proposal, Project Meteor (subject to change), as well as the slides. It took a lot of brainstorming, discussions, and arguments, but we eventually came to a mutual agreement of the game's core mechanics and the features that will need to be prioritized. Although we could not meet in person after our initial meeting in the lab, we keep in contact and regularly communicated over Facebook Messenger. This allowed us to connect our ideas and keep the creativity and productivity flowing. Using Google Docs, we ironed out our concepts and collaboratively wrote the proposal. I created images for the initial setting/world which will be changed as the weeks go by.

Eventually we will host the project files we will be working on in this repo. There's not much to reflect on yet as it has been one week since we teamed up. It is good that we got to come to an agreement of our ideas and start creating an awesome game together. I hope to be creating a lot of assets to be used in game to make it as professional as possible.

# Week 2

My second week consited of fixing bugs, research on shaders, planning for art direction, and discussions about art/story/gameplay. I've taken charge of the art direction and have started to sort out the responsibilities and workflow for the art side of the team. Through in-depth discussions with the team through texting, we have officially decided on the art style we wanted to follow as well as the theme of the game. This is great I can start creating art concepts and research on how to achieve such a style. The style will be similar to the game _Okami_ (2006, [Link to wiki](https://en.wikipedia.org/wiki/%C5%8Ckami)) with the art brush strokes and lightly coloured environments. From here, I started to look at shaders and effects that I can apply easily into Unity on our models. This would help achieve a more connected look and feel with all the models. 

<img src="https://www.allkeyshop.com/blog/wp-content/uploads/Okami-HD-image-1.jpg" width="500">

*Okami in-game shot*

As for bug fixing for prototype 1, the bug consisted of the player falling into oblivion when falling from a height. This is because the player's y speed is multiplied when falling down (gravity) and when colliding with the plane, it just glitches through. To fix this, I hardcoded the player's y position to be at a fixed position if it's y position was less than the plane's y position. Therefore, when the player is **under** the plane, it would be forced to be above the plane.

![](https://media.giphy.com/media/KzDqHhADspu99MKrOf/giphy.gif)

*Bug Encounter- Infinitely falling to oblivion. Glitch showed in Unity*

<img src="https://github.com/kukkimonstua/FluffyBento/blob/872d893d113472c9ba0f9fdc77280017296f5b9e/fix%20falling%20to%20oblivion.png" width="700">

*C++ Code. The addition of an if statement fix*