Andy Vu
CSS385 A
10/26/2025

(4 Points) Implementation of "Save"
(4 Points) Implementation of "Load"
(6 Points) Video demonstration of Save/Load (Open -> Do Something -> Save -> Close -> Open -> Load)
(6 Points) Brief write-up on minimum of 3 storage mechanisms you considered, pros/cons, and why you chose the solution you did



Video demonstration + Implementation of Save/Load:
https://drive.google.com/file/d/1at_WRaGI4jU67qTxjUoEGdFZIDSo_66s/view?usp=sharing

Brief write-up:
When doing the storage mechanism for this game, one of the three storage mechanisms I considered was a JSON file. The pros for using a JSON file are that it is very simple to read and create, especially for small projects. It also helps that JSON files are very human-readable, which is another pro. The cons are that it is easily editable by the user, which could ruin the fun of the game.
The next storage mechanism I considered was binary serialization. The pros for binary serialization are that it is fast and efficient, making this useful for bigger projects. Also, the file is close to impossible for human readability, which also leads to it being harder for the user to modify (which is crucial for online multiplayer games). One of the cons is that if you encounter an error, debugging a binary serialization file is going to be difficult.
Lastly, the third storage mechanism I considered was a basic text file. The pros are that it is easy to create, perhaps even easier than a JSON file, and the file is easy to be understood in English language. For the cons, however, you would have to custom format your own file, which could cause your file to easily break. Additionally, the file can also easily be manipulated and modified by the user.









