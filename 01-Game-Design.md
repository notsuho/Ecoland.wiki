Game Loop Design Documentation By Design and Documentation Team (AK & MA)



# Discussion of the Existing Prototype 
The prototype created by the consultant (Anjalee) of the project for her master’s thesis will serve as both the basis and a guideline for the improvement of the project. As it stands, it is less a play experience but more a tour of the features in a theorized tablet game. It does include the entire tutorial sequence with dialogue, some interaction with the characters of the game, and a small touch into the main gameplay loop, as well as the minigame selection available to the player. However, in practice, the main game loop of the game is still missing mostly, so the game concept needs to be revised from the thesis, and the main game loop needs to be added to the Ecoland game, which matches with the overall theme of the game. Additionally, a client representative mentioned in the kickoff meeting that some intractability could be added to the tutorial, such as dialogue options. This can be considered a “nice to have” feature.

 

# Ideas for improvement and gameplay solutions
To generate new ideas for improving the prototype, the Design and documentation team of the project group held a brainstorming session to discuss possible solutions and ways to implement ideas from the thesis into the final product.
 The existing implications for game design in the existing prototype suggest that the events appear to the user as a function of time. The user waits, events and disasters appear, as well as the user’s projects in the game world progress. For this purpose, three styles were proposed based on existing video games.

**The first (time shift)**, is based on mobile games such as Clash of Clans, and in this, the time in the game progresses 1:1 with the flow of real time. This favors a longer-term gameplay experience with short daily gameplay sessions. A shorter timeframe can also work for this model, such as having an hour match a certain amount of time, such as a couple of days in-game. However, it makes for check-in-based gameplay, which may not be desirable.  

**The second** option discussed is inspired by many management games, such as the example case of Cyber Knights Flashpoint. This solution would be to make the passage of time in the game manually controllable by the user at their leisure. Skip to completed buildings and deal with events when they pop up. 

**Thirdly (Episodic)**, and slightly more out of the box version would be to make the events player accessible to “episodes” with light narrative events, scripted events, and happenings. This would come with random events, even when an episode is not active, in accordance with the secondary gameplay loop described in the thesis.

For Econews, the minigames menu somewhat already exists in the prototype and accommodates the addition of a fifth minigame in the form of Econews with very little need for revamp.
 

# Implications for the prototype and final product
The improvement itself will have three key inspirations to guide the full implementation. 
1.The Game design section of the project consultant’s thesis
2. The Project Group’s experience with similar and even different games. 
3. User testing

Due to time constraints, the prototype will be built based on the first two principles alone. According to the thesis in question and based on the stage-engagement model (Rajanen, 2021), the four key concepts are:
> * Facilitate initial engagement and climate communication: introduce climate  change-related challenges through accessible and visually interactive gameplay to create curiosity and attract players to the topic of sustainability.
> * Support learning and awareness of climate change: enable players to acquire  fundamental knowledge on climate science, sustainability, mitigation/adaptation strategies through interactive challenges, minigames, and narratives.
> * Provide simulated environments for experiential learning: allow players to  explore real-world climate scenarios through the game, encouraging critical  thinking, problem-solving and reflection on the environmental, social and  economic impacts of different decisions.
> * Encourage active reflection and deliberation: empower players to embrace  values and knowledge obtained through the game, inspiring real-life behavior 
and actions.


The primary gameplay loop is described in the thesis on a high level as the player being presented with a set of tasks and challenges by the non-player characters according to their specialisms, and the player makes choices and sees their consequences. How this practically happens is not addressed. Based on this and the emphasis on Narrative and Engagement in the thesis, we believe that of our brainstormed solutions, the Clock control and the episode model may be the best solutions; however, there is a need to summarize that with the concept of the daily login evaluation mentioned in the thesis.
For the prototype, this means the scope shall be a short simulation of some normal gameplay and one round of Econews. The aim is to have the prototype for the customer in the first week of March (before or on March 8th).

### Reference:
Rajanen, D. (2021). Interactive and participatory media for public engagement with climate change: A systematic literature review and an integrative model. INTERACT 5, University of Oulu.

# Game play and game loop in Figma prototype
When the Figma prototype starts, the player is prompted with two options first, ****Intro ****and ****Skip Intro****. If the player presses Intro button
Then the game enters into the introduction mode, where the player gets the background of the game scenario. Then the player can put the user id and select their avatar. Then the game proceeds into the tutorial part where all the NPCs of the game introduce themselves. Once the player is done with this part and agrees to go forward, then the gameplay tutorial begins, where the player gets the idea of available resources of Ecoland, starting a challenge, allocating resources to solve that challenge, and then learns how to navigate the minigames and other necessary menus.

