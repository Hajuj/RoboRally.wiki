*Description of both Views and ViewModels*
generating for each view a ViewModel called Controllers
Consideration of opening a new second Window after clicking on the Play Button. 

# Chat Window
The task here is to update the previous GUI of the former Project in order to use it for the current Project. 
Adaption of both Views and generating for each FXML File a ViewModel called Controllers.
The  decision of opening a new Window by clicking on the Play button and opening the Start screen to start the game 

TODOs:
- [ ] decide which buttons are needed (we wrote down some ideas)
- [ ] read about Bindings and think how you can connect view with viewModel (FXML with Controller)

Buttons needed:
- [ ] connect
- [ ] login (wenn der name eingegeben ist, kann man sich mit dem Button einloggen)
- [ ] ready
- [ ] send message

Field needed:
- [ ] text where you can write your name
- [ ] text where you can write messages

View area:
- [ ] area to show the sent messages
- [ ] area to show the connected players

# Choose Robot Window
TODO:

- [ ] Make a beautiful window where you can choose one of the robots.

when you choose a specific robot, then in the viewModel controller, a method will be called to this specific robot. In controller there are 6 methods each named after the names of the robots (hammerRobot,..).

For example when you choose robot number 3, the correct method in the controller is called.
If you do it with a pop-window the window should be closed after choosing a robot.

Views:
# GameGuid- and GameGuidController
 it contains all needed information about the Game rules, robots, and Cards
# StartScreen- and StartScreenController
A start screen for the Game begins and it contains the sound for the game and the "How To Play" button to show Game rules etc. or to directly Exit the game.
# chooseRobot- and chooseRobotController
Here can the player choose his Robot 
# PlayerMat- and PlayerMatController
it contains all 5 Registers of the Player where he could drag his programming Card into the HBox to set his cards.
# GameController
this Controller was created to manage all Controller to initialize the game