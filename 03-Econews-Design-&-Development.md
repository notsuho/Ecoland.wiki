Econews Design and RSS documentation by Econews & Research Team ( JT & SR)


# The Story of Rory

For the purposes of including Rory in Econews as an additional character to further motivate the player in this minigame. As it deals with climate information annotation, we created Rory the red panda. Rory came about as a mix of requirements and ideas from the customer's side, along with the idea of adding a cute character to make the mini game feel more like a fun thing to do and to motivate the player by watching the little friend grow. The red panda was chosen for Rory's character since as an endangered species it  fits thematically to the main themes of the game and brings information on the species' situation. As the user plays Econews, Rory will grow from a tiny baby to a fully grown red panda so the message is reinforced that the user is helping Rory grow and protecting this endangered little friend. 

In future builds Rory's growth will have more stages and there will be more dialogue relating to the minigame itself. In a later build, Rory could even be an AI character that could annotate articles with the player so that comparisons between the player and AI choices could be made.

**Rory figures:**

The Rory pictures were generated using Canva Dream Lab.
Some Example prompts:
1. Generate a simple image of a baby red panda sitting down, holding a piece of paper like a news reporter, and looking towards the viewer of the image
2. Generate a simple image of a baby red panda standing up with its front paws up in the air, with a happy expression, eyes closed and mouth slightly open and smiling, like they were celebrating an achievement. Note that 
3. Generate a simple image of a baby red panda standing up with its front paws up in the air, with a happy expression, eyes closed and mouth slightly open and smiling, like they were celebrating an achievement. Note that -1
4. Generate a simple small image of a baby red panda sitting down, holding a piece of paper like a news reporter, and looking towards the viewer of the image (2)

***
<img width="450" height="600" alt="rory2_celebrating" src="https://github.com/user-attachments/assets/09245c98-81a3-47be-942b-cb8e196e751c" />

<img width="450" height="600" alt="rory4_holdingpaper" src="https://github.com/user-attachments/assets/88ffcd35-6f6b-44ad-95a8-e0ec5ab42836" />


***


# Econews Design

In the initial stages of design, various paper prototypes had been created to test out different ideas. Some versions kept the original Ecoland style and integrated a human character, while other versions implemented a virtual pet named “Rory” the red panda. Rory grows as the player incorporates more news annotations, and this makes them feel like they're making progress in addition to keeping them attached.  Rory was chosen to be a red panda because the particular species is vulnerable to extinction. As a result, it makes the character very relevant to the game's primary message about the environment and climate. The client was pleased with the idea, notably the emotional connection and motivation that Rory could bring. Rory might also evolve into an AI friend in the future who offers guidance to players.

Clients also indicated that the keyword system seemed useful. They were especially interested in making the keyword-focused part of the idea stronger, considering it helps players find the primary themes in each article, see how different environmental topics are related, while discovering more articles that are related to the ones they are reading. This makes the procedure for learning more connected, which causes players to want to investigate issues more deeply instead of just reading one article at a time. The client was also interested in adding statistics that demonstrated how a player's answers compare to those of other players. This would make the experience more connected and informative. Such features would make Econews both fun and educational, along with Rory's growth functions would keep players hooked upon the game while compelling them to carry on playing.

# Using RSS for Econews for News Fetching

An application programming interface (API) is a controlled gateway between systems, that allows them to communicate and exchange information in a structured way. Each has a set of rules and protocols, specifying which requests and data formats can be used. The initial idea was to use Yle’s API to fetch news into Econews for users to read, but there were huge limitations. Yle’s API required licenses and keys and only included teletext or text-TV data (https://developer.yle.fi/). In addition, the request rate was limited (https://developer.yle.fi/tutorial-overview/index.html).
Using Really Simple Syndication (RSS) was found to be a good option with Yle news. 

With RSS(https://www.rssboard.org/), article information could be fetched from Yle’s website in XML format. The fetched data would include the title, link, and description at minimum, but also possibly the publication date, language, category etc (https://www.rssboard.org/rss-specification#whatIsRss). There were found to be some limitations with this too. Based on RSS-feeds provided by Yle, Finnish language news could be fetched in nature or science categories, or all English language news (https://yle.fi/rss) could be fetched. There are some workarounds for this limitation. Either making a custom RSS, filtering the topics based on their category code by using concepts parameters, or scanning the fetched titles and including only those with climate change related keywords.

After discussing with clients, it was decided that the current project group can choose the preferred approach focusing on practicality and simplicity.
More research on the subject was done, and based on RSS Advisory Boards validator, this would be a valid RSS: https://yle.fi/rss/t/18-215534/en providing English news in climate category. (https://www.rssboard.org/rss-validator/)
Testing that link gave a file with all the right articles and required data. Therefore, it was decided that using this RSS is the most appropriate approach.

News website link:
https://yle.fi/t/18-215534/en

Corresponding RSS:
https://yle.fi/rss/t/18-215534/en

Validating link:
https://www.rssboard.org/rss-validator/check.cgi?url=https%3A%2F%2Fyle.fi%2Frss%2Ft%2F18-215534%2Fen



