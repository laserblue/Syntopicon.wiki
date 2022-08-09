# The Great Conversation Bots

An App with Phaser 3.19.0 and a database

This app will allow one to select one of the 103 Great Ideas of the Western World and a related topic and see/hear quotes from authors engaged in "The Great Conversation" of Western Civilization.
(https://en.wikipedia.org/wiki/Great_Conversation)
(https://en.wikipedia.org/wiki/Great_Books_of_the_Western_World)
(https://www.thegreatideas.org/greatideas1.html)

The educational goal of this app is to build an A.I. system that can autonomously read the web, create a syntopicon on a topic and engage in an artificially woven multi-author round table discussion.

The Syntopicon of Great Books of the Western World is being used as a standard to be recreated from a known corpus. If possible, only the Great Idea of Love will be worked with. Recreating a version of NOET™ is not the goal of this programming.
If there is an intellectual property dispute regarding the Syntopicon of the Great Books of the Western World, this project will change to a different corpus and possibly authors of great written works of the East and Middle East.
The list of great ideas might also be expanded in a global way to encompass ideas mentioned by Peter Watson, Felipe Fernandez Armesto, Robert Arp and A.C. Grayling.
- Ideas: A History of Thought and Invention, from Fire to Freud by Peter Watson
- Ideas That Changed the World by Felipe Fernandez Armesto
- 1001 Ideas That Changed the Way We Think (edited by Robert Arp)
- Ideas That Matter by A.C. Grayling
- Great Thinkers of the Eastern World: The Major Thinkers and the Philosophical and Religious Classics of China, India, Japan, Korea, and the World of Islam
- Great Literature of the Eastern World: The Major Works of Prose, Poetry and Drama from China, India, Japan, Korea and the Middle East by Ian Philip McGreal

This was going to have a 2d RPG component based on Mark Kelly's phaser-fsm-example (https://www.mkelly.me/blog/phaser-finite-state-machine/) but that is going to be changed to just a text chatbot UI similar to IRC.

The code for the Phaser fsm example has been placed into a separate named scene.

The first iteration will be for a "brainBot" that knows the names of all of the authors of the written works that are part of the 54-volume, first edition of the Great Books of the Western World series (including the Christian Holy Bible with the Apocrypha).
- The brainBot can be randomly assigned an author and knows the titles of the written works in the corpus as well as other written works by the same author
- The brainBot can read/access online versions of the written works of an author in the corpus
- The brainBot can pull quotes related to a selected Great Idea and topic
- The brainBot can locate biographical information about a selected author and can use that information to imitate the author

# Glitch Application Information
- This app uses sqlite but you can power your apps with [a number of other storage options](https://glitch.com/storage)
- `sqlite.db` is created and put into the `.data` folder, a hidden directory whose contents aren’t copied when a project is remixed. You can see the contents of `.data` in the console under "Logs"
- To save to the database, remix this app!

On the front-end,

- Edit `views/index.html`,  `public/style.css`, and `public/client.js`
- Drag in `assets`, like images or music, to add them to your project

On the back-end,

- Your app starts at `server.js`
- Add frameworks and packages in `package.json`
- Safely store app secrets in `.env` (nobody can see this but you and people you invite)

Click `Show` in the header to see your app live. Updates to your code will instantly deploy.


## Made by [Glitch](https://glitch.com/)

\ ゜ o ゜)ノ
