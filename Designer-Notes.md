- The author agents (plus the Hutchins and Adler agents) will engage in a conversation regarding the chosen Great Idea and topic

- Each author agent uses an instance of an author mind object (brainBot?) to know who they are, what they wrote during their life , the conceptual content of their written works whether fact or fiction and their biographical details

- The user can "speak" (eventually, literally, using Alexa, Watson or similar) with one of the authors.

- The author agent has full access to the author biography and author written works (- Great Books of the Western World corpus + any other written works by the same author) as well as additional information gathered about the author from autonomous reading on the web.

- The Front End will be some form of chat either/or spoken or text on an IRC type chat UI or within an RPG

- IBM WATSON or Amazon ALEXA could be used to speak for each author (audio book style for quotes and as each author persona)

- WATSON could assist on the Back End 
================================================================================================
The Great Conversation brainBot (The Back End)
brainbot knows the names of all of the authors and the titles of their written works within the corpus (GBWW first edition as initial example, then maybe Eastern World and then any author)
brainbot can independently find out the titles of all written works by an author in the corpus (written works not in the corpus)
brainBot can read textual material on the internet with full comprehension and common sense world experiential understanding ***** The Challenge
brainBot can read Wikipedia pages related to The Great Books of the Western World, The Great Conversation, The Great Ideas of the Western World. The Syntopicon, 
brainBot can store a conceptual version of a written work (not a verbatim ascii/text copy) e.g. Conceptual Dependency, RDF blank nodes, UNL, MARGIE paraphrasing

brainbot can create a syntopicon  (LOL!!! The Goal - not just classification or every sentence or paragraph containing a keyword)

Additional Readings - brainBot can read the Syntopicon and collect data on additional written works by corpus authors and written works by recommended authors

The Great Conversation RPG/IRC
brainBot coordinates the round table discussion of its independent multiple personality agents.
each author agent is an independent agent instance of the brainBot object
each author agent actively listens to the round table discussion (blackboard) and can detect if it has a quote to offer
brainBot seamlessly grants speakership to authors
author agents can detect statements they agree or disagree with. (???) sentiment analysis ??, classification ??

Chat with an Author
brainBot can read the web and collect biographical data on any author it must be.
brainBot has common sense and knows if an author is living or dead
brainBot can answer biographical questions such as "Who are you?", "When were you born?" "What did you write?"
brainBot knows the titles of all written works by an author (not just those in the corpus)
brainBot has read each of the written works by an author with full comprehension
brainbot can answer questions regarding the content of a written work


https://www.thepartnershipineducation.com/resources/charles-darwin-synthethic-interview
    The actor video is not needed but this is along the same line with canned questions and supplementary expert commentary

https://sfi.usc.edu/dit
"USC Shoah Foundation’s Dimensions in Testimony enables people to ask questions that prompt real-time responses from pre-recorded video interviews with Holocaust survivors and other witnesses to genocide."
"The pioneering project integrates advanced filming techniques, specialized display technologies and next generation natural language processing to create an interactive biography."
"Now and far into the future, museum-goers, students and others can have conversational interactions with these eyewitnesses to history to learn from those who were there."
https://www.youtube.com/watch?v=w83pe-0noUU
https://www.youtube.com/watch?v=AnF630tCiEk
https://www.youtube.com/watch?v=TXr5NMNQBu4
https://www.youtube.com/watch?v=afdQlCucdPI

Web of Stories
https://www.youtube.com/user/webofstories

Socratic Arts
ExTRA - Experts Telling Relevant Advice
Transfer knowledge through stories
https://www.socraticarts.com/solutions/technology-solutions/extra


https://www.chatbots.org/chatbot/abraham_lincoln/
"Abraham Lincoln is a free demonstration of what Virsona chatbots can do."
"You can chat to him in the conventional way you'd talk with any chatbot, select a topic, such as the Gettysburg Address, or you can teach him replies to questions he's unable to answer."

https://www.chatbots.org/chatbot/cervantes/
Cervantes
"Since May 2016 in Spanish, Android, Clone, Text recognition, Amateur"
"Chatbot Cervantes, chatbot, chat bot, virtual agent, conversational agent, chatterbot"	
"English description: This chatbot is intended to mimic the personality of the famous Spanish writer Miguel de Cervantes, the author of Don Quixote."

Top 5 NLP Chatbot Platforms
IntelliTicks
Dec 11, 2019 · 6 min read
https://chatbotslife.com/best-nlp-chatbot-platform-d3d80f441078

https://ebiquity.umbc.edu/paper/html/id/469/The-Cycic-Friends-Network-getting-Cyc-agents-to-reason-together
https://www.semanticscholar.org/paper/The-Cycic-Friends-Network%3A-getting-Cyc-agents-to-Mayfield-Finin/2f1379275c54f57763adc16359015b4e0706a1d6

NELL
http://rtw.ml.cmu.edu/rtw/

Laerning By Reading: Episodic Reader
http://www.qrg.northwestern.edu/papers/papers.html
http://www.qrg.northwestern.edu/papers/Files/QRG_Dist_Files/QRG_2007/SS06ForbusK2.pdf

https://mitpress.mit.edu/books/depth-understanding
===================================================================================================
TO DO
add TouchCursor 

BUG!!
disabled down key of author sprite (to move Aristotle container down with hero down animation?) ???

Add world bounds same as game w,h
Done: move a container
move a container based on cursor key (toggle sprite direction frames)

start .js file in js folder (call Splash.js)

DONE: tidy up webfont mess
create a webfont/text project? 

extend the genericAuthorSprite and clone about 100 to create a crowd
create a loop to name each cloned genericAuthorSprite (76+ Bible book titles)
fix screen fit (try envelop?) resize? 

create textbox with name of speaker on upper left
find public domain portrait silhouettes to stand in for author textbox portraits

??? Add IRC chat-type view (?? or create embedded IRC channel for authors brainBot ?? 1 brainBot, any author)
brainbot can use google search etc.
==============================================================================================================
BUG!!!
commented out a brace ??
something to do with the anims out of place???? getting messy. need to work out code organization for sprites in containers

was adding colored text
added anims for sprites in containers (Aristotle and Melville)

Want to fix and then go back to game setup and pulling in .js files (Phaser 3 scenes replace game states so may be some wrinkles getting it to work on Glitch)
Move webfont code to separate project and tidy up. Look into using bitmap text instead


DONE: Move experimentation with sqlite to a different project - slime-aspen

- There might be problems/hassle with connecting an HTML5 form to the RPG that would be easier done within the RPG itself since the choice of topics can be easily programmatically linked to the Great Idea selected 
- Run the RPG in full screen mode and add the selection of Great Idea and topic to RPG code as a menu at the start of the "game".
- Replace the simple .png background with a tiled background - start with the simple csv files I have and maybe upgrade to tmx (only desktop) or json later as I learn more
- Use the Open Game Art walking sprite as a stand in 
- Add viewport and touchCursor for development coding on mobile devices (hopefully touchCursor will work ok with Phaser 3)

- Put socket.io on the list of todos (this will require more learning on my part)

- There is some redundancy in having an IRC type interface as well as using an RPG textbox. 

- The user will start the game and possibly view a very short cutscene and then choose a Great Idea and topic from a menu

- use sqlite to store the lists of authors, Great Ideas, topics etc. Use Mongo.db or MySql to store quotes and/or links to online written works (maybe use RDF triple store graph in advanced version and store only conceptual version of written works)

-  Use socket.io for user and author agent/RPG chat interactions