If the player presses Skip Intro or ends the tutorial part, then the game lands on the home menu.

In the figure below, two gameplay loops are presented. In the center, the core (primary) gameplay loop shows the main actions in the game that engage the players to play the game regularly. In action, the player solves challenges in the game by progressing through an episode of time, and unlocking more episodes by completing the previous ones, and/or solving problems that appear along the way. The secondary loop supports the main loop by gathering resources and abilities (e.g., eco-points, workers) when playing different minigames, including Econews. 
 
<img width="752" height="752" alt="image" src="https://github.com/user-attachments/assets/3e9b196f-6531-4275-a7f3-a82d103e3349" />

### Primary loop:
The primary gameplay loop consists of two ways, firstly, daily challenges are provided to the player related to the environment or Ecoland based on the time shift concept described earlier. With time, the types of challenges rotate, and according to the situation displayed, the player takes necessary steps to solve that problem. On the other hand, the episodic concept described above, where the player starts to play each episode, then according to the player’s decision, the gameplay proceeds, and the storyline/narratives continuous.
 
### Secondary loop:
In the secondary gameplay loop, the players have access to multiple minigames, each minigame comes with unique gameplay interactions, here the Econews feature is primarily implemented. The players have access to the minigames all the time, and by playing over and over they can accumulate points which can be used in solving other in game situations.
 
# Dissection of the design:
In this section is a closer inspection of design choices made for the game and some of the reasoning behind these choices

### Game startup and intro sequences
**Game opening:**

<img width="649" height="294" alt="kuva" src="https://github.com/user-attachments/assets/7ca76963-4d19-42a3-8d86-93d0a0aecc15" />

Shows on bootup every time. Features a standard  loading bar and a "Solarpunk" style city that is the end goal of the game and establishes the game's colour pallette. 





**Opening screen:**

<img width="573" height="246" alt="kuva" src="https://github.com/user-attachments/assets/73cf1ed0-eb88-4e2b-9b9c-09446f15f420" />

Resultant screen of the loading screen. This is the main opening screen. These buttons are in the current versions, but this is not the best game UI design practice, in a later stage these needs to be replaced by an "Enter Ecoland" button on regular boot up and a "Begin your journey" button.

***

**Intro screen 01:**

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/9b31a649-609a-4aab-bd47-4f8de0541ada" />

The beginning of the game intro sequence. This screen introduces the first NPC: Governor Stone. The wise but weary governor of Climore.

***

**Intro screen 02:**

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/21792ef0-fcb9-49fc-a492-ec0f60a216f2" />

This screen establishes the main conflict of the game's narrative: Climore is in a multi-faceted eco-crisis and the player character is hired as an ecological advisor to save the city.

***

**Intro screen 03:**

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/dfb8b73e-02e9-42b6-8896-09ac93d858c7" />

***

**Avatar creation screen:**

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/fe2e58a5-627c-4bb8-b92f-c64d0859e0d5" />

For the purposes of demonstration the avatar is named Abbeys and has an avatar of a brown haired woman in a suit from this point on.

### Tutorial Sequence

**Tutorial screen 01**
 
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/bcacd6e2-0a82-4c83-8268-bdfefb6fd819" />

This is the start of the tutorial sequence

***

**Tutorial screen 02**

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/48c46671-90b8-4ccf-9c4d-518478e650c7" />

This screen introduces the player avatar's interaction with the world to the player

***

**Tutorial screen 03: The introduction**

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/30df6b45-6a5e-401f-9c6a-d18e163539f5" />

This scene introduces the rest of the core Non-Player-Character cast.

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/2578f58a-8aa4-43cd-9c58-3f73390cc995" />

The other advisors of Climore:

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/05c7d1b1-8f84-4b87-955b-2bf2fc25f558" />

Rivera, the hopeful and energetic Environmentalist

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/2477ba23-b231-4458-862d-0dcbfdda3b84" />

Lancer, the positive and realist financial officer

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/bb59b665-0ce0-4d41-a681-9cb2ce9451d6" />

And Chief Parker the stern and concervetive security officer.

***

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/c9652314-830b-4fc7-9b34-24782a16078b" />

The player is also introduced to the representatives of the people of Climore. These serve as nondescript side characters for story segments.

*** 

### Main Gameplay tutorial

**Tutorial Intro 2:**

<br/>
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/6bc6ceb9-fcf2-49d6-8baf-f2eae2803a7a" />
<br/>
The governor sets up the tutorial sequence in narrative.
<br/>
<br/>

**Tutorial Map 1**

