NB: one of the main things you should be researching and deciding upon while you write this proposal is what technologies you plan to use. Identify and create a plan of attack for the major technical challenges in your project.

This project will be implemented with the following technologies:

JavaScript for game logic,
Foo.js with HTML5 Baz for effects rendering,
Browserify to bundle js files.
In addition to the entry file, there will be three scripts involved in this project:

board.js: this script will handle the logic for creating and updating the necessary Foo.js elements and rendering them to the DOM.

automata.js: this script will handle the logic behind the scenes. An Automata object will hold a type (hexagon, triangle, or square) and a 2D array of Cells. It will be responsible for doing neighbor checks for each Cell upon iteration and updating the Cell array appropriately.

cell.js: this lightweight script will house the constructor and update functions for the Cell objects. Each Cell will contain a type (hexagon, triangle, or square) and an aliveState (true or false).