<br/>
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/5ad28f5d-249a-465c-936a-5edc97e2dbc0" />
<br/>
This serves as the player's introduction to the main screen of the the game. It features a stylized representation of Climore with several big areas representing the key areas of a city such as the city center, the local industries and the farmland around the city. These serve as clickable icons to represent these functions in gameplay. These and the city map itself change as a function of gameplay and the story. 
It intended that, progressing through the episodes alters the buildings to match choices, such as creating solar or wind farms or the filth floating in down the river incrementally dissapearing once both water purification plant is at a sufficient level and the pollutants upstream are dealt wth. This function is not implemented at the moment of writing. It will serve as a way for a player to understand their progress visually.
<br/>
<br/>

<br/>

## Gameplay introduction

<br/>
In this section, the player is introduced to the main gameplay of the game. This being the challenges.   
<br/> 
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/476aebd1-007d-4289-b219-d8abd01cb3ca" />    
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/618a4a3d-4efb-4a05-a197-b7c5eaeb028f" />
<br/>
<br/>

**Resources**

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/ba552486-8c06-46b8-8ef6-747d4575bb83" />
<br/>
The player may view the status of the city of Climore and the available resources that the player may use to better understand where they are at.  
<br/>
<br/>

**Challenge introduction**

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/8b224e7d-9530-4bae-9865-8d0d42adf41e" />
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/c793110e-a4c0-4d9a-9f42-7537de1331ba" />
<br/>
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/16b1189b-1160-4f23-91e7-3995de5d882d" />
<br/>
In this particular case the player clicks on the desertified area outiside climore and finds the tree planting effort. This tutorial challenge deals with de-desertification of the areas outside the city. To aid the player, ecologist Rivera guides the player through the challenge. 
<br/>
<br/>

**Challenge gameplay tutorial**

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/ebe900bc-0e90-4612-8520-74f46f5c1661" />
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/25f3cb08-f6a7-4104-8350-8eacd4686600" />
<br/>
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/2d3e005f-3d8c-4b3b-9f0e-02c7db91223f" />
<br/>
This section teaches the player the main gameplay of the challenges. This taking the form of detailed decision making on individual issues facing Climore. The player is encouraged to research their options with the provided information tabs and then to make educated decisions based on those and the input of the other advisors. 
<br/>
<br/>

**End of the tutorial**

<br/>
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/e981faf2-0ef9-4050-baae-1f398b4f865b" />
<br/>
As the player claims the reward for the first challenge they solve, the tutorial comes to an end and the player is progressed to the main screen of the game and is ready to take on the game's main gameplay.
<br/>
<br/>

*** 

### Main gameplay

Next up is the breakdown of the key gameplay. As the gameplay loop diagram suggests, the core of the main gameplay divides into two parts, The narrative gameplay of difficult decision making and character interaction.The players narrative choises offer ecopoints, allow spenditure of the points and alter future stories based on choises.
The other half of the main loop consists of challenges that occur as a function of ingame time.

**Main screen**
 
<br/>
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/15821399-3cf6-4e92-83aa-49408506e4cc" />
<br/>
The main screen features a top bar UI-element that allows the player to keep track of their five key resources, the achievables in relation to challenges as well as ingame notices. The bottom side of the UI features three key buttons. The play button, the episodes button and the time button. 
<br/>
The Play button accesses the secondary gameplay loop's major component: the different minigames the player may use to collect ecopoints. The other two feature the main loop. 
Episodes, as the name suggests, allows access to the episode selection view and the Time button allows advancement of ingame time.
<br/>
<br/>

*** 
<br/>

### Episodes

**Episode selection view**


<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/c2c4ea09-a40c-4522-860c-8d0d481822ef" />
<br/>
The episodes screen is a simple menu that allows the user to select and play narrative episode content. At the moment this version of the game only features a shortened version of the first episode which deals with the event and aftermath of someone dumping their toxic waste into Climore's sewers.
Future episodes may either link to other episodes to carry on decisions between story beats or exist as self contained experiences that only effect the map and the player's resources. For example if there was an episode dealing with security concerns of climore a player may attempt that first to shore up their security for future events or vice versa.
<br/>
<br/>
<br/>

**Episode introduction:**
 
<br/>
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/e7c45184-084c-49a4-90f2-a128c9800353" />
<br/> 
Episodes begin with one of the characters of the game setting up the scenario in the world's terms, priming the player for the rest of the storytelling.
<br/>
<br/>

**Narrative Content:**
 
<br/>
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/1d75baad-31f3-429b-b531-fdced2368689" />
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/5c904180-371e-4179-9362-feb5ab97fe73" />


<br/>
The bulk of episode runtime is character interaction betweent the player character and the npcs. This offers possibilities to deepen the characters and sets up the choices and their potential aftermaths the player may face later in  the episode.
<br/>
<br/>
<br/>

**Major Choices**
 
<br/>
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/7d2aa80b-f3ee-4a4b-b74e-8d7956d8a9b3" />
<br/>
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/d713cb08-db53-4f83-ae85-ef311826ac53" />
<br/>
The major gameplay feature of the episodes are the key decisions that alter the storyline in the episodes. Here is the key choice of the shortened first episode, in the latter picture the first option is chosen.
<br/>
<br/>

**Route examples:**


<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/b930d55f-e212-45d1-a282-0a5b263a8e91" />
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/8fcb21ad-80fb-486c-9d30-94f34c48da4c" />
<br/>
At a choice the player may spend or gain resources to accomplish the necessary actions, Not having resources for an option denies it. If this blocks both one choice is made available. Here Rivera would gather volunteers for example but the Chief's option would not be possible.
<br/>
<br/>

**Progress**

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/dd2f3caa-a59b-4254-a033-d9c8f1dc2e6a" />
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/8d6ca984-feb7-4f88-86a8-47e3349d7645" />
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/4b45f622-e4f7-48e3-9a7a-acbfad3b648b" />
<br/>
After a choice the player can progress the ingame time to continue observing the ingame events and progressing challenges.
<br/>
<br/>

**The consequences 1**

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/5e860246-62e6-40b6-b350-dc76413c3705" />

<br/>

<br/>
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/86aea0cb-bf77-4ca9-abbd-a1cc8ad75d26" />
<br/>
<br/>
After the project started in the narrative completes, the player is met with the gameplay consequences of their actions as the project causes their resources to shift. Here are the results the player receives when choosing Chief Parker's option where the culprit is identified and arrested, but some ecological damage to waterways is however done.
<br/>
<br/>
<br/>

**The consequences 2**

<br/>
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/02d0cd8c-255f-44e0-b64d-1a3d9f82afca" />
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/a7caddde-8d78-4d97-ae84-71d09ecc731b" />
<br/>
Here on the other hand are the results the player gets when choosing Ecologist Rivera's plan. The culprit of the spill gets away, but the damage to the waterways is contained and made minimal.
This is the current extent, but sometimes leaves behind "Flags" for things to happen later. For example the here if the culprit isn't caught, the player may in a latter event encur water loss as he repeats his offence. 
<br/>

**The results**

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/bbeef377-09a4-4cf0-a7db-658b374cd97c" />

<br/>
This is the end of the episode for now, but the intention would be for the episodes to be longer. This particular one could have second choices for each path for the actual operation of investigation or cleanup and an additional third choice in dealing with how the people of Climore react to the player's actions.
At the end of an episode the player receives rewards such as big sums of Ecopoint resources, money, or workers.

<br/>

### Additional challenges

As a function of the ingame clock, the player will meet further challenges to the future of Climore. These will be more granular and specific choices and plans for improving the city in contrast to the more dramatic large scale choices of the narrative content. These focus on the realities of ecologic efforts actual ecologists face in fighting the onward march of climate change
<br/>
<br/>

**Start of a challenge**

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/1a8fc4f9-37b9-4f0a-8948-8cc512ae8f23" />

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/6d534e57-22fc-49b3-8462-577c8ae56999" />
<br/>
In the start of a challenge the area of the city in question will glow to let the player know that something is happening there. Upon a click, one of the other advisors pops up to bring the player up to speed on the matter at hand. Challenge intiation means will vary. Some appear in this manner, some trigger based on flags the story has set up and for some the player may start them proactively once the situation allows it.
<br/>

**Assignment and decisions**

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/94a40f9c-37d9-44d0-ab16-2987f80f1cae" />

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/9ba7aa2a-f2ea-4672-a9d3-1f6cbee5e2c3" />

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/5cedb470-2a5b-478e-9490-85f06fdef4ac" />

<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/3d6ff3db-3a6c-426c-8ae8-1c11027babe9" />
<br/>
As in the tutorial, the challenges take the form of detailed propositions on how the challenge could be solved and the resources the implementation will take. The player may make these decisions based on the little info option in the choices themselves as well as the opinions of the other advisors on the matter at hand. 
<br/>

**Challenge completion**

<br/>
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/70827cac-7d0f-4a85-bf3e-08fdaf3472d4" />
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/89a683f8-46ff-481f-8217-60c99d620590" />
<br/>
After the alloted time is traversed, the challenge ends and is concidered completed.
<br/>
<br/>

**The rewards and achievables**

<br/>
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/89ca7091-29e5-433e-98e1-6eb3b7290ab1" />
<img width="573" height="263" alt="kuva" src="https://github.com/user-attachments/assets/34b40b07-a6b7-4f78-a161-6e22622e7717" />
<br/>
In the end completing challenges will open up achievables and rewards to the player. Some will just open from completing challenges, others from optimal performance in completing the challenges. 